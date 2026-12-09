# Figma · Ledger 收敛成单一基础行（删掉展开态那一半）

- 日期：2026-12-01
- 原始来源 URL：https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=6227-22991（文件 `9DedWc3BMXrLdlN44jBIFz`，「🚧 Oreo Agentic UI Library - Pro version」主文件，非 branch）
- 页：`❖ Ledger 🔵`（`6068:15760`，说明 section `6227:22991`）与子页 `↪ Design @Yiqi`（`6068:15761`，草稿 section `6342:12430`）
- 分类：组件库改动记录（只改 Figma，代码未动）
- 代码基线：`8bf7534`（分支 `claude/ledger-component-simplify-057749`）；仓库里没有 Ledger 的实现，所以本次改动不受代码牵制，也没有代码要同步。

## 用户提了什么

1. 这个组件就应该只是 ledger，基础变体要按 ledger 的基础结构来定。
2. 比较 advance 的（比如 voice 可以被点开）——点开之后的交互不在 ledger 组件里，不需要的都删掉。

用户在动手前选定了两件事：基础变体走**方案 A（单一 `Ledger/Row`）**；说明页**只删展开态示例**，Advanced 场景行保留。

## 实际看到了什么（改动前）

[2026-11-29 的蓝点页审计](2026-11-29-figma-agent-message-audit.md)记录 Ledger 页当时是空画布；本次看到的内容是那之后建起来的，两份记录不冲突。

母版全部托管在 `↪ Design` 子页，说明页 footer 里只有实例和文字标签（规则 A1 的老问题，本次未处理）。共 **8 个母版 / 32 个变体**：

| 母版 | 变体 | 问题 |
| --- | --- | --- |
| `Ledger/Timestamp` `6347:1667` | Time·History × Default·Hover（3） | 与 Event/Hidden events 重复拥有「折叠入口」角色（规则 C8） |
| `Ledger/Event` `6347:1680` | `Type` × 13 | 13 个变体结构完全相同（Row 8px 上下内距 → Trigger 胶囊 gap 4 / padding 4·10 / Radius Capsule → Icon 16 + Label + Meta），只换 lucide 图标和文案 —— 变体轴表达的是内容不是结构（规则 B1 / B4） |
| `Ledger/Event detail` `6349:3345` | 2 | 点开后的卡片（参数 / 结果 JSON、关闭按钮） |
| `Ledger/Participant event` `6347:1746` | 3 | 本身成立 |
| `Ledger/Voice chat` `6347:1763` | 5 | 前 3 个是行（41 高），Expanded / Empty 是展开卡（272 / 89 高） |
| `Ledger/Participant chip` `6347:1852` | 2 | 行内原子，缺 `_` 私有前缀（规则 B5） |
| `Ledger/Icon button` `6347:1879` | 2 | 只服务展开卡，且与 Primitives ❖ Button 重复（规则 F1） |
| `Ledger/Transcript bubble` `6347:1901` | 2 | 语音转录气泡，与说明页自己写的「never a bubble」矛盾，本属 Message |

![改动前：↪ Design 页的 8 套母版](../evidence/ledger-component-simplify-20261201/figma/before-design-page.png)

![改动前：Ledger/Event 的 13 个 Type 变体，同一套 icon · label · meta](../evidence/ledger-component-simplify-20261201/figma/before-event-set-13-types.png)

![改动前：Ledger/Voice chat 的 5 个状态，后两个是展开卡不是行](../evidence/ledger-component-simplify-20261201/figma/before-voice-chat-set.png)

## 改成了什么

**3 个母版 / 11 个变体**，全部可见值沿用原有绑定（`Space/x2·x4·x5·x6`、`Radius/Capsule`、`Color/Text/Primary·Secondary·Tertiary`、`Color/Status/Error`、`Color/Interaction/Hover`、`Color/Border/Subtle`）。

- `Ledger/Row` `6391:604` —— `Status: Default | Quiet | Error` × `State: Default | Hover`，5 个变体（Quiet 不配 Hover：时间戳不可点，规则 B6）。可选件全部走属性：`Show icon` + `Icon`（INSTANCE_SWAP）、`Label`、`Show meta` + `Meta`、`Show chevron`、`Divider left` / `Divider right`。原来的 13 个 Type、时间戳、折叠入口、语音折叠行现在都是这同一个 Row。
- `Ledger/Participant row` `6347:1746`（原 `Participant event`）—— 4 个变体，把原 `Event/Type=Human takeover` 收编进来，参与者胶囊行从此只有一个 owner。
- `_Ledger participant chip` `6347:1852`（原 `Participant chip`）—— 2 个变体，改成私有原子命名。

删除：`Ledger/Event`、`Ledger/Timestamp`、`Ledger/Voice chat`、`Ledger/Event detail`、`Ledger/Transcript bubble`、`Ledger/Icon button` 六套母版及其持有帧。删除前逐套核过「本集之外零存活实例」。

2026-12-09 复核：`Ledger/Transcript bubble` 的 id `6347:1901` 用 `getNodeByIdAsync` 仍能取到（COMPONENT_SET，`parent=null`，不在 85 页中任何一页，0 实例）；画布与资源面板里已经没有它，可能是 Figma 内部保留已删组件，原因未证实。其余五套返回 `null`。下次核对不要据此判定删除失败。

