# Figma 改动清单 — Menu 图标描边 + 变体重组

文件 `9DedWc3BMXrLdlN44jBIFz`（🚧 Oreo Agentic UI Library Pro）
页：`❖ Menu 🚧` 4009:3332 · 图标页 `↪ lucide icon 2.0` 5223:17343
开始：2026-11-29

格式：原来什么样 · 为什么是问题 · 改成了什么

---

## 勘察基线（未改动，仅记录）

- `Menu` 组件集 5367:3537：属性 = `Slot`(SLOT) + `Show search`(BOOLEAN, 默认 false) + `Type`(VARIANT, 30 个值)；宽度 154–629 不等。
- `Menu Item` 组件集 5291:1918：48 个变体；轴 = State(4) × Trailing(8) × Checkbox(3) × Tag(2) × Layout(3)，满矩阵 576，覆盖 8.3%。
  非变体属性 = Start Icon(bool)、Label(text)、Checkbox Slot(SLOT)、Icon Slot(SLOT)、Description(text)、Show description(bool)、Value(text)、Action Icon(INSTANCE_SWAP)。
- `Oreo Icon/message-circle` 5375:595：48×48 画板，内含单个 Vector 34×34（inset 7）。
- Menu Item 内的图标实例 5291:1921：20×20，Vector 被缩到 14.17×14.17（×0.4167），描边未同步缩小。
- 后置图标用的是另外两套：`Icon_Small/Chevron_Right`(16 画板)、`Icon/Check`。

---

## 改动记录

### 批 1a · 图标描边（页 `↪ lucide icon 2.0` 5223:17343）
- `Oreo Icon/*` 2159 个母版全是 48×48 画板、`strokeWeight: 3`；实例在 Menu Item 里被改成 20×20 时 Figma 只缩几何不缩描边，于是 3px 描边落在 20px 盒子里（等效 24 画板的 3.6，Lucide 默认是 2，代码里也是 2）→ 把 8291 个带描边的矢量统一设成 `1.6667`（= 20 × 2/24，正好对上代码在 20px 的渲染）。108 个纯填充矢量未动。
- 实测采样：全文件 Oreo Icon 实例 246 个，244 个是 20×20、2 个 16×16、**0 个 48×48** —— 48 只是画板尺寸，不是使用尺寸，所以按 20px 定标。

### 批 1b · Menu 家族图标体系统一（页 `❖ Menu` 4009:3332）
- 一行里混了三套图标：前导 `Oreo Icon/*`(48 画板)、后置 `Icon_Small/Chevron_Right`(16 画板)、`Icon/Check` → 后置全部换成 Oreo Icon：
  - `Menu Item` 5291:1918：8 × Chevron_Right → `Oreo Icon/chevron-right`(5305:507) @1.3333；4 × Check → `Oreo Icon/check`(5355:595) @1.6667（对应代码 `weight="bold"`）。
  - `Menu Group` 5330:1978：2 个 chevron（Right/Up）→ `Oreo Icon/chevron-right` / `chevron-up`(5305:508)。
  - `Menu` 5367:3537：4 个未继承的 Check/Chevron 实例同样换掉；其余随 Menu Item 母版自动更新。
- 旧图标的颜色绑在 `fills[0].boundVariables.color`，新图标是描边 → 逐个把变量搬到 `strokes`（例：`Color/Text/Tertiary`），没有变量的按原色回填。
- **保留未换**：`Icon/Command`、`Icon/Arrow-big-up`（在 Shortcut 组件里的键帽字形，归 Shortcuts）；`Icon/Figma`、`Icon/Notion`、`Icon/Google_Color`（品牌标，按「品牌标独立库」规则保留）。

### 批 1c · 实例描边归一化（页 `❖ Menu` 4009:3332）
- 改完母版才发现图标实例分两类：一类是「resize 过」的（描边 = 母版值），一类是「rescale 过」的（描边 = 母版值 × 盒子/48）。母版从 3 改到 1.6667 之后，前一类对了，后一类变成 0.694 过细 → 对 Menu 家族里全部 Oreo Icon 实例按 `盒子 × 2 / 24` 显式写死描边（`Oreo Icon/check` 用 2.5/24，对应代码的 `weight="bold"`），共改 339 个矢量，95 个本来就对。
- 结果核对：20px 盒 → 1.667（369 个）；16px 盒 → 1.667（16 个 check）；16px 盒 → 1.333（49 个 chevron / action）。和代码 `<Icon size="md|sm">` 的渲染一致。

