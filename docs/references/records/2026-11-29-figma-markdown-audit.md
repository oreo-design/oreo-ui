# Figma · Agent · Markdown 说明页审计（仅 Figma）

- 原分析日期：2026-11-29
- 原始来源 URL：<https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=5907-640>（🚧 Oreo Agentic UI Library - Pro version，页 `❖ Markdown 🔵` `4009:3335`（12-09 起页名已无蓝点），说明 section `Markdown` `5907:640`）
- 作者／产品：Oreo UI 设计库（页面署名 `↪ Design @nicole`）
- 原聊天标题与 ID（若有）：本次会话，无历史 ID
- 分类：Figma 库审计 / Agent · Response content

**范围：只审 Figma。** 本次不做 Figma↔代码一致性比对，代码侧的实现差异不在结论里（规则 I 系列整组不适用）。

**审计只读，修复不是。** 审计阶段未写入任何东西；用户看过结论后授权「全部做好」，同日按 `oreo-figma-linear-sync` 的流程在 Pro 主文件上改掉了其中 9 条（MD5、MD7 只完成一部分；MD2 / MD3 / MD11 的结果后来被他人改动覆盖，见「现场复核（2026-12-09）」），改动清单全程记录，并已同步 Linear。

---

## 讲了什么／实际看到了什么

### 范围表

| 项 | 值 |
| --- | --- |
| 页名（原始） | `      ❖ Markdown 🔵` |
| 页名（剥标记） | Markdown |
| 页 id | `4009:3335` |
| 说明 section | `Markdown` `5907:640`，1261×2966 |
| Main Frame | `5907:641`，GROUP（符合规则 G2） |
| 草稿子页 | `↪ Design @nicole` `5952:34269` |
| 页内母版 | 8 个公开 + 3 个私有；**另有 1 个私有母版集不在页上**（见 MD1） |

母版清单：

| 母版 | id | 类型 | 变体／属性 | 本文件实例数 | 托管位置 |
| --- | --- | --- | --- | --- | --- |
| Markdown / Heading | `5918:664` | COMPONENT_SET | `Level: H1\|H6\|H2\|H3\|H4\|H5` + `Text` | H2=4、H4=4，其余 0 | `❖ Heading` 行 |
| Markdown / Paragraph | `5919:699` | COMPONENT | `Text` | 43 | `❖ Paragraph` 行 |
| Markdown / List | `5919:710` | COMPONENT_SET | `Type: Bulleted\|Task\|Numbered` + 3 SLOT | 各 4 | `❖ List` 行 |
| Markdown / Divider | `5919:705` | COMPONENT | — | 8 | `❖ Divider` 行 |
| Markdown / Inline Code | `5903:507` | COMPONENT | `Code` | 5 | `❖ Inline Code` 行 |
| Markdown / Blockquote | `5903:519` | COMPONENT | `Quotation` | 5 | `❖ Blockquote` 行 |
| Markdown / Code Block | `5903:509` | COMPONENT | `Language`、`Code`、`Show language`(BOOL) | 4 | `❖ Code Block` 行 |
| Markdown / Table | `5903:526` | COMPONENT | `Rows`(SLOT) | 4 | `❖ Table` 行 |
| _Markdown Code Copy | `5905:720` | COMPONENT_SET | `State: Default\|Copied` | 3 | 隐藏帧 `5926:644` |
| _Markdown Table Header | `5903:524` | COMPONENT | `Value` | 9 | 隐藏帧 `5913:695` |
| _Markdown Table Cell | `5903:522` | COMPONENT | `Value` | 18 | 隐藏帧 `5913:695` |
| **_Markdown List Item** | `5948:627` | COMPONENT_SET | `Type: Bulleted\|Numbered` | 6 | **无父节点（MD1）** |

### 查过并判定为「没问题」的项

写下来是为了让后面的人不必重查，也避免把它们当成未覆盖项：

