# Figma · _Message Action Item 内置 hover overlay（Tooltip / Menu）

- 日期：2026-11-29
- 来源 URL：<https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=5616-9170>（文件 `9DedWc3BMXrLdlN44jBIFz`，「🚧 Oreo Agentic UI Library - Pro version」，页 `❖ Message Actions 🔵` = `5561:4022`）
- 分类：Agent 工作流 · Figma 组件实施（只改 Figma，未改仓库组件代码）
- 代码基线：`e5457f8`（main），worktree 分支 `claude/message-item-tooltip-menu-b6989a`
- 前置：[Figma · Agent · Message 蓝点页审计](2026-11-29-figma-agent-message-audit.md)（本次改的就是该审计里 Message Actions 页的 hover 说明部分）

## 用户要求

1. `_Message Action Item` 要有两种 hover 变体：一种 hover 出 Tooltip，一种 hover 出 Menu——正好对应 Message Actions 里的 rate（Menu）和其它项（Tooltip）。
2. tooltip / menu 要**直接做进 message item 组件里**，不要再在说明页旁边摆散装示例实例。
3. 说明页里调用的 tooltip 和 menu 必须是文件里**现行**的母版，不能用已删除的。

## 现状核查（改之前）

| 对象 | 节点 | 状态 |
| --- | --- | --- |
| `_Message Action Item` | `5565:6577` | COMPONENT_SET，24×24，属性只有 `Icon#5526:0`（INSTANCE_SWAP）+ `Status`（Default / Hover / Press / Selected / Disabled），共 5 变体 |
| `Message Actions` | `5565:6586` | `Rating` × `Reading` + `Show Time`，6 变体，每个是 84×24 的行，内含 3 个 `_Message Action Item` |
| 说明页 Tooltip 示例 | 实例 `6235:435`「Tooltip · Read aloud (example only)」 | **母版 `5135:5680` 已被删除**（`parent === null`，游离母版）——证实了用户说的「现在描述页里的 tooltip 是已经删除的」 |
| 说明页 Menu 示例 | 实例 `6246:502`「Menu · Rate (example)」 | 母版 `5293:2276`，是现行基础 Menu，没问题。当时它属 `Menu` set `5367:3537`；该 set 随后在 [Menu 2.0 迁移](2026-11-29-figma-menu-2-0-migration.md)中拆掉，`5293:2276` 现为独立 COMPONENT（2026-12-09 复核） |
| 现行 Tooltip 母版 | `Tooltip` set `4870:118`（`Color=Dark` `4869:101` / `Color=Light` `4870:110`） | 在「❖ Tooltip」页 `4010:3664` |

全页 158 个实例扫描后，除页脚模板 `Footer`（`5616:9289`，全文件通用、母版同样游离）外，没有其它指向已删除母版的实例。页脚那个属于文件级模板，本次没动。

## 本次改动

### 1. `_Message Action Item` 新增 `Overlay` 变体属性