实例迁移 **53 个**：34 个 Event（Tool failed / Compliance blocked → `Status=Error`，Hidden events → 无图标 + chevron，其余 → `Status=Default`）、6 个 Timestamp（Time → Quiet，History → 两侧 Divider）、10 个 Voice chat 折叠/hover/live、3 个 Human takeover → Participant row。文案与图标改走属性，渲染结果与改动前一致。

![改动后：Ledger/Row 的 5 个变体](../evidence/ledger-component-simplify-20261201/figma-after/after-ledger-row-set.png)

![改动后：说明页 footer 的行展示，13 种场景仍由同一个 Row 渲染](../evidence/ledger-component-simplify-20261201/figma-after/after-footer-row-exhibit.png)

![改动后：原 Timestamp 的两种用法（Quiet 时间戳；两侧 Divider 的历史入口，默认与 hover）](../evidence/ledger-component-simplify-20261201/figma-after/after-timestamp-rows.png)

![改动后：↪ Design 页只剩 3 套母版](../evidence/ledger-component-simplify-20261201/figma-after/after-design-page.png)

说明页（`6227:22991`）：删掉 `Example/Expanded`、`Example/Empty`、Agent actions 的 `Example/Tool call`、Compliance 的 `Example/Compliance blocked`、footer 的 Event detail / Transcript bubble / Icon button 展示区，以及 Agentic chat 场景里的两个展开卡实例；三段承诺「点开成卡片」的描述改写为「展开后的转录面是另一个组件，不属于 Ledger」；caption 与 footer 标题改成新组件名；section 高度按 `group 底 + 116 + 80` 回流（10561 → 7694，footer bar 跟到 `sectionH - 80`）。草稿页同样回流（5978 → 3290）。

![改动后：说明页全貌](../evidence/ledger-component-simplify-20261201/figma-after/after-docs-section.png)

![改动后：Voice chat 行只剩折叠态三连](../evidence/ledger-component-simplify-20261201/figma-after/after-docs-voice-row.png)

## 踩到的坑（写给下次）

- **`clone()` 丢 `componentPropertyReferences`**：Quiet 变体是克隆出来的，属性读数全对、渲染却是母版默认值（文案不跟着实例走）。按 [mcp-pitfalls 第 5 条](../../../.claude/skills/oreo-figma-component-audit/references/mcp-pitfalls.md)逐个回读子节点的 `componentPropertyReferences` 才发现。
- **两条线不要克隆自同一个源节点**：左右分隔线最初是同一个矩形 `6347:1676` 的两个克隆，实例里只有一条真的翻开（渲染实测左右交替各出现一条），改名、拆成两个布尔属性都无效；在每个变体里**新建**两个独立矩形后才正常。

  ![改动中：分隔线只有一侧真的翻开](../evidence/ledger-component-simplify-20261201/figma/during-divider-bug-one-sided.png)
- **`use_figma` 的读数在同一次 mutate 之后不可信**：同名兄弟节点的 `x` / `absoluteBoundingBox` / `name` 会互相串（两条分隔线被报成同一个节点）。判断以 `get_screenshot` 的渲染为准，不要信同一脚本里的回读。
- **`addComponentProperty` 在已存在的 COMPONENT_SET 上可用**（2026-12-01 实测，BOOLEAN / TEXT / INSTANCE_SWAP 都成功），与 figma-use skill 里「只在 combineAsVariants 之前加」的说法不冲突但更宽。

## 采用状态

已实施（2026-12-01，直接改在 Pro 主文件上，未发布库）。代码侧无对应实现，无需同步。

## 证据与验证限制

证据目录：[ledger-component-simplify-20261201](../evidence/ledger-component-simplify-20261201/)。

- 全部截图取自 Pro 文件主分支、浅色模式、Figma 默认渲染。**暗色（Dark Oreo 模式）未截图**，只核了变量绑定仍是原来的本地 Theme 变量。
- 没有改动前的说明页整页截图（开工时只拍了 ↪ Design 页与两套母版），所以说明页的 before/after 不是同条件对照；变更本身逐块有记录。
- 原型交互、Smart Animate、键盘与窄屏未核（规则 I9）。
- 母版仍托管在 `↪ Design` 子页而不是说明页 footer（规则 A1），footer 里是实例；说明页示例里的会话气泡仍是远端 `Collapsed run` 实例（规则 F2），草稿页「In a conversation」的两个气泡在删除 Transcript bubble 时做了 detach（detach 出的两个 FRAME `6413:620` / `6413:622` 图层名仍叫 `Ledger/Transcript bubble`） —— 三项都是本次未处理的既有问题。
- 库未重新发布，下游 `search_design_system` 仍会拿到旧母版（规则 A7）。

## 后续修订

- 2026-12-09：独立只读复核（4 个 `use_figma` 只读脚本，未截图）确认 3 套母版 / 11 变体与 Row 的 8 个组件属性、六套旧母版不在任何页面、两个 section 高度与说明页删改均与本记录一致；补记 `6347:1901` 仍可按 id 取到、detach 帧的旧图层名，并嵌入两张已提交未引用的证据图。53 个实例的按来源拆分无法从现状反推，仍以当时记录为准。
