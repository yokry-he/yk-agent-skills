# 五维主题、视觉氛围与多语言架构

每个为用户创建的网站或 Web App 都要带上这套架构。切换不刷新页面，选择写入 `localStorage`，并由 `<html>` 上的 `data-*` 属性驱动 CSS 变量。

## 五个维度

1. **模式 `data-mode`**：`light`（默认）、`dark`、`system`。暗色画布使用 `#0B0F1A`，不要用 `#000000`。
2. **色板 `data-palette`**：10 套浅色调双色色板，定义见 `palettes.json`。每套同时给出 `primary` 与 `secondary`。默认 `obsidian-violet`（`#6941FF` / `#06B6D4`）。`accent` 保留给品味档案和同色浅阶；双色光晕、微渐变 CTA 和标题渐变使用 `secondary`。暗色模式下 10 套都要保持清晰对比。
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

## 三种视觉氛围 `data-visual-style`

默认 `vibrant`。三种风格都必须可在 Appearance & Language 抽屉里即时切换。

### `minimal` 简约

- 亮色：中性画布 `#F7F8FA`，纯白卡片 `#FFFFFF`，边框 `#E6E8EC`。
- 暗色：画布 `#0B0D12`，卡片 `#13161D`，边框 `#232733`。
- 主色只用于品牌标记、主按钮和少量强调，不要把画布、侧栏、卡片、标题和标签全部染成同一主色。
- 指标图标、平台徽章和状态徽章使用下方多色语义色。

### `vibrant` 色彩（默认）

- 亮色画布：`color-mix(in srgb, var(--yk-primary) 2.5%, #FBFBFD)`。
- 卡片保持纯白 `#FFFFFF`。暗色画布 `#0A0D15`，卡片 `#121724`。
- 工作区顶部叠加双色环境光晕：

```css
html[data-visual-style="vibrant"] .workspace {
  background:
    radial-gradient(620px 300px at 8% -12%, color-mix(in srgb, var(--yk-primary) 20%, transparent), transparent 68%),
    radial-gradient(560px 280px at 78% -16%, color-mix(in srgb, var(--yk-secondary) 20%, transparent), transparent 66%),
    var(--yk-canvas);
}
```

- 主按钮、选中分段和品牌标记使用微渐变：`linear-gradient(135deg, var(--yk-primary), color-mix(in srgb, var(--yk-secondary) 70%, var(--yk-primary)))`。
- 徽章继续使用多色语义色，不要退回单色铺满。

### `wallpaper` 背景图

`data-wallpaper-mode` 取 `full` 或 `hero`，默认 `full`。

- `full`：壁纸铺满视口，模糊默认 `6px`，侧栏、顶栏、指标卡和列表使用 `backdrop-filter` 磨砂玻璃。
- `hero`：壁纸只出现在顶部约 `236px` 的画卷头图，用向下遮罩淡入画布；模糊默认 `0px`。指标卡和列表回到干净画布。
- 蒙层默认 `35%`（范围 `10%`–`85%`）。亮色蒙层 `rgba(255,255,255, var(--yk-scrim))`，暗色 `rgba(8,11,18, var(--yk-scrim))`。
- 玻璃感默认 `78%`（范围 `50%`–`95%`）。亮色卡片 `rgba(255,255,255, var(--yk-glass))`，暗色 `rgba(17,22,33, var(--yk-glass))`。
- 内置离线 SVG 壁纸，不依赖外链：`mist` 晨雾山峦、`prism` 流光棱镜、`warm` 极简暖光、`deep` 深海星云。默认 `mist`。
- 支持本地上传和 `http(s)` / `data:image/` 链接。上传图最长边缩到 `1600px`，转成 JPEG data URL 后写入 `localStorage`。跨域链接无法画进 canvas 时仍可显示，但取色不可用。
- 「按配图取色」从当前壁纸抽样主色和副色，写入 `--yk-primary` / `--yk-secondary`，并保存提取结果。切换色板或壁纸后清除提取结果，回到色板双色。
- 壁纸模式继续使用双色微渐变 CTA 和多色语义徽章。

