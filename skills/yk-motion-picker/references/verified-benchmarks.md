# 已验证手感基准

这 6 项是 yokry 在真实原型里确认过的组件手感。新建或改版 Web 项目时按这里的规格实现，不要退回到更简陋的默认交互。

全局运动默认值来自品味档案：

- `--ease-active: cubic-bezier(0.22, 1, 0.36, 1)`
- `--duration-base: 260ms`
- spring：`dampingRatio 0.78`，`response 0.36`

若用户档案里改了曲线或时长，以档案为准，但下面的交互结构不要改。

## 1. `metric-card-spotlight-tilt-drawer`

用于 KPI / 指标卡。

- 指针跟随的径向聚光，光源坐标写在卡片局部 CSS 变量上。
- 轻微 3D 倾斜：`rotateX/Y` 幅度不超过 `±4.5deg`，同时 `translateY(-3px)`。
- 顶部有一条强调色扫光。
- 点击时出现涟漪，并重播数字加载。默认变体是 `number-loading: b`，带呼吸点。
- 卡片下方用 `grid-template-rows: 0fr → 1fr` 展开详情抽屉，不要用 `height` 动画硬撑。

## 2. `modal-entry-button-origin-flip`

用于从按钮打开的对话框。默认变体 `modal-entry: a`。

- 打开时用触发按钮的 `getBoundingClientRect()` 做 FLIP，从按钮原位放大到对话框。
- 关闭时必须重新测量触发按钮，沿 `--ease-active` 飞回原位。
- 透明度在回程末段再淡出，不要在关闭瞬间直接消失。
- 字体缩放必须走根节点 `rem`，这样 `getBoundingClientRect()` 才准确。禁止 `body { zoom }`。

## 3. `tab-nav-clip-path-pill`

用于标签导航。默认变体 `tab-nav: a`。

- 滑动胶囊用可打断的弹簧驱动 `clip-path`，不要动画 `width` 或 `left`。
- 布局、语言、字号变化后重新计算胶囊位置。
- 标签文字保持 `white-space: nowrap; flex-shrink: 0;`。

## 4. `toast-stack-sonner-3-layer`

用于全局通知。默认变体 `toast-stack: a`。

- 最多三层压缩景深叠放。
- 悬停时扇形展开。
- 用伪元素填补层间空隙，避免鼠标穿过缝隙导致收起。
- 悬停暂停计时，支持手动关闭。
- 空容器设置 `pointer-events: none`，不能挡住底下的按钮。

## 5. `table-row-smooth-drawer`

用于表格行展开和危险操作。

- 行详情用 `grid-template-rows: 0fr → 1fr` 平滑展开。
- 危险操作使用两步内联确认，默认 `danger-confirm: a`，例如 `确认吊销？ 5s`。
- 禁止 `window.confirm()`。

## 6. `command-menu-and-jelly-form`

用于命令面板和表单控件。

- `⌘K` 命令面板支持键盘上下选择、回车执行、Esc 关闭。默认 `command-menu: a`。
- 开关使用果冻弹簧，默认 `form-control: a`。
- 校验失败时水平抖动，不要只改边框颜色。
- AI 应用同时使用 `ai-streaming: a`：可折叠的推理过程与工具调用轨迹。

## CSS 护栏

所有按本 skill 落地的界面都必须遵守：

- 按钮、徽章、胶囊、标签、芯片：`white-space: nowrap; flex-shrink: 0;`
- 弹性布局里的输入框：`min-width: 0; flex: 1 1 auto;`
- 字号缩放只用根节点 `html` 百分比 + `rem`。禁止 `body { zoom }`，否则 `100vh` / `100dvh` 侧栏会出现底部空隙，FLIP 测量也会偏。
- 紧凑图标栏宽度 `72px`。工作区切换这类浮层必须脱离栏宽：`left: calc(100% + 10px); min-width: 216px;`
- 暗色模式头像必须保持清晰对比，不要融进深色底。

## 外观抽屉里的分段滑块

右侧主题抽屉里的内容宽度、密度和动效使用全宽滑动分段控件。滑块沿 Apple Spring 曲线移动，不要改成一排相同的描边胶囊。布局、表面和圆角分别用线框卡、材质卡和圆角样片；字号用阶梯滑杆；语言用独立下拉。完整映射见 `yk-theme-i18n` 的 `references/theme-architecture.md`。

## 与品味档案的关系

实现时读取 `~/.yk-skills/taste-profile.json`。缺失时使用 `defaults/taste-profile.json`。档案里的 `componentPreferences.variants` 决定 12 个核心组件的变体；`fxPreferences.bannedFx` 中的效果不要实现。
