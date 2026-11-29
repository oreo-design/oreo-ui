# Figma 组件审计：社区现成做法调研（为 `oreo-figma-component-audit` skill 打底）

- 原分析日期：2026-11-29
- 原始来源 URL：见下表（6 个来源，1 个已失效）
- 作者／产品：社区审计清单、Figma 官方营销页、两个第三方 Claude skill、一个 Figma lint 插件、一个第三方 MCP
- 分类：规则与评测 · 工具调研（为仓库自有 skill 提炼规则，未改组件代码，未动 Figma）
- 代码基线：`e5457f8`（main，worktree 分支 `claude/figma-audit-skill-95efe5`）

## 为什么查这一圈

用户反复对 Figma 库里的组件页做同一套审查（母版与变体结构、变体属性命名、颜色/尺寸有没有绑库变量、
Auto Layout 与说明页版式、重复母版与旧版遗留、与代码实现是否一致），每次临场摸索。
把它沉淀成 `.claude/skills/oreo-figma-component-audit/` 之前，先看社区有没有现成的规则集可借。

## 实际看到了什么

| 来源 | URL | 日期 | 它给了什么 |
| --- | --- | --- | --- |
| Lenka Studio，Figma 审计工作流 | https://lenkastudio.com/blog/how-to-build-design-system-audit-workflow-figma | 文章署 2026-08-27 | 9 步流程（冻结库 → 母版盘点 → 用量统计 → detached 与裸值 → 变量覆盖 → 变体完整性 → 优先级 backlog → 记录 → 合并发布）；变体态清单 Default / Hover / Focused / Disabled / Error / Loading；按使用帧数分优先级；零使用量母版是删除候选 |
| Design Lint 插件 | https://github.com/destefanis/design-lint | README 无日期（页面显示 137 commits / 520 stars） | 按 fill / text / effect / stroke / radius 分类检查，按节点类型分别处理（TEXT 跑 type+fills+effects+strokes，FRAME 只跑 fills/effects/strokes，GROUP 与 slice 跳过），跳过锁定层；默认只查「没用 style 的图层」；默认 radius 白名单 `[0,2,4,8,16,24,32]` |
| Figma Console MCP | https://figma-console-mcp.southleft.com/ | 页面版本 2.3.1，changelog 指向 2026-11-26 | 健康度分六类（Naming & Semantics / Token Architecture / Component Metadata / Accessibility / Consistency / Coverage）；parity 检查对比 color / spacing / typography / tokens / component API / accessibility，严重度 major / minor / info |
| `pm-claude-skills` 的 figma-component-audit skill | https://raw.githubusercontent.com/mohitagw15856/pm-claude-skills/main/plugins/pm-figma/skills/figma-component-audit/SKILL.md | 无日期 | 输出结构：10 分制评分 → 命名问题（每条带 before/after）→ 覆盖缺口表 → 变体完整性矩阵 → 按 impact-to-effort 排的修复计划；反模式「别只审视觉，要审交互态与可访问性」、发现分 Critical / Major / Minor |
| skill.design，figma-design-system-auditor | https://skill.design/skills/figma-design-system-auditor | 无日期，站方自述为社区起步模板、as-is | 四步：对照清单划范围 → token 遵从度 → 一致性与可访问性（WCAG 2.2 AA、键盘、ARIA）→ 按严重度出报告，每条引用被违反的规则 + current vs expected + 修法 + 复审周期。模板里的 inventory 是占位符，要自己填 |
| Figma，AI design system audit | https://www.figma.com/solutions/ai-design-system-audit/ | 无日期（抓取内容末尾被截断） | 营销页，没有固定规则清单。FAQ 列的范围：component usage and detachment、color and typography consistency、spacing patterns、token application、variant coverage；建议月度或季度跑 |
| Designilo，审计既有 Figma 文件 | https://designilo.com/2025/07/10/from-chaos-to-consistency-how-to-audit-your-existing-figma-files-and-align-them-with-your-design-system/ | URL 署 2025-07-10，**未能确认** | **域名已停放**（"This domain may be for sale."），无正文。搜索结果摘要里引的「重复母版 / 被覆写的变体 / 用本地填充代替 token」只有摘要，没有原文可核 —— 不作为依据 |

