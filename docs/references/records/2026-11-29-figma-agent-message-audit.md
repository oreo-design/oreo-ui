# Figma · Agent · Message 蓝点页审计（Message / Message Actions / Follow-up / Ledger）

- 原分析日期：2026-11-29
- 原始来源 URL：https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=5870-205（文件 `9DedWc3BMXrLdlN44jBIFz`，「🚧 Oreo Agentic UI Library - Pro version」）
- 作者／产品：Oreo UI Figma 库，Agent · Message 分组下四个带 🔵 的组件页（Design 署名 @Nicole / @jingwen / @Stella / @Yiqi）
- 分类：Agent 工作流 · 设计评审（只读，未改 Figma，未改组件代码）
- 代码基线：`22972e9`（main，worktree 分支 `claude/agent-message-blue-dot-audit-7d5a53`）

## 审计范围与依据

| 页面 | 页 id | 说明 section | 托管母版 | 代码对应 |
| --- | --- | --- | --- | --- |
| ❖ Message 🔵 🚧 | `4006:6` | `5870:205` | Message `5838:6297`（Bubble × Side × Style，6 变体）、_Message Bubble `5851:6408` | `src/components/message`，文档路由 `/message` |
| ❖ Message Actions 🔵 | `5561:4022` | `5616:9170` | Message Actions `5565:6586`（State 5 态 + Show Time）、_Message Action Item `5565:6577`、_Message Action Menu `5565:6638` | `MessageActions / MessageAction / MessageCopyAction`（同目录） |
| ❖ Follow-up questions 🔵 | `4897:2749` | `4901:7662` | Follow-up Questions `4927:1640`（Selection × Layout）、_Follow-up Option `4925:1399`、_Follow-up Custom Answer `4925:1425` | 无同名组件；最近同角色 peer 是 `agent-task-queue` 里的 `TaskClarification`（分步提问「n / N」、单选选项、自定义输入、Back / Next，catalog `task-clarification`），其次 `confirmation`、`multi-select-menu` |
| ❖ Ledger 🔵 | `6068:15760` | 空画布 | 无 | 无 |

依据来自文件自身的「📖 Contribution Workflow」页（`4568:45`，建议 v1 · 2026.09.15）：步骤 03 Design review 的输出格式「问题｜证据与节点｜影响｜优先级｜建议最终态」，「检查维度」（default / hover / Press（按下）/ focus-visible；selected / disabled；数据与 AI 场景态；variant / size / 图标 / 主题 / 文字长度；窄屏 / 键盘 / 减少动态效果）与「交付前逐项打勾」（Figma 可编辑、属性与实例完整、代码复用、预览调用真实组件、双端互链）。另对照 Theme 变量集（`VariableCollectionId:2:20707`，Oreo / Dark Oreo 两个模式）与本仓库 tokens（`src/index.css`）。

Figma 侧通过 MCP 插件 API 读取可见节点属性（填充、描边、字号、变量绑定、组件属性定义）并截图，颜色绑定按每个 paint 的 `boundVariables.color` / 节点 `boundVariables.fills[i]` 解析到变量名与所属集合；代码侧用 headless Chromium（视口 1280×900，deviceScaleFactor 2；section 截图为元素裁切）渲染 `/message` 的 Playground 与 Doc 视图，Oreo 主题亮 / 暗各一遍并读取 computed style（存于证据目录 `code/computed-styles.json`）。文件里 🔵 / 🚧 没有图例（Welcome、Contribution Workflow 都没有定义），本文按「🔵 = 设计侧认为可审 / 可交付」理解。

## 实际看到了什么

### ❖ Message

![Figma Message 组件集：Light / Dark 气泡与无气泡，左右两侧](../evidence/figma-agent-message-20261129/figma/message-set.png)

- 变体轴 Bubble（True / False）× Side（Left / Right）× Style（Light / Dark / -），属性 Avatar（实例替换）、Name、Time、Show time / avatar / name / actions、Blocks（slot，默认一个 Markdown / Paragraph）。
- 气泡：Light 填充 Bg/Subtle（`#000@0.05`），Dark 填充 Text/Primary（`#000`）+ 文字 Text/On Inverse；radius 24 绑定 `Radius/Container`（描述写 60% smoothing），padding 16 / 10 绑定 `Space/x8`，无描边。
- 头部：Name `Label/Small` 12 Medium `#646464`，Time `#838383`，gap 6 绑定 `Space/x3`；头像 32，与内容 gap 8 绑定 `Space/x4`；Content 内 gap 8。
- Actions slot 默认隐藏，内含 Message Actions 实例，但实例覆写了左 padding 6（`Space/x3`），母版是 4 且未绑定变量。
- 文字正文 `Body/Large` Mona Sans 14。两个母版集共 38 处可见颜色全部绑定本文件 Theme 变量：Text/Primary、Text/Secondary（Name）、Text/Tertiary（Time、动作图标）、Text/On Inverse（Dark 气泡文字）、Bg/Subtle（Light 气泡）、Border/Subtle（头像描边）；Dark 气泡底色绑 Text/Primary。

代码侧（`/message`，Oreo 亮 / 暗）：

![代码 Message：用户气泡 + 助手扁平](../evidence/figma-agent-message-20261129/code/light-pair.png)

![代码 Message：带头像，暗色](../evidence/figma-agent-message-20261129/code/dark-avatar.png)

