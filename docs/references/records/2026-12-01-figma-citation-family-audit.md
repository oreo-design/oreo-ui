# Figma · Inline Citation / Resource Link / Link Preview 三页审计与重组方案

- 原分析日期：2026-12-01
- 原始来源 URL：
  - [❖ Inline Citation 🔵 `4020:1478`](https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=4020-1478)
  - [❖ Resource link 🔵 `4020:1479`](https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=4020-1479)
  - [❖ Link Preview 🔵 `6012:1979`](https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=6012-1979)
  - 子页：`↪ Design` `5954:36528`（Inline Citation）、`5954:38141`（Resource link）
- 作者／产品：Oreo Agentic UI Library - Pro version（file `9DedWc3BMXrLdlN44jBIFz`，main 分支）
- 分类：Figma 库审计 / 组件家族收敛
- 代码基线：`8bf7534`
- 原聊天标题与 ID：无（本地 session 产出，未关联聊天线程）
- 审计性质：**只读**。本轮没有对 Figma 做任何写操作。

相关既有记录：[Juliette — source-linked citation reading](2026-11-23-shedsgns-citation-reader.md)
（代码侧 `CitationAnswer / CitationSourcePreview / CitationSourceList` 的来源与权威 REVIEW 在那里，本文不复述）。

---

## 实际看到了什么

### 范围表

| Figma 页（原始页名） | 页 id | 说明 section | 托管母版 | 变体数 | `↪ Design` 子页 | 代码对应 |
| --- | --- | --- | --- | --- | --- | --- |
| `      ❖ Inline Citation 🔵` | `4020:1478` | `5985:909`（1261×1203） | `Inline Citation` COMPONENT_SET `5985:4204` | 2 | `5954:36528` | **无同名 slug** |
| `      ❖ Resource link 🔵` | `4020:1479` | `5985:1167`（1261×2340） | `Resource Link` COMPONENT_SET `5985:4243` | 10 | `5954:38141` | **无同名 slug** |
| `      ❖ Link Preview 🔵` | `6012:1979` | `6012:1980`（1261×1278） | `Link Preview` 单 COMPONENT `5985:1149`（持有帧 `5985:1148`） | 无变体 | **没有子页** | **无同名 slug** |

三页都用 1261 宽、底部 80 高 footer bar，符合规则 G1；母版紫色虚线框都在（COMPONENT_SET 自身／Link Preview 的持有帧上），符合规则 A8；页面顶层没有游离实例，符合 A5。

### 三个母版的属性契约（`componentPropertyDefinitions` 实读）

**Inline Citation** `5985:4204`
```
Source icon#5985:5   INSTANCE_SWAP  default 5423:608   preferredValues: []
Show icon#5985:8     BOOLEAN        default true
Source#5985:11       TEXT           default "help.figma.com"
Preview              VARIANT        False | True
```
描述：`Place the source after the statement it supports. Hover or select the source to show Link Preview.`

**Resource Link** `5985:4243`
```
Text#5985:17         TEXT           default "Resource title"
Show icon#5997:0     BOOLEAN        default true
Show preview#5997:3  BOOLEAN        default false
Type                 VARIANT        Web page | Image | Audio | Code | Document
State                VARIANT        Default | Hover
```
描述：`Choose the resource type and edit the link text. Show icon displays the matching resource icon. Enable Show preview to open Link Preview on hover.`

**Link Preview** `5985:1149`（单 COMPONENT，10 个属性，0 变体）
```
Source icon#5985:0   INSTANCE_SWAP  default 6018:832   preferredValues: 5 个
Domain#5985:1 / Title#5985:2 / Description#5985:3   TEXT
Show description#5985:4   BOOLEAN  default true
Show image#5998:0         BOOLEAN  default false
Show source icon#6012:0   BOOLEAN  default true
Show open action#6012:1   BOOLEAN  default true
Show details#6012:2       BOOLEAN  default true
Show title#6018:2         BOOLEAN  default true
```

### 两个 `↪ Design` 子页里已经有、但说明页没有的 case

`5954:36528`（Inline Citation 的子页，设计师收集的 Offloop 产品现场参考，`Hyperlinks` 帧 `5954:36898`）给出的是一套**目的地分类**，不是现在库里的 5 个 Type：