- **变量绑定完整**。页上 11 个母版树内 42 处可见填充 **42 处已绑**、0 处 remote、0 处裸值；描边 12 处中 9 处已绑（另 3 处是 Figma 给 COMPONENT_SET 画的 `#9747FF` 虚线框，不是设计填充）；另有 **138 处标量绑定**。用到的变量全部来自本文件 `Theme` 集：`Color/Bg/{Base,Elevated}`、`Color/Border/{Default,Subtle}`、`Color/Text/{Primary,Secondary,Tertiary}`、`Radius/{Card Medium,Card Small,Control}`、`Space/x1…x12`。
- **文字样式**：母版树内所有可见 TEXT 都挂了样式，无裸字号。
- **`Markdown / Table`**：描边绑 `Color/Border/Subtle`，圆角 16 已绑变量。
- **`Type=Task` 正确复用了库组件**：两个 Checkbox 是 ❖ Check box 集的实例（`Size=Small, State=Active` / `Size=Small, State=Default`），不是手绘 16px 方块（规则 F1 通过）。
- **表格第三列没有用错母版**：表头 `Time` 是 `_Markdown Table Header`（Medium），两行数据是 `_Markdown Table Cell`（Regular）。
- **`❖ Divider` 示例不是空的**：0.5px、`Border/Default`（亮 `#000@12%`）的细线，缩略图上几乎看不见但确实渲染（`figma/divider-row.png`）。
- **封面小样与 `❖ Table` 母版的表头底色一致**，都是 `Color/Bg/Elevated`，无实例覆写。
- **`↪ Design` 子页没有任何母版**，也没有别的组件的变体集（规则 A4 通过）。子页的 `Message UI` section（14337 宽）是富文本／超链接／内容卡片的调研稿，与本组件同域。
- **页面大标题 `Markdown` 是 Inter Medium 100、无文字样式** —— 但 `❖ Message` 页的同位节点 `5870:216` 完全相同，这是模板沿用的全库现状，不记为本页问题。
- **母版托管位置**（除 MD1 外）与 `❖ Message` 页一致：放在 `❖ <名>` 行内，不是叫「Footer」的帧里。
- **右缘不越界**（规则 G6）：最宽的 `❖ Table` 行示例 369+679=1048 < 1124；Main Frame 64+1133=1197 < 1261。
- **渲染文案干净**（规则 H2）：无前导空格、无 `...` 三连点、无中英标点混用。唯一的占位文案见 MD2。

---

## 问题清单

下表是每一条的落地状态（2026-11-29 同日修复，详见「采用状态」；其中 MD2 / MD3 / MD11 的结果在之后被他人改动覆盖，见「现场复核（2026-12-09）」）。清单正文保留发现时的原始描述，不改写成已完成的口吻。

| 已改 | 未改 |
| --- | --- |
| MD1 游离母版集 · MD2 游离 Example 帧 · MD3 钉死模式的手搭气泡 · MD4 12 个母版描述 · MD5 的描述部分 · MD6 Blockquote 行宽与命名 · MD7 的命名与 hug 部分 · MD9 图层名残留 · MD11 底部留白 | S1 focus-visible（待库级决策） · S2 边框粗细（待库级决策） · MD5 的 caption 部分（需重做页面呈现） · MD7 的 Copied 态展示 · MD8 变体下拉顺序（API 改不了） · MD10 Inline Code 圆角（刻度里没有 6） · MD12 H6 字重 · MD13 链接元素 · MD14 marker 配色 |

### 系统性（库级）

