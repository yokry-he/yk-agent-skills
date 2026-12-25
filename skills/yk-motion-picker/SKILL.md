---
name: yk-motion-picker
description: 新建项目、挑选色彩主题、动效、系统组件交互或视觉特效时使用。Use when creating a project or choosing color theme, motion, FX, or components: classify the business, auto-match a preset, open the 2-tab preview picker (color & theme console + 28 highlight FX + 100 system components × 3 variants + global motion console), then inject only the selected tokens, effects, and component variants. 先预览再选定。
---

# YK Motion Picker

在新建站点、后台、AI 应用或营销页时，用本 skill 决定四件事：

1. **色彩与主题**：8 套色板、亮色/暗色、主色与强调色、中性灰倾向和圆角
2. **全局运动语言**：曲线预设、cubic-bezier、时长倍率和弹簧参数
3. **视觉与亮点特效**：28 个 Signature / Tactile / Delight FX
4. **系统组件交互**：100 个 Web 系统组件，每个 3 个命名变体（共 300 种模式）

先根据业务自动匹配预设，再打开预览让用户亲手体验，最后只把选中的效果和组件变体写进代码。

`pick-ui-skill` 负责整体 UI 风格与设计 skill 路由；本 skill 负责 motion curve、系统组件交互和 visual FX 选择。两者在项目创建时应一起用：先路由设计方向，再挑选动效。

## 何时启用

出现以下任一情况时加载本 skill：

- 从零创建网站、后台、AI 应用、电商页或作品集
- 用户提到动效、手感、微交互、组件动效、FX、特效、easing、spring、过渡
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

- 亮点特效目录：`catalog/fx-manifest.json`
- 系统组件目录：`catalog/components-manifest.json`
- 色彩主题目录：`catalog/themes-manifest.json`
- 预设：`presets/<preset-id>.json`

向用户说明：

1. **自动推荐了什么**：`selectedIds`（FX）、`recommendedComponents`（组件 ID → 变体 `a|b|c`）、`globalMotion`、`colorTheme`（`paletteId` / `mode` / `primary` / `accent` / `neutralTone` / `radiusPreset` / `semantic`），以及 FX 曲线 `curve`、时长 `durationMs`。
2. **明确避开什么**：预设里的 `avoidNotes`，以及 FX 清单中 `avoidFor` 包含当前预设的效果。

拿不准时选更克制的那个预设，并用一句短话告诉用户你选了哪一个。不要在未确认前把高成本 Signature 效果或旗舰组件写进项目。

## Step 2 — 预览优先的双 Tab 选择器

在写业务代码之前，先让用户看到并操作效果。

1. 打开或本地伺服 `preview/picker.html?preset=<preset-id>`。
2. 优先用本地静态服务（例如在 skill 目录执行 `python3 -m http.server`），也可以直接用 `file://` 打开该 HTML。页面是单文件、无外链，查询参数会在加载时激活对应业务预设，并同时预填 FX 与推荐组件。
3. 请用户在预览里完成这些事，再继续：
   - **Tab 1 · 视觉与亮点特效（28）**：体验 28 个 FX，查看 1+3+1 预算和 `avoidFor` 警告
   - **Tab 2 · 系统组件交互（100 × 3 变体）**：按 7 类筛选、搜索，切换每个组件的 `a/b/c` 变体，并用 Global Motion Curve & Duration Console 调节 Crisp / Apple Spring / Expressive / Snappy 与 `0.5×–2.0×` 时长倍率
   - **色彩与主题控制台**：在两个 Tab 上方切换亮色/暗色、8 套色板、自定义主色与强调色、中性灰倾向和圆角；改动会立刻重绘全部 FX 与组件预览
   - 导出统一方案：`motion.config.json`、`motion.tokens.css`、AI 落地指令
4. 以用户在预览中确认的选择为准。用户未打开预览、也未明确授权默认方案时，不要擅自落地全部推荐特效或组件。

切换业务预设时，Tab 1 的已选 FX、Tab 2 的全局曲线、时长倍率和推荐组件变体，以及推荐 `colorTheme` 必须一起更新。用户之后仍可单独改颜色或明暗模式，且不会清掉已选 FX 与组件。

## Step 3 — 定向代码注入

只生成用户确认过的内容：

1. `motion.config.json`：业务预设、`globalMotion`、`colorTheme`、`selectedEffects`、`selectedComponents`（含所选变体）。
2. `motion.tokens.css`：`:root` 与 `[data-theme="light"]` / `[data-theme="dark"]` 色彩变量、圆角、全局 `--yk-ease`、`--yk-dur-fast/base/slow`（随时长倍率缩放）、已选 FX / 组件 token，并且必须包含：

```css
@media (prefers-reduced-motion: reduce) {
  /* 将时长压到近乎瞬时，关闭位移、视差、粒子与闪烁 */
}
```

3. `motion.config.ts`：导出同一条 CSS curve 与 spring 参数（stiffness / damping / mass）。
4. **仅**实现已选 FX 与已选组件的指定变体。

禁止把未选中的效果、演示用 Canvas 循环或预览页本身拷进业务仓库。禁止为了「以后可能用到」预埋粒子、闪电、彩纸或未选组件变体。

若项目已有 Token 或 `前端UI规范`（`ui`），把 motion token 并入现有体系，不要另起一套互相打架的变量名。

## 1 + 3 + 1 FX Budget

Tab 1 的推荐上限：

- **1** 个 Hero Signature FX（`tier: signature`）
- **3–5** 个 Core Tactile 微交互（`tier: core`）
- **1** 条统一的物理 / easing 曲线

`tier: accent` 不计入上述两项硬预算，但仍计入性能观感；同一页面不要堆多个 `perfCost: high` 的 Canvas 效果。

Tab 2 的系统组件按业务推荐一组核心组件（含 `61`–`100` 中与该业务相关的项），每个只落地一个变体。不要把 100 个组件全部实现。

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
| `pick-ui-skill` | 选出主设计 / UI skill，检查是否安装，处理风格叠加 | 具体动效清单、组件变体与曲线参数 |
| `yk-motion-picker` | 业务预设、全局曲线、28 FX、100 组件 × 3 变体、预览后注入 | 替换 Hallmark、Taste、花叔等方向类 skill |

推荐项目创建顺序：

1. 加载 `pick-ui-skill`，确定 UI 方向与需要安装的设计 skill。
2. 加载 `yk-motion-picker`，完成业务匹配、双 Tab 预览选择与 motion 注入。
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

向用户复述：所用预设、全局曲线与时长倍率、已注入的 FX ID、已注入的组件及变体、是否触发过预算或冲突警告。提及本 skill 时写成可点击的 skill 链接。
