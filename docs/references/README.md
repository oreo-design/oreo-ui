# Oreo UI 参考资料库

这里保存用户让我们研究过的产品、文章、视频及其对 Oreo UI 的启发，避免知识只留在聊天或临时截图目录里。
归档时间：2026-10-20。**研究结论不自动成为设计规则，建议不等于已实施。** 每条都保留原日期、来源、采用状态和证据限制；要做当前决策时先核查对应实现与原来源。

## 从这里找

- [Figma · Ledger 收敛成单一基础行](records/2026-12-01-figma-ledger-component-simplify.md)：按用户要求把 Ledger 收回「只做 ledger」——8 套母版 / 32 变体收敛成 `Ledger/Row`（Status × State，5 变体）+ `Ledger/Participant row` + `_Ledger participant chip`，展开态（Event detail / Transcript bubble / Icon button / Voice 的 Expanded·Empty）连同说明页示例一起删除，53 个实例迁移；含 clone 丢属性引用、两条线克隆自同源的两个坑。

- [Figma · 引用家族三页审计与重组方案](records/2026-12-01-figma-citation-family-audit.md)：Inline Citation / Resource Link / Link Preview 实为「一个行内原子 + 一个共用浮层」，却被建成三个平级页；列出两套 hover token、两套浮层开关、三套图标模型，并给出收敛成一页三母版的方案与三项待决策。只读，未改 Figma。

- [Figma · _Message Action Item 内置 hover overlay](records/2026-11-29-figma-message-action-item-overlay.md)：新增 `Overlay = None / Tooltip / Menu` 变体属性，把 hover 揭示的 Tooltip 与 Menu 做进 24×24 按钮内部；说明页改用新变体，删掉指向已删除母版的散装 tooltip 示例。

- [Figma · ❖ Pop-up 页组件属性审计](records/2026-12-01-figma-popup-audit.md)：Dialog / Pop-up / Notice / _Pop-up close 四套母版的属性开放度 —— Dialog 一个文本属性都没定义，Notice 的 Title / Description 定义了 0/2 绑定，Pop-up 的 Title 只在 4 个变体中的 1 个生效、`Has Close` 四个变体全无落点；2026-12-09 已在 Figma 改掉其中 6 条 P1（PU4 待决定），Linear 未同步，变量绑定与双模式未核。

- [Figma · Menu 2.0 收敛与迁移](records/2026-11-29-figma-menu-2-0-migration.md)：三个 session 接力把 menu 体系收敛成单一 `Menu` 家族——更名迁移、清重复、紫框与语义图标、30 个 Type 变体当天演进为「基础 Menu + 29 个 `Menu / X Menu` 独立预设」；权威细节链接任务 [REVIEW](../reviews/menu-icons-variants-20261129/REVIEW.md)，Effort Ultracode 三选一仍待决策。

- [Figma 组件审计：社区现成做法调研](records/2026-11-29-figma-audit-skill-prior-art.md)：为仓库自有 skill `oreo-figma-component-audit` 打底的 6 个来源（1 个域名已停放），列出采纳了什么、为什么不采纳社区的百分比阈值与占位规范值；规则主体来自本仓库自己的审计实践。

- [Figma · Agent · Markdown 说明页审计（仅 Figma）](records/2026-11-29-figma-markdown-audit.md)：只审设计侧。变量绑定满分，问题全在组织与可发现性——`_Markdown List Item` 是 parent 为 null 的游离母版集却驱动着全部列表行，唯一的布局示例摆在 section 外且把主题模式钉死在 Dark Oreo，12 个母版描述全空。授权后同日改掉 9 条（MD5、MD7 为部分完成），9 项待决策或改不了；`figma/` 与 `figma-after/` 为同节点同条件前后对照。2026-12-09 复核：Example 行与气泡已被后续改动移除、底部留白变为 169，改动人未知，待决定。

- [Figma · Ledger 组件审计与两份方案](records/2026-11-29-figma-ledger-audit.md)：11-29 对 7 个母版集与说明面板的只读审计和两份方案；**12-09 已按 Figma 现状复核（第 0 节）**——11-29 之后先有一次无记录的重建，再由 12-01 的简化收成 3 套母版 / 11 变体，原定的 A1 变体结构被单一 `Ledger/Row` 取代；17 项决策里 7 项已解决或被取代、3 项已定但没（完全）落地、7 项仍开着（含 ⑰，题面已转给还没建的展开面组件）。只读，未改 Figma。

