# Figma · Menu 2.0 收敛与迁移（三段接力的全程记录）

- 日期：2026-11-29
- 原始来源 URL：https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=4009-3332（文件 `9DedWc3BMXrLdlN44jBIFz`，「🚧 Oreo Agentic UI Library - Pro version」，Menu 页；说明页 section `5359:2191`）
- 分类：组件库改动记录（只改 Figma，代码未动）
- 任务脉络：同一天三个 session 接力——首发 session（14:00–17:05，撞周限额中断）→ 接棒 session（≈17:15–19:39，完成断点任务并重构）→ 收尾 session（22:10 起，只读核验现状、收编记录、合入仓库）。Figma 改动实时保存，没有代码提交对应首两段；接棒段的改动记录提交为 `3f350ca`（作者：ziye；时间：2026-11-29 19:12:47 +08:00）与 `dbf1177`（作者：ziye；时间：2026-11-29 19:39:42 +08:00），由本 PR 一并带入 main。

## 第一轮（首发 session，被限额打断前完成）

用户指令：「menu 2.0 原子也要做，把旧版本 menu 删掉，其它组件用到的替换成 2.0，名字和描述改好（不出现 2.0）」，随后补充「主组件需要有紫框（对齐 Prompt Box）」「Type 里啥都没有，希望组件能提供很多示例的 slot 内容」。

- **组件更名与描述**：新旧两套 Menu 并存、新的叫「Menu 2.0 / Menu Item 2.0」且描述还写着 copy of 1.0 → 改名 `Menu` / `Menu Item`，四个组件描述重写，596 个实例图层名同步；旧 Menu、两套旧 Menu Item 和「Menu 1.0 · Original」section 删除。
- **实例迁移**：Design / Design 100% / Usage / Settings 四页 78 个旧 Menu 容器 + 约 250 行旧 Menu Item 全部 swap 到新组件，文案、起始图标、快捷键、开关、分隔线按原值回填；迁移副作用（73 行标签带旧坐标被裁切、两个长菜单被 400 max-height 裁掉）当场修复。
- **页面组织与重复清理**：草稿收尾成正式说明页并移到 ❖ Menu 页；删除 Baseline Showcase / Composer Reference / Account Menu Reference / Template · Agent · Agent Menu 草稿及 Design 100% 页的旧 Menu Item 母版集（删前均核过零外部引用）。
- **母版紫框**：Menu 家族 7 个母版的 `#8A38F5` 统一为 Prompt Box 规格 `#9747FF`、1px 内描边、10/5 虚线、圆角 5；Effort 母版补上缺失的紫框。
- **图标语义化**：说明页 67 行示例全部从远端占位「Icon/Message」换成语义匹配的 Oreo Icon（Delete 保留红色，品牌 logo 保留）；Menu Item 全部变体与 Menu 默认行同步，新建实例不再带远端占位。

![What's new 菜单：图标换成语义匹配的 Oreo Icon 后的特写](../evidence/figma-menu-20261129/figma-session/whats-new-menu-icons.png)

- **Type 变体（断点任务，当天即被第二轮取代）**：探明「克隆默认变体加回组件集不会重复属性定义」「旧文案出在 Default 变体自身 description」之后，把说明页 19 个示例 + Composer 页 10 个示例做成 `Menu` 组件集的 30 个 Type 变体，并让两页示例指向对应 Type；临时实例验证了切 Type、Show search 开关均正常。

![Type=Default 验证实例：Auto / Use multiple models / OpenAI · Anthropic · Google](../evidence/figma-menu-20261129/figma-session/menu-default-variant-verify.png)

## 第二、三轮（接棒 session）：权威记录在任务 REVIEW

完整问题分析、改法、回归与逐项核对见 [menu-icons-variants-20261129/REVIEW.md](../../reviews/menu-icons-variants-20261129/REVIEW.md)（含 before/after 证据），此处不复述权威，只给结论：

- 30 个 Type 变体被逐个移出组件集成为独立 COMPONENT（保留原 node id，42 个实例自动跟随），按 `Menu / X Menu` 命名；`Type=Default` 回到基础组件 `Menu`（`5293:2276`，`Slot` + `Show search`）。理由：变体宽度 154–629 差 4 倍、切 Type 打翻 Slot 覆写、三种生命周期挤同一条轴；Material 3 Kit / Align UI / Untitled UI 也都把场景预设做成独立组件。
- 29 个预设从「各抄一份容器」改成透明包装 + 一个 exposed 基础 `Menu` 实例；`Menu Item` 重建为 `State(3) × Trailing(9) × Description(3)` 81 变体 + `Show checkbox` / `Show tag` 布尔；全库 Oreo Icon 描边按 `盒子 × 2/24` 归一。
- 说明页重排为 Overview → 8 个用法区 → 积木组件 → Patterns · Structure / Product / Composer 三行。

## 收尾核验（本 session，2026-11-29 22:20 实测）

- Menu 页（`4009:3332`）已无任何名为 Menu 的组件集；基础 `Menu`（`5293:2276`）描述为「The base menu surface. Drop rows … or start from a ready-made Menu / … pattern.」，属性 `Slot` + `Show search`。
- 29 个 `Menu / X Menu` 独立母版分布在说明页 Patterns 三行（`6307:3925` / `6307:3929` / `6307:3933`），与 REVIEW 所记一致；`Menu Item`（`5291:1918`）81 变体、属性含 `Show tag` / `Show checkbox`。
- 说明页 section 1261×13919，示例实例分别指向基础 `Menu`（50 个）与各 pattern 母版；页名已从「❖ Menu 🚧」摘掉 🚧（🚧 摘除只代表不施工，不作为 Done 依据）。

## Linear 同步状态

- issue OREO-45（Menu，Done）：两条「Figma 改动 · 2026-11-29」评论，分别覆盖第一轮（17:15 +08:00 发）与第二、三轮（19:12 +08:00 发）；OREO-5（Composer Menu，Done）同样两条。条目状态均未改动（Done 不回退，🔵 门禁从未出现在该页）。
- 本收尾 session 未改 Figma，无新增评论。

## 未做 / 待决策

- **Effort Ultracode 三选一仍待用户**：Composer Menu 说明页右侧的三个方案帧（[node 6212-1052](https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=6212-1052)）——A 渐变光晕 / B 有序像素渐变（接棒前首发 session 倾向 B）/ C 细线光带，未落回 Effort 组件。

![Effort · Ultracode 三个候选方案：A Gradient glow / B Pixel ramp / C Aurora line](../evidence/figma-menu-20261129/figma-session/effort-ultracode-options.png)

- 深色主题证据未截（说明页只有浅色铺陈）。
- 代码侧 `MenuItem` 未对齐新规格（description / hint / tag / action / max height），是单独任务。
- 团队库里旧 Menu / Menu Item 的 3 条发布记录要等下次发库才消失。