- `role` user / assistant × `variant` bubble / flat；用户气泡 `bg-base` + 1px inset ring `border-subtle`，radius 16 / 右下 6，padding 14 / 8（水平 / 垂直），最大宽 85%；助手永远扁平全宽。头像列 gap 12，无 Name / Time，无 Dark 气泡。

### ❖ Message Actions

![Figma Message Actions 五个 State](../evidence/figma-agent-message-20261129/figma/message-actions-set.png)

![Figma Feedback：Rate 菜单与 Good / Bad response](../evidence/figma-agent-message-20261129/figma/message-actions-feedback.png)

- 三个动作：copy、rate（评价，单图标，Tap 后弹 `_Message Action Menu`：Good response / Bad response）、volume-2（Reading 态换 circle-stop）。Hover 态在行尾显示时间戳「Tuesday 10:40 AM」。
- `_Message Action Item` 24×24，padding 4，radius 6；Default 图标 Text/Tertiary，Hover 图标 Text/Primary，Hover 底色绑的是**另一个库的** `Color › Color/Interaction/Hover`（remote，值 `#000@0.04`），不是本文件 Theme 的 Interaction/Hover（`0.02`）；Tooltip 实例直接放在 Hover 变体里，文字绑 remote 的 `special/white`，圆角绑 remote 的 `Sizing › Radius/radius-6`。
- 时间戳 Inter Regular 10，未挂文字样式（颜色绑 Text/Tertiary）；评价菜单底色、菜单项文字绑的是 remote 副本的 `Theme › Color/Bg/Surface`、`Theme › Color/Text/Primary`，菜单项圆角绑 remote 的 `Layout › radius/m`，菜单项文字 Inter Medium 14 覆盖了 Label/Medium 样式。三个母版集 47 处可见颜色里 6 处指向 remote 库。
- 说明文案：「Actions remain available below the response. The timestamp is optional on response hover.」

代码侧（hover 后）：

![代码 Message actions：copy / regenerate / thumbs up / thumbs down](../evidence/figma-agent-message-20261129/code/light-actions-hover.png)

- 动作行默认 `opacity 0`，整条 turn hover / focus-within 才显示；按钮是 `IconButton tertiary sm rectangle`（28×28，radius 8，图标 `#646464`），gap 2，上 padding 4；copy 自带 copy → check 切换；没有朗读、没有时间戳。仓库没有共享 Tooltip 组件（`linked-documents` 直接用 Base UI Tooltip 自带局部样式）。

### ❖ Follow-up questions

![Figma Follow-up Questions 四个变体：Multiple / Single × Detailed / Compact](../evidence/figma-agent-message-20261129/figma/follow-up-set.png)

![Figma _Follow-up Option 十个状态](../evidence/figma-agent-message-20261129/figma/follow-up-option-set.png)

- 卡片底 Bg/Base、描边 Border/Default 0.5、radius 16（`Radius/Card Medium`）；标题 `Label/Large`，右上「‹ 1 of 3 ›」`Label/Medium` 绑 Text/Placeholder；选项 radius 12（`Radius/Card Small`）padding 8，序号徽标 20×20 radius 6，底色绑的是 Interaction/Press（`0.05`）而不是 Bg/Subtle；描述 `Body/Medium` 绑 Text/Tertiary；三个母版集 194 处可见颜色里 180 处绑定本地 Theme，未绑的只有 lucide/check 内部 vector 描边（`#000`，未选态下不可见）和 `_Voice Button` 里 Icon/Mic 的 vector 填充；底部 `_Voice Button`（Icon Button Ghost 32）+ Skip（Button Secondary）+ Send（Primary，禁用；Single 变体没有 Send，由选项本身提交）。
- Option：Multiple 用自绘 16px 复选框（radius 5，描边 0.12，lucide/check；Selected 黑底白勾）；Single 用 lucide/arrow-right 代替单选，Default 隐藏箭头、Hover / Press / Selected 显示箭头；Hover 底绑 Interaction/Hover（0.02）、Press 绑 Interaction/Press（0.05），Selected 复选框底 Text/Primary、勾绑 Bg/Base；Disabled 为整体 opacity 0.4，不改任何填充。
- Notice（「? Notice」行）是 Follow-up Questions 的布尔属性 `Show Notice` + 文本 `Notice`，母版四个变体默认关闭，只在 section 示例 `4928:1818` 打开。
- Custom Answer（Other…）Status 只有 Default / Hover / Press / Selected / Disabled；正在输入的状态（pencil-line + 「 Describe...」）只画在 detached 示例帧 `5620:2417`。
- 组件描述填的是搜索关键词（「Clarification card, Follow-up prompt, … 追问, 澄清问题」），不是用法说明。

### ❖ Ledger

页 `6068:15760` 和子页「↪ Design @Yiqi」`6068:15761` 都是空画布（`get_metadata` 返回无子节点）。

## 实现方式

- Figma：三组都用 Auto Layout + 变体集 + 布尔 / 文本 / 实例替换 / slot 属性组织，间距、圆角、颜色绑定本文件 Theme 的 `Space/*`、`Radius/*`、`Color/*` 变量（Message Actions 有 6 处颜色 / 圆角指向其他库的 remote 变量）；Message Actions 的评价菜单与 Follow-up 的复选框是手搭，而非库内 Menu / Check box 实例。
- 代码：`Message` 用 `tv` slots（root / body / content / actions）+ `role` × `variant`，样式走 `src/index.css` 的语义 token；动作按钮复用 `IconButton`；没有 Follow-up 组件，`agent-task-queue` 模式内部有一份 `TaskClarification`（分步提问、单选、自定义输入、pending / 校验 / 错误态）；`confirmation` 提供可复用的卡壳（`oreo-paper-card`，radius 16，`border-subtle` 描边，`shadow-panel`，右对齐 footer）。