**范围**：本页实测，并抽查 `❖ Message`、`❖ Tooltip`、`❖ Tag`、`❖ Check box / Radio` 四页。
**验证方式**：只读读取母版树的 `strokeWeight` 与变体轴；`#9747FF` 的 COMPONENT_SET 虚线框已排除。

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| S1 | 没有 focus-visible 态。本页唯一可交互件（代码块复制按钮）复用 `_Message Action Item`，其轴是 `Status: Default\|Hover\|Press\|Disabled`，无 Focus；而库自己的 **📖 Contribution Workflow**「检查维度」明确要求 default / hover / pressed / **focus-visible** | `5565:6577`（`❖ Message Actions` 页） | 键盘路径在设计侧完全没有依据 | P1 | 库级先定一套 focus 环 token 与画法，再统一补；不要在 Markdown 单页自创 |
| S2 | 全库没有统一的描边粗细。抽查四页：`❖ Message` 全 0.5（6 处）、`❖ Tooltip` 1 与 0.5 混用、`❖ Tag` 全 1.25（17 处）、`❖ Check box / Radio` 1／1.2／1.5 三种并存。Markdown 本页统一 0.5，与 Message 一致但与其余不一致 | 上述四页母版树读数 | 同一语义的边框在不同组件里粗细不同；0.5px 在非 Retina 下会消失 | P1 | 定一条库级边框粗细规则并落成变量（如 `Border/Width/Hairline`），各页按它统一 |

### 本页 · P1（必须改）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| MD1 | **`_Markdown List Item` 是个游离母版集**：`parent` 为 `null`，用 `findAllWithCriteria` 和原始递归遍历扫整个 `❖ Markdown` 页都**扫不到**它，但它 `removed: false`、带 **6 个活实例**（`Markdown / List` 的 Bulleted／Numbered 三行 Item 全部来自它），坐标 504×108 @ (-1550, 0) —— 正是说明 section 的 x 原点，像是被从页面树里摘了出去。影响面比「6 个实例」更大：封面小样（`5904:541`）与 `Example` 帧（`5984:48720`）里**真实渲染出来的** Bulleted／Numbered 列表行，逐个解析后主组件都是 `5948:628` / `5948:632`，即这个游离集。附带一处结构不对称：`Type=Task` 的行**不**用这个原子，是 `Tasks` slot 里的普通 FRAME（❖ Check box 实例 + Label 文本）。于是同一个变体集里并存两套组合模型——Bulleted／Numbered 是「固定 Item 实例 + continuation slot」，Task 是「纯 slot + 手搭行」 | `5948:627`；页扫描只返回 `5918:664`、`5919:710`、`5905:720` 三个 COMPONENT_SET；`get_screenshot` 对 `5948:627` 直接报 "invalid node selection … not on a visible page"，与 `parent: null` 互相印证；`figma/list-set.png` 是它渲染出来的样子（前两组每行一个实例） | 设计师在页面上找不到、点不开它，只能从实例反查主组件；任何基于页面的审计都会漏掉它；但它照样随库发布、照样驱动所有列表行 | P1 | 把它收进 `❖ List` 行（或与其他私有原子同一个容器），补描述 |
| MD2 | 唯一一份「组合与布局」证据没进说明 section：`Example` 帧（1124×676，含用户气泡 + 完整 markdown 回复）直接摆在**页面顶层**，不在 `5907:640` 里，左栏描述还是占位的 `x x x`，标题也只是泛泛的 `Example` | `5984:48597`（`parentType: PAGE`）；`figma/stray-example-frame.png` | 发布后这块不会出现在说明页；组件在真实宿主里的样子（规则 G5 的 layout 部分）等于没有 | P1 | 并入 Content Container 作为特性行，补真实标题与描述 |
| MD3 | 上述帧里的用户气泡是**手搭的**，而且靠**把主题模式钉死**来伪造黑底白字：`Blocks` 帧 `explicitVariableModes = {Theme: "5:0"}`（Dark Oreo），底色绑 `Color/Text/On Inverse`（**文字 token 当容器底色**），文字绑 `Text/Primary`。库里本来就有 `_Message Bubble`（`5851:6408`，`Emphasis: False\|True`），其 `Emphasis=True` 正确地绑 `Color/Text/Primary` 且不钉模式 | `5984:48677`；对照 `5851:6411`。`Text/On Inverse` 两模式取值为 亮白／暗黑，`Text/Primary` 为 亮黑／暗白 | 切到 Dark Oreo 时整页都翻、**只有它不翻**，会和深色卡片糊在一起；同时违反「库里有的不要手搭」（规则 F1）和「语义正确」（规则 D3） | P1 | 换成 `_Message Bubble` 的 `Emphasis=True` 实例，去掉模式钉死 |
| MD4 | **12 个母版的 description 全是空的** | 上文母版表，`description: ""` ×12 | 设计师在实例面板和资源搜索里看不到任何用法说明（规则 H1） | P1 | 每个母版补「用途 + 属性含义」，关键词最多放末行 |
| MD5 | 8 个特性行的左栏只有 `Title`，**没有描述、也没有 Fragment Mono 的 `Prop / Value` caption**。同库 `❖ Inline Citation` 页的 `Description Container`（`6000:2860`）是 `Title` + `Description` | `5918:662`、`5919:696`、`5919:708`、`5919:702`、`5907:750`、`5907:778`、`5908:1469`、`5908:1525` | 说明页只说了「有这个东西」，没说什么时候用、属性叫什么（规则 G1／G4） | P1 | 每行补一句描述 + 属性 caption |

