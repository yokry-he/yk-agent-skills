---
name: yk-theme-i18n
description: >-
  创建或改版任何网站或 Web App 时必须使用。Use whenever creating or revamping a web project: ship a zero-reload, localStorage-persisted 5-dimensional theme and i18n architecture with html data attributes, CSS variables, 10 dual-tone light palettes, three visual atmosphere styles (minimal / vibrant / wallpaper), layout themes, page-feel controls, and zh-CN/en/ja switching. 每个 Web 项目都要带上这套主题与语言标准。
---

# YK Theme i18n

每个为用户创建的网站或 Web App 都要交付这套五维主题、三种视觉氛围与多语言架构。切换不刷新页面，选择保存在 `localStorage`，由 `<html data-*>` 和 CSS 变量驱动。

完整 token、防闪烁脚本、视觉氛围和护栏见 `references/theme-architecture.md`。10 套双色色板的机器可读定义见 `references/palettes.json`。

## 何时启用

- 新建或改版任何网站、Web App、后台、落地页
- 用户提到主题、暗色模式、换肤、视觉氛围、背景图、多语言、字号、布局
- `pick-ui-skill` 或 `yk-motion-picker` 已开始项目创建

本 skill 不替代主设计 skill，也不替代 `yk-motion-picker` 的手感基准。三者一起落地。

## 读取个人偏好

每次执行前重读 `~/.yk-skills/taste-profile.json`，它是个人偏好的唯一持久化来源。当前明确需求优先，其次按档案执行，以下通用规范用于补充未配置项。应用内的 `localStorage` 只保存该应用的界面状态，不反向改写个人档案。

- 用 `color` 初始化主题。档案中的圆角 `default` 映射为 `balanced`，副色从对应色板的 `secondary` 读取。
- 用 `personalPreferences.workspaceAppearance` 确定工作台入口、设置组织和切换行为，用 `personalPreferences.iconNavigation` 判断需要的浮层类型，用 `personalPreferences.floatingSurfaces` 生成明暗配色。结合 `componentReuse` 和 `designWorkflow` 以及后续增加的相关偏好执行。
- 长期偏好变更遵循 `yk-motion-picker` 的档案更新流程。只修改用户确认的字段，不在本技能中另存个人偏好。档案不可用时说明情况，临时使用通用默认值，不覆盖损坏的原始档案。

## 必须交付的五个维度

