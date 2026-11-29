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
