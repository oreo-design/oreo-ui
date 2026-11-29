# Menu — 图标描边修正 + 变体结构重组（Figma）

- 日期：2026-11-29
- 文件：`9DedWc3BMXrLdlN44jBIFz`（🚧 Oreo Agentic UI Library, Pro version）
- 页：`❖ Menu 🚧` 4009:3332 · `↪ lucide icon 2.0` 5223:17343
- 范围：**只改 Figma**，代码未动
- 改动流水账：`figma-changes.md`（scratchpad，已并入本文）

---

## 1. 图标描边

### 问题

一行里混了三套图标体系，且前导图标明显比标签文字还重。

| 对象 | 画板 | 实测描边 | 换算到 24 画板 |
| --- | --- | --- | --- |
| `Oreo Icon/message-circle` 母版 5375:595 | 48×48 | 3.0px | 1.5（正常） |
| Menu Item 里的实例 5291:1921 | 20×20 | **3.0px** | **3.6** |
| `Icon_Small/Chevron_Right` 5291:1949 | 16×16 | ~1.3px | 2.0（正常） |
| 代码 `<Icon>`（Lucide，strokeWidth 2） | 24 viewBox | — | 2.0 |

根因：`Oreo Icon/*` 全部是 48×48 画板。实例被改成 20×20 时 Figma 只缩几何（Vector 34→14.17，正好 ×0.4167），**不缩描边**，于是 3px 的描边落进 20px 盒子，等效 3.6，是代码的 1.8 倍。

定标依据：全文件抽样 246 个 Oreo Icon 实例，**244 个是 20×20，2 个 16×16，0 个 48×48** —— 48 只是画板尺寸，不是使用尺寸。

### 改法

1. `Oreo Icon/*` 2159 个母版、8291 个带描边矢量，描边统一设为 `1.6667`（= 20 × 2 / 24）。108 个纯填充矢量未动。
2. Menu 家族后置图标换成同一套：`Icon_Small/Chevron_Right` → `Oreo Icon/chevron-right`，`Icon/Check` → `Oreo Icon/check`，`Icon_Small/Chevron_Up` → `Oreo Icon/chevron-up`。旧图标颜色绑在 `fills[0].boundVariables.color`，新图标是描边，逐个把变量搬到 `strokes`（如 `Color/Text/Tertiary`）。
3. 改完母版发现实例分两类：resize 过的（描边继承母版）和 rescale 过的（描边 = 母版 × 盒子/48，变成 0.694 过细）。对 Menu 家族全部 Oreo Icon 实例按 `盒子 × 2 / 24` 显式归一（`check` 用 2.5/24，对应代码的 `weight="bold"`），改了 339 个矢量。

核对结果：20px 盒 → 1.667（369）｜16px 盒 → 1.667（16 个 check）｜16px 盒 → 1.333（49 个 chevron / action）。与代码 `<Icon size="md|sm">` 的渲染一致。

**保留未换**：`Icon/Command`、`Icon/Arrow-big-up`（Shortcut 组件里的键帽字形，归 Shortcuts）；`Icon/Figma`、`Icon/Notion`、`Icon/Google_Color`（品牌标，按「品牌标独立库」规则保留）。

### 证据

同一节点、同一渲染尺寸、浅色主题。

**Menu Item 母版全量（5291:1918）**

| Before | After |
| --- | --- |
| ![before](before-menu-item-master.png) | ![after](after-menu-item-master.png) |

**单行 · Trailing=Chevron（5291:1942）** —— 前导图标从 3px 降到 1.667px，后置 chevron 换成 Oreo Icon

| Before | After |
| --- | --- |
| ![before](before-row-chevron.png) | ![after](after-row-chevron.png) |

**单行 · Trailing=None（5291:1919）**

| Before | After |
| --- | --- |
| ![before](before-row-default.png) | ![after](after-row-default.png) |

**单行 · Checkbox=Unchecked（5291:2074）**

| Before | After |
| --- | --- |
| ![before](before-row-checkbox.png) | ![after](after-row-checkbox.png) |

逐像素复核（1× 渲染，阈值 140）：前导图标暗像素游程 3px → 2px；后置 chevron 保持 2px/45°（≈1.33px 实际描边）。

---

## 2. 变体结构

### 问题

`Menu` 是一个组件集（5367:3537），一条 `Type` 轴挂了 30 个写死内容的预设：

- 5 个结构示范（Default / Context / Search / Sections / Groups）
- 15 个产品功能（Sort / Theme / Share / Insert / Commands …）
- 10 个 Composer 场景（Composer · Add / @ menu / / menu / Model picker …）