- [Figma · Agent · Message 蓝点页审计](records/2026-11-29-figma-agent-message-audit.md)：Message / Message Actions / Follow-up / Ledger 四页对照 Theme 变量与代码实现，列出 remote 变量混用、状态缺口、组件复用与五项待决策；三页可直接修的项已在 Figma 改掉。

- [Juliette：引用与来源联动](records/2026-11-23-shedsgns-citation-reader.md)：行内摘录预览、原句高亮、来源反向定位与完整阅读模板。

- [Lorenzo Cabra：Income Flow](records/2026-11-18-cabral-income-flow.md)：对称收入色带、逐月查看、环比摘要与完整收入总览。

- [Yanis Lebzar：文件夹连续导航](records/2026-11-18-devya-folder-navigation.md)：名称在列表与路径之间移动，深层祖先菜单与完整工作区。

- [Pinterest：展开式任务胶囊](records/2026-11-16-pinterest-task-capsule.md)：分段进度、独立任务状态、紧凑清单与概览模板。

- [主题字体：Oreo / Claude / GPT](records/2026-11-06-theme-fonts.md)：现场字体角色、主题切换与验证范围。
- [Align UI Input：19 项输入交互](records/2026-11-06-align-input.md)：以 Oreo tokens 和组件重建输入、密码、标签、卡号、日期和步进器，并统一 Playground 属性输入。

- [Composer：Figma token 与组件对齐](records/2026-10-22-composer-figma.md)：六组设计、可复用组件及完整模板；链接唯一任务 review。

- [Emil：代码聚焦扫描与联动预览](records/2026-10-21-emil-motion-code.md)
- [Szymon：光学玻璃材质与浏览器渲染](records/2026-10-21-spectral-glass.md)：几何、透射、布光、色散与表面细节；含实时材质台。

- [本次 Cosign：稳定加载与录屏时间轴审查](records/2026-10-20-cosign.md)
- [已有组件／模板的参考与实施审查](implementation-index.md)：75 份原任务 REVIEW，保留各自的证据 owner。
- [检索目录 catalog.json](catalog.json)：结构化的主题、来源、聊天 ID 和证据路径。
- [归档范围与证据清单](ARCHIVE.md)：覆盖来源、未找回的证据和迁移边界。
- [新参考记录模板](TEMPLATE.md)：以后继续追加在同一资料库。

## 按主题检索

### 布局与交互

| 日期 | 参考 | 重点 |
| --- | --- | --- |
| 2026-10-19 | [Spacing：用间距表达层级与归属](records/2026-10-19-spacing.md) | 参考同时放大页面与区块间距、缩小卡片之间的距离，说明重点是关系和层级，而非所有地方都增加留白。 |
| 2026-10-20 | [Cosign：稳定加载、局部反馈与录屏时间轴审查](records/2026-10-20-cosign.md) | 静态壳层保持稳定，个性化数据局部补齐；等待期间应减少无意义换形和布局挤动。 |

### Playground

- [ASCII 全站主题](records/2026-10-21-ascii-theme.md)：Figma 中的暖白、直角与按角色混合字体，替换 Material。

| 日期 | 参考 | 重点 |
| --- | --- | --- |
| 2026-11-09 | [Inspector：拖框直接看 spec](records/2026-11-09-marquee-inspector.md) | Preview 里从空白处拖框，框内实时显示尺寸、圆角、padding 与 gap，松手淡出；不用切到 Annotation。 |
| 2026-11-05 | [Spacing redlines：标注随主题与配置一起动](records/2026-11-05-spec-redlines.md) | Annotation 在画布上画间距红线；切换主题/属性时组件形变，数字逐帧计数，蓝/红表示是否落在 `--spacing` 刻度。 |
| 2026-10-21 | [Animate UI：全站主题过渡](records/2026-10-21-animate-ui-theme-transition.md) | 已按反馈改为真实属性过渡，覆盖侧栏、预览和弹层；连续切换与减少动态效果。 |
| 2026-10-14 | [Fluid Functionalism：可分享配置与 AI 接入上下文](records/2026-10-14-fluid-playground.md) | 把 Playground 的当前状态变成可恢复、可安装、可解释的交付物。 |
| 2026-10-15 | [Annotation 模式：让预览解释组件的构成](records/2026-10-15-annotation.md) | 用户提出把视频中的标注模式加入 Oreo：在真实预览上指出各部分名称、作用及其代码关系。 |