| 分组 | 条目 | 图标性质 |
| --- | --- | --- |
| External link | `offloop.org`、`Figma`、`Unknown` | favicon / 品牌彩色标 / 通用 globe |
| Internal link / Channel | `# All hands` | `#` 符号 |
| Internal link / Task | `Task-186` | 列表符号 |
| Internal link / Doc | `Skill.md`、`index.html`、`music.mp3`、`audio.wav`、`ReadMe.txt`、`About.pdf`、`File.gz`、`File.zip`、`Unknown & other`、`Image.png`、`Icon.svg`、`Video.mp4` | **按文件类型着色**的 12 个图标 |

External / Channel / Task 三组除 `Unknown` 外每条都画了两遍（第二遍带浅底）＝ Default 与 Hover 成对。

同一子页的会话示例还覆盖了这些**行内位置**（说明页一个都没有）：

1. 链接落在句末
2. **同一句里两个连续链接**
3. 链接在句中、后面还有文字（频道、任务两类目的地各一例）
4. **链接在 outgoing（用户侧着色气泡）里**
5. 链接与**行内 code chip** 相邻
6. 链接作为**「标签：值」行的值**

`5954:38141`（Resource link 子页）是另一套产品参考，补了：

7. 链接作为**列表项的开头**（每个 bullet 以一个资源链接起头）
8. **一个列表项里 4 个连续链接**

以上 8 个是子页里实际出现的**位置** case。另有两条不是位置、但同样只在子页里出现：相邻家族成员 mention chip（`@他人`、自己被 @ 的高亮态，`5954:36840`），以及分类表之外的音频扩展名 `.m4a`。

子页截图含真实会话、人名头像与内部仓库信息，本仓库公开，因此只归档了不含这些内容的「目的地分类」裁切图，位置 case 只记结构，不转录会话原文。

### 说明页现状（截图见证据表）

- **Inline Citation**：Top Section + **仅一个** `Example`（一轮对话，句末一个 chip）+ ❖ Footer。**没有 States 区，没有类型区，没有边界内容区。**
- **Resource Link**：Top Section + `Example` + `States`（Default/Hover）+ `Resources`（5 个类型）+ ❖ Footer。三页里最完整的一页。
- **Link Preview**：Top Section + 一个 `Example` + ❖ Footer。那个 Example 里的主角是 **Inline Citation 实例 `6012:2442`（Preview=True）**，不是 Link Preview 自己的配置。10 个属性（6 个布尔）没有配置矩阵：除 hero 的带图配置和这个 Inline Citation 示例里的摘要配置外，其余组合都没有示例。

---

## 实现方式（Figma 侧实读 + 代码侧对照）

### Link Preview 已经是另外两个的内嵌子件，不是平级组件

`Link Preview` 的实例同时出现在：

- `Inline Citation / Preview=False` → `6000:375`（`Preview` 帧，ABSOLUTE，`visible: false`）→ `6000:377`
- `Inline Citation / Preview=True` → `5985:4219`（ABSOLUTE，可见）→ `5985:4220`
- `Resource Link / Web page, Default` → `6000:2540`（`Preview availability`，ABSOLUTE，304×145，`visible: false`，绑 `Show preview#5997:3`）→ `6000:2543`
- `Resource Link / Web page, Hover` → `6000:2548` → `6000:2551`

也就是说：一个 304×145 的浮层被塞进了 110×20 和 115×21 的行内原子里（规则 E4）。它自己的说明页又拿 Inline Citation 当示例。三页实际是**一个组件 + 它的两种行内形态**，被当成三个平级组件来文档化。

### 两个行内形态的差异（全部实读）

| | Inline Citation | Resource Link |
| --- | --- | --- |
| 形态 | 药丸（`radius 999`，padding 2/6） | 裸文字（`radius 4`，padding 0，gap 4） |
| 标签 | 域名，12px 文字样式 | 标题，14px 文字样式 |
| 图标 | 12px，`Oreo Icon/globe`，**可 INSTANCE_SWAP**（无 preferredValues） | 16px，`Oreo Icon/globe`，**锁死在 Type 变体里，不可换** |
| 静止底色 | `Color/Bg/Elevated`（不透明 #F9F9F9 / 暗 #191919） | 无 |
| 「激活」底色 | `Color/Bg/Subtle`（5% 黑 / 6% 白） | `Color/Interaction/Hover`（**2% 黑** / 6% 白） |
| 静止文字 | `Color/Text/Secondary` | `Color/Text/Primary` |
| 浮层开关 | `Preview` **变体轴** | `Show preview` **布尔** |
| 状态轴 | 无 | `State: Default | Hover` |

