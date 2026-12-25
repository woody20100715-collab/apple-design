# Apple Design

一个为 Codex 编写的中文 UI 设计技能。让产品官网突出核心卖点，让工具界面直接进入工作状态，让原生应用保留用户熟悉的操作。它会沿用项目的品牌与组件，并根据设备、输入方式和信息密度选择布局。

[设计规则](apple-design/SKILL.md) · [Web 样式](apple-design/assets/apple-design.css) · [原生应用](apple-design/references/native.md) · [交付检查](apple-design/references/review.md)

## 安装

在 Codex 中发送以下请求。

> $skill-installer 请从 https://github.com/woody20100715-collab/apple-design/tree/main/apple-design 安装 Apple Design。

也可以[下载仓库](https://github.com/woody20100715-collab/apple-design/archive/refs/heads/main.zip)并解压，把包含 `SKILL.md` 的内层 `apple-design` 文件夹放入以下任一位置。已有同名技能时，请先比较内容，以免覆盖本地修改。

| 使用范围 | 目标目录 |
| --- | --- |
| 当前用户的项目 | `~/.agents/skills/apple-design/` |
| 单个项目 | `<项目根目录>/.agents/skills/apple-design/` |

在 Codex 中用 `/skills` 查找 Apple Design。已允许自动匹配，需明确启用时在请求里写 `$apple-design`。关于发现与安装机制，见 [Codex 技能文档](https://developers.openai.com/codex/skills/)。

## 试一试

**改造已有 Web 界面**

> $apple-design 优化模型设置页。保留现有品牌色、表单校验和保存逻辑。让用户看得出上次测试的是哪个地址，连接超时后可以保留输入并重试。检查手机宽度、深色模式和键盘操作。

**设计原生应用**

> $apple-design 为 iPhone 和 iPad 设计一款照片收藏工具。宽屏显示相册与照片，缩窗后保留当前选择。给出 SwiftUI 实现和取消收藏后的撤销流程。

**评审产品官网**

> $apple-design 评审当前官网首屏。找出最影响访客理解产品的三个问题，按影响排序，给出可直接替换的文案和布局建议。先不改代码。

## 技能包含什么

| 资源 | 用途 |
| --- | --- |
| [场景与交互](apple-design/references/patterns.md) | 为官网、编辑器、订单、配置和搜索选择导航、主操作与反馈 |
| [Web 实现](apple-design/references/web.md) | 处理字号、断点、安全区和触控，按需引入有独立作用域的 CSS |
| [原生界面](apple-design/references/native.md) | 在 SwiftUI、UIKit 和 AppKit 中选择系统控件、适配窗口并使用 Liquid Glass |
| [检查清单](apple-design/references/review.md) | 检查对比度、焦点、放大文字、窄屏布局及错误恢复 |

无需额外运行时依赖。CSS 可选，样式限定在 `[data-ad]` 容器内。已有设计系统的项目可以只采用设计建议。正文和内容列表优先保持清晰稳定，半透明材质主要用于确有层级需要的悬浮导航和工具栏。

## English

Apple Design is a Chinese-language Codex skill for Apple-inspired websites, web apps and native interfaces. It covers responsive layouts, platform conventions, interaction states and accessibility. Install the inner `apple-design` folder in `~/.agents/skills/` or your project’s `.agents/skills/` directory. Mention `$apple-design` to invoke it explicitly.

## 来源与许可

参考 [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)、[WWDC 设计讲解](https://developer.apple.com/videos/play/wwdc2026/250/) 和 [WCAG 2.2](https://www.w3.org/TR/WCAG22/)。各专题末尾提供进一步阅读链接。网页中的尺寸、色值和动效参数是可调整的项目建议。

这是独立社区项目，与 Apple Inc. 无隶属或赞助关系。仓库中的原创指令、文档和 CSS 使用 [MIT 许可证](LICENSE)。第三方资料及商标归各自权利人所有。
