# Figma · Ledger 组件审计与两份方案（变体结构 / 展示面板）

- 原分析日期：2026-11-29
- 原始来源 URL：https://www.figma.com/design/9DedWc3BMXrLdlN44jBIFz/?node-id=6068-15761（文件 `9DedWc3BMXrLdlN44jBIFz`，「🚧 Oreo Agentic UI Library - Pro version」，页 `❖ Ledger 🔵` → 子页 `↪ Design @Yiqi`）
- 作者／产品：Oreo UI Figma 库，Agent · Message 分组下的 Ledger 组件（Design 署名 @Yiqi）
- 分类：Agent 工作流 · 设计评审（**只读，本次未改 Figma 一个字，未改组件代码**）
- 代码基线：`e5457f8`（main，worktree 分支 `claude/ledger-figma-audit-d0b46d`）
- 关联记录：[2026-11-29 Agent · Message 蓝点页审计](2026-11-29-figma-agent-message-audit.md)（当时 Ledger 两页都是空画布，记作 L1；本次内容是那之后新建的）

---

## 1. 审计范围与依据

页 `❖ Ledger 🔵`（`6068:15760`）本身仍是空画布；全部内容在子页 `↪ Design @Yiqi`（`6068:15761`），画布上有两个顶层对象：

| 对象 | node | 性质 | 位置 |
| --- | --- | --- | --- |
| `Ledger · Components` | `6220:20440` | 普通 frame，装 7 个母版集 | x=4148，**在说明 section 之外** |
| `Ledger · Use cases` | `6227:22991` | section，说明页（Main Frame + Footer 实例） | x=2792 |

7 个母版集：

| 母版集 | node | 变体轴 | 变体数 | 变体之外的属性 |
| --- | --- | --- | --- | --- |
| `Ledger/Icon button` | `6220:20441` | `State: Default / Hover` | 2 | `Icon`（实例替换） |
| `Ledger/Transcript bubble` | `6220:20446` | `Role: User / Agent` | 2 | 文本属性 ×1 |
| `Ledger/Voice chat` | `6220:20451` | `State: Collapsed / Hover / Live / Expanded / Empty / Recording` | 6 | 无 |
| `Ledger/Event` | `6220:20540` | `Type: Tool call / Tool failed / Node transition / Transfer / Human takeover / Keypad / Compliance passed / Compliance blocked / Calling hours / Model fallback / Knowledge base / Call ended / Hidden events` | 13 | 无 |
| `Ledger/Participant chip` | `6220:20606` | `Count: 1 / Group` | 2 | 无 |
| `Ledger/Participant event` | `6220:20613` | `Type: Joined / Group joined / Handoff` | 3 | 无 |
| `Ledger/Event detail` | `6220:20630` | `Type: Tool call / Compliance blocked` | 2 | 无 |

说明 section 的 Content Container（`6227:23005`）结构：Top Section → `Heading/Fundamentals 基础用法` → 3 个 Row → `Heading/Advanced 进阶场景` → 5 个 Row → `Footer`（里面是「Ledger components」清单）。

依据：
- 文件自身的「📖 Contribution Workflow」（`4568:45`）步骤 03 的输出格式「问题｜证据与节点｜影响｜优先级｜建议最终态」与检查维度（default / hover / press / focus-visible、selected / disabled、数据与 AI 场景态、variant / size / 图标 / 主题 / 文字长度、窄屏 / 键盘 / 减少动态效果）。
- 版式与命名对照：「📋 Component Template」页 `Template` section（`5222:7645`）与已改完的 `❖ Message Actions`（`5616:9170`）。
- 图标规范对照：lucide icon 2.0 页的「Sizing Rules · Before & After」（`5243:414`）。
- 变量对照：本文件 Theme 变量集（`Color/*`、`Space/*`、`Radius/*`、`Label/*`、`Body/*`）。

方法：`get_metadata` 读结构 + `get_screenshot` 看渲染 + `get_variable_defs` 核变量绑定 + `get_design_context` 读精确的层级／尺寸／颜色绑定／主组件名。图标笔画粗细是直接下载导出的 SVG 量路径宽度得到的，不是目测。

---

## 2. 实际看到了什么

### 2.1 七个母版集总览

![Ledger · Components 全部 7 个母版集](../evidence/figma-ledger-20261129/figma/ledger-components-all.png)

### 2.2 Ledger/Event（13 个 Type，一行一条）

![Ledger/Event 13 个变体](../evidence/figma-ledger-20261129/figma/event-set.png)

- 结构统一：`Trigger`（pill 容器，Auto Layout，gap 4，px 10 / py 4，radius `radius-full`，**overflow clip**）→ `Icon` 16×16 + `Label` + `Meta`。
- 字号 12 / 行高 16，字体 **Inter**（`12pt/regular`），Label 绑 `Color/Text/Secondary`，Meta 绑 `Color/Text/Tertiary`；`Tool failed` / `Compliance blocked` 的 Label 绑 remote 的 `Status/Error`（#f54a45）。
- `Human takeover` 是唯一带参与者 pill 的一条（`6220:20563` 是 `Ledger/Participant chip` 实例），行高 44 而非 40，左 padding 6 而非 10。
- `Hidden events`（Show 4 system events）没有 Icon，尾部挂一个 14×14 的 chevron。
- **没有任何文本属性**：Label / Meta 只能双击进组件覆写。

### 2.3 Ledger/Participant chip 与 Participant event

![Ledger/Participant chip：Count=1 / Count=Group](../evidence/figma-ledger-20261129/figma/participant-chip-set.png)

![Ledger/Participant event：Joined / Group joined / Handoff](../evidence/figma-ledger-20261129/figma/participant-event-set.png)

- chip = `Avatar`（16×16，`Avatar Stack Item` 实例）+ `Label`；底色 `Color/Bg/Subtle`（#0000000d）**写死在 Default 上**，radius 999 是裸值，gap 3 / pl 2 / pr 3 / py 2 全是裸值。
- 只有 `Count` 一个轴，**没有任何状态轴**，所以现在没有「默认无底、hover 才有底」的表达方式。
- `Participant event / Handoff` = chip + 12×12 箭头 + chip + Meta；`Ledger/Event / Human takeover` = chip + 「took over from」+ chip + Meta。**两个母版集各做了一遍「交接」。**

### 2.4 Ledger/Voice chat（6 态）

![Ledger/Voice chat 六个状态](../evidence/figma-ledger-20261129/figma/voice-chat-set.png)

- Collapsed / Hover / Live 是单行 pill；Expanded / Empty / Recording 是卡片（Header + Transcript）。
- Header（`6220:20469`）= `Leading`(More 24) + `Title`(`Icon/audio-lines` 16 + Label + Duration + Rate 组两个 24) + `Trailing`(Close 24)，底部 0.5px `Color/Border/Subtle` 描边。
- **`State=Recording` 和 `State=Expanded` 的子树逐层一致**（`6220:20508` vs `6220:20468`：同样的 Header、同样 5 行 Row/User · Row/Agent、同样的 Scroll fade），而它自己的组件描述写的是「Recording adds a playback bar (play, scrubber, time, copy transcript)」—— **描述里的播放条根本不存在**。
- Expanded / Recording 固定高 272，Transcript 固定高 232，第 5 个气泡被硬切一半（截图里「Perfect. Book a table for two at 10」只剩上半截）。

