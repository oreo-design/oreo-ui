# Figma · Ledger 组件审计与两份方案（变体结构 / 展示面板）

- 原分析日期：2026-11-29
- 原始来源 URL：https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=6068-15761（文件 `9DedWc3BMXrLdlN44jBIFz`，「🚧 Oreo Agentic UI Library - Pro version」，页 `❖ Ledger 🔵` → 子页 `↪ Design @Yiqi`）
- 作者／产品：Oreo UI Figma 库，Agent · Message 分组下的 Ledger 组件（Design 署名 @Yiqi）
- 分类：Agent 工作流 · 设计评审（**只读，本次未改 Figma 一个字，未改组件代码**）
- 代码基线：`e5457f8`（main，worktree 分支 `claude/ledger-figma-audit-d0b46d`）
- 关联记录：[2026-11-29 Agent · Message 蓝点页审计](2026-11-29-figma-agent-message-audit.md)（当时 Ledger 两页都是空画布，记作 L1；本次内容是那之后新建的）
- 12-09 对照：按 main `0e558a4` 与 Figma 2026-12-09 的现状复核，结果在第 0 节；12-01 的 Ledger 简化见 [2026-12-01 Ledger 收敛记录](2026-12-01-figma-ledger-component-simplify.md)（PR #173，2026-12-09 合入）

---

## 0. 2026-12-09 对照：这份审计哪些已经过时

> **先读这一节。** 本文写于 11-29，当时 Ledger 有 7 套母版（节点 `6220:*`）。之后 Ledger 在 Figma 里被改过**两轮**：
>
> 1. **11-29 到 12-01 之间，有人重建过一次（没有找到记录，作者不明）。** 12-01 记录里「改动前」已经是 **8 套母版 / 32 变体**，节点是 `6347:*`，母版已经从游离 frame 搬到 `↪ Design` 子页，多了一套 `Ledger/Timestamp`，图标已经是 lucide、圆角已经绑 `Radius/Capsule`。12-01 记录还写了「全部可见值沿用原有绑定」。所以下面 0.1 里图标、变量、字体、圆角的变化，**多半是这一轮做的，不是 12-01**，本节不再逐条归属。
> 2. **12-01，另一个 session 按用户给的新方向简化了 Ledger**（8 套 → 3 套），记录见 [2026-12-01 Ledger 收敛记录](2026-12-01-figma-ledger-component-simplify.md)（PR #173，2026-12-09 合入 main）。
>
> 结果是正文里引用的 `6220:*` 节点**已经全部不存在**。第 1 节起保留 11-29 原文当历史；和本节冲突的，以本节为准。
>
> 本次只更新文档，**没有改 Figma**。

### 0.1 Figma 现在是什么样（2026-12-09 只读核对）

方法：用 `use_figma` 跑只读脚本（没有写入调用），读母版集、属性定义、每个绑定变量所属的集合、文字样式和实例的主组件，再检查 11-29 的节点 id 还在不在。没有截新图，改动前后的截图见 12-01 记录的证据目录。本节初稿经过一名独立子代理复核（它另跑了 6 个只读脚本），复核意见已经并进来，推翻结论的几条我都自己重跑过一遍。

| 项 | 11-29（审计时） | 12-09 现状 |
| --- | --- | --- |
| 母版 | 7 套 / 30 变体，放在游离 frame `6220:20440` | **3 套 / 11 变体**，放在 `↪ Design @Yiqi` 的 section `6342:12430`：`Ledger/Row` `6391:604`（`Status: Default / Error / Quiet` × `State: Default / Hover`，Quiet 不配 Hover，共 5 个）、`Ledger/Participant row` `6347:1746`（`Type: Joined / Group joined / Handoff / Human takeover`，4 个）、`_Ledger participant chip` `6347:1852`（`Count: 1 / Group`，2 个） |
| 组件属性 | 7 套里 5 套一个都没有 | `Ledger/Row` 有 8 个：`Show icon`、`Icon`（实例替换）、`Label`、`Show meta`、`Meta`、`Show chevron`、`Divider left`、`Divider right`。另外两套仍然**一个属性都没有** |
| 图标 | 17 个外部库的 `Icon / *`（16px 下 1.333px）+ 1 个 `Oreo Icon/audio-lines` | 全部换成本地 `Lucide/*`：`lucide icon 2.0` 页上 11 个「… · Lucide original」分组里的 23 个母版，48 框，笔画 3 已 outline，16px 下是 1.0px。**用的不是 `Oreo Icon/*`**（同一页上有 2159 个）。名字和 4.8 的映射一致（如 `Lucide/triangle-exclamation-point`） |
| 字体 | Inter、Geist、Roboto Mono、Mona Sans 混用 | 三套母版的文字都是 Mona Sans Regular 12，挂文字样式 `Body/Small` |
| 变量 | 22 个 remote 变量；`Color/Text/Tertiary` 读到 #8a8a8a，疑为 remote | 三套母版上的绑定**全部来自本地 `Theme` 集合**（`Space/*`、`Radius/Capsule`、`Color/Text/*`、`Color/Status/Error`、`Color/Interaction/Hover`、`Color/Bg/Subtle`、`Color/Border/Subtle`，以及嵌套 Avatar 带进来的 `Color/Bg/Base`、`Color/Palette/Purple Text`）。本地只有一个 `Color/Text/Tertiary`：Oreo #838383 / Dark Oreo #7b7b7b |
| 宽度 | 固定 581 | 仍是固定 581（`Ledger/Row` 和 `Participant row` 都是 FIXED） |
| 说明 section `6227:22991` | 高 10561；7 套 Ledger 件的实例 + `Collapsed run` 14 个 + 隐藏残留 31 个 | 高 7694。实例（含嵌套）：`Ledger/Row` 37（`Status=Default` 33、`Error` 4，**`Quiet` 0、开 Divider 的 0**）、`Participant row` 19、chip 28（全部嵌在 Participant row 里）、`Collapsed run` 14，另有顶层 `Avatar` 9、`Lucide/audio-lines` 1。展开卡示例已删。隐藏残留还剩 13 个 `Chips` + 14 个 `Lucide/bot`；名字含 Prompt 的非实例图层 26 个；`❖ Message` 实例 0 个；实例之外的 242 个 frame 里 121 个叫 `Frame 2147…`；Footer 里仍是实例展示，不是母版集 |
| `Collapsed run` `6068:16113` | 推断是外部件 | **已证实**：`remote: true`（库组件 key `712f230e…`），不在任何页面上。12-01 记录把它叫作「会话气泡」（规则 F2），**这里更正**：它不是会话气泡，是两侧带线的胶囊行，文案是「View 12 more messages」或「Sun, Nov 15 5:51:12 PM」。说明页 14 个实例分布在 Top Section 2、Timestamp 5、Agent transfer 1、Voice chat 2、Agentic chat 3、Voice agent call 1 |

### 0.2 决策台账（12-09 重算，取代下面 11-29 的台账）

**已被后续改动解决或取代，不用再拍板（7 项）**

| # | 11-29 状态 | 12-09 状态 |
| --- | --- | --- |
| ③ | 已定 A1（`Type` 12 × `State` 3 = 36，全套 55） | **被 12-01 取代。** 用户那天选了「单一 `Ledger/Row`」：没有 `Type` 轴，原来 `Ledger/Event` 上的事件（`Human takeover` 挪进了 `Participant row`，其余 12 种）全是同一个 Row 靠属性填出来的。结构上接近 4.2.1 的 A2，但轴不一样（是 `Status: Default / Error / Quiet`，不是 Tone 四档）。4.2 和 4.10 的 36 / 55 口径作废 |
| ④ | 开着 | **关闭**：`Ledger/Voice chat` 整套删了，Recording 预设也就不存在了 |
| ⑤ | 已定：不加 Compact | **失去对象**：转写卡已经不属于 Ledger |
| ⑨ | 开着 | **用户已定**（12-01）：保留 Advanced 场景行，只删展开态示例。原题问的是「合并成一节、只留 2–3 个场景」，12-01 没有正面回答；这里按「保留现有各行」理解为不按原提案合并。以后要再裁，另起一题 |
| ⑫ | 已定：绑 `Radius/Capsule` | **已落地**：Row、Participant row、chip 的圆角都绑了 `Radius/Capsule` |
| ⑬ | 给了推荐：换 Mona Sans | **已落地**：Mona Sans 12，挂 `Body/Small`（本文原来建议的是 `Label/Small`） |
| ⑯ | 已定：不碰 `❖ Icon Button` | **一致，没有后续**：`Ledger/Icon button` 已删，Ledger 里不再有按钮壳 |

**已定、仍有效、还没（完全）落到 Figma（3 项）**

| # | 定下来的是什么 | 12-09 现状 |
| --- | --- | --- |
| ① | chip 可点，`State: Default / Hover / Press`，Default 无底色 | 没落地：chip 仍然只有 `Count`，`Color/Bg/Subtle` 还写死在默认态上；`Participant row` 也没有 State。4.1 / 4.1.1 不受 12-01 影响，照用 |
| ⑦ | 删 Transcript bubble 和 Icon button，转写换 `❖ Message` | **删除已落地，替换没做。** 12-01 删了两套母版（记录写明删前核过「本集之外零存活实例」；跨文件引用仍没法用 MCP 查），但用到的两个转写气泡是 detach 掉的：`6413:620`、`6413:622` 现在是 FRAME，名字仍叫 `Ledger/Transcript bubble`，挂在 `Message` 下。`6347:1901` 按 id 还能取到（COMPONENT_SET，不挂在任何页面上，0 实例；12-01 记录的 12-09 复核也记了这一点，原因未证实，不算删除失败）。剩下的是把这两个 detach 出来的 frame 换成 `❖ Message` |
| ⑩ | 进行中 → 完成走 (c)：loader 图标 + 关 Meta + shimmer | 方案仍然成立：`Ledger/Row` 的 `Icon` / `Show meta` / `Label` 刚好够画 (c) 的两端，不用改结构。说明页还没有「进行中」示例 |

**仍开着（7 项，其中 3 项问题本身变了；⑰ 已移交给展开面组件）**

| # | 事项 | 12-09 要问的是什么 |
| --- | --- | --- |
| ② | `Collapsed run` 归谁 | **问题变了。** 事实已查清：它是外部库的远端组件，画的是时间戳和「View N more messages」折叠入口。12-01 已经让 `Ledger/Row` 能画这两种（`Status=Quiet`、两侧 Divider、chevron），但只在 Design 子页的 section 里用了；说明页 37 个 Row 实例里 Quiet 和 Divider 都是 0，时间戳和折叠入口仍全部用这 14 个远端 `Collapsed run`（12-01 记录把它列为「本次未处理的既有问题」）。现在要定的是：说明页的时间戳和折叠入口换成 `Ledger/Row`，还是保留远端件 |
| ⑥ | Tone 档位 | **问题变了。** 现在是 `Status: Default / Error / Quiet`（组件描述原文只有「Status=Error turns the label red」；Quiet 给时间戳用，出自 12-01 记录）。要定的是：Status 要不要补 `Success` / `Warning`。现在 Compliance passed、Calling hours、Model fallback 都是 Default |
| ⑧ | 库级 focus ring | 不变 |
| ⑪ | 交接措辞 | 不变：`Participant row` 里 `Handoff`（箭头式）和 `Human takeover`（整句式）两种语法还并存，只是现在归在同一个母版下 |
| ⑭ | 说明页标题改纯英文 | 不变：标题仍是「Timestamp 时间戳」这种中英混排 |
| ⑮ | 头像 fixture 统一 | 本次没有复核 |
| ⑰ | 卡片头部四个图标动作用什么壳 | **问题变了。** 12-01 把展开卡（Voice chat 卡片、Event detail）整个移出了 Ledger，说明页写明「展开后的转录面是另一个组件」，**所以 Ledger 里已经没有卡片头部了**。⑰ 已经**不是 Ledger 的事**，留在这张表里只为可追溯。它现在问的是：负责展开面的那个组件（本次没有查它是否已经存在），图标动作要不要用升为公开件的 `_Message Action Item`。`_Message Action Item`（`5565:6577`）现状和 4.7.1 写的一致：12 个变体（`Status` ×4 × `Overlay: None / Tooltip / Menu`；Overlay 轴来自 PR #168 记录的那次 Figma 改动，PR 已于 2026-12-09 合入），radius 6 仍是裸值 |

**依赖别人的 2 项，都还在**

| 事项 | owner | 12-09 |
| --- | --- | --- |
| 图标进发布层 | @Nicole | `🌀 Icon`（`1:7`）仍是空页；`Oreo Icon/*`（2159 个）和 Ledger 实际在用的 `Lucide/*`（23 个）都还在 `🚧 lucide icon 2.0` 上。**新冒出一个问题**：Ledger 用的是 `Lucide/*` 而不是 `Oreo Icon/*`，哪一套是发布目标要 @Nicole 定 |
| Avatar stack 母版 | @Yiqi | `↪ Avatar stack @Yiqi🚧` 仍没有母版集。chip 的 `Count=Group` 现在是用三个本地 `Avatar` 实例拼出来的，不再用外部的 `Avatar Stack` |

### 0.3 第 3 节的问题清单逐条现状

| 条目 | 12-09 |
| --- | --- |
| D1 | 图标**已解决**（换成本地 `Lucide/*`）；Avatar Stack **已解决**（换成本地 `Avatar`）；`Collapsed run` 仍是外部件，已证实，见 ② |
| D2 | 两套混用**已解决**，但落在 `Lucide/*` 上而不是 `Oreo Icon/*`，见上面的依赖项 |
| D3 | 已证实是 remote，画的是时间戳 / 折叠入口，见 ② |
| D4 | **未解决**：母版在 Design 子页的 section 里，说明页 Footer 放的是实例 |
| D5 | **部分**：chip 改成了 `_Ledger participant chip`；`Ledger/Row` 和 `Ledger/Participant row` 仍是斜杠前缀 |
| D6 | 不变 |
| V1 | **未解决**（① 没落地） |
| V2 | **换了一种方式解决**：单一 Row + 属性 |
| V3 | Row **已解决**；Participant row 和 chip 仍然零属性 |
| V4 | 归属**已解决**（同一个母版），语法没统一，见 ⑪ |
| V5 | 不变：`Group joined` 仍是独立的 Type |
| V6 | Hidden events 成了 Row 的一种用法；Row 也能画时间戳（Quiet + Divider），但说明页仍用 `Collapsed run`，见 ② |
| V7 / V9 / V10 / V11 | 随母版删除**消失** |
| V8 | Row 有 Hover；Participant row 和 chip 没有任何状态；全线没有 Disabled / Focus |
| I1 | **已解决**：16px 下 1.0px |
| I2 | **部分**：Row 里 Icon 是 16，Chevron 仍是 14 |
| I3 / I4 | 随卡片头部删除**消失** |
| T1 | 三套母版**已解决**；说明 section 里的上下文图层没有逐个复核 |
| T2 / T6 | 母版**已解决** |
| T3 | 母版的间距和圆角**已绑** `Space/*` / `Radius/Capsule` |
| T4 | **消失** |
| T5 | 固定宽 581 **没变**；被裁切的卡片已经删了 |
| T7 | **已解决**：本地只剩一个 Tertiary |
| S1 | **未解决**：26 个 Prompt 命名的非实例图层，`❖ Message` 实例仍是 0 个；12-01 又多了两个 detach 出来的 `Ledger/Transcript bubble` frame（见 ⑦） |
| S2 | **未解决**：121 个 `Frame 2147…` |
| S3 | **未解决** |
| S4 | **部分**：隐藏 `Chips` 从 17 个减到 13 个，14 个 `Lucide/bot` 还在 |
| S5 | 不变 |
| S6 | **部分**：Transcript bubble 和 Icon button 的母版已删；时间戳一节仍由远端 `Collapsed run` 画，不是 Ledger 自己的件 |
| S7 | 本次没有复核 |
| S8 | **已解决**：展开态示例已删 |

### 0.4 第 4、5 节的方案还剩什么用

