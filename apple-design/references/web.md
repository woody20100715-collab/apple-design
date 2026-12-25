# Web 实现

保留正常网页行为，包括链接、历史记录、滚动、文本选择、查找、缩放和键盘导航。用 Apple 的层级、控制感与素材质量指导网页，避免在页面里伪造系统外壳。

## 先决定密度和构图

以下尺寸是可调整的 Web 设计起点，不代表 Apple 官方数值。若项目已有合理规范，直接沿用。

| 决策 | 工具与应用 | 官网与展示 |
| --- | --- | --- |
| 内容宽度 | 由列表、侧栏和主任务的最小可用宽度决定。表单常用 32–42rem，数据表可占满可用空间 | 主体可从 64–78rem 起步。媒体可铺满，正文单独限宽 |
| 标题 | 复杂工具页用 1.25–2rem，避免第一屏只剩欢迎语 | 试用 `clamp(2.25rem, 6vw, 5rem)`，用实际文案校正换行。层级中只保留一个最大的标题 |
| 正文 | 从 1–1.0625rem 起，行高约 1.45–1.65。次要信息通常 0.875–0.9375rem | 正文从 1.0625–1.25rem 起，拉开章节距离。用一行具体事实替换堆叠的口号 |
| 间距 | 以 4、8、12、16、24、32 CSS px 对应的相对值试排。行内紧、分组间松 | 让主视觉与标题构成一组，章节按内容节奏拉开，窄屏收紧节间距 |
| 圆角 | 小控件约 8–12px，独立分组约 14–20px。连续表格行共享外轮廓 | 优先让图片本身建立构图，按裁切、版心和周边元素选择直角或圆角 |

- 使用内容决定的断点、CSS Grid、Flex 与容器查询。给可压缩列设置 `minmax(0, 1fr)` 或 `min-inline-size: 0`。当关键操作开始挤压时，允许工具换行或把低频操作收进菜单。禁止用全局隐藏溢出来掩盖问题。
- 在窄屏放大文字后，水平标签与输入改成上下排列。长网址、代码和模型标识符局部使用 `overflow-wrap: anywhere`。中文指定正确的 `lang`，保留自然字距和行首行尾标点规则。避免手动断行绑定某个设备宽度。表单、标签和搜索框位于网格内时也要能收缩，保证图标在字号放大后仍相对输入框居中。数字比较用等宽数字和一致的小数精度。
- 先用系统字体或项目已获授权的字体。复用同一图标集的 SVG，保持笔画与文字视重匹配。不打包 Apple 字体、SF Symbols 导出图、产品宣传图或商标。装饰图从无障碍树中隐藏，内容图提供有意义的替代文字。
- 给图片明确比例和尺寸，按画面焦点做响应式裁切，保留产品最能解释用途的部分。首屏主视觉避免懒加载，屏外重资源按需加载。避免靠滚动劫持、持续视差或强制等待展现信息。

## 可选 CSS 的接法

按需将 `assets/apple-design.css` 中的片段复制到项目或映射到现有主题。不要把技能目录的绝对路径写入产品。样式在单个 `[data-ad]` 根节点下生效，不要嵌套作用域。若库将弹层渲染到根节点外，给独立容器同步主题或调整挂载点。

```html
<section data-ad lang="zh-CN" aria-labelledby="models-title">
  <header class="ad-bar">
    <h2 id="models-title">模型</h2>
    <button type="button" class="ad-button" data-kind="primary">添加模型</button>
  </header>
  <div class="ad-row">
    <div>本地模型</div>
    <span class="ad-secondary">未测试</span>
  </div>
</section>
```

这个片段只演示样式用法。把按钮接入真实的添加流程，替换示例数据，按项目规范设置布局与标题边距。

- 默认跟随系统主题，项目有主题选择器时在根节点使用 `data-appearance="light"` 或 `"dark"`。替换强调色时一并检验链接、聚焦描边、按钮前景、悬停色和两种主题。`--ad-line` 仅用于装饰分隔，关键输入边界用 `--ad-boundary`。
- 使用 `.ad-button` 搭配原生按钮，默认是次要操作。`data-kind="primary"` 表示主操作，`data-kind="danger"` 表示危险操作，语义和确认由业务实现。`.ad-link` 用于链接。`.ad-field` 需要可见标签。错误用 `.ad-error` 并把信息关联到输入，更新 `aria-invalid`。
- 只有浮动导航或工具栏需要时才给 `.ad-bar` 添加 `data-glass`。CSS 只能近似半透明效果。默认实色，浏览器明确支持效果和偏好查询时才增强。根节点加 `data-solid` 随时关闭。避免整屏滤镜、模糊动画和多层叠加。
- 固定栏需给内容留出实际占用空间和焦点滚动余量。若页面确实延伸至屏幕边缘，处理 `viewport-fit=cover` 和 `env(safe-area-inset-*)`。底部内距可用 `max(1rem, env(safe-area-inset-bottom, 0px))`，注意横屏侧边与输入法。优先让布局自然挤开内容。
- 对小范围反馈可从 120–180ms 起步，面板切换可试 200–320ms。只动画能解释动作的属性，允许连续操作打断过渡。减少动态效果时取消缩放、位移、视差和自动滚动，仍显示选中、进度和完成状态。样式片段只负责自带按钮，其余动效另行适配。

## 核对资料

- 视觉与语义可查 [色彩](https://developer.apple.com/design/human-interface-guidelines/color/)、[深色模式](https://developer.apple.com/design/human-interface-guidelines/dark-mode)、[动效](https://developer.apple.com/design/human-interface-guidelines/motion)、[字体](https://developer.apple.com/fonts/) 和 [中文排版需求](https://www.w3.org/TR/clreq/)。
- 浏览器行为可查 [WebKit 安全区](https://webkit.org/blog/7929/designing-websites-for-iphone-x/)、[背景滤镜](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter)、[减少透明度](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-transparency)、[减少动态效果](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion) 和 [强制颜色](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/forced-colors)。
