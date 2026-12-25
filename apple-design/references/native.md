# Apple 原生界面

先看项目使用的框架、SDK、最低系统版本和已经采用的组件。优先构建系统组件版本，观察系统已经提供的样式和交互，再决定哪些地方值得定制。尊重用户的外观和辅助功能设置。

## 平台取舍

| 场景 | 导航与输入 | 排版和控件起点 |
| --- | --- | --- |
| iPhone | 先用单列层级导航，多目的地用标签栏。保留系统返回与边缘手势，常用操作容易够到，适配软键盘 | 正文常见默认 17 pt，触控区优先 44 × 44 pt |
| iPad | 按当前窗口宽度重排。侧栏、列表、详情可逐步合并。支持触摸、指针、键盘和多任务切换 | 正文常见默认 17 pt，触控区优先 44 × 44 pt，接入鼠标后仍可触控 |
| Mac | 充分使用菜单栏、快捷键、上下文菜单、工具栏、检查器和可调整列宽。处理窗口缩放及非活跃窗口 | 正文常见默认 13 pt，指针控件默认目标约 28 × 28 pt，紧凑工具用系统控件尺寸 |

这些是常见默认参考值。区分命中区域和图形尺寸，用平台的文字样式随设置缩放。避免将 pt 直接换成 CSS px。其他 Apple 平台需单独核对输入距离、焦点、命中范围与可用控件。

- 优先让内容在尺寸变化时重新排列。在侧栏的“收藏”中选中一张照片后，缩窗时仍显示该照片，返回仍能回到原来的收藏位置。用稳定标识保存选择、导航路径、草稿和滚动位置。
- 全幅图像或背景可延伸到边缘，确保关键文字、输入、工具与可选对象在安全区域内。折叠或隐藏栏位时避免留下双份边距。
- 在辅助字号下将左右行变成上下行，图标与正文同步适配。允许主要信息多行展示。优先换行或重排，避免靠缩小字体或裁字维持原布局。

## 选择框架中的真实构件

| 任务 | SwiftUI | UIKit / AppKit |
| --- | --- | --- |
| 导航 | `NavigationStack`、`NavigationSplitView`、`TabView`，按模型管理选择。适用时用 `.sidebarAdaptable` | `UINavigationController`、`UISplitViewController`、`UITabBarController` 或 `NSSplitViewController` |
| 顶部操作与搜索 | `.toolbar`、`ToolbarItem`、`.searchable`，给系统提供操作语义和摆放意图 | 使用系统栏、`UIBarButtonItem`、`UISearchController` 或 `NSToolbar`、`NSSearchField` |
| 内容与设置 | `List`、`Form`、`Section`、`Toggle`、`Picker`、`TextField`、`SecureField`。按需用 `Table` | 采用标准列表、集合、表格与输入控件，保留键盘和辅助技术行为 |
| 呈现与确认 | `.sheet`、`.confirmationDialog`、`.alert`，指明取消和破坏性操作的角色 | 用系统面板、表单或警告，避免自行模拟焦点、返回和关闭逻辑 |
| 文字与色彩 | `.font(.body)`、`.headline`、`.foregroundStyle(.secondary)`、`.tint` 与资源目录中的自适应色 | UIKit 采用 `UIFont.preferredFont(forTextStyle:)`、`adjustsFontForContentSizeCategory`、`UIColor.label`，AppKit 采用系统字体与 `NSColor.labelColor` |

保持项目的最低版本。逐个确认 API 可用性。新框架能力需要相符的编译 SDK 和运行时版本检查。老版本回退到已有的原生导航和语义表面。不能编译时说明未验证的目标，不宣称模拟器测试通过。

## 材质决策

1. 先用目标 SDK 构建并检查标准栏位、弹层与控件。检查既有自定义背景、模糊、遮罩或手工内边距是否与系统重复。只移除实际造成遮挡和重复的部分。
2. 如果对象是正文、消息气泡、数据行、表单区或内容卡片，优先用系统背景、分组、间距或合适的普通材质。在媒体上浮动的控制条等功能层才考虑 Liquid Glass。让系统负责滚动边缘的可读性和交互变化。
3. 自定义浮动操作优先用标准按钮样式。确需自定义形状时再看 `glassEffect(_:in:)`，在内容、尺寸和内边距确定后应用。对多个邻近并需协调变化的自定义控件考虑 `GlassEffectContainer`。不要给系统玻璃栏中的每个图标再铺玻璃。
4. 常规用途选 regular。仅当背景以丰富媒体为主、允许压暗画面、前景是醒目明亮的控件时考虑 clear，保证局部对比度。避免在同一组混用两种变体。考虑增加对比度、减少透明度、减少动态效果和用户调整材质后的外观。
5. 用统一的符号和文字传达状态。Apple 原生端优先用合适的 SF Symbols，按部署版本核对符号名、方向、字重和可用性。用有语义的 `Label` 给纯图标操作命名，避免重复朗读。仅在状态有意义时切换填充或颜色。

## 深入核对

- 平台与布局可查 [iOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ios)、[窗口](https://developer.apple.com/design/human-interface-guidelines/windows)、[macOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos)、[布局](https://developer.apple.com/design/human-interface-guidelines/layout)、[字体排印](https://developer.apple.com/design/human-interface-guidelines/typography) 和 [辅助功能](https://developer.apple.com/design/human-interface-guidelines/accessibility)。
- 材质与形状可查 [Materials](https://developer.apple.com/design/human-interface-guidelines/materials)、[Meet Liquid Glass](https://developer.apple.com/videos/play/wwdc2025/219/)、[系统设计](https://developer.apple.com/videos/play/wwdc2025/356/) 和 [自定义玻璃视图](https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views)。
- 具体实现可查 [SwiftUI](https://developer.apple.com/videos/play/wwdc2025/323/)、[UIKit](https://developer.apple.com/videos/play/wwdc2025/284/)、[AppKit](https://developer.apple.com/videos/play/wwdc2025/310/)、[SwiftUI 更新](https://developer.apple.com/videos/play/wwdc2026/269/) 和 [SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols)。
