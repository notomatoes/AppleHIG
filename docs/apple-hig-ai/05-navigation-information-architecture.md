# 05. Navigation and Information Architecture

> 目标：让 AI 选择正确的 Apple 平台导航结构。

## 导航原则

规则：

- 导航反映内容结构，不承担普通操作。
- 顶级区域要稳定，不随状态随意消失。
- 当前所在位置必须清楚。
- 深层路径要可返回。
- 搜索是查找内容，不是代替信息架构的垃圾桶。

## Tab Bar

适用：

- 少量顶级区域。
- 用户需要频繁切换。
- 每个区域有独立导航状态。

规则：

- Tab 用于导航，不用于执行动作。
- 不隐藏或禁用 Tab；空内容应解释原因。
- 默认控制在少量 Tab，避免 More/Overflow。
- 每个 Tab 都要有短标签，优先单词。
- 图标优先使用 SF Symbols，选中态清楚。
- Badge 只用于关键新信息，不做营销红点。

平台差异：

- iOS：Tab Bar 通常在底部，浮在内容上。
- iPadOS：Tab Bar 可在顶部，也可转换为 Sidebar。
- visionOS：Tab Bar 垂直固定在窗口 leading 侧。
- watchOS：不使用 Tab Bar。

## Sidebar

适用：

- 内容层级较深。
- 集合、文件夹、项目、频道、设置等结构。
- iPadOS、macOS、visionOS 的复杂应用。

规则：

- Sidebar 承载主要分区或集合。
- 选中项要清楚。
- 不把临时操作塞进 Sidebar。
- iPadOS 窗口变窄时可折叠或转换。

## Navigation Stack

适用：

- 从列表进入详情。
- 层级递进任务。
- iPhone 上常见内容浏览。

规则：

- 每个层级标题清楚。
- 返回行为可预测。
- 不用深到迷路的层级；复杂结构考虑 Tab 或 Sidebar。
- 详情页主操作放在内容语境内或 Toolbar。

## Search

规则：

- 内容集合大或用户明确需要查找时提供搜索。
- Search Field 文案说明搜索范围。
- 搜索结果要及时反馈。
- 无结果状态提供改进建议。
- 不用搜索掩盖糟糕分类。

## Modal Navigation

规则：

- Modal 用于临时、自包含、需要明确完成或取消的任务。
- 不在 Modal 中塞入完整 App 结构。
- Sheet 中必须有清楚关闭、取消或完成路径。
- 破坏性或高风险动作不应被主按钮视觉掩盖。

## AI 导航选择流程

1. 先列出顶级信息域。
2. 判断用户是否需要频繁横向切换。
3. 判断是否存在深层集合或文件夹。
4. 判断平台是否大屏或多窗口。
5. 选择 Tab、Sidebar、Navigation Stack 或组合。
6. 再补充 Search、Toolbar、Modal。

## 输出要求

AI 输出导航方案时必须包含：

- 顶级导航项。
- 每个导航项的职责。
- 子层级关系。
- 返回、关闭、取消路径。
- 搜索入口和结果状态。
- iPhone、iPad、Mac 的差异策略。

