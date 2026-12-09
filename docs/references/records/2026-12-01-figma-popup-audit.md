# Figma · ❖ Pop-up 页组件属性审计（Dialog / Pop-up / Notice / _Pop-up close）

- 原分析日期：2026-12-01
- 原始来源 URL：https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=2-22
- 作者／产品：Oreo Agentic UI Library - Pro version（file `9DedWc3BMXrLdlN44jBIFz`，main 分支）
- 原聊天标题与 ID（若有）：本次 session（worktree `oreo-component-properties-9e58d8`）
- 分类：组件库审计
- 代码基线：`8bf7534`，分支 `claude/oreo-component-properties-9e58d8`
- 用户提出的切入点：「有些属性没开出去（比如文本绑定的）」

只读审计。本次没有对 Figma 做任何写操作；所有 `use_figma` 调用都是 `return` 读取脚本。

---

## 讲了什么／实际看到了什么

### 审计范围

链接指向的 `2:22` 是**页**，不是 section：`      ❖ Pop-up 🔵`（名字带 6 个前导空格）。页里只有一个说明 section `Pop-up` `6039:205`，没有 `↪ Design` 子页（相邻的 `❖ Loading` 有 `4364:3223 ↪ Design 🚧`，Pop-up 没有）。

这一页的 ❖ Footer 里托管了**四套**母版，不是一套：

| 母版 | node id | 类型 | 变体 | 变体轴 |
| --- | --- | --- | --- | --- |
| Dialog | `6043:4530` | COMPONENT_SET | 2 | `Image` = Illustration / Screenshot |
| Pop-up | `782:28389` | COMPONENT_SET | 4 | `Type` = Banner / Wrapped / Horizontal / No image |
| Notice | `6043:4552` | COMPONENT_SET | 2 | `Type` = Default / Compact |
| _Pop-up close | `6032:319` | COMPONENT_SET | 3 | `Status` = Default / Hover / Press |

Dialog / Pop-up / Notice 三套带 Figma 标准紫色虚线框（截图实看，规则 A8 通过；`_Pop-up close` 没有截图，见「没看的」）。文字全部挂了文字样式、全部是 Mona Sans（24 / 17 / 14 / 12），没有裸字号、没有 Inter 混入（规则 D6 通过）。

### 核心读数：属性定义 vs 子层实际绑定

用户说的「属性没开出去」在这一页同时有**两种**表现：属性压根没定义，和属性定义了但子层没绑（规则 B7）。下面这张表是本次审计的主结论，每一格都来自子层 `componentPropertyReferences` 的逐个回读。

**Dialog `6043:4530`** —— `componentPropertyDefinitions` 只有两项：

```
Media#6054:3  SLOT    "Header media: illustration, screenshot or any content."
Image         VARIANT Illustration / Screenshot
```

没有任何 TEXT 属性、没有任何 BOOLEAN 属性。但两个变体里都实实在在有标题、正文、关闭按钮和按钮组：

| 子层 | Illustration 变体 | Screenshot 变体 | propRefs |
| --- | --- | --- | --- |
| 标题「Introducing Team function」 | `6032:1135` | `6050:1088` | `{}` |
| 正文「Oreo AI has just launched…」 | `6032:1136` | `6050:1089` | `{}` |
| `_Pop-up close` 实例 | `6032:921` | `6050:874` | `{}` |
| `Button Group` 实例 | `6032:1137` | `6050:1090` | `{}` |

**Pop-up `782:28389`** —— 定义了 7 个属性：`Title#60:4`(TEXT)、`Description#60:5`(TEXT)、`Has Buttons#60:6`、`Has Close#60:7`、`Has description#60:9`、`Media#6055:10`(SLOT)、`Type`(VARIANT)。实际落点：

