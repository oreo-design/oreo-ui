# Figma · Agent · Markdown 说明页审计

- 原分析日期：2026-11-29
- 原始来源 URL：<https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=5907-640>（🚧 Oreo Agentic UI Library - Pro version，页 `❖ Markdown 🔵` `4009:3335`，说明 section `Markdown` `5907:640`）
- 作者／产品：Oreo UI 设计库（页面署名 `↪ Design @nicole`）
- 原聊天标题与 ID（若有）：本次会话，无历史 ID
- 代码基线：`3a8ff85`，分支 `claude/oreo-ui-library-audit-076695`
- 分类：Figma 库审计 / Agent · Response content

只读审计，未对 Figma 做任何写入；发现项不等于已授权修改。

---

## 讲了什么／实际看到了什么

### 范围表

| 项 | 值 |
| --- | --- |
| 页名（原始） | `      ❖ Markdown 🔵` |
| 页名（剥标记） | Markdown |
| 页 id | `4009:3335` |
| 说明 section | `Markdown` `5907:640`，1261×2966 |
| 草稿子页 | `↪ Design @nicole` `5952:34269` |
| 页内母版 | 8 个公开 + 3 个私有（`_` 前缀），见下表 |
| 代码对应物 | `src/components/response/response.tsx`（catalog slug `response`，标题 Response）；代码块走 `src/components/code-block/` |

页内母版清单（全部托管在 Content Container 的 `❖ <名>` 行内，与 `❖ Message` 页的做法一致）：

| 母版 | id | 类型 | 变体／属性 | 本文件实例数 |
| --- | --- | --- | --- | --- |
| Markdown / Heading | `5918:664` | COMPONENT_SET | `Level: H1\|H6\|H2\|H3\|H4\|H5` + `Text` | H2=4、H4=4，其余 0 |
| Markdown / Paragraph | `5919:699` | COMPONENT | `Text` | 43 |
| Markdown / List | `5919:710` | COMPONENT_SET | `Type: Bulleted\|Task\|Numbered` + 3 个 SLOT | 各 4 |
| Markdown / Divider | `5919:705` | COMPONENT | — | 8 |
| Markdown / Inline Code | `5903:507` | COMPONENT | `Code` | 5 |
| Markdown / Blockquote | `5903:519` | COMPONENT | `Quotation` | 5 |
| Markdown / Code Block | `5903:509` | COMPONENT | `Language`、`Code`、`Show language`(BOOL) | 4 |
| Markdown / Table | `5903:526` | COMPONENT | `Rows`(SLOT) | 4 |
| _Markdown Code Copy | `5905:720` | COMPONENT_SET | `State: Default\|Copied` | 3 |
| _Markdown Table Header | `5903:524` | COMPONENT | `Value` | 9 |
| _Markdown Table Cell | `5903:522` | COMPONENT | `Value` | 18 |

### 查过并判定为「没问题」的项

写下来是为了让后面的人不必重查，也避免把它们当成未覆盖项：