颜色全部绑在本文件 `Theme` 集（`Oreo` / `Dark Oreo` 双 mode），**没有 remote 变量混用**（规则 D2 本轮未命中）。文字走文字样式，没有裸字号。

### 代码侧（基线 `8bf7534`，经抽样复核）

- `src/lib/catalog.ts` 里**不存在** `inline-citation`、`resource-link`、`link-preview` 任何一个 slug。存在的是 `citation-answer`、`citation-source-preview`、`citation-source-list`、`citation-reader-workspace`，外加同角色的 `sources`、`web-search`、`linked-document-row`。
- `src/components/*/rules.ts` 只有 5 份（`input`、`button`、`composer`、`agent-budget`、`tree-stepper`），这一家族**一份都没有**；`/citation-answer` 的文档页因此落到 `missingComponentRules` 兜底文案。四部分规则的散文版只写在 `src/components/citation-reader/README.md`，没有接进规则系统。
- 行内引用在代码里有**两套互不相干的实现**：
  - `CitationAnswer` 的 chip：Base UI **`Popover`**，`delay 125ms`、`closeDelay 150ms`、`side="bottom" align="start"`；类型只有 `CitationSource["kind"] = "page" | "article"`。
  - `WebSearchCitation`（`src/components/web-search/search-citation.tsx`）：Base UI **`PreviewCard`**，`delay 300ms`、`side="top"`；props 只有 `{ source, index?, className? }`。它的 popup **没有 export**，无法复用。
- 代码里唯一真正的资源类型枚举是 `AttachmentType`（`image | video | doc | text | code | json | music | unknown | link | pdf`），归 Attachment 所有，和链接类组件没有任何连接。
- Markdown 渲染器 `src/components/response/response.tsx` 的 `a` 渲染器是一个普通带下划线的 `<a>`，**没有任何引用节点**：没有 `[1]`、没有脚注、没有和 citation 组件的 import 关系。
- 唯一处理「引用不被折行甩到下一行」的地方是 `src/components/web-search/search-answer.tsx`：按 `text.lastIndexOf(" ")` 切出最后一个词 + chip 包进 `inline whitespace-nowrap`。**连续两个引用不处理。**
- `:visited` 在整个 `src/` 下零命中。

---

## 问题清单

优先级：`P0` 需要先决策，`P1` 必须改，`P2` 可选打磨。

### 系统性（跨三页）

