---
name: yk-motion-picker
description: 新建项目、挑选动效或视觉特效时使用。Use when creating a project or choosing motion/FX: classify the business, auto-match a preset, open the interactive preview picker, then inject only the selected motion tokens and effects. 先预览再选定，避免一次塞进过多特效。
---

# YK Motion Picker

在新建站点、后台、AI 应用或营销页时，用本 skill 决定**动效曲线、触觉微交互和视觉特效**。先根据业务自动匹配预设，再打开预览让用户亲手体验，最后只把选中的效果写进代码。

`pick-ui-skill` 负责整体 UI 风格与设计 skill 路由；本 skill 负责 motion curve、tactile micro-interactions 和 visual FX 选择。两者在项目创建时应一起用：先路由设计方向，再挑选动效。

## 何时启用

出现以下任一情况时加载本 skill：

- 从零创建网站、后台、AI 应用、电商页或作品集
- 用户提到动效、手感、微交互、FX、特效、easing、spring、过渡
- 用户要求先看效果再决定，或给出「不要太花 / 要有品牌感」这类约束
- `pick-ui-skill` 已选定主设计 skill，下一步需要落地运动语言

用户用 `/` 或 `@` 点名本 skill 时立即执行。若 `pick-ui-skill` 已安装，先让它完成风格路由，再进入下面三步。

## Step 1 — 业务画像与自动匹配

根据业务领域、品牌气质和性能预算，把项目归入且只归入一个预设：

| 预设 ID | 何时选用 | 气质 | 性能预算 |
| --- | --- | --- | --- |
| `saas-admin` | 后台、仪表盘、内部工具、设计系统 | 克制、精确、低干扰 | low |
| `brand-landing` | 公司官网、品牌站、营销落地页 | 叙事、留白、一次记住 | med |
| `ai-app` | 对话、Agent、生成式产品 | 冷静、可信、过程可见 | med |
| `ecommerce` | 商城、活动页、转化漏斗 | 利落、转化、反馈明确 | med |
| `creative-showcase` | 作品集、发布会、实验性展示 | 戏剧、材质、可停留观看 | high |

读取对应文件：

- 目录：`catalog/fx-manifest.json`
- 预设：`presets/<preset-id>.json`

向用户说明两件事：

1. **自动推荐了什么**：预设里的 `selectedIds`、曲线 `curve`、时长 `durationMs`、弹簧 `spring`。
2. **明确避开什么**：预设里的 `avoidNotes`，以及清单中 `avoidFor` 包含当前预设的效果。

拿不准时选更克制的那个预设，并用一句短话告诉用户你选了哪一个。不要在未确认前把高成本 Signature 效果写进项目。

## Step 2 — 预览优先的交互选择器

在写业务代码之前，先让用户看到并操作效果。

1. 打开或本地伺服 `preview/picker.html?preset=<preset-id>`。
2. 优先用本地静态服务（例如在 skill 目录执行 `python3 -m http.server`），也可以直接用 `file://` 打开该 HTML。页面是单文件、无外链，查询参数会在加载时激活对应业务预设。
3. 请用户在预览里完成这些事，再继续：
   - 体验每一个效果的实时预览
   - 调节全局 easing 曲线与时长
   - 开关单个效果
   - 查看 **FX Budget / 冲突警告**
   - 导出最终 JSON / CSS / 落地指令
4. 以用户在预览中确认的选择为准。用户未打开预览、也未明确授权默认方案时，不要擅自落地全部推荐特效。

预览页能力（实现代码时按导出结果执行，不要另发明一套）：

- 五个业务预设胶囊
- 全局曲线、自定义 `cubic-bezier(...)`、`120ms–800ms` 时长
- 实时预算条：`主视觉 X/1`、`交互手感 Y/5`、性能等级
- 选中项落在当前预设 `avoidFor` 或超出预算时给出琥珀色警告
- 分类筛选、关键词搜索、「仅看已选」
- 导出抽屉：配置 JSON、`motion.tokens.css`、AI 落地指令

## Step 3 — 定向代码注入

只生成用户确认过的内容：

1. `motion.tokens.css`：曲线、时长、弹簧相关 CSS 变量，并且必须包含：

```css
@media (prefers-reduced-motion: reduce) {
  /* 将时长压到近乎瞬时，关闭位移、视差、粒子与闪烁 */
}
```

2. `motion.config.ts`：导出同一条 CSS curve 与 spring 参数（stiffness / damping / mass）。
3. **仅**实现 `selectedIds` 对应的效果与组件。

禁止把未选中的效果、演示用 Canvas 循环或预览页本身拷进业务仓库。禁止为了「以后可能用到」预埋粒子、闪电、彩纸。

若项目已有 Token 或 `前端UI规范`（`ui`），把 motion token 并入现有体系，不要另起一套互相打架的变量名。

## 1 + 3 + 1 FX Budget

推荐上限：

- **1** 个 Hero Signature FX（`tier: signature`）
- **3–5** 个 Core Tactile 微交互（`tier: core`）
- **1** 条统一的物理 / easing 曲线

`tier: accent` 不计入上述两项硬预算，但仍计入性能观感；同一页面不要堆多个 `perfCost: high` 的 Canvas 效果。

出现以下情况必须警告用户，并建议删减后再落地：

- Signature 超过 1 个
- Core 少于 3 个（手感不完整）或超过 5 个（噪音）
- 任一已选效果的 `avoidFor` 包含当前业务预设
- 同时选中两个及以上 `perfCost: high` 的效果
- 业务是 `saas-admin` 却选择了闪电、粒子、全息、彩纸等展示型效果

警告用具体效果名，不要只说「可能太多了」。

## 与 pick-ui-skill 的分工

| Skill | 负责 | 不负责 |
| --- | --- | --- |
| `pick-ui-skill` | 选出主设计 / UI skill，检查是否安装，处理风格叠加 | 具体动效清单与曲线参数 |
| `yk-motion-picker` | 业务预设、动效曲线、微交互与视觉 FX、预览后注入 | 替换 Hallmark、Taste、花叔等方向类 skill |

推荐项目创建顺序：

1. 加载 `pick-ui-skill`，确定 UI 方向与需要安装的设计 skill。
2. 加载 `yk-motion-picker`，完成业务匹配、预览选择与 motion 注入。
3. 再按已选设计 skill 的步骤做界面。动效实现必须服从该方向的克制程度。

若 `pick-ui-skill` 未安装，提示：

```bash
npx skills add yokry-he/yk-agent-skills --skill pick-ui-skill
```

不要因为缺少路由 skill 就跳过本 skill 的预览步骤。

## 安装

```bash
npx skills add yokry-he/yk-agent-skills --skill yk-motion-picker
```

也可一次安装本仓库全部 skill：

```bash
npx skills add yokry-he/yk-agent-skills
```

## 做完后

向用户复述：所用预设、最终曲线与时长、已注入的效果 ID、是否触发过预算或冲突警告。提及本 skill 时写成可点击的 skill 链接。