### 批 3+4 · Menu 容器瘦身 + 预设独立成组件（页 `❖ Menu` 4009:3332）
- `Menu` 原本是一个组件集 5367:3537，一条 `Type` 轴挂 30 个写死内容的预设，宽度 154–629 不等；切 Type 会换掉实例尺寸并打翻 Slot 覆写，而内容本来就能用 Slot 替换，所以这条轴只是「起手模板」，不该是变体 → 把 30 个变体逐个移出组件集变成独立 COMPONENT（移出保留原 node id，42 个实例全部自动跟随，无需重新指向），空掉的组件集被 Figma 自动删除。
- `Type=Default` → 基础组件 `Menu`（5293:2276，保留 `Slot` + `Show search` 两个属性，7 个实例不受影响），留在原来的 Add-ons Container 里，并补了组件描述。
- 其余 29 个按用户要的 `Menu / X` 格式命名，逐个写了用途描述；`Composer · @ menu` → **`Menu / Mention Menu`**，`Composer · / menu` → `Menu / Slash Menu`，`Composer · Add` → `Menu / Composer Menu`，其余见下表。
- 新建 `Patterns Container`（WRAP 自动布局，755 宽）+ 克隆一份说明块标题 `❖ Menu / Patterns`，包进一个和其它行同构的 `Add-ons Container`（HORIZONTAL gap 65），追加到 Content Container 末尾（第 16 行）。

旧名 → 新名：
Context→Context Menu｜Search→Search Menu｜Sections→Section Menu｜Groups→Group Menu｜Create→Create Menu｜Add→Add Menu｜Attach→Attach Menu｜Link→Link Menu｜Sort→Sort Menu｜Theme→Theme Menu｜Project→Project Menu｜Notifications→Notification Menu｜View→View Menu｜Preferences→Preferences Menu｜Connectors→Connector Menu｜Share→Share Menu｜Insert→Insert Menu｜Commands→Command Menu｜What's new→What's New Menu｜Composer · Add→Composer Menu｜Composer · Plugins→Plugin Menu｜Composer · @ menu→Mention Menu｜Composer · / menu→Slash Menu｜Composer · Approval→Approval Menu｜Composer · Approval detailed→Approval Detail Menu｜Composer · Model settings→Model Settings Menu｜Composer · Model list→Model List Menu｜Composer · Model picker→Model Picker Menu｜Composer · Effort→Effort Menu（全部加 `Menu / ` 前缀）

## 未做
- 批 2 Menu Item 变体轴重整：只盘了现状（48 变体 / 满矩阵 576 / 覆盖 8.3%），没有动。缺口是 Checkbox=Unchecked 少 Pressed、Checkbox=Checked 只有 Default；`Checkbox` 轴改名 `Leading` 并加 `Avatar` 值需要先定设计（头像行的度量），且改名会影响 485 个实例，留给用户决策。
- 批 5 说明页重排：只加了 Patterns 这一行，没有重排整页的「基础 → 积木 → Pattern」三段结构。
- 全库图标：这次只按 20px 定标改了描边，没有做 16/20/24 尺寸档；16px 用的图标理论上仍偏粗 25%（已在 Menu 家族用实例覆写补上，库里其它地方没有）。归 P-OREO-2。

---
## 第二轮（用户批准「按推荐做」，2026-11-29）

### 批 2 前置勘察（Phase A，只读）
- Menu Item 实例使用：State Pressed 0；Trailing Value 0；Checkbox 变体实例 12（含重复 id 形式）、Tag 变体 6、Inline Right 32、Stacked + Show description 26。
- 结构：Stacked/Inline/Inline Right 三种 Text 结构；Tag 变体行高 40 是因为 Icon Slot 被拉到 20×24；Checkbox 走 SLOT `Checkbox Slot`；Tag 组件（666:3309）没有 TEXT 属性。