![代码 confirmation：Follow-up 卡片的同角色 peer（亮色）](../evidence/figma-agent-message-20261129/code/light-confirmation-peer.png)

## 问题清单（问题｜证据｜影响｜优先级｜建议最终态）

优先级：P0 阻塞 / 需先决策；P1 必须修改；P2 可选优化。

### 跨页系统性问题

范围：上表三页的说明 section 与全部托管母版（Ledger 空页除外）。

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| S1 | Message Actions 混入其他库的 remote 变量：Item 的 Hover 底色绑 `Color › Color/Interaction/Hover`（值 0.04），评价菜单底色与菜单项文字绑 remote 副本的 `Theme › Bg/Surface`、`Theme › Text/Primary`，Tooltip 文字绑 `Color › special/white`，菜单项圆角绑 `Layout › radius/m`、Tooltip 圆角绑 `Sizing › Radius/radius-6` | `5565:6580`、`5565:6639`、`5565:6643`、`5565:6641`、`5565:6582`、`I5565:6582;5135:5682`；三个母版集 47 处可见颜色中 6 处 remote | 这些节点不跟随本文件 Theme 的 Oreo / Dark Oreo 模式，hover 深浅与库内其他组件不一致 | P1 | 全部改绑本文件 Theme：Interaction/Hover、Bg/Surface、Text/Primary、Text/On Inverse；圆角改绑 `Radius/*` |
| S2 | 语义错位的绑定：Follow-up 序号徽标底色绑 Interaction/Press（反馈层 token）而非 Bg/Subtle；选中复选框的勾绑 Bg/Base 而非 Text/On Inverse | `I4927:1334;4925:1264`（10 处）、`4925:1311` | 亮色下看不出；暗色或改 token 值时徽标会跟着按压反馈一起变 | P2 | 徽标底改 Bg/Subtle（与 Message Light 气泡同源），勾改 Text/On Inverse |
| S3 | 按「检查维度」三组都缺 focus-visible 与键盘态；Message Actions 缺 pressed / disabled / copied；Follow-up 缺 loading / submitted / error | 各组件集变体清单（见下） | 代码实现时无依据，只能自行发明 | P1 | 每个可交互原子至少补 Focus 变体（可复用 `Color/Border/Focus`），其余按各节 |
| S4 | 页面状态标记无图例：🔵 / 🚧 在 Welcome、Contribution Workflow 都没定义；❖ Message 同时挂 🔵 和 🚧；Ledger 挂 🔵 但是空页 | 页面列表；`0:1`、`4568:45` 文本全文检索 | 审核人无法判断哪些页真的待审 | P2 | 在 Contribution Workflow「00 · Start here」加一行图例，并把 Message / Ledger 的标记改到真实阶段 |
| S6 | 组件规则四部分里「布局模式」未被审到：Message 在对话流里的最大宽度与堆叠、Follow-up 卡片相对 turn 的位置、多张卡片连续出现 | 三页说明 section 都只有单实例示例；Figma Message 的 Design 子页有「Template – Conversation」但未与母版链接 | 代码实现时只能按 docs 示例的 `max-w-xl` 猜 | P2 | 每页补一个「在对话流中」示例（真实宽度、相邻 turn），并在描述里写最大宽度规则 |
| S5 | 说明 section 与组件内残留模板 / 自动命名 | 标题层叫「Floating Chip Text」（`5870:216`、`5616:9182`）；Follow-up 内大量「Frame 2147239004」；Message Actions 的 Hover 示例帧仍叫「Example / Default」，Time 帧在三个变体里叫「Icons」 | 违背工作流「语义分组」要求，代码映射时需要猜 | P2 | 按角色重命名（Heading / Answers / Time / Progress…） |

### ❖ Message