### 本页 · P2（可选打磨）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| MD6 | `❖ Blockquote` 行是从模板的 **Footer 块**复制来的：宽 998 而其余 7 行都是 1124，左栏叫 `Footer Text Container` / `Footer Title` | `5907:777`、`5907:778`、`5907:779` | 模板残留，图层名误导代码映射（规则 G3） | P2 | 按其余行重建，宽 1124，改名 `Add-ons Description Container` / `Title` |
| MD7 | 两个藏私有母版的帧没调过尺寸也没统一命名：`Private · Code Block copy states`（100×100，装 145×72）、`Internal cell components`（160×100，装两个 160×36），都 `visible:false`、`clipsContent:false` | `5926:644`、`5913:695` | `State=Copied` 和两个表格原子在说明页上完全看不到，等于没文档（规则 C7 的同类） | P2 | 统一命名前缀，尺寸 hug，并把 Copied 态显式展示出来 |
| MD8 | 变体下拉顺序与画布顺序不一致：`Level` 是 `H1\|H6\|H2\|H3\|H4\|H5`，`Type` 是 `Bulleted\|Task\|Numbered`（画布是 Bulleted／Numbered／Task） | `5918:664`、`5919:710` 的 `variantOptions` | 下拉里 H6 排在 H1 后面 | P2 | 重排为 H1→H6、Bulleted→Numbered→Task |
| MD9 | 图层名残留与不一致：隐藏文本 `Backgrounds`（`5907:656`）；表格第三列三个实例都被改名 `Time`，而第 1、2 列保留母版名 | `5907:656`、`5913:650/652/654` | 规则 G3 | P2 | 删掉残留层；第三列要么全部按列名，要么全部保留母版名 |
| MD10 | `Markdown / Inline Code` 的圆角 6 是**裸值**，是 12 个母版里唯一没绑 `Radius/*` 的圆角 | `5903:507`，`boundVariables` 无 `topLeftRadius` | 下次改 radius token 时会漏掉它（规则 D4） | P2 | 绑到对应的 `Radius/*` |
| MD11 | 说明 section 底部留白 80，而模板与同类页都是 72：`Template`（`5222:7645`）content 底 3739 / footer 顶 3811；`❖ Message`（`5870:205`）2272 / 2344；本页 2806 / 2886 | 三个 section 的 `Main Frame` 底与 `Footer` 顶实测 | 与同类页差 8px（本仓库审计清单 G2 写的「116」与现场模板不符，已一并更正） | P2 | section 高度调到 2958，使 content 底到 footer 顶为 72 |
| MD12 | `Level` 轴内部不齐：H1–H5 是 Mona Sans SemiBold，**H6 是 Medium**；且 H1／H3／H5／H6 在全文件 0 实例，只有变体网格、没有真实排版证据 | `5918:665…676` 的字重与 `getInstancesAsync()` 读数 | 六档里有一档换了字重却没说明原因 | P2 | 确认 H6 降字重是刻意的就写进描述；在示例里把六档都用上 |
| MD13 | Figma 没有任何链接／anchor 元素。markdown 正文必然出现链接，`↪ Design` 子页的调研稿里也写了「超链接」 | 本页母版表无对应项；`5952:34687` 内有 `超链接` 文本 | 链接样式在设计侧无依据 | P2 | 确认链接归 `❖ Inline Citation` / `❖ Resource link` 管，还是 Markdown 页要补一个 |
| MD14 | 列表 marker 与正文同色：`Bullet` 是 3×3 ELLIPSE 绑 `Color/Text/Primary`，`Number`（「1.」）文本也绑 `Color/Text/Primary`，与 `Label` 完全一致 | `5948:627` 的 `Type=Bulleted` / `Type=Numbered` 内部 | marker 与内容等权，密集列表里会和文字抢视觉 | P2 | 确认是否该降到 `Text/Tertiary`；这是设计取舍不是错误 |

