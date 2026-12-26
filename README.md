# yk-agent-skills

面向 Cursor、Claude Code、Codex 以及同类编程助手的 Agent Skills 合集。仓库按标准多 skill 布局组织，可用 `npx skills add` 安装。

YK Agent Skills is a taste-profile-driven project creation and UI system. It no longer asks the developer to browse a large component catalog for every new project.

当前包含三个 skill：

| Skill | 作用 |
| --- | --- |
| [`pick-ui-skill`](./skills/pick-ui-skill/SKILL.md) | 把界面、前端和动效请求路由到最少的一两个合适 skill，并在创建或改版 Web 项目时配对另外两个 skill。 |
| [`yk-motion-picker`](./skills/yk-motion-picker/SKILL.md) | 读取品味档案，把项目归入 20 类原型，并落地 6 项已验证手感基准。 |
| [`yk-theme-i18n`](./skills/yk-theme-i18n/SKILL.md) | 为每个 Web 项目交付五维主题、三种视觉氛围（简约 / 色彩 / 背景图）和中英日切换。 |

## 安装

```bash
npx skills add yokry-he/yk-agent-skills
```

只装其中一个：

```bash
npx skills add yokry-he/yk-agent-skills --skill pick-ui-skill
npx skills add yokry-he/yk-agent-skills --skill yk-motion-picker
npx skills add yokry-he/yk-agent-skills --skill yk-theme-i18n
```

`pick-ui-skill` 仍可从原仓库单独安装：`npx skills add yokry-he/yk-pick-ui-skill`。

## 品味档案

用户的长期偏好保存在：

```text
~/.yk-skills/taste-profile.json
```

创建或改版项目时，代理先读这份档案。若文件不存在，使用 [`skills/yk-motion-picker/defaults/taste-profile.json`](./skills/yk-motion-picker/defaults/taste-profile.json)。

首次建档或更新品味时，打开离线工作室：

```bash
cd skills/yk-motion-picker/preview
python3 -m http.server 4173
```

浏览器打开 [http://127.0.0.1:4173/taste-studio.html](http://127.0.0.1:4173/taste-studio.html)。该页面无外链，也可以直接用 `file://` 打开。五个步骤依次是：色彩与圆角、全局运动哲学、12 个核心组件、12 个克制特效、保存并导出 `taste-profile.json`。

The taste profile is the source of truth. Agents read `~/.yk-skills/taste-profile.json` first and fall back to the bundled default profile.

## 三个 skill 如何配合

1. **`pick-ui-skill`** 选出主设计 skill，并提醒检查品味档案。
2. **`yk-motion-picker`** 按档案和 20 类原型落地手感、动效克制与 CSS 护栏。
3. **`yk-theme-i18n`** 为项目加上模式、双色色板、三种视觉氛围、布局、页面手感和 `zh-CN` / `en` / `ja` 切换。

项目后续改版时重新读取品味档案。用户在 Taste Studio 里更新并保存后，后续项目按新档案执行。

## 仓库结构

```text
yk-agent-skills/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    ├── pick-ui-skill/
    │   └── SKILL.md
    ├── yk-motion-picker/
    │   ├── SKILL.md
    │   ├── defaults/taste-profile.json
    │   ├── references/archetype-matrix.json
    │   ├── references/verified-benchmarks.md
    │   └── preview/taste-studio.html
    └── yk-theme-i18n/
        ├── SKILL.md
        ├── references/palettes.json
        └── references/theme-architecture.md
```

`npx skills add yokry-he/yk-agent-skills` 会发现 `skills/` 下每个带 `SKILL.md` 的目录。

## 许可

[MIT License](./LICENSE)。Copyright (c) 2026 yokry-he。
