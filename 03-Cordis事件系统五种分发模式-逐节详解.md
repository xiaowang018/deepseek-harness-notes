# Cordis 事件系统：五种分发模式逐节详解

> 本文按原讲解的章节顺序，解释 Cordis 事件系统的概念、调用方式、执行语义和选型方法。示例用于说明 API 语义，具体类型和边界行为应以项目实际使用的 Cordis 版本为准。

## 阅读定位：这一讲补上的“通信”是什么

插件系统里常见两类关系。

- **依赖关系**回答“我需要谁提供能力”。例如插件 A 需要插件 B 提供的服务。A 通常要知道服务的名称或接口。
- **事件关系**回答“发生了什么，谁关心就来听”。例如用户发来消息后，日志插件记录、统计插件计数、监控插件打点。发消息的代码不必逐个调用这些插件。

事件机制让发送者与监听者通过事件名和参数协作。它降低直接耦合，但不是没有约定。双方仍需对事件名称、参数含义、触发时机和错误处理方式达成一致。

文章所处的 Cordis 世界观里，事件是“通信”这一块。它与前面讲的依赖和响应式更新互补。依赖用来取得能力，响应式系统关注依赖变化，事件用来表达某件事情已经发生或请求某种处理。

## 基本用法：声明事件、发出事件、监听事件

文章的例子定义了一个统计事件，并让服务发出它：

```ts
declare module '@deepseek-ai/cordis' {
  interface Events {
    'stats/report'(name: string, count: number): void
  }
}

export class StatsService extends Service {
  bump(name: string) {
    const next = 1 // 示例占位，实际代码会从当前计数计算下一个值
    this.ctx.emit('stats/report', name, next)
  }
}
```

监听方注册同名事件：

```ts
export function apply(ctx: Context) {
  ctx.on('stats/report', (name, count) => {
    console.log(`[stats] ${name} -> ${count}`)
  })
}
```

执行过程可以拆成三步：

1. 事件类型声明把事件名 `'stats/report'` 和参数 `(name: string, count: number)` 关联起来。
2. `emit` 发出该事件，并按声明传入参数。
3. 对应的 `on` 监听器收到这些参数并执行。

这里的 `declare module` 使用 TypeScript 的模块声明合并机制。它主要用于编译期类型检查，避免事件名拼错或传错参数。它不会在运行时自动创建事件，也不会保证一定有监听器。

事件名写成 `namespace/action` 是命名约定。事件系统内部可以把名称当作字符串处理，斜杠帮助开发者把相关事件归组，例如 `stats/report`、`chat/message`。它不是目录路径，也不意味着自动建立层级继承关系。

## `emit` 与 `parallel`：广播但是否等待

这两种模式都把同一事件交给多个监听器处理，通常不依赖监听器的返回值。区别在调用方是否等待监听器完成，以及监听器之间如何调度。

### `emit`：同步调用监听器，不等待异步完成

```ts
ctx.on('chat/message', (text) => {
  console.log('[日志] 记录消息：', text)
})

ctx.on('chat/message', (text) => {
  console.log('[统计] 消息字数：', text.length)
})

ctx.emit('chat/message', '你好，Cordis')
console.log('emit 已返回')
```

`emit` 会按监听器顺序同步调用回调。这里的“同步”指回调函数会在当前调用栈中被调用，不代表回调内部做的所有工作都是同步的。如果回调是 `async` 函数，它会立刻返回一个 Promise，`emit` 不会等待这个 Promise，也不会把它们汇总为结果。

因此，“说完就走”是对调用方的描述，不是说监听器没有运行。同步部分已经执行，异步部分则由监听器自己的 Promise 继续推进。

适合的场景是发出通知后，当前流程不需要根据监听结果决定后续动作，例如记录日志或触发非关键埋点。若后台工作失败必须反馈给调用方，单靠 `emit` 的等待语义不够，需要另行设计错误上报或改用会等待的调用方式。

### `parallel`：并发调用，等待监听器完成

```ts
ctx.on('task/run', async (name) => {
  await taskA(name)
  console.log('[任务 A] 完成：', name)
})

ctx.on('task/run', async (name) => {
  await taskB(name)
  console.log('[任务 B] 完成：', name)
})

await ctx.parallel('task/run', '并行任务')
console.log('监听器都已结束')
```

`parallel` 适合监听器彼此独立的情况。它们可以同时开始，调用方等待整体完成。假设 A 和 B 都需要约 100 毫秒，顺序运行大约要等待两段时间，并发运行通常只需等待较慢的一段以及调度开销。

