# Tech-Summarize 简体中文版

这是 SillyTavern 扩展 [Tech-Summarize](https://github.com/luisbrandao/Tech-Summarize) 的简体中文界面版本，基于上游 **v1.3.1**。

## 功能
- 将摘要拆分为三个独立分区：人物、事件与剧情、世界观与设定。
- 可分别总结单个分区，也可一键总结全部分区。
- 支持恢复上一版分区摘要。
- 支持经典、原始提示词及独立连接配置等总结方式。
- 原始/连接配置模式可仅处理上次摘要之后尚未总结的消息，逐段推进摘要进度。
- 支持自定义总结提示词、注入模板、注入位置和深度。

## 安装
在 SillyTavern 的扩展安装界面中，粘贴本仓库地址：

`https://github.com/hoggerxu/Tech-Summarize-zh-CN`

也可使用 Git 仓库安装地址：

`https://github.com/hoggerxu/Tech-Summarize-zh-CN`

## 使用
安装后在扩展设置中找到“Tech-Summarize（分段总结）”。点击“总结全部”可依次更新人物、事件与剧情、世界观与设定三个分区；也可以点击各分区标题旁的按钮单独总结。

如果希望后续只总结上次总结之后新增的消息，请选择“原始模式”或“连接配置（非阻塞）”模式。经典模式会按其设计重新总结整个聊天，不适用于只处理新增消息的需求。

## 说明
界面文字、默认提示词和说明文档已翻译为简体中文。为保证与 SillyTavern 及原扩展兼容，内部程序标识、设置键、宏名称、斜杠命令参数仍保留英文。核心功能逻辑沿用上游版本。

上游项目：<https://github.com/luisbrandao/Tech-Summarize>