### 2.5 Ledger/Event detail

![Ledger/Event detail：Tool call / Compliance blocked](../evidence/figma-ledger-20261129/figma/event-detail-set.png)

- Header 的 `Leading / Title / Trailing` 三段结构和 Voice chat 一模一样，但是**另抄了一份**，不是共用母版。Tool call 的 Trailing 多一个 copy 图标。
- 只覆盖 13 个 Event Type 中的 2 个。

### 2.6 说明 section

![Top Section（Overview）](../evidence/figma-ledger-20261129/figma/usecases-top-section.png)

![Row/Timestamp 时间戳](../evidence/figma-ledger-20261129/figma/usecases-row-timestamp.png)

![Row/Agent transfer 转接](../evidence/figma-ledger-20261129/figma/usecases-row-agent-transfer.png)

![Footer「Ledger components」清单](../evidence/figma-ledger-20261129/figma/usecases-footer-inventory.png)

section 里的实例统计（`6227:22991` 子树）：

| 实例 | 次数 | 说明 |
| --- | --- | --- |
| `Ledger/Event` | 33 | 主体 |
| `Ledger/Participant event` | 16 | 主体 |
| `Ledger/Voice chat` | 13 | 主体 |
| `Ledger/Event detail` | 4 | 主体 |
| `Collapsed run` | 14 | **不在 7 个母版集里**，母版 `6068:16113` 取不到 |
| `Chips` | 17 | 全部 hidden，Prompt 模板残留 |
| `lucide/bot` | 14 | 全部 hidden，Prompt 模板残留 |
| `Avatar` | 9 | 上下文道具 |
| `Ledger/Transcript bubble` | 2 | 只出现在 Footer 清单里 |
| `Ledger/Icon button` | 2 | 只出现在 Footer 清单里 |
| `Message` / `_Message Bubble` | **0** | — |

并且：section 子树里有 **17 份 `Free/Prompt` + 17 份 `Free/_Prompt Box`** 的脱离拷贝，266 个 frame 里 **121 个叫 `Frame 2147xxxxxxx`**（45%）。所有看起来像「消息气泡」的东西（黑色用户气泡、带尾巴的 `Vector 82`、灰色 Agent 气泡、头像 + 名字），都是从 Prompt Box 脱离出来的手搭图层，不是 `❖ Message` 实例。

### 2.7 图标到底来自哪几套

| 用在哪 | 主组件名 | node | 这个文件里能不能取到 | 已发布库里有没有 |
| --- | --- | --- | --- | --- |
| Voice chat 标题 | `Oreo Icon/audio-lines` | `6071:18687` | ✅ 能（48×48 COMPONENT） | 本地未发布 |
| Event 11 条 + Header 的 ···、👍、👎 | `Icon / Wrench`、`Icon / TriangleAlert`、`Icon / GitBranch`、`Icon / ArrowRightLeft`、`Icon / Grid3x3`、`Icon / ShieldCheck`、`Icon / ShieldX`、`Icon / Clock`、`Icon / Cpu`、`Icon / BookOpen`、`Icon / PhoneOff`、`Icon / EllipsisHorizontal`、`Icon / ThumbsUp`、`Icon / ThumbsDown` | `6073:22327`–`6073:22364` | ❌ 取不到 | ❌ 搜不到 |
| Header 关闭、Hidden events / Voice chat hover 的 chevron | `Icon / X`、`Icon / ChevronDown` | `5098:1188`、`5098:2263` | ❌ 取不到 | ❌ 搜不到 |
| Participant chip 的头像 | `Avatar Stack Item` | `6073:25091` | ❌ 取不到 | ❌ 搜不到 |

对照组：同一方法下 `Oreo Icon/audio-lines`（`6071:18687`）和 `Message Actions` 母版集（`5565:6586`）都能正常取到，说明不是工具够不着，而是这些 id 不落在本文件的任何一页上。

笔画实测（下载导出 SVG 量路径宽度，都是 16×16 viewBox 的 outline）：

| 图标 | 来源 | 16px 下的笔画 |
| --- | --- | --- |
| `Oreo Icon/audio-lines` | Oreo Icon（48 框 / stroke 3 规范） | **1.00px** |
| `Icon / X` | 另一套 | **1.333px** |
| `Icon / ArrowRightLeft` | 另一套 | **1.333px** |

也就是说 Ledger 行里那 15 个图标比 Oreo Icon **粗 33%**，而且它们和唯一一个 Oreo Icon（audio-lines）并排出现在同一个 Header 里。

颜色也分家：

| 位置 | 绑定 | 值 |
| --- | --- | --- |
| Event / Participant event 行内图标 | `Color/Text/Tertiary` | #8a8a8a |
| Header 的 ···、👍、👎、✕（`Ledger/Icon button` 里的 Icon） | `Color/Text/Primary` | **#000000** |
| Event detail / Voice chat 子树里另有 | remote `Icon/Primary` | **#172131** |

---

## 3. 问题清单（问题｜证据｜影响｜优先级｜建议最终态）

优先级：**P0** = 阻塞，必须先决策或先修；**P1** = 必须改；**P2** = 可选优化。

### 3.1 母版归属与依赖（P0 / P1）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| D1 | Ledger 依赖的 17 个主组件不在本文件任何一页上，也不在任何已发布库里：16 个图标（`6073:22327`–`6073:22364`、`5098:1188`、`5098:2263`）+ `Avatar Stack Item`（`6073:25091`） | `get_metadata` / `get_screenshot` 对这些 id 全部返回 invalid node selection；`search_design_system` 查 `EllipsisHorizontal`、`Avatar Stack Item` 均空；对照组 `6071:18687`、`5565:6586` 正常返回 | 这些母版改不了、文档不了、发布不了；库一旦发布，使用方拿到的是指向幽灵母版的实例 | **P0** | 先在 Figma 里确认它们的真实归属（选中实例看右栏库来源 / Assets 面板）。确认是遗留的本地母版就按 D2 全部换成 `Oreo Icon/*` 与库内 Avatar stack |
| D2 | 同一个组件里混了两套图标：15 处用取不到母版的 `Icon / *`，只有 1 处用 `Oreo Icon/audio-lines` | 2.7 表；`Ledger/Voice chat` Header `6220:20469` 里 audio-lines（Oreo）和 ThumbsUp / X（另一套）并排 | 粗细差 33%，视觉不统一；也就是你说的「图标太抢眼」 | **P0** | 16 个图标全部换成 `Oreo Icon/*`（映射见 4.6）；Oreo Icon 缺的按 lucide 2.0 的 48 框 / stroke 3 规则补，不要反过来迁就旧集 |
| D3 | `Collapsed run`（`6068:16113`）被用了 14 次，但不在 `Ledger · Components` 里，命名也没有 `Ledger/` 前缀，母版同样取不到 | 实例统计见 2.6；`Example/Timestamp` 的两条分别是它的两种用法 | 说明页第一节「Timestamp 时间戳」讲的东西，在 Ledger 的母版清单里根本没有 | **P0** | 确认它的归属：要么并入 Ledger（见 4.3 的 `Ledger Collapsed`），要么明确它属于 ❖ Message 并在 Ledger 页只作为上下文引用 |
| D4 | 母版集停在 section 外面的游离 frame `Ledger · Components`（`6220:20440`，x=4148），而模板要求母版放在 Content Container 底部的 `Footer` 区 | 对照 `Template`（`5222:14869` / `5222:14991`）与 `❖ Message Actions`（`5616:9280` / `5616:9283`，里面直接放 `_Message Action Item` 和 `Message Actions` 两个母版集） | 说明页滚到底看不到母版，审阅与交付都要两头跳 | P1 | 把 7（或重组后的 N）个母版集搬进 section 底部，一个母版一个 `_<组件名>` frame，删掉游离 frame |
| D5 | 命名不合库里的习惯：库内是 `Message Actions` / `_Message Action Item`（公开件裸名、私有原子加 `_`），Ledger 全用 `Ledger/xxx` 斜杠前缀 | `5565:6586`、`5565:6577` vs `6220:20441`…`6220:20630` | Assets 面板里会多出一层 `Ledger` 文件夹，和其它组件不是一个层级体系 | P1 | 公开件：`Ledger Row`、`Ledger Participant Row`、`Ledger Card`、`Ledger Voice Chat`；私有原子：`_Ledger Participant Chip`、`_Ledger Card Header` |