1. **模式 `data-mode`**：`light`（默认）、`dark`、`system`。暗色画布用 `#0B0F1A`，不要用纯黑 `#000000`。
2. **色板 `data-palette`**：10 套浅色调双色色板。每套同时定义 `primary` 与和谐的互补或邻近 `secondary`。默认 `obsidian-violet`（主色 `#6941FF` / 副色 `#06B6D4`，画布 `#F8FAFC`）。其余为 `sky-mint`、`morning-azure`、`sakura-mist`、`oat-paper`、`lilac-cloud`、`matcha-sage`、`peach-apricot`、`glacier-silver`、`indigo-breeze`。`accent` 仍保留给品味档案和同色浅阶，双色氛围以 `secondary` 为准。
3. **布局 `data-layout` + `data-width`**：`sidebar`（`240px`）、`topnav`、`rail`（`72px` 图标栏，浮层向右展开），以及 `centered`（`1200px`）或 `fluid`（`100%`）。
4. **页面手感**：`data-radius`（`sharp` 4px / `balanced` 10px / `soft` 16px）、`data-density`（`compact` / `comfortable` / `spacious`）、`data-surface`（`flat` / `elevated` / `glass`）、`data-motion`（`spring` / `subtle` / `reduced`）、`data-font-scale`（`sm` 小 13px / `md` 标准 14px / `lg` 偏大 15px / `xl` 大 16px，用自定义下拉选择，见「字号使用自定义下拉」）。若本地仍存着旧值 `default`，按 `balanced` 处理。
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
- 菜单定位参考 `references/theme-architecture.md`。组件库统一提供浮层主题变量，验证切换明暗与配色后背景、箭头、文字和菜单状态均匹配档案，并检查文字对比度。
- 通过已有的偏好状态管理应用界面配置，按档案验证布局切换前后页面状态。
- `rail` 浮层使用 `left: calc(100% + 10px); min-width: 216px;`。
- 提供右侧外观抽屉（Appearance / Theme & Language）。切换后立即生效并写回 `localStorage`。
- 抽屉里禁止把每一项设置都做成一排相同的描边胶囊按钮。按下面的控件映射实现，细节见 `references/theme-architecture.md`：
  - 视觉氛围 `minimal` / `vibrant` / `wallpaper`：3 张氛围预览卡，分别画出中性画布、双色光晕和壁纸玻璃。
  - 布局 `sidebar` / `topnav` / `rail`：3 张迷你线框预览卡，画出对应骨架。
  - 表面 `flat` / `elevated` / `glass`：3 张材质样卡，分别展示真实边框、阴影或磨砂玻璃。
  - 圆角 `sharp` / `balanced` / `soft`：3 张圆角样片，分别画出 `4px` / `10px` / `16px` 的真实角弧。
  - 字号 `sm` / `md` / `lg` / `xl`：与「语言」一致的主题化自定义下拉，离散命名档位 小 (13px) / 标准 (14px) / 偏大 (15px) / 大 (16px)；不用滑杆、不显示百分比、不用原生 select。
  - 「顶栏宽度」与「内容宽度」：两个相互独立的 60%–100% 百分比滑块（见「顶栏宽度与内容宽度分开控制」）。
  - 密度、动效、壁纸呈现 `full` / `hero`：全宽滑动分段控件，连续轨道 + Apple Spring 滑块 + 克制的语义图标，不要散落的胶囊按钮。
  - 语言 `zh-CN` / `en` / `ja`：放在独立的 Language 分区，用下拉选择，选项带 `ZH` / `EN` / `JA` 徽章和本地化名称。
  - 壁纸模式再提供内置壁纸缩略图、上传、链接、三支滑杆和「按配图取色」。

## 安装

```bash
npx skills add yokry-he/yk-agent-skills --skill yk-theme-i18n
```

## 做完后

向用户说明已提供的模式、色板、三种视觉氛围、布局、手感和语言切换，以及设置保存在本地。提及本 skill 时写成可点击的 skill 链接。

## 下拉选择框

- 语言以及其他下拉选择（字体、筛选、表单选项等）一律使用自定义、与当前主题匹配的浮层下拉组件，禁止使用浏览器 / 系统原生的 `<select>`（或小程序原生 `<picker>`）弹层。
- 自定义下拉需匹配当前明暗模式、表面 / 玻璃材质、圆角和当前色板主色：触发按钮带可旋转的箭头图标，选中项使用柔和的主色浅底加对勾，不出现系统蓝色高亮；菜单使用 `role="listbox"` / `role="option"` / `aria-selected`。
- 靠近抽屉底部或视口底部时自动向上展开，避免被裁切；展开收起使用 Apple Spring 动效（`cubic-bezier(0.22, 1, 0.36, 1)`）并尊重 `prefers-reduced-motion`；支持点击外部关闭、`Escape` 关闭和方向键 / Enter 键盘操作。

侧栏右边缘圆形 ‹/› 折叠按钮，Apple Spring 平滑收起为 72px 居中图标栏，收起态图标悬浮显示右侧 Tooltip，不再在顶栏放折叠按钮

## 顶部导航栏（上导航）