范围：页 `4006:6` 的说明 section 与 6 个变体母版、`_Message Bubble` 2 个变体；对照代码 `src/components/message` 与 `/message` 亮 / 暗渲染。验证方式：改完后重跑 `/message` 亮 / 暗截图与 computed style 对比。

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| M1 | Figma 与代码的变体模型不同：Figma 是 Bubble × Side × Emphasis（原 Style，2026-11-29 已改名）+ 头部 Name / Time，代码是 role × variant，助手永远扁平、没有 Name / Time、没有强调气泡 | `5838:6297` 属性定义 vs `message.variants.ts` | 两端无法互相描述；代码的 `MessageActions` 虽可放进任一 role，但文档示例只在助手 turn 挂 actions | P0（决策） | 二选一并写进任务卡：a) Figma 把 Side 改成 Role（User / Assistant），Style 只对 User 气泡有效；b) 代码补 `name` / `time` 头部与 `tone="dark"`。建议 a + 代码补头部 |
| M2 | 气泡视觉规格不一致 | Figma：填充 `#000@0.05`、无描边、radius 24（60% 平滑）、padding 16 / 10、与头像 gap 8。代码：`bg-base` + 1px inset ring `border-subtle`、radius 16 / 右下 6、padding 14 / 8、gap 12（computed style 见证据目录 `code/computed-styles.json`） | 同一组件两种长相 | P1 | 定一处为准（建议 Figma 的实心浅灰 + Container 圆角，代码改 `message.variants.ts`，平滑用仓库 `src/lib/surfaces.css` 的 squircle） |
| M3 | 头像实例内有 17 层 IMAGE 填充和 0.5px `#000@0.09` 描边，Avatar slot 不是 auto-layout | `5852:6406` 及其余 5 个变体 | 母版臃肿，换头像时描边与库 Avatar 不一致 | P2 | 让 Avatar 实例使用 ❖ Avatar 自己的默认，slot 改 auto-layout |
| M4 | Actions slot 里的 Message Actions 实例覆写 padding-left 6（`Space/x3`），母版是 4 且未绑定 | `5869:6764` vs `5565:6623` | 动作行与正文左缘对不齐的来源不唯一 | P2 | 母版定 padding 并绑定变量，实例取消覆写 |
| M5 | 文案 / 杂项：「Message / No identity」帧的 caption 写「No avatar」；页面外游离实例 `6059:6577` | `5870:334` / `5870:337`；页 `4006:6` 顶层 | 读文档时标签对不上 | P2 | 改 caption，删或归位游离实例 |
| M6 | ↪ Design @Nicole 子页堆了与 Message 无关的母版集（ListRow、Card、Carousel、EntityCard、两份 Free/Prompt） | `4006:4129` 顶层 37 个节点、45 个母版 | 这些属于 Interactive card / Media（🚧）范围，混在 Message 草稿页容易被一起发布 | P2 | 迁到对应组件的 Design 子页或加「不随 Message 发布」标注 |

### ❖ Message Actions

范围：页 `5561:4022` 的说明 section、Message Actions 5 个 State、`_Message Action Item` 2 态、`_Message Action Menu`；对照代码 `MessageActions / MessageAction / MessageCopyAction` 与 `IconButton`。验证方式：定稿后对照 `/message` 的 actions section hover / focus 录屏，Figma 侧核对 Menu 实例与 Item 各态。

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| A1 | 可见性策略相反：Figma 说明「Actions remain available below the response」（常驻，hover 只加时间戳）；代码是整条 turn hover / focus 才淡入 | `5616:9202`；`message.variants.ts` actions `opacity-0 group-hover/message:opacity-100` | 行为级分歧，影响所有对话模板 | P0（决策） | 二选一并写进组件描述与代码 docs：a) 保持 hover + focus-within（代码现状，已有键盘路径），但要补触屏 tap 入口；b) 常驻，则要核对与正文的静止密度。两者都不应再叠一套 hover 时间戳 |
| A2 | 动作集合不同：Figma copy / rate 菜单 / read aloud；代码 copy（含 ✓ 反馈）/ regenerate / 👍 / 👎 | `5565:6586` 变体；`src/pages/MessageDocs.tsx` | 两端功能互不覆盖；Figma 没有 copied 反馈，描述却写「clear feedback for each action」 | P1 | 定最终集合（建议 copy✓ · 评价 · 朗读 · 重新生成可选），评价是内联双按钮还是菜单二选一，不要两边各一套 |
| A3 | 时间戳重复且不合规范：Actions hover 时间戳 Inter Regular 10 未挂样式；Message 头部已有 Time（Label/Small 12） | `5565:6593`；`5852:6411` | 库里最小字号样式是 12，Inter 10 是孤例；同一信息两处 owner | P1 | 去掉 Actions 里的时间戳，由 Message `Show time` 负责；若必须保留，用 Body/Small 并绑 Text/Tertiary |
| A4 | Rate 菜单是手搭的，不是 ❖ Menu 实例 | `5565:6639` 内 Menu Item 为普通 frame，Inter Medium 14 覆盖 Label/Medium，radius 变量 `radius/m` 来自 Theme 之外 | 与 2026-11-29 刚迁完的 Menu 2.0（母版 `5367:3537`）脱节 | P1 | 换成 Menu + Menu Item 实例，图标用 Start Icon |
| A5 | 状态缺口：Item 只有 Default / Hover；Good / Bad response 态的 thumbs 图标仍是 `#838383`，与未选无色差 | `5565:6577`；`5565:6609` / `5565:6616` | 「selected rating stays visible」只靠图标形状辨认；无 pressed / disabled / focus | P1 | 补 Press（Interaction/Press）、Focus、Disabled、Selected（Text/Primary 或实心图标） |
| A6 | Hover 变体内嵌 Tooltip 实例（24×24 组件里放 46×25 的 tooltip，层名「Rate response」文案「Copy」） | `5565:6582` | tooltip 溢出组件边界，影响实例布局；tooltip 不是按钮的一部分 | P2 | tooltip 放到示例层，组件只保留 hover 底色 |
| A7 | Visibility 示例里的「Message」是手打文本框，不是 ❖ Message 实例 | `5616:9196`、`5616:14650` 等 | 不满足「预览使用实例」 | P2 | 换成 Message 实例并打开 Show actions |
| A8 | 尺寸与代码不一致：Item 24px / radius 6；代码 IconButton sm 28px / radius 8（`--radius-control`） | `icon-button.tsx` sm = `size-7`、rectangle = `--radius-control`（8px）；computed style 见 `code/computed-styles.json` | 动作行高度、对齐基线不同 | P2 | 定一档（建议 Figma 补 Icon Button 的 sm 规格或代码加 `xs`） |