### 3.2 变体结构（P1）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| V1 | `Ledger/Participant chip` 只有 `Count` 轴，**没有状态轴**，灰底写死在默认态 | `6220:20606` 只有 `Count=1` / `Count=Group`；填充 `Color/Bg/Subtle` 挂在两个变体自身 | 你要的「默认无底色、hover 才有」现在无法表达 | **P1** | 加 `State: Default / Hover`（可点的话再加 Press / Focus）；Default 填充设为无，Hover 才上底色。盒模型两态保持一致，避免 hover 位移（见 4.1） |
| V2 | `Ledger/Event` 把 13 个业务语义做成 13 个变体，但 13 个变体的结构完全相同（Icon + Label + Meta），只有图标、文案、色调不同 | `6220:20540` 下 13 个 symbol，`get_design_context` 显示它们共用同一份 Trigger / Icon / Label / Meta 布局 | 新增一种事件要加一个变体；33 个实例的文案只能双击进去改；语义被锁死在设计稿里，代码侧无法参数化 | **P1** | 折成 `Ledger Row`：变体轴只留 `Tone: Neutral / Warning / Error` × `State: Default / Hover`（6 个），图标走实例替换、文案走文本属性、Meta 走文本 + 布尔。13 个 Type 改成说明页上的预设示例 |
| V3 | 全部 7 个母版集里，只有 `Ledger/Icon button` 有实例替换属性、只有 `Ledger/Transcript bubble` 有文本属性；Event / Voice chat / Participant 系列**一个属性都没有** | `get_design_context` 得到的 props：`LedgerEvent{type}`、`LedgerVoiceChat{state}`、`LedgerParticipantChip{count}` | 右栏改不了任何文案，全部要钻进实例覆写；说明页 66 个实例都是这么堆出来的 | **P1** | 每个公开件至少给：`Label`（文本）、`Meta`（文本）、`Show meta`（布尔）、`Icon`（实例替换）；Participant 行给 `Participant`（实例替换到 chip） |
| V4 | 「交接」这件事在两个母版集里各做了一遍，语法还不一样：`Event / Human takeover` 是「Linh took over from Ava」，`Participant event / Handoff` 是「Ava → Linh」 | `6220:20561` vs `6220:20624` | 同一个业务概念两个归属，用的人不知道该拿哪个 | P1 | 归到 `Ledger Participant Row` 一个组件，用 `Type` 或文本属性区分措辞；`Event` 里删掉 Human takeover |
| V5 | `Participant event / Group joined` 只和 `Joined` 差在 chip 的 `Count=Group`，却单独做了一个 Type | `6220:20619` vs `6220:20614` | 变体数被 chip 的属性重复放大 | P2 | 删掉 `Group joined`，改由嵌套 chip 的 `Count` 属性控制 |
| V6 | `Hidden events`（Show 4 system events）是个展开控件，不是一条事件，却和 12 条事件挤在同一个 `Type` 轴上；它和 `Collapsed run` 是同一件事（把若干条折成一行） | `6220:20602`（无 Icon、尾部 chevron）与 `Collapsed run` 的描述「A run of older messages folded into one line」 | 语义混在一个轴里；同一个交互两个实现 | P1 | 从 `Type` 轴移出，和 `Collapsed run` 合成一个 `Ledger Collapsed`（`Kind: Run / Timestamp / Hidden events`） |
| V7 | `Ledger/Voice chat` 的 `State` 轴把「hover 反馈」和「展开形态」混在一个轴上（Collapsed / **Hover** / Live / Expanded / Empty / Recording）—— 和 Message Actions 上一轮刚拆掉的 `State` 轴是同一个毛病 | `6220:20451`；对照 Message Actions 已改为 `Rating × Reading` | 以后要加「Live 的 hover」就得再加变体，组合爆炸 | **P1** | 拆成两个组件：`Ledger Voice Chat`（行形态，`State: Default / Hover / Live`，建在 `Ledger Row` 上）+ `Ledger Voice Chat Card`（卡片形态，`State: Transcript / Empty / Recording`） |
| V8 | 缺状态：Event / Participant event / Event detail / Participant chip 全系列没有 hover（尽管 `Ledger/Event` 的组件描述白纸黑字写着「Hover shows the same pill fill + chevron」）；全系列没有 focus-visible；Icon button 只有 Default / Hover，没有 Press / Disabled | 各母版集变体清单；`Ledger/Event` 描述文本 | 描述承诺的态没做出来，代码实现时只能自己发明 | **P1** | 每个可点原子补 Default / Hover / Press / Focus；不可点的（纯展示行）就在描述里写明不可点 |
| V9 | `Ledger/Transcript bubble` 是 `❖ Message` 气泡的第二份实现，参数还对不上 | `6220:20446`：radius **18 裸值**、padding 12/8 裸值、14px 裸值、**Inter**；`_Message Bubble`（`5851:6408`）：radius 24 绑 `Radius/Container`、padding 16/10 绑 `Space/x8`、`Body/Large` **Mona Sans** | 库里有两种气泡，字体都不一样 | **P1** | 删掉 `Ledger/Transcript bubble`，Voice chat 卡片里改用 `❖ Message`（`Emphasis=True/False`，无头像无名字）。若 24 的圆角在紧凑转写里太大，给 `_Message Bubble` 加 `Size: Default / Compact`，不要留第二个气泡组件 |
| V10 | `Ledger/Icon button` 是库内 `Icon Button`（`716:2678`，本库已发布）的第三份实现 | `6220:20441` 24×24 / radius `radius-md` / hover `fill/Nav-Hover`；`search_design_system` 查到本库 `Icon Button` component_set | 同一个 ghost 图标按钮三套尺寸与圆角 | P1 | 删掉，改用 `❖ Icon Button`。如果它没有 24 尺寸或 ghost 样式，去给 `❖ Icon Button` 加，而不是在 Ledger 里另起一个 |
| V11 | Voice chat Header 和 Event detail Header 是两份手抄的相同结构（Leading / Title / Trailing） | `6220:20469` 与 `6220:20654` 层级一致 | 改一处要改八个变体 | P1 | 抽出 `_Ledger Card Header`，用布尔属性控制 `Show more / Show rate / Show copy / Show close`，Voice chat 卡片和 Event detail 都嵌它 |