| 属性 | Banner `782:28390` | Wrapped `6033:303` | Horizontal `6055:1128` | No image `6033:327` |
| --- | --- | --- | --- | --- |
| `Title#60:4` | ✅ `782:28397` | ❌ `6033:313` 无引用 | ❌ 无标题层（`6055:1132` 是 `Date`） | ❌ `6033:330` 无引用 |
| `Description#60:5` | ✅ `782:28398` | ❌ `6033:314` 只绑了 visible | ✅ `6055:1133` | ❌ `6033:331` 只绑了 visible |
| `Has description#60:9` | ✅ | ✅ | ❌ `6055:1133` 无 visible 引用 | ✅ |
| `Has Buttons#60:6` | ✅ `782:28399` | ✅ `6033:315` | ✅ `6055:1134` | ✅ `6033:332` |
| `Has Close#60:7` | ❌ | ❌ | ❌ | ❌ |
| `Media#6055:10` | ✅ `782:28391` | ✅ `6033:304` | ✅ `6055:1182` | — 该变体无图（设计如此） |

`Has Close#60:7` 在四个变体里**一个落点都没有**，截图里四个变体也都没有关闭按钮（`figma/popup-set-782-28389.png`）。

**Notice `6043:4552`** —— 定义了 6 个属性：`Title#6043:0`(TEXT)、`Description#6043:1`(TEXT)、`Has Buttons#6043:2`、`Has Close#6043:3`、`Media#6055:15`(SLOT)、`Type`(VARIANT)。实际落点：

| 属性 | Default `6033:344` | Compact `6043:4531` |
| --- | --- | --- |
| `Title#6043:0` | ❌ `6033:349`（"Notice"）无引用 | ❌ `6043:4535` 无引用 |
| `Description#6043:1` | ❌ `6033:355` 无引用 | ❌ `6043:4541` 无引用 |
| `Has Buttons#6043:2` | ✅ `6033:356` | ❌ Compact 树里没有按钮层 |
| `Has Close#6043:3` | ✅ `6033:350` | ✅ `6043:4536` |
| `Media#6055:15` | ✅ `6055:1185` | ❌ Compact 树里没有 slot |

Notice 的两个 TEXT 属性是 **0/2 绑定** —— 面板上两个输入框可见可填，填了什么都不渲染。

**_Pop-up close `6032:319`** —— 只有 `Status` 一条轴，Default / Hover / Press，没有 Disabled，没有 focus-visible。本文件内 Default 被引用 5 次，Hover / Press 各 0 次（交互态变体 0 实例属正常，不记为问题）。

### 附带观察

- Notice 的关闭按钮不是同页上已有的 `_Pop-up close`，而是手搭的 FRAME，图层名还叫 **`_File Delete Ghost`**（`6033:350` / `6043:4536`），里面是 `Icon_Small/Close` + `Union` vector。
- Notice 的图标是 `circle-alert` 实例（`6033:347` / `6043:4534`），没有 INSTANCE_SWAP 属性；标题文本写死 "Notice"。
- 按钮区三套实现不一致：Dialog 与 Pop-up 用 `Button Group`（master `57:11914`），Notice Default 用单个 `Button`（master `23:11447`）。
- 组件描述：Pop-up 的 description 整条是搜索关键词 `Banner popup, Notice banner, banner, popup, notice, announcement, 横幅, 提示条, 通知, 弹出提示`；Dialog 与 Notice 的 description 为 `null`。四套都没有 documentation link。
- 图层名：`Frame 2147238856 / …857 / …858 / …860 / …861` 大量存在；Dialog、Wrapped、No image 的标题与正文图层名直接是正文内容（如「70+ templates, 2000+ Icon has been added to the design library.」），只有 Banner 与 Horizontal 用了 `Title` / `Description` / `Date`。说明页里 `Floating Chip Text`（`6039:217`）是模板残留，`Backgrounds`（`6039:221`）是隐藏占位文本。
- 几何：section `6039:205` 宽 1764、Main Frame `6039:206` 宽 1637.010009765625、Header `6039:207` x=73.0099401473999 —— 非整数（规则 E2）；清单 G1 记的说明 section 标准宽是 1261，这一页不是。
- 库自己的 **📖 Contribution Workflow**（`4568:45`，现场读取）在步骤 04「组件化」的完成标准里写的就是这件事：「用文字、布尔和实例替换属性控制内容」「改文字、换图标、切状态后布局稳定；不堆无效变体」。它的「检查维度 · 交互」也明确列了 focus-visible。本次审计按它的输出格式（问题｜证据｜影响｜优先级｜建议最终态）组织。

---

## 实现方式

读取路径（全部只读，均来自本次实跑，无推断）：