- **照用**：4.1 / 4.1.1（chip 状态、嵌套点击区）；4.2.2 的 (c)；4.9（Focus 是库级）。
- **前提要重核**：4.8 的尺寸规则（盒子统一 16）。它的依据是「Oreo Icon 画在 48 框、stroke 3，所以只有 16 / 32 落整数」。复核时读到 `Oreo Icon/*` 现在的 strokeWeight 是 **1.667**（48 框，抽了 wrench、x、chevron-down、arrow-right 等，16px 下约 0.56px），和 11-29 的读数对不上；Ledger 实际用的 `Lucide/*` 是 outline 后 3/48，16px 下 1.0px，这一套仍符合原来的推理。哪一套是发布目标定下来之前（见依赖项），4.8 先当待核。Row 里的 chevron 仍是 14。
- **作废**：4.2 / 4.2.1 / 4.10 的变体口径（③ 被取代）；4.3 的 Divider / Disclosure 拆分（被单一 Row 的 `Quiet` + Divider 属性 + chevron 取代）。
- **没采用，留作参考**：4.4 的 `Layout × State`（12-01 保留了 4 个 `Type`）；4.2 的 Tone 表，现在是 ⑥ 的参考。
- **移出了 Ledger，留给展开面组件**：4.5 / 4.6 / 4.7 / 4.7.1。4.7 的原则（被判定为错误的件，它的数值不作规格）和 4.7.1 对 ⑰ 的分析，到那个组件建的时候再用。
- **第 5 节**：Expansion、Detail cards、Voice chat 卡片这几节随 12-01 移出了 Ledger；Anatomy / Row types / States / Participants / Resilience 的结构建议仍可用；⑨ 已定保留进阶场景行。

---

## 决策台账（2026-11-29 原样，已过时，以 0.2 为准）

用户逐条拍板，这里是 11-29 当时的状态。详细理由见各自的小节。变体口径随决策变动，当前为 **`Ledger Row` 36 / 全套 55**。

**已定 7 项**

| # | 事项 | 定下来的是什么 | 出处 |
| --- | --- | --- | --- |
| ① | 人名 pill 可不可点 | **可点，但不是筛选器，点击落点不由组件负责** —— 组件只表达可供性。`Count` × `State: Default / Hover / Press` = 6 变体，**不做 Selected**，Focus 归 ⑬。嵌套点击区：行 hover 不撤、chip 叠一层 | 4.1 / 4.1.1 |
| ③ | `Ledger Row` 的变体结构 | **走 A1**：保留 `Type` 语义轴（12 个取值）× `State` 3 态 = 36 变体，属性与变体轴并存。A2 留档 | 4.2 / 4.2.1 |
| ⑤ | 要不要给 `_Message Bubble` 加 `Size: Compact` | **不加**，转写直接用 `❖ Message` 的默认取值。那条「紧凑需求」是从判定为错误的 `Ledger/Transcript bubble` 上反推的，不成立；卡片宽 581 也不挤 | 4.7 |
| ⑦ | 删 `Ledger/Transcript bubble` 与 `Ledger/Icon button` | **删**。Transcript bubble 换 `❖ Message`；Icon button 换成「`Oreo Icon/*` + ⑰ 定下来的壳」，**不是**换 `❖ Icon Button`。属写入阶段动作，前置只剩一条：先查本文件之外的引用，有就先替换再删 | 4.7 / 4.7.1 |
| ⑩ | 「进行中 → 完成」怎么表达 | **走 (c)**：Tone 不动，进行中换 `Oreo Icon/loader-circle` + 关 `Show meta` + label 走 shimmer，切换交给代码。兜底是局部补 running Type，不加全局轴 | 4.2.2 |
| ⑫ | pill 圆角用什么 token | **绑已有的 `Radius/Capsule`**（实测 = 999，满圆角），不新增 token | 4.1 / T3 |
| ⑯ | 要不要给 `❖ Icon Button` 加 24 尺寸 | **不加，不碰这个共享件** —— 照 `❖ Menu` 的做法，图标直接用 `Oreo Icon/*`，不包按钮壳。⑦ 的第 2 条前置随之作废 | 4.7.1 |

**还开着 10 项**

| # | 事项 | 现在卡在哪 | 出处 |
| --- | --- | --- | --- |
| ② | `Collapsed run` 归 Ledger 还是归 ❖ Message | **先是事实问题**：母版不在本文件任何页面上，要先在 Figma 里查来源。没查清之前 4.3 整节悬空 | 4.3 / D3 |
| ④ | Voice chat 的 Recording 真做播放条还是删掉这个预设 | 现在它和 Expanded 逐层一致，描述承诺的播放条不存在 | 4.6 |
| ⑥ | Tone 四档（Neutral / Success / Warning / Error）+「只染图标、Error 例外」 | 等确认，尤其 Error 这个例外 | 4.2 |
| ⑧ | 库级 focus ring 规范 | `Color/Border/Focus` 变量已有，但全库没一个组件有 Focus 变体，是库级决定 | 4.9 |
| ⑨ | 「进阶场景」四个 Row 合并成一节、只留 2–3 个场景 | 等于裁掉说明页原本要教的内容 | 5.2 |
| ⑪ | 交接措辞统一成整句式 | **已给推荐**，否决即可 | 4.4 / 6 |
| ⑬ | 字体从 Inter 换到 Mona Sans | **已给推荐**，会让整页字形变一遍 | T2 |
| ⑭ | 说明页标题改纯英文 | **已给推荐** | S5 |
| ⑮ | 头像 fixture 统一成真人照片 | **已给推荐** | S7 |
| ⑰ | 卡片头部四个图标动作用什么壳 | 图标用 Oreo Icon 已定；要定的是壳的归属。**推荐 A**：把 `_Message Action Item` 升为公开件 `Icon Action` 两处共用（24×24，与卡片头部高 40 相容）。B 保留私有前缀但共用，C Ledger 自己做一个 | 4.7.1 |

**不是取舍、是依赖别人的 2 项**（见 D6）

| 事项 | owner |
| --- | --- |
| 2055 个 `Oreo Icon/*` 还住在 🚧 lucide 2.0 页上，Foundations 的 `🌀 Icon` 是空页 —— 不进发布层，Ledger 换完图标也发不了 | @Nicole |
| 本库自己的 Avatar stack 还没有母版集，chip 的 `Count=Group` 没有可替换目标 | @Yiqi |

---

## 1. 审计范围与依据

页 `❖ Ledger 🔵`（`6068:15760`）本身仍是空画布；全部内容在子页 `↪ Design @Yiqi`（`6068:15761`），画布上有两个顶层对象：

| 对象 | node | 性质 | 位置 |
| --- | --- | --- | --- |
| `Ledger · Components` | `6220:20440` | 普通 frame，装 7 个母版集 | x=4148，**在说明 section 之外** |
| `Ledger · Use cases` | `6227:22991` | section，说明页（Main Frame + Footer 实例） | x=2792 |

7 个母版集：

| 母版集 | node | 变体轴 | 变体数 | 变体之外的属性 |
| --- | --- | --- | --- | --- |
| `Ledger/Icon button` | `6220:20441` | `State: Default / Hover` | 2 | `Icon`（实例替换） |
| `Ledger/Transcript bubble` | `6220:20446` | `Role: User / Agent` | 2 | 文本属性 ×1 |
| `Ledger/Voice chat` | `6220:20451` | `State: Collapsed / Hover / Live / Expanded / Empty / Recording` | 6 | 无 |
| `Ledger/Event` | `6220:20540` | `Type: Tool call / Tool failed / Node transition / Transfer / Human takeover / Keypad / Compliance passed / Compliance blocked / Calling hours / Model fallback / Knowledge base / Call ended / Hidden events` | 13 | 无 |
| `Ledger/Participant chip` | `6220:20606` | `Count: 1 / Group` | 2 | 无 |
| `Ledger/Participant event` | `6220:20613` | `Type: Joined / Group joined / Handoff` | 3 | 无 |
| `Ledger/Event detail` | `6220:20630` | `Type: Tool call / Compliance blocked` | 2 | 无 |

说明 section 的 Content Container（`6227:23005`）结构：Top Section → `Heading/Fundamentals 基础用法` → 3 个 Row → `Heading/Advanced 进阶场景` → 5 个 Row → `Footer`（里面是「Ledger components」清单）。

依据：
- 文件自身的「📖 Contribution Workflow」（`4568:45`）步骤 03 的输出格式「问题｜证据与节点｜影响｜优先级｜建议最终态」与检查维度（default / hover / press / focus-visible、selected / disabled、数据与 AI 场景态、variant / size / 图标 / 主题 / 文字长度、窄屏 / 键盘 / 减少动态效果）。
- 版式与命名对照：「📋 Component Template」页 `Template` section（`5222:7645`）与已改完的 `❖ Message Actions`（`5616:9170`）。
- 图标规范对照：lucide icon 2.0 页的「Sizing Rules · Before & After」（`5243:414`）。
- 变量对照：本文件 Theme 变量集（`Color/*`、`Space/*`、`Radius/*`、`Label/*`、`Body/*`）。

方法：`get_metadata` 读结构 + `get_screenshot` 看渲染 + `get_variable_defs` 核变量绑定 + `get_design_context` 读精确的层级／尺寸／颜色绑定／主组件名。图标笔画粗细是直接下载导出的 SVG 量路径宽度得到的，不是目测。

---

## 2. 实际看到了什么

### 2.1 七个母版集总览

![Ledger · Components 全部 7 个母版集](../evidence/figma-ledger-20261129/figma/ledger-components-all.png)

### 2.2 Ledger/Event（13 个 Type，一行一条）

![Ledger/Event 13 个变体](../evidence/figma-ledger-20261129/figma/event-set.png)

- 结构统一：`Trigger`（pill 容器，Auto Layout，gap 4，px 10 / py 4，radius `radius-full`，**overflow clip**）→ `Icon` 16×16 + `Label` + `Meta`。
- 字号 12 / 行高 16，字体 **Inter**（`12pt/regular`），Label 绑 `Color/Text/Secondary`，Meta 绑 `Color/Text/Tertiary`；`Tool failed` / `Compliance blocked` 的 Label 绑 remote 的 `Status/Error`（#f54a45）。
- `Human takeover` 是唯一带参与者 pill 的一条（`6220:20563` 是 `Ledger/Participant chip` 实例），行高 44 而非 40，左 padding 6 而非 10。
- `Hidden events`（Show 4 system events）没有 Icon，尾部挂一个 14×14 的 chevron。
- **没有任何文本属性**：Label / Meta 只能双击进组件覆写。

### 2.3 Ledger/Participant chip 与 Participant event

![Ledger/Participant chip：Count=1 / Count=Group](../evidence/figma-ledger-20261129/figma/participant-chip-set.png)

![Ledger/Participant event：Joined / Group joined / Handoff](../evidence/figma-ledger-20261129/figma/participant-event-set.png)

- chip = `Avatar`（16×16，`Avatar Stack Item` 实例）+ `Label`；底色 `Color/Bg/Subtle`（#0000000d）**写死在 Default 上**，radius 999 是裸值，gap 3 / pl 2 / pr 3 / py 2 全是裸值。
- 只有 `Count` 一个轴，**没有任何状态轴**，所以现在没有「默认无底、hover 才有底」的表达方式。
- `Participant event / Handoff` = chip + 12×12 箭头 + chip + Meta；`Ledger/Event / Human takeover` = chip + 「took over from」+ chip + Meta。**两个母版集各做了一遍「交接」。**

### 2.4 Ledger/Voice chat（6 态）

![Ledger/Voice chat 六个状态](../evidence/figma-ledger-20261129/figma/voice-chat-set.png)

- Collapsed / Hover / Live 是单行 pill；Expanded / Empty / Recording 是卡片（Header + Transcript）。
- Header（`6220:20469`）= `Leading`(More 24) + `Title`(`Icon/audio-lines` 16 + Label + Duration + Rate 组两个 24) + `Trailing`(Close 24)，底部 0.5px `Color/Border/Subtle` 描边。
- **`State=Recording` 和 `State=Expanded` 的子树逐层一致**（`6220:20508` vs `6220:20468`：同样的 Header、同样 5 行 Row/User · Row/Agent、同样的 Scroll fade），而它自己的组件描述写的是「Recording adds a playback bar (play, scrubber, time, copy transcript)」—— **描述里的播放条根本不存在**。
- Expanded / Recording 固定高 272，Transcript 固定高 232，第 5 行（`6220:20530`，y=208 h=36）底边落在 244，**被裁掉 12/36（约三分之一）**，截图里「Perfect. Book a table for two at 10」只剩上面一截。

### 2.5 Ledger/Event detail

![Ledger/Event detail：Tool call / Compliance blocked](../evidence/figma-ledger-20261129/figma/event-detail-set.png)

- Header 的 `Leading / Title / Trailing` 三段结构和 Voice chat 一模一样，但是**另抄了一份**，不是共用母版。Tool call 的 Trailing 多一个 copy 图标。
- 只覆盖 13 个 Event Type 中的 2 个。

### 2.6 说明 section

![Top Section（Overview）](../evidence/figma-ledger-20261129/figma/usecases-top-section.png)

![Row/Timestamp 时间戳](../evidence/figma-ledger-20261129/figma/usecases-row-timestamp.png)

![Row/Agent transfer 转接](../evidence/figma-ledger-20261129/figma/usecases-row-agent-transfer.png)

![Footer「Ledger components」清单](../evidence/figma-ledger-20261129/figma/usecases-footer-inventory.png)

section 里的实例统计（`6227:22991` 子树）：

| 实例 | 次数 | 说明 |
| --- | --- | --- |
| `Ledger/Event` | 33 | 主体 |
| `Ledger/Participant event` | 16 | 主体 |
| `Ledger/Voice chat` | 13 | 主体 |
| `Ledger/Event detail` | 4 | 主体 |
| `Collapsed run` | 14 | **不在 7 个母版集里**，母版 `6068:16113` 取不到 |
| `Chips` | 17 | 全部 hidden，Prompt 模板残留 |
| `lucide/bot` | 14 | 全部 hidden，Prompt 模板残留 |
| `Avatar` | 9 | 上下文道具 |
| `Ledger/Transcript bubble` | 2 | 只出现在 Footer 清单里 |
| `Ledger/Icon button` | 2 | 只出现在 Footer 清单里 |
| `Oreo Icon/audio-lines` | 1 | 唯一一个直接放置的 Oreo Icon |
| `Footer` | 1 | 模板页脚条 |
| `Message` / `_Message Bubble` | **0** | — |

（共 126 个实例、12 种名称。）

并且：section 子树里有 **17 份 `Free/Prompt` + 17 份 `Free/_Prompt Box`** 的脱离拷贝，266 个 frame 里 **121 个叫 `Frame 2147xxxxxxx`**（45%）。所有看起来像「消息气泡」的东西（黑色用户气泡、带尾巴的 `Vector 82`、灰色 Agent 气泡、头像 + 名字），都是从 Prompt Box 脱离出来的手搭图层，不是 `❖ Message` 实例。

### 2.7 图标到底来自哪几套

| 用在哪 | 主组件名 | node | 能不能在画布上定位 |
| --- | --- | --- | --- |
| Voice chat / Event detail 标题 | `Oreo Icon/audio-lines` | `6071:18687` | ✅ 能（48×48 COMPONENT，在 🚧 lucide 2.0 页上） |
| Event 11 条 + 头部 ···、👍、👎、copy | `Icon / Wrench`、`Icon / TriangleAlert`、`Icon / GitBranch`、`Icon / ArrowRightLeft`、`Icon / Grid3x3`、`Icon / ShieldCheck`、`Icon / ShieldX`、`Icon / Clock`、`Icon / Cpu`、`Icon / BookOpen`、`Icon / PhoneOff`、`Icon / EllipsisHorizontal`、`Icon / ThumbsUp`、`Icon / ThumbsDown`、`Icon / Copy` | `6073:22327`–`6073:22364` | ❌ 不在任何页面上 |
| 头部关闭、Hidden events / Voice chat hover 的 chevron | `Icon / X`、`Icon / ChevronDown` | `5098:1188`、`5098:2263` | ❌ 不在任何页面上 |
| Participant chip 的头像 | `Avatar Stack Item` / `Avatar Stack` | `6073:25091`、`6214:18257` | ❌ 不在任何页面上 |

**这些母版是存在的，只是不在画布上。** 对它们的 node id 调 `get_metadata` 会返回 `invalid node selection. Ask the user to select a node from a visible page on the canvas` —— 这句话本身就是答案：节点没挂在任何 canvas 页下。用 `get_design_context` 去读**使用它们的 Ledger 节点**，这些主组件全都解析得出来，连 Figma 里写的组件描述都完整（例如 `Icon / ArrowRightLeft` → `horizontal, sideways, …, transfer, revert`；`Avatar Stack` → `⚠️ Developed by Social ⚠️ An Avatar Stack displays a group of user avatar images…`）。