### 3.3 图标与视觉重量（P0 / P1）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| I1 | 行内图标笔画 1.333px，比 Oreo Icon 同尺寸粗 33% | 导出 SVG 实测：`Icon / X`、`Icon / ArrowRightLeft` 1.333px vs `Oreo Icon/audio-lines` 1.00px（均 16×16 viewBox） | 12px 文字旁边挂 16px / 1.33 笔画的图标，重心全压在图标上 —— 你说的「太大太抢眼」 | **P0** | 换 Oreo Icon（笔画自动降到 1.0），同时把行内尺寸从 16 降到 14（笔画 0.875，和现有的 14px chevron 对齐）。见 4.6 的决策点 |
| I2 | 行内图标尺寸三种并存：16（Event / Voice chat 标题）、14（chevron ×2）、12（Participant event 的箭头） | `6220:20558`=16、`6220:20462`=14、`6220:20605`=14、`6220:20627`=12 | 同一行里的符号大小没有规律 | **P1** | 定一条规则：行内图标统一 14；表示方向的小连接符（→）12；按钮内 16 |
| I3 | 头部图标是纯黑 `Color/Text/Primary`（#000），行内图标是 `Color/Text/Tertiary`（#8a8a8a）；另外还有一处 remote `Icon/Primary`（#172131） | `get_variable_defs` on `6220:20441` / `6220:20630` / `6220:20451` | 头部那条栏比它要服务的流水还抢眼 —— 你说的「头部图标也不和谐」 | **P0** | 头部图标默认改 `Color/Text/Tertiary`，hover 升到 `Color/Text/Secondary`，按下／激活才到 `Color/Text/Primary`；`Icon/Primary` 一律改绑本地 Theme |
| I4 | 头部按钮 24×24 / radius `radius-md`(8)，库内 `_Message Action Item` 是 24×24 / radius 6 | `6220:20441` vs 上一轮审计记录的 Message Actions | 同样是消息旁的 ghost 图标按钮，圆角两个值 | P2 | 随 V10 一起统一到 `❖ Icon Button` 的取值 |

### 3.4 变量绑定与版式（P1 / P2）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| T1 | 大量 remote 变量混进来，不跟随本文件 Theme 的 Oreo / Dark Oreo 模式：`text/xs/font-size`、`text/xs/line-height`、`12pt/regular`、`line height/12`、`line height/14`、`Body/Medium`、`radius-md`、`radius-full`、`fill/Nav-Hover`、`fill/Gray`、`bg/body`、`border/Divider`、`border/Default`、`border-width/w-100`、`Icon/Primary`、`Status/Error`、`Status/Error-bg`、`text-sm`、`font/family/font-sans`(**Geist**)、`font/line-height/leading-5`、`font/weight/font-normal`、`text-sm/leading-normal/normal` | `get_variable_defs` on `6227:22991` 与 `6220:20440` | 切 Dark Oreo 时这些节点不动；Ledger 会和库里其它组件对不上 | **P1** | 全部改绑本文件 Theme。已确认本库 Theme 里有现成的：`Color/Status/Error`、`Color/Status/Error Subtle`、`Radius/Control`(8)、`Color/Interaction/Hover`、`Label/Small`、`Space/x2..x8` |
| T2 | 字体三套并存：Ledger 正文 **Inter**（`12pt/regular` / `Body/Medium`），库是 **Mona Sans**（`Label/Small` / `Body/Large`），另有一处 **Geist**（`text-sm/leading-normal/normal`） | 同上；`❖ Message` 用 `Body/Large` Mona Sans | 同一个库里三种字体 | **P1** | 12px 文字改挂 `Label/Small`，14px 改挂 `Body/Large`；Geist 那条查清来源后移除 |
| T3 | 裸值：chip 的 radius 999、gap 3、pl 2 / pr 3 / py 2；Event Trigger 的 gap 4 / px 10 / py 4（Human takeover 的 pl 6）；Transcript bubble 的 radius 18 / padding 12 / 8；Event detail Body 的 16 / 24；`took over from` 那层文字的 12px / 16 行高完全没绑 | `get_design_context` 输出里这些值是字面量而非 `var(...)` | 调间距刻度时 Ledger 不跟 | P1 | 间距改绑 `Space/x1..x8`（3 这种非刻度值先归到 x2=4）；pill 圆角需要一个 `Radius/Pill`(999) —— Theme 里目前只有 Card Medium 16 / Card Small 12 / Control 8，要新增（决策点） |
| T4 | 语义错位：`Ledger/Transcript bubble` 的 Agent 气泡底色绑的是 **`Color/Border/Subtle`**（描边 token 当面色用） | `6220:20449` 填充 `var(--color/border/subtle, rgba(0,0,0,0.09))` | 调描边色会连带改气泡底 | P1 | 随 V9 一起消失；若保留则改绑 `Color/Bg/Subtle` |
| T5 | Auto Layout 断点：Event 行固定宽 581；Voice chat Expanded / Recording 固定高 272 且 Transcript 固定高 232，第 5 条气泡被裁一半；所有 pill 的 Trigger 开了 `overflow: clip` | `6220:20468`、`6220:20508`、`6220:20481`；截图 2.4 | 长文案会被切；组件无法随容器宽度走 | **P1** | 行宽改 Fill container；卡片高度改 Hug + 内部滚动区用 min/max height；Scroll fade 保留但不要靠裁切制造「还有更多」的假象 |
| T6 | Figma 侧用 Inter 12 / 行高 16 的组合，但同页的 `❖ Message` 已经是 Mona Sans —— 两种字体在同一张截图里并排出现 | 截图 2.6「Row/Agent transfer」：ledger 行 Inter，气泡正文另一套 | 说明页自己就在展示不一致 | P1 | 随 T2 一起 |