### ❖ Follow-up questions

范围：页 `4897:2749` 的说明 section、Follow-up Questions 4 个变体、`_Follow-up Option` 10 态、`_Follow-up Custom Answer` 5 态；代码侧对照 `agent-task-queue` 的 `TaskClarification` 与 `confirmation`（源码 + `/confirmation` 渲染）。验证方式：组件落地后在 docs 页逐态截图，并与 Figma 变体一一对应。

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| F1 | 代码没有独立的 Follow-up 组件 | `src/components` 无 follow-up / question card；`agent-task-queue` 的 `TaskClarification`（`index.tsx:361-487`）已有分步提问、单选、自定义输入与 pending / 校验 / 错误态，但是模式内部实现，不是共享组件 | 这页是 Figma 先行（路线 A）的第 04 步产物，还没进入 05 | P1 | 以 `TaskClarification` 为起点抽成共享 Follow-up Questions 组件；卡壳复用 `confirmation` 的 `oreo-paper-card` + 右对齐 footer（源码对比：两者 radius 16 相同；confirmation 描边 `border-subtle` 0.09 + `shadow-panel`，Figma 卡片描边绑 Border/Default 0.12、无阴影，需定 Border/Default 还是 Border/Subtle）；复选用库 Check box；交付 docs 页 + playground，并让 agent-task-queue 改为消费它 |
| F2 | 选项复选框手绘，未用 ❖ Check box / Radio（页 `4999:10374`）；Single 用 arrow-right 代替 radio，而 Selected 只比 Default 多一个箭头、比 Hover 少一层 0.02 底色 | `4925:1270` 自绘框；follow-up-option-set.png 第 4、5 行（Hover = 箭头 + 0.02 底，Press = 箭头 + 0.05 底，Selected = 箭头、无底） | 静止的已选项读起来像一个被 hover 的未选项；复选样式与库其他表单不一致 | P1 | 复选用库组件实例；Single 的 Selected 需要独立表现（例如实心箭头 + Text/Primary 或 Interaction/Press 底） |
| F3 | 状态缺口：Custom Answer 没有 Editing / Input 态（只在 detached 帧 `5620:2417` 画了）；Option Disabled 仅整体 opacity 0.4；没有 submitted / answered / collapsed、loading、error、focus；进度 chevron 没有 hover / 首尾禁用 | 组件属性定义；`5620:2417` 非实例 | 代码实现时提交后的卡片形态无依据 | P1 | 把 Input 态并入 Custom Answer 变体；补 Answered（只读摘要）与 Focus；chevron 做成 Icon Button 实例 |
| F4 | Send 按钮实例用了「Type=Primary, Status=Press, Disabled=True」 | `4927:1318` | Press 与 Disabled 不应同时成立 | P2 | 改为 Status=Default, Disabled=True |
| F5 | 文案：`Other...`、` Describe...`（前导空格、三个句点）；caption「Status / Input」对应的帧名是「Selected with notice」 | `4925:1407`、`5620:2605`、`5620:2422` | 渲染文案不干净 | P2 | 用省略号 `…`，去前导空格，帧名与 caption 对齐 |
| F6 | Overview 示例是 0.845 倍缩放的 detached 拷贝（图标 13.52px 等小数尺寸） | `4909:1254` | 不满足「预览使用实例」，缩放后像素模糊 | P2 | 换成 Follow-up Questions 实例 |
| F7 | 组件描述填搜索关键词而非用法 | `4927:1640` / `4925:1399` / `4925:1425` description | 与 Message 系列描述格式不一致，读者看不到属性含义 | P2 | 描述写用途 + 属性说明，关键词可留在末尾一行 |

### ❖ Ledger

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| L1 | 🔵 页与 Design 子页均为空 | `6068:15760`、`6068:15761` 无子节点 | 无内容可审 | P0（待 owner 确认） | owner（@Yiqi）确认内容位置或撤掉 🔵 |

## 需要设计师决定的事项

1. Message 的变体语义：Side（Left / Right）还是 Role（User / Assistant）？Dark 气泡是用户气泡的强调样式，还是通用 tone？
2. Message Actions 常驻还是 hover 显示？时间戳归 Message 头部还是 Actions？
3. 评价动作：内联 👍 / 👎（代码现状）还是单图标 + 菜单（Figma 现状）？是否保留 regenerate 与 read aloud？
4. Follow-up Single 选择用箭头代替 radio 是否维持？若维持，Selected 态怎么表现？
5. Action Item 24 / radius 6 与代码 IconButton sm 28 / radius 8 哪个是标准？

## 对 Oreo UI 的启发

- 先做 S1 的 remote 变量清理与上面五项决策，再进入 Message 代码对齐（M2）与 Follow-up 代码实现（F1）；Message Actions 的 rate 菜单换 Menu 实例（A4）可以独立先做。
- Follow-up 代码实现不是从零开始：`TaskClarification` 已有状态机，`confirmation` 已有卡壳；要做的是抽成共享组件并让两处消费。

## 采用状态