- 横向顶部导航必须吸顶固定：`position: sticky; top: 0; z-index: 40;`。祖先元素不能有 `overflow: hidden` / `overflow-x: hidden`（会让 sticky 失效），需要横向裁切时改用 `overflow-x: clip`。
- 样式对齐 `yk-theme-system-demo.html` / `yokry-homepage.html`：毛玻璃半透明表面 `background: color-mix(in srgb, var(--panel) 82%, transparent);`，`backdrop-filter: blur(16px) saturate(1.3);`（含 `-webkit-` 前缀），清晰的 `border-bottom: 1px solid var(--line);`，滚动后可加轻微阴影；明暗模式与背景图 / 玻璃氛围下都要保持半透明。
- 高度紧凑，控制在 60–64px（默认 62px），不要做成 78px 以上的臃肿顶栏。
- 内容在页面容器宽度内水平排列：左侧品牌标识 + 名称（`flex-shrink: 0`），中间为胶囊导航链接（`height: 32px`、`padding: 0 12px`、`border-radius: var(--radius)`、`font-size: 0.875rem`、`font-weight: 500`，hover 用浅底，当前项 `background: var(--primary-soft)` + `color: var(--primary)`，过渡 `260ms cubic-bezier(0.22, 1, 0.36, 1)`），右侧为操作区（语言切换、外观按钮、搜索 / CTA），控件高度 34px。
- 侧栏 / 图标栏布局模式保持原有左侧固定栏行为；运营后台侧栏右边缘的圆形折叠按钮保持不变。

## 详情页内容宽度

- 详情、新闻、案例、文章、关于、联系等页面的内容区不要做成窄的居中单栏（如 `max-width: 680px` / `720px` / `44rem` / `46rem`）。内容区使用完整的页面容器宽度（`var(--content-max)` / 约 1160–1200px），左右边缘与顶栏和下方区块对齐。
- 新闻详情、案例详情、博客 / 文章详情页在桌面端使用宽版双栏：主内容栏 `minmax(0, 1fr)` + 右侧 280–320px 的吸顶信息栏（目录、文章信息、要点、引文或 CTA），移动端改为单列堆叠；不要留下两侧大块空白。

## 页脚

- 页脚按站点实际需要保持紧凑、有用：只放品牌版权、联系方式、法务/关于或站点地图等次要信息，不要为了填充堆砌栏目，也不要重复顶栏导航或页面正文中已有的主题/标签列表。

## 后台多页签（TabsView）右键菜单
- 每个标签支持主题匹配的自定义右键菜单（防边缘溢出、Apple Spring 动效），并支持鼠标中键关闭与超长横向滚动。
- 菜单项：刷新当前页（仅重置当前页 keep-alive 实例）、固定 / 取消固定（固定后靠左且免于批量关闭）、关闭当前、关闭其他、关闭左侧、关闭右侧、关闭全部（保留固定页与首页）、内容区全屏 / 退出全屏（Esc 退出）、在浏览器新标签页打开。

## 后台通用表格（YkDataTable）
- 列表页统一使用可复用的 YkDataTable，分为查询区 / 工具栏 / 表体 / 吸底分页四段。
- heightMode 默认 fill：撑满视口剩余高度，仅表体内部滚动、表头吸顶，分页始终固定在底部，不出现外层页面滚动条；auto 按内容自适应。
- 查询区可配置 defaultVisibleCount、columnsPerRow；expandMode 默认 popover（弹出层展示全部筛选条件），可选 inline 页内展开；控件使用自定义主题下拉，不用原生 select。
- 工具栏列设置弹层：显示/隐藏列、全选与恢复默认、拖拽或上下移动调整顺序、左右固定列，按表 key 持久化到 localStorage；另有刷新、密度、表格全屏。
- 表头支持排序（升序 → 降序 → 默认，高亮当前列）和列过滤漏斗弹层（生效时高亮，并与查询区联动）。