### 3.5 展示面板（P1 / P2）

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| S1 | **气泡全是脱离件**：section 里 17 份 `Free/Prompt` + 17 份 `Free/_Prompt Box` 的手搭拷贝，`❖ Message` 实例 0 个 | 实例/frame 统计见 2.6；`6227:23032` 子树里是 `Frame 2147238582` / `Vector 82`（气泡尾巴）/ 裸 text | 违背工作流「预览调用真实组件」；Message 一改，这页不跟 | **P1** | 该保留的上下文气泡改成 `❖ Message` 实例；不该保留的整段删掉（见 5.3） |
| S2 | 266 个 frame 里 121 个叫 `Frame 2147xxxxxxx`（45%），Footer 文案层 7 个全叫 `Footer Title`，`Top Section` 的 mockup 容器叫 `Free/Prompt` | `6227:23477` 下 `6227:23479`–`6227:23485`；`6227:23014` | 违背「语义分组」；代码映射时只能猜 | P1 | 按角色重命名（Row / Trigger / Label / Meta / Masters…），模板残留层删掉 |
| S3 | Footer 区放的是**实例清单**（13 个 Event + 3 个 Participant event + 2 个 Event detail + 5 个 Voice chat + 2 个 bubble + 2 个 icon button），模板里 Footer 区应该放**母版集本体** | `6227:23486` 全是 `<instance>`；对照 `5616:9280`/`5616:9283` 放的是 `<frame>` 包着 `<symbol>` | 这块和 2.2–2.5 的母版集内容完全重复，又没有母版集的编辑价值；bubble 和 icon button 出现在这里就是你看到的「气泡混进展示面板」 | **P1** | 整块换成母版集本体（随 D4 一起搬），实例清单删掉 |
| S4 | 隐藏的模板残留实例：17 个 hidden `Chips`、14 个 hidden `lucide/bot` | 实例统计见 2.6 | 文件体积与搜索噪音 | P2 | 删掉 |
| S5 | section 命名与模板／同类页都不一致：这页用 `Row/xxx 中文`、`Example/xxx`，Message Actions 用语义名（`Visibility` / `Feedback` / `Read aloud`）+ `Example / xxx`（斜杠两侧有空格），模板用 `Sections` / `Progress Container` / `Add-ons Container` | `6227:23027` 等 vs `5616:9199` 等 vs `5222:7667` 等 | 三套命名 | P2 | 跟 Message Actions 对齐；中英混排标题要不要留是你定（见 6） |
| S6 | 说明页第一节「Timestamp 时间戳」讲的组件（`Collapsed run`）不在这页的母版清单里；反过来 `Transcript bubble` / `Icon button` 在清单里却没有任何一节讲它们 | 2.6 统计 | 文档和组件对不上 | P1 | 随 D3 / V9 / V10 的归属决定一起重排（见 5.2） |
| S7 | 头像 fixture 不统一：`Row/Agent transfer` 第一个示例用渐变色块头像（Ava / Marc），同一页其它地方用真人照片（Ava / Linh / Sarah / Jessica） | 截图 2.6 对比；`6227:23088` vs `6227:23128` | 同一页两套人物 | P2 | 统一一套固定 fixture 人物与头像风格 |
| S8 | `Example/Expanded`、`Example/Empty` 等示例沿用了母版的固定高，气泡被裁的状态直接展示给审阅者 | 截图 2.4 / 2.6 | 把 bug 当特性展示 | P1 | 随 T5 修好后重截 |

---

## 4. 方案 A：Ledger 的变体结构

目标：**7 个母版集 / 30 个变体 → 6 个母版集 / 22 个变体**，语义从变体轴迁到属性，图标全部走 Oreo Icon，删掉 3 个和库内重复的组件。

### 4.1 `_Ledger Participant Chip`（私有原子，由 `Ledger/Participant chip` 改）

| 项 | 现状 | 建议 |
| --- | --- | --- |
| 变体轴 | `Count: 1 / Group` | `Count: 1 / Group` × `State: Default / Hover / Press / Focus` |
| 变体数 | 2 | 8 |
| 属性 | 无 | `Name`（文本）、`Avatar`（实例替换 → Avatar / Avatar stack）、`Show avatar`（布尔） |
| Default 填充 | `Color/Bg/Subtle` | **无填充** |
| Hover 填充 | — | `Color/Bg/Subtle`（把今天的样子挪成 hover 的样子） |
| Press 填充 | — | `Color/Interaction/Press` |
| Focus | — | 1px `Color/Border/Focus` 外环（库里还没有 Focus 规范，见 6） |
| radius | 999 裸值 | 绑 `Radius/Pill`（需新增）或先绑 `radius-full` 的本地替代 |
| gap / padding | 3 / 2 / 3 / 2 裸值 | `Space/x2`(4) / `Space/x1`(2)，**四态盒模型完全一致** |

两点要讲清楚：

1. **Default 无底色时，pill 的内边距仍然占位**（左 2 + 右 3），所以行内会比纯文本多出约 5px 的呼吸。这是故意的：只有盒模型不变，hover 才不会把整行文字推开。如果你要默认完全贴合文本流，就得接受 hover 时有 5px 位移 —— 我建议保留占位。
2. **hover 意味着可点。** 现在 chip 只是展示物。要加 hover 就得同时定义点下去发生什么（打开参与者卡片？筛选该参与者的事件？），否则 hover 是个假承诺。这是决策点 ①。

### 4.2 `Ledger Row`（公开件，由 `Ledger/Event` 改）

| 项 | 现状 | 建议 |
| --- | --- | --- |
| 变体轴 | `Type` ×13 | `Tone: Neutral / Warning / Error` × `State: Default / Hover` |
| 变体数 | 13 | 6 |
| 属性 | 无 | `Icon`（实例替换 → `Oreo Icon/*`）、`Show icon`（布尔）、`Label`（文本）、`Meta`（文本）、`Show meta`（布尔）、`Show chevron`（布尔，表示「可展开」） |
| Tone 映射 | — | Neutral：icon `Color/Text/Tertiary` + label `Color/Text/Secondary`；Warning：只染图标 `Color/Status/Warning`；Error：icon + label 都染 `Color/Status/Error`（组件描述里已经是这么写的，但 Warning 这一档现在没做出来） |
| Hover | 无 | Trigger 填 `Color/Interaction/Hover`，chevron 出现 |
| 宽度 | 固定 581 | Fill container |

13 个 Type 变成 11 个预设（见 5.2 的 Row types 一节），`Human takeover` 挪去 4.4，`Hidden events` 挪去 4.5。

这是整套方案里收益最大的一步：说明页上 33 个 Event 实例，从「只能双击进去改」变成「右栏改文案 + 换图标」。

### 4.3 `Ledger Collapsed`（公开件，由 `Collapsed run` + `Hidden events` 合并）

| 项 | 建议 |
| --- | --- |
| 变体轴 | `Kind: Run / Timestamp / System events` × `State: Default / Hover` |
| 变体数 | 6 |
| 属性 | `Label`（文本）、`Show rules`（布尔，两侧的分隔线） |
| 说明 | Run = 「View 12 more messages」带两侧横线；Timestamp = 「Sun, Nov 15 5:51:12 PM」无横线；System events = 「Show 4 system events」带 chevron |

前提是决策点 ②：`Collapsed run` 归 Ledger 还是归 ❖ Message。

### 4.4 `Ledger Participant Row`（公开件，由 `Ledger/Participant event` + `Event/Human takeover` 合并）

| 项 | 现状 | 建议 |
| --- | --- | --- |
| 变体轴 | `Type: Joined / Group joined / Handoff` | `Type: Joined / Left / Handoff` × `State: Default / Hover` |
| 变体数 | 3 | 6 |
| 属性 | 无 | `Participant`（实例替换 → `_Ledger Participant Chip`）、`Participant 2`（Handoff 用）、`Label`（文本，承载「joined the conversation」/「took over from」）、`Meta`（文本）、`Show meta`（布尔） |
| Group | 单独一个 Type | 删掉，改由嵌套 chip 的 `Count=Group` 控制 |
| 交接措辞 | 两套 | 统一成一个 Type，措辞用 `Label` 文本属性区分（决策点 ③） |

### 4.5 `_Ledger Card Header` + `Ledger Card`（新抽，由 Voice chat / Event detail 的两份手抄合并）

`_Ledger Card Header`：
- 变体轴 `Tone: Neutral / Error`（Error 给 Compliance blocked 的粉底）× 无状态轴，共 2 个。
- 属性：`Icon`（实例替换）、`Title`（文本）、`Meta`（文本）、`Show more`、`Show rate`、`Show copy`、`Show close`（四个布尔）。