范围：`4020:1478`、`4020:1479`、`6012:1979` 三页及其母版。
验证方式：`get_metadata` + `use_figma` 只读读 `componentPropertyDefinitions` / `fills` / `boundVariables` / `layoutPositioning`；`get_screenshot` 四张；代码侧 grep + 读文件。

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| SYS1 | Link Preview 被当成平级组件建页，实际是另外两个的内嵌浮层；它自己的 Example 用的是 Inline Citation 实例，10 个属性（6 个布尔）没有配置矩阵，只有 hero 一个带图配置 | 页 `6012:1979`；示例 `6012:2442` 是 `Preview=True` 的 Inline Citation；浮层实例 `6000:377` / `5985:4220` / `6000:2543` / `6000:2551` | 设计师从目录进 Link Preview 页看不到它能配成什么样；浮层的归属不唯一（规则 C8） | **P0** | Link Preview 降为私有原子 `_Link Preview`，与行内原子同页托管；它的配置矩阵作为该页的一个区，而不是一整页 |
| SYS2 | 同一行为（打开浮层）在两个兄弟组件里用两种模型：Inline Citation 用 `Preview` 变体轴，Resource Link 用 `Show preview` 布尔 | `5985:4204` 与 `5985:4243` 的属性定义 | 代码无法用一组 props 描述两端（规则 I1、B5） | **P0** | 统一成布尔 `Show preview` + slot；浮层开关不进变体轴 |
| SYS3 | 「悬停」在两个兄弟组件里用两种 token：Inline Citation 用 `Bg/Subtle`（5%）**替换**静止的 `Bg/Elevated`，Resource Link 用 `Interaction/Hover`（**亮色 2% 黑**） | `5985:4213` fills / `5985:4206` fills / `6000:2544` fills | 违反 `ui-consistency-review` 设计反馈清单「Hover/press 是叠在当前底色上的半透明反馈层，绝不替换底色」；2% 黑在 20px 高的行内目标上基本看不见（变体网格截图里两列几乎无差） | **P1** | 统一走 `Interaction/Hover` 作为叠加层；为行内小目标重新定一档可感知的反馈强度（见待决策 2） |
| SYS4 | 行内原子里塞了 304×145 的浮层 | `6000:2540`（ABSOLUTE，304×145，父 110×20）、`5985:4219`、`6000:375` | 规则 E4：浮层溢出原子边界，影响实例布局与测量 | P1 | 浮层移出原子，示例层用绝对定位实例承载；原子只保留一个 `Preview` slot 占位 |
| SYS5 | 三个兄弟组件三套图标模型：Inline Citation 可换（无 preferredValues）、Resource Link 锁死在 Type 变体、Link Preview 可换（5 个 preferredValues） | 三份属性定义 | 同一家族内换图标的方式不一致，且 Resource Link 想加一个类型就要加 2 个变体 | P1 | 统一为 INSTANCE_SWAP + 同一份 preferredValues；目的地类型由图标表达，不进变体轴（见待决策 1） |
| SYS6 | 状态覆盖远低于库自己的「检查维度」：三页合计只有 Default / Hover，没有 pressed、focus-visible、disabled、链接失效、长内容截断 | 变体清单：`5985:4204` 2 个、`5985:4243` 10 个、`5985:1149` 0 个；Contribution Workflow `4568:45` 的「检查维度」要求 default / hover / pressed / focus-visible + 数据态 | 代码实现没有依据只能自己发明；代码侧确实已经自己发明了两套（Popover 125ms vs PreviewCard 300ms） | P1 | 单一 `State` 轴补齐 Default / Hover / Press / Focus，disabled 与 unavailable 作为独立布尔或态 |
| SYS7 | 三页在代码里都没有对应 slug，也都没有 `rules.ts`；代码侧同角色实现有两套互不相干的 chip | `catalog.ts` 无三者 slug；`src/components/*/rules.ts` 仅 5 份；`CitationAnswer`（Popover 125ms/bottom）与 `WebSearchCitation`（PreviewCard 300ms/top） | Figma 与代码互相描述不了（规则 I1）；文档页落兜底文案 | P1 | 收敛后在 `catalog.ts` 建一个 `families` 值把这组串起来，并补一份 `rules.ts`（四部分） |
| SYS8 | 页名与 section 名不一致：页 `❖ Resource link`（小写 l）／section `Resource Link`／标题 `Resource Link` | 页 `4020:1479` 名；section `5985:1167` 名 | 规则 B5；搜索与 Code Connect 映射靠名字 | P2 | 统一 `Resource Link` |

### Inline Citation（`4020:1478`）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| IC1 | `Preview` 这一个轴同时管两件事：浮层是否出现 **和** chip 自己的静止外观（`Bg/Elevated`→`Bg/Subtle`、`Text/Secondary`→`Text/Primary`） | `5985:4206` vs `5985:4213` 的 fills 与文字色 | 规则 B1：无法表达「hover 但不开浮层」或「浮层开着但 chip 是默认样」；也让 SYS3 的底色替换问题被这个轴掩盖 | **P1** | 拆成 `State` 轴（外观）+ `Show preview` 布尔（浮层） |
| IC2 | 整页只有一个示例，就是「句末一个 chip」；用户点名要的行内 case（句中、连续多个、列表里、着色气泡里、折行）一个都没有；前四类分布在两个子页里，折行哪边都没有 | section `5985:909` 只有 `Example 6000:2859` 一个特性区；对照子页 `5954:36898` | 规则 G5（layout 部分缺口）：代码实现只能照句末那一种做，事实上 `search-answer.tsx` 也只处理了句末不折行 | **P1** | 新增「在正文中」区，逐条覆盖子页已有的 8 个位置 case |
| IC3 | Hero 三个 chip 里中间那个 `developer.mozilla.org` 没有图标，是 `Show icon=false`，但没有任何 caption 说明 | `6012:2313` 的 `Show icon#5985:8 = false`；对照 `6000:2928`、`6012:2341` 为 true | 规则 G4：读者会当成 bug 或当成「长域名时图标会掉」 | P2 | 要么三个一致，要么加 caption 写明这是无 favicon 时的回退 |
| IC4 | `Source icon` 的 INSTANCE_SWAP 没有 `preferredValues`，而同家族的 Link Preview 有 5 个 | `5985:4204` 属性定义 | 设计师换图标时弹出全库选择器 | P2 | 补上与 Link Preview 同一份 preferredValues |

