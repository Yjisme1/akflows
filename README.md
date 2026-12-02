# AKFlows

> 本地优先的 AI 工作流与智能办公桌面应用：可视化编排重复工作，AI 直接改 Word / Excel / PPT / PDF，数据留在本机，内网与离线环境可用。

[官网](https://akflows.cn/) · [文档中心](https://akflows.cn/docs) · [更新日志](https://akflows.cn/changelog) · [问题反馈](https://akflows.cn/feedback) · [隐私政策](https://akflows.cn/privacy)

当前版本：**v0.1.11**

---

## 这是什么

AKFlows 把「可视化工作流编排」「智能体自动化」「办公文档处理」「桌面与浏览器操控」整合进同一个桌面应用，面向**离线 / 弱网环境**、**内网办公**与**非技术用户**。

- **数据本地优先**：工作流、文档、知识库与记忆保存在本机，断网可用。
- **模型自由接入**：支持 Ollama 本地模型完全离线运行，也支持兼容 OpenAI 接口的云端模型。
- **国产化适配**：提供 macOS、Windows、麒麟 Kylin V10+ / UOS 与 Linux 安装包。
- **文档 AI 编辑**：Word / Excel / PPT / PDF / WPS 原生解析与修改，改动以绿底新增、红底删除逐条呈现，可逐条采纳或拒绝。

---

## 核心能力

### 1. 可视化工作流编排
拖拽式画布，节点、连线与实时属性配置；支持并行 / 串行、条件分支、循环、延迟、重试、错误处理与运行中止；支持手动运行、逐步调试、导入导出与多端同步。

### 2. 智能体与 MCP 工具
函数调用与 ReAct 双模式执行；内置 12 类 MCP 工具域（文件、数据、文本、网络、搜索、浏览器、系统、代码检查、模型交互、模型管理、会话、工作流），可接入自定义 MCP 服务器；支持技能沉淀与长短期记忆。

### 3. Office 文档 AI 编辑
覆盖 Word（.docx/.doc/.wps）、Excel（.xlsx/.xlsm/.xls/.et）、PPT（.pptx/.ppt/.wpp）、PDF、图片、HTML、Markdown 与纯文本；AI 修改后以差异视图呈现，逐处接受或拒绝，确认后统一落盘。

### 4. 桌面与浏览器自动化
应用发现 / 启动 / 关闭、窗口与进程管理；语义级 UI 自动化（macOS Accessibility / Windows UIAutomation）；鼠标键盘、剪贴板、截图与 OCR；内置浏览器面板支持导航、点击、输入、截图与内容抓取。

### 5. 知识库与记忆库
文档上传 → 切分 → 向量化 → 检索问答，支持语义搜索、关键词搜索与混合检索；知识库与记忆按用户隔离。

### 6. 协同与远程
局域网多人协同、远程工作区、手机远程控制电脑桌面；支持断线重连与离线合并。

### 7. 代码编辑与终端
Monaco + CodeMirror 双引擎代码编辑器、内联 Diff 审阅、LSP 语言服务与内嵌终端。

---

## 支持平台

| 平台 | 安装包 |
| --- | --- |
| Windows 10 及以上（x64） | [AKFlows_0.1.11_x64.exe](https://download.akflows.cn/download/AKFlows_0.1.11_x64.exe) |
| macOS（Apple 芯片） | [AKFlows_0.1.11_arm64.dmg](https://download.akflows.cn/download/AKFlows_0.1.11_arm64.dmg) |
| macOS（Intel） | [AKFlows_0.1.11_x64.dmg](https://download.akflows.cn/download/AKFlows_0.1.11_x64.dmg) |
| 麒麟 Kylin V10+ / UOS / Linux | [前往官网下载](https://akflows.cn/) |
| Windows 离线模型包（Ollama + 大模型 + 嵌入模型） | [akflows-llm-offline-windows-x64-local.zip](https://download.akflows.cn/download/akflows-llm-offline-windows-x64-local.zip) |

**系统要求**：最低 4 GB 内存（推荐 8 GB 及以上），至少 500 MB 可用磁盘；本地离线推理建议使用离线模型包。

---

## 快速开始

1. 从上方表格或[官网](https://akflows.cn/)下载对应平台安装包并安装。
2. 首次启动按向导设置管理员密码（至少 8 位）。
3. 打开「设置 → AI 模型」：添加 Ollama 本地模型（完全离线），或填写兼容 OpenAI 接口的云端模型。
4. 新建工作流，拖入节点并连接，点击运行；也可以直接在对话中让 AI 处理文档。
5. 更多说明见[文档中心](https://akflows.cn/docs)。

---

## 常见问题

**必须联网才能用吗？**
不是。安装离线模型包并接入 Ollama 后，工作流、问答与文档处理可完全离线运行；首次激活与模型下载需要联网。

**数据会传到官方服务器吗？**
不会。工作流、文档、知识库与记忆默认保存在本机；使用内网服务器模式时保存在你自己的服务器。

**支持哪些办公文档？**
Word（.docx/.doc/.wps）、Excel（.xlsx/.xlsm/.xls/.et）、PPT（.pptx/.ppt/.wpp）、PDF、图片、HTML、Markdown、纯文本，以及 30 余种代码文件。

**支持麒麟 / 信创环境吗？**
支持麒麟 Kylin V10+ 与 UOS，同时提供 macOS、Windows 与 Linux 安装包。

**这个仓库包含源代码吗？**
不包含。本仓库仅用于发布产品说明与安装入口，源代码不随本仓库发布。

---

## 链接

- 官网：https://akflows.cn/
- 文档中心：https://akflows.cn/docs
- 更新日志：https://akflows.cn/changelog
- 问题反馈：https://akflows.cn/feedback
- 隐私政策：https://akflows.cn/privacy
- 站点地图：https://akflows.cn/sitemap.xml

---

## 说明

本仓库仅用于发布 AKFlows 的产品信息、下载入口与版本说明，**不包含源代码**。

安装包与文档的版权归 AKFlows 所有；商业使用与分发请先阅读官网公布的协议条款或联系官方。

© 2026 AKFlows. All rights reserved.