`Ledger Card` = `_Ledger Card Header` + `Body`（slot）。Voice chat 卡片和 Event detail 都嵌它，body 自己填。

### 4.6 `Ledger Voice Chat` / `Ledger Voice Chat Card`（由 `Ledger/Voice chat` 拆分）

| 组件 | 变体轴 | 变体数 | 属性 |
| --- | --- | --- | --- |
| `Ledger Voice Chat`（行） | `State: Default / Hover / Live` | 3 | `Duration`（文本）、`Label`（文本） |
| `Ledger Voice Chat Card`（卡片） | `State: Transcript / Empty / Recording` | 3 | `Title`、`Duration`、`Show rate`、`Transcript`（slot） |

**Recording 必须真的做出播放条**（播放键 / 进度条 / 时间 / 复制转写），否则就把这个变体删掉 —— 现在它和 Expanded 一模一样（V-节 2.4）。决策点 ④。

### 4.7 删掉的两个组件

| 删 | 换成 | 条件 |
| --- | --- | --- |
| `Ledger/Transcript bubble` | `❖ Message`（`Bubble=True`，`Emphasis=True/False`，不显示头像与名字） | 紧凑转写如果嫌 24 圆角 / 16-10 内距太大，给 `_Message Bubble` 加 `Size: Default / Compact`（决策点 ⑤） |
| `Ledger/Icon button` | `❖ Icon Button`（`716:2678`） | 先核对它有没有 24 尺寸 + ghost 样式；没有就去补它，不要在 Ledger 里另留一个 |

### 4.8 图标映射与尺寸

16 个要换的图标：

| 现在 | 换成 | 用在 |
| --- | --- | --- |
| `Icon / Wrench` | `Oreo Icon/wrench` | Tool call |
| `Icon / TriangleAlert` | `Oreo Icon/triangle-alert` | Tool failed |
| `Icon / GitBranch` | `Oreo Icon/git-branch` | Node transition |
| `Icon / ArrowRightLeft` | `Oreo Icon/arrow-right-left` | Transfer（你点名的那条 ⇄） |
| `Icon / Grid3x3` | `Oreo Icon/grid-3x3` | Keypad |
| `Icon / ShieldCheck` | `Oreo Icon/shield-check` | Compliance passed |
| `Icon / ShieldX` | `Oreo Icon/shield-x` | Compliance blocked |
| `Icon / Clock` | `Oreo Icon/clock` | Calling hours |
| `Icon / Cpu` | `Oreo Icon/cpu` | Model fallback |
| `Icon / BookOpen` | `Oreo Icon/book-open` | Knowledge base |
| `Icon / PhoneOff` | `Oreo Icon/phone-off` | Call ended |
| `Icon / EllipsisHorizontal` | `Oreo Icon/ellipsis` | 卡片头部 ··· |
| `Icon / ThumbsUp` | `Oreo Icon/thumbs-up` | 卡片头部 👍（Message Actions 已在用这个） |
| `Icon / ThumbsDown` | `Oreo Icon/thumbs-down` | 卡片头部 👎（同上） |
| `Icon / X` | `Oreo Icon/x` | 卡片头部 ✕ |
| `Icon / ChevronDown` | `Oreo Icon/chevron-down` | 展开指示 |

换完 Oreo Icon 的笔画自动从 1.333px 降到 1.0px（同尺寸），这一步本身就解决掉大半「太抢眼」。Oreo Icon 里缺哪个，按 lucide 2.0 页的规则（48 框、stroke 3、方形主体 36 / 圆形 38、chevron 保持小）补进去。

尺寸规则建议：

| 位置 | 现状 | 建议 | 换完的笔画 |
| --- | --- | --- | --- |
| 流水行内图标 | 16 | **14** | 0.875px |
| 方向连接符（→） | 12 | 12 | 0.75px |
| 展开 chevron | 14 | 14 | 0.875px |
| 卡片头部按钮内图标 | 16（按钮 24） | 16（按钮 24） | 1.0px |

颜色规则建议：

| 位置 | 现状 | 建议 |
| --- | --- | --- |
| 行内图标 | `Color/Text/Tertiary` | 不变 |
| 行内图标（Error 行） | remote `Status/Error` | 本地 `Color/Status/Error` |
| 头部按钮图标 默认 | `Color/Text/Primary`（#000） | **`Color/Text/Tertiary`** |
| 头部按钮图标 hover | 同上 | `Color/Text/Secondary` |
| 头部按钮图标 选中／按下 | — | `Color/Text/Primary` |
| 头部按钮 hover 底 | remote `fill/Nav-Hover` | `Color/Interaction/Hover` |

行内 14 还是 16，是决策点 ⑥ —— 14 更安静但和头部按钮内的 16 不是同一个值；16 更统一但在 12px 文字旁仍然偏重。我倾向 14。

### 4.9 改完的清单

| 母版 | 公开 | 变体数 | 来自 |
| --- | --- | --- | --- |
| `Ledger Row` | ✅ | 6 | `Ledger/Event`（13） |
| `Ledger Participant Row` | ✅ | 6 | `Ledger/Participant event`（3）+ Event/Human takeover |
| `Ledger Collapsed` | ✅ | 6 | `Collapsed run` + Event/Hidden events |
| `Ledger Voice Chat` | ✅ | 3 | `Ledger/Voice chat`（6）拆 |
| `Ledger Voice Chat Card` | ✅ | 3 | 同上 |
| `Ledger Card` + `_Ledger Card Header` | 私有 | 2 | Voice chat / Event detail 两份手抄 |
| `Ledger Event Detail` | ✅ | 2（Tone 驱动） | `Ledger/Event detail` |
| `_Ledger Participant Chip` | 私有 | 8 | `Ledger/Participant chip`（2） |
| ~~`Ledger/Transcript bubble`~~ | 删 | — | → `❖ Message` |
| ~~`Ledger/Icon button`~~ | 删 | — | → `❖ Icon Button` |

---

## 5. 方案 B：展示面板的组织

### 5.1 哪些是 Ledger 本体，哪些是上下文道具，哪些根本不该在

| 内容 | 判定 | 处置 |
| --- | --- | --- |
| Event / Participant event / Voice chat / Event detail / Collapsed run 的实例 | **本体** | 留，并换成改造后的组件 |
| Participant chip | **本体（私有原子）** | 留，单独开一节讲 Default / Hover |
| `❖ Message` 气泡（真实实例） | **上下文道具** | 只在「在对话流中」一节保留 1 处，用来说明 ledger 行夹在两条消息之间的位置关系；要标注「上下文，非本组件」 |
| 17 份 `Free/_Prompt Box` 脱离气泡 | **不该在** | 删。该保留的那一处改成 `❖ Message` 实例 |
| `Ledger/Transcript bubble` 母版与它的 2 个实例 | **不该在**（和 ❖ Message 重复） | 随 V9 删掉 |
| `Ledger/Icon button` 母版与它的 2 个实例 | **不该在**（和 ❖ Icon Button 重复） | 随 V10 删掉 |
| 17 个 hidden `Chips` + 14 个 hidden `lucide/bot` | **不该在**（Prompt 模板残留） | 删 |
| Top Section 的渐变背景图 `Img` | 上下文道具 | 留（模板就是这么做的），但里面的 mockup 要换成真实例 |
| Footer 的「Ledger components」实例清单 | **不该在**（和母版集重复） | 删，换成母版集本体 |