### Resource Link（`4020:1479`）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| RL1 | `Type` 只有 5 个（Web page / Image / Audio / Code / Document），而子页参考里的目的地分类是 15+ 条且带外部站点 favicon、品牌彩标、频道、任务 | `5985:4243` 变体清单 vs `5954:36898` 的 Hyperlinks 清单 | 真实产品里的链接大多落不进这 5 类；每加一类要加 2 个变体（Type×State 相乘） | **P1** | Type 退出变体轴，改为图标 INSTANCE_SWAP + 文本；类型清单由图标库拥有（见待决策 1） |
| RL2 | Default 与 Hover 两个变体的内部结构不同：Default 有 `Link interaction`(ABS) → `Preview trigger` + `Link hover`（两层 0.0001 不透明度的命中区），Hover 只有 `Link hit area`(ABS)，没有那两层 | `6000:2537` 10 节点 vs `6000:2544` 8 节点 | 两个变体不是同源克隆，后续改一个不会同步另一个；命中区定义在两个变体里不一致 | P1 | 统一内部结构，命中区只保留一层并命名一致 |
| RL3 | Hover 态肉眼不可辨：`Interaction/Hover` 亮色 = 2% 黑 | `6000:2544` 根节点 fills；变体网格截图 `rl-variant-set.png` 左右两列 | 规则 C1（Hover 态存在但不可感知）；行内 hover 没有可感知反馈 | P1 | 同 SYS3 |
| RL4 | 说明页区块名仍是别的组件的模板残留：`Progress Description Container`、`Progress Example Container`、`Progress Header Example Container`、`Progress Footer Example Container` 被用来装 States 与 Resources | `5985:1227`、`5985:1230`、`5985:1231`、`5985:1237`、`5985:4549`、`5985:4552` | 规则 G3：图层名是代码映射依据 | P2 | 按区块实际语义重命名（`States …` / `Types …`） |
| RL5 | 标题层用模板默认名 `Floating Chip Container` / `Floating Chip Text`，而同家族另两页已改成 `Title` | `5985:1178` / `5985:1179`；对照 `5985:920` / `6012:1991` | 家族内不一致（模板 `5222:7644` 本身就叫这个名，所以这是家族内部不齐，不是孤例残留） | P2 | 统一为 `Title` |

### Link Preview（`6012:1979`）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| LP1 | 10 个属性（6 个布尔），没有配置矩阵。描述承诺 `Show a summary, an image, or just the source and title`，说明页只有 hero 的带图配置和 Inline Citation 示例里的摘要配置，「just the source and title」一种都没有 | `5985:1149` 属性定义；section `6012:1980` 只有一个 Example | 规则 H3：描述与说明页互相矛盾 | **P1** | 加「配置」区：title-only / title+description / with image / 无 source icon / 无 Open 动作，各一例 |
| LP2 | 母版默认值不是一个可用的真实配置：`Show image=false` 但 hero 用的是 `true`；`Show description=true` 但 hero 实例 `6012:2394` 是 `false` | `5985:1149` 默认值 vs `6012:2394` 的 `componentProperties` | `ui-consistency-review` 设计反馈清单「组件默认值应是可用的真实产品配置」 | P2 | 把默认值调成最常用的那一种，并让 hero 与默认一致或写明差异 |
| LP3 | 没有 `↪ Design` 子页，另外两页都有 | 页列表：`6012:1979` 后面直接是 `4020:1473` | 这一页的设计依据不可追溯 | P2 | 收敛后与行内原子共用同一份子页 |
| LP4 | hero 实例高 263.887px（小数） | `6012:2394` size `[304, 263.88751220703125]`；母版 `Image` 帧 `5998:333` 高 182.887 | 规则 E2 提示缩放拷贝；此处更可能是图片比例帧，但小数会沿着实例传播 | P2 | 图片位用固定比例或整数高 |

---

## 对 Oreo UI 的启发：怎么重组这三页

### 判断

