---
name: pick-ui-skill
description: 做界面、原型、营销页、动效或设计走查时先用：根据指令只选出最合适的一两个设计 skill，再开始动手。若所需 skill 未安装，先提示缺的是哪一个以及如何安装。用户用 / 或 @ 点名时以点名为准。
---
# 界面技能路由

在动手设计、写界面、做原型或处理动效之前，先用本 skill 选出要加载的技能，检查它们是否已安装，然后只加载选中且已安装的 skill 并按它的步骤执行。不要一次加载多套互相抢风格的品味或方向类 skill。

创建或改版任何网站 / Web App 时，额外做两件事：

1. 读取 `~/.yk-skills/taste-profile.json`。若文件不存在，改用 `yk-motion-picker` 自带的 `defaults/taste-profile.json`，并提醒用户可打开 `preview/taste-studio.html` 完成品味建档。
2. 同时加载 `yk-motion-picker` 与 `yk-theme-i18n`。前者负责原型分类、6 项已验证手感基准和动效克制；后者负责每个 Web 项目都必须具备的五维主题与中英日切换。这两项是项目创建的配套 skill，不替代下面选出的主设计 skill。

## 优先级

1. 用户用 `/` 或 `@` 点名了某个 skill，或以明确名称指定（例如「用 hallmark」「按花叔那套来」）：以点名的为准，再按下面的「可叠加」规则决定是否还要加载配套 skill。
2. 其余情况按「选型规则」只选最贴切的一项主 skill。拿不准时只选一个，并用一句短话告诉用户你选了哪一个。

## 选型规则（从上到下，命中即停）

1. **HTML 高保真原型、幻灯片、动画展示、信息图、App Store 宣传图、小红书图文，或用户要先看设计方向**：用 `huashu-design`。必须先给出三个方向初稿，等用户选定后再执行。不适用于生产级 Web App 或需要后端的系统。
2. **动画、手势、动效走查、布局跳动、编排或「手感」问题**：先用 `ask-emil`，再只加载它指出的那一个（或少数配套）Emil skill，例如 `animate`、`choreograph`、`gestures`、`review-animations`、`fix-layout-shift`。
3. **专业公司官网或营销落地页，强调避免千篇一律的 AI 风格**：用 `design-taste-frontend`。
4. **从零做新网站或新页面，希望看起来像设计过而不是生成出来，且用户没有指定既有风格体系**：用 `hallmark`。不要用它改已有设计，除非用户明确点名 Hallmark。
5. **后台、仪表盘、设计系统、无障碍、字体/颜色体系、跨平台界面，或评审/修复界面质量**：用 `ui-ux-pro-max`。
6. **用极端数据压测界面**：用 `break-ui`。
7. **选择组件库**：用 `pick-ui-library`。
8. **在投入生产实现前，先快速探索一个方向**：用 `prototype`。
9. **Swift / SwiftUI**：用 `write-swift`。**React Native / Expo 动画**：用 `animate-expo`。

## 检查是否已安装

选定主 skill（以及若需要同时使用的 `ui` / `前端UI规范`、Emil 配套 skill）之后，动手前先确认它们已经装在本地。

在下面这些位置查找与 skill id 或 `SKILL.md` 里 `name:` 字段匹配的目录（同一个 skill 可能使用别名，见下表）：

- 本 skill 所在目录的同级目录（最常见）
- 项目内：`.agents/skills/`、`.claude/skills/`、`.cursor/skills/`、`.codex/skills/`
- 用户目录：`~/.agents/skills/`、`~/.claude/skills/`、`~/.cursor/skills/`、`~/.codex/skills/`

只要一处有对应的 `SKILL.md` 即视为已安装。Emil 系列若装的是整仓 `emilkowalski/skills`，按其中单个子目录是否存在来判断。

### 未安装时怎么办

若选定的 skill 没有装上：

1. **先停下来**，不要换一个会改变设计方向的替代 skill，也不要凭记忆继续。
2. **明确告诉用户缺的是哪一个 UI 相关 skill**，并给出安装命令和仓库地址（见下表）。多个缺失时逐一列出，必需的放在最前面。
3. 等用户装好或显式选择替代方案后再继续。

可以顺便提一句还有哪些目录中的 UI skill 也未装，但不要把未选中的缺失当成阻挡。

### 安装目录

| Skill | 也可能看到的名称 | 安装 |
| --- | --- | --- |
| `huashu-design` | 花叔Design | `npx skills add alchaincyf/huashu-design` · [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) |
| `design-taste-frontend` | taste-skill, Taste Skill | `npx skills add Leonxlnx/taste-skill` · [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| `hallmark` | Hallmark | `npx skills add Nutlope/hallmark` · [Nutlope/hallmark](https://github.com/Nutlope/hallmark) |
| `ui-ux-pro-max` | UI/UX Pro Max | `npx ui-ux-pro-max-cli init --ai <claude\|cursor\|codex>` 或看 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `ask-emil`、`animate`、`animate-expo`、`animation-performance`、`animation-vocabulary`、`apple-design`、`ask-sonner`、`break-ui`、`choreograph`、`emil-design-eng`、`find-animation-opportunities`、`fix-layout-shift`、`gestures`、`improve-animations`、`learn-taste`、`mobile-native`、`pick-ui-library`、`prototype`、`remove-animations`、`review-animations`、`write-swift` | Emil Kowalski skills | `npx skills add emilkowalski/skills` · [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `ui` | 前端UI规范 | 本地/项目技能，不随本仓库分发。若缺失，告诉用户这是项目里的前端规范 skill，需要在本地 skills 目录自行放置。 |
| `yk-motion-picker` | YK Motion Picker | `npx skills add yokry-he/yk-agent-skills --skill yk-motion-picker` · [yokry-he/yk-agent-skills](https://github.com/yokry-he/yk-agent-skills) |
| `yk-theme-i18n` | YK Theme i18n | `npx skills add yokry-he/yk-agent-skills --skill yk-theme-i18n` · [yokry-he/yk-agent-skills](https://github.com/yokry-he/yk-agent-skills) |

本 skill 自身的安装：`npx skills add yokry-he/yk-pick-ui-skill`，或从合集安装 `npx skills add yokry-he/yk-agent-skills --skill pick-ui-skill`。

## 可叠加

- 在真实项目里开发或修改前端页面、组件或 HTML 原型时，**始终同时加载** `前端UI规范`（id: `ui`），并遵守其中的 Token 与约束。它可以和上面任意一个主 skill 一起用。若未安装，按上节提示，不要默默跳过规范。
- 主 skill 负责方向或品类；Emil 的某个具体 skill 可以额外加载来处理动效或手感。不要同时加载 `design-taste-frontend`、`hallmark`、`huashu-design` 这些会互相抢风格的方向类 skill。
- 创建或改版 Web 项目时，`yk-motion-picker` 与 `yk-theme-i18n` 始终与主 skill 叠加。它们不抢视觉方向，只落地品味档案、组件手感和主题 / 语言标准。若未安装，按上节提示安装，不要默默跳过。
- 选定并确认已安装后，立即加载选中 skill 的完整说明，再开始动手；不要只凭记忆执行。

## 做完后

如果用了某个 skill 的强制流程（例如 `huashu-design` 必须先出三个方向），不要跳过。向用户提及用到的 skill 时，写成可点击的 skill 链接。
