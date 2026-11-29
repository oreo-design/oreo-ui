# Oreo Figma 组件审计清单

这是 Oreo UI Figma 库审计的**唯一规则清单**。新规则追加到对应分组的末尾（编号接着往下），不要另起一份清单。
每条写「查什么 → 怎么查 → 为什么是问题」。规则编号稳定，审计报告可以直接引用（如「违反 D2」）。

清单是起点不是上限：组件可能有这里没写到的问题。库自己的 **📖 Contribution Workflow** 页
（Pro 文件 `4568:45`）的「检查维度」与「交付前逐项打勾」是现场权威，与本清单冲突时以它为准，
并把差异补进这里。

打分不是本清单的产出。社区的健康度百分比（见文末来源）在单组件审计里没有意义，用严重度分组代替。

---

## A · 母版与页面组织

- **A1 母版托管位置**：组件的真母版（COMPONENT_SET）应托管在「❖ 组件名」页说明 section 的 ❖ Footer 里，
  不是散在画布上、也不是只活在 `↪ Design` 草稿页。查 `get_metadata` 的 `symbol` 节点与属性串命名的
  `frame`（见 [mcp-pitfalls.md](mcp-pitfalls.md)）。草稿页的母版会跟着发布，污染库。
- **A2 重复与副本母版**：复制说明 section 会带出**无实例引用的副本母版**。查同名/近名的两套变体集，
  以及 `getInstancesAsync()` 为空的母版。副本会被实例误引用，改了真母版却不生效。
- **A3 旧版遗留**：组件升级后旧母版、旧说明 section、「X 1.0 · Original」这类归档区应已删除或明确标注。
  查库里是否同时存在两代同角色母版。设计师和代码各挑一代就会分叉。
- **A4 `↪ Design` 子页的无关母版**：草稿页上应只有本组件的东西。查子页顶层节点里属于别的组件的变体集。
  混在一起会被一起发布，也让审计范围失真。
- **A5 游离实例与孤儿节点**：页面顶层不应有脱离 section 的散装实例、空帧。
- **A6 空页与状态标记**：标了 🔵（可审）的页必须有内容；🔵 / 🚧 这类标记要有图例（通常在
  Contribution Workflow 的「00 · Start here」）。空的 🔵 页是 owner 的待确认项，不是审计能解决的。
- **A7 发布索引与文件现状不一致**：`search_design_system` 读的是**已发布快照**。它返回的节点 id
  在文件里可能已被删。两者对不上说明库没重新发布 —— 这是一条真实发现（下游 Code Connect、
  设计师搜索都会拿到旧母版），不是读取错误。

## B · 变体轴与属性命名

- **B1 一轴一件事**：每个变体属性只表达一个维度。把 hover、播放、评价挤进一个 `State` 轴，就无法表达
  「正在播放且已点赞」。查变体名里是否混了交互反馈、内容状态和语义强调。拆成正交轴。
- **B2 轴名说的是语义不是外观**：`Style: Light / Dark` 在一个有明暗主题的库里会被读成主题；如果它其实是
  强调样式，就该叫 `Emphasis: False / True`。查轴名是否会被误读成主题、尺寸或角色。
- **B3 交互反馈不进母版轴**：hover / press 属于原子子组件（`_Xxx Item`）的变体，不属于容器组件的轴。
  容器上留一个 Hover 变体会导致每个组合都要复制一遍。
- **B4 布尔属性而非变体**：可选的显隐（时间戳、头像、名字、notice）用布尔属性 + slot，不是新变体。
  查变体数是否因为可选元素翻倍。
- **B5 命名风格一致**：组件名与页名一致（剥掉 `❖`、emoji、署名）；私有原子组件用 `_` 前缀；
  变体值首字母大写且全库同一套词（`Default / Hover / Press / Selected / Disabled`，不要 `Active`、
  `Pressed`、`On` 混用）。查同一概念在不同组件里的不同叫法。
- **B6 属性组合的合法性**：不该同时成立的组合要么不存在，要么在描述里写明。
  `Status=Press` + `Disabled=True` 同时为真就是一处。注意：这可能是**被审组件的问题**，
  也可能是它所依赖的库组件的命名问题 —— 先去读那个库组件的变体集再定责。
- **B7 `componentPropertyReferences` 完整**：slot、INSTANCE_SWAP、文本属性的子层绑定在克隆变体后会丢。
  属性读数仍然正常、不报错，但渲染是母版默认值。逐个回读子节点的 `componentPropertyReferences`。