一句话：**你看到的那些气泡，没有一个是 `❖ Message` 实例**，全是从 Prompt Box 脱出来的手搭图层（2.6）。所以不是「要不要留气泡」的问题，是「这页现在根本没有在用库里的气泡」。

### 5.2 建议的 section 结构

沿用 `❖ Message Actions` 的版式（Header → Floating Chip → Content Container → 若干语义 section → 底部母版区 → Footer 实例），每个示例配 `Status Container`（`Status Label / Slash / Status Value`）。

| # | Section | 展示什么 | 用到的组件 |
| --- | --- | --- | --- |
| 0 | Top Section（Overview） | 一张真实的对话截面：两条 `❖ Message` 中间夹 Timestamp + 两条 Ledger Row | `❖ Message`、`Ledger Collapsed`、`Ledger Row` |
| 1 | **Anatomy** · 构成 | 一条行拆开标注：Icon / Label / Meta / Chevron 四段，标出 14 / 12 / Tertiary / Secondary | `Ledger Row` |
| 2 | **Row types** · 事件类型 | 11 条预设并排（Tool call、Tool failed、Node transition、Transfer、Keypad、Compliance passed、Compliance blocked、Calling hours、Model fallback、Knowledge base、Call ended），每条标 Tone | `Ledger Row` |
| 3 | **States** · 状态 | Default / Hover / Press / Focus 四态，以及 Tone 三档 | `Ledger Row` |
| 4 | **Participants** · 参与者 | 上半：chip 的 `Count=1 / Group` × `Default / Hover`（**这一节就是回答你第 1 点的地方**）；下半：Joined / Left / Handoff 三条行 | `_Ledger Participant Chip`、`Ledger Participant Row` |
| 5 | **Collapsing** · 折叠 | Run / Timestamp / System events 三种，各带 hover | `Ledger Collapsed` |
| 6 | **Voice chat** · 语音 | 行形态 Default / Hover / Live；卡片形态 Transcript / Empty / Recording | `Ledger Voice Chat`、`Ledger Voice Chat Card` |
| 7 | **Detail cards** · 展开详情 | Tool call（Arguments / Result / Webhook）与 Compliance blocked（Error tone） | `Ledger Event Detail` |
| 8 | **In the conversation** · 在对话流中 | 唯一一处上下文示例：真实 `❖ Message` 上下各一条，中间夹 ledger；说明最大宽度、与相邻 turn 的间距 | `❖ Message` + 全部 Ledger 件 |
| 9 | Footer（母版区） | 每个母版一个 `_<组件名>` frame，装母版集本体 | 8 个母版集 |
| 10 | Footer 实例 | 页脚条（模板件） | `Footer` |

原来的 8 个 Row 怎么落到新结构：

| 现在 | 去处 |
| --- | --- |
| `Row/Timestamp 时间戳` | → 5 Collapsing（组件归属定了之后） |
| `Row/Agent transfer 转接` | → 2 Row types（Transfer）+ 4 Participants（Handoff） |
| `Row/Voice chat 语音对话` | → 6 Voice chat |
| `Row/Agentic chat · multiple voice chats` | → 8 In the conversation（多个语音块的排布属于「在对话流中」） |
| `Row/Voice agent call 语音 Agent 通话` | → 8 In the conversation（整通电话的流水） |
| `Row/Agent actions 工具调用` | → 2 Row types + 7 Detail cards |
| `Row/Compliance 合规 (Dialer)` | → 2 Row types（Tone=Error）+ 7 Detail cards |
| `Row/Multi-agent workspace 多 Agent 协作` | → 4 Participants + 8 In the conversation |

「进阶场景」那四个 Row 的价值是展示**组合**，不是展示组件，所以合并进第 8 节，用 2–3 个真实场景说清楚，而不是现在这样每个场景再把组件重演一遍（现在 33 个 Event 实例里大部分是重复展示）。

### 5.3 气泡的具体处置

| 位置 | 现在 | 建议 |
| --- | --- | --- |
| `Example/Timestamp`（`6227:23032`） | 2 份脱离 Prompt Box 气泡 | 保留 1 组，换成 `❖ Message` 实例（Bubble=True + Bubble=False 各一条） |
| `Example/Agent transfer`（`6227:23088`） | 2 份脱离气泡 | 同上，这一处并入第 8 节 |
| 其余 13 份脱离气泡 | 散在各 Row | 删掉，这些 Row 只留 ledger 行 |
| Voice chat 卡片里的转写气泡 | `Ledger/Transcript bubble` 实例 | 换成 `❖ Message`（见 4.7） |
| Footer 清单里的 2 个 bubble 实例 | 作为「Ledger 的组件之一」展示 | 随组件一起删掉 |

### 5.4 命名清理

- `Row/xxx` → 语义名（`Anatomy` / `Row types` / `States` / `Participants` / `Collapsing` / `Voice chat` / `Detail cards` / `In the conversation`），和 Message Actions 一致。
- `Example/xxx` → `Example / xxx`（斜杠两侧空格，和 Message Actions 一致）。
- `Input Description Container` → `<Section> Description Container`（这个名字是从 Input 页抄来的残留）。
- `Free/Prompt`、`Free/_Prompt Box`、`Frame 2147xxxxxxx` → 按角色重命名或删除。
- Footer 的 7 个 `Footer Title` → 按母版名命名。

---

## 6. 需要你拍板的事项

必须先定（会改变做法）：

1. **Participant chip 可点吗？** 要 hover 就等于承诺可点。点了发生什么 —— 打开参与者卡片、筛选这个人的事件、还是只是高亮？如果其实不可点，那「默认无底、hover 有底」就要改成另一种表达（比如整行 hover 时所有 chip 一起上底）。
2. **`Collapsed run` 归谁？** 它被用了 14 次，母版却不在 Ledger 的组件清单里，而且现在取不到节点。归 Ledger（并成 `Ledger Collapsed`）还是归 ❖ Message？
3. **`Ledger Row` 的 13 个 Type 折成属性，你接受吗？** 折了之后右栏能直接改图标和文案，但 Assets 面板里不再有 13 个可选项，使用者需要知道「Transfer 这条长什么样」—— 靠说明页的预设清单补。不折的话，每加一种事件就要加一个变体。
4. **Voice chat 的 Recording 要不要真做播放条？** 现在它和 Expanded 完全一样。做：按组件描述补播放键 / 进度条 / 时间 / 复制转写；不做：删掉这个变体。
5. **Transcript bubble 删掉并入 `❖ Message` 后，要不要给 `_Message Bubble` 加 `Size: Default / Compact`？** 紧凑转写现在是 radius 18 / padding 12-8 / 14px，Message 是 radius 24 / padding 16-10。不加 Size 就直接用 Message 的取值，转写卡片会变松。
6. **行内图标 14 还是 16？** 我建议 14（和已有的 chevron 对齐，笔画 0.875）。

顺手定（不影响结构）：