- **变量绑定完整**。11 个母版树内 42 处可见填充 **42 处已绑**、0 处 remote、0 处裸值；描边 12 处中 9 处已绑（另 3 处是 Figma 给 COMPONENT_SET 画的 `#9747FF` 虚线框，不是设计填充）；另有 **138 处标量绑定**（圆角／间距／描边宽）。用到的变量全部来自本文件 `Theme` 集：`Color/Bg/{Base,Elevated}`、`Color/Border/{Default,Subtle}`、`Color/Text/{Primary,Secondary,Tertiary}`、`Radius/{Card Medium,Card Small,Control}`、`Space/x1…x12`。
- **文字样式**：母版树内所有可见 TEXT 都挂了文字样式，无裸字号。
- **表格第三列没有用错母版**：表头 `Time` 是 `_Markdown Table Header`（Medium），两行数据是 `_Markdown Table Cell`（Regular）。
- **`❖ Divider` 示例不是空的**：0.5px、`Border/Default`（亮 `#000@12%`）的细线，缩略图上几乎看不见但确实渲染（`figma/divider-row.png`）。
- **封面小样与 `❖ Table` 母版的表头底色一致**，都是 `Color/Bg/Elevated`，没有实例覆写。
- **`↪ Design` 子页没有任何母版**，也没有别的组件的变体集（规则 A4 通过）。子页的 `Message UI` section（14337 宽）是富文本／超链接／内容卡片的调研稿，与本组件同域。
- **页面大标题 `Markdown` 是 Inter Medium 100、无文字样式** —— 但 `❖ Message` 页的同位节点 `5870:216` 完全相同，这是模板沿用的全库现状，不记为本页问题。
- **母版托管位置**：母版放在 `❖ <名>` 行内而不是叫「Footer」的帧里，与 `❖ Message` 页（`❖ Message` / `❖ _Message Bubble` 行）一致，属于现行约定。

---

## 实现方式

Figma 侧读数来自只读 `use_figma` 脚本（`paint.boundVariables?.color?.id ?? node.boundVariables?.fills?.[i]?.id`、`getVariableByIdAsync`、`valuesByMode`、`resolveForConsumer`、`explicitVariableModes`、`componentPropertyDefinitions`、`getInstancesAsync`）。

代码侧：`3a8ff85` 起 dev server（`--port 5312 --strictPort`，避开 5199 可能属于别的 worktree），用 npx 缓存里的 Playwright 打开 `/response`，把 Figma 说明页的同一段内容写进 playground 的 markdown 源，读 computed style，亮暗两主题各出一张图。暗色是 `.theme-dark` 类（不是 `data-theme`，第一次用错过，已重测）。

两端实测值：

| 元素 | Figma（Oreo / Dark Oreo） | 代码 computed（light / dark） | 结论 |
| --- | --- | --- | --- |
| Code Block 底 | `Bg/Elevated` `#F9F9F9` / `#191919` | `#1C1C1C` / `#1C1C1C` | **亮色下完全相反** |
| Code Block 圆角 | 12 | 12px | 一致 |
| Code Block 内距 | 10/12 | header `pl-14 pr-6`、body 14 | 差 2px |
| Code Block 语言标签 | `Shell`，Mona Sans Medium 12，`Text/Secondary` | `SHELL`，Fragment Mono 11px，`code-fg/50` | 字体／字号／大小写都不同 |
| Code Block header 分隔线 | 无 | `border-b` 1px `#fff@10%` | 代码多一条 |
| Inline code 底 | `Bg/Elevated` 不透明 `#F9F9F9` | `rgba(0,0,0,.05)` / `rgba(255,255,255,.1)` | token 不同 |
| Inline code 描边 | `Border/Subtle` 0.5px 四边 | `0px` | 代码没有 |
| Inline code 圆角 | 6（**未绑变量**） | 4（`--radius-control-tiny`） | 数值不同 |
| Inline code 内距 | 2/6 | 2px/6px | 一致 |
| 表头底 | `Bg/Elevated` `#F9F9F9` | `rgba(0,0,0,.02)` / `rgba(255,255,255,.06)` | token 不同 |
| 表格描边 | 0.5px | 1px `rgba(0,0,0,.09)` | 粗细不同 |
| hr | `Border/Default` `#000@12%`，0.5px，上下各 8 | `rgba(0,0,0,.09)`（`Border/Subtle`），1px，`my-4`=16 | 节奏一致，token 与粗细都不同 |
| Blockquote 竖条 | `Border/Default` `#000@12%`，2px | `rgba(0,0,0,.12)`，2px | **一致** |
| Blockquote 文字 | `Text/Secondary` `#646464` | `rgb(100,100,100)` | **一致** |
| Blockquote 间距 | gap 10 | `padding-left:12px` | 差 2px |
| 标题 | H1–H6 = 24/20/17/16/15/14，SemiBold（H6 Medium） | h1–h4 = 18.9/16.8/15.4/14，600；**h5/h6 `class=""`**，14px/400、无 margin | **两套音阶，6 级 vs 4 级** |
| 正文 | 14 | 14px / 23.8px | 一致 |
| 列表缩进 | marker→label gap 4 | `padding-left:20px` | 模型不同 |
| 列表项间距 | 0 | `margin-bottom:4px` | 不同 |
| Task 列表 | `Type=Task` 用 ❖ Check box（16×16） | 原生 `input` 13×13，`accent-color: rgb(62,99,221)`，**且前面还带一个 bullet** | **代码未实现** |