另外核过：Figma MCP 自带的 skill 只有 figma-use、figma-generate-design、figma-generate-library、
figma-code-connect、figma-use-figjam、figma-generate-diagram、figma-design-to-code，
**没有审计类 skill**。所以没有官方现成件可直接套。

## 采纳与不采纳

采纳进 [audit-checklist.md](../../../.claude/skills/oreo-figma-component-audit/references/audit-checklist.md) 的：

- 按类别分组 + 按严重度排序的发现结构，每条带证据与「建议最终态」（与仓库 2026-11-29 审计已有的
  `问题｜证据｜影响｜优先级｜建议最终态` 五列一致，社区做法只是印证）。
- 交互态清单要显式列出并逐项核对（Lenka、pm-figma、skill.design 三家一致）。
- parity 的对比维度（颜色 / 间距 / 字体 / token / 组件 API）—— 对应清单的 I 组。
- 「别只审视觉」「detached 与缩放拷贝算问题」「零使用量 / 重复母版是清理项」。

**没有采纳**，理由记在清单的来源表里：

- **百分比与阈值**：hardcoded 层 <5%、token coverage >80%、健康度 84/100、10 分制评分。
  单组件审计里没有意义，而且 Lenka 的阈值与「返工降 30–50%」是作者自述的「内部数据」，无来源。
  用严重度分组代替打分。
- **占位规范值**：skill.design 模板里的 4px 栅格、12/14/16/20/24/32 字阶、44×44 触控区；
  Design Lint 默认 radius 白名单。本库有自己的 `Space/*`、`Radius/*` 与文字样式阶梯，照搬会误判。
- **PascalCase 命名约定**（pm-figma）：本库现状是 `❖ 组件名` 页 + `_` 前缀私有原子，另一套。
- **间距刻度检查**：Lenka 的文章称 Design Lint 查「不在刻度上的间距」，但 Design Lint 的 README 里
  没有这条。标为未核实；清单的 D5 依据是本库自己的 `Space/*` 变量，不是这条二手说法。

真正的规则主体来自仓库自己的实践，不是上面这些来源：
[2026-11-29 Agent · Message 审计](2026-11-29-figma-agent-message-audit.md) 的 S1–S6 / M1–M6 /
A1–A8 / F1–F7、库内 **📖 Contribution Workflow** 页（`4568:45`）的检查维度与交付清单、
以及个人 skill `ui-consistency-review` 的 review-contract。

## 产出

`.claude/skills/oreo-figma-component-audit/`：

- `SKILL.md` —— 触发条件（中英双语）、只读硬规则、七步流程（解析 URL → `create_session` →
  `get_metadata` 摸结构 → `get_screenshot` 看渲染 → 读属性与绑定 → 对代码 → 按严重度出报告 → 交接）。
- `references/audit-checklist.md` —— 唯一规则清单，9 组 62 条（A 母版与页面组织 7 / B 变体轴与属性命名 7 /
  C 状态覆盖 8 / D 变量与 token 绑定 8 / E Auto Layout 与几何 7 / F 组件复用 5 / G 说明页版式 7 /
  H 文案与描述 4 / I Figma↔代码一致性 9）。文末只记「规则来自哪里」与明确不采纳的三类，
  社区来源的逐条取舍留在本文，不在清单里复述。
- `references/mcp-pitfalls.md` —— 14 条读取坑 + 定位页的小片段 + 一段实跑过的只读读取脚本。

## 证据与验证限制