- `create_session` → `get_metadata('2:22')` 拿页结构；
- `use_figma` 读取脚本 1：四套 COMPONENT_SET 的 `componentPropertyDefinitions`，以及每个变体自顶向下（不进嵌套实例）的 `componentPropertyReferences` / `visible` / TEXT `characters` / INSTANCE `getMainComponentAsync`；
- `use_figma` 读取脚本 2：页定位与 `figma.root.children` 兄弟页清单、文本全文与 `textStyleId` / `fontName` / `fontSize`、各变体 `getInstancesAsync()` 计数、`description` 与 `documentationLinks`；
- `use_figma` 读取脚本 3：`4568:45` 的 `page.loadAsync()` + 文本全文（库自己的检查维度与交付清单）；
- `get_screenshot` 三张变体网格，`curl` 落盘后逐张实看。

代码侧：`src/lib/catalog.ts` 395 条目里没有 Dialog / Pop-up / Notice 的独立条目（`assistant-modal` 是浮动聊天启动器，角色不同）；`src/lib/component-rules.ts` 只是类型与格式化函数，规则记录分散在 `src/components/<name>/rules.ts`，这三个组件都没有。同角色实现有两处：Dialog 最接近的是 `src/components/subscription/subscription.tsx` 里的 `SubscriptionDialog`（Base UI `Dialog.Popup` + `Dialog.Close` 图标按钮 + `title` / `description` + 产品预览区 + `actionLabel`，归 catalog 的 `subscription-components` 条目，是订阅业务专用件，不是通用 Dialog）；通用属性模型最接近的是 `src/components/confirmation/confirmation.tsx`。同文件的 `SharedUsageNotice` 是用量说明条，和 Notice 只是名字相近。

---

## 对 Oreo UI 的启发

### 问题清单

#### 必改（P1）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| PU1 | Dialog 完全没有文本与布尔属性：`componentPropertyDefinitions` 只有 `Media#6054:3` 与 `Image` 两项，标题、正文、关闭、按钮组四处都没开出去 | 定义读数见上表；`6032:1135` / `6032:1136` / `6032:921` / `6032:1137` 及 Screenshot 变体对应的 `6050:1088` / `6050:1089` / `6050:874` / `6050:1090`，propRefs 全为 `{}` | 任何人拿 Dialog 实例都改不了标题和正文，只能在实例里直接改文本（override，切变体即丢）或 detach；detach 后整条升级链断掉 | P1 | 按 Pop-up 的命名补齐 `Title`(TEXT)、`Description`(TEXT)、`Has Buttons`(BOOLEAN)、`Has Close`(BOOLEAN)，两个变体的对应子层逐个绑上 |
| PU2 | Notice 的 `Title#6043:0` 与 `Description#6043:1` 定义了但 0/2 绑定 | Default `6033:349` / `6033:355`、Compact `6043:4535` / `6043:4541`，propRefs 全为 `{}` | 比没定义更糟：实例面板显示两个输入框，填进去完全没反应，使用者会以为是 Figma 出错 | P1 | 两个变体的标题层与正文层分别绑 `Title` / `Description` |
| PU3 | Pop-up 的 `Title#60:4` 只在 4 个变体中的 1 个生效，`Description#60:5` 只在 2 个生效 | Title：Banner `782:28397` ✅ / Wrapped `6033:313` ✗ / No image `6033:330` ✗ / Horizontal 无标题层；Description：Banner `782:28398` ✅ / Horizontal `6055:1133` ✅ / Wrapped `6033:314` 仅 visible / No image `6033:331` 仅 visible | 切 `Type` 会把填好的文案丢回母版硬编码（Wrapped / No image 固定显示「Oreo is now updated to v2.0」+「70+ templates…」），而且切回来也回不来 —— 这是典型的克隆变体丢 propRefs（规则 B7） | P1 | 四个变体的标题层与正文层全部绑到同一对属性上；Horizontal 的 `Date` 另开一个属性，不要占用 Title |
| PU4 | `Has Close#60:7` 在 Pop-up 的四个变体里没有任何落点，四个变体也都没有关闭按钮 | 四个变体子层树中无 `visible: Has Close#60:7`；截图 `figma/popup-set-782-28389.png` 四格都无 ✕ | 面板上一个永远无效的开关；而真正有关闭按钮的 Dialog 反倒没有这个属性（与 PU1 正好互为反面） | P1 | 要么给四个变体补 `_Pop-up close` 实例并绑上，要么删掉这个属性；不要留着空挂 |
| PU5 | `Has description#60:9` 在 Horizontal 变体没绑 visible | `6055:1133` propRefs 只有 `characters`，没有 `visible`；另外三个变体都有 | 三个变体能隐藏正文，第四个不能，同一个开关行为不一致 | P1 | 给 `6055:1133` 补 `visible: Has description#60:9` |
| PU6 | Notice 的关闭按钮是手搭件，且图层名是别处复制来的残留 | `6033:350` / `6043:4536` 名为 `_File Delete Ghost`，内部 `Icon_Small/Close` + `Union`；同页就有 `_Pop-up close` 母版 `6032:319`（Dialog 在用，2 个；全文件共 5 个实例） | 手搭件不跟随 `_Pop-up close` 升级（规则 F1）；Notice 的关闭没有 hover / press，Dialog 的有，同一个动作两套行为。图层名误导代码映射（规则 G3） | P1 | Notice 两个变体换成 `_Pop-up close` 实例，`Has Close` 绑到实例上 |
| PU7 | Notice 无法表达提示级别：图标实例没有 swap 属性，标题写死 "Notice" | `circle-alert` 实例 `6033:347` / `6043:4534` 无 INSTANCE_SWAP 属性、无 visible 属性；标题层见 PU2 | Notice 作为提示条只能是一种语气，info / warning / error 做不出来，代码实现时只能自己发明一套 | P1 | 开 `Icon`(INSTANCE_SWAP, preferredValues 指向 lucide 集) + PU2 的 `Title`；级别配色是否要进变体轴见决策项 2 |