这三页不是三个组件，是**一个行内引用家族**：一个行内原子（两种形态）＋ 一个它们共用的浮层。现在的切法把「形态」切成了两个组件、把「共用浮层」切成了第三个组件，于是同一件事有了两套 hover token、两套浮层开关、三套图标模型。先定结构，再补 case；顺序反过来只会把缺口复制三份。

### 方案 A（建议）：收敛成一页、三个母版

新页 `❖ Inline Reference 🔵`（沿用 Agent · Response content 分组），承载：

1. **`Inline Reference`** —— 行内原子，合并现在的 Inline Citation 与 Resource Link：
   - `Form: Pill | Plain` —— Pill 是「跟在论断后面的来源」（今天的 Inline Citation），Plain 是「正文里的链接」（今天的 Resource Link）
   - `State: Default | Hover | Press | Focus` —— 单一轴，用全库同一套词
   - 布尔：`Show icon`、`Show index`（给 `[1]` 这类编号留口）、`Show preview`
   - 属性：`Label`(TEXT)、`Icon`(INSTANCE_SWAP + preferredValues)、`Preview` slot
   - 变体数 2×4 = **8**，比今天的 2+10=12 少，覆盖却更宽
2. **`_Link Preview`** —— 私有浮层，保留它那 10 个属性（6 个布尔），不再单独占一页
3. 可选 **`Source List`** —— 消息末尾的来源清单（代码里已有 `CitationSourceList`），今天 Figma 完全没有

**关键取舍：目的地类型不进变体轴。** 子页给出的分类是 15+ 条且会长（12 个文件类型 + 频道 + 任务 + 外部站点 + 未知），与 `State` 相乘会炸成 60+ 变体。类型改由图标表达 —— 这正好也是代码侧的现状（`AttachmentType` 是一张 icon map，不是 variant）。

### 方案 B（保守备选）：保留三页，只修契约

统一 `State` 轴命名、把 Link Preview 改成 `_` 私有原子并从两页引用、各自补齐缺的区。风险小，但 Pill / Plain 的重复仍在，加类型仍然要动两个组件。

### 页面内容（按库自己的模板语汇，Description 304 + Example 755）

1. **Top Section** —— hero。修掉 IC3 的图标不一致。
2. **In running text** ← 用户点名的部分。一轮真实对话，一次把子页已有的 8 个位置 case 走完：句末 / 句中 / 同句两个连续 / 列表项开头 / 一个列表项里四个 / 着色气泡里 / 与行内 code 相邻 / 「标签：值」行；再加本文提出、子页没有的 2 个：长句折行时不被甩行 / `+N` 折叠。
3. **Destination types** —— 子页那张分类表：External（favicon / 品牌标 / 未知 globe）、Channel、Task、12 个文件类型，每行 `Icon / <type>` caption。
4. **States** —— Default / Hover / Press / Focus / Disabled / Unavailable，Pill 与 Plain 两形态 × 白底与着色气泡两种背景。
5. **Preview** —— 浮层自己的 5 种配置（LP1）。
6. **Edge content** —— 超长域名、无标题、超长标题、无 favicon 回退。
7. **❖ Footer** —— 母版。

### 六维覆盖（`ui-consistency-review` 的 review-contract）

| 维度 | 现状 |
| --- | --- |
| entry behavior | `mismatch` —— 浮层触发在两个组件里是两种模型（SYS2），代码侧又是 125ms Popover 与 300ms PreviewCard 两套 |
| loading | `N/A`（行内原子）／ 浮层的 loading 态：`unverified`，Figma 侧没有 |
| empty | `mismatch` —— 无标题 / 无 favicon / 链接失效三种空值都没有 |
| actions | `checked` —— 浮层的 `Open` 动作两端都有 |
| titled scroll surfaces | `N/A` |
| icons and color | `mismatch` —— 三套图标模型（SYS5）、两种 hover token（SYS3） |

---

## 采用状态

**建议，未实施（2026-12-01；2026-12-09 复核未变）。** 本轮只读，Figma 未做任何改动，代码未改动。方案 A / B 的取舍与下面三项待决策需要设计师点头后才能进入写入阶段（写入阶段按 `oreo-figma-linear-sync`：边改边记改动清单，改完回 Linear 评论）。

### 需要设计师决定的事项