三个代价：变体宽度 154–629 差 4 倍，切 Type 会换掉实例尺寸；切 Type 会打翻 Slot 覆写（这个文件迁移时踩过）；三种生命周期完全不同的东西挂在同一条轴上。而内容本来就在 `Slot` 里可替换 —— 这 30 个 Type 的唯一价值是「起手模板」，不需要变体轴。

对照：Material 3 Kit 把预设放在独立的 `Menu - … Example` 组件里，Align UI 2.0 的 `Command Menu Items` 是独立组件集，Untitled UI 的 `_Command dropdown menu item` 和 `_Nav menu item card` 也是分开的。没有一个把场景预设做成容器的变体轴。

### 改法

三层：

| 层 | 内容 |
| --- | --- |
| 积木 | `Menu Item` / `Menu Label` / `Menu Separator` / `Menu Group` / `Menu Header` / `Menu Search`（未动） |
| 基础容器 | **`Menu`** 5293:2276 —— 单个 COMPONENT，`Slot` + `Show search`，带组件描述 |
| 预设 | **`Menu / …`** 29 个独立 COMPONENT，各带用途描述，放在新的 `❖ Menu / Patterns` 行里 |

迁移手法：把变体逐个移出组件集。移出后组件**保留原 node id**，42 个实例全部自动跟随，不需要 `swapComponent`，不丢覆写。空掉的组件集被 Figma 自动删除。

29 个预设（按结构 / 产品 / Composer 排序）：

```
Menu / Context Menu        Menu / Sort Menu           Menu / Composer Menu
Menu / Search Menu         Menu / Theme Menu          Menu / Plugin Menu
Menu / Section Menu        Menu / Project Menu        Menu / Mention Menu
Menu / Group Menu          Menu / Notification Menu   Menu / Slash Menu
Menu / Create Menu         Menu / View Menu           Menu / Approval Menu
Menu / Add Menu            Menu / Preferences Menu    Menu / Approval Detail Menu
Menu / Attach Menu         Menu / Connector Menu      Menu / Model Settings Menu
Menu / Link Menu           Menu / Share Menu          Menu / Model List Menu
                           Menu / Insert Menu         Menu / Model Picker Menu
                           Menu / Command Menu        Menu / Effort Menu
                           Menu / What's New Menu
```

`Composer · @ menu` → `Menu / Mention Menu`，`Composer · / menu` → `Menu / Slash Menu`，`Composer · Add` → `Menu / Composer Menu`。

斜杠命名让它们在 Assets 面板和 instance-swap 里折成一组，选起来和下拉 Type 一样方便，但各自独立尺寸、互不影响、加一个不碰其余 28 个。

`Menu / Mention Menu` 和 `Menu / Slash Menu` 的描述里写明了它们锚定插入符、打字过滤、焦点留在输入框 —— 按「输入型 picker 打字不高亮第一行」那条契约走，不是普通菜单的键盘模型。

### 证据

**新的 `❖ Menu / Patterns` 行**（6293:2674）—— before 是一条 30 值的 Type 轴（上面那个组件集已不存在，无法再截），after：

![patterns](after-patterns-row.png)

**基础 `Menu` 组件**（5293:2276，Add-ons Container 行）

![base](after-addons-base-menu.png)

**`Menu / Mention Menu`**（6249:2695，原 `Composer · @ menu`）

![mention](after-mention-menu.png)

---

## 3. 覆盖与缺口

| 检查 | 结果 |
| --- | --- |
| 图标描边 | ✅ 全库 8291 个矢量 + Menu 家族 434 个实例，均已核对数值 |
| 图标体系统一 | ✅ Menu 家族只剩 Shortcut 键帽和品牌标两类合理例外 |
| 实例不丢失 | ✅ Menu 42 个、Menu Item 485 个实例均保留原主组件 |
| 预设命名 / 描述 | ✅ 29 个全部命名 + 描述 |
| 浅色主题 | ✅ |
| 深色主题 | ❌ 未检查（Figma 说明页只有浅色铺陈） |
| 代码侧 | ❌ 未动，也未核对改后的 Figma 与代码的逐项差异 |

### 未做

- **批 2 Menu Item 变体轴重整**：只盘了现状（48 变体 / 满矩阵 576 / 覆盖 8.3%），未动。真实缺口是 `Checkbox=Unchecked` 缺 Pressed、`Checkbox=Checked` 只有 Default。把 `Checkbox` 轴改名 `Leading` 并加 `Avatar` 值需要先定头像行的度量（设计决策），且改名影响 485 个实例。
- **批 5 说明页重排**：只追加了 Patterns 一行，没有把整页重排成「基础 → 积木 → Pattern」三段。
- **图标库尺寸档**：这次按 20px 单点定标，没有做 16/20/24 三档母版。库里非 Menu 的地方若在 16px 用 Oreo Icon，描边仍偏粗约 25%。归 P-OREO-2。
- **深色主题证据**：未捕获。