## C · 状态覆盖

- **C1 基础交互态**：每个可交互原子至少有 Default / Hover / Press / Disabled。按 Contribution Workflow
  的检查维度核对现场清单，不要拿本条当完整定义。
- **C2 focus-visible / 键盘态**：库级常见缺口。若全库（含 Button / Icon Button）都没有 Focus 变体，
  这是一条**库规范待定**的 P1，写进「需要设计师决定的事项」，不要在单个组件上自创一套。
- **C3 选中态可辨识**：Selected 必须在静止状态下与 Default 区分得出来，且不能看起来像被 hover 的未选项。
  对照变体网格截图逐行看，别只读属性名。
- **C4 数据与 AI 场景态**：loading / pending / submitted / answered / empty / error / 截断 / 超长文本。
  对话类组件还要有「流式输出中」「已停止」。缺哪个就写哪个，代码实现时没有依据只能自己发明。
- **C5 反馈态**：带结果的动作要有结果态（copy → copied✓）。描述里承诺了反馈而变体里没有，是文档与
  实现互相矛盾。
- **C6 Disabled 不只是整体 opacity**：`opacity 0.4` 盖在整个节点上会一起压暗已绑定的语义色。
  查 Disabled 变体是否真的改了填充与文字 token。
- **C7 态画在脱离帧里不算有**：只在 detached 示例帧上画出来的状态（正在输入、错误）等于没有，
  代码侧拿不到。并进变体。
- **C8 多态元素的 owner 唯一**：同一信息（时间戳、计数）不要在两个组件里各有一份。查重复 owner。

## D · 变量与 token 绑定

- **D1 可见值全部绑定**：颜色、圆角、间距应绑到本文件变量集（Pro 文件是 **Theme**，Oreo / Dark Oreo 双 mode）。
  统计「可见颜色处数 / 其中已绑处数」，裸值逐个列出节点 id。例外：第三方 logo、favicon 位图、
  未选态下不可见的 vector 描边 —— 例外要写明理由。
- **D2 本地变量 vs remote 库副本**：绑了**另一个库**的同名变量（`Color › Color/Interaction/Hover`、
  `Theme › Color/Bg/Surface (remote)`）是最容易漏的一类。这些节点不跟随本文件的模式切换，
  暗色下与库内其他组件不一致。按变量的 `remote` 字段与 `variableCollectionId` 判定，不看名字。
- **D3 语义正确，不止「绑了」**：反馈层 token（`Interaction/Press`）不该当容器底色；
  反相文字用 `Text/On Inverse` 而不是 `Bg/Base`。绑定完整但语义错位的，亮色下常看不出来，
  换 token 值或切暗色时才暴露。
- **D4 圆角绑 Radius/\***：数字对但没绑变量，等于下次改 token 时漏掉。
- **D5 间距绑 Space/\***：母版与实例要绑同一个；**实例覆写**出来的间距（母版 4、实例改 6）是
  「对不齐的来源不唯一」的典型，母版定值并绑定、实例取消覆写。
- **D6 文字挂样式**：字号字重要走文字样式（`Label/Small`、`Body/Medium`…），不是裸字号。
  孤例字号（库最小是 12，出现 Inter 10）要么挂样式要么就是错的。字体混用（Mona Sans 阶梯里出现
  Inter）同样算。
- **D7 透明度来源**：自带 alpha 的 token 直接绑；CSS 乘数透明度（`/55`、`/92`）Figma 侧绑不住，
  用定值 + opacity 并在图层名标注来源。审计时别把这类标注过的定值当成漏绑。
- **D8 双模式都成立**：绑定正确不等于两个模式都对。只读审计不切模式（切模式要改文件），
  所以结论以绑定为准，并在「验证限制」里写明没出暗色截图。

## E · Auto Layout 与几何

- **E1 容器是 Auto Layout**：slot、头像位、图标位都应是 auto-layout 并 hug，不是固定帧。
  固定帧在内容变化时裁切或留白。
- **E2 没有小数尺寸**：`13.52px` 这类值说明这是一份**缩放过的拷贝**（0.845 倍），不是实例。
  查整节点树的非整数宽高。
- **E3 结构容器不带默认白底**：`figma.createAutoLayout()` 默认不透明白底。审计时查
  「FRAME 且 fills 为单个未绑定、不透明、纯白 SOLID」的结构容器 —— 它会把父卡片的底色整块盖住，
  小样上看着像「卡片没底色」。