- 属性值 `None | Tooltip | Menu`，与 `Status` 组成完整网格（列 = Overlay，行 = Status；set 尺寸 390×88 → 498×511）。建成时 `Status` 有 5 个值共 15 个变体；收尾时用户删掉了 `Status=Selected`（见下文），当前是 4 × 3 = 12 个。
- overlay 用**绝对定位子层**挂进 24×24 的按钮里，所以不改变按钮占位，行里的 `Message Actions` 仍是 84×24，布局不回流。
- 位置参数对齐仓库代码里的 Base UI 定位：Tooltip `side=bottom, align=center, sideOffset=6`；Menu `side=bottom, align=start, sideOffset=4`（`src/components/menu/menu.tsx:59` 的默认 `sideOffset = 4`；仓库没有共享 Tooltip 组件，现有两处 `Tooltip.Positioner` ——`src/docs/playground/Tools.tsx:37`、`src/components/linked-documents/index.tsx:62`——都用 6）。
- Tooltip 外面套了一个 24px 宽、`primaryAxisAlignItems=CENTER` 的 `Tooltip slot` 容器，这样改写 Title 让 tooltip 变宽时仍然对准按钮中心（Figma 不允许覆写实例内子层的 x/y，固定 x 会在换文案后偏心）。
- overlay 只在 `Status = Hover / Press` 显示；`Default / Disabled` 保留同样的图层结构但隐藏，便于来回切状态时保住文案覆写。
- 两个 overlay 实例都设了 `isExposedInstance = true`，Tooltip 的 Title、Menu 的菜单项可以在外层实例面板直接改。
- Tooltip 用现行 `4869:101`（Color=Dark），默认 Title「Copy」；Menu 复制自现行 Menu 实例（Good response / Bad response 两项）。
- **图标分两个属性**：一个 INSTANCE_SWAP 属性在整个 component set 里只有一个默认值——把 Menu 列的图标换成 rate 会连带把 None / Tooltip 两列也换掉（实测：swap 任一变体的受控图层即改写 `defaultValue`，全部变体跟着变；解绑后该变体才能独立持有自己的图标，重新绑定又会被拉回默认）。所以 `Icon#5526:0` 保持默认 copy 给 None / Tooltip 两列，另加 `Rate icon#6272:0`（默认 `Oreo Icon/rate` 5526:4873）只由 4 个 Menu 变体引用。Figma 按当前变体只显示适用的那一个，所以实例面板里始终只有一个图标控件，而且从 None 切到 Menu 会自动落到 rate 图标。
- set `description` 写明：Overlay 声明这个动作 hover 时揭示什么，Tooltip 给有标签的动作（copy、read aloud），Menu 给 rate，并说明它不改变 24×24 占位、只在交互态渲染。

### 2. 取消会切掉 overlay 的裁剪

- `Message Actions`（`5565:6586`）6 个变体全部 `clipsContent = false`，否则 84×24 的行会把 item 的 overlay 切掉。
- `_Message Action Item` 的 set 自身与 12 个变体也统一 `clipsContent = false`（原来 None 列三个仍是 true，set 自身是 true 而 Disabled 行 menu 的脚印超出 set 边界）。
- `Example / Hover action`（`5616:9210`）固定高 247 且裁剪，tooltip 离底只剩 8px，换长文案或开 Show Subtitle 就会被切 → 改为不裁剪。

### 3. 说明页改用新变体，删掉散装示例

- Visibility / Hover action：read aloud 项（`I6237:539;5869:6764;5565:6626`）改为 `Status=Hover, Overlay=Tooltip`，内嵌 Tooltip 的 Title 覆写为「Read aloud」；删除散装实例 `6235:435`。
- Feedback / Tap：rate 项（`I5867:1753;5565:6625`）改为 `Status=Press, Overlay=Menu`；删除散装实例 `6246:502`。
- Visibility 说明文案改为：「…hovering an action reveals its overlay — a Tooltip label for copy and read aloud, the shared Menu for rate.」
- 图层 `5616:14654` 名字是 `Example / Hover`，渲染的标签却是「Visibility / Show time」→ 改名 `Example / Show time`。
- set 高度变化后 section 和页脚要跟着推导。当日收尾时按本页原有的 116px 间距定在 section `5616:9170` = 1134×3390、页脚 `5616:9289` y=3310（中途按 640 高的 set 算过一版 3519/3439，set 缩到 511 后页脚上方空出 245px，已重算）。

## 过程中踩到的坑

- **`component.clone()` 会丢 `componentPropertyReferences`。** 克隆出来的 10 个变体里，图标子实例与 `Icon#5526:0` 的绑定没了，实例上 `componentProperties` 仍显示正确的图标值，但渲染出来全是母版默认的 copy 图标。要手动回填 `icon.componentPropertyReferences = { mainComponent: 'Icon#5526:0' }`。
- **把绝对定位的子层挪进 auto-layout 容器后，要把它改回 `layoutPositioning = 'AUTO'`**，否则它继续用旧的绝对坐标叠加，tooltip 被多推了 30px 导致被说明页框裁掉。
- **`resize()` 会把 sizing mode 打回 FIXED**，`createAutoLayout()` 之后先 `resize` 再设 `counterAxisSizingMode = 'AUTO'`，否则高度卡在新建 frame 的默认 100。
- **隐藏子树不会即时重排**：Default / Disabled 两个 Tooltip 变体里隐藏的 slot 一直存着旧的 36px 偏移，和可见的 6px 不一致；要临时显形、重设一次再隐藏回去。
- **一个 INSTANCE_SWAP 属性对应一个全局默认值**，想让不同变体默认显示不同图标，只能再加一个属性（或者解绑，代价是那一列失去换图标的能力）。

