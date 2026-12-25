# yk-agent-skills

给 Cursor、Claude Code、Codex 以及同类编程助手用的 Agent Skills 合集。仓库按标准多 skill 布局组织，可用 `npx skills add` 安装。

当前包含两个 skill：

| Skill | 作用 |
| --- | --- |
| [`pick-ui-skill`](./skills/pick-ui-skill/SKILL.md) | 做界面前先路由到最合适的一两个设计 skill，并检查是否已安装。 |
| [`yk-motion-picker`](./skills/yk-motion-picker/SKILL.md) | 按业务匹配动效预设，打开交互预览后再注入曲线、微交互与视觉特效。 |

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
2. **`yk-motion-picker`** 根据业务把项目归入 `saas-admin`、`brand-landing`、`ai-app`、`ecommerce` 或 `creative-showcase`，自动给出推荐与避开项。
3. 打开 `skills/yk-motion-picker/preview/picker.html?preset=<preset-id>`，让用户亲手体验效果、调节曲线、查看 FX 预算，再导出 JSON / CSS / 落地指令。
4. 只把选中的 `motion.tokens.css`、`motion.config.ts` 和对应组件写进项目。未选中的特效不要预埋。

分工可以记成一句话：`pick-ui-skill` 管整体 UI 风格与设计 skill 路由；`yk-motion-picker` 管 motion curve、触觉微交互和视觉 FX。

动效预算默认是 **1 + 3 + 1**：最多 1 个主视觉 Signature、3–5 个核心手感、1 条统一曲线。超出预算或选中当前业务不建议的效果时，预览页会给出警告。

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
- [http://127.0.0.1:4173/picker.html?preset=ai-app](http://127.0.0.1:4173/picker.html?preset=ai-app)

该页面是单文件离线配置器，无外链 CDN，也可以直接用 `file://` 打开。

## 许可

[MIT License](./LICENSE)。Copyright (c) 2026 yokry-he。