- **E4 浮层不进原子组件**：tooltip 不是按钮的一部分。24×24 的 Item 里塞 46×25 的 tooltip 会溢出边界、
  影响实例布局。浮层放示例层，用绝对定位实例。
- **E5 绝对定位子层**：`layoutPositioning = 'ABSOLUTE'` 的子层挪进 auto-layout 后若没改回 `'AUTO'`，
  会继续叠加旧坐标。查偏移异常的子层。
- **E6 描边宽度与发丝**：0.5px 发丝、`strokeWeight` 在实例内部的 vector 上 —— 实例不能当叶子跳过。
- **E7 圆角平滑**：Figma `cornerSmoothing` 0.6 对应代码的 `corner-shape: superellipse(1.5)` 且半径 ×1.25
  （正典见仓库 `src/lib/surfaces.css`）。审计只核对两边是否都声明了平滑，不逐像素比。

## F · 组件复用

- **F1 库里有的不要手搭**：菜单用 ❖ Menu + Menu Item 实例，复选用 ❖ Check box，按钮用 ❖ Button /
  Icon Button。手搭件的典型特征：普通 frame 当菜单项、自绘 16px 复选框、裸 `radius/m`。
  手搭件不会跟着库组件升级（Menu 2.0 迁移后手搭菜单就脱节了）。
- **F2 说明页示例用实例**：示例必须是 `createInstance()` 出来的实例，不是手打文本框、不是 detached 拷贝、
  不是缩放拷贝。查示例节点是不是 INSTANCE。
- **F3 嵌套实例取库默认**：头像、图标应让被嵌套的库组件自己负责默认值与描边，不要在宿主里覆写。
  注意反向错判：母版自带的层（如 ❖ Avatar 自己的 17 层图片填充）不是宿主的覆写，别记到宿主头上。
- **F4 图标来自图标库**：`lucide/*` 组件实例，不是粘进来的 vector。
- **F5 尺寸规格对齐同角色库组件**：Item 24 / radius 6 与 Icon Button sm 28 / radius 8 并存，
  说明缺一档规格。定一档，或给库组件补 `xs`。

## G · 说明页版式

- **G1 模板结构**：Header（面包屑 + logo）→ 大标题 → Top Section（左 304 介绍 + 右 629 封面）→
  特性区（左 304 标题描述 + 右 629 示例 + Fragment Mono 的 `Prop / Value` caption）→ ❖ Footer（真母版）
  → 底部 Footer bar。说明 section 标准宽 1261，footer bar 80 高贴底。
- **G2 Main Frame 是 GROUP，绝不 resize**：GROUP resize 会等比拉伸子内容。它自动 hug。
  Content Container 是 VERTICAL auto-layout（gap 88）会自动回流。section 高度按
  `sectionH = group 底 + 116 + 80` 调，footer bar 放 `sectionH - 80`。
  这条是写操作的规则，审计阶段用它判断「高度/底部对不上」是不是 resize 造成的。
- **G3 语义化图层名**：不留 `Frame 2147239004`、`Floating Chip Text`（复制模板的残留）、
  `Icons`（实际是 Time 帧）。图层名是代码映射的依据，自动名要猜。
- **G4 caption 与帧名对齐**：caption 写「No avatar」而帧叫「No identity」，读文档时对不上。
- **G5 布局模式有示例**：组件规则四部分里的「布局模式」常被漏审 —— 组件在真实宿主里的最大宽度、
  堆叠、相邻元素、连续多个的样子。只有单实例示例就是一处缺口。
- **G6 右缘不越界**：母版集移进 footer 后别超出 section 宽。

## H · 文案与描述

- **H1 组件描述写用法**：描述应是用途 + 属性含义，搜索关键词最多留在末尾一行。
  整条描述都是关键词（「Clarification card, 追问, 澄清问题」）等于没有文档。
- **H2 渲染文案干净**：`Other...` → `Other…`；去掉前导空格；省略号用单字符；句子按语言用对应终止标点。
  逐字读渲染出来的字符串，不要只读图层名。
- **H3 描述与实现不矛盾**：描述承诺「clear feedback for each action」而变体里没有 copied 态，
  是一处必修，不是文案小事。
- **H4 行为级说法要与代码对齐**：说明页写「Actions remain available below the response」（常驻）
  而代码是 hover 才淡入 —— 这是 P0 决策项，不是文案改写。

## I · Figma ↔ 代码一致性