---

## 问题清单

### 系统性（跨页／库级）

**范围**：本页实测 + 与 `❖ Message` / `❖ Message Actions` 页的对照。
**验证方式**：Figma 变量 `valuesByMode` 只读读数；代码侧 computed style（亮/暗两主题）。

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| S1 | 没有 focus-visible 态。本页唯一可交互件（代码块复制按钮）复用 `_Message Action Item`，其轴是 `Status: Default\|Hover\|Press\|Disabled`，无 Focus；Contribution Workflow 的「检查维度」明确要求 focus-visible | `5565:6577`（`❖ Message Actions` 页） | 键盘用户看不到焦点；代码侧也无依据 | P1 | 库级先定一套 focus 环 token 与画法，再统一补；不要在 Markdown 单页自创 |
| S2 | Figma 全页用 0.5px 发丝（Divider `5926:643`、Inline Code `5903:507`、Table `5903:526`），代码对应处是 1px 或没有描边 | 上表；`figma/divider-row.png` | 两端细节永远对不齐；0.5px 在非 Retina 下会消失 | P1 | 定一条库级边框粗细规则（建议 1px + `Border/*`），两端同步 |

### 本页 · P0（需先决策）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| MD1 | Code Block 的表面定义两端相反。Figma 绑 `Bg/Elevated`（亮 `#F9F9F9`）跟随主题；代码 `--color-code-bg` `#1C1C1C` **两个主题都固定深色**，且是写进注释的刻意设计（`code-block.variants.ts`「A dark code surface in BOTH themes」、catalog「intentionally dark in both themes」）。另外代码有语法高亮，Figma 完全没画 | Figma `5903:509`；`src/components/code-block/code-block.variants.ts`；`code/response-light.png`（亮色下是黑块）、`code/response-dark.png`（暗色下几乎与页面底色融为一体） | 亮色主题下设计稿与产品是两个东西；按 Figma 实现会推翻一个刻意的产品决定 | P0 | 先定哪一边对：若保留「永远深色」，Figma 的 Code Block 要改成固定深色并补语法高亮色板；若跟随主题，则要改代码与 catalog 描述 |
| MD2 | 标题音阶两端互相描述不了。Figma 6 级 24/20/17/16/15/14；代码只实现 h1–h4（18.9/16.8/15.4/14），**h5/h6 没有渲染器**，`class=""` 落回正文 14px/400、无上下 margin | `5918:664`；`code/computed-styles.json` 的 `headingTags`；`code/response-light.png` 第 5、6 行标题与正文无法区分 | markdown 里出现 `#####` 就失去层级；实现时只能自己发明 | P0 | 定一套音阶（建议以代码的 em 相对制为准，因为要跟随容器字号），Figma 按它重排 6 级；若产品只支持 4 级，Figma 删掉 H5/H6 |