三条证据指向「从别的文件粘过来的外部件」而不是「被删的本地件」：

1. `Avatar Stack` 的内部图层 id 是 `35126:196742` / `35126:198179` 这种，**完全落在本文件 id 空间（1:x–6227:x）之外**（我自己在 chip 的 design context 里就读到了 `I6220:20563;6220:20608;35126:196742`）。
2. 它的组件描述署名 `⚠️ Developed by Social ⚠️`，是别的团队的库。
3. `get_libraries` 显示本文件只订阅了它自己一个库，但 §3.4 T1 里有 22 条 remote 变量 —— 说明这个文件里「来自未订阅库的粘贴内容」是常态。

⚠️ **`search_design_system` 搜不到不能当存在性证据**：同一次调用里查 `Oreo Icon audio-lines` 也返回空，而它明明是本地的活母版。这个接口只索引已发布库，对「存不存在」零信息量。（本文上一版把它当成第二条证据，是错的。）

笔画实测（下载导出 SVG 量路径宽度，都是 16×16 viewBox 的 outline）：

| 图标 | 来源 | 16px 下的笔画 |
| --- | --- | --- |
| `Oreo Icon/audio-lines` | Oreo Icon（48 框 / stroke 3 规范） | **1.00px** |
| `Icon / X` | 另一套 | **1.333px** |
| `Icon / ArrowRightLeft` | 另一套 | **1.333px** |

也就是说 Ledger 行里那 15 个图标比 Oreo Icon **粗 33%**，而且它们和唯一一个 Oreo Icon（audio-lines）并排出现在同一个 Header 里。

颜色也分家：

| 位置 | 绑定 | 值 |
| --- | --- | --- |
| Event / Participant event 行内图标 | `Color/Text/Tertiary` | #8a8a8a |
| 卡片标题里的 audio-lines | `Color/Text/Tertiary` | #8a8a8a |
| 头部按钮 ···、👍、👎、✕ **默认态**（`6220:20442`） | `Color/Text/Secondary` | #646464 |
| 头部按钮 **hover 态**（`6220:20444`） | `Color/Text/Primary` | #000000 |
| Event detail / Voice chat 子树里另有 | remote `Icon/Primary` | #172131 |

（上一版把 #000 写成了默认态。那是 hover。原因是对**母版集**调 `get_variable_defs` 会把所有变体的变量合在一起返回，要逐个变体节点去读才准 —— `6220:20442` 只返回 Secondary，`6220:20444` 才有 Primary。）

---

## 3. 问题清单（问题｜证据｜影响｜优先级｜建议最终态）

优先级：**P0** = 阻塞，必须先决策或先修；**P1** = 必须改；**P2** = 可选优化。

### 3.1 母版归属与依赖（P0 / P1）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| D1 | Ledger 依赖的 18 个主组件是从本库之外粘进来的、不在本文件任何页面上：17 个图标（`6073:22327`–`6073:22364`、`5098:1188`、`5098:2263`）+ `Avatar Stack Item` / `Avatar Stack`（`6073:25091`、`6214:18257`） | 见 2.7：node id 不挂在任何 canvas 页下；`Avatar Stack` 内部图层 id `35126:*` 落在本文件 id 空间外；描述署名 `⚠️ Developed by Social ⚠️`；`get_libraries` 显示本文件只订阅自己一个库 | 这些母版在本文件里编辑不了、也不随本库发布走；使用方更新库时它们不会跟着更新，等于把别人库的快照焊进了 Ledger | **P1** | 按 D2 全部换成本库的 `Oreo Icon/*`，头像换成库内自己的 Avatar / Avatar stack |
| D2 | 同一个组件里混了两套图标：17 个外部库的 `Icon / *`，只有 1 个本库的 `Oreo Icon/audio-lines` | 2.7 表；`Ledger/Voice chat` Header `6220:20469` 里 audio-lines（Oreo）和 ThumbsUp / X（另一套）并排 | 粗细差 33%，视觉不统一；也就是你说的「图标太抢眼」 | **P1** | 17 个图标全部换成 `Oreo Icon/*`（映射见 4.8，17 个名字已逐个核对存在） |
| D3 | `Collapsed run`（`6068:16113`）被用了 14 次，却不在 `Ledger · Components` 里，命名也没有 `Ledger/` 前缀，母版同样不在任何页面上（和 D1 同因） | 实例统计见 2.6；`get_design_context(6227:23018)` 能解析出它和它的描述「A run of older messages folded into one line…」；`get_metadata(6068:16113)` 取不到 | 说明页第一节「Timestamp 时间戳」讲的东西，在 Ledger 的母版清单里根本没有；而且它的底色绑 remote `bg/body` | **P1** | 先在 Figma 里找到它（Assets 面板 / 选中实例看来源），再定归属：并入 Ledger（见 4.3）还是明确属于 ❖ Message |
| D4 | 母版集停在 section 外面的游离 frame `Ledger · Components`（`6220:20440`，x=4148），而模板要求母版放在 Content Container 底部的 `Footer` 区 | 对照 `Template`（`5222:14869` / `5222:14991`）与 `❖ Message Actions`（`5616:9280` / `5616:9283`，里面直接放 `_Message Action Item` 和 `Message Actions` 两个母版集） | 说明页滚到底看不到母版，审阅与交付都要两头跳 | P1 | 把 7（或重组后的 N）个母版集搬进 section 底部，一个母版一个 `_<组件名>` frame，删掉游离 frame |
| D5 | 命名不合库里的习惯：库内是 `Message Actions` / `_Message Action Item`（公开件裸名、私有原子加 `_`），Ledger 全用 `Ledger/xxx` 斜杠前缀 | `5565:6586`、`5565:6577` vs `6220:20441`…`6220:20630` | Assets 面板里会多出一层 `Ledger` 文件夹，和其它组件不是一个层级体系 | P1 | 公开件：`Ledger Row`、`Ledger Participant Row`、`Ledger Card`、`Ledger Disclosure`、`Ledger Divider`；私有原子：`_Ledger Participant Chip` |
| D6 | 换 Oreo Icon 依赖一个未完工的页：2055 个 `Oreo Icon/*`（48×48 母版）全部住在 🚧 `↪ lucide icon 2.0 🚧 @Nicole`（`5223:17343`）上，Foundations 的 `🌀 Icon`（`1:7`）是**空页**。头像那边，`↪ Avatar stack @Yiqi🚧`（`6071:17190`）只有裸 Avatar 实例、没有本库自己的 Avatar stack 母版集，所以 chip 现在只能用别人库的 `Avatar Stack`（D1） | `get_metadata(1:7)` 返回空 canvas；`5223:17343` 子树里 `Oreo Icon/*` 共 2055 个；`6071:17190` 子树无 symbol | D2 的前提卡在别人手上；chip 的 `Count=Group` 没有本库内的可替换目标 | **P1** | 写成带 owner 的依赖项：Oreo Icon 进发布层（@Nicole）、本库自己的 Avatar stack 出母版（@Yiqi） |

### 3.2 变体结构（P1）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| V1 | `Ledger/Participant chip` 只有 `Count` 轴，**没有状态轴**，灰底写死在默认态 | `6220:20606` 只有 `Count=1` / `Count=Group`；填充 `Color/Bg/Subtle` 挂在两个变体自身 | 你要的「默认无底色、hover 才有」现在无法表达 | **P1** | 已定（决策点 ①）：加 `State: Default / Hover / Press`，Default 填充设为无；不做 Selected；三态盒模型一致，避免位移。见 4.1 与 4.1.1 |
| V2 | `Ledger/Event` 把 13 个业务语义做成 13 个变体，但 13 个变体的结构完全相同（Icon + Label + Meta），只有图标、文案、色调不同 | `6220:20540` 下 13 个 symbol，`get_design_context` 显示它们共用同一份 Trigger / Icon / Label / Meta 布局 | 新增一种事件要加一个变体；33 个实例的文案只能双击进去改；语义被锁死在设计稿里，代码侧无法参数化 | **P1** | 折成 `Ledger Row`：变体轴只留 `Tone: Neutral / Warning / Error` × `State: Default / Hover`（6 个），图标走实例替换、文案走文本属性、Meta 走文本 + 布尔。13 个 Type 改成说明页上的预设示例 |
| V3 | 全部 7 个母版集里，只有 `Ledger/Icon button` 有实例替换属性、只有 `Ledger/Transcript bubble` 有文本属性；Event / Voice chat / Participant 系列**一个属性都没有** | `get_design_context` 得到的 props：`LedgerEvent{type}`、`LedgerVoiceChat{state}`、`LedgerParticipantChip{count}` | 右栏改不了任何文案，全部要钻进实例覆写；说明页 66 个实例都是这么堆出来的 | **P1** | 每个公开件至少给：`Label`（文本）、`Meta`（文本）、`Show meta`（布尔）、`Icon`（实例替换）；Participant 行给 `Participant`（实例替换到 chip） |
| V4 | 「交接」这件事在两个母版集里各做了一遍，语法还不一样：`Event / Human takeover` 是「Linh took over from Ava」，`Participant event / Handoff` 是「Ava → Linh」 | `6220:20561` vs `6220:20624` | 同一个业务概念两个归属，用的人不知道该拿哪个 | P1 | 归到 `Ledger Participant Row` 一个组件，用 `Type` 或文本属性区分措辞；`Event` 里删掉 Human takeover |
| V5 | `Participant event / Group joined` 只和 `Joined` 差在 chip 的 `Count=Group`，却单独做了一个 Type | `6220:20619` vs `6220:20614` | 变体数被 chip 的属性重复放大 | P2 | 删掉 `Group joined`，改由嵌套 chip 的 `Count` 属性控制 |
| V6 | `Hidden events`（Show 4 system events）是个展开控件，不是一条事件，却和 12 条事件挤在同一个 `Type` 轴上；它和 `Collapsed run` 是同一件事（把若干条折成一行） | `6220:20602`（无 Icon、尾部 chevron）与 `Collapsed run` 的描述「A run of older messages folded into one line」 | 语义混在一个轴里；同一个交互两个实现 | P1 | 从 `Type` 轴移出，和 `Collapsed run` 合成一个 `Ledger Collapsed`（`Kind: Run / Timestamp / Hidden events`） |
| V7 | `Ledger/Voice chat` 的 `State` 轴把「hover 反馈」和「展开形态」混在一个轴上（Collapsed / **Hover** / Live / Expanded / Empty / Recording）—— 和 Message Actions 上一轮刚拆掉的 `State` 轴是同一个毛病 | `6220:20451`；对照 Message Actions 已改为 `Rating × Reading` | 以后要加「Live 的 hover」就得再加变体，组合爆炸 | **P1** | 拆成两个组件：`Ledger Voice Chat`（行形态，`State: Default / Hover / Live`，建在 `Ledger Row` 上）+ `Ledger Voice Chat Card`（卡片形态，`State: Transcript / Empty / Recording`） |
| V8 | 缺状态：Event / Participant event / Event detail / Participant chip 全系列没有 hover（尽管 `Ledger/Event` 的组件描述白纸黑字写着「Hover shows the same pill fill + chevron」）；全系列没有 focus-visible；Icon button 只有 Default / Hover，没有 Press / Disabled | 各母版集变体清单；`Ledger/Event` 描述文本 | 描述承诺的态没做出来，代码实现时只能自己发明 | **P1** | 每个可点原子补 Default / Hover / Press / Focus；不可点的（纯展示行）就在描述里写明不可点 |
| V9 | `Ledger/Transcript bubble` 是 `❖ Message` 气泡的第二份实现，参数还对不上 | `6220:20446`：radius **18 裸值**、padding 12/8 裸值、14px 裸值、**Inter**；`_Message Bubble`（`5851:6408`）：radius 24 绑 `Radius/Container`、padding 16/10 绑 `Space/x8`、`Body/Large` **Mona Sans** | 库里有两种气泡，字体都不一样 | **P1** | 删掉 `Ledger/Transcript bubble`，Voice chat 卡片里改用 `❖ Message`（`Emphasis=True/False`，无头像无名字，默认尺寸）。**注意它这组数字（18 / 12-8 / Inter）不构成规格** —— 不要拿它去反推 Message 该加什么尺寸，见 4.7 的原则 |
| V10 | `Ledger/Icon button` 是库内 `Icon Button`（**`23:11978`**，在 ❖ Button 页）的第三份实现 | `6220:20441` 24×24 / radius `radius-md` / hover `fill/Nav-Hover`；库内 `Icon Button` 28 变体（`Type × Shape × Status × Disabled × is Floating`），**有 Ghost、没有 Size 轴，全是 32×32** | 同一个 ghost 图标按钮三套尺寸与圆角；而且库内那个尺寸对不上 Ledger 的 24 | P1 | 已定（⑦）：删掉改用 `❖ Icon Button`，但要等 ⑯ 先给它加 24 尺寸。见 4.7 |
| V11 | Voice chat Header 和 Event detail Header 是两份手抄的相同结构（Leading / Title / Trailing） | `6220:20469` 与 `6220:20654` 层级一致 | 改一处要改八个变体 | P1 | 抽出 `_Ledger Card Header`，用布尔属性控制 `Show more / Show rate / Show copy / Show close`，Voice chat 卡片和 Event detail 都嵌它 |

### 3.3 图标与视觉重量（P0 / P1）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| I1 | 行内图标笔画 1.333px，比 Oreo Icon 同尺寸粗 33% | 导出 SVG 实测 5 个：`Icon / X`、`Icon / ArrowRightLeft`、`Icon / ThumbsUp`、`Icon / ThumbsDown` 均 1.333px（24 框 / stroke 2 缩到 16），`Oreo Icon/audio-lines` 1.00px（48 框 / stroke 3 缩到 16）；其余按同属一套推断 | 12px 文字旁边挂 1.33 笔画的图标，重心全压在图标上 —— 你说的「太大太抢眼」 | **P1** | 换 Oreo Icon，笔画自动降到 1.0（−25%），**盒子保持 16 不要降到 14**，理由见 4.8 |
| I2 | 行内图标尺寸三种并存：16（Event 图标 / 卡片标题的 audio-lines）、14（chevron ×2）、12（Participant event 的箭头） | `6220:20558`=16、`6220:20462`=14、`6220:20605`=14、`6220:20627`=12 | 同一行里的符号大小没有规律 | **P1** | **盒子一律 16**（行内图标、方向连接符、chevron、按钮内图标都是 16）。Oreo Icon 画在 48 框上，只有 16 / 32 落整数；chevron 嫌大就换 `Oreo Icon/chevron-down_small`，保持 16 的盒子。详见 4.8 |
| I3 | 同一条卡片标题行里，audio-lines 绑 `Color/Text/Tertiary`（#8a8a8a），紧挨着的 👍 / 👎 按钮绑 `Color/Text/Secondary`（#646464）—— 标题图标比它旁边的操作按钮还浅；另外子树里还有一处 remote `Icon/Primary`（#172131） | 逐变体读：`6220:20442` Default=Secondary、`6220:20444` Hover=Primary；`6220:20469` 的导出 SVG 里 More/Thumbs/Close 全是 `fill="#646464"`、audio-lines 是 `#8A8A8A` | 「头部不和谐」主要来自两件事：同一行里两档灰、以及和行内图标的笔画粗细差（见 I1）。**不是**因为头部是纯黑 —— 默认态本来就是 Secondary | P1 | 统一卡片标题行：标题图标和操作按钮同用 `Color/Text/Secondary`，hover 升 `Color/Text/Primary`（现状已是如此，不用改）；`Icon/Primary` 改绑本地 Theme |
| I4 | 消息旁的 ghost 图标按钮在库里有三种尺寸：Ledger 24 / radius `radius-md`(8)、`_Message Action Item` 24 / radius 6、`❖ Icon Button`（`23:11978`）32 / Shape 轴 | `6220:20441`、上一轮审计记录的 Message Actions、`23:11978` 的 28 个变体 | 同一个角色三套取值，且库内那个最大 | P2 | 随 ⑯ 一起定：给 `❖ Icon Button` 加 24 尺寸之后，Ledger 和 Message Actions 都收敛到它 |