补一句邻页观察，不展开审：`_Markdown Code Copy` 复用的 `_Message Action Item`（`❖ Message Actions` 页）自带未绑的圆角 6，以及其 lucide 图标内 7.7×7.7 的 vector 和 0.555 描边 —— 这些归 Message Actions，不是 Markdown 的问题。

### 六维覆盖（ui-consistency-review）

| 维度 | 状态 | 说明 |
| --- | --- | --- |
| 进入行为 | N/A | 静态内容块族，无入口态 |
| 加载 | `unverified` | 流式输出中的 markdown（未闭合语法、逐 token 增长）设计侧未画，也未查 |
| 空态 | N/A | 由宿主 Message 负责 |
| 动作 | `mismatch` | 仅复制按钮；`Default/Copied` 齐，缺 focus（S1），Copied 态藏在隐藏帧里（MD7） |
| 带标题的滚动面 | `unverified` | 表格超宽时的横向滚动设计侧未表达 |
| 图标与颜色 | `checked` | 图标来自 lucide 实例；颜色全绑本文件 `Theme` |

---

## 对 Oreo UI 的启发

- 这页的**变量绑定质量是全库标杆**（42/42、0 remote、138 处标量绑定）。说明这一代页面的问题已经不在「绑没绑」，而在**组织与可发现性**：游离母版（MD1）、游离示例（MD2）、藏在隐藏帧里的原子（MD7）、全空的描述（MD4）。审计清单的 D 组可以少花时间，A／G 组要加码。
- `explicitVariableModes` 钉模式是一种「亮色看着对、切暗色就塌」的隐蔽做法（MD3）。它只读可查，值得固定进清单的常查项。
- **基于页面树的扫描会漏掉 `parent` 为 null 的母版**（MD1）。以后审计要同时从实例反查主组件，不能只扫页。

## 采用状态