## 表格列对齐与操作列
- 表头与单元格必须同向对齐：文本与日期时间左对齐（时间用 tabular-nums 等宽数字）；金额、数量、占比等数值右对齐并使用 tabular-nums；复选框、开关、状态徽章、图标等定宽短元素居中。
- 操作列固定在最右侧（sticky right），表头与按钮统一左对齐（text-align: left; justify-content: flex-start），使每行第一个操作（如「详情」）在纵向排成一条直线，不随该行按钮数量（1～3 个）左右错位；按钮不换行。（2026-12-27 更新：由右对齐改为左对齐）
- 操作列（含其他固定列）的背景必须与同一行其他列完全一致：没有横向滚动，或已滚到对应边缘、没有内容从固定列下方经过时，固定列单元格与表头使用和普通单元格相同的透明/行背景，且不加左侧竖向分隔线或阴影，在 minimal、vibrant、wallpaper、glass、深色等主题下都与整行融为一体，不出现亮白色条。只有横向滚动确实让其他列滑到固定列下方时（右侧固定列看 canScrollRight，左侧固定列看 canScrollLeft），才给固定列加上不透明且与卡片一致的底色（var(--card-solid, var(--surface))，并叠加行 hover/选中态）和轻微边缘阴影，防止滚动文字透出。表格卡片本身使用一致的表面底色，保证吸顶表头和固定单元格不冲突。
- 操作列使用 YkRowActions：按权限过滤后，顺序为 查看（详情）→ 主流程操作 → 危险操作；最多直出 3 个，第 4 个起收进主题匹配的「···」更多弹出菜单；危险操作必须二次确认。

## 后台列表页标题、筛选展开与列设置弹层（补充）
- 多页签后台的所有页面（列表页、运营概览、系统设置、菜单与页面，以及自定义/动态页面）都不要在主内容区卡片容器外面放置页面大标题（例如 h1.ops-title）：顶栏面包屑和 TabsView 页签已经标明当前页面。如确需页内标题，只能放在卡片容器内部。此前“非列表页可保留标题”的说法作废（2026-12-27 更新）。
- 查询条件以弹出层展开时要做到“无感”：第一行前几个字段在展开前后保持完全相同的位置（零位移），不显示“全部筛选”之类的重复标题。收起态与展开态共用同一套全宽等分列网格 repeat(columnsPerRow, minmax(0, 1fr))（桌面默认 columnsPerRow = 4，平板 2 列，手机 1 列）；收起态（defaultVisibleCount = 3）第一行第 1–3 列放 3 个条件，[查询] [重置] [更多筛选] 在第 4 列右对齐；展开后所有条件依次铺满全部 4 列，右侧不留空白列。展开态的 [查询] [重置] [收起] 放在最后一行右下角并与最右列右边缘对齐：末行有空位时占据最后一个单元格（grid-column: -2 / -1; justify-self: end; align-self: end），条件数正好是列数整数倍时（如 8 个条件 4 列）在底部另起一行紧凑右对齐。展开浮层与外层表格卡片的顶部、左侧、右侧边缘无缝融合（延伸到卡片内沿，沿用卡片顶部左右圆角和相同的水平/顶部内边距），不要出现“卡片里套卡片”的内缩双层边框：不加左/右/上边框，只保留一条清晰的底边 border-bottom: 1px solid var(--line) 和向下的柔和阴影（如 0 14px 32px -12px rgba(...)）。金额范围（最小 - 最大）保持紧凑，并与其他输入框等高对齐。日期范围使用 Element Plus el-date-picker 等主题化日期控件，不用浏览器原生日期输入。
- 列设置弹层的右边缘与列设置齿轮按钮的右边缘对齐（误差 ≤ 2px），不得超出按钮右边缘。

## 日期选择面板定位
- 日期选择面板（如 el-date-picker 日期范围）只允许出现在日期输入框的上方或下方，绝不放到左侧或右侧；fallback placements 只能是 top/bottom 及其 start/end 变体。
- 水平对齐：面板居中放置后两侧距视口边缘都不少于约 16px 时，相对输入框水平居中（placement bottom，下方空间不足时翻到 top）；若居中会贴近或超出右侧边缘，则面板右边缘与输入框右边缘对齐（bottom-end / top-end）；若贴近或超出左侧边缘，则面板左边缘与输入框左边缘对齐（bottom-start / top-start）。
- 在打开前、窗口尺寸变化和筛选展开后重新计算定位，避免 Popper 的 preventOverflow 把已对齐的边缘推离输入框。