### 本页 · P1（必须改）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| MD3 | 唯一一份「组合与布局」证据没进说明 section：`Example` 帧（1124×676，含用户气泡 + 完整 markdown 回复）直接摆在**页面顶层**，不在 `5907:640` 里，左栏描述还是占位的 `x x x` | `5984:48597`（`parentType: PAGE`）；`figma/stray-example-frame.png` | 发布后这块不会出现在说明页；`component-rules.ts` 四部分里最常被漏的 layout 部分等于没有 | P1 | 把它作为特性行并入 Content Container，补真实描述文案 |
| MD4 | 上述帧里的用户气泡是**手搭的**，而且靠**把模式钉死在 Dark Oreo** 来伪造黑底白字：`Blocks` 帧 `explicitVariableModes = {Theme: "5:0"}`，底色绑 `Color/Text/On Inverse`（文字 token 当容器底），文字绑 `Text/Primary`。库里本来就有 `_Message Bubble`（`5851:6408`，`Emphasis: False\|True`），其 `Emphasis=True` 正确地绑 `Color/Text/Primary` 且不钉模式 | `5984:48677`；对照 `5851:6411` | 切到 Dark Oreo 时它**不跟着翻**，会和深色卡片糊在一起；同时违反「浮层/气泡复用库组件」 | P1 | 换成 `_Message Bubble` 的 `Emphasis=True` 实例，去掉模式钉死 |
| MD5 | Task 列表代码侧没实现：remark-gfm 产出的 `input[type=checkbox]` 没有渲染器，渲染成 **13×13 原生复选框、`accent-color: rgb(62,99,221)`（系统蓝）**，而且因为仍在 `list-disc` 的 `ul` 里，**每行同时出现 bullet 和复选框** | `code/computed-styles.json` 的 `taskList`；`code/response-light.png` 第 9–10 行 | 一个全量 token 化的设计系统里突然出现系统蓝原生控件；与 Figma 的 `Type=Task`（❖ Check box、无 bullet）不符 | P1 | 给 `li.task-list-item` 去掉 marker，`input` 换成 Oreo Check box（只读态） |
| MD6 | **11 个母版的 description 全是空的** | 上文母版表，`description: ""` ×11 | 设计师在实例面板和搜索里看不到任何用法说明；规则 H1 | P1 | 每个母版补「用途 + 属性含义」，关键词最多放末行 |
| MD7 | 8 个特性行的左栏只有 `Title`，**没有描述、也没有 Fragment Mono 的 `Prop / Value` caption**。同库 `❖ Inline Citation` 页的 `Description Container`（`6000:2860`）是 `Title` + `Description` | `5918:662`、`5919:696`、`5919:708`、`5919:702`、`5907:750`、`5907:778`、`5908:1469`、`5908:1525` | 说明页只说了「有这个东西」，没说什么时候用、属性叫什么 | P1 | 每行补一句描述 + 属性 caption |
| MD8 | 同语义元素两端取值分叉（详见「实现方式」表）：表头底 `Bg/Elevated` vs `--color-state-hover`；inline code 底 `Bg/Elevated` vs `--color-state-press`、Figma 有 0.5px `Border/Subtle` 描边而代码没有、圆角 6 vs 4；hr 用 `Border/Default` vs `--color-border-subtle` | `code/computed-styles.json`；Figma 各母版读数 | 比「没绑变量」更难发现：两边都「绑了」，但不是同一个 token | P1 | 逐条对齐；inline code 的圆角 6 还要绑到 `Radius/*`（当前是裸值） |

