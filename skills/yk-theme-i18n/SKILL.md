---
name: yk-theme-i18n
description: 创建或改版任何网站或 Web App 时必须使用。Use whenever creating or revamping a web project: ship a zero-reload, localStorage-persisted 5-dimensional theme and i18n architecture with html data attributes, CSS variables, 10 dual-tone light palettes, three visual atmosphere styles (minimal / vibrant / wallpaper), layout themes, page-feel controls, and zh-CN/en/ja switching. 每个 Web 项目都要带上这套主题与语言标准。
---

# YK Theme i18n

每个为用户创建的网站或 Web App 都要交付这套五维主题、三种视觉氛围与多语言架构。切换不刷新页面，选择保存在 `localStorage`，由 `<html data-*>` 和 CSS 变量驱动。

完整 token、防闪烁脚本、视觉氛围和护栏见 `references/theme-architecture.md`。10 套双色色板的机器可读定义见 `references/palettes.json`。

## 何时启用

- 新建或改版任何网站、Web App、后台、落地页
- 用户提到主题、暗色模式、换肤、视觉氛围、背景图、多语言、字号、布局
- `pick-ui-skill` 或 `yk-motion-picker` 已开始项目创建

本 skill 不替代主设计 skill，也不替代 `yk-motion-picker` 的手感基准。三者一起落地。

## 必须交付的五个维度

1. **模式 `data-mode`**：`light`（默认）、`dark`、`system`。暗色画布用 `#0B0F1A`，不要用纯黑 `#000000`。
2. **色板 `data-palette`**：10 套浅色调双色色板。每套同时定义 `primary` 与和谐的互补或邻近 `secondary`。默认 `obsidian-violet`（主色 `#6941FF` / 副色 `#06B6D4`，画布 `#F8FAFC`）。其余为 `sky-mint`、`morning-azure`、`sakura-mist`、`oat-paper`、`lilac-cloud`、`matcha-sage`、`peach-apricot`、`glacier-silver`、`indigo-breeze`。`accent` 仍保留给品味档案和同色浅阶，双色氛围以 `secondary` 为准。
3. **布局 `data-layout` + `data-width`**：`sidebar`（`240px`）、`topnav`、`rail`（`72px` 图标栏，浮层向右展开），以及 `centered`（`1200px`）或 `fluid`（`100%`）。
4. **页面手感**：`data-radius`（`sharp` 4px / `balanced` 10px / `soft` 16px）、`data-density`（`compact` / `comfortable` / `spacious`）、`data-surface`（`flat` / `elevated` / `glass`）、`data-motion`（`spring` / `subtle` / `reduced`）、`data-font-scale`（`sm` 92% / `md` 100% / `lg` 108%）。若本地仍存着旧值 `default`，按 `balanced` 处理。
5. **语言 `data-lang`**：`zh-CN`（默认）、`en`、`ja`。覆盖全部界面文案、校验信息、`⌘K` 命令和 Toast。

## 必须交付的三种视觉氛围

每个网站都要支持 `data-visual-style="minimal | vibrant | wallpaper"`，并在右侧 Appearance & Language 抽屉里即时切换。默认 `vibrant`。

1. **`minimal`（简约）**：干净中性画布 + 亮色纯白卡片 / 暗色清晰石板表面。主色克制使用。指标、平台和状态徽章使用多色语义色，禁止整页单色铺满。
2. **`vibrant`（色彩，默认）**：双色色板。纯白前景卡片落在轻染色画布上，顶部有主色到副色的轻环境光晕，主按钮使用微渐变，徽章同样使用多色语义色。
3. **`wallpaper`（背景图）**：自定义背景图层，支持两种呈现：
   - `full`：全局雾化壁纸，侧栏和卡片使用 `backdrop-filter` 磨砂玻璃。
   - `hero`：顶部画卷头图，向下干净淡入画布。
   必须提供内置离线 SVG 壁纸、本地图片上传（缩放后写入 `localStorage`）、图片链接输入、模糊 / 蒙层 / 玻璃感滑杆，以及可选的一键「按配图取色」。

## 实现要求

- 在 `<head>` 放入防闪烁启动脚本，先恢复 `localStorage`，再渲染页面。脚本必须同时恢复 `data-visual-style`，以及壁纸模式所需的 `data-wallpaper-mode`。
- 用 CSS 变量表达颜色、圆角、栏宽和内容宽。组件尺寸使用 `rem`。双色氛围写入 `--yk-primary` 与 `--yk-secondary`。
- 字号缩放只改根节点 `html` 的百分比。禁止 `body { zoom }`。
- `rail` 浮层使用 `left: calc(100% + 10px); min-width: 216px;`。
- 提供右侧外观抽屉（Appearance / Theme & Language）。切换后立即生效并写回 `localStorage`。
- 抽屉里禁止把每一项设置都做成一排相同的描边胶囊按钮。按下面的控件映射实现，细节见 `references/theme-architecture.md`：
  - 视觉氛围 `minimal` / `vibrant` / `wallpaper`：3 张氛围预览卡，分别画出中性画布、双色光晕和壁纸玻璃。
  - 布局 `sidebar` / `topnav` / `rail`：3 张迷你线框预览卡，画出对应骨架。
  - 表面 `flat` / `elevated` / `glass`：3 张材质样卡，分别展示真实边框、阴影或磨砂玻璃。
  - 圆角 `sharp` / `balanced` / `soft`：3 张圆角样片，分别画出 `4px` / `10px` / `16px` 的真实角弧。
  - 字号 `sm` / `md` / `lg`：阶梯滑杆 `A ——●—— A`，停靠点可点，并实时显示 `92%` / `100%` / `108%`。
  - 内容宽度、密度、动效、壁纸呈现 `full` / `hero`：全宽滑动分段控件，连续轨道 + Apple Spring 滑块 + 克制的语义图标，不要散落的胶囊按钮。
  - 语言 `zh-CN` / `en` / `ja`：放在独立的 Language 分区，用下拉选择，选项带 `ZH` / `EN` / `JA` 徽章和本地化名称。
  - 壁纸模式再提供内置壁纸缩略图、上传、链接、三支滑杆和「按配图取色」。
- 若存在 `~/.yk-skills/taste-profile.json`，用其中的模式、色板、主色、强调色和圆角作为初始值；没有档案时使用本 skill 的默认值。档案里的圆角 `default` 映射为 `balanced`。副色从当前色板的 `secondary` 读取。

## 安装

```bash
npx skills add yokry-he/yk-agent-skills --skill yk-theme-i18n
```

## 做完后

向用户说明已提供的模式、色板、三种视觉氛围、布局、手感和语言切换，以及设置保存在本地。提及本 skill 时写成可点击的 skill 链接。