## 证据

改前 · Visibility 区（散装 tooltip 实例挂在示例框底部，母版已删除）：

![改前 Visibility 区](../evidence/figma-message-action-item-overlay-20261129/figma-before/visibility-section.png)

改前 · 用户提供的两个 set 参考（`_Message Action Item` 当时只有 5 个 Status 变体）：

![用户参考](../evidence/figma-message-action-item-overlay-20261129/figma-before/user-reference-sets.png)

改后 · `_Message Action Item` 12 变体（列 = Overlay，行 = Status；截于删掉 Selected 之后）：

![改后组件 set](../evidence/figma-message-action-item-overlay-20261129/figma-after/message-action-item-set.png)

改后 · Visibility / Hover action（tooltip 来自 item 内部，Title 覆写为 Read aloud）：

![改后 Hover action](../evidence/figma-message-action-item-overlay-20261129/figma-after/visibility-hover-action.png)

改后 · Feedback / Tap（menu 来自 item 内部）：

![改后 Feedback Tap](../evidence/figma-message-action-item-overlay-20261129/figma-after/feedback-tap.png)

改后 · 整页：

![改后整页](../evidence/figma-message-action-item-overlay-20261129/figma-after/section-full.png)

## Status=Selected 的去向

本次建成时 `Status` 有 5 个值、共 15 个变体；收尾阶段用户在 Figma 里把 `Status=Selected` 的三个变体从 set 里删掉了（`6235:927` / `6256:532` / `6256:646`；当日是 parent 为 null 的游离母版，2026-12-09 复核时已不存在，0 个实例指向它们），确认是有意为之，不恢复。所以当前 `Status` 是 Default / Hover / Press / Disabled，set 共 12 个变体。注意这与同日上午审计那轮的记录（新增 Press / Selected / Disabled，Good / Bad response 的 thumbs 改用 Selected 表达）不一致，以本条为准。

代价：`Message Actions` 的 `Rating=Good` / `Rating=Bad` 变体里，rate 项（`5565:6609`、`5565:6616`、`6245:548`、`6245:566`）现在都是 `Status=Default, Overlay=None` + 👍 / 👎 图标，不再有选中态着色。审计里的 A5（「Good / Bad 的 thumbs 与未选中没有颜色差」）因此重新打开，选中态怎么表达要另行设计。

## 现状复核（2026-12-09）

PR 合入前用只读脚本对照了 Figma 现场。属性定义、12 个变体、两个图标属性的绑定、overlay 位置、裁剪设置、示例实例的删除都与上文一致；以下几处是 11-29 之后 Figma 里发生的变化，上文保留当日状态：

- section `5616:9170` 现为 1134×3200，页脚 `5616:9289` y=3120（比当日收尾矮 190px）。
- Visibility / Hover action 的 read aloud 项现为 `Status=Press, Overlay=Tooltip`，内嵌 Tooltip 的 Title 文本是「Read loud」（当日截图 `visibility-hover-action.png` 是「Read aloud」），疑似手误，未改，待设计确认。
- `Status=Default, Overlay=Tooltip`（`6256:482`）里的图标层 `6256:483` 名为「Oreo Icon/rate」，实际渲染并绑定的是 `Icon#5526:0` 的 copy 图标——层名待下次改文件时更正。

## 证据缺口与未做的事

- Feedback / Tap 没有留改前截图（改完才想起来截），改前状态只有结构记录：散装实例 `6246:502` 位于示例框 `(27, 56)`。
- 只截了 Figma 自身渲染（文件主题为浅色），没有深色主题对照——该 set 的颜色沿用原变体绑定，本次没有新增硬编码颜色。
- **代码侧没动。** 仓库里的 `MessageAction`（`src/components/message/message.tsx:48`）目前只是一个 ghost IconButton，既没有 Tooltip 也没有 rate Menu；Figma 现在领先于代码。要不要把 overlay 落到代码里是单独一件事。