#### 可选优化（P2）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| PU8 | Notice Compact 变体没有 `Has Buttons#6043:2` 与 `Media#6055:15` 的落点 | Compact `6043:4531` 子层树中无 Button 实例、无 SLOT | Figma 的 set 级属性对所有变体都显示，Compact 下这两个开关是死的；但这也可能是「Compact 本来就不带按钮和图」的刻意设计 | P2 | 见决策项 1 |
| PU9 | 三套母版的按钮区实现不一致，按钮文案一处都没提升为属性 | Dialog / Pop-up 用 `Button Group`（`57:11914`）；Notice Default 用 `Button`（`23:11447`，自身有 `Text#57:0` 等属性但未提升） | 改按钮文案要钻到嵌套实例面板；三套组件的「动作区」没有统一归属 | P2 | 统一用 `Button Group`；按钮文案是否提升到母版属性见决策项 3 |
| PU10 | 图层命名：自动名与「正文当图层名」并存，说明页有模板残留 | `Frame 2147238856/857/858/860/861`；标题层名如 `Oreo is now updated to v2.0`、`70+ templates, 2000+ Icon has been added to the design library.`；`Floating Chip Text` `6039:217`、隐藏文本 `Backgrounds` `6039:221` | 图层名是代码映射的依据（规则 G3）；正文当图层名的那几层恰好就是 PU1 / PU3 中未绑 TEXT 属性的那几层 | P2 | 统一成 `Title` / `Description` / `Date` / 语义容器名，清掉说明页模板残留 |
| PU11 | 组件描述缺失或只有关键词 | Pop-up description 整条是关键词串；Dialog、Notice 为 `null`；四套都无 documentation link | 规则 H1：整条都是关键词等于没有文档。使用者分不清 Dialog / Pop-up / Notice 什么时候用哪个 —— 这一页同时放了三套，正是最需要描述的场合 | P2 | 每套写「用途 + 属性含义 + 与另两套的边界」，关键词留最后一行 |
| PU12 | `_Pop-up close` 缺 Disabled，全库缺 focus-visible | `6032:319` 只有 Status = Default / Hover / Press | Contribution Workflow 的检查维度明确列了 focus-visible（规则 C1 / C2） | P2 | Disabled 可以本组件补；focus-visible 是库级规范，见决策项 4 |
| PU13 | 说明 section 几何非整数，宽度与清单记的模板标准不一致 | section `6039:205` 宽 1764；Main Frame `6039:206` 宽 1637.010009765625；Header `6039:207` x=73.0099401473999 | 规则 E2 的小数尺寸通常意味着缩放过的拷贝；清单 G1 记的标准宽是 1261 | P2 | 确认模板是否换代（见决策项 5），然后把小数位归整 |
| PU14 | 页名与托管内容不符 | 页 `2:22` 名为 `      ❖ Pop-up 🔵`（6 个前导空格），托管 Dialog / Pop-up / Notice / _Pop-up close 四套 | 找 Dialog 或 Notice 的人不会想到翻 Pop-up 页；`search_design_system` 之外没有别的入口 | P2 | 要么页名改成覆盖三者的名字，要么拆页；前导空格是库内缩进惯例，保留 |
| PU15 | 代码侧没有对应实现 | `src/lib/catalog.ts` 395 条无 Dialog / Pop-up / Notice 条目；`src/components/` 下无对应目录；三者都没有 `rules.ts`。业务专用的 `SubscriptionDialog`（`src/components/subscription/subscription.tsx`）形状与 Figma Dialog 最接近 | 规则 I1 的轴↔props 映射本次无法做 | P2 | 起点是 `src/components/confirmation/confirmation.tsx`：它已经是 `title`（必填）+ `description?` + `children` slot + `danger` + approve/deny 标签的形状，正是这三套 Figma 母版想表达的属性模型；Dialog 的媒体区 + 关闭 + 动作区结构可参照 `SubscriptionDialog`；`inline-confirm` 次之 |