### Agent 工作流

| 日期 | 参考 | 重点 |
| --- | --- | --- |
| 2026-12-01 | [Figma · Ledger 收敛成单一基础行](records/2026-12-01-figma-ledger-component-simplify.md) | 内容预设不该当变体轴：13 个 Type 收成 Status × State + 图标/文案/chevron/分隔线属性；展开后的卡片、转录气泡、图标按钮移出 Ledger。 |
| 2026-12-01 | [Figma · 引用家族三页审计与重组方案](records/2026-12-01-figma-citation-family-audit.md) | 行内引用家族的结构收敛：浮层归属、变体轴职责、目的地类型该不该进变体轴，以及子页已有但说明页缺失的八类行内位置 case。 |
| 2026-11-29 | [Figma · Agent · Markdown 说明页审计（仅 Figma）](records/2026-11-29-figma-markdown-audit.md) | 只读设计评审，不含代码比对：绑定完整，问题在组织与可发现性——游离母版集、游离布局示例、钉死的主题模式、全空的母版描述。 |
| 2026-11-29 | [Figma · _Message Action Item 内置 hover overlay](records/2026-11-29-figma-message-action-item-overlay.md) | hover 揭示物成为组件自身的 `Overlay` 属性：标签类动作出 Tooltip，rate 出共享 Menu；绝对定位不改变 24×24 占位。 |

| 2026-11-29 | [Figma · Ledger 组件审计与两份方案](records/2026-11-29-figma-ledger-audit.md) | Ledger 的 7 个母版集：Type 轴该折成属性、17 个主组件取不到、图标比 Oreo Icon 粗 33%、说明页气泡全是脱离件；附变体结构与展示面板两份提案。 |

| 2026-11-29 | [Figma · Ledger 组件审计与两份方案](records/2026-11-29-figma-ledger-audit.md) | Ledger 的 7 个母版集：语义锁在 Type 轴上、18 个主组件来自未订阅的外部库、图标比 Oreo Icon 粗 33%、说明页气泡全是脱离件；附变体结构与展示面板两份提案，已过两轮独立复核。 |
| 2026-11-29 | [Figma · Agent · Message 蓝点页审计](records/2026-11-29-figma-agent-message-audit.md) | 只读设计评审：四页组件的变量绑定、状态覆盖、组件复用与 Figma↔代码一致性；Ledger 页为空。 |
| 2026-10-15 | [Agent-Native：人和 Agent 操作同一份工作对象](records/2026-10-15-agent-native.md) | 人类直接编辑与 Agent 委托围绕同一数据、动作和上下文协作；Oreo 应区分构建时 AI 使用设计系统与运行时人机协作。 |

### 组件库审计

| 日期 | 参考 | 重点 |
| --- | --- | --- |
| 2026-12-01 | [Figma · ❖ Pop-up 页组件属性审计](records/2026-12-01-figma-popup-audit.md) | 属性定义与子层 `componentPropertyReferences` 的逐变体对账：定义缺失、定义了没绑、绑了没落点三种缺口的完整矩阵；手搭关闭按钮与图标写死；代码侧无对应实现。 |

### 规则与评测