## 操作列自适应宽度
- 操作列需要自适应宽度：按表头文字和当前页最宽的可见按钮组（.yk-row-actions）的实际内容宽度加上单元格左右内边距来定宽，最小不小于表头“操作”的宽度；按钮左对齐，每行第一个操作纵向对齐；列宽紧贴内容，右侧只保留正常内边距，不得留下大块空白。宽屏剩余空间分给普通列，不撑宽操作列。订单、用户、角色、审计日志等列表页统一遵守。

## 确认弹窗指向箭头
- 锚定在触发按钮上的确认弹窗（如操作列危险操作的“确认执行退款?” Popconfirm）必须带一个与主题匹配的三角形指向箭头：填充与弹窗表面一致（var(--panel)），外侧两边为 1px var(--line) 边框；弹窗在按钮下方时箭头在顶部朝上，翻到按钮上方时箭头在底部朝下。
- 箭头水平位置动态对准触发按钮的水平中心；弹窗本身在靠近视口或卡片右边缘时向内收拢或右对齐，保持在边界内，但箭头仍指向按钮中心。

## 后台工作区边距与 TabsView 底部分割线（2026-12-27）
- 后台工作区（TabsView 标签栏与主页面卡片）的左右外边距保持紧凑的 12–14px 节奏（实现为 13px），不再使用 clamp(1rem, 2.4vw, 2.25rem) 这类偏宽的间距；后台工作区铺满可用宽度（max-width: none），不因“居中”内容宽度在两侧留出大块空白。TabsView 标签栏与主卡片的左右边缘严格对齐。
- 左侧有侧栏时，左边距需额外避开悬浮在侧栏右边缘、向外伸出约 14px 的折叠按钮：侧栏右边缘到首个标签/卡片约 24px，使按钮与首个标签之间保留约 10px 净距，展开和折叠两种状态都不得重叠或拥挤；顶部导航布局两侧均为 13px。
- TabsView 标签栏下方不再保留横向分割线（border-bottom: 0），并去掉标签栏底部多余内边距；标签栏与下方主卡片之间的垂直间距保持紧凑均衡，约 8px（6–10px）。浅色、深色、简约、玻璃、壁纸主题下都保持干净。

## 侧栏折叠按钮：可上下拖动、多彩、动效（2026-12-27）
- 折叠/展开按钮固定在侧栏右边缘，可沿该边缘上下拖动，限制在侧栏上下边界内（上下各留约 12px）；位置以相对比例持久化到 localStorage，刷新后恢复，侧栏高度变化时自动重新夹紧。
- 区分拖动与点击：指针移动超过 4px 视为拖动，只改变垂直位置、不切换折叠；移动不超过 4px 的点击才切换展开/折叠；键盘 Enter/空格仍可切换。拖动时显示 grab/grabbing 光标。
- 样式更有色彩：使用主题主色与副色/强调色（var(--yk-primary)、var(--yk-secondary)）的渐变，适配全部配色与深色模式；悬停出现柔和光晕环，配合 Apple Spring 缩放、箭头 180° 旋转和扫光/脉冲微动效；遵循减弱动效设置。按钮不能被侧栏 overflow 裁切（滚动放在内部菜单列表上）。

## 圆形纯图标“更多筛选”按钮（2026-12-27）
- 查询区的“更多筛选 / 收起”按钮（收起态查询栏和展开浮层右下角操作组都一样）改为圆形纯图标按钮：约 34×34px，border-radius: 9999px，与相邻“查询 / 重置”按钮等高，只显示下拉箭头，展开/收起时平滑旋转 180°。
- 必须提供 title 与 aria-label（“更多筛选”/“收起筛选”）和 aria-expanded；隐藏条件已有值时保留数量角标，并给出轻微的激活态提示。