- 2026-11-29 下午：用户要求修前三页，已在 Figma 里直接改掉下列项（只动三页的母版与说明 section，未改组件代码）：
  - Message：M4（Actions 实例左边距统一为 4，母版与实例都绑 `Space/x2`）、M5（caption 改「No identity」，游离实例移到 ↪ Design @Nicole 页并改名）、六个 Avatar slot 改为 auto-layout。M3 撤回：17 层图片填充和描边来自 ❖ Avatar 母版本身，不是 Message 的覆写。
  - Message Actions：S1（Item Hover 底色改绑本地 `Interaction/Hover`；评价菜单重建为 ❖ Menu + 两个 Menu Item 实例，原手搭菜单及其 remote 变量一并移除）、A4（同上）、A3（时间戳改挂 `Body/Small`，Time 帧 hug，三个「Icons」帧改名 Time）、A5（`_Message Action Item` 新增 Press / Selected / Disabled 变体；Good / Bad response 的 thumbs 改用 Selected）、A6（Tooltip 从 Hover 变体移出，作为示例层的绝对定位实例放在 Hover action 示例下）、A7（三个 Visibility 示例改为 ❖ Message 实例，Bubble=False、无头像与名字、Show actions 开，携带原文与原 State；示例帧改名 Default / Hover / Hover action / Tap / Bad response / Reading）。
    - 后续（同日晚些）：A5 的 Selected 变体被用户删除、A6 的散装 Tooltip 示例被 item 内置 overlay 取代，见 [Figma · _Message Action Item 内置 hover overlay](2026-11-29-figma-message-action-item-overlay.md)；A5 因此重新打开。
  - Follow-up：F2（Multiple 五个状态改用库 Checkbox Small 实例，Selected 用 Active；Single Selected 改为 `Bg/Subtle` 底 + `Text/Primary` 箭头）、S2（15 个序号徽标底色改绑 `Bg/Subtle`；旧手绘勾随复选框一起移除）、F3 部分（`_Follow-up Custom Answer` 新增 Status=Input 变体：pencil-line 图标 + `Text/Primary` 正文，按设计师的脱离帧复刻）、F5（Response 默认值与两处脱离帧文案改为 `…`）、F6（Overview 示例换成 Follow-up Questions 实例，不再缩放）、F7（三个组件描述改为用法 + 属性，关键词留在末行）。
  - F4 撤回：❖ Button 母版的禁用态只有 `Status=Press, Disabled=True` 这一种，Follow-up 没有用错，是 Button 库的命名问题。
- 未动、仍待决策或设计：M1 / A1 / A2 / A8 五项决策；Focus 态（库内 Button / Icon Button 也没有 Focus 变体，需先定库规范）；Follow-up 的 submitted / answered / loading / error 态与进度 chevron 的按钮化；M6（Design 子页无关母版迁移）与 S4（🔵 / 🚧 图例）归 owner。
- 2026-11-29 傍晚，用户两条补充意见已改：
  - Message 的 `Style: Light / Dark / -` 不是明暗主题，黑色气泡是强调样式 → 变体轴改为 `Emphasis: False / True / -`（`_Message Bubble` 同步为 `Emphasis: False / True`），说明文案、caption（Default bubble / Emphasized bubble）与两个组件描述同步更新。颜色绑定未动（强调底仍是 Text/Primary + Text/On Inverse，若要改为 Bg/Inverse 另定）。
  - Message Actions 的 `State: Default / Hover / Reading / Good response / Bad response` 把 hover、播放、评价三件事混在一个轴 → 拆成 `Rating: None / Good / Bad` × `Reading: False / True`（6 个变体），时间戳由 `Show Time` 布尔控制（默认关，绑定到每个变体的 Time 帧），原 Hover 变体的 4 个实例迁到 Rating=None + Show Time 开后删除；hover 反馈只留在 `_Message Action Item` 上。
  - 评价菜单不单独做组件 → 删除 `_Message Action Menu` 母版集及其说明页 footer，Feedback / Tap 示例直接放 ❖ Menu 实例（两个 Menu Item）；说明 section 高度与底部 footer bar 按模板重排。
  - 对应截图：`figma-after/message-appearance-emphasis.png`、`message-actions-section-v2.png`、`message-actions-set-v2.png`。
- 改后截图在 `evidence/figma-agent-message-20261129/figma-after/`。

## 证据与验证限制

- 证据目录：[evidence/figma-agent-message-20261129](../evidence/figma-agent-message-20261129/)，`figma/` 为 MCP 导出的 section 与母版截图，`code/` 为 `/message` 亮 / 暗两套 section 截图与 Playground 截图。
- Figma 侧读取的是节点属性（填充、描边、变量绑定、组件属性定义），未读取原型交互与 Smart Animate；Figma 60% 平滑圆角在截图里按 Figma 渲染，代码侧未逐像素比对。
- 代码侧只跑 Oreo 主题（亮 / 暗），Claude / OpenAI / ASCII 预设未覆盖；窄屏、键盘焦点、减少动态效果未在本次录制。
- 未做外部参考检索：本次是库内设计与代码的一致性审计，外部参考不改变映射结论。
- Figma 侧没有 Dark Oreo 模式截图：切换模式属于改文件，本次只读；颜色是否跟随模式以变量绑定为准（见各节绑定统计）。