### 3.4 变量绑定与版式（P1 / P2）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| T1 | 大量 remote 变量混进来，不跟随本文件 Theme 的 Oreo / Dark Oreo 模式：`text/xs/font-size`、`text/xs/line-height`、`12pt/regular`、`line height/12`、`line height/14`、`Body/Medium`、`radius-md`、`radius-full`、`fill/Nav-Hover`、`fill/Gray`、`bg/body`、`border/Divider`、`border/Default`、`border-width/w-100`、`Icon/Primary`、`Status/Error`、`Status/Error-bg`、`text-sm`、`font/family/font-sans`(**Geist**)、`font/line-height/leading-5`、`font/weight/font-normal`、`text-sm/leading-normal/normal` | `get_variable_defs` on `6227:22991` 与 `6220:20440` | 切 Dark Oreo 时这些节点不动；Ledger 会和库里其它组件对不上 | **P1** | 全部改绑本文件 Theme。已确认本库 Theme **变量**集合里有现成的：`Color/Status/Error`、`Color/Status/Error Subtle`、`Color/Status/Success`、`Color/Status/Warning`、`Color/Interaction/Hover`、`Color/Interaction/Press`、`Color/Border/Focus`、`Radius/Capsule`、`Radius/Container`、`Radius/Control`。两点注意：① `Label/Small` / `Body/Large` **不是变量而是已发布的文字样式**（`styles/text/Label/Small`），那是「挂样式」不是「绑变量」，返工成本不同；② `Color/Status/Progress` 虽然存在，但 Ledger **不用**（决策点 ⑩ 走 (c)，进行中靠图标 + 动效，见 4.2.2） |
| T2 | 字体四套并存：Ledger 正文 **Inter**（`12pt/regular` / `Body/Medium`），库是 **Mona Sans**（`Label/Small` / `Body/Large`），一处 **Geist**（`text-sm/leading-normal/normal`），Event detail 的代码块是 **Roboto Mono** 12/18 写死（`6220:20647`、`6220:20651`） | 同上；`❖ Message` 用 `Body/Large` Mona Sans | 同一个库里四种字体 | **P1** | 12px 挂 `Label/Small`，14px 挂 `Body/Large`；代码块挂库里的 `Code/*` 样式；Geist 那条查清来源后移除 |
| T3 | 裸值：chip 的 radius 999、gap 3、pl 2 / pr 3 / py 2；Event Trigger 的 gap 4 / px 10 / py 4（Human takeover 的 pl 6）；Transcript bubble 的 radius 18 / padding 12 / 8；Event detail Body 的 16 / 24；`took over from` 那层文字的 12px / 16 行高完全没绑 | `get_design_context` 输出里这些值是字面量而非 `var(...)` | 调间距刻度时 Ledger 不跟 | P1 | 间距改绑 `Space/*`（实测刻度：x1=2、x2=4、x3=6、x4=8、x5=10、x6=12、x8=16）—— Event Trigger 的 px 10 → `Space/x5`、py 4 / gap 4 → `Space/x2`、Human takeover 的 pl 6 → `Space/x3`、chip 的 pl 2 → `Space/x1`；chip 的 gap 3 和 pr 3 不在刻度上，归到 `Space/x2`(4)。pill 圆角绑**已经存在**的 `Radius/Capsule`（实测 = **999**）；本库 Theme 的 radius 变量共 7 个（Capsule / Container / Card Large / Card Medium / Card Small / Control / Control Tiny），上一版误以为只有三个、还提议新增 `Radius/Pill`，是错的 |
| T7 | **同名不同值：Ledger 的 `Color/Text/Tertiary` 是 #8a8a8a，而本库 Theme 的是 #838383。** 行内 Meta、行内图标、卡片标题的 audio-lines 全绑在这个 #8a8a8a 上 | `get_variable_defs` on `6220:20440` / `6227:22991` / `6220:20630` 一律返回 `"Color/Text/Tertiary":"#8a8a8a"`；同一方法 on `4901:7662`（❖ Follow-up 说明页）返回 `"Color/Text/Tertiary":"#838383"`。其余同名 token（Text/Primary #000、Text/Secondary #646464、Bg/Subtle #0000000d、Border/Subtle #00000017、Bg/Elevated #f9f9f9）两边一致 | 如果这是两个不同的变量，那 T1 里「一半绑本地 Theme」的结论对 Tertiary 这一档不成立 —— 而 Ledger 最常用的就是 Tertiary（Meta + 所有行内图标） | **P1** | 在 Figma 里选中任一 Meta 文本，看右栏这个变量属于哪个集合。是 remote 副本就改绑本地 Theme 的 `Color/Text/Tertiary` |
| T4 | 语义错位：`Ledger/Transcript bubble` 的 Agent 气泡底色绑的是 **`Color/Border/Subtle`**（描边 token 当面色用） | `6220:20449` 填充 `var(--color/border/subtle, rgba(0,0,0,0.09))` | 调描边色会连带改气泡底 | P1 | 随 V9 一起消失；若保留则改绑 `Color/Bg/Subtle` |
| T5 | Auto Layout 断点：Event 行固定宽 581；Voice chat Expanded / Recording 固定高 272 且 Transcript 固定高 232，第 5 条气泡被裁一半；所有 pill 的 Trigger 开了 `overflow: clip` | `6220:20468`、`6220:20508`、`6220:20481`；截图 2.4 | 长文案会被切；组件无法随容器宽度走 | **P1** | 行宽改 Fill container；卡片高度改 Hug + 内部滚动区用 min/max height；Scroll fade 保留但不要靠裁切制造「还有更多」的假象 |
| T6 | Figma 侧用 Inter 12 / 行高 16 的组合，但同页的 `❖ Message` 已经是 Mona Sans —— 两种字体在同一张截图里并排出现 | 截图 2.6「Row/Agent transfer」：ledger 行 Inter，气泡正文另一套 | 说明页自己就在展示不一致 | P1 | 随 T2 一起 |

### 3.5 展示面板（P1 / P2）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| S1 | **气泡全是脱离件**：section 里 17 份 `Free/Prompt` + 17 份 `Free/_Prompt Box` 的手搭拷贝，`❖ Message` 实例 0 个 | 实例/frame 统计见 2.6；`6227:23032` 子树里是 `Frame 2147238582` / `Vector 82`（气泡尾巴）/ 裸 text | 违背工作流「预览调用真实组件」；Message 一改，这页不跟 | **P1** | 该保留的上下文气泡改成 `❖ Message` 实例；不该保留的整段删掉（见 5.3） |
| S2 | 266 个 frame 里 121 个叫 `Frame 2147xxxxxxx`（45%），Footer 文案层 7 个全叫 `Footer Title`，`Top Section` 的 mockup 容器叫 `Free/Prompt` | `6227:23477` 下 `6227:23479`–`6227:23485`；`6227:23014` | 违背「语义分组」；代码映射时只能猜 | P1 | 按角色重命名（Row / Trigger / Label / Meta / Masters…），模板残留层删掉 |
| S3 | Footer 区放的是**实例清单**（13 个 Event + 3 个 Participant event + 2 个 Event detail + 5 个 Voice chat + 2 个 bubble + 2 个 icon button），模板里 Footer 区应该放**母版集本体** | `6227:23486` 全是 `<instance>`；对照 `5616:9280`/`5616:9283` 放的是 `<frame>` 包着 `<symbol>` | 这块和 2.2–2.5 的母版集内容完全重复，又没有母版集的编辑价值；bubble 和 icon button 出现在这里就是你看到的「气泡混进展示面板」 | **P1** | 整块换成母版集本体（随 D4 一起搬），实例清单删掉 |
| S4 | 隐藏的模板残留实例：17 个 hidden `Chips`、14 个 hidden `lucide/bot` | 实例统计见 2.6 | 文件体积与搜索噪音 | P2 | 删掉 |
| S5 | section 命名与模板／同类页都不一致：这页用 `Row/xxx 中文`、`Example/xxx`，Message Actions 用语义名（`Visibility` / `Feedback` / `Read aloud`）+ `Example / xxx`（斜杠两侧有空格），模板用 `Sections` / `Progress Container` / `Add-ons Container` | `6227:23027` 等 vs `5616:9199` 等 vs `5222:7667` 等 | 三套命名 | P2 | 跟 Message Actions 对齐；中英混排标题要不要留是你定（见 6） |
| S6 | 说明页第一节「Timestamp 时间戳」讲的组件（`Collapsed run`）不在这页的母版清单里；反过来 `Transcript bubble` / `Icon button` 在清单里却没有任何一节讲它们 | 2.6 统计 | 文档和组件对不上 | P1 | 随 D3 / V9 / V10 的归属决定一起重排（见 5.2） |
| S7 | 头像 fixture 不统一：`Row/Agent transfer` 第一个示例用渐变色块头像（Ava / Marc），同一页其它地方用真人照片（Ava / Linh / Sarah / Jessica） | 截图 2.6 对比；`6227:23088` vs `6227:23128` | 同一页两套人物 | P2 | 统一一套固定 fixture 人物与头像风格 |
| S8 | `Example/Expanded`、`Example/Empty` 等示例沿用了母版的固定高，气泡被裁的状态直接展示给审阅者 | 截图 2.4 / 2.6 | 把 bug 当特性展示 | P1 | 随 T5 修好后重截 |

---

## 4. 方案 A：Ledger 的变体结构

### 4.0 先把两件事分开

这一节里有两个独立的改动，之前写成了一件事，是错的：

- **（a）补组件属性** —— 无争议。Figma 的组件属性定义在母版集层面、对所有变体生效，切变体时文本与实例替换的覆写会保留。所以「加属性」和「留变体轴」**完全可以并存**，不存在二选一。现状的真问题是 V3：7 个母版集里 5 个一个属性都没有。这件事不管变体轴怎么定都要做。
- **（b）收敛变体轴** —— 这才是取舍。把 Type 收成 Tone 能省变体、能让一条行通吃新事件类型，但要付两笔代价：Assets 面板里的具名选项消失（退化成去说明页找预设复制，比变体下拉和搜索弱）、Code Connect 失去语义维度（设计稿里不再有 `type`，而代码侧同角色 peer `activity-label` / `tool-call` 都是语义组件，`<LedgerRow type="tool-call">` 无处可映射，图标与文案的对应关系要在代码里另维护一份）。

**（b）已经定了：保留 `Type` 轴（A1），见 4.2。** 权衡过程留档在 4.2.1。

### 4.1 `_Ledger Participant Chip`（私有原子，由 `Ledger/Participant chip` 改）

**已定：chip 可点，但不是筛选器，点击落点不由这个组件负责**（2026-11-29，决策点 ① 关闭）。组件只表达「这里可点」这个可供性，点下去发生什么由使用方定义。

| 项 | 现状 | 定稿 |
| --- | --- | --- |
| 变体轴 | `Count: 1 / Group` | `Count: 1 / Group` × `State: Default / Hover / Press` |
| 变体数 | 2 | **6** |
| 属性 | 无 | `Name`（文本）、`Avatar`（实例替换）、`Show avatar`（布尔） |
| Default 填充 | `Color/Bg/Subtle` | **无填充** |
| Hover 填充 | — | `Color/Bg/Subtle`（把今天的样子挪成 hover 的样子） |
| Press 填充 | — | `Color/Interaction/Press` |
| radius | 999 裸值 | 绑已有的 `Radius/Capsule` |
| gap / padding | 3 / 2 / 3 / 2 裸值 | `Space/x2`(4) / `Space/x1`(2)，**三态盒模型完全一致** |

- **不做 `Selected`。** 不筛选就没有持续选中态；加了就是替使用方发明状态。
- **不在这里做 `Focus`。** 全库都还没有 Focus 变体，归库级决策点 ⑬。
- **Default 无底色时，pill 的内边距仍然占位**（左 2 + 右 3），行内会比纯文本多约 5px 呼吸。这是故意的：三态盒模型不变，hover / press 才不会把整行文字推开。位移比那 5px 更伤。
- **`Count=Group` 现在没有可替换的目标**：本库自己的 Avatar stack 还没有母版集（D6）。

**写进组件描述的交互契约**：可点；点击行为由使用方定义；**不承载选中态**；不是筛选器。

#### 4.1.1 嵌套点击区：chip 在可点的行里，两层 hover 怎么分

chip 可点之后，`Ledger Participant Row` 和 `Ledger Row`（Human takeover 那类）自己也有 `State=Hover`（pill 底 + chevron，点行展开详情卡），于是出现一个可点元素套在另一个可点元素里。两种分法都能成立，必须选一种，否则做出来会打架。

**定：行保持高亮，chip 再叠一层（不是行让位）。** 鼠标移到 chip 上时，行的 hover 底和 chevron 都**不撤**，chip 在它上面再上一层自己的底。

四个理由：

1. **让位会闪。** 行里常有两个 chip（`Ava → Linh`、`Linh took over from Ava`），鼠标从左扫到右会让行底灭—亮—灭—亮两轮。
2. **行在 chip 之间的空隙里仍然可点**，affordance 不该在指针还在行内时消失 —— chevron 撤掉等于说「现在点不开了」，那是假的。
3. **叠加后的层级是清楚的**：行 hover 是 `Color/Interaction/Hover`（2%），chip hover 是 `Color/Bg/Subtle`（5%），叠起来约 7%，chip 明显更「热」，读得出谁是当前落点。
4. 这也是嵌套可点元素在别处的通常行为（可悬停列表行里的链接）。

**Figma 侧怎么落**：不要为这个组合新开行变体。Figma 里嵌套实例的变体可以从外部覆写，所以行的 `State=Hover` 变体里把 chip 实例留在 `Default` 即可，「行 hover + chip hover」这个组合由覆写嵌套 chip 得到。说明页在 Participants 一节摆一个这样的示例就够了。

**两个组件的描述都要写这一条**：`_Ledger Participant Chip` 写「在可点的行内使用时，行的 hover 不撤，chip 叠加自己的 hover」；`Ledger Participant Row` / `Ledger Row` 写「内含可点 chip 时，行 hover 保持，由 chip 表达更具体的落点」。

### 4.2 `Ledger Row`（公开件，由 `Ledger/Event` 改）

**已定：走 A1 —— 保留 `Type` 语义轴**（2026-11-29，决策点 ③ 关闭）。A2 的内容见 4.2.1，留作记录。

| 项 | 值 |
| --- | --- |
| 变体轴 | `Type` ×12 × `State: Default / Hover / Disabled` |
| 变体数 | **36** |
| 属性（与变体轴并存） | `Icon`（实例替换 → `Oreo Icon/*`）、`Show icon`（布尔）、`Label`（文本）、`Meta`（文本）、`Show meta`（布尔）、`Show chevron`（布尔） |
| 宽度 | 固定 581 → Fill container |

`Type` 的 12 个取值：原 13 个里 `Human takeover` 挪去 `Ledger Participant Row`（4.4）、`Hidden events` 挪去 `Ledger Disclosure`（4.3），剩 11 个；再加一个 `Voice chat`（4.6 把语音行形态降级成 `Ledger Row` 的取值）。

**这里要说清楚一件事**：图标、Label、Meta 都做成属性之后，`Type` 轴实际上只决定两样东西 —— 这个事件的**默认值预设**（默认图标 / 默认文案）和**Tone 配色**。所以 7 个 Neutral 的 Type 渲染出来长得一样。它们不是浪费：那正是 A1 要买的东西 —— Assets 面板里 12 个具名入口、以及 Code Connect 能映射的 `type` 维度。如果觉得这笔不值，那就是该选 A2。

**Tone 在 A1 里不是独立轴，它焊死在每个 Type 上**（四档结果语义）：

| Tone | 哪些 Type | 施加范围 |
| --- | --- | --- |
| Neutral | Tool call、Node transition、Transfer、Keypad、Knowledge base、Call ended、Voice chat | icon `Color/Text/Tertiary`，label `Color/Text/Secondary` |
| Success | Compliance passed | icon `Color/Status/Success` |
| Warning | Calling hours、Model fallback | icon `Color/Status/Warning` |
| Error | Tool failed、Compliance blocked | icon `Color/Status/Error` **+ label 同色** |

四个 token 在本库 Theme（Pro）里都已存在（已核）。**施加范围统一成「只染图标」，Error 是唯一例外** —— 失败事件要在扫读一长串流水时跳出来，这是有意为之，写进组件描述。现状的问题是 Warning 这一档根本没做出来、Success 也没有，而 Error 现在绑的是 remote 的 `Status/Error`。

