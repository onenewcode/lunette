# Lunette 架构约束

状态：规范性文档。任何实现、提交和评审都必须遵守本文。

## 1. 项目定位

Lunette 是一个用 MoonBit 主导开发的跨平台原生 GUI 框架。目标是提供类似
Native Shell（NSH）的应用模型：

- 用统一的状态、视图树和组件模型编写应用；
- 在 macOS、Windows、Linux 上使用原生窗口和系统文本/输入能力；
- 同一套核心逻辑可以在没有显示器的环境里完整运行；
- Headless、确定性执行和可回放诊断是第一等级能力，不是测试附属品。

## 2. 语言与绑定边界

1. 应用模型、状态管理、视图树、布局、事件分发、命中测试、焦点、绘制指令、
   Headless 模拟和测试工具必须用 MoonBit 实现。
2. 允许在确实无法由 MoonBit 直接访问的操作系统能力处引入少量绑定代码：
   窗口创建、系统事件循环、帧呈现、原生输入、输入法、系统文本/字体、
   剪贴板和辅助功能。
3. 绑定代码只能是薄适配层，负责 ABI 转换、句柄管理和回调转发。禁止在
   绑定层实现布局、控件、样式、焦点、状态机或应用逻辑。
4. MoonBit 是框架和应用的默认语言。只有经过设计文档明确记录的原因，才允许
   增加新的语言、依赖或运行时。
5. 不允许把浏览器引擎、第二套 UI 运行时或大型第三方 GUI 框架作为隐式依赖。
   需要 WebView、GPU 渲染器或系统 UI 工具包时，必须作为可选后端显式引入。

## 3. 分层与依赖方向

```text
Application
  View / State / Update
        |
Lunette core（纯 MoonBit）
  geometry / layout / event / focus / hit test / paint commands
        |
Renderer contract（纯 MoonBit）
        |
Backend contract（纯 MoonBit）
  window / clock / input / text / clipboard / accessibility
        |
Host bindings（最小平台适配）
  AppKit / Win32 / GTK 4 / Web / Headless
```

- `core` 不依赖任何平台绑定，必须能在 `wasm`、`wasm-gc`、`js`、`native`
  上编译和测试。
- `headless` 只依赖纯 MoonBit `core`，不得依赖窗口后端。
- 平台 host 只实现 `Backend` 契约，不得反向侵入 `core`。
- 平台相关代码必须放在独立的 host 包中，通过构建配置隔离。

## 4. 核心抽象

框架必须围绕以下稳定抽象组织，而不是围绕某个平台 API 组织：

- **View / Element**：声明式界面树，可被测量、布局、比较和序列化。
- **State / Update**：状态变化是显式的，事件处理后生成新的视图与绘制指令。
- **Layout**：确定性的盒子布局，输入尺寸和约束后输出稳定矩形。
- **Event**：指针、键盘、文本、滚轮、缩放、关闭等统一事件模型。
- **Focus / Hit test**：焦点和命中测试由核心统一实现，平台只提供原始输入。
- **Paint command**：与后端无关的绘制列表，供 CPU、GPU、Canvas 或录制器消费。
- **Frame clock**：时间、动画和帧调度是显式输入，不依赖隐式全局状态。
- **Diagnostics**：错误、事件轨迹、布局结果和绘制列表均可检查、可录制。

## 5. 渲染与文本

- 核心只产生与后端无关的绘制指令；具体光栅化、GPU 命令和平台纹理属于渲染后端。
- 文本度量、换行、光标和选区语义属于核心契约；系统字体整形和字形读取可以作为
  平台服务提供。
- 平台差异必须通过 `TextService` 等契约表达，不得在组件代码里散落平台分支。
- 必须支持高 DPI 和逻辑像素/物理像素的明确分离。

## 6. 事件循环与并发

- 系统事件循环只负责等待和派发原始系统事件；MoonBit 核心负责解释事件、更新状态
  和生成帧。
- 长任务、异步 IO 和定时器应与 MoonBit 异步能力集成，不阻塞 GUI 主循环。
- 后台线程不得直接修改 UI 状态；跨线程结果必须通过明确的队列或消息回到主循环。
- 从外部线程回调到 MoonBit 的接口必须记录所有权和线程约束，禁止未定义的引用
  计数操作。

## 7. 平台范围

第一阶段只要求：

- macOS 原生窗口后端；
- Headless 后端；
- 纯 MoonBit core 和统一 Backend 契约。

Windows、Linux、Web、移动端和 GPU 渲染后端属于后续扩展。每个新增平台必须复用
同一套 core 和 headless 测试，不得复制一套独立的 UI 逻辑。

## 8. 兼容性与变更

- 公共 API、事件语义、布局结果和 Headless 快照属于兼容性契约。
- 破坏性变更必须同步更新文档、迁移说明和测试。
- 不允许通过放宽断言、删除测试或修改 golden 来掩盖行为回归。

