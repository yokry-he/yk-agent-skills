# 五维主题与多语言架构

每个为用户创建的网站或 Web App 都要带上这套架构。切换不刷新页面，选择写入 `localStorage`，并由 `<html>` 上的 `data-*` 属性驱动 CSS 变量。

## 五个维度

1. **模式 `data-mode`**：`light`（默认）、`dark`、`system`。暗色画布使用 `#0B0F1A`，不要用 `#000000`。
2. **色板 `data-palette`**：10 套浅色调色板，定义见 `palettes.json`。默认 `obsidian-violet`。亮色模式下，色板同时影响强调色和画布、表面、边框的轻微氛围；暗色模式下 10 套都要保持清晰对比。
3. **布局 `data-layout` + `data-width`**：
   - `sidebar`：侧栏 `240px`
   - `topnav`：顶部导航
   - `rail`：`72px` 图标栏，浮层向右展开
   - `centered`：内容宽 `1200px`
   - `fluid`：内容宽 `100%`
4. **页面手感**：
   - `data-radius`：`sharp` = `4px`，`balanced` = `10px`，`soft` = `16px`。旧值 `default` 视为 `balanced`
   - `data-density`：`compact` / `comfortable` / `spacious`
   - `data-surface`：`flat` / `elevated` / `glass`
   - `data-motion`：`spring` / `subtle` / `reduced`
   - `data-font-scale`：`sm` = `92%`，`md` = `100%`，`lg` = `108%`
5. **语言 `data-lang`**：`zh-CN`（默认）、`en`、`ja`。界面文案、校验信息、`⌘K` 命令和 Toast 都要覆盖这三种语言。

## Token 约定

```css
:root {
  --yk-primary: #6941FF;
  --yk-accent: #22D3EE;
  --yk-canvas: #F8FAFC;
  --yk-surface: #FFFFFF;
  --yk-border: #E4E7F0;
  --yk-text: #1E1B4B;
  --yk-muted: #5B5675;
  --yk-radius: 10px;
  --yk-sidebar: 240px;
  --yk-rail: 72px;
  --yk-content: 1200px;
}

html[data-mode="dark"] {
  --yk-canvas: #0B0F1A;
}

html[data-radius="sharp"] { --yk-radius: 4px; }
html[data-radius="balanced"],
html[data-radius="default"] { --yk-radius: 10px; }
html[data-radius="soft"] { --yk-radius: 16px; }

html[data-font-scale="sm"] { font-size: 92%; }
html[data-font-scale="md"] { font-size: 100%; }
html[data-font-scale="lg"] { font-size: 108%; }

html[data-width="centered"] { --yk-content: 1200px; }
html[data-width="fluid"] { --yk-content: 100%; }
```

组件尺寸和字号使用 `rem`，不要写死后再靠缩放补救。

## 防闪烁启动脚本

把下面这段放进 `<head>`，在 CSS 之前执行：

```html
<script>
  (function () {
    var root = document.documentElement;
    var saved = {};
    try { saved = JSON.parse(localStorage.getItem("yk-theme-i18n") || "{}"); } catch (e) {}
    var mode = saved.mode || "light";
    if (mode === "system") {
      mode = window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";
    }
    root.dataset.mode = mode;
    root.dataset.palette = saved.palette || "obsidian-violet";
    root.dataset.layout = saved.layout || "sidebar";
    root.dataset.width = saved.width || "centered";
    root.dataset.radius = saved.radius === "default" || !saved.radius ? "balanced" : saved.radius;
    root.dataset.density = saved.density || "comfortable";
    root.dataset.surface = saved.surface || "elevated";
    root.dataset.motion = saved.motion || "spring";
    root.dataset.fontScale = saved.fontScale || "md";
    root.dataset.lang = saved.lang || "zh-CN";
  })();
</script>
```

用户每次改设置后，把同一组字段写回 `localStorage` 的 `yk-theme-i18n`。

## 布局与缩放护栏

- 禁止 `body { zoom }`。字号只改 `html` 的百分比，组件用 `rem`。这样 `100vh` / `100dvh` 侧栏不会在底部留缝，`getBoundingClientRect()` 也保持准确。
- `rail` 宽度固定 `72px`。工作区切换等浮层必须脱离栏宽：

```css
.rail-popover {
  left: calc(100% + 10px);
  min-width: 216px;
}
```

- 暗色模式头像和图标保持清晰对比。
- 按钮、徽章、胶囊、标签、芯片使用 `white-space: nowrap; flex-shrink: 0;`。
- 弹性布局输入框使用 `min-width: 0; flex: 1 1 auto;`。

## 外观抽屉控件

右侧 Appearance / Theme & Language 抽屉禁止把每一项设置都做成重复的描边胶囊按钮。每一维都用最直观的控件：

| 维度 | 控件 | 要求 |
| --- | --- | --- |
| 布局 `sidebar` / `topnav` / `rail` | 3 张迷你线框预览卡 | 每张卡画出对应布局骨架，选中态清楚，不要只放文字胶囊 |
| 表面 `flat` / `elevated` / `glass` | 3 张材质样卡 | 分别展示真实边框、阴影或磨砂玻璃，让用户直接看到材质 |
| 圆角 `sharp` / `balanced` / `soft` | 3 张圆角样片 | 样片本身使用 `4px` / `10px` / `16px` 的真实角弧 |
| 字号 `sm` / `md` / `lg` | 阶梯滑杆 | 形态为 `A ——●—— A`，三个停靠点可点击，旁边实时显示 `92%` / `100%` / `108%` |
| 内容宽度、密度、动效 | 全宽滑动分段控件 | 连续轨道，滑块用 Apple Spring 滑动，并带克制的语义图标；不要用松散的胶囊按钮 |
| 语言 `zh-CN` / `en` / `ja` | 下拉选择 | 放在独立的 Language 分区，选项显示 `ZH` / `EN` / `JA` 徽章和本地化名称 |

模式和色板可以继续用预览块或色板，但同样不要退化成一排相同的文字胶囊。分段滑块的运动遵循 Apple Spring：`cubic-bezier(0.22, 1, 0.36, 1)`，并在 `prefers-reduced-motion: reduce` 时改为瞬时切换。

## 语言切换

切换 `data-lang` 时立即替换文案，不要整页刷新。至少覆盖导航、按钮、空状态、表单校验、命令面板和 Toast。日期和数字按当前语言格式化。