### 需要设计师决定的事项

1. **Notice Compact 到底包不包含按钮和侧图？** 如果包含，Compact 要补 Button 与 Media slot；如果不包含，`Has Buttons` / `Media` 应该只属于 Default —— Figma 做不到「属性只对某个变体生效」，所以要么拆成两个母版，要么接受面板上有两个在 Compact 下无效的控件并在描述里写明。（对应 PU8）
2. **Notice 的提示级别用什么表达？** info / warning / error 是一条新的变体轴（配色随之变），还是只换图标 + 文案、配色不变？这决定 PU7 是开一个 INSTANCE_SWAP 就够，还是要加轴。
3. **按钮文案是否提升到母版属性？** 提升了好改但会把 Button Group 的能力复制一层；不提升就得钻嵌套面板。三套应该统一。（对应 PU9）
4. **focus-visible 是否进库级规范？** 全库（含 Button / Icon Button）都没有 Focus 变体，不应该在 `_Pop-up close` 上单独自创一套。（对应 PU12，与 2026-11-29 Message 审计的同一条待决策重复）
5. **说明页模板是否已经换代？** 这一页是 1764 / 1637 宽，清单 G1 记的标准是 1261。如果是新模板，清单里的 G1 要改；如果不是，这一页要回归模板。（对应 PU13）
6. **Dialog / Pop-up / Notice 三者的边界是什么？** 三套共用一页、名字互相重叠（Pop-up 的描述里还写着 "Notice banner"），要先定边界才好写 PU11 的描述，也才好决定代码侧抽成几个组件。

---

## 采用状态

- 2026-12-01：建议。只读审计，Figma 未改动。用户看完结论后回复「先改必改的 7 条」。
- 2026-12-09：**部分采用（Figma 已改 6 条 P1）**。PU1、PU2、PU3、PU5、PU6、PU7 已在 Figma 主文件落地并回读，明细见「后续修订」；PU4（`Has Close#60:7` 补落点还是删属性）用户尚未决定，未动；Pop-up 的 `Date` / `Title` 各有变体没有落点，与 PU4 同类，未决。P2 与 6 个决策项未动。代码侧未动。**Linear 未同步**：执行修改的账号没有接入 Linear connector，`oreo-figma-linear-sync` 的评论稿留在「后续修订」末尾，待有 Linear 权限的 session 发到对应 issue。

---

## 证据与验证限制

### 看过的

| 文件 | 内容 | 条件 |
| --- | --- | --- |
| [figma/popup-set-782-28389.png](../evidence/popup-20261201/figma/popup-set-782-28389.png) | Pop-up 变体网格（4 变体） | `get_screenshot` maxDimension 2000，原始 1259×598，1:1 未缩放，默认 Oreo（亮色）模式 |
| [figma/notice-set-6043-4552.png](../evidence/popup-20261201/figma/notice-set-6043-4552.png) | Notice 变体网格（2 变体） | maxDimension 1800，原始 914×232，1:1 未缩放，亮色 |
| [figma/dialog-set-6043-4530.png](../evidence/popup-20261201/figma/dialog-set-6043-4530.png) | Dialog 变体网格（2 变体） | maxDimension 1800，原始 1074×549，1:1 未缩放，亮色 |