文章展示的 Cordis 实现会收集异步结果，并在监听器出错时汇总错误为 `AggregateError`。调用方仍应通过 `try/catch` 处理 `parallel` 的失败：

```ts
try {
  await ctx.parallel('task/run', '并行任务')
} catch (error) {
  console.error('一个或多个监听器失败', error)
}
```

选择 `parallel` 的前提是这些任务不依赖彼此的执行顺序。若 B 必须使用 A 的结果，就不应把这两步当作独立广播任务。

### 对照

| 问题 | `emit` | `parallel` |
|---|---|---|
| 是否调用多个监听器 | 是 | 是 |
| 是否并发等待异步完成 | 否 | 是 |
| 是否用监听器返回值挑选结果 | 否 | 否 |
| 常见用途 | 通知、日志、非关键观察 | 并行执行多个必须完成的任务 |

### `once`：只关心下一次事件

`once` 注册一次性监听器。事件触发后监听关系自动移除，适合等待一次性状态变化，例如连接建立后进行初始化。

```ts
ctx.once('connection/ready', () => {
  initializeAfterConnection()
})
```

文章指出 `on` 与 `once` 会返回 disposer，且监听器会随插件卸载自动清理。disposer 可以用于提前解除监听。一次性监听器仍要考虑事件是否可能永远不发生，以及插件卸载时的资源生命周期。

## `serial` 与 `bail`：按顺序竞争处理

当同一请求可能由多个处理器处理，但只希望一个处理器接手时，可以使用竞争式分发。监听器按顺序询问，第一个给出“我处理”的有效结果者胜出。

### `serial`：异步逐个尝试

```ts
ctx.on('chat/intent', async (text) => {
  if (text.includes('天气')) {
    return 'weather'
  }
  return undefined
})

ctx.on('chat/intent', async (text) => {
  if (text.includes('时间')) {
    return 'time'
  }
  return undefined
})

const result = await ctx.serial(
  'chat/intent',
  '帮我查一下天气',
)

console.log(result) // 'weather'
```

`serial` 会等待第一个监听器结束，再决定是否询问第二个。天气监听器返回 `'weather'` 后，分发立即停止，时间监听器不会执行。

在文章描述的 Cordis 语义里，`null`、`false` 和 `undefined` 表示“没接单，继续问”。其他值都被当作有效结果。例如 `0`、`''`、`NaN` 也会触发停止，因为判定不是简单的 JavaScript truthy/falsy 检查。

如果所有监听器都返回这三种继续值，调用结果就是没有处理器给出结果，通常表现为 `undefined`。业务代码应明确处理这种情况。

常见用途包括异步意图识别、逐个查询数据源、按优先级尝试处理请求。注册顺序就是优先级的一部分，因此要让插件加载顺序清晰、可预测。

### `bail`：同步逐个尝试

```ts
ctx.on('chat/intent', (text) => {
  if (text.includes('天气')) return 'weather'
  return undefined
})

ctx.on('chat/intent', (text) => {
  if (text.includes('时间')) return 'time'
  return undefined
})

const result = ctx.bail('chat/intent', '现在的时间是几点')
console.log(result) // 'time'
```

`bail` 采用与 `serial` 相同的接单判定和短路顺序，但回调按同步方式执行，不等待 Promise。适用于所有监听器都能同步完成的判断。

不要把 `async` 监听器交给 `bail` 并期待它等待。`async` 函数返回 Promise，而 Promise 本身是一个对象，会被视为有效返回值，分发可能马上停止并把 Promise 交给调用方。需要异步判断时用 `serial`。

### 两种竞争模式的判定

可以把监听器返回值按下表理解：

| 返回值 | `serial` / `bail` 的含义 |
|---|---|
| `null` | 不处理，询问下一个 |
| `false` | 不处理，询问下一个 |
| `undefined` | 不处理，询问下一个 |
| 其他值，包括 `0` 和 `''` | 处理器接手，停止分发 |

这里的“接手”只表示事件分发停止并返回该值。后续业务工作是否已完成，要看监听器本身返回的是什么。

## `waterfall`：通过 `next()` 串联中间件

`waterfall` 适合多个处理层围绕一个核心操作工作的情况。每个监听器都可以在下游执行前做事、决定是否继续，并在下游返回后加工结果。