- **脚本实跑过两轮**（只读，无写操作）：2026-11-29 在 Pro 文件 `9DedWc3BMXrLdlN44jBIFz` 的
  Message 集 `5838:6297`（67 节点）与 `_Message Bubble` `5851:6408`（7 节点）上跑完
  `references/mcp-pitfalls.md` 的全部 API 路径，零报错。读数佐证 Message 16/16 填充绑本地 `Theme`、
  0 remote、0 裸值，与上一份审计一致；62 处标量绑定命中；Theme 集模式为 `Oreo` / `Dark Oreo`。
- **派了两个独立子代理审查（API 正确性 / 可执行性与触发）。实测推翻与采纳的结论：**
  - 一条旧记录被实测推翻：记忆里「在变体 COMPONENT 上读 `componentPropertyDefinitions` 会抛错」，
    两次在变体 `5838:6298`（已确认 `parent.type === 'COMPONENT_SET'`）上读**都没抛**，返回父集 11 个键。
    审查代理按 Figma 文档与论坛主张这里应当抛错，但实测优先 —— pitfalls 第 4 条两种行为都记下，
    并要求读在 COMPONENT_SET 上加 `try/catch`。
  - 实测确认的真错并已修：`JSON.stringify({v: figma.mixed})` 返回 `{}`，所以 `cornerRadius` /
    `strokeWeight` 这类 `number | mixed` 字段不守卫就会把「四角各异」读成「没有半径」；
    渐变的变量别名在 `gradientStops[j].boundVariables.color`，原脚本会把绑了变量的渐变报成未绑；
    标量键只列了 9 个导致 62 处绑定全读不到；节点级 `visible` / `opacity` 没读，隐藏层的填充会被
    算进「可见颜色处数」的分母。
  - 文档核对后修掉的事实错误：`figma.createAutoLayout()` 这个 API 不存在（E3 改为只描述白底默认值）；
    `getInstancesAsync()` 只统计本文件内实例，已发布被外部消费的母版同样返回 `[]`（A2 补了这条边界）；
    `get_design_context` 不是 `get_metadata` 超时的轻量替代，且调用前必须先载入 `/figma-design-to-code`；
    `get_screenshot` 默认只给短时 URL + curl 指令、`maxDimension` 默认 1024（会把 1261 宽的说明页压糊）。
  - D8 原本写「只读审计不切模式，结论以绑定为准」，与 pitfalls 要求的逐模式核对自相矛盾。
    实测 `valuesByMode` 与 `resolveForConsumer(node)` 都是只读可用的，已改为：逐模式取值可查实，
    只读做不到的只有暗色截图。
  - `absoluteTransform` 在非当前页陈旧这条只是现场观察、文档没写，已降级标注；同时补了文档化的真限制
    （`dynamic-page` 下非当前页要先 `page.loadAsync()`，`loadAllPagesAsync` 本环境不支持）。
  - 可执行性缺口已补：链接通常指 section 而半数规则挂在 PAGE 上（补了沿 `.parent` 走到 PAGE 的片段）；
    代码对应物改为走 `src/lib/catalog.ts` 索引，四部分规则指向 `src/lib/component-rules.ts`；
    headless 指路改对（本仓库无 Playwright，借 npx 那份；5199 常被别的 worktree 占，必须 `--strictPort`
    或换端口，不借用）；Contribution Workflow 不再写死 `4568:45`；发现编号改用两字母以上页前缀，
    避免与清单的 A–I 分组撞号。
- 未验证：skill 的触发准确率没有跑 eval。清单 62 条里只有被 2026-11-29 那次审计实际用到的那部分有现场
  证据，其余来自记忆笔记、文档核对与社区来源，属于待下次审计检验的假设。
- 未验证：Designilo 那条来源的正文内容（域名已停放），不作为任何规则的依据。
- 本次没有改组件代码、没有写 Figma、没有同步 Linear（审计 skill 默认只读，本次只跑了读取脚本）。

## 后续修订

- 2026-11-29：首版，含两轮独立审查后的修订（上节逐条记录）。
  清单按实际审计补充；社区来源的取舍留在本文，新增来源时追加，旧判断保留。