![Pop-up 变体网格](../evidence/popup-20261201/figma/popup-set-782-28389.png)

*Pop-up `782:28389` 四个变体：四格都没有关闭按钮（PU4）；Horizontal 用日期取代了标题（PU3）；Wrapped 与 No image 的标题/正文是母版硬编码的另一套文案。*

![Notice 变体网格](../evidence/popup-20261201/figma/notice-set-6043-4552.png)

*Notice `6043:4552`：标题固定 "Notice"、图标固定 `circle-alert`（PU7）；Compact 没有按钮与侧图（PU8）；右上角的 ✕ 是手搭的 `_File Delete Ghost`（PU6）。*

![Dialog 变体网格](../evidence/popup-20261201/figma/dialog-set-6043-4530.png)

*Dialog `6043:4530`：两个变体只有媒体区不同，文案、关闭、按钮完全一致 —— 而这四样一个属性都没开（PU1）。`Image` 轴与 `Media` slot 表达的是同一件事。*

### 没看的（未覆盖项，不要读成通过）

- **变量与 token 绑定未逐节点核**。本次按用户的切入点只审了组件属性与子层属性引用、结构与命名，没有跑 `mcp-pitfalls.md` 里的 fills / strokes / 标量绑定全量 pass，也没有读 `valuesByMode`。所以清单 D 组（D1–D5、D8）与 I8 本次**没有结论**，不能当作已通过。
- **暗色模式未截图**。只读审计切不了模式。
- 原型交互与 Smart Animate、`src/lib/motion.ts` 未核（规则 I9）。
- 窄屏、键盘路径、减少动态效果未核。
- 代码侧没有渲染对比：这三个组件在代码里没有通用实现，无从渲染；`confirmation` 与 `SubscriptionDialog` 作为 peer 只读了 props 类型，没有跑 dev server、没有读 computed style，所以 I2 几何对比本次**没有做**。
- `_Pop-up close` `6032:319` 没有截图，紫框与变体外观未实看。
- `_Pop-up close` 的 Hover / Press 在本文件内 0 实例 —— 交互态变体如此属正常，不作为发现；但这也意味着没有现场实例能证明它们被正确消费。
- Figma MCP 的 `/figma-use` skill 在本环境不可用（该 server 报 `does not support resources`，技能列表里也没有同名 skill）。读取脚本按仓库 `.claude/skills/oreo-figma-component-audit/references/mcp-pitfalls.md` 的只读约束编写。

## 后续修订

