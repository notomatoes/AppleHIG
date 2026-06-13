# Apple HIG AI Design Guide

> 用途：把 Apple Human Interface Guidelines 转译为后续 AI 生成界面、评审界面、改进界面时可直接引用的设计指引。

## 使用方式

根据任务选择模块，不要一次性把所有文件塞进提示词。推荐组合：

- 做 iPhone/iPad App 首屏：`00-design-principles.md` + `01-platform-guidelines.md` + `03-layout-typography-color.md` + `05-navigation-information-architecture.md` + `11-review-checklist.md`
- 做组件库或 Design System：`03-layout-typography-color.md` + `04-icons-images-branding.md` + `06-components.md` + `10-ai-design-prompt-rules.md`
- 做复杂流程：`00-design-principles.md` + `08-patterns-workflows.md` + `02-accessibility-inclusion.md`
- 做 visionOS/空间体验：`01-platform-guidelines.md` + `07-inputs-interactions.md` + `09-media-data-immersive.md`
- 做设计评审：`10-ai-design-prompt-rules.md` + `11-review-checklist.md`

## 模块地图

- `00-design-principles.md`：Apple 设计总原则，作为所有决策的上层判断。
- `01-platform-guidelines.md`：iOS、iPadOS、macOS、watchOS、tvOS、visionOS、Games 的平台差异。
- `02-accessibility-inclusion.md`：无障碍、包容性、动态字体、对比度、运动减少、多输入方式。
- `03-layout-typography-color.md`：布局、层级、字体、颜色、深色模式、Liquid Glass 使用规则。
- `04-icons-images-branding.md`：App Icon、SF Symbols、图像、品牌表达。
- `05-navigation-information-architecture.md`：导航结构、Tab、Sidebar、Search、信息架构。
- `06-components.md`：按钮、表单、菜单、Sheet、Alert、状态与系统组件。
- `07-inputs-interactions.md`：手势、键盘、指针、Apple Pencil、遥控器、空间输入。
- `08-patterns-workflows.md`：启动、引导、加载、反馈、设置、账号、通知、撤销重做。
- `09-media-data-immersive.md`：图表、音频、视频、触感、直播、沉浸式体验。
- `10-ai-design-prompt-rules.md`：给 AI 的硬约束提示词规则。
- `11-review-checklist.md`：设计检查清单。
- `sources.md`：官方来源索引。

## 总体原则

AI 生成 Apple 平台界面时，优先级如下：

1. 先服务人的任务，再服务视觉风格。
2. 先使用系统组件和平台惯例，再定制。
3. 先保证清晰、可访问、可恢复，再追求惊喜。
4. 先适配平台、屏幕、输入方式，再考虑品牌表达。
5. 任何视觉装饰都必须有信息、层级、反馈或情绪目的。

## 禁止用法

- 不要把 iOS 设计强行套到 Android、Web 或桌面上。
- 不要为了“高级感”牺牲可读性、点击区域、对比度和系统习惯。
- 不要用大量自定义控件替代系统控件，除非产品目标明确需要。
- 不要把颜色作为唯一状态提示。
- 不要把 Onboarding 当成广告页或说明书。
- 不要让 AI 生成只有氛围、没有任务路径的界面。