```ts
ctx.on('chat/reply', (text, next) => {
  const reply = next()
  return `【bot】${reply}`
})

ctx.on('chat/reply', (text, next) => {
  if (text.includes('敏感词')) {
    return '（内容已拦截）'
  }
  return next()
})

const reply = ctx.waterfall(
  'chat/reply',
  '你好啊',
  () => '你好，很高兴见到你',
)
```

这里最后一个函数是默认的内层行为。正常输入下，执行路径可以画成：

```text
外层监听器进入
  -> 内层监听器进入
    -> 默认回复函数
    <- 默认回复
  <- 内层返回
<- 外层加上署名并返回
```

结果会是 `【bot】你好，很高兴见到你`。这个调用过程像洋葱：进入时从外向内，结果返回时从内向外。

敏感词场景中，内层监听器直接返回拦截文案而不调用 `next()`。默认回复函数不运行，外层监听器仍会拿到拦截结果并按自己的逻辑处理。若外层给所有下游结果都加署名，最终结果也会带署名。

### `next()` 的两种用法

- 调用 `next()`：继续进入下一个监听器或默认函数。当前层可以取得它返回的结果并加工。
- 不调用 `next()`：截断后续链路，当前层直接提供结果。

观察型监听器若不打算拦截，就要调用 `next()`。例如：

```ts
ctx.on('chat/reply', (text, next) => {
  console.log('开始生成回复')
  const result = next()
  console.log('回复生成完毕')
  return result
})
```

遗漏 `next()` 会让后续监听器和默认行为都不运行。这往往是中间件 bug，而非单纯少了一步日志。

### `waterfall` 与竞争式短路的区别

- `serial` / `bail`：调用监听器后检查返回值。返回 `null`、`false`、`undefined` 才继续。
- `waterfall`：监听器是否继续由它有没有调用 `next()` 决定。返回值可以是加工后的结果，但判断机制不是“非空值就短路”。

这两种短路语义不能混为一谈。

### 一个重要的工程细节

`next()` 表示继续执行下游。中间件通常应按约定调用一次，并返回预期结果。重复调用 `next()` 可能导致下游逻辑重复执行，尤其当下游包含写操作时会造成重复副作用。具体 Cordis 版本对重复调用的行为应查看其实现或测试，不要依赖未明确约定的行为。

## 监听器执行顺序与 `prepend`

通常，监听器按注册顺序加入事件对应的列表。注册顺序会影响不同模式：

- 对 `emit`，影响同步调用顺序。
- 对 `parallel`，影响启动时的调用顺序，但异步任务的完成顺序由任务时长和调度决定。
- 对 `serial` 和 `bail`，先注册的监听器先获得处理机会，返回有效结果后后面的监听器不运行。
- 对 `waterfall`，顺序决定中间件的包裹层次，外层可以加工内层结果。

`prepend` 可以把监听器放到队首：

```ts
ctx.on('chat/message', normalListener)
ctx.on('chat/message', priorityListener, { prepend: true })
```

这样 `priorityListener` 会排在普通监听器之前。它适合确实需要先运行的拦截或优先处理逻辑，但会使行为依赖优先级插队。插件越多，队首逻辑越可能影响其他插件，因此最好把优先级作为明确设计，而非随手使用。

## 分发原理：共同的列表，不同的遍历方式

文章引用 Cordis `events.ts` 中的 `dispatch()` 作为共同入口。概念上，它完成以下工作：

1. 取出事件名称。
2. 从内部事件钩子表中找到该名称对应的监听器集合。
3. 按当前分发类型等条件筛选监听器。
4. 生成可调用的回调列表。

之后，各模式采用不同遍历方式。可以用伪代码表达：

```ts
// 示意代码，不是 Cordis 源码的逐字复制
emit:     for each listener -> call it, ignore return value
parallel: call listeners concurrently -> wait -> report collected failures
serial:   for each listener -> await result -> stop on handled result
bail:     for each listener -> call synchronously -> stop on handled result
waterfall: call current listener with next -> next enters downstream layer
```

所以“先找监听器，再决定怎么调用”是统一模型。具体源码细节可能随 Cordis 版本变化，文章提到的文件路径和实现片段应与正在使用的包版本核对。

`dispatch` 中的过滤也很重要。并不是给某事件注册的所有钩子在任何模式下都必然执行，监听器可能按分发类型或上下文条件筛选。阅读实际源码时，应同时看注册记录和 dispatch 过滤逻辑。

## 模式回顾与选择流程

可以按这个顺序判断：