| 日期 | 参考 | 重点 |
| --- | --- | --- |
| 2026-11-29 | [Figma 组件审计：社区现成做法调研](records/2026-11-29-figma-audit-skill-prior-art.md) | 社区审计清单、Figma lint 插件与两个第三方 skill 的规则对照；采纳结构与交互态清单，不采纳健康度评分与占位规范值。Figma MCP 自带 skill 里没有审计类。 |
| 2026-10-09 | [Eval 与 hillclimbing：如何验证设计规则是否真的有用](records/2026-10-09-eval-hillclimbing.md) | 规则、skill 和示例能否改善 AI 产出，需要用真实任务、可信评分与独立验证来判断，不能用单次漂亮结果或已有实现的回归测试代替。 |
| 2026-10-12 | [Disha Shah：让人和 AI 都能使用的设计规则](records/2026-10-12-disha-design-rules.md) | 组件 API 之外，还要记录选择条件、反例、替代方案、原因与检查方法，让规则能指导真实任务。 |
| 2026-10-15 | [Quartz：把设计决策与组件一起交给 Agent](records/2026-10-15-quartz.md) | 组件、theme、规则、工作流与有限的 lint 一起分发，支持 Agent 在构建时沿用设计系统。 |
| 2026-10-15 | [Disha Shah：设计系统保存产品决策与理由](records/2026-10-15-disha-product-decisions.md) | 组件库能表达外观和交互，但产品情境、允许的组合和选择理由也需要可复用记录。 |

### 定位与分发

| 日期 | 参考 | 重点 |
| --- | --- | --- |
| 2026-07-27 | [beUI：产品分层、源码分发与可操作的设计语言](records/2026-07-27-beui.md) | 现有竞品调研比较免费组件、页面区块、完整模板和私有 registry。 |
| 2026-10-12 | [Hairline：清楚的发现、使用与扩展路径](records/2026-10-12-hairline.md) | Home 解释是什么，Figures 帮助浏览，Docs 负责接入，Skill 支持扩展，Inspo 展示创作过程。 |
| 2026-10-15 | [PanelUI：API 事实生成、版本化 skill 与分发入口](records/2026-10-15-panelui.md) | 原帖视频是 Logo 几何构造动画；真正的组件与分发信息来自官网及源码文档。 |
| 2026-10-16 | [GEO：可引用、可验证的内容与发现实验](records/2026-10-16-geo.md) | 原始输入为用户提供的《GEO_8个实用技巧与实验策略(1).pdf》。 |

### 邻近参考

| 日期 | 参考 | 重点 |
| --- | --- | --- |
| 2026-10-09 | [Brik：从视觉素材到可调节、可复用的小工具](records/2026-10-09-brik.md) | 首页、工具库、主题合集和编辑器形成“发现效果→打开真实工具→调参数→产出”的路线。 |
| 2026-10-13 | [mmeshy：颜色影响场、shader 与可调视觉工具](records/2026-10-13-mmeshy.md) | 核心画面由 WebGL / GLSL 逐像素计算颜色影响场；SVG 用于编辑手柄和辅助线。 |
| 2026-10-15 | [Mamuso《Imperfection》：设计个性与制作过程](records/2026-10-15-imperfection.md) | 原请求为文章意译与个人网站信息介绍。 |

### 参数控制组件

| 日期 | 参考 | 重点 |
| --- | --- | --- |
| 2026-11-05 | [linci：Parameter Controller](records/2026-11-05-linci-parameter-controller.md) | 四张参考先还原再映射 Oreo tokens：六类受控输入、完整 Tuner 与独立示例。 |

### 媒体上传交互

| 日期 | 参考 | 重点 |
| --- | --- | --- |
| 2026-11-05 | [dev_ya：胶片显影封面](records/2026-11-05-devya-film-cover.md) | 显影预览、封面上传、固定图库与编辑到阅读的连续转换。 |

## 使用与维护

1. 收到新参考先查来源 URL，已有条目则追加带日期的补充，不重复建立竞争记录。
2. 写清原帖实际展示、作者的说法、我们的推断和用户明确认可的内容；技术实现没有源码证据时标为推断。
3. 对 Oreo 的映射指向它自己的组件、tokens、模式和同角色实物，不把竞品风格直接提升为项目规则。
4. 采用或实现后，回填相应 PR、源版本与任务 REVIEW；不删除旧判断，也不把“曾经建议”改写成“当时已做”。
5. 媒体使用相对路径，保留原文件、环境、时间和验证缺口。已有实施任务仍以其 REVIEW 为唯一审查索引。
6. 这是一份研究档案，不是另一本通用 UI 规范；正式规则维护在各自的组件/模式文档及既有审查契约中。

本次可恢复范围是 16 个主题记录、相关历史对话及仓库已有的 75 份审查。它不是账号全部历史聊天的完整导出；未找回的项目不要标成“从未分析过”。以后发现遗漏按相同方式补录。