| 镜头 | 目标与 peer | owner / 规则 | 结果 | 证据 |
| --- | --- | --- | --- | --- |
| 入口行为 | Rate 菜单的按下 / 关闭 / 焦点回归；Follow-up 进度 chevron | ❖ Menu、IconButton | unverified（未读原型交互） | A4、F3 |
| 加载 | Follow-up 提交后的 pending；Message Actions 的 Reading | 无共享 owner | gap（Figma 无 pending / submitted） | F3 |
| 空态 | Follow-up 无选项 / 无题干 | — | N/A：卡片始终有题干，无选项态未定义，归入 F3 | F3 |
| 动作 | Message Actions vs 代码 actions；Skip / Send vs Button | IconButton、Button | mismatch | A1、A2、A8、F4 |
| 带标题滚动面 | — | — | N/A：组件级，不含滚动容器 | — |
| 图标与颜色 | 三组文字 / 图标 / 反馈层颜色 | Theme `Color/*`、`src/index.css` | 绑定基本完整；mismatch 在 remote 变量与语义错位 | S1、S2、A5 |

证据文件清单（目录 `evidence/figma-agent-message-20261129/`）：

| 文件 | 内容 | 条件 |
| --- | --- | --- |
| `figma/message-section.png` | ❖ Message 说明 section `5870:205` 全貌 | Figma MCP 导出，长边 2048 |
| `figma/message-set.png` | Message 母版集 `5838:6297` 六变体 | 同上，原尺寸 629×518 |
| `figma/message-actions-section.png` | ❖ Message Actions 说明 section `5616:9170` | 长边 2048 |
| `figma/message-actions-set.png` | Message Actions 母版集 `5565:6586` 五态 | 原尺寸 629×266 |
| `figma/message-actions-feedback.png` | Feedback 示例组 `5616:9255`（Rate 菜单、Good / Bad） | 原尺寸 629×440 |
| `figma/follow-up-section.png` | ❖ Follow-up 说明 section `4901:7662` | 长边 2048 |
| `figma/follow-up-set.png` | Follow-up Questions 母版集 `4927:1640` 四变体 | 原尺寸 1198×728 |
| `figma/follow-up-option-set.png` | `_Follow-up Option` `4925:1399` 十态 | 原尺寸 1150×584 |
| `code/light-*.png` / `code/dark-*.png` | `/message` Doc 视图的 pair / actions / actions-hover / avatar / flat section 裁切，以及 Playground 整页 | headless Chromium，视口 1280×900，deviceScaleFactor 2，Oreo 主题亮 / 暗（暗色通过根节点 `theme-dark`） |
| `code/light-confirmation-peer.png` | `/confirmation` Doc 视图 Basic section | 同上，亮色 |
| `code/computed-styles.json` | 用户气泡、动作按钮、动作行、头像列的 computed style | 同上，亮 / 暗 |
| `figma-after/*.png` | 修复后的 Figma 截图：Message Identity 示例、Message Actions 母版集 / Item 母版集 / Feedback 示例 / Visibility 示例 / Hover action 示例、Follow-up Option 母版集 / Custom Answer 母版集 / Overview 示例 | Figma MCP 导出，2026-11-29 修复后 |

## 复审：❖ Follow-up questions 说明页 `4901:7662`（2026-11-29 傍晚）

用户要求对 `node-id=4901-7662` 再 audit 一遍。本节是在上面「采用状态」里 Follow-up 的修复落地之后做的二次只读复查（Figma 未改），依据同一套工作流检查维度。方法：`get_metadata` 读结构 → `get_screenshot` 看渲染 → `get_variable_defs` 核变量绑定；代码侧只核了字体 token（`src/index.css`）。

![复审：Follow-up 说明页全貌 `4901:7662`](../evidence/figma-agent-message-20261129/figma-recheck/follow-up-section-recheck.png)

### 已确认修复

- F6：Overview 示例已是实例 `6241:858`「Follow-up Questions / Overview Example」，不再是缩放的脱离拷贝。
- F3（部分）：`_Follow-up Custom Answer` `4925:1425` 已有第 6 个变体 `Status=Input` `6241:846`。
- F5（文案部分）：渲染里的省略号已是 `…`。