**部分已实施（2026-11-29）。** 审计本身只读；用户看过结论后授权「全部做好」，同日在 Pro 主文件上执行了下面这些写操作。改动清单全程记录（副本在 `../evidence/markdown-20261129/figma-change-log.md`），并已同步 Linear：[OREO-68 Markdown](https://linear.app/oreo-design/issue/OREO-68/markdown) 上发了一条「Figma 改动」评论（按页面组织 / 组件复用 / 变量 token / 布局间距 / 命名 / 文案六类分组，末尾列出未做项），并加了 `needs-decision` 标签。该 issue 描述里原记的「Section 外面还有一个 Example frame」本轮已解决；另一项「8 个 component 没进变体集」未动。

**已改**

以下是 2026-11-29 收尾时的状态。MD2 / MD3 / MD11 已在之后被他人改动覆盖，现状以「现场复核（2026-12-09）」为准。

| 条目 | 改成了什么 |
| --- | --- |
| MD1 | `_Markdown List Item`（`5948:627`）收进新建的隐藏容器 `Private · List item component`（`6308:5706`，挂在 `❖ List` 行下）。页扫描现在能列出它；`❖ List` 行仍 1124×258，Item 1/2/3 + slot 完好。顺带清掉了它自带的不透明白底（规则 E3），与同页另外三个 COMPONENT_SET 的 `fills: []` 一致 |
| MD2 | `Example` 帧移入 Content Container 末尾，宽 1124；Title `Example` → `In a conversation`，Description 由占位 `x x x` 换成真实说明。页面顶层现在只剩 section 本身（**2026-12-09 复核：已被后续改动覆盖**，见「现场复核（2026-12-09）」） |
| MD3 | 手搭气泡 `5984:48677` 删除，换成 `_Message Bubble` `Emphasis=True` 的真实例 `6311:908`（307×40，文案照搬）。section 内 `explicitVariableModes` 现在 0 处，底色绑 `Color/Text/Primary`，随主题翻转（**2026-12-09 复核：已被后续改动覆盖**，见「现场复核（2026-12-09）」） |
| MD4 | 12 个母版全部补上英文描述（用途 + 属性含义），对齐 ❖ Message / ❖ Resource link 的现场写法 |
| MD5（描述部分） | 8 个特性行各加一条 `Description`（Body/Large），容器本就是 VERTICAL gap 5，与 ❖ Inline Citation 的 `Description Container` 同构；9 条描述（含 Example；Example 行 12-09 已不在，现存 8 条）统一绑 `Color/Text/Placeholder`，与页面顶部既有描述一致 |
| MD6 | `❖ Blockquote` 行 998 → 1124；`Footer Text Container` → `Add-ons Description Container`，`Footer Title` → `Title` |
| MD7（命名与 hug 部分） | `Internal cell components` → `Private · Table cell components`，两个隐藏容器两轴设为 HUG，`5926:644` 关掉 clipsContent。建议最终态里的「把 Copied 态显式展示出来」未做，见下表 |
| MD9 | 删除残留隐藏文本 `Backgrounds`（`5907:656`）；表格第三列三个实例由 `Time` 改回母版名 |
| MD11 | 底部留白 80 → 72（Main Frame 底 3619、footer y 3691、section h 3771、tail 0），与模板和 ❖ Message 一致（**2026-12-09 复核：已被后续改动覆盖**，见「现场复核（2026-12-09）」） |

**未改，以及为什么**

| 条目 | 原因 |
| --- | --- |
| S1 focus-visible | 要先定库级 focus 画法，单页自创会制造第二套规范（清单 C2 明确禁止） |
| S2 边框粗细 | 全库 0.5 / 1 / 1.2 / 1.25 / 1.5 并存，取哪一档是库级决策；本页目前与 ❖ Message 一致 |
| MD5 的 caption 部分 | Fragment Mono `Prop / Value` 确实是活约定（Message Actions 27 处、Resource link 21 处、Follow-up 15 处，结构 `Status Container` > Status Label / Slash / Status Value），但它标的是**单个示例实例**；本页右栏直接摆的是 COMPONENT_SET 变体网格（发布页上能看到紫色虚线框）。配 caption 要先把示例改成逐个实例摆放，那是页面呈现方式的重做 |
| MD7 的 Copied 态展示 | 两个隐藏容器仍是 `visible:false`，`State=Copied` 与表格原子在说明页上依旧看不到；显式展示要在 `❖ Code Block` 行加示例，属于页面呈现的补充，本轮未做 |
| MD8 变体下拉顺序 | 两个集的 children 顺序本来就对，`variantOptions` 仍报 `H1\|H6\|H2…` / `Bulleted\|Task\|Numbered`。顺序不由 children 决定，Plugin API 没有设置入口 |
| MD10 Inline Code 圆角 6 | Radius 刻度是 4 / 8 / 12 / 16 / 20 / 24 / 999，**没有 6**。绑任何一档都会改变外观 |
| MD12 / MD13 / MD14 | H6 字重、链接元素归属、marker 配色都是设计取舍，不是实现错误 |

## 现场复核（2026-12-09）

推送前由独立子代理只读回读 Figma，主 session 再抽查确认。**11-29 之后有人在 Figma 里改过这页**；本仓库能读到的 agent 会话（原审计会话、Linear 同步会话）都没有这次删除，Plugin API 也读不到版本历史，所以改动人和时间未知，以下只记事实：

| 项 | 11-29 收尾 | 2026-12-09 现场 |
| --- | --- | --- |
| Example 行（`5984:48597`，「In a conversation」）与气泡 `6311:908` | 在 Content Container 末尾 | **节点已不存在**；整页无 `_Message Bubble` 实例，也无该示例文案。Content Container 为 Top Section + 8 个特性行，高 2550 |
| section 几何 | Main Frame 底 3619 · footer y 3691 · section h 3771 · 留白 72 | Main Frame 底 2855 · footer y 3024 · section h 3104 · **留白 169**（删掉 676 高的行和 88 间距共 764，section 只缩了 667） |
| 页名 | `❖ Markdown 🔵` | `❖ Markdown`（蓝点已去掉） |
| `↪ Design @nicole` 子页 `5952:34269` 与 MD13 证据节点 `5952:34687` | 存在 | 按 id 查不到 |

仍然成立：12 个母版可见填充 25 处全绑、0 remote；8 个特性行均 1124 宽、带英文 Description 且绑 `Color/Text/Placeholder`；`5948:627` 在 `6308:5706` 下且 `fills: []`；12 个母版描述为非空英文；Batch A / B 的命名、HUG、clip、Blockquote 行宽均在；Inline Code 圆角 6 仍未绑；页面顶层只剩 `5907:640`；section 内 0 处 `explicitVariableModes`（因为带模式的气泡已不在）。

本次复核没有写 Figma。是否恢复 Example 行或调回留白，列入「需要设计师决定的事项」第 1 条。

## 需要设计师决定的事项

1. **Example 行被移除是否有意**（2026-12-09 复核发现）—— 若是有意，section 底部留白要从现在的 169 调回 72；若不是，需重新放回「In a conversation」示例（含 `_Message Bubble` 实例）。（MD2 / MD3 / MD11）
2. **Inline Code 圆角 6** —— snap 到 Radius 刻度的 8（或 4），还是给刻度加一档 6？（MD10）
3. **`_Markdown List Item` 的私有容器** —— MD1 已收进 `❖ List` 行下的 `Private · List item component`；是否再与另外两个私有容器合并成统一的私有容器。（MD1 / MD7）
4. **Copied 态是否在说明页显式展示**。（MD7）
5. **变体下拉顺序** —— 接受现状，还是在 Figma 界面里手动重排（Plugin API 改不了）。（MD8）
6. **focus-visible 的库级画法** —— 定了才能往各组件补。（S1）
7. **全库边框粗细** —— 0.5／1／1.2／1.25／1.5 现在五种并存，取哪一档、要不要做成变量。（S2）
8. **H6 降字重是否刻意**，以及 H5／H6 是否要保留。（MD12）
9. **链接元素的 owner** —— Markdown 页，还是 Inline Citation / Resource link 页？（MD13）
10. **列表 marker 是否降到 `Text/Tertiary`**。（MD14）

## 证据与验证限制

**没有覆盖到的**（未列出的缺口会被当成「已验证通过」，所以逐条写明）：

- **代码侧完全未纳入本次结论**。这是本次审计的范围设定，不是遗漏；Figma 与实现是否一致需另做。
- **Figma 暗色截图**：切 mode 要改文件，只读审计做不到。MD3 的暗色结论来自变量 `valuesByMode` 与 `explicitVariableModes` 的只读读数，不是看图得出的。
- **原型交互与 Smart Animate**：未读；本页如有过渡声明一律未核（规则 I9）。
- **窄屏、键盘、触屏、减少动态效果**：Figma 侧无对应表达，也未查。
- **非 Oreo 主题**：`Theme` 集只有 Oreo / Dark Oreo 两个 mode，其余主题预设不在这个集里，未查。
- `↪ Design` 子页只做了范围核对（无母版、无他组件变体集），未逐帧审稿。
- 隐藏帧 `5926:644` / `5913:695` 内子节点的坐标读数与其 auto-layout 自相矛盾，故只就「帧尺寸未随内容调整」下结论，未就重叠下结论。
- S2 只抽查了 4 页，不是全库普查。

**证据文件**：

| 文件 | 内容 | 条件 |
| --- | --- | --- |
| `../evidence/markdown-20261129/figma/docs-section.png` | 说明 section 全貌 | Figma `5907:640`，渲染 1341×3046（原 1261×2966，`maxDimension 2966`） |
| `../evidence/markdown-20261129/figma/stray-example-frame.png` | 页面顶层游离的 `Example` 帧 | Figma `5984:48597`，1124×676 原尺寸 |
| `../evidence/markdown-20261129/figma/divider-row.png` | `❖ Divider` 行（确认细线存在） | Figma `5919:704`，506×66 原尺寸 |
| `../evidence/markdown-20261129/figma/cover-mockup.png` | 封面小样内的 Message 实例 | Figma `5904:540`，679×617 原尺寸 |
| `../evidence/markdown-20261129/figma/list-set.png` | `Markdown / List` 三个变体；前两组每行是 `_Markdown List Item` 实例 | Figma `5919:710`，506×258 原尺寸。游离母版 `5948:627` 本身无法截图（见 MD1） |
| `../evidence/markdown-20261129/figma-after/docs-section.png` | **修复后**的说明 section 全貌 | Figma `5907:640`，渲染 1341×3851（原 1261×3771，`maxDimension 3771`）。与 `figma/docs-section.png` 同节点、同导出方式，可直接前后对照 |

## 后续修订

- 2026-11-29：首次归档（含 Figma↔代码比对）。
- 2026-11-29：按要求把范围收窄为**仅 Figma**，移除代码侧比对与由它派生的结论（Code Block 表面、标题音阶、Task 列表实现、两端 token 分叉、组件命名）及其证据文件；同时补查出 MD1（游离母版集）、MD11（底部留白）、MD12（H6 字重）、MD14（marker 同色）四项纯 Figma 问题，并确认 `Type=Task` 正确复用了库 Check box。
- 2026-11-29：确认 MD1 的影响面——封面小样与 `Example` 帧里真实渲染的 Bulleted／Numbered 行，逐个解析后主组件都是那个游离集；同时发现 `Type=Task` 的行不走该原子，同一变体集里并存两套组合模型。
- 2026-11-29：用户授权「全部做好」后执行修复，9 条已改、8 条未改（原因见「采用状态」；12-09 复核把 MD7 的 Copied 态展示单列为未改，现为 9 已改〔MD5、MD7 为部分〕/ 9 未改）。过程中自己引入过两处问题并已修正：行描述第一版误写成中文（整页是英文），以及对齐样式时把 `Example` 描述原本绑好的 `Color/Text/Placeholder` 覆盖成未绑——9 条描述现已统一绑回该 token。另顺带查出并清掉了 `_Markdown List Item` 自带的不透明白底（规则 E3）。收尾只读回读：25 处可见填充全绑、0 remote、section 内 0 处模式钉死、页面顶层只剩 section。（25 只数 12 个母版自身节点；审计初读的「11 个母版 42/42」把实例内部节点也算进去了，口径不同，不是修复后变少——同口径下 12 个母版含实例内部为 49 处，同样全绑。）
- 2026-12-09：独立只读复核 Figma 现场，记录 11-29 之后的漂移（见「现场复核（2026-12-09）」）；MD7 改标为部分完成；决策清单补上 MD10 圆角、MD8 下拉顺序、Copied 态展示和 Example 行去留，并更新已过时的 MD1 一条。