> 上一版这张表里还有第五档 `Progress`。拿掉了 —— Progress 是**生命周期**，另外四档是**结果**，不是一个维度，混在一个 Tone 概念里是上一版的错。进行中怎么表达见 4.2.2。
>
> ⚠️ **`Color/Status/Progress` / `Progress Subtle` 在 Ledger 里不使用。** 这两个 token 在本库 Theme 里确实存在，但按决策点 ⑩ 的 (c)，进行中靠 loader 图标 + shimmer 表达，不靠颜色。看到 Theme 里有就想加回来的话，先回去读 4.2.2。

#### 4.2.1 A2（收敛成 Tone）—— 考虑过，没选

做法是把 12 个 Type 收成 `Tone` ×4 × `State` ×3 = 12 个变体（全套 31），具体事件靠说明页的预设清单。留这段是为了以后回看时不用重新推一遍：

| | A1（已选） | A2 |
| --- | --- | --- |
| 变体数 | 36 | 12 |
| Assets 可发现性 | 12 个具名选项都在 | 只有 Tone，具体事件要去说明页找预设复制 |
| Code Connect | `type` 可直接映射到代码的语义组件（`activity-label` / `tool-call` 都是语义组件） | 语义维度丢失，图标与文案的对应关系要在代码里另维护一份 |
| 加一种新事件 | 要加 3 个变体 | 不用改母版 |
| 适合 | 事件种类基本稳定、要和代码语义对齐 | 事件种类会长期增长、以配置驱动 |

没选 A2 的理由：这套流水的事件种类是业务语义不是样式变体，而且代码侧同角色组件都是语义组件（§7），保留 `Type` 才接得上。另外「不折变体就加不了属性」这个说法本身不成立 —— Figma 的组件属性定义在母版集层面、与变体轴并存。

#### 4.2.2 「进行中 → 完成」怎么表达

**已定：走 (c) —— Tone 不动，用图标 + 动效表达**（2026-11-29，决策点 ⑩ 关闭）。

A1 把 Tone 焊死在 Type 上，意味着同一条 `Tool call` 没法既是「正在跑」又是「跑完了」，而 ledger 是实时流水，这个切换是它的本职。定下来的做法：

| | 进行中 | 完成 |
| --- | --- | --- |
| Icon（实例替换） | `Oreo Icon/loader-circle` | 该 Type 的默认图标（Tool call → `Oreo Icon/wrench`） |
| `Show meta` | **关**（还没有耗时可报） | 开（`· 1.2s`） |
| Label | 进行中措辞（`Calling check_availability`），**走 shimmer** | 完成摘要（`Called check_availability`） |
| Tone | Neutral，不变 | Neutral，不变 |
| 变体数 | 不增加 —— 两端都是同一个 `Type=Tool call, State=Default` | |

**所以 `Ledger Row` 停在 12×3 = 36，全套 55。**

三条理由（定稿时的依据，别再重推一遍）：

1. **代码侧已经是这么做的。** `src/components/activity-label/activity-label.tsx` 的 `ShimmerText`（进行中的微光扫描）和 `SwapLabel`（两个标签交错让位 + 容器宽度动画，刻意不做原地交叉淡出，因为「Thinking → Thought for 6s」这类相近文案淡出来像闪烁）就是这套切换，Tool Call 和 Reasoning 已经共用。Figma 画静态两端、切换交给代码，两边刚好对得上；(a)(b) 都会让 Figma 多出代码里并不存在的变体。
2. **只有少数 Type 有运行态**（Tool call、Knowledge base，也许还有 Compliance check），为它们在全局加一个轴不划算。
3. **进行中本来就不该抢色。** 一长串流水里跳色的应该是失败，不是「正在跑」。

**兜底（这是方案成立的前提之一，不是可选项）**：如果实测发现 loader 图标 + shimmer 不够明显，**只给那两三个真有运行态的 Type 补 running 变体**（即局部用 (a)），**不要回头加全局 `Lifecycle` 轴**。局部加三个 Type 是 +9 个变体，加全局轴是 +36 个。

**要写进组件描述的**：`Ledger Row` 的描述里注明「进行中与完成是同一个变体的两种属性取值，切换由代码负责（见 `activity-label` 的 `ShimmerText` / `SwapLabel`），Figma 只给静态两端」。写出处是为了让后来的人知道 Figma 这边少画变体是有依据的，不是省事。

##### (a)(b) 两条没选的路（留档）

| 路线 | 做法 | 变体数（Ledger Row / 全套） | 为什么没选 |
| --- | --- | --- | --- |
| （a）加 Type | 拆出 `Tool call · running` 这类取值 | 13×3 = 39 / 58 | 有运行态的 Type 都要拆一遍，Type 轴会越来越长；而且代码里并没有这两个独立组件 |
| （b）加生命周期轴 | `Type` × `Lifecycle: Running / Done` × `State` | 12×2×3 = 72 / 91 | 过头：12 个 Type 里只有两三个真有运行态，其余全是空变体 |
| **（c）已选** | 图标 + 动效 | 12×3 = **36 / 55** | — |

### 4.3 `Ledger Divider` + `Ledger Disclosure`（由 `Collapsed run` + `Event/Hidden events` 拆合）

原先打算合成一个 `Ledger Collapsed`，但那会把一个**不可点的分隔标记**和两个**可点的展开控件**塞进同一个轴，还顺手给时间戳配了个它不该有的 hover。拆成两个：

| 组件 | 变体 | 属性 | 说明 |
| --- | --- | --- | --- |
| `Ledger Divider` | 无轴（1 个） | `Label`（文本）、`Show rules`（布尔，两侧横线） | 「Sun, Nov 15 5:51:12 PM」。不可点，没有任何状态 |
| `Ledger Disclosure` | `Kind: Run / System events` × `State: Default / Hover` | `Label`（文本）、`Count`（文本） | 「View 12 more messages」「Show 4 system events」。可点，带 chevron |

前提是决策点 ②：`Collapsed run` 的母版不在本文件任何页面上（D3，和 D1 同因），归属没定之前这一节是悬空的。

### 4.4 `Ledger Participant Row`（由 `Ledger/Participant event` + `Event/Human takeover` 合并）

| 项 | 现状 | 建议 |
| --- | --- | --- |
| 变体轴 | `Type: Joined / Group joined / Handoff` | `Layout: Single / Handoff` × `State: Default / Hover` |
| 变体数 | 3 | **4** |
| 属性 | 无 | `Participant` / `Participant 2`（实例替换 → chip）、`Label`（文本，承载「joined the conversation」/「took over from」）、`Meta`（文本）、`Show meta`（布尔） |

轴只留**结构差异**：Single 是一个 chip，Handoff 是两个 chip 夹一个连接符。Joined / Left 只差文案 → 走 `Label` 属性；Group 只差 chip 的 `Count` → 走嵌套实例属性。这和 4.2 对 Event 用的是同一把尺子。

### 4.5 `Ledger Card`（公开件，由 Voice chat 卡片 + Event detail 合并）

原先打算做 `_Ledger Card Header` → `Ledger Card`（纯透传）→ `Voice Chat Card` / `Event Detail` 三层。砍掉中间层：Figma 里嵌套实例的变体不会自动透传，父变体要逐个指定子实例变体，三层意味着 Tone 要接三次线。

| 项 | 建议 |
| --- | --- |
| 组件 | `Ledger Card`（公开，一个） |
| 变体轴 | `Tone: Neutral / Error`（Error 给 Compliance blocked 的粉底头） |
| 变体数 | 2 |
| 属性 | `Icon`（实例替换）、`Title`（文本）、`Meta`（文本）、`Show more` / `Show rate` / `Show copy` / `Show close`（四个布尔）、`Body`（**slot**） |

库里已有成熟的 slot 范式（`❖ Message` 的 `Blocks`、`❖ Menu` 的 `Slot`）。转写、工具调用的 Arguments/Result、合规的 key-value 四行，全部是 slot 内容，不是变体。

### 4.6 Voice chat 和 Event detail 降级为预设

- **行形态**（Collapsed / Live）：结构上就是 `Ledger Row` + audio-lines 图标 + chevron，没有任何结构差异。Collapsed 和 Live 只差文案（「Voice chat · 00:15」vs「Voice chat in progress · 00:42」）。**不开母版**，做成说明页上 `Ledger Row` 的两个预设；hover 用 Row 自己的 `State=Hover`。这样也顺带修掉 V7（内容态和交互态混轴）。
- **卡片形态**：`Ledger Card` + body slot 填转写。Expanded / Empty / Recording 三者的差别全在 body 里（五条气泡 / 一行「Nothing was said」/ 五条气泡 + 播放条），同样是预设不是变体。
- **Event detail**：`Ledger Card`（`Tone=Error` 给 Compliance blocked）+ body slot 填 Arguments/Result 或 key-value 四行。

**Recording 必须真的做出播放条**（播放键 / 进度条 / 时间 / 复制转写），否则这个预设就删掉 —— 现在它和 Expanded 逐层一致（2.4）。决策点 ④。

### 4.7 删掉两个和库内重复的件

**已定：删 `Ledger/Transcript bubble` 和 `Ledger/Icon button`，改用库内的 `❖ Message` 和 `❖ Icon Button`**（2026-11-29，决策点 ⑦ 关闭）。

| 删 | 换成 | 换法 |
| --- | --- | --- |
| `Ledger/Transcript bubble`（`6220:20446`） | `❖ Message` / `_Message Bubble`（`5851:6408`） | `Bubble=True`、`Emphasis=True/False`、不显示头像与名字，**用默认尺寸**（决策点 ⑤） |
| `Ledger/Icon button`（`6220:20441`） | **不换成 `❖ Icon Button`** —— 按决策点 ⑯，直接用 `Oreo Icon/*`，壳的归属见 ⑰ | 见 4.7.1 |

**这是写入阶段（write pass）的动作，不是现在就动手。** 少了下面任何一条前置条件都不许真删：

**前置条件 1 —— 先查本文件之外的引用。** 本次没能核查这两个母版在别处有没有实例（MCP 查不到跨文件引用），而 D1 已经证明这个库的边界不干净（有来自未订阅库的粘贴件进来，反过来也可能有别的文件引用了这里的件）。写入阶段开始前要先确认引用范围：
- 在 Figma 里对两个母版右键 → 看使用情况 / 在 Assets 面板查实例数；
- 有外部引用的，**先把那些实例替换成库内件，再删母版**，不要先删再补。

~~**前置条件 2 —— `❖ Icon Button` 得先具备 24 尺寸。**~~ **作废**（决策点 ⑯ 已定：不动 `❖ Icon Button`）。保留一句核实结果供以后参考：那个集是 `23:11978`，轴为 `Type: Primary / Secondary / Ghost` × `Shape` × `Status` × `Disabled` × `is Floating`，28 个变体全是 32×32，有 Ghost、没有 Size 轴 —— 所以它本来就不是 Ledger 这个 24 场景的落点。

删 `Ledger/Icon button` 现在只卡前置条件 1。

**转写气泡直接用 `❖ Message` 的默认取值，不给 `_Message Bubble` 加 `Size: Compact`**（2026-11-29，决策点 ⑤ 关闭）。

上一版提过「24 圆角 / 16-10 内距在紧凑转写里太松，给 Message 加一档 Compact」。**这条是方向搞反了，撤回**：

- **没有需求。** radius 18 / padding 12-8 这组数字唯一的出处就是 `Ledger/Transcript bubble` 自己，而我们已经判定它是 `❖ Message` 的第二份实现（裸值、Inter 字体、底色还错绑到 `Color/Border/Subtle`，见 V9 / T4）。从一个判定为错误的件上反推出一条「紧凑尺寸需求」，再据此去改共享组件，是把毛病当规格。
- **事实上也不挤。** 卡片宽 **581**（`6220:20451` 六个变体都是 581，Transcript 行宽 549），在这个宽度上 Message 的 radius 24 / padding 16-10 完全舒展。（581 是当前的固定宽度，T5 要把它改成 Fill container；改完只会更宽不会更窄，结论不受影响。）
- **字号不变。** 转写现在是 14px，`Body/Large` 也是 14 —— 换过去只变字体家族（Inter → Mona Sans）和盒子，不变字号。

> **原则：被判定为错误的件，它的具体数值就不再有规格效力。**
> 一个件被判成「重复实现 / 裸值 / 绑错 token」之后，就不能再拿它量出来的数字去反推需求、或者去改别的组件。要么拿出独立于它的依据（真实内容宽度、可读性、同角色组件的既有取值），要么就用标准件的默认值。
>
> **这条不适用于「把现有裸值绑到最近的 token」**（T3 做的就是这个）—— 那是在保持现状观感的前提下把数值接进刻度，不是拿它当规格去推别的东西。两者的区别在于：前者只影响这个件自己，后者会外溢到共享组件或别的决策。


#### 4.7.1 图标不包按钮壳：照 ❖ Menu 的做法

**已定：不加 24 尺寸、不碰 `❖ Icon Button`，直接用 `Oreo Icon/*`**（2026-11-29，决策点 ⑯ 关闭）。参照 `❖ Menu` 的做法。

Menu 的结构（在 Message Actions 的评价菜单实例里读到）：`Menu Item` 的图标位是一个名叫 `Icon Slot` 的 **slot**，里面直接放 `Oreo Icon/*` 实例（如 `Oreo Icon/thumbs-up`），**没有任何按钮壳**；hover 反馈由 `Menu Item` 这一行自己给。

| 用在哪 | 怎么做 | 壳 |
| --- | --- | --- |
| **流水行内的图标**（Event / Participant row 的 leading icon） | `Oreo Icon/*` 实例，16×16，走 `Icon` 实例替换属性 | **不要壳**。hover 由 `Ledger Row` 这一行给（4.1.1 已经定了行级 hover 怎么叠） |
| **卡片头部的 ··· / 👍 / 👎 / ✕** | 图标一律 `Oreo Icon/*`，16×16 | **需要壳** —— 见下 |

**为什么头部那四个不一样**：Menu Item 是**整行一个点击目标**，图标只是装饰；而卡片头部那四个是**四个并排的独立点击目标**，各自要有自己的 hover / press 命中区。Menu 没有这个形态，所以不能照抄。壳用什么，是决策点 ⑰。

##### 决策点 ⑰ 的推荐：复用 `_Message Action Item`

库里最近的先例是 `_Message Action Item`（`5565:6577`）。实测它的规格：

- **24×24，padding 绑 `Space/x2`(4)，radius 6（裸值，没绑变量），图标 16×16。**
- 轴：`Status: Default / Hover / Press / Disabled` × `Overlay: None / Tooltip / Menu`，12 个变体。
- **默认图标已经是 `Oreo Icon/copy`（`5318:515`）** —— 它本来就在 Oreo Icon 上，不用迁。
- `Icon` 是实例替换属性；Menu 那档另有一个 `Rate icon` 替换槽。
- 它自己的组件描述里写着：「Overlay declares what the action reveals on hover: Tooltip for labelled actions, Menu for rate, **None when the row supplies its own affordance**」。

**我推荐复用它**，四个理由：

1. **场景就是同一个** —— 「消息旁边一排小图标动作」。尺寸也对得上：卡片头部高 **40**（`6220:20469` / `6220:20654`），上下各留 8 的话控件高就是 24，和 `_Message Action Item` 一致。（这里特意用头部高度而不是 `Ledger/Icon button` 的 24 来论证 —— 那个件正在被删，按 4.7 的原则它的数值不作数；它的 24 只能算旁证。）
2. **状态已经齐了**（Default / Hover / Press / Disabled），Ledger 不用重做一遍。
3. **Overlay 轴正好对得上 Ledger 的需求**：`···` 要开菜单（Overlay=Menu）、👍/👎/✕ 要 tooltip 或什么都不要（Tooltip / None）。
4. **不复用就是第四份实现**。这个库里「小图标动作」已经有三份了（`Ledger/Icon button` 24/r8、`_Message Action Item` 24/r6、`❖ Icon Button` 32），审计的 V10 / I4 就是在说这件事。再加一个只会更糟。

**但这件事要你拍板，因为它改的是归属，不是 Ledger 自己的事**：`_Message Action Item` 现在是 `Message Actions` 的**私有原子**（`_` 前缀）。Ledger 直接拿来用，它就变成两个组件共用的件了。三种处理：

