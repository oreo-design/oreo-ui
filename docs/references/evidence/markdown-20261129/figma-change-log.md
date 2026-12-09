# Figma 改动清单 · ❖ Markdown 🔵（4009:3335）· 2026-11-29

文件 9DedWc3BMXrLdlN44jBIFz（Pro，主文件，非 branch）。
授权：用户 2026-11-29「全部做好再找我」。来源审计 docs/references/records/2026-11-29-figma-markdown-audit.md。

格式：原来什么样 · 为什么是问题 · 改成了什么

---
## Batch A · 命名与残留（2026-11-29）

- `5907:656` 隐藏文本 `Backgrounds` · 复制模板留下的残留层，图层名与内容都无意义 · **已删除**
- `5913:650` 表格第三列表头实例名 `Time` · 第 1、2 列保留母版名而第 3 列被改成列名，同一行两套命名 · 改名 `_Markdown Table Header`
- `5913:652`、`5913:654` 同上 · 改名 `_Markdown Table Cell`
- `5913:695` 隐藏容器 `Internal cell components` · 与另一个私有容器 `Private · Code Block copy states` 命名不成体系 · 改名 `Private · Table cell components`
- `5926:644`、`5913:695` 两个隐藏容器 · 尺寸是建帧时的占位值（100×100 装 145×72；160×100 装两个 160×36），没跟内容走 · 两轴都设为 HUG。**注意：设完回读 w/h 仍是 100×100 / 160×100**，隐藏子树似乎不重排；属性状态已正确，视觉无影响（两者 visible=false）

### 查证后判定「改不了」
- 变体下拉顺序（原 MD8）：两个集的 **children 顺序本来就是对的**（H1→H6、Bulleted→Numbered→Task），但 `variantOptions` 仍报 `H1|H6|H2|H3|H4|H5` 和 `Bulleted|Task|Numbered`。顺序不由 children 决定，Plugin API 没有设置入口 → 未改，留给手动调整或接受。

## Batch B · 结构

- `5907:777` ❖ Blockquote 行宽 998，其余 7 行都是 1124 · 这一行是从模板的 Footer 块复制来的，宽度和图层名都带着 Footer 的痕迹 · resize 到 1124
- `5907:778` `Footer Text Container` → `Add-ons Description Container`；`5907:779` `Footer Title` → `Title`
- `5926:644` clipsContent true 而内容比框宽 · 会裁掉 · 设为 false
- `5948:627` `_Markdown List Item` parent 为 null，不在任何页面下 · 页面上找不到、点不开，按页扫描全漏 · 新建隐藏帧 `6308:5706` `Private · List item component` 挂在 `5919:707` ❖ List 行下，把它收进去。回读：页扫描现在能列出它；`5919:707` 仍是 1124×258，Item 1/2/3 + slot 完好

## Batch C · 文案

- 12 个母版 description 全空 · 实例面板和资源搜索里看不到任何用法说明 · 逐个写上「用途 + 属性含义」（Heading / Paragraph / List / Divider / Inline Code / Blockquote / Code Block / Table / _Code Copy / _Table Header / _Table Cell / _List Item）
- 8 个特性行左栏只有 Title，没有描述 · 说明页只说了「有这个东西」 · 每行加一条 `Description`（Body/Large，容器本来就是 VERTICAL gap 5，与 ❖ Inline Citation 的 `Description Container` 同构）

## Batch D · Example 行与气泡

- `5984:48677` 用户气泡是手搭 FRAME，`explicitVariableModes = {Theme: 5:0}` 钉死 Dark Oreo，底色绑 `Color/Text/On Inverse`（文字 token 当容器底） · 切暗色时整页翻而它不翻 · 换成 `_Message Bubble` `Emphasis=True` 的真实例 `6311:908`，文案照搬「Can you help me plan a relaxing weekend?」，无模式钉死，底色绑 `Color/Text/Primary`，尺寸同为 307×40；旧帧已删
- `5984:48597` `Example` 帧在页面顶层、不在 section 内，左栏描述是占位 `x x x` · 发布后不会出现在说明页 · 移进 `5907:653` Content Container 末尾，宽 1124；Title `Example` → `In a conversation`，Description 换成真实说明
- section 底部留白 80，模板与 ❖ Message 都是 72 · 不一致 · Main Frame（GROUP）自动 hug 到 h=3522、底 3570；footer y 2886 → 3642，section h 2966 → 3722，gap=72、tail=0