内置壁纸必须以内联 SVG 或 data URI 交付，保证 `file://` 和离线可用。

## 双色色板

`palettes.json` 中每套色板的 `light` / `dark` 都包含 `primary` 与 `secondary`。预览稿已给出的五组配对必须原样使用：

| 色板 | 配对 | 亮色 primary / secondary | 暗色 primary / secondary |
| --- | --- | --- | --- |
| `obsidian-violet` | 曜石紫 + 冰青 | `#6941FF` / `#06B6D4` | `#8B74FF` / `#22D3EE` |
| `matcha-sage` | 青柠抹茶 + 暖琥珀 | `#16A34A` / `#D97706` | `#4ADE80` / `#FBBF24` |
| `sakura-mist` | 樱雾粉 + 丁香紫 | `#E11D74` / `#8B5CF6` | `#F472B6` / `#A78BFA` |
| `morning-azure` | 晨雾天蓝 + 薄荷青 | `#2563EB` / `#10B981` | `#60A5FA` / `#34D399` |
| `oat-paper` | 燕麦暖纸 + 青绿 | `#B45309` / `#0D9488` | `#F59E0B` / `#2DD4BF` |

其余五套使用和谐的邻近或互补副色：

| 色板 | 配对 | 亮色 primary / secondary | 暗色 primary / secondary |
| --- | --- | --- | --- |
| `sky-mint` | 天青薄荷 + 晴空蓝 | `#0D9488` / `#0284C7` | `#2DD4BF` / `#38BDF8` |
| `lilac-cloud` | 丁香云 + 冰青 | `#8B5CF6` / `#06B6D4` | `#C084FC` / `#22D3EE` |
| `peach-apricot` | 蜜桃杏 + 青绿 | `#EA580C` / `#0D9488` | `#FB923C` / `#2DD4BF` |
| `glacier-silver` | 冰川银 + 晴空蓝 | `#475569` / `#0284C7` | `#CBD5E1` / `#38BDF8` |
| `indigo-breeze` | 靛蓝微风 + 薄荷青 | `#4F46E5` / `#10B981` | `#818CF8` / `#34D399` |

色板按钮同时画出主色和副色两个圆点。

## 多色语义徽章

`minimal`、`vibrant`、`wallpaper` 都使用这组语义色，禁止整页单色洗色。

亮色：

- 指标：靛蓝 `#4F46E5` on `#EEF2FF`，青色 `#0891B2` on `#ECFEFF`，琥珀 `#D97706` on `#FFFBEB`
- 平台 Web `#4338CA` on `#EEF2FF`，跨端 `#0E7490` on `#ECFEFF`，桌面 `#B45309` on `#FFFBEB`
- 运行中 `#047857`，构建中 `#0369A1`，已就绪 `#6D28D9`

暗色：

- 指标：`#A5B4FC` / `#67E8F9` / `#FCD34D`
- 平台：`#C7D2FE` / `#A5F3FC` / `#FDE68A`
- 运行中 `#6EE7B7`，构建中 `#7DD3FC`，已就绪 `#C4B5FD`

## Token 约定