| | 做法 | 代价 |
| --- | --- | --- |
| **A（推荐）** | 升为公开件 `Icon Action`，Message Actions 和 Ledger 都消费它 | 归属从 Message Actions 挪到库级；以后改它要考虑两个消费方。描述和文档位置要跟着搬 |
| B | 保留 `_` 前缀但承认它是共享原子，两处都用 | 命名和实际不符（`_` 在这个库里表示私有），以后看文件的人会误以为只有 Message Actions 在用 |
| C | Ledger 自己定义一个同规格的小图标动作原子 | 第四份实现，而且两份会慢慢走偏 |

另外不管选哪个，有一条要顺手修：**`_Message Action Item` 的 radius 6 是裸值**，没绑变量。Theme 里有 `Radius/Control Tiny`，落地时核一下它是不是 6。

### 4.8 图标映射与尺寸

17 个要换的图标（**名字已逐个在 `5223:17343` 的 2055 个 `Oreo Icon/*` 母版里核对过**）：

| 现在 | 换成 | 用在 |
| --- | --- | --- |
| `Icon / Wrench` | `Oreo Icon/wrench` | Tool call |
| `Icon / TriangleAlert` | **`Oreo Icon/triangle-exclamation-point`** | Tool failed |
| `Icon / GitBranch` | `Oreo Icon/git-branch` | Node transition |
| `Icon / ArrowRightLeft` | `Oreo Icon/arrow-right-left` | Transfer（你点名的那条 ⇄） |
| `Icon / Grid3x3` | `Oreo Icon/grid-3x3` | Keypad |
| `Icon / ShieldCheck` | `Oreo Icon/shield-check` | Compliance passed |
| `Icon / ShieldX` | `Oreo Icon/shield-x` | Compliance blocked |
| `Icon / Clock` | `Oreo Icon/clock` | Calling hours |
| `Icon / Cpu` | `Oreo Icon/cpu` | Model fallback |
| `Icon / BookOpen` | `Oreo Icon/book-open` | Knowledge base |
| `Icon / PhoneOff` | `Oreo Icon/phone-off` | Call ended |
| `Icon / EllipsisHorizontal` | `Oreo Icon/ellipsis` | 卡片头部 ··· |
| `Icon / ThumbsUp` | `Oreo Icon/thumbs-up` | 卡片头部 👍（Message Actions 已在用） |
| `Icon / ThumbsDown` | `Oreo Icon/thumbs-down` | 卡片头部 👎（同上） |
| `Icon / Copy` | `Oreo Icon/copy` | Tool call 详情卡头部的复制 |
| `Icon / X` | `Oreo Icon/x` | 卡片头部 ✕ |
| `Icon / ChevronDown` | `Oreo Icon/chevron-down` | 展开指示（集里另有 `chevron-down_small`，按光学需要二选一） |

注意 lucide 原版的 `triangle-alert` 在这套集里叫 `triangle-exclamation-point`，照着原名搜会搜不到。

**壳：流水行内的图标不包任何按钮壳**（4.7.1），直接是 `Oreo Icon/*` 实例，hover 由 `Ledger Row` 这一行给。

**尺寸：全部用 16，不要再降到 14。** 理由是 Oreo Icon 的画法是 48 框 / stroke 3（`5243:414`），只有 16 和 32 能落在整数上 —— 16 → 笔画 1.0px、方形主体 12px；14 → 0.875px、主体 10.5px，全是半像素。而且「降到 14 和现有 chevron 对齐」这个理由站不住：那个 14px chevron 正是要被删掉的旧集里的。

| 位置 | 现状 | 建议 |
| --- | --- | --- |
| 流水行内图标 | 16 | **16** |
| 卡片标题里的 audio-lines | 16 | **16**（原先四条规则漏了这一处） |
| 方向连接符（→） | 12 | **16**（盒子统一；视觉重量交给 lucide 2.0 的画法规则，不要手工补偿） |
| 展开 chevron | 14 | **16**（嫌大就换 `Oreo Icon/chevron-down_small`，已确认存在，盒子仍是 16） |
| 卡片头部按钮内图标 | 16（按钮 24） | 16（按钮 24） |

换集本身已经把笔画从 1.333 降到 1.0（−25%），「太抢眼」的主因到这里就解决了。如果实测还偏重，**先调色不要再调盒子**。

**颜色：**

| 位置 | 现状 | 建议 |
| --- | --- | --- |
| 行内图标 | `Color/Text/Tertiary` #8a8a8a | 不变 |
| 行内图标（有 Tone 的） | remote `Status/Error` | 本地 `Color/Status/*`（见 4.2） |
| 头部图标动作 默认（⑰ 的壳里） | `Color/Text/Secondary` #646464 | **不变** |
| 头部图标动作 hover | `Color/Text/Primary` #000 | **不变** |
| 卡片标题里的 audio-lines | `Color/Text/Tertiary` #8a8a8a | **改 `Color/Text/Secondary`**，和同一行的按钮齐平 |
| 头部图标动作 hover 底 | remote `fill/Nav-Hover` | `Color/Interaction/Hover`（若选 ⑰ 的 A/B，直接继承 `_Message Action Item` 的取值） |

颜色这块只需要动一处。上一版写「头部图标是纯黑，默认降到 Tertiary」是错的 —— 逐变体读过之后，默认态本来就是 Secondary、hover 才到 Primary，这个梯度是对的。真正不齐的是**卡片标题行内部**：audio-lines 用 Tertiary，紧挨着的 👍/👎 用 Secondary，标题图标反而比操作按钮浅。另外也不要把头部按钮降到 Tertiary：#8a8a8a 在 `Color/Bg/Subtle` 的卡片头上对比度只有约 3.08:1，刚压着非文本 3:1 的线（Dark Oreo 下未验证），而且会和 Meta 时间戳同色 —— 关闭是不可恢复操作，不该和元数据同重。

### 4.9 状态清单对齐库内基准

基准：`_Message Action Item`（`5565:6577`）是 `Status: Default / Hover / Press / **Disabled**` × `Overlay`；`❖ Chip`（页 `1:14`）是 `Status × Selected × Disabled`。**两个都没有 Focus 变体。**

所以把原先「全线补 Focus」改成：

- **补 Disabled**（对齐基准），行若可选中再补 `Selected`。Contribution Workflow 的检查维度里 selected / disabled 是明写的，Focus 不是单独列的。
- **Focus 不在 Ledger 这一层解决**：`Color/Border/Focus` 这个**变量已经有了**（已核，本库 Theme 集合），缺的是视觉规格（环宽、偏移、圆角跟随）和全库采用 —— 库内 Button / Icon Button / Chip / Message Action Item 都还没有 Focus 变体。这是库级决定，单给 Ledger 做会让它比别人多一档。立成决策点 ⑧。

### 4.10 改完的清单（重算）

| 母版 | 公开 | 变体数 | 来自 |
| --- | --- | --- | --- |
| `Ledger Row` | ✅ | **36**（Type 12 × State 3） | `Ledger/Event`（13，去掉 Human takeover 与 Hidden events）+ Voice chat 行形态 |
| `Ledger Participant Row` | ✅ | 6（Layout 2 × State 3） | `Ledger/Participant event`（3）+ Event/Human takeover |
| `Ledger Disclosure` | ✅ | 4（Kind 2 × State 2） | `Collapsed run` + Event/Hidden events |
| `Ledger Divider` | ✅ | 1（无轴） | `Collapsed run` 的 Timestamp 用法 |
| `Ledger Card` | ✅ | 2（Tone） | Voice chat 卡片 + Event detail 的两份手抄头部 |
| `_Ledger Participant Chip` | 私有 | 6（Count 2 × State 3） | `Ledger/Participant chip`（2） |
| ~~`Ledger/Transcript bubble`~~ | 删 | — | → `❖ Message` |
| ~~`Ledger/Icon button`~~ | 删 | — | → `❖ Icon Button` |
| ~~`Ledger/Voice chat`~~ | 删 | — | → `Ledger Row` 预设 + `Ledger Card` 预设 |
| ~~`Ledger/Event detail`~~ | 删 | — | → `Ledger Card` 预设 |

**口径说明（这个数前两版都算错过，第三版重算）：**

| | 母版集 | 变体总数 |
| --- | --- | --- |
| 现状 | 7 | 30 |
| **A1（已选）** | 6 | **55** |
| A2（未选，见 4.2.1） | 6 | 31 |

55 = Row 36 + Participant Row 6 + Disclosure 4 + Divider 1 + Card 2 + Chip 6。
（决策点 ① 定了 chip 可点之后，chip 从 4 个变体变成 6 个，总数由 53 改为 55。）
（第一版写「30 → 22」，第二版写「A1 56 / A2 32」，都不对：前者凭印象，后者 Row 按 13 个 Type 算，没扣掉挪走的 Human takeover 和 Hidden events、也没算上并进来的 Voice chat。若 4.2.2 的兜底真的用上、局部补三个 running Type，Row 变 39、总数变 58。）

也就是说：**这套方案不是「精简变体」。** A1 是拿变体数换语义完整 + 状态齐全（12 种事件 × 3 态，现在是 13 种 × 1 态）。真正的收益是另外三条，和数字无关：

1. 语义从「只能双击覆写」变成右栏可改的属性（V3）。
2. 删掉 4 个和库内重复 / 可降级为预设的母版（bubble、icon button、voice chat、event detail）。
3. 状态补齐（Hover / Disabled），交互态和内容态不再混轴。

---

## 5. 方案 B：展示面板的组织

### 5.1 哪些是 Ledger 本体，哪些是上下文道具，哪些根本不该在

| 内容 | 判定 | 处置 |
| --- | --- | --- |
| Event / Participant event / Voice chat / Event detail / Collapsed run 的实例 | **本体** | 留，并换成改造后的组件 |
| Participant chip | **本体（私有原子）** | 留，单独开一节讲 Default / Hover |
| `❖ Message` 气泡（真实实例） | **上下文道具** | 只在「在对话流中」一节保留，标注「上下文，非本组件」 |
| 17 份 `Free/_Prompt Box` 脱离气泡 | **不该在** | 删。该保留的那一处改成 `❖ Message` 实例 |
| `Ledger/Transcript bubble` 母版与它的 2 个实例 | **不该在**（和 ❖ Message 重复） | 随 4.7 处理 |
| `Ledger/Icon button` 母版与它的 2 个实例 | **不该在**（和 ❖ Icon Button 重复） | 随 4.7 处理 |
| 17 个 hidden `Chips` + 14 个 hidden `lucide/bot` | **不该在**（Prompt 模板残留） | 删 |
| Top Section 的渐变背景图 `Img` | 上下文道具 | 留（模板就是这么做的），里面的 mockup 换成真实例 |
| Footer 的「Ledger components」实例清单 | **不该在**（和母版集重复） | 删，换成母版集本体 |

一句话：**你看到的那些气泡，没有一个是 `❖ Message` 实例**，全是从 Prompt Box 脱出来的手搭图层（2.6）。所以不是「要不要留气泡」，是「这页现在根本没在用库里的气泡」。

### 5.2 建议的 section 结构

沿用 `❖ Message Actions` 的版式（Header → Floating Chip → Content Container → 若干语义 section → 底部母版区 → Footer 实例），每个示例配 `Status Container`。

| # | Section | 展示什么 | 用到的组件 |
| --- | --- | --- | --- |
| 0 | Top Section（Overview） | 一张 overview 图即可（不要和第 8 节重复讲对话截面） | `Ledger Row` |
| 1 | **Anatomy** · 构成 | 一条行拆开标注：Icon / Label / Meta / Chevron，标出 16 / 12 / Tertiary / Secondary | `Ledger Row` |
| 2 | **Row types** · 事件类型 | 12 个 Type 并排，每个标 Tone。**Tone 四档只在这一节讲一次** | `Ledger Row` |
| 3 | **States** · 状态 | Default / Hover / Disabled（+ Selected 若行可选中）；以及 4.2.2 定下来的「进行中 → 完成」两端 | `Ledger Row` |
| 4 | **Expansion** · 展开 | **新增**：行点开之后详情卡怎么出现 —— 行是否还在、卡片嵌在行里还是独立块、chevron 怎么转、收起后回到哪。这是 ledger 最核心的交互，现在母版和说明页都没定义 | `Ledger Row` + `Ledger Card` |
| 5 | **Participants** · 参与者 | 上半：chip 的 `Count=1 / Group` × `Default / Hover / Press`（**这一节回答你的第 1 点**）；中间：**嵌套点击区示例** —— 行 hover 与 chip hover 同时亮，说明两层怎么叠（4.1.1）；下半：Single / Handoff 两种行 | `_Ledger Participant Chip`、`Ledger Participant Row` |
| 6 | **Grouping** · 分隔与折叠 | Divider（时间戳）与 Disclosure（Run / System events，带 hover） | `Ledger Divider`、`Ledger Disclosure` |
| 7 | **Voice chat** · 语音 | 行预设 Collapsed / Live；卡片预设 Transcript / Empty / Recording | `Ledger Row`、`Ledger Card` |
| 8 | **Detail cards** · 展开详情 | Tool call（Arguments / Result / Webhook）与 Compliance blocked（Tone=Error） | `Ledger Card` |
| 9 | **In the conversation** · 在对话流中 | 唯一一处上下文示例：真实 `❖ Message` 上下各一条，中间夹 ledger；说明最大宽度与相邻 turn 的间距。原「进阶场景」四个 Row 合并到这里，留 2–3 个代表性场景 | `❖ Message` + 全部 Ledger 件 |
| 10 | **Resilience** · 极端情况 | **新增**，对齐 Contribution Workflow 里本次方案没覆盖的四个维度：① 主题（Oreo / Dark Oreo 各一套，T1 定的 P1 就是因为 remote 变量不跟暗色）；② 文字长度（T5 把固定宽改成 Fill container 之后，长 Label / Meta 是换行、截断还是裁掉 —— Trigger 现在开着 `overflow: clip`，这一条 4.2 也没定）；③ 窄屏；④ 减少动态效果（Live 的进行中指示、Recording、audio-lines 都涉及动效） | 全部 |
| 11 | Footer（母版区） | 每个母版一个 `_<组件名>` frame，装母版集本体 | 6 个母版集 |
| 12 | Footer 实例 | 页脚条（模板件） | `Footer` |

原来的 8 个 Row 怎么落到新结构：

| 现在 | 去处 |
| --- | --- |
| `Row/Timestamp 时间戳` | → 6 Grouping |
| `Row/Agent transfer 转接` | → 2 Row types（Transfer）+ 5 Participants（Handoff） |
| `Row/Voice chat 语音对话` | → 7 Voice chat |
| `Row/Agentic chat · multiple voice chats` | → 9 In the conversation |
| `Row/Voice agent call 语音 Agent 通话` | → 9 In the conversation |
| `Row/Agent actions 工具调用` | → 2 Row types + 8 Detail cards |
| `Row/Compliance 合规 (Dialer)` | → 2 Row types（Tone=Error）+ 8 Detail cards |
| `Row/Multi-agent workspace 多 Agent 协作` | → 5 Participants + 9 In the conversation |

「进阶场景」那四个 Row 的价值是展示**组合**，不是展示组件（现在 33 个 Event 实例里大部分是重复展示）。合并进第 9 节用 2–3 个真实场景说清楚 —— 不过这等于替你裁掉了说明页本来要教的内容，所以列成决策点 ⑨。

### 5.3 气泡的具体处置

| 位置 | 现在 | 建议 |
| --- | --- | --- |
| `Example/Timestamp`（`6227:23032`） | 2 份脱离 Prompt Box 气泡 | 并入第 9 节，换成 `❖ Message` 实例 |
| `Example/Agent transfer`（`6227:23088`） | 2 份脱离气泡 | 同上 |
| 其余 13 份脱离气泡 | 散在各 Row | 删掉，这些 Row 只留 ledger 行 |
| Voice chat 卡片里的转写气泡 | `Ledger/Transcript bubble` 实例 | 换成 `❖ Message`（见 4.7） |
| Footer 清单里的 2 个 bubble 实例 | 作为「Ledger 的组件之一」展示 | 随组件处理 |

### 5.4 命名清理

- `Row/xxx` → 语义名（Anatomy / Row types / States / Expansion / Participants / Grouping / Voice chat / Detail cards / In the conversation / Resilience），和 Message Actions 一致。
- `Example/xxx` → `Example / xxx`（斜杠两侧空格）。
- `Input Description Container` → `<Section> Description Container`（现在这个名字是从 Input 页抄来的残留）。
- `Free/Prompt`、`Free/_Prompt Box`、121 个 `Frame 2147xxxxxxx` → 按角色重命名或删除。
- Footer 的 7 个 `Footer Title` → 按母版名命名。