1. **目的地类型的图标归谁。** 子页参考里的 favicon、Figma 品牌彩标和 12 个按类型着色的文件图标，都不在本库的 lucide 单色图标体系里。`ui-consistency-review` 设计反馈清单要求「一个共享品牌标库拥有素材、主题变体与视觉尺寸归一，调用方只传 brand + size」。要么新建这个 owner（Foundations 下一页），要么本家族只用单色 lucide 并明说放弃彩色区分。**这条不定，第 3 区就画不了。**
2. **行内小目标的 hover 反馈强度。** `Interaction/Hover` 亮色 2% 黑在 20px 高的行内目标上看不见。是给行内目标单独定一档（比如沿用 `Bg/Subtle` 的 5%），还是整体调高 `Interaction/Hover`？后者会影响全库所有消费者。
3. **方案 A 还是 B。** A 要改变已发布的变体契约（Inline Citation 与 Resource Link 的实例会受影响），需要确认当前有哪些设计文件在消费这两个母版。

---

## 证据与验证限制

引用的「`ui-consistency-review` 设计反馈清单」是维护者的个人设计评审技能，不是本仓库正式规则；本文按它提出建议，不把它当仓库门禁。

**没有核的：**原型交互与 Smart Animate（规则 I9）；**暗色模式截图**（切 mode 要写文件，本轮只读；逐模式取值是读到的，`Theme` 集 `Oreo` / `Dark Oreo` 两档都已读出并记在上面）；窄屏、键盘、减少动态效果；本文件以外消费这三个母版的设计文件；代码侧**没有渲染截图**（本轮只做了源码与 catalog 的静态核对，没起 dev server）。

`get_screenshot` 默认 `maxDimension` 1024 会把 1261 宽的说明页压糊，下表的导出条件逐条记了实际值。

| 文件 | 内容 | 条件 |
| --- | --- | --- |
| `../evidence/citation-family-20261201/figma/inline-citation-section.png` | Inline Citation 说明 section `5985:909` | maxDimension 2000，实际 1341×1283（原 1261×1203） |
| `../evidence/citation-family-20261201/figma/resource-link-section.png` | Resource Link 说明 section `5985:1167` | maxDimension 2400，实际 1341×2420（原 1261×2340） |
| `../evidence/citation-family-20261201/figma/link-preview-section.png` | Link Preview 说明 section `6012:1980` | maxDimension 2000，实际 1341×1358（原 1261×1278） |
| `../evidence/citation-family-20261201/figma/ic-design-destination-taxonomy.png` | `Hyperlinks` 帧 `5954:36898` 顶部的目的地分类（只到分类清单为止） | 由 maxDimension 1800 导出（858×1800，原 888×1865）本地 sips 裁切为 858×900；裁掉的下半部分是含人名头像的会话示例 |
| `../evidence/citation-family-20261201/figma/rl-variant-set.png`（另有 `rl-variant-set-2x.png`，本地放大到 1400×571） | Resource Link 变体网格 `5985:4243` | 原尺寸 755×308 |

### Inline Citation 说明页现状

![Inline Citation 说明 section](../evidence/citation-family-20261201/figma/inline-citation-section.png)

### Resource Link 说明页现状

![Resource Link 说明 section](../evidence/citation-family-20261201/figma/resource-link-section.png)

### Link Preview 说明页现状

![Link Preview 说明 section](../evidence/citation-family-20261201/figma/link-preview-section.png)

### 子页里已有、说明页没有的目的地分类

![Hyperlinks 目的地分类](../evidence/citation-family-20261201/figma/ic-design-destination-taxonomy.png)

### Resource Link 变体网格（左 Default / 右 Hover，肉眼无差）

![Resource Link 变体网格](../evidence/citation-family-20261201/figma/rl-variant-set.png)

## 后续修订

- 2026-12-01：首次记录。只读审计，未写 Figma、未改代码。
- 2026-12-09：入库前复审修订。子页整页图、会话示例图、mention 图与 Resource link 子页图含真实会话、人名头像、第三方本机路径与内部 MR/仓库信息，本仓库公开，改为只保留目的地分类裁切图；行内位置 case 按子页实际重数为 8 个（另 2 个为本文提议）；hover token 更正为两种；Link Preview 更正为 10 个属性（6 个布尔）。复核 `5985:4204`、`5985:4243`、`5985:1149` 结构与 12-01 一致。第二轮复审：位置 case 改为只记结构、不转录会话原文；Link Preview 改为「无配置矩阵，仅 hero 带图与摘要两种」；RL3 规则改引 C1；评审依据标明为个人评审技能而非仓库规则。
