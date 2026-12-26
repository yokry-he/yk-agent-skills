---
name: yk-motion-picker
description: 创建或改版 Web 项目时使用。Use when creating or revamping a web project: read the taste profile, classify one of 20 archetypes, apply the 6 verified tactile benchmarks and CSS guardrails, and open the 5-step Taste Studio when the profile is missing or the user wants to update taste. 先读品味档案，再落地手感，不要让用户每次浏览上百张组件卡片。
---

# YK Motion Picker

本 skill 按品味档案驱动项目创建，不再让开发者每次从大型组件目录里逐张挑选。

`pick-ui-skill` 负责选出主设计 skill。本 skill 负责品味档案、20 类项目原型、6 项已验证手感基准和动效克制。`yk-theme-i18n` 负责五维主题与中英日切换。创建或改版 Web 项目时三者一起用。

## 何时启用

- 从零创建或整体改版网站、后台、AI 应用或其他 Web 项目
- 用户提到手感、动效、组件交互、品味、Taste Studio
- `pick-ui-skill` 已完成风格路由，下一步要落地运动语言

用户用 `/` 或 `@` 点名本 skill 时立即执行。

## Step 1 — 读取品味档案

1. 读取 `~/.yk-skills/taste-profile.json`。
2. 若文件不存在或无法解析，改用本 skill 的 `defaults/taste-profile.json`，并告诉用户当前用的是内置默认档案。
3. 首次使用、档案缺失，或用户要更新品味时，打开离线工作室 `preview/taste-studio.html`。用户确认后，把导出的 JSON 存回 `~/.yk-skills/taste-profile.json`。

不要在用户还没确认档案前，擅自改掉其中的颜色、曲线或组件变体。

## Step 2 — 归入 20 类项目原型

把项目归入且只归入一个原型，然后读取 `references/archetype-matrix.json`：

`saas-admin`、`ai-app`、`ecommerce`、`brand-landing`、`creative-showcase`、`dev-docs`、`data-dashboard`、`content-collab`、`productivity-tool`、`fintech-wealth`、`mobile-h5`、`edtech-learning`、`social-im`、`media-streaming`、`gaming-event`、`healthcare-gov`、`enterprise-corp`、`canvas-editor`、`travel-booking`、`iot-hardware`

按矩阵里的 `density`、`motionIntensity`、`defaultLayout`、`fxRestraint` 和 `recommendedComponents` 执行。

- `fxRestraint: strict`：不加装饰性主视觉，只保留功能反馈。
- `moderate`：最多一个克制的氛围效果。
- `expressive`：可以更有表现力，但仍服从品味档案里的 `bannedFx`。

拿不准时选更克制的原型，并用一句短话告诉用户选了哪一个。

## Step 3 — 应用 6 项已验证手感基准

完整规格在 `references/verified-benchmarks.md`。项目里只要出现对应界面，就按该规格实现：

1. `metric-card-spotlight-tilt-drawer`
2. `modal-entry-button-origin-flip`
3. `tab-nav-clip-path-pill`
4. `toast-stack-sonner-3-layer`
5. `table-row-smooth-drawer`
6. `command-menu-and-jelly-form`

组件变体以品味档案的 `componentPreferences.variants` 为准。默认档案使用按钮源点弹窗、三层 Toast、clip-path 标签、果冻表单、带呼吸点的数字加载，以及两步危险确认。

## Step 4 — 执行 CSS 护栏

- 按钮、徽章、胶囊、标签、芯片：`white-space: nowrap; flex-shrink: 0;`
- 弹性布局输入框：`min-width: 0; flex: 1 1 auto;`
- 禁止 `body { zoom }`。字号缩放用根节点 `html` 百分比和 `rem`。
- `72px` 图标栏里的浮层必须 `left: calc(100% + 10px); min-width: 216px;`
- 暗色模式头像保持清晰对比。

这些护栏与 `yk-theme-i18n` 的主题架构一起执行。

## Step 5 — 品味工作室

首次建档或用户要改品味时，打开 `preview/taste-studio.html`。这是单文件离线页，可直接用 `file://` 打开。五个步骤一次只展示一个大舞台：

1. 色彩与圆角
2. 全局运动哲学
3. 12 个核心组件
4. 12 个克制特效
5. 保存并导出 `taste-profile.json`

以用户在工作室里确认并保存的档案为准。用户没有打开工作室、也没有明确授权默认方案时，使用内置默认档案，并说明这一点。

## 持续同步

项目后续改版时重新读取 `~/.yk-skills/taste-profile.json`。用户更新品味后，按新档案调整颜色、曲线和组件变体，不要继续沿用过期选择。

## 安装

```bash
npx skills add yokry-he/yk-agent-skills --skill yk-motion-picker
```

## 做完后

向用户复述：使用的档案来源、项目原型、落地的基准组件、是否打开过 Taste Studio。提及本 skill 时写成可点击的 skill 链接。