- **I1 变体模型可互相描述**：Figma 的轴与代码的 props 要能一对一映射。
  `Bubble × Side × Emphasis` vs `role × variant` 不是「差一点」，是两端互相描述不了 —— P0 决策。
- **I2 几何数值**：填充、描边、radius、padding、gap、尺寸。读代码的 computed style，不要读源码里的
  类名猜。两边都列真值（Figma `#000@0.05` 无描边 radius 24 padding 16/10 vs 代码 `bg-base` + 1px ring
  radius 16 padding 14/8）。
- **I3 动作集合**：两端的动作按钮集合要一致。Figma copy / rate / read aloud vs 代码
  copy / regenerate / 👍 / 👎 = 两端功能互不覆盖。
- **I4 可见性与交互策略**：常驻 vs hover 淡入、触屏入口、focus-within 键盘路径。
- **I5 缺组件要给起点**：代码里没有对应组件时，指出最近的同角色 peer（模式内部的实现、可复用的卡壳）
  和抽取路径，而不是只写「代码没有」。
- **I6 共享消费者**：代码侧的修改若落在共享组件上，列出同角色消费者；不要为一处差异加一个新 variant。
- **I7 代码侧验证条件写明**：主题（Oreo 亮/暗，其它预设未覆盖）、viewport、是否跑了键盘/窄屏/
  减少动态效果。未覆盖的写进「验证限制」。

---

## 外部参考来源

查于 2026-11-29。这些是社区做法，不是本库规范；采纳的部分已并进上面的规则，**采纳不等于它们成为权威**。

| 来源 | URL | 取了什么 / 没取什么 |
| --- | --- | --- |
| Lenka Studio，Figma 审计工作流（文章署日期 2026-08-27） | https://lenkastudio.com/blog/how-to-build-design-system-audit-workflow-figma | 取：变体态清单（Default / Hover / Focused / Disabled / Error / Loading）、按使用量分优先级、零使用量母版是删除候选。未取：hardcoded <5%、token coverage >80% 这类阈值与「返工降 30–50%」—— 作者自述来自「内部数据」，无来源，且单组件审计用不上百分比 |
| Design Lint 插件（destefanis/design-lint，README 无日期） | https://github.com/destefanis/design-lint | 取：按 fill / text / effect / stroke / radius 分类检查，按节点类型分别处理，跳过锁定层与 group。注意：README 里**没有**间距刻度检查，Lenka 文章声称有 —— 未经核实，本清单的 D5 依据是本库自己的 `Space/*` 变量 |
| Figma Console MCP（页面版本 2.3.1，changelog 指向 2026-11-26） | https://figma-console-mcp.southleft.com/ | 取：parity 检查的对比维度（color / spacing / typography / tokens / component API / accessibility）印证了 I 组。未取：六类健康度评分（Naming & Semantics 等）与 84/100 这类分数 —— 页面未给出各类下的具体检查项与权重 |
| `pm-claude-skills` 的 figma-component-audit skill（无日期） | https://raw.githubusercontent.com/mohitagw15856/pm-claude-skills/main/plugins/pm-figma/skills/figma-component-audit/SKILL.md | 取：每条发现给 before/after、按 impact-to-effort 排修复顺序、反模式「别只审视觉，要审交互态」。未取：10 分制评分与固定的 PascalCase 命名约定 —— 本库的命名现状是 `❖ 组件名` 页 + `_` 私有原子 |
| skill.design，figma-design-system-auditor（无日期，站方自述为社区模板） | https://skill.design/skills/figma-design-system-auditor | 取：report 里每条引用被违反的规则 + current vs expected + 修法。未取：模板里的 4px 栅格、12/14/16/20/24/32 字阶、44×44 触控区 —— 那是占位示例值，本库有自己的 `Space/*`、文字样式与控件尺寸 |
| Figma，AI design system audit（无日期） | https://www.figma.com/solutions/ai-design-system-audit/ | 取：其 FAQ 列的审计范围（component usage and detachment、color/typography consistency、spacing patterns、token application、variant coverage）与 A/C/D/F 组一致。页面是营销文案，没有具体规则清单 |

本库自己的依据（权威高于上表）：`docs/references/records/2026-11-29-figma-agent-message-audit.md`
（Message / Message Actions / Follow-up / Ledger 四页审计，S1–S6 / M1–M6 / A1–A8 / F1–F7 的现实来源）、
库内 **📖 Contribution Workflow** 页 `4568:45`、`~/.claude/skills/ui-consistency-review/references/review-contract.md`。