### 批 2 · Menu Item 重建（5291:1918）
- 轴 `State(4) × Trailing(8) × Checkbox(3) × Tag(2) × Layout(3)`，48 个变体、满矩阵 576、33 个零实例；Pressed 0 实例且代码无按下态；Layout 与 Show description 重复管描述；Inline Right 其实是尾部提示，只能配 Trailing=None；Tag 变体行高 40 → 重建为 `State(Default/Hover/Disabled) × Trailing(None/Check/Chevron/Shortcut/Switch/Value/Value Chevron/Hint/Action) × Description(None/Inline/Below)` = 81 个变体，全部存在。
- 手法：先给 48 个变体改名（保留 id，实例自动跟随，待删的给唯一 Legacy 占位值）→ 30 个保留变体就地重排成 `Text > Line(Item, Tag, Description)` → 克隆补齐 51 个 → 迁移实例 → 删 18 个 Legacy 变体。
- 属性：新增 `Show checkbox`（嵌套 Checkbox 实例，exposed，勾选态用它自己的 State）、`Show tag`（嵌套 Tag 实例，exposed）；`Description` 文本属性改名 `Description text`（避免和新轴重名）；删除 `Show description`、`Checkbox Slot`。
- Inline Right → `Trailing=Hint`：右对齐提示改绑 `Value` 文本属性，放进 Line 末尾 FILL + 单行截断；32 个实例把原描述文字搬进 Value。
- 实例迁移：checkbox 行 12、tag 行 6（含重复 id 形式）→ 基础变体 + 布尔开；Stacked + 描述开 → Description=Below（两轮共 50 次 setProperties）。
- 修了我自己引入的三个回归：① 克隆丢了 propertyReferences，51 个新变体文字不随属性 → 按图层名从 None 源变体回填 279 条引用；② 第二轮扫描把 10 个 Hint 行（原 Inline Right，Show description 是残留值）误迁到 Below → 退回 None；③ Inline 描述在 Value Chevron 旁折成两行 → 27 个 Inline 变体描述改单行截断。
- 顺带修的原有问题：Value 文字被写死 60px 宽（"Standard" 折行）→ 18 个 Value 变体改为随内容宽；Model Picker 文案错别字 "amswers" → "answers"。
- 核对：634 个实例逐个比对 Label / Description 渲染与属性值，0 不一致；Menu / Composer / Usage / Settings 四页无丢失主组件的实例。

### 批 3 · Pattern 改成包基础 Menu
- 29 个 `Menu / …` 各自抄了一份容器（圆角、阴影、内边距、Search 行），改基础 Menu 它们不会跟 → 每个改成透明包装组件，里面只有一个 exposed 的基础 `Menu` 实例，原行搬进它的 Slot；Search Menu 打开 Show search；删除各自的 `Slot` / `Show search` 属性。容器样式只剩基础 Menu 一个归属（基础 Menu 实例 7 → 69）。
- 宽度：Figma 里 HUG 父级 + FILL 行不成立，保留按内容定的固定宽，最小 180（对齐代码 `min-w-[180px]`），Create Menu 154 → 180。
- Effort Menu 有 3 个实例各自显示不同档位 → 转换后按实例回填嵌套 Effort 的 Type（Ultracode / High / Low）。

### Mention Menu · People 分组
- 顶部加 Menu Label「People」+ 3 行：Alex Kim（Image 头像）、Sam Rivera（Alpha Bet 字母头像 S，避免两人共用一张照片）、Research Agent（Agent / Nova），头像 20px 放进 Icon Slot，Description=Inline；再加一条分隔线。嵌套 Menu 取消 400 上限，完整显示（548 高）。

### 批 5 · 说明页（5359:2191）
- 文案：Overview 补「常见菜单从 Menu / … pattern 起手」；Multiple choice、Descriptions、Tags & disabled 三段改成新属性名（Show checkbox / Description = Below / Inline / Trailing = Hint / Show tag）。
- 19 条示例说明文字还写着旧名（如 "Menu / What's new"）→ 改成示例实际指向的组件名。
- 新增用法区「Mention & slash」（插入符锚定、焦点留在输入框、不高亮首行），示例为 Menu / Mention Menu。
- 母版顺序：Menu → Item → Label → Separator → Group → Header → Search → Patterns；Patterns 拆成 Structure（4）/ Product（15）/ Composer（10）三行。
- 内容长高后 Section 还是 11367、Footer 卡在内容中间 → Section 撑到 13919，Footer 移到 13839（保持原 116 间距）。
- Composer Menu 页导语改为新名（Menu / Composer Menu、Mention Menu、Slash Menu…）。

## 未做（第二轮后）
- 深色主题证据：说明页只有浅色铺陈，未截。
- 图标库 48 画板 / 尺寸档：按决策 5 不动，交图标库负责人。
- 代码侧：未动。