---

## 6. 需要你拍板的事项

> 当前状态一览见文首的**决策台账**。已定的条目保留在原位并划掉，这样正文里的引用还能对上。编号用 ①–⑯ 写死（不用 Markdown 自动序号，免得插入新条目时整列跟着移位）。

### 会改变做法的（必须先定）

- ① ~~**Participant chip 可点吗？点了干什么？**~~ **已定（2026-11-29）：可点，但不是筛选器，点击落点不由组件负责** —— 组件只表达可供性。`State: Default / Hover / Press`（6 变体），不做 Selected，Focus 归 ⑬。嵌套点击区怎么分见 4.1.1（行保持高亮、chip 叠一层）。
- ② **`Collapsed run` 归谁？** 这首先是个事实问题而不是取舍 —— 它被用了 14 次，母版（`6068:16113`）不在本文件任何页面上（D3，和 D1 同因，多半也是外部库粘进来的）。先在 Figma 界面里选中实例看右栏来源，再定归 Ledger（拆成 Divider + Disclosure）还是归 ❖ Message。**来源没查清之前 4.3 整节悬空。**
- ③ ~~**`Ledger Row` 选 A1 还是 A2？**~~ **已定（2026-11-29）：走 A1**，保留 `Type` 语义轴（12 个取值）+ 补齐属性。A2 的权衡留档在 4.2.1。
- ④ **Recording 真做播放条还是删掉？** 现在它和 Expanded 逐层一致。
- ⑤ ~~**删 Transcript bubble 后，要不要给 `_Message Bubble` 加 `Size: Compact`？**~~ **已定（2026-11-29）：不加** —— 转写直接用 `❖ Message` 的默认取值。原来那条「紧凑需求」是从被判定为错误的 `Ledger/Transcript bubble` 上反推出来的，卡片宽 581 本来也不挤。理由见 4.7。
- ⑥ **Tone 定四档结果语义（Neutral / Success / Warning / Error）、施加范围统一成「只染图标，Error 额外染 Label」** —— 确认一下，尤其是 Error 这个例外。（原来的第五档 Progress 是生命周期不是结果，已拆出去，归决策点 10。）
- ⑦ ~~**删 `Ledger/Transcript bubble` 和 `Ledger/Icon button` 这两个公开母版**~~ **已定（2026-11-29）：删，改用 `❖ Message` 与 `❖ Icon Button`**。属写入阶段动作，两条前置条件见 4.7：① 先查本文件之外的引用、有外部引用就先替换再删；② `❖ Icon Button` 得先有 24 尺寸（归 ⑯）。⑯ 没定之前 `Ledger/Icon button` 不要删。
- ⑧ **库级 focus ring 规范** —— `Color/Border/Focus` 变量已有，但库内 Button / Icon Button / Chip / Message Action Item 都没有 Focus 变体。要么先立规范全库一起补，要么 Ledger 也先不做、只在组件描述里写交互契约。
- ⑨ **「进阶场景」四个 Row 合并成一节、只留 2–3 个场景** —— 这是在裁你原本要教的内容，确认一下。
- ⑯ ~~**要不要给 `❖ Icon Button`（`23:11978`）加 24 尺寸？**~~ **已定（2026-11-29）：不加，不碰这个共享件** —— 照 `❖ Menu` 的做法直接用 `Oreo Icon/*`（见 4.7.1）。下面保留当时核实到的现状供以后参考。 这是从 ⑦ 里拆出来的，因为它**改的是一个已发布的共享组件**，影响所有使用方，和删 Ledger 自己的件不是一个量级。
  - **现状（已核实）**：轴是 `Type: Primary / Secondary / Ghost` × `Shape: Rounded / Rectangle` × `Status: Default / Hover / Press` × `Disabled: False / True` × `is Floating: False / True`，**28 个变体，全部 32×32，没有 Size 轴**。Ghost 有，24 没有。
  - **要加什么**：一条 `Size` 轴。建议沿用 `❖ Button`（`23:11448`）已有的词汇 `Size: Default / Medium / Small`（那边 Default=32、Medium=29、Small=24），不要另起 `24 / 32` 这种数字命名 —— 库里已经有一套了。只做 Ledger 需要的组合（Ghost × Rounded × 三态）就是 +3 个变体；做全就是 ×2 = 56 个。
  - **会不会改变现有实例的渲染**：理论上不会 —— Figma 新增变体属性时，所有现有变体都要填一个值，现有实例继承默认值。只要把 `Size=Default`(32) 设成默认，现有使用方保持 32。风险在于默认值取的是变体排列里的第一个，重排顺序会改默认，所以加完要逐个确认现有实例没有跳尺寸。
  - **有多少使用方：没查清。** 光 ❖ Button 页上就有 7 个实例，但跨文件引用 MCP 查不到（和 ⑦ 的前置条件 1 同一个限制）。拍板前建议在 Figma 里看一下这个母版的使用情况。
  - **如果你不想动它**：那 `Ledger/Icon button` 就不能删，改成让它只保留「24 尺寸的 ghost 图标按钮」这一个职责，并在描述里写明它是 `❖ Icon Button` 的小尺寸补充、等库内补齐后合并。
- ⑰ **卡片头部那四个图标动作（··· / 👍 / 👎 / ✕）用什么壳？** 图标用 `Oreo Icon/*` 已定（⑯），要定的是壳的归属。流水行内的图标不需要壳（hover 由行给，照 Menu 的做法）；但头部这四个是并排的独立点击目标，Menu 没有这个形态。**我推荐 A：把 `_Message Action Item`（`5565:6577`）升为公开件 `Icon Action`，Ledger 和 Message Actions 共用** —— 它实测 24×24 / padding `Space/x2` / radius 6 / 图标 16，与卡片头部高 40 相容，状态齐（Default / Hover / Press / Disabled），`Overlay: None / Tooltip / Menu` 正好覆盖「`···` 开菜单、其余 tooltip 或无」，而且默认图标本来就是 `Oreo Icon/copy`。代价是归属从 Message Actions 挪到库级。B 是保留 `_` 前缀但两处共用（命名与实际不符）；C 是 Ledger 自己做一个同规格的（这个库里「小图标动作」就有第四份了）。详见 4.7.1。
- ⑩ ~~**A1 下「进行中 → 完成」怎么表达？**~~ **已定（2026-11-29）：走 (c)** —— Tone 不动，进行中换 `Oreo Icon/loader-circle` + 关 `Show meta` + label 走 shimmer，切换交给代码（`activity-label` 的 `ShimmerText` / `SwapLabel`）。`Ledger Row` 锁在 36 变体、全套 55。兜底：实测不够明显就只给那两三个真有运行态的 Type 补 running 变体，**不加全局 `Lifecycle` 轴**。(a)(b) 的留档见 4.2.2。

### 我已经给了推荐，你否决即可

- ⑪ **交接措辞统一成整句式**（「Linh took over from Ava」），不要箭头式（`Ava → Linh`）：箭头在朗读和本地化里都不成句。
- ⑫ ~~**pill 圆角直接绑已有的 `Radius/Capsule`**~~ **已定（2026-11-29）：绑 `Radius/Capsule`**。数值已核实 = **999**，确实是满圆角（`get_variable_defs` on `4901:7662`）。不用新增 token。
- ⑬ **字体全部从 Inter 换到 Mona Sans**（12px → `Label/Small`，14px → `Body/Large`），另有一处 Geist 查清来源后移除。这会让整页字形变一遍，所以提一句。
- ⑭ **说明页标题改纯英文**：库里其它页都是纯英文。
- ⑮ **头像 fixture 统一成真人照片**：页内多数示例已经是真人照片，只有 `Row/Agent transfer` 第一个示例用渐变色块。

### 不是取舍，是依赖项（见 D6）

- 2055 个 `Oreo Icon/*` 还住在 🚧 lucide 2.0 页上，Foundations 的 `🌀 Icon` 是空页 → 需要 @Nicole 把它推进发布层，否则 Ledger 换完图标也发布不了。
- Avatar stack 没有母版集（只有探索页）→ 需要 @Yiqi 出母版，否则 chip 的 `Count=Group` 没有可替换目标。

---

## 7. 实现方式（现状记录）

- Figma 侧：7 个母版集都用 Auto Layout + 变体集组织，但语义几乎全压在 `Type` / `State` 变体轴上，组件属性（文本 / 布尔 / 实例替换 / slot）基本没用。间距与圆角大量裸值；颜色一半绑本地 Theme（`Color/Text/*`、`Color/Bg/Subtle`、`Color/Border/Subtle`）、一半绑其它库的 remote 变量（`Status/Error`、`fill/Nav-Hover`、`radius-md`、`radius-full`、`Icon/Primary`…）；文字全部走 remote 的 Inter 字体变量。
- 代码侧：本仓库**没有 ledger 组件**（`src/components` 下 150+ 目录里没有同名或同角色的）。最近的同角色 peer：
  - `src/components/activity-label/activity-label.tsx` —— `ShimmerText`（进行中的微光扫描）/ `SwapLabel`（两个标签交错让位 + 容器宽度动画，刻意不做原地交叉淡出），「Agent 正在做某事」的进行中标签与完成后摘要之间的切换，Tool Call 和 Reasoning 已经共用。**这是决策点 ⑩ 选 (c) 的实现依据**：Ledger 行的「进行中 → 完成」直接复用它，Figma 只画静态两端（见 4.2.2）。
  - `src/components/agent-handoff/` —— 交接（@某个 agent、状态流转），复用了 `Button` / `IconButton` / `Avatar` / `Tag` / `CommentItem` / `ThinkingState`。
  - `src/components/tool-call/`、`src/components/message/` —— 工具调用详情与消息气泡。
  Figma 侧的 `Ledger Event Detail` 和代码的 `tool-call` 很可能应该是同一个东西，但本次没有做逐项比对（Figma 侧还没定稿）。

---

## 8. 对 Oreo UI 的启发

- 先做 D1 / D2（母版归属 + Oreo Icon）和 T1（remote 变量）这三件事，它们是「这套组件能不能发布」的前提；V3（补齐组件属性）是收益最大的一步，而且已经不依赖任何决策 —— 属性和 `Type` 轴并存，A1 定了之后可以直接动手。
- 上一轮 Message Actions 的 `State` 轴拆成 `Rating × Reading` 是同一类问题的正解；Ledger 的 `Voice chat / State`（V7，内容态和交互态混轴）可以照着那次的做法来，不用另发明体系。
- 说明页的「脱离件当示例」（S1）已经是本库第二次出现（上一轮 Follow-up 的 Overview 示例 F6 也是）。值得在 Contribution Workflow 的「交付前逐项打勾」里加一条机器可查的：**说明 section 里不允许出现 `Frame 2147…` 这种自动命名的图层**。
- **做审计时最容易犯的一类错：推荐值来自对现状的测量，而那个现状正是你要否定的东西。** 本文前几版栽了两次 —— ① 建议行内图标降到 14「和现有 chevron 对齐」，而那个 14px chevron 属于正要删掉的旧图标集；② 建议给 `_Message Bubble` 加 `Size: Compact`，而那组紧凑数字唯一的出处是判定为错误的 `Ledger/Transcript bubble`。两次都是把被告的供词当成了判决依据。写进 4.7 的原则是：**被判定为错误的件，它的具体数值就不再有规格效力**；要改共享组件，依据必须独立于它（真实内容宽度、可读性、同角色组件的既有取值）。
  （第三类错长得像但成因不同：建议新增 `Radius/Pill` 是因为我没把 Theme 的 radius 变量查全，漏了已经存在的 `Radius/Capsule` —— 那是检索不完整，不是推理方向反了。）

---

## 9. 采用状态

- 2026-11-29：**只出方案，未改 Figma，未改代码。** 本文件是待你过目的提案。
- 待决策项见第 6 节；决策之后再动手。
- **已过两轮独立复核**：派了两个独立子代理（一个核事实、一个评审方案），共提出 18 条意见。采纳并据此改稿的见第 11 节第二次修订 —— 其中 6 条是我原稿的事实错误（最严重的三条：把 hover 态的黑色当成默认态、把「取不到节点」当成「母版被删」、变体数算错），8 条是方案层面的结构问题。凡是推翻结论的意见我都自己用 Figma 重验过一遍（逐变体读 `6220:20442` / `6220:20444`、查 `Radius/Capsule`、在 2055 个 `Oreo Icon/*` 里逐个核对图标名），没有直接照搬。
- 2026-12-09：按 Figma 现状复核，结论写在第 0 节。12-01 的 Ledger 简化已经落地，本文的变体结构方案（③ A1）被取代；17 项决策里 7 项已解决或被取代、3 项已定但没（完全）落地、7 项仍开着。本次只改文档，没有改 Figma。
- 仍未复核的部分：第二轮改稿（拆 Divider / Disclosure、取消 Card 中间层、尺寸改回 16）与第三轮收敛（定 A1、Tone 收成四档结果语义、4.2.2 的进行中方案）都是在评审意见之后写的，没有再过一遍第三方。

---

## 10. 证据与验证限制

- 证据目录：[evidence/figma-ledger-20261129](../evidence/figma-ledger-20261129/)。

| 文件 | 内容 | 条件 |
| --- | --- | --- |
| `figma/ledger-components-all.png` | `Ledger · Components` `6220:20440` 全部 7 个母版集 | Figma MCP 导出，长边 2048，原尺寸 725×2952 |
| `figma/event-set.png` | `Ledger/Event` `6220:20540` 13 变体 | 原尺寸 629×668 |
| `figma/participant-chip-set.png` | `Ledger/Participant chip` `6220:20606` | 原尺寸 274×68 |
| `figma/participant-event-set.png` | `Ledger/Participant event` `6220:20613` | 原尺寸 629×196 |
| `figma/voice-chat-set.png` | `Ledger/Voice chat` `6220:20451` 6 态 | 原尺寸 629×920 |
| `figma/event-detail-set.png` | `Ledger/Event detail` `6220:20630` | 原尺寸 629×592 |
| `figma/usecases-section-overview.png` | `Ledger · Use cases` `6227:22991` 整页缩略 | 长边 1600，原尺寸 1134×10561（缩略图，细节不可读，仅看版式比例） |
| `figma/usecases-top-section.png` | Top Section `6227:23006` | 原尺寸 998×370 |
| `figma/usecases-row-timestamp.png` | `Row/Timestamp` `6227:23027` | 原尺寸 1014×653 |
| `figma/usecases-row-agent-transfer.png` | `Row/Agent transfer` `6227:23083` | 原尺寸 1014×938 |
| `figma/usecases-row-multi-agent.png` | `Row/Multi-agent workspace` `6227:23406` | 原尺寸 1014×893 |
| `figma/usecases-footer-inventory.png` | Footer 的「Ledger components」清单 `6227:23477` | 长边 1200，原尺寸 998×1918 |
| `figma/ref-icon-sizing-rules.png` | 对照用：lucide 2.0 页「Sizing Rules · Before & After」`5243:414` | 长边 1400，原尺寸 1124×1861 |

验证限制：

- **只读**：本次没有在 Figma 里改任何东西，也没有读原型交互（prototype / Smart Animate），所以 hover / 展开的动效现状是未知的（`hasMotion` 未出现在读到的节点上，但这不等于没有原型连线）。
- **没有 Dark Oreo 截图**：切模式属于改文件。颜色是否跟随模式以变量绑定为准（第 2.7 / 3.4 节的绑定统计）。
- **D1 的来源判断是推断，不是实测**：证据（node id 不挂在任何 canvas 页下、`Avatar Stack` 内部图层 id `35126:*` 在本文件 id 空间外、描述署名 `⚠️ Developed by Social ⚠️`、`get_libraries` 只列出本文件自己）都指向「从别的文件粘进来的外部件」，但 MCP 侧读不到节点的库归属字段。在 Figma 界面里选中任一实例看右栏的库来源，一秒就能定死。
- **T7 有另一种解释没排除**：同名不同值也可能是两个页面解析了同一个变量的不同模式（Theme 有 Oreo / Dark Oreo 两个模式，frame 上可以单独设模式）。但 #8a8a8a 和 #838383 都是中灰，不像明暗两套，所以「两个不同变量」更可能。MCP 侧读不到变量所属集合，这一条要在 Figma 界面里确认。
- **笔画只实测了 5 个图标**（X、ArrowRightLeft、Thumbs up、Thumbs down、audio-lines），其余 12 个是按「同属一套」推的。另外导出 SVG 的 `viewBox` 写的是 `0 0 16 16`，但矢量实际包围盒更小（X 是 10.67、audio-lines 是 11.67），比例换算不受影响。
- **本次没有核查两个待删母版（`Ledger/Transcript bubble`、`Ledger/Icon button`）在本文件之外有没有实例** —— MCP 查不到跨文件引用。所以 4.7 列成决策项而不是结论。
- **笔画粗细**是从导出 SVG 的路径几何量出来的（都是 16×16 viewBox 的 outline 图形，量的是两条平行边的垂距），不是目测，也不是从 stroke 属性读的（这些图标已经 outline，没有 stroke 属性）。
- **代码侧没有跑渲染**：本仓库没有 ledger 组件，没有可截的 before/after。第 7 节提到的 peer 是读源码得到的，没有视觉比对。
- 没有做外部参考检索：这是库内设计一致性审计，外部参考不改变结论。