7. 头部按钮改用 `❖ Icon Button` —— 要是它没有 24 / ghost，允许我去给它加吗？
8. 交接的措辞统一成哪一种：「Linh took over from Ava」还是「Ava → Linh」？
9. Theme 里要不要新增 `Radius/Pill`(999)？现在只有 Card Medium 16 / Card Small 12 / Control 8，pill 圆角全是裸值。
10. 字体从 Inter 全部换到 Mona Sans（`Label/Small` / `Body/Large`）—— 这会让整页的字形变一遍，确认一下。
11. 说明页标题的中英混排（`Row/Timestamp 时间戳`）保留吗？库里其它页是纯英文。
12. 固定头像 fixture 用哪一套（渐变色块 还是 真人照片）。

---

## 7. 实现方式（现状记录）

- Figma 侧：7 个母版集都用 Auto Layout + 变体集组织，但语义几乎全压在 `Type` / `State` 变体轴上，组件属性（文本 / 布尔 / 实例替换 / slot）基本没用。间距与圆角大量裸值；颜色一半绑本地 Theme（`Color/Text/*`、`Color/Bg/Subtle`、`Color/Border/Subtle`）、一半绑其它库的 remote 变量（`Status/Error`、`fill/Nav-Hover`、`radius-md`、`radius-full`、`Icon/Primary`…）；文字全部走 remote 的 Inter 字体变量。
- 代码侧：本仓库**没有 ledger 组件**（`src/components` 下 150+ 目录里没有同名或同角色的）。最近的同角色 peer：
  - `src/components/activity-label/activity-label.tsx` —— `ShimmerText` / `SwapLabel`，「Agent 正在做某事」的进行中标签与完成后摘要之间的宽度动画切换，Tool Call 和 Reasoning 共用。Ledger 行的「进行中 → 已完成」切换可以直接复用它。
  - `src/components/agent-handoff/` —— 交接（@某个 agent、状态流转），复用了 `Button` / `IconButton` / `Avatar` / `Tag` / `CommentItem` / `ThinkingState`。
  - `src/components/tool-call/`、`src/components/message/` —— 工具调用详情与消息气泡。
  Figma 侧的 `Ledger Event Detail` 和代码的 `tool-call` 很可能应该是同一个东西，但本次没有做逐项比对（Figma 侧还没定稿）。

---

## 8. 对 Oreo UI 的启发

- 先做 D1 / D2（母版归属 + Oreo Icon）和 T1（remote 变量）这三件事，它们是「这套组件能不能发布」的前提；V2（13 Type 折成属性）是收益最大的一步，但要等决策点 ③。
- 上一轮 Message Actions 的 `State` 轴拆成 `Rating × Reading` 是同一类问题的正解；Ledger 的 `Voice chat / State`（V7）和 `Event / Type`（V2）可以照着那次的做法来，不用另发明体系。
- 说明页的「脱离件当示例」（S1）已经是本库第二次出现（上一轮 Follow-up 的 Overview 示例 F6 也是）。值得在 Contribution Workflow 的「交付前逐项打勾」里加一条机器可查的：**说明 section 里不允许出现 `Frame 2147…` 这种自动命名的图层**。

---

## 9. 采用状态

- 2026-11-29：**只出方案，未改 Figma，未改代码。** 本文件是待你过目的提案。
- 待决策项见第 6 节；决策之后再动手。
- **未经第二双眼睛**：按惯例派了两个独立子代理（一个核事实、一个评审方案），到交付时都没回报，本文件是单人结论。第 2 / 3 节的事实有 node id 和截图可复核；第 4 / 5 节的方案只是一家之言，尤其是 4.2（13 个 Type 折成属性）和 4.6（Voice chat 拆两个组件）这两处划分，值得你先质疑再采纳。

---

## 10. 证据与验证限制

- 证据目录：[evidence/figma-ledger-20261129](../evidence/figma-ledger-20261129/)。

| 文件 | 内容 | 条件 |
| --- | --- | --- |
| `figma/ledger-components-all.png` | `Ledger · Components` `6220:20440` 全部 7 个母版集 | Figma MCP 导出，长边 2048，原尺寸 725×2952 |
| `figma/event-set.png` | `Ledger/Event` `6220:20540` 13 变体 | 原尺寸 629×668 |
| `figma/participant-chip-set.png` | `Ledger/Participant chip` `6220:20606` | 原尺寸 274×68 |
| `figma/participant-event-set.png` | `Ledger/Participant event` `6220:20613` | 原尺寸 629×196 |
| `figma/voice-chat-set.png` | `Ledger/Voice chat` `6220:20451` 6 态 | 原尺寸 629×920 |
| `figma/event-detail-set.png` | `Ledger/Event detail` `6220:20630` | 原尺寸 629×592 |
| `figma/usecases-section-overview.png` | `Ledger · Use cases` `6227:22991` 整页缩略 | 长边 1600，原尺寸 1134×10561（缩略图，细节不可读，仅看版式比例） |
| `figma/usecases-top-section.png` | Top Section `6227:23006` | 原尺寸 998×370 |
| `figma/usecases-row-timestamp.png` | `Row/Timestamp` `6227:23027` | 原尺寸 1014×653 |
| `figma/usecases-row-agent-transfer.png` | `Row/Agent transfer` `6227:23083` | 原尺寸 1014×938 |
| `figma/usecases-row-multi-agent.png` | `Row/Multi-agent workspace` `6227:23406` | 原尺寸 1014×893 |
| `figma/usecases-footer-inventory.png` | Footer 的「Ledger components」清单 `6227:23477` | 长边 1200，原尺寸 998×1918 |
| `figma/ref-icon-sizing-rules.png` | 对照用：lucide 2.0 页「Sizing Rules · Before & After」`5243:414` | 长边 1400，原尺寸 1124×1861 |

验证限制：

- **只读**：本次没有在 Figma 里改任何东西，也没有读原型交互（prototype / Smart Animate），所以 hover / 展开的动效现状是未知的（`hasMotion` 未出现在读到的节点上，但这不等于没有原型连线）。
- **没有 Dark Oreo 截图**：切模式属于改文件。颜色是否跟随模式以变量绑定为准（第 2.7 / 3.4 节的绑定统计）。
- **D1 的结论有一个未排除项**：`get_metadata` 对那 17 个 id 返回 invalid node selection，`search_design_system` 在所有已启用库里也搜不到它们。对照组（`6071:18687`、`5565:6586`）正常返回，所以不是工具够不着。但「母版被删 / 移出画布」和「母版在某个未发布的外部文件里」这两种解释本次无法从 MCP 侧区分 —— 在 Figma 界面里选中任一实例看右栏的库来源，一秒就能定。
- **笔画粗细**是从导出 SVG 的路径几何量出来的（都是 16×16 viewBox 的 outline 图形，量的是两条平行边的垂距），不是目测，也不是从 stroke 属性读的（这些图标已经 outline，没有 stroke 属性）。
- **代码侧没有跑渲染**：本仓库没有 ledger 组件，没有可截的 before/after。第 7 节提到的 peer 是读源码得到的，没有视觉比对。
- 没有做外部参考检索：这是库内设计一致性审计，外部参考不改变结论。

---

## 11. 后续修订

- 2026-11-29：首次记录（只读审计 + 两份方案，未改 Figma）。