### 查证后判定「不改」
- 原 MD10 Inline Code 圆角 6 未绑变量：Radius 刻度是 4 / 8 / 12 / 16 / 20 / 24 / 999，**没有 6**。绑任何一个都会改变外观 → 未改，需决定是 snap 到 4 或 8，还是给刻度加一档 6
- 原 MD5 的 Fragment Mono `Prop / Value` caption：现场确实是活约定（Message Actions 27 处、Resource link 21 处、Follow-up 15 处，结构为 `Status Container` > Status Label / Slash / Status Value），但它标的是**单个示例实例**；Markdown 页的右栏直接摆的是 COMPONENT_SET 变体网格（发布页上能看到紫色虚线框），要配 caption 得先把示例改成逐个实例摆放 —— 那是页面呈现方式的重做，不是补一行字 → 未改

## Batch E · 自己造成的问题，已修正

- 8 行 Description 第一版写成了**中文**，而整页（页描述、标题、示例内容）都是英文 · 语言不一致，而且这是渲染在发布页上的文案 · 全部重写为英文；12 个母版 description 同样重写为英文（现场约定见 ❖ Message / ❖ Resource link 的英文散文式描述）
- 新建的 8 条 Description 文本填充**未绑变量**；对齐样式时还把 `5984:48600`（Example 的描述）原本绑好的 `Color/Text/Placeholder` 覆盖成了未绑 · 自己引入的回归 · 9 条描述（8 行 + Example）统一绑回 `Color/Text/Placeholder`，与页面顶部既有描述 `5907:657` 一致
- 加完英文描述后行变高，section 需要二次重排 · footer y 3642 → 3691，section h 3722 → 3771，gap 仍 72、tail 0

## Batch F · 顺带查出来的新问题，已改

- `5948:627` `_Markdown List Item` 自带一层**不透明白色填充**（未绑变量），而同页另外三个 COMPONENT_SET 都是 `fills: []` · 规则 E3 的默认白底，收进可见页面树后一旦取消隐藏就会盖住底色 · 清空 fills

## 收尾核验（只读回读）

- 12 个母版可见填充 **25 处全绑、0 remote、0 未绑**
- section 内 `explicitVariableModes` **0 处**
- 页面顶层只剩 `5907:640 Markdown (SECTION)`，游离帧已归位
- 9 行全部 1124 宽、全部带 Description
- 几何：Main Frame(GROUP) 底 3619，footer y 3691，section h 3771，gap 72、tail 0
- 气泡 `6311:908` = `_Message Bubble/Emphasis=True`，307×40，无模式钉死
- 页扫描能列出 `_Markdown List Item`
- 口径：25 处只数 12 个母版自身节点；含实例内部节点为 49 处，同样全绑（审计初读「11 个母版 42/42」是含实例内部的口径）

## 2026-12-09 现场复核（只读，未写 Figma）

11-29 之后有人在 Figma 里改过这页，改动人与时间未知（Plugin API 读不到版本历史，已知 agent 会话里没有这次操作）：

- Example 行 `5984:48597` 及其内 `5984:48600`、`5984:48677`、气泡 `6311:908` **均已不存在**；Content Container 只剩 Top Section + 8 行，高 2550
- section 几何：Main Frame 底 2855，footer y 3024，section h 3104 → 底部留白 **169**，不再是 72
- 页名由 `❖ Markdown 🔵` 变为 `❖ Markdown`；`5952:34269`、`5952:34687` 按 id 查不到
- 其余收尾核验项仍成立（25 处填充全绑、8 行 1124 + Description、`_Markdown List Item` 归位且 `fills: []`、母版描述英文、Inline Code 圆角 6 仍未绑、页面顶层只剩 section）
