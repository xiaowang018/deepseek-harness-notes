# DeepSeek Harness 学习笔记

这里整理 DeepSeek Harness 相关概念和实践的 Markdown 讲解文档。

## 从零开始

[DeepSeek Harness 新手分章教程](tutorial/README.md)按 24 章组织。每章只有一个可自测的目标，配有术语解释、一步步走读、常见误区和参考答案。第一次读可以直接从[开篇：第一次看懂 Agent](tutorial/00.md)开始，无需安装或配置模型。

## 参考笔记

- [DeepSeek Harness 全课程逐节详解](DeepSeek-Harness全课程逐节详解.md) 覆盖开篇词、第 01—21 讲、结束语与结课测试说明，按原文实质小节展开机制、代码执行过程、示例与思考题。
- [第 03 讲逐节详解](03-Cordis事件系统五种分发模式-逐节详解.md) 单独阅读 Cordis 事件系统的详细讲解。
- [Cordis 事件系统：五种分发模式详解](Cordis%E4%BA%8B%E4%BB%B6%E7%B3%BB%E7%BB%9F%E4%BA%94%E7%A7%8D%E5%88%86%E5%8F%91%E6%A8%A1%E5%BC%8F%E8%AF%A6%E8%A7%A3.md)：介绍 `emit`、`parallel`、`serial`、`bail` 和 `waterfall` 的执行语义与适用场景，并说明 Cordis 事件系统与 DeepSeek Harness 插件开发的关系。

## 说明

本仓库用于保存学习整理的讲解笔记。文档中引用的 API 和实现细节以对应项目版本为准。