```text
是否需要从监听器获得一个处理结果？
├─ 不需要
│  ├─ 不需要等待监听器完成 -> emit
│  └─ 需要等待全部完成     -> parallel
└─ 需要
   ├─ 处理器逐个竞争接单
   │  ├─ 同步处理 -> bail
   │  └─ 异步处理 -> serial
   └─ 多层中间件加工或拦截 -> waterfall
```

选型时还要检查几个实际条件：监听器是否彼此独立、是否存在异步操作、是否必须等待、返回值由谁解释、注册顺序是否确定、错误如何传播。

| 模式 | 调用策略 | 调用方等待 | 返回值作用 | 典型用途 |
|---|---|---|---|---|
| `emit` | 同步依序调用 | 不等待异步完成 | 忽略 | 通知、日志 |
| `parallel` | 并发调用 | 等待整体结束 | 不用于挑选处理者 | 独立并行任务 |
| `serial` | 顺序异步调用 | 每个监听器都等待到有结果或结束 | 第一个有效值胜出 | 异步处理器竞争 |
| `bail` | 顺序同步调用 | 同步完成 | 第一个有效值胜出 | 同步处理器竞争 |
| `waterfall` | 通过 `next()` 逐层进入和返回 | 取决于实现及回调形式 | 下游结果可被加工或截断 | 中间件、转换器、拦截器 |

## 本讲的核心结论

事件系统不只是一个 `emit` 广播函数。它提供多种分发语义，让调用方明确表达自己要通知、并行等待、依序竞争，还是运行一条中间件链。

- `emit` 侧重发出通知。
- `parallel` 侧重并发执行并等待完成。
- `serial` 和 `bail` 侧重第一个处理器接单。
- `waterfall` 侧重多个处理层共同加工一个流程。

选对模式能让插件协作意图更清楚，也能减少把异步等待、返回值和短路行为混在一起造成的问题。

## 与 DeepSeek Harness 的关系

这篇讲解讨论的是 Cordis 的事件系统、API 和分发实现。它适合用来理解 Harness 插件开发中可能使用的 Cordis 通信模式，但它本身没有逐段分析 DeepSeek Harness 主程序的具体事件调用点。

因此，阅读本篇可以掌握 `ctx.on`、`ctx.emit` 等 Cordis 概念；若要说明某个 Harness 功能具体在什么时候发出事件、哪些插件监听它、错误怎样处理，还需要沿着该功能对应的 Harness 代码继续追踪。

## 思考题详解

### 给 `waterfall` 再加一层表情包装

假设新增一个监听器：

```ts
ctx.on('chat/reply', (text, next) => {
  const reply = next()
  return `${reply} :)`
})
```

按原例的监听器注册顺序，第一层加署名，第二层负责过滤。若把表情监听器注册在它们之后，它会在默认回复之前进入，先调用 `next()` 取得默认回复，再加上 ` :)`。结果返回到署名层后，最终文本是 `【bot】你好，很高兴见到你 :)`。

若把表情监听器注册在最前面，它会成为外层，拿到后续链条已经加好署名的结果，再添加表情。最终文本仍然是 `【bot】你好，很高兴见到你 :)`，因为前缀和后缀这两种加工在这个例子里结果相同；但调用层级不同。如果把其中一层改成大小写转换、替换文本等会影响其他层输入或输出的处理，就能观察到顺序带来的差异。

对于拦截输入，第二层敏感词监听器不调用 `next()` 时，位于它内侧的监听器和默认回复都不会运行。若表情层在过滤层外侧，它仍可能加工拦截文案；若表情层在过滤层内侧，则会被跳过。这个练习的重点是观察链条位置和短路点。

### 调整 `serial` 中监听器的注册顺序

如果时间监听器被提前到天气监听器之前：

- 输入“帮我查一下天气”时，时间监听器返回 `undefined`，分发继续到天气监听器，最终由天气监听器接手。
- 输入“现在的时间是几点”时，时间监听器返回 `'time'`，分发立即停止，天气监听器不会执行。

只要两个监听器分别只识别自己的关键词，交换顺序不会改变这两个例子的结果。若一条输入同时匹配两个处理器，或处理器有重叠规则，顺序就会决定哪个处理器先获胜。

## 文档边界

本文是对章节内容的重新组织和解释，代码片段用于说明行为。它没有验证当前安装的 Cordis 版本，也没有对 DeepSeek Harness 主仓库进行事件调用点审计。需要落实到具体版本或功能时，应检查对应版本源码和实际调用链。