### 本页 · P2（可选打磨）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| MD9 | `❖ Blockquote` 行是从模板的 **Footer 块**复制来的：宽 998 而其余 7 行都是 1124，左栏叫 `Footer Text Container` / `Footer Title` | `5907:777`、`5907:778`、`5907:779` | 模板残留，图层名误导代码映射 | P2 | 按其余行重建，宽 1124，改名 `Add-ons Description Container` / `Title` |
| MD10 | 两个藏私有母版的帧没调过尺寸也没统一命名：`Private · Code Block copy states`（100×100，装 145×72）、`Internal cell components`（160×100，装两个 160×36），都 `visible:false` | `5926:644`、`5913:695` | `State=Copied` 和两个表格原子在说明页上完全看不到，等于没文档 | P2 | 统一命名前缀，尺寸 hug，并考虑把 Copied 态显式展示出来 |
| MD11 | 变体下拉顺序与画布顺序不一致：`Level` 是 `H1\|H6\|H2\|H3\|H4\|H5`，`Type` 是 `Bulleted\|Task\|Numbered`（画布是 Bulleted/Numbered/Task） | `5918:664`、`5919:710` 的 `variantOptions` | 下拉里 H6 排在 H1 后面 | P2 | 重排为 H1→H6、Bulleted→Numbered→Task |
| MD12 | 图层名残留与不一致：隐藏文本 `Backgrounds`（`5907:656`）；表格第三列三个实例都被改名 `Time`，而第 1、2 列保留母版名 | `5907:656`、`5913:650/652/654` | 规则 G3 | P2 | 删掉残留层；第三列要么全部按列名，要么全部保留母版名 |
| MD13 | Figma 没有任何链接／anchor 元素，代码里 `a` 有完整样式（下划线 + `Border/Default` 装饰色 + hover 变色） | `response.tsx` 的 `a` 渲染器；本页母版表无对应项 | markdown 必然出现链接，设计侧无依据 | P2 | 确认链接归 `❖ Inline Citation` / `❖ Resource link` 管，还是 Markdown 页要补一个 |
| MD14 | H1／H3／H5／H6 在全文件 0 实例，封面与示例只用了 H2 和 H4 | `getInstancesAsync()` 读数 | 四档只有变体网格、没有真实排版证据 | P2 | 在 `Example` 行的长文示例里带上 |
| MD15 | 列表项间距 Figma 0 / 代码 4px；Blockquote gap Figma 10 / 代码 12 | 上表 | 行节奏两端不同 | P2 | 取一边对齐 |
| MD16 | 命名不一致：Figma 叫 `Markdown`，代码 slug/标题叫 `Response` | 页 `4009:3335`；`src/lib/catalog.ts` `response` | 找不到对方 | P2 | 至少在母版描述和 catalog 描述里互相点名 |

补一句邻页观察，不展开审：`_Markdown Code Copy` 复用的 `_Message Action Item`（`❖ Message Actions` 页）自带未绑的圆角 6，以及其 lucide 图标内 7.7×7.7 的 vector 和 0.555 描边——这些归 Message Actions，不是 Markdown 的问题。另外代码侧 `response` 没有 `rules.ts`（全仓库只有 input / agent-budget / composer / button / tree-stepper 五个有），属于库级待补，不单独计入本页。

### 六维覆盖（ui-consistency-review）

| 维度 | 状态 | 说明 |
| --- | --- | --- |
| 进入行为 | N/A | 静态内容块族，无入口态 |
| 加载 | `unverified` | 流式输出中的 markdown 两端都没画／没查 |
| 空态 | `N/A` | 由宿主 Message 负责 |
| 动作 | `mismatch` | 仅复制按钮；Figma `Default/Copied`，缺 focus（S1），Copied 态藏在隐藏帧里（MD10） |
| 带标题的滚动面 | `mismatch` | 表格横向滚动代码有（`overflow-x-auto`），Figma 未表达 |
| 图标与颜色 | `mismatch` | Task 复选框系统蓝（MD5）；Code Block 表面相反（MD1） |

---

## 对 Oreo UI 的启发

- 这页的**变量绑定质量是全库标杆**（42/42、0 remote、138 处标量绑定），说明问题不在绑没绑，而在**两端是否绑了同一个语义 token**（MD8）。以后审计可以少花时间在 D1，多花在 D3/I8。
- `explicitVariableModes` 钉模式是一种「看起来对、换主题就塌」的隐蔽做法（MD4），值得加进审计清单的常查项。
- 库里已有 `_Message Bubble`、❖ Check box、`_Message Action Item`，但说明页里仍出现手搭气泡和未实现的 Task 复选框——复用缺口同时存在于设计侧和代码侧。