```css
:root {
  --yk-primary: #6941FF;
  --yk-secondary: #06B6D4;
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
  --yk-wall-blur: 6px;
  --yk-scrim: 0.35;
  --yk-glass: 0.78;
}

html[data-mode="dark"] {
  --yk-canvas: #0B0F1A;
}

html[data-visual-style="minimal"] {
  --yk-canvas: #F7F8FA;
  --yk-surface: #FFFFFF;
  --yk-border: #E6E8EC;
}

html[data-mode="dark"][data-visual-style="minimal"] {
  --yk-canvas: #0B0D12;
  --yk-surface: #13161D;
  --yk-border: #232733;
}

html[data-visual-style="vibrant"] {
  --yk-canvas: color-mix(in srgb, var(--yk-primary) 2.5%, #FBFBFD);
  --yk-surface: #FFFFFF;
}

html[data-mode="dark"][data-visual-style="vibrant"] {
  --yk-canvas: #0A0D15;
  --yk-surface: #121724;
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

组件尺寸和字号使用 `rem`，不要写死后再靠缩放补救。切换色板时同步更新 `--yk-primary`、`--yk-secondary` 和 `--yk-accent`。若壁纸模式已按配图取色，优先使用提取出的主色和副色。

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
    root.dataset.visualStyle = saved.visualStyle || "vibrant";
    root.dataset.wallpaperMode = saved.wallpaperMode || "full";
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

用户每次改设置后，把同一组字段写回 `localStorage` 的 `yk-theme-i18n`。壁纸状态一并保存：`visualStyle`、`wallpaperMode`、`wallpaperId`、`wallpaperCustom`、`wallpaperBlur`、`wallpaperScrim`、`wallpaperGlass`、`wallpaperExtracted`。自定义图以缩放后的 data URL 保存；存储失败时当前会话仍可预览。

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
- 壁纸层 `pointer-events: none`，内容层保持可点。`full` 模式给壁纸层负边距，避免模糊后露出硬边。

## 外观抽屉控件

右侧 Appearance / Theme & Language 抽屉禁止把每一项设置都做成重复的描边胶囊按钮。每一维都用最直观的控件：

| 维度 | 控件 | 要求 |
| --- | --- | --- |
| 视觉氛围 `minimal` / `vibrant` / `wallpaper` | 3 张氛围预览卡 | 分别画出中性画布、双色光晕和壁纸玻璃，选中态清楚 |
| 布局 `sidebar` / `topnav` / `rail` | 3 张迷你线框预览卡 | 每张卡画出对应布局骨架，选中态清楚，不要只放文字胶囊 |
| 表面 `flat` / `elevated` / `glass` | 3 张材质样卡 | 分别展示真实边框、阴影或磨砂玻璃，让用户直接看到材质 |
| 圆角 `sharp` / `balanced` / `soft` | 3 张圆角样片 | 样片本身使用 `4px` / `10px` / `16px` 的真实角弧 |
| 字号 `sm` / `md` / `lg` | 阶梯滑杆 | 形态为 `A ——●—— A`，三个停靠点可点击，旁边实时显示 `92%` / `100%` / `108%` |
| 内容宽度、密度、动效 | 全宽滑动分段控件 | 连续轨道，滑块用 Apple Spring 滑动，并带克制的语义图标；不要用松散的胶囊按钮 |
| 壁纸呈现 `full` / `hero` | 全宽滑动分段控件 | 仅在 `wallpaper` 下出现，文案为「全局雾化壁纸」和「顶部画卷头图」 |
| 语言 `zh-CN` / `en` / `ja` | 下拉选择 | 放在独立的 Language 分区，选项显示 `ZH` / `EN` / `JA` 徽章和本地化名称 |

`wallpaper` 分区还要提供：内置壁纸缩略图、上传配图、图片链接、模糊度 `0–24px`、蒙层浓度 `10–85%`、卡片玻璃感 `50–95%`、拖放上传，以及「按配图取色」和「清除壁纸 / 恢复默认」。

模式和色板可以继续用预览块或色板，但同样不要退化成一排相同的文字胶囊。分段滑块的运动遵循 Apple Spring：`cubic-bezier(0.22, 1, 0.36, 1)`，并在 `prefers-reduced-motion: reduce` 时改为瞬时切换。

## 语言切换

切换 `data-lang` 时立即替换文案，不要整页刷新。至少覆盖导航、按钮、空状态、表单校验、命令面板和 Toast。日期和数字按当前语言格式化。视觉氛围、壁纸控件和「按配图取色」也要提供 `zh-CN` / `en` / `ja` 文案。