---

## 11. 后续修订

- 2026-11-29：首次记录（只读审计 + 两份方案，未改 Figma）。
- 2026-11-29（第二次修订，经两名独立子代理复核后）：
  - **事实更正**：① D1 / D3 的「幽灵母版、已被删除」改为「从未订阅的外部库粘进来、不挂在任何 canvas 页下」，并说明 `search_design_system` 搜不到不构成存在性证据（它对本地活母版 `Oreo Icon/audio-lines` 同样返回空）；② I3 原称头部图标是纯黑 `Text/Primary`，实为 **hover** 态，默认态本就是 `Text/Secondary` —— 错因是对母版集而非逐个变体调 `get_variable_defs`，该接口会把所有变体的变量合并返回；真正的不齐是卡片标题行里 audio-lines(Tertiary) 与相邻按钮(Secondary) 两档灰；③ Theme 的 radius 变量实为 7 个且**已有 `Radius/Capsule`**，原「需新增 `Radius/Pill`」的决策项取消；④ `Label/Small` / `Body/Large` 是文字样式不是变量；⑤ 字体由「三套」更正为四套（多一个写死的 Roboto Mono）；⑥ Voice chat 第 5 行被裁 12/36（约三分之一）而非一半；⑦ 实例统计补上 `Oreo Icon/audio-lines` 与 `Footer`，共 126 个实例 / 12 种名称；⑧ `Ledger/Event detail` 的属性已补测（确为无属性，V3 成立）。
  - **方案调整**：① 澄清「补属性」与「收敛变体轴」是两件独立的事，Figma 组件属性定义在母版集层面、与变体轴并存，原 §4.2 的二选一框架是错的，改为 A1 / A2 并列并推荐 A1；② Tone 由三档扩到五档（补 Progress / Success，本库 Theme 已有 token），施加范围统一为只染图标、Error 例外；③ `Ledger Collapsed` 拆成不可点的 `Ledger Divider` 与可点的 `Ledger Disclosure`；④ Participant Row 的轴改为 `Layout: Single / Handoff`（只留结构差异）；⑤ 取消 `_Ledger Card Header` → `Ledger Card` 的透传中间层，合成一个带 slot 的公开 `Ledger Card`，Voice chat 卡片与 Event detail 降级为预设；⑥ Voice chat 行形态不再单开母版，改为 `Ledger Row` 预设；⑦ 状态清单对齐库内基准：补 Disabled（+ 可能的 Selected），Focus 改为库级决策项；⑧ 图标尺寸推荐由 14 改回 **16**（Oreo Icon 是 48 框 / stroke 3，只有 16 / 32 落整数）；⑨ `triangle-alert` 更正为 **`Oreo Icon/triangle-exclamation-point`**（16 个名字已逐个在 2055 个母版里核对）；⑩ 变体数口径重算并更正（原写「30 → 22」是错的，实际 A1 为 56、A2 为 32，方案不是精简变体）；⑪ §5 补 Expansion（行→详情卡的关系，原先完全未定义）与 Resilience（主题 / 文字长度 / 窄屏 / 减少动态效果）两节；⑫ §6 重新分配：原本该给推荐的四条给了推荐，两个「删公开母版」的动作改成决策项。
- 2026-11-29（第三次修订，用户定下 Ledger Row 走 A1 之后）：
  - §4.2 不再并列两种做法，按 A1 定稿；A2 降为 4.2.1 的留档（保留权衡理由）。决策点 ③ 关闭。
  - **变体数第三次更正**：`Ledger Row` 的 `Type` 是 **12** 个取值不是 13（`Human takeover` 挪去 Participant Row、`Hidden events` 挪去 Disclosure，再并入 Voice chat 行形态），所以 Row 是 12×3 = **36**、总数 **53**。上一版写的 39 / 56 没扣掉挪走的两个 Type，第一版写的「30 → 22」更是凭印象。
  - **挑明 A1 的一个遗留冲突并立成决策点 10**：A1 里 Tone 焊死在 Type 上，同一条 `Tool call` 没法既是「正在跑」又是「跑完了」，而这是实时流水的本职。给了三条路和推荐（(c) Tone 不动、用 loader 图标 + 关 Meta + shimmer 表达进行中），理由是代码侧 `activity-label` 已经这么做、只有两三个 Type 真有运行态。
  - 相应地 **Tone 从五档收回四档**（Neutral / Success / Warning / Error）：Progress 是生命周期不是结果，混进 Tone 是第二次修订的错；`Color/Status/Progress` 在 Ledger 里不再使用。
  - §6 决策项重排为 15 条（③ 已关闭，新增 10），正文引用同步。
- 2026-11-29（第四次修订，用户定下「进行中 → 完成」走 (c) 之后）：
  - §4.2.2 按 (c) 写定，(a)(b) 降为留档（保留变体数对比与没选的理由）；兜底条款（实测不够就局部补 running Type、不加全局轴）作为方案前提写进正文。变体口径锁在 Row 36 / 全套 53。决策点 ⑩ 关闭。
  - 写明 **`Color/Status/Progress` / `Progress Subtle` 在 Ledger 里不使用**（Tone 表下的提示 + T1 的变量清单各一处），免得以后有人看到 Theme 里有这个 token 又加回来。
  - 把 `activity-label` 的 `ShimmerText` / `SwapLabel` 作为 (c) 的实现依据写进 §7，并在 4.2.2 里要求写进 `Ledger Row` 的组件描述 —— Figma 只画静态两端这件事要有出处。
  - 文首新增**决策台账**：15 项里已定 2（③ A1、⑩ (c)）、还开着 13、另有 2 项是依赖别人的，每条带出处链接。
- 2026-11-29（第五次修订，用户定下 chip 可点之后）：
  - §4.1 按决策点 ① 写定：`Count` × `State: Default / Hover / Press` = 6 变体，Default 无填充 / Hover `Color/Bg/Subtle` / Press `Color/Interaction/Press`，三态盒模型一致。**不做 Selected**（不筛选就没有持续选中态，加了是替使用方发明状态），Focus 归库级决策点 ⑬。交互契约写进组件描述：可点、落点由使用方定义、不承载选中态。
  - **新增 4.1.1 处理嵌套点击区**（chip 可点带出来的直接后果，不是新的产品取舍，所以自己定了）：chip 套在同样可点的行里，定为**行保持高亮、chip 再叠一层**，而不是行让位。理由是让位会在一行两个 chip 时闪两轮、行在 chip 之间的空隙仍可点所以 chevron 不该撤、2% + 5% 叠起来层级读得出谁是落点。Figma 侧不为这个组合新开行变体，靠覆写嵌套 chip 的变体得到；两个组件的描述都要写这条。
  - 变体口径随之更新：chip 4 → 6，全套 **53 → 55**（兜底路线 (a) 则是 58）。§4.2 / 4.2.2 / 4.10 / 5.2 / V1 / 台账同步。
- 2026-11-29（第六次修订，用户定下删两个重复母版之后）：
  - §4.7 按决策点 ⑦ 写定：删 `Ledger/Transcript bubble` 与 `Ledger/Icon button`，改用 `❖ Message` 与 `❖ Icon Button`。明确标成**写入阶段动作**并挂两条前置条件：① 删前先查本文件之外的引用，有外部引用就先替换再删（D1 已证明这个库的边界不干净）；② `❖ Icon Button` 得先有 24 尺寸。
  - **核实了 `❖ Icon Button` 的现状，顺带更正一个节点 id**：真正的母版集是 **`23:11978`**（在 ❖ Button 页），不是之前从 `search_design_system` 的 assetId 里抄来的 `716:2678`（那个 id 在本文件取不到）。它有 `Type: Primary / Secondary / Ghost` × `Shape` × `Status` × `Disabled` × `is Floating` 共 28 个变体，**Ghost 有、Size 轴没有、全部 32×32**。所以前置条件 2 是真的卡着。
  - **新增决策点 ⑯「要不要给 `❖ Icon Button` 加 24 尺寸」**，从 ⑦ 里拆出来单列：改的是已发布共享组件，影响面另算。写清了要加什么（沿用 `❖ Button` 已有的 `Size: Default / Medium / Small` 词汇，Small=24，只做 Ledger 需要的组合是 +3 变体、做全是 56）、会不会改变现有渲染（默认值设成 Default=32 则不会，但要防变体重排改掉默认）、以及使用方数量没查清这个限制。
  - V10 / I4 同步更正节点 id 与「库内那个是 32、对不上 Ledger 的 24」这个事实。
- 2026-11-29（第七次修订，用户否掉扩展 `❖ Icon Button` 之后）：
  - **决策点 ⑯ 关闭：不加 24 尺寸、不碰 `❖ Icon Button`**，照 `❖ Menu` 的做法直接用 `Oreo Icon/*`。§4.7 的第 2 条前置随之作废（核实结果保留供参考），删 `Ledger/Icon button` 现在只卡「先查本文件之外的引用」这一条。
  - **新增 4.7.1**：把「图标包不包壳」分成两种情形 —— 流水行内的图标不要壳（照 Menu：`Menu Item` 的 `Icon Slot` 里直接放 `Oreo Icon/*`，hover 由行给）；卡片头部那四个是并排的独立点击目标，Menu 没有这个形态，需要壳。
  - **新增决策点 ⑰「头部图标动作用什么壳」**，给了推荐但没替用户定归属：推荐复用 `_Message Action Item`（`5565:6577`）并升为公开件。实测它 24×24 / padding 绑 `Space/x2`(4) / radius 6（裸值）/ 图标 16，**默认图标已经是 `Oreo Icon/copy`**，轴是 `Status: Default / Hover / Press / Disabled` × `Overlay: None / Tooltip / Menu`，而且它自己的描述就写着「None when the row supplies its own affordance」。三条路 A（升公开件，推荐）/ B（保留 `_` 但共用）/ C（Ledger 自己做）的代价都写了。
  - 顺带记一条：`_Message Action Item` 的 radius 6 是裸值没绑变量，Theme 里有 `Radius/Control Tiny`，落地时核一下数值。
- 2026-11-29（第八次修订，决策点 ⑤ 按「不加」关闭）：
  - §4.7 删掉「要不要加 `Size: Compact`」这个分支，写定为**转写直接用 `❖ Message` 的默认取值**，并把撤回理由写进去：这条需求没有独立出处，radius 18 / padding 12-8 唯一来自判定为错误的 `Ledger/Transcript bubble`（裸值 + Inter + 底色错绑 `Color/Border/Subtle`）；卡片宽 581（六个变体都是）本来也不挤；字号不变（转写 14px，`Body/Large` 也是 14，只换字体家族和盒子）。
  - **新增一条原则并写进 4.7**：被判定为错误的件，它的具体数值就不再有规格效力 —— 不能拿它量出来的数字反推需求或去改别的组件。V9 的建议最终态也补了这句提醒。
  - §8 记下这类错误本身：本文前几版栽过两次（图标 14「对齐」的是正要删的旧集的 chevron；Compact 来自正要删的重复气泡），并区分开第三次 `Radius/Pill` —— 那是 Theme 变量没查全（漏了 `Radius/Capsule`），成因不同。
- 2026-11-29（第九次修订）：
  - **决策点 ⑫ 关闭**：`Radius/Capsule` 实测 = **999**（`get_variable_defs` on `4901:7662`），确实是满圆角，pill 直接绑它，不新增 token。
  - 同一次读数把 `Space/*` 的刻度也拿全了（x1=2 / x2=4 / x3=6 / x4=8 / x5=10 / x6=12 / x8=16），T3 从「改绑 Space/*」具体到逐个裸值的落点：Event Trigger 的 px 10 → `Space/x5`、py 4 与 gap 4 → `Space/x2`、Human takeover 的 pl 6 → `Space/x3`、chip 的 pl 2 → `Space/x1`；chip 的 gap 3 / pr 3 不在刻度上，归 `Space/x2`。
  - **新增 T7（P1）**：Ledger 绑的 `Color/Text/Tertiary` 是 **#8a8a8a**，而本库 Theme 的同名 token 是 **#838383**（两边其余同名颜色都一致）。Ledger 的 Meta 和全部行内图标都压在这一档上，所以如果是 remote 副本，T1 的结论对 Tertiary 不成立。另一种解释（两个页面解析了不同模式）写进了限制一节 —— MCP 读不到变量所属集合，要在 Figma 里确认。
  - 按「判错件的数值不作规格」这条原则又扫了一遍全文，改掉两处还在依赖它的论证：① 4.7.1 原来用「和 `Ledger/Icon button` 的 24 完全一致」来论证复用 `_Message Action Item`，而那个件正在被删 —— 改成用卡片头部高 **40**（`6220:20469` / `6220:20654`）来定 24，原来那条降级为旁证；② 4.7 里的「卡片宽 581 所以不挤」补上一句，说明 581 是当前的固定宽度、T5 会把它改成 Fill container，改完只会更宽。
  - 同时给原则加了一条例外说明：**「把现有裸值绑到最近的 token」（T3 做的）不在此列** —— 那是保持观感把数值接进刻度，只影响这个件自己；禁止的是拿它当规格去推共享组件或别的决策。
- 2026-12-09（第十次修订，接续 session）：
  - rebase 到 main `8bf7534`，按 Figma 现状只读复核，新增**第 0 节**：现状对照、重算的决策台账、第 3 节逐条状态、第 4/5 节方案的去留。原台账改名为「11-29 原样，已过时」，正文其余部分保留原文。
  - 11-29 之后 Ledger 被改过两轮：先是一次没有记录、作者不明的重建（7 套 `6220:*` → 8 套 / 32 变体 `6347:*`，换了图标、绑了 Theme 和 Capsule），再是 12-01 的简化（[2026-12-01 Ledger 收敛记录](2026-12-01-figma-ledger-component-simplify.md)，8 套 → 3 套 / 11 变体）。③ 被「单一 `Ledger/Row`」取代；④⑤⑨⑫⑬⑯ 已解决或失去对象；①⑦⑩ 已定但没（完全）落地（⑦ 删了母版，转写气泡是 detach 的，没换成 `❖ Message`）；②⑥⑰ 的问题本身变了（②：说明页的时间戳和折叠入口仍用远端 `Collapsed run`，没换成 Row；⑰：Ledger 里已经没有卡片头部，问题转给还没建的展开面组件）。
  - 新冒出三条：Ledger 的图标落在 23 个 `Lucide/*`（分布在 11 个「… · Lucide original」分组）上而不是 `Oreo Icon/*`；`Collapsed run` 已证实是 `remote: true`；`Oreo Icon/*` 现在读到 stroke 1.667 / 48，和 4.8 的前提（stroke 3）对不上，记为待核。
  - 初稿经一名独立子代理复核，采纳了 3 条必须改（漏了中间那轮重建、② 的题面、⑦ 说成全落地）和 4 条小问题（⑥ 的出处、实例计数混了层级、变量清单漏项、4.8 前提），推翻结论的都用只读脚本重验过。
  - 第二名独立子代理复核后又改了一轮：12-01 记录和 PR #168 都已在 2026-12-09 合入 main，引用改成链接、状态改成已合入；③ 不再说「13 种事件都由 Row 画」（`Human takeover` 去了 `Participant row`）；⑨ 写明原题没被正面回答；⑰ 标为移交、不再算 Ledger 的事；`Collapsed run` 一条点明是在更正 12-01 记录的「会话气泡」说法；「Lucide original」写成 11 个分组。分支 rebase 到 main `0e558a4`。