## 后台卡片容器纪律（2026-12-27）
- TabsView 下方的画布上不要放置裸露的操作按钮条或标题：上下文操作放进相关卡片的头部（例如「+ 创建订单」放在「最近订单」卡片头部，与「全部订单 →」并排），或让对应的 KPI 卡片本身可点击（如「待处理」KPI 点击进入待处理订单），不要重复侧栏已有的入口（如「管理用户」）。
- KPI 卡片行与 TabsView 之间保持与其他页面一致的紧凑间距（约 8px），中间不插入任何卡片外的按钮或标题。

## 内容宽度百分比滑块（2026-12-27）
- 外观抽屉里的「内容宽度」不再只是居中/流式二选一，改为可手动调节的百分比滑块：范围 60%–100%，步进 1%，旁边实时显示当前百分比（如 82%），可附加快捷档位 60% / 75% / 85% / 100%。
- 运营后台默认 100%，保持紧凑边距下铺满；百分比以 contentWidthPct 与其他外观偏好一起保存在 localStorage，并在首屏绘制前的启动脚本中恢复，刷新不闪烁；旧数据没有 contentWidthPct 时，centered 映射为 85%，fluid 映射为 100%。通过 :root 上的 --yk-content-pct 生效。
- 顶部导航布局下，顶栏宽度与内容宽度现已分开独立控制（见下一节「顶栏宽度与内容宽度分开控制」）；两者取相同百分比时，顶栏品牌左边缘与 TabsView、主卡片左边缘对齐，顶栏右侧控件右边缘与 TabsView、主卡片右边缘对齐，误差 ≤ 1px。
- 侧栏/图标栏布局下，主工作区在侧栏右侧的剩余区域内按该百分比宽度居中；100% 时保持左侧 24px、右侧 13px 的紧凑边距。内容区全屏或表格全屏时宽度恢复 100%。

## 顶栏宽度与内容宽度分开控制（2026-12-27）
- 外观抽屉提供两个独立的宽度滑块：「顶栏宽度」（headerWidthPct，--yk-header-pct）和「内容宽度」（contentWidthPct，--yk-content-pct），范围都是 60%–100%，步进 1%，带实时百分比和 60% / 75% / 85% / 100% 快捷档位，默认都是 100%。
- 两者分别保存在 localStorage，并在 index.html 首屏绘制前的启动脚本中一起恢复，刷新不闪烁；旧的 centered 偏好仍只映射到内容宽度 85%。
- 顶栏宽度只作用于 .ops-header：顶部导航布局用 padding-inline: calc(max(0px, (100% - var(--yk-header-pct, 100%)) / 2) + var(--ops-gutter))；侧栏/图标栏布局同样按该百分比对称收进顶栏内部内容，100% 时保持原样。
- 内容宽度只作用于 .ops-main（TabsView 与卡片），与顶栏互不影响。

## 字号使用自定义下拉（2026-12-27）
- 字号不用滑块，也不显示百分比，更不用浏览器原生 select：改用与「语言」一致的主题化自定义下拉（YkSelect）。原因是拖动字号滑块时字号变化会让滑块自身的纵向位置移动，交互不稳定。
- 使用离散的命名档位：小 (13px) / 标准 (14px) / 偏大 (15px) / 大 (16px)，对应已有的 fontScale 键 sm / md / lg，并新增 xl，旧偏好继续兼容。
- 下拉在外观抽屉内正常展开，不被抽屉滚动裁切，靠近底部时向上翻转，点击外部或按 Esc 关闭（Esc 只关下拉，不关抽屉）。

## 后台异常页（403 / 404 / 500）（2026-12-28）
- 多页签后台工作区里的所有状态异常页（403、404、500），外层卡片容器必须铺满整个主内容区：宽度、外边距和剩余高度与标准工作区卡片一致，左右边缘与 TabsView 对齐，顶部与标准工作区卡片的起点对齐。不要使用比主内容区更窄、更矮或四周留出额外空白的独立小卡片。
- 卡片内部内容块（状态图标、状态码、提示文案和操作按钮）水平居中，垂直方向做光学上中对齐：整体放在卡片的上中部，不要沉到偏下位置，四周保留充足留白。