### 仍开着 / 新发现

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| R1 | Input 态的示例仍是脱离帧，没换成实例。`Status=Input` 变体已经做出来了，但说明页第三个示例 `5620:2417` 里的卡片 `5620:2499`「Follow-up Questions」是 **frame 不是 instance**，整张卡手搭 | `5620:2499`（frame，兄弟示例 `4928:1751` / `4928:1818` / `4928:1977` 都是 instance） | 违反工作流「预览调用真实组件」；母版再改不会同步到这张卡，新加的 `Status=Input` 变体在说明页等于没被用上 | P1 | 换成 Follow-up Questions 实例，内层 Custom answer 设为 `Status=Input`（若该属性没透出，先在卡片母版上 expose），删掉手搭帧 |
| R2 | 同一张脱离帧的帧名与 caption 对不上：帧名「Question card / Multiple selection — Selected with notice / Example」、状态帧 `5620:2419`「Status / Selected with notice」，渲染出来的 caption 却是「Status / Input」；且与上一个示例 `4909:1327` 同名 | ![Input 示例](../evidence/figma-agent-message-20261129/figma-recheck/follow-up-input-detached.png) `5620:2417`、`5620:2419` | 两个同名示例帧，图层面板里分不出来；F5 这一半没改到 | P2 | 帧名与状态帧改为 Input，与 caption 一致 |
| R3 | 脱离帧内部残留自动命名与隐藏层：`Frame 2147239010` / `Frame 2147239009` / `Frame 2147229257`×2 / `Frame 2147229259`；隐藏的 `Option 1`–`Option 4`（Option 3 与 Option 4 都压在 y=112 重叠）、`Number`、`Line 61`、两处 `(Multiple selections)`；`Answers` 帧高 36 但隐藏子层在 y=112 高 54，已经出界 | `5620:2499` 子树 | S5 在这一页还没清；随 R1 一起消失 | P2 | 随 R1 删除整帧即可，不必单独改名 |
| R4 | 图标命名空间在同一张卡里混了三套：`Icon/Question`（Notice）、`Icon_Small/Chevron_Right`（进度左右箭头）、`Oreo Icon/pencil-line`（输入态）。而且左箭头用的也是 **Chevron_Right**（翻转），尺寸 `16.000001398764653` 非整数、在 18px 高的父帧里定位到 y=17 | `5620:2504`、`5620:2514`、`5620:2519`、`5620:2606` | 图标来源不统一，换图标库时漏改；小数尺寸渲染发虚 | P2 | 统一到 Oreo Icon 一套；左箭头用 chevron-left 本体而不是翻转；尺寸取整 |
| R5 | Overview 的底图溢出容器被裁：`Mockup Container` `4909:1252` 宽 552，内层 `Img` `4909:1253` 宽 629，右侧多出 77px 被裁掉，渐变块右上/右下圆角丢失（左侧圆角完好） | ![Overview 渐变右侧被裁](../evidence/figma-agent-message-20261129/figma-recheck/follow-up-overview-clipped.png) | 说明页首屏主视觉缺角；629 正好是旧母版集宽度，是 F6 换实例时留下的残留尺寸 | P2 | `Img` 宽度改回 552（或让它 fill 容器），卡片实例保持居中 |
| R6 | 示例列左边不齐：Overview 的 Mockup Container x=454 / 宽 552，下面三节的 Examples 列 x=451 / 宽 555，右边对齐但左边差 3px | `4909:1252` vs `4909:1321` / `4909:1346` / `4909:1336` | 首屏主视觉与下面的示例列不在同一条竖线上 | P3 | 统一为 x=451 / 宽 555 |
| R7 | 状态覆盖不均，且 Single 的说明与示例对不上：文案写「Uses a directional arrow instead of checkboxes」，但 Single 示例只给了 Default 态，而 Default 态按母版定义就是**不显示箭头**，读者看不到箭头，也看不到 F2 刚改过的 Selected（Bg/Subtle 底 + Text/Primary 箭头）。Compact 同样只有一态 | ![Single selection 示例无箭头](../evidence/figma-agent-message-20261129/figma-recheck/follow-up-single-selection.png) `4909:1347`、`4909:1337` | 这一页讲清楚的只有 Multiple；Single / Compact 的差异点没被演示 | P2 | Single 至少补一个 Selected（或 Hover）示例；Compact 补一个带描述的对照，caption 沿用「属性 / 取值」格式 |
| R8 | 这一页混了两套字体 / 尺寸 token：组件与说明文字走 Mona Sans 的 `Label/*`、`Body/*`，而 Footer 实例 `4909:1352` 走 `text-sm/leading-normal/normal`（`font/family/font-sans` = **Geist**、`font/line-height/leading-5` = 20）；描边宽度同时存在 `描边粗细 border-width/1` 与 `border-width/w-100`，值都是 1 | `get_variable_defs` on `4901:7662` / `4909:1234` / `4909:1352`；代码侧 `src/index.css:12` `--font-sans: "Mona Sans Variable"`，全仓库无 Geist | Geist 与代码不符；两套 border-width 变量是重复 token。Footer 是共享实例，问题不止这一页 | P1（库级） | Footer 改挂 Mona Sans 的 `Body/*`；两个 border-width 合并成一个，另一个标 deprecated。需 owner 决定保留哪套命名 |
| R9 | Notice 示例的文案就是字面「Notice」，不是真实提示句；包裹帧 `4908:1234` 名字是一个空格 | `5620:2506`、`4928:1818` 的 Notice 文本；`4908:1234` | 占位文案进了说明页；空名帧在图层面板里不可读 | P3 | Notice 换成真实句子（如「You can pick more than one」）；外框改名 Page / Content |

上一轮已记录、这次复查仍然成立、不重复列表的：F1（代码侧没有独立 Follow-up 组件）、F3 余下的 submitted / answered / loading / error / focus 与进度 chevron 按钮化、S3（focus-visible）、S6（对话流里的布局模式示例）。

## 后续修订

- 2026-11-29（第四次修订）：按用户要求复审 ❖ Follow-up questions 说明页 `4901:7662`，确认 F6 / F3 部分 / F5 文案已修，新增 R1–R9，截图在 `figma-recheck/`。
- 2026-11-29：首次记录。
- 2026-11-29（第三次修订）：Message 的 Style 轴改为 Emphasis；Message Actions 的 State 轴拆为 Rating × Reading + Show Time；`_Message Action Menu` 组件删除，示例直接用 Menu 实例。
- 2026-11-29（第二次修订）：按用户要求在 Figma 里修复前三页可直接修的项，见「采用状态」；新增 `figma-after/` 截图。
- 2026-11-29（同日修订）：首版误判「三组颜色全部未绑变量」，原因是脚本只读了 `boundVariables.fills[i].color`，而别名在 `boundVariables.fills[i]` 本身；用户指出后重扫三页，颜色绑定实际基本完整。S1 改为 remote 变量问题，S2 改为语义错位绑定，相关段落与结论同步更正。
