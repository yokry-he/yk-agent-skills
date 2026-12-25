# yk-agent-skills

给 Cursor、Claude Code、Codex 以及同类编程助手用的 Agent Skills 合集。仓库按标准多 skill 布局组织，可用 `npx skills add` 安装。

当前包含两个 skill：

| Skill | 作用 |
| --- | --- |
| [`pick-ui-skill`](./skills/pick-ui-skill/SKILL.md) | 做界面前先路由到最合适的一两个设计 skill，并检查是否已安装。 |
| [`yk-motion-picker`](./skills/yk-motion-picker/SKILL.md) | 按业务匹配动效与色彩预设，用双 Tab 预览挑选 28 个亮点特效、100 个系统组件 × 3 变体，以及全局曲线、时长和主题。 |

## 安装

安装全部 skill：

```bash
npx skills add yokry-he/yk-agent-skills
```

只装其中一个：

```bash
npx skills add yokry-he/yk-agent-skills --skill pick-ui-skill
npx skills add yokry-he/yk-agent-skills --skill yk-motion-picker
```

`pick-ui-skill` 仍可从原仓库单独安装：`npx skills add yokry-he/yk-pick-ui-skill`。

## 两个 skill 如何配合

从零做项目时，建议按这个顺序：

1. **`pick-ui-skill`** 根据任务选出主设计 skill（例如官网用 `design-taste-frontend`，后台用 `ui-ux-pro-max`），确认它们已安装，并处理可叠加规则。它决定界面往哪一种风格走。
2. **`yk-motion-picker`** 根据业务把项目归入 `saas-admin`、`brand-landing`、`ai-app`、`ecommerce` 或 `creative-showcase`，自动给出 FX、组件变体、全局曲线与避开项。
3. 打开 `skills/yk-motion-picker/preview/picker.html?preset=<preset-id>`，在两个 Tab 里亲手体验后再导出。
4. 只把选中的 `motion.config.json`、`motion.tokens.css`、`motion.config.ts` 和对应效果 / 组件变体写进项目。未选中的特效和组件不要预埋。

分工可以记成一句话：`pick-ui-skill` 管整体 UI 风格与设计 skill 路由；`yk-motion-picker` 管色彩主题、全局 motion curve、系统组件交互和视觉 FX。

## yk-motion-picker 双 Tab 工作流

预览页 `preview/picker.html` 是单文件离线配置器：

- **Tab 1 · 视觉与亮点特效（28）**：保留原有 28 个 FX。预算默认是 **1 + 3 + 1**：最多 1 个主视觉 Signature、3–5 个核心手感、1 条统一曲线。超出预算或选中当前业务不建议的效果时，预览页会给出警告。
- **Tab 2 · 系统组件交互（100 × 3 变体，共 300 种模式）**：覆盖表单与输入、导航与布局、反馈与弹层、数据与列表、媒体与内容、AI 与协作、旗舰与高阶。每个组件有 `a / b / c` 三个命名变体。顶部的 Global Motion Curve & Duration Console 提供 Crisp / Apple Spring / Expressive / Snappy，以及 `0.5×–2.0×` 时长倍率，并实时写入 `--yk-ease` 与 `--yk-dur-scale`。
- **色彩与主题控制台**：两个 Tab 共用。可切换亮色/暗色、8 套色板（曜石紫、线性靛蓝、果味极简灰蓝、翡翠金融绿、琥珀暖橙、玫瑰杂志红、赛博青、暖纸复古）、自定义主色与强调色、冷/中/暖灰，以及锐利 4px / 标准 10px / 柔和 16px 圆角。改动会立刻写入 `--yk-primary`、`--yk-accent`、`--yk-bg`、`--yk-surface`、`--yk-radius` 等变量，并重绘全部预览。

切换业务预设时，两个 Tab 和色彩主题会一起更新：Tab 1 换成该业务的推荐 FX，Tab 2 换成该业务的全局曲线、时长倍率和推荐组件及其变体，并套用该业务的推荐色板与明暗模式。之后仍可单独改颜色，不会清掉已选 FX 与组件。

业务默认色板：

| 预设 | 色板 | 默认模式 |
| --- | --- | --- |
| `saas-admin` | `linear-indigo` | light |
| `ai-app` | `obsidian-violet` | dark |
| `ecommerce` | `amber-commerce` | light |
| `brand-landing` | `rose-editorial` | dark |
| `creative-showcase` | `cyber-cyan` | dark |

统一导出包含：

- `motion.config.json`：业务预设、`globalMotion`、`colorTheme`、已选 FX、已选组件及变体
- `motion.tokens.css`：亮色/暗色色彩变量、圆角、`--yk-ease`、`--yk-dur-fast/base/slow`、已选 token，以及 `prefers-reduced-motion: reduce`
- 可直接粘贴的 AI 落地指令，包含色板、明暗模式和圆角

## 仓库结构

```text
yk-agent-skills/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    ├── pick-ui-skill/
    │   └── SKILL.md
    └── yk-motion-picker/
        ├── SKILL.md
        ├── catalog/fx-manifest.json
        ├── catalog/components-manifest.json
        ├── catalog/themes-manifest.json
        ├── presets/
        │   ├── saas-admin.json
        │   ├── brand-landing.json
        │   ├── ai-app.json
        │   ├── ecommerce.json
        │   └── creative-showcase.json
        └── preview/picker.html
```

`npx skills add yokry-he/yk-agent-skills` 会发现 `skills/` 下每个带 `SKILL.md` 的目录。

## 本地预览动效选择器

```bash
cd skills/yk-motion-picker/preview
python3 -m http.server 4173
```

浏览器打开：

- [http://127.0.0.1:4173/picker.html](http://127.0.0.1:4173/picker.html)
- [http://127.0.0.1:4173/picker.html?preset=saas-admin](http://127.0.0.1:4173/picker.html?preset=saas-admin)
- [http://127.0.0.1:4173/picker.html?preset=ai-app](http://127.0.0.1:4173/picker.html?preset=ai-app)

该页面无外链 CDN，也可以直接用 `file://` 打开。

## 许可

[MIT License](./LICENSE)。Copyright (c) 2026 yokry-he。