## 采用状态

建议（2026-11-29）。只读审计，**Figma 与代码均未改动**。MD1、MD2 需设计师／维护者先决策再动。

## 需要设计师决定的事项

1. **Code Block 在亮色主题下到底是什么颜色**——保留代码的「两主题都深色」，还是改成跟随 `Bg/Elevated`？决定后另一边必须改。（MD1）
2. **标题支持几级、用哪套音阶**——Figma 的 24/20/17/16/15/14 绝对值，还是代码的 1.35/1.2/1.1/1em 相对值？h5/h6 要不要存在？（MD2）
3. **Task 列表归谁**——代码补 Oreo Check box，还是 Figma 删掉 `Type=Task`？（MD5）
4. **Inline code 的外观**——Figma 的「不透明底 + 0.5px 描边 + 圆角 6」，还是代码的「半透明底 + 无描边 + 圆角 4」？（MD8）
5. **全库边框粗细**——Figma 的 0.5px 发丝是刻意还是习惯？（S2）
6. **focus-visible 的库级画法**——定了才能往各组件补。（S1）
7. **链接元素的 owner**——Markdown 页，还是 Inline Citation / Resource link 页？（MD13）
8. **组件名**——`Markdown`（Figma）与 `Response`（代码）是否统一。（MD16）

## 证据与验证限制

**没有覆盖到的**（未列出的缺口会被当成「已验证通过」，所以逐条写明）：

- **Figma 暗色截图**：切 mode 要改文件，只读审计做不到。暗色结论全部来自变量 `valuesByMode` 与 `explicitVariableModes` 的只读读数，不是看图得出的。
- **原型交互与 Smart Animate**：未读；本页如有过渡声明一律未核（规则 I9）。代码侧动效（`src/lib/motion.ts`）也未比对。
- **`Markdown / Table` 描边的变量名**未取（只确认了 0.5px 粗细），表格 token 对比因此只到粗细一层。
- **窄屏、键盘、触屏、减少动态效果**：均未测。代码仅测 1440×1400 桌面宽度。
- **非 Oreo 主题预设**（claude / openai / ascii）未测，playground 里存在这些预设。
- **流式输出中的 markdown**（未闭合语法、逐 token 增长）两端都未验证。
- `↪ Design` 子页只做了范围核对（无母版、无他组件变体集），未逐帧审稿。
- 代码侧只跑了 `/response` 这一个页面，未跑 lint/测试/构建（按仓库验证政策，全量门禁归 CI）。

**证据文件**：

| 文件 | 内容 | 条件 |
| --- | --- | --- |
| `../evidence/markdown-20261129/figma/docs-section.png` | 说明 section 全貌 | Figma `5907:640`，渲染 1341×3046（原 1261×2966，`maxDimension 2966`） |
| `../evidence/markdown-20261129/figma/stray-example-frame.png` | 页面顶层游离的 `Example` 帧 | Figma `5984:48597`，1124×676 原尺寸 |
| `../evidence/markdown-20261129/figma/divider-row.png` | `❖ Divider` 行（确认细线存在） | Figma `5919:704`，506×66 原尺寸 |
| `../evidence/markdown-20261129/figma/cover-mockup.png` | 封面小样内的 Message 实例 | Figma `5904:540`，679×617 原尺寸 |
| `../evidence/markdown-20261129/code/response-light.png` | 代码渲染，亮色 | `3a8ff85`，localhost:5312`/response`，1440×1400，DPR 2，Oreo 预设 |
| `../evidence/markdown-20261129/code/response-dark.png` | 代码渲染，暗色 | 同上 + `html.theme-dark` |
| `../evidence/markdown-20261129/code/computed-styles.json` | 两主题 computed style 读数 | 同上；markdown 源为 Figma 说明页同内容 |

## 后续修订

- 2026-11-29：首次归档。