- 2026-12-09 复核（只读，合入前）：用同一套读取脚本重读四套母版的 `componentPropertyDefinitions` 与子层 `componentPropertyReferences`，PU1–PU7 涉及的节点 id、属性 key 与绑定状态与 12-01 读数逐条一致，Figma 期间未被改动。Dialog / Notice 的 `description` 现场读为空字符串（12-01 记为 `null`），含义相同。独立子代理审查后订正 5 处措辞：分类名统一为「组件库审计」、A8 只覆盖有截图的三套、代码侧排除 `assistant-modal` 的说法、`_Pop-up close` 实例数、PU10 对 PU1 / PU3 的指代。第二轮审查补上代码侧遗漏的 `SubscriptionDialog`（`src/components/subscription/subscription.tsx`），并统一 `assistant-modal` 的定位（角色不同，不作 peer）。
- 2026-12-09 Figma 修改（用户 12-01 授权「先改必改的 7 条」；PU4 待决定未动）。全部在主文件 `9DedWc3BMXrLdlN44jBIFz` 用 `use_figma` 写入，每步后回读子层 `componentPropertyReferences` 与说明页示例实例的可见文字：
  - **PU1 Dialog `6043:4530`**：新增 `Title#6456:0`、`Description#6456:3`（TEXT，默认值取原文本）、`Has Buttons#6456:6`、`Has Close#6456:9`（BOOLEAN，默认 true），两个变体的标题 / 正文 / `Button Group` / `_Pop-up close` 逐个绑上。外观不变。
  - **PU2 Notice `6043:4552`**：`Title#6043:0` / `Description#6043:1` 的默认值从 Pop-up 的那套文案改成母版实际显示的 "Notice" 与 beta 提示文案，再把 Default / Compact 的四个文本层绑上。外观不变。
  - **PU3 Pop-up `782:28389`**：Wrapped / No image 的标题层绑 `Title#60:4`、正文层加绑 `characters: Description#60:5`（原 visible 绑定保留）；Horizontal 的 `Date` 层新开 `Date#6456:18`（TEXT，默认 "Published on Jan 01, 2026"），不占用 Title。Banner / Wrapped / No image 三个母版现在显示同一套默认标题与正文（Wrapped / No image 原先的 "Oreo is now updated to v2.0" / "70+ templates…" 换成了 "Introducing Team function" 与 Banner 的正文），Horizontal 仍以日期开头。新正文折成 3 行，Wrapped 母版高度 318 → 338、No image 164 → 184，组件集 1259×598 → 1259×618，变体之间不重叠、没有撑破 Footer；说明页两个示例实例 `6039:2162` / `6039:2186` 用实例属性写回原文案，文案与高度（318 / 164）都不变。**遗留**：Figma 的属性对整个组件集可见，`Date#6456:18` 只在 Horizontal 有落点，在另外三个变体是死控件；`Title#60:4` 在 Horizontal 没有落点（12-01 已存在）。和 PU4、PU8 属于同一类，要么拆母版、要么在组件描述里写明，留给决策项 1、6 一起定。
  - **PU5 Pop-up Horizontal**：`6055:1133` 补 `visible: Has description#60:9`。
  - **PU6 Notice 关闭按钮**：两个手搭 `_File Delete Ghost` FRAME（`6033:350` / `6043:4536`）原位换成 `_Pop-up close` Status=Default 实例（`6456:24112` / `6456:24115`），`visible` 绑 `Has Close#6043:3`。实例按原占位摆成 20×20（母版 32×32），标题行与卡片高度不变；可见变化是 ✕ 外多了 `_Pop-up close` 默认态的圆形描边，和 Dialog 的关闭一致。20×20 会让 hover / press 底色比 Dialog 的小一圈，是否改回 32 需要设计确认。
  - **PU7 Notice 图标**：新增 `Icon#6456:15`（INSTANCE_SWAP，默认 `circle-alert` 远程库组件 `6033:300`），两个图标实例绑 `mainComponent`。没有设 preferredValues；提示级别要不要进变体轴仍是决策项 2。
  - 修改后截图（同一条件：`get_screenshot`、亮色、1:1）：

    ![Pop-up 修改后](../evidence/popup-20261201/figma/after-popup-set-782-28389.png)

    *Pop-up 修改后：Wrapped / No image 母版的文案改由属性驱动，和 Banner 一致，正文多折一行、两格各高 20px（整张图因此 598 → 618 高）；Horizontal 顶部日期改由 `Date` 属性驱动，外观不变。*

    ![Notice 修改后](../evidence/popup-20261201/figma/after-notice-set-6043-4552.png)

    *Notice 修改后：右上角换成 `_Pop-up close` 实例，带圆形描边；其余像素与修改前一致。*

    ![Dialog 修改后](../evidence/popup-20261201/figma/after-dialog-set-6043-4530.png)

    *Dialog 修改后：外观与修改前一致，变化全在属性面板。*
  - **未覆盖**：没有截暗色；没有在别的文件里检查这三套组件的远程实例（本文件内 9 个实例已全部回读）；组件库未重新发布。
  - **待发 Linear 的评论稿**（Pop-up 对应 OREO-84；Dialog、Notice 在 Linear 是否有独立条目未查，执行账号无 Linear 权限）：按 `oreo-figma-linear-sync` 第三节格式，内容即上面 6 条「问题 → 解法」，`未做` 写 PU4 待决定、PU6 关闭按钮尺寸待确认、`Date` / `Title` 只在部分变体有落点、P2 与 6 个决策项。完整稿另存在本组 session 的共享笔记 `popup-figma-linear-draft-1209.md`。
