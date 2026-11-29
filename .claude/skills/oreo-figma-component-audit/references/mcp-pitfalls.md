# 读 Figma 的已知坑与读取脚本

这份文件讲**怎么读**，不讲查什么（那是 [audit-checklist.md](audit-checklist.md)）。
每条都有过踩错并写进交付物的记录 —— 它们的共同点是**不报错**，只是悄悄给出一个看起来合理的错结论。

调 `use_figma` 之前先读 Figma MCP 的 `/figma-use` skill（资源 `skill://figma/figma-use/SKILL.md`）。
审计阶段只跑读取脚本：不调 setter、不 `createX`、不 `appendChild`、不 `setCurrentPageAsync`、不发布库。

---

## 1. 节点类型：别按 XML 标签名判断

`get_metadata` 的 XML 只有 `canvas` / `section` / `frame` / `instance` / `symbol` / `slot` / `text`。

- COMPONENT 序列化成 `symbol`。
- **COMPONENT_SET 序列化成普通 `frame`** —— 没有 `component_set` 这种标签。

按 `<component_set` grep 会零命中，于是判成「这页没有母版、变体库不在本页」并写进报告。
2026-11-29 审 Menu 页就这么错过一次：7 个变体集（Menu 30 变体、Menu Item 48 变体）明明就在页面的
Add-ons Container 里。

**怎么判**：看 `symbol` 节点；再看子节点名字长成 `State=Default, Trailing=Shortcut` 这种属性串的
`frame` —— 那就是变体集。要确认是真 COMPONENT_SET 而不是散放 component 的普通 frame，
用子节点命名判断，或 `get_screenshot` 看有没有紫色虚线框。权威读数走 `use_figma` 读 `node.type`。

## 2. 颜色绑定：读错字段会把「全绑」判成「全未绑」

Plugin API 里：

- `node.boundVariables.fills` 是 **`VariableAlias[]`**，每项直接是 `{ type, id }` —— **没有 `.color`**。
- paint 级别才是 `paint.boundVariables.color`（也是 `{ type, id }`）。

写成 `node.boundVariables?.fills?.[i]?.color?.id` 不会报错，**静默返回 `undefined`** ——
于是「绑了」被读成「没绑」。2026-11-29 就靠这个把三组组件全判成未绑、写进审计并汇报，
用户一句「我怎么看都绑了」后重查，实际绑定完整，只有 6 处是 remote 变量。

同一个笔误**不带 `?.`** 时是另一种失败：绑了的时候 `fills[i]` 是 `{type,id}`，`.color` 是 `undefined`，
读 `.color.id` 抛 TypeError；没绑的时候 `boundVariables.fills` 根本不存在，`.fills[i]` 抛。
按下面第 6 条，抛错会让整段脚本回滚 —— 一个字段笔误能毁掉整次读取。

**怎么判**：`paint.boundVariables?.color?.id ?? node.boundVariables?.fills?.[i]?.id`。
任何「全部未绑」这类极端结论，先抽两三个节点 `JSON.stringify(node.boundVariables)` 原样核对再下笔。

**渐变是另一条路径**：`GradientPaint` 没有 `boundVariables`，别名挂在每个色标上
（`paint.gradientStops[j].boundVariables?.color?.id`），节点级 `boundVariables.fills[i]` 也不带它。
只按上面那条判，绑了变量的渐变会报成未绑 —— 正是本条要防的那种假发现。

## 3. 本地变量 vs remote 库副本

解析变量时同时取 `variableCollectionId` 和 `remote`。同名的 `Theme › Color/Bg/Surface (remote)`
不是本文件的变量，不跟随本文件的 Oreo / Dark Oreo 模式。只看变量名分不出来。

## 4. `componentPropertyDefinitions` 读在 COMPONENT_SET 上

Figma 对变体的文档立场是抛错，报错原文
`Can only get component property definitions of a component set or non-variant component`，
个人记忆里也记着「单个变体上读会直接抛错」。

**但 2026-11-29 两次实测都没抛**：在 Message 集 `5838:6297` 的变体 `5838:6298`
（`parent.type === 'COMPONENT_SET'`，确认是变体）上读，返回了父集的 11 个属性键
（`Avatar#5838:0` … `Bubble`、`Emphasis`、`Side`）。所以**两种行为都别当稳定契约**。

**怎么写**：到父 COMPONENT_SET 上读（那里一定是对的），或从实例的 `componentProperties` 拿；
确实要在变体上读就包 `try/catch`。抛错会让整段脚本回滚，一个没守卫的读会毁掉整次审计的输出。

## 5. `clone()` 丢 `componentPropertyReferences`

克隆出的变体里，子实例与 set 上 INSTANCE_SWAP / TEXT 属性的绑定会丢。
外层实例的 `componentProperties` 仍显示正确值、不报错，但渲染的是母版默认值 ——
**只看属性读数会判成正常**。审计时逐个回读子节点的 `componentPropertyReferences`。

## 6. `findAll` 之后别直接读 `.fills`

`createNodeFromSvg` 产出的树里有 GROUP 节点，GROUP 没有 `fills`，
`node.fills.length` 抛 TypeError 整段脚本回滚。一律先 `'fills' in node` 守卫。
同理 `'children' in node`、`'layoutMode' in node`。

## 7. 大 frame 的 `get_metadata` 会超时 —— 解法是分小块，不是换 `get_design_context`

正确顺序是**先 `get_metadata` 拿 node id，再按 id 逐块查**。
`get_design_context` 不是「更轻的替代品」：它返回参考代码 + 资源下载链接 + 截图，输出比 metadata XML
更多，输出过大时它自己会退化成 metadata。

而且它有前置要求：**调 `get_design_context` 之前必须先载入 `/figma-design-to-code` skill**
（资源 `skill://figma/figma-design-to-code/SKILL.md`），这是工具自己的契约。
审计一般不需要它 —— 要的是属性读数，不是参考代码。

## 8. `search_design_system` 是已发布快照

它返回的节点 id 可能早被删了。拿它当文件现状会出错。两者对不上 = 库没重新发布，
这本身是一条发现（见清单 A7），不是读取失败。

## 9. branch 的 fileKey

`figma.com/design/:fileKey/branch/:branchKey/…` → MCP 要拿 **`branchKey`** 当 fileKey。
报告里深链同时给 branch 节点和主文件对应节点（branch 合掉后 branch 链接会失效）。

## 10. 不要依赖 `figma.currentPage`

用户中途切页会让后续调用落到错误页面。读取一律 `getNodeByIdAsync('<目标 id>')` 自己定位。

审计不切页，所以有两件事要留意：

- **文档化的限制**：在 `documentAccess: "dynamic-page"` 下，非当前页的 `children` 与
  `findAll` / `findOne` / `findAllWithCriteria` 会抛错，直到 `page.loadAsync()`。
  所以跨页扫描（比如比对 `↪ Design` 子页）前先 `await page.loadAsync()`。
  `figma.loadAllPagesAsync()` 在本环境**不受支持**，别用。
- **只是现场观察、文档没写**：`absoluteTransform` 在非当前页上可能是旧值（2026-11-29 批量换组件时
  踩到）。文档把它定义为「相对所属页」的位置，没有陈旧性说明。所以需要绝对坐标的检测
  （比如判断浮层溢出 section）要么换成相对尺寸推断，要么写进验证限制 —— 别把这条当 API 事实。

## 11. `use_figma` 必须显式 `return`

不 `return` 拿不到输出。长任务分多次调用，每步小而幂等。

## 12. 几条「看着像问题，其实是正常」的读数

写进报告前先排除这些：

- **绑定色 paint 的 `opacity` 等于该变量在当前 mode 的 alpha**。自带 alpha 的 token
  （如 `Border/Subtle` Light 0.1 / Dark 0.15）在钉了 Dark 的帧里读到 0.15 是**正确值**，
  不是被改坏了。要比就用 `variable.resolveForConsumer(node)` 拿该节点实际解析的值，
  或 `valuesByMode` 逐模式对照 —— 两个都是只读的（实测可用），不用切模式。
- **浮点精度**：绑 `Bg/Subtle` 的 paint 读出 `opacity` `0.05000000074505806` 是正常的，不是脏数据。
- **CSS 乘数透明度绑不住**，库里这类值用定值 + opacity + 图层名标注（`~f92`、`border/55`）。
  标注过的定值不算漏绑（清单 D7）。
- **母版自带的层不是宿主的覆写**。❖ Avatar 自己就有 17 层 IMAGE 填充和 0.5px 描边；
  在 Message 里看到它们不是 Message 的问题。先去读被嵌套的母版再定责。
- **实例改不了 min/max 尺寸**。代码里 `min-h-24` 这类布局约束在实例上画不出来，
  只能在标注里写明 —— 不是设计师漏画。
- **`effects` 里可能有 `visible: false` 的层**，别当成真投影。
- **实例根节点的 fills 快照创建时的 master 值**。实例与母版底色不一致有可能是 Figma 的快照行为
  而非设计失误；先对照 `master.fills` 再下结论。

## 13. `getInstancesAsync()` 的 parent 链在 Slot 处断掉

slot 里的实例 parent 为 null。要定位/过滤得从宿主实例自顶向下 `findAllWithCriteria`；
页面级 `findAllWithCriteria` 第一次不一定扫到 slot 子节点，要再扫一遍。

## 14. 实例内部节点的 id 是路径形式，`findAll` 母版拿不到

审计里常见的证据 id 长这样：`I4927:1334;4925:1264`（`I` + 宿主实例 id + `;` + 母版内节点 id，
多层嵌套就多段 `;`）。它指的是**某个实例里**的那一层 —— 「15 个序号徽标底色绑错」这类带数量的发现
全是这种 id。

在母版上 `findAll` 只会返回母版自己的 id（`4925:1264`），拿它当证据就说不出「哪 15 处」。
要实例级 id，得从宿主**实例**自顶向下走：`hostInstance.findAll(() => true)` 返回的子节点，
它们的 `.id` 本身就是这种路径形式。所以先在页/section 上定位宿主实例，再往下走，
别从母版走。配合第 13 条：slot 里的实例要从宿主顶向下扫，`getInstancesAsync()` 的 parent 链断在 Slot。

---

## 读取脚本起点

下面这段只读、显式 `return`，一次拿齐绑定来源、文字样式、Auto Layout 和属性引用。
**按被审节点改 `TARGETS`，并按实际结论需要裁剪** —— 它是起点，不是要原样跑的固定脚本。

先定位页（链接通常指 section，而页名上的 🔵 / 🚧 标记、游离实例、`↪ Design` 子页都挂在 PAGE 上）：

```js
let n = await figma.getNodeByIdAsync('5870:205');
while (n && n.type !== 'PAGE') n = n.parent;
const siblings = figma.root.children.map(p => ({ id: p.id, name: p.name })); // 找 ↪ 子页
return JSON.stringify({ page: n && { id: n.id, name: n.name }, siblings });
```

然后读属性。下面这段只读、显式 `return`，一次拿齐绑定来源、变量的逐模式取值、文字样式、
Auto Layout 和属性引用：

```js
const TARGETS = ['5838:6297', '5851:6408']; // 变体集 / 母版 id

const varCache = new Map();
async function readVar(id, depth = 0) {
  if (varCache.has(id)) return varCache.get(id);
  const v = await figma.variables.getVariableByIdAsync(id);
  let info = { id, name: '<missing>', remote: null, collection: null, values: null };
  if (v) {
    const col = await figma.variables.getVariableCollectionByIdAsync(v.variableCollectionId);
    // 逐模式取值：D3 语义核对、D8 双模式、I8 与 src/index.css 比值都要它
    const values = {};
    if (col && depth < 4) {
      for (const m of col.modes) {
        const raw = v.valuesByMode[m.modeId];
        values[m.name] = (raw && raw.type === 'VARIABLE_ALIAS')
          ? { alias: (await readVar(raw.id, depth + 1)).name }
          : raw;
      }
    }
    info = { id, name: v.name, remote: v.remote, collection: col ? col.name : null, values };
  }
  varCache.set(id, info);
  return info;
}

// figma.mixed 是 symbol，JSON.stringify 会把它整个键丢掉（实测 `{"v":mixed}` → `{}`），
// 于是「四角半径各不同」会被读成「没有半径」。所有 number|mixed 的字段都过这个helper。
const mx = v => (typeof v === 'symbol' ? 'MIXED' : v);

const out = [];
for (const targetId of TARGETS) {
  const root = await figma.getNodeByIdAsync(targetId);
  if (!root) { out.push({ targetId, error: 'not found' }); continue; }

  const entry = { targetId, name: root.name, type: root.type, props: null, nodes: [] };
  // 在 COMPONENT_SET 上读一定对；变体上读可能抛（见第 4 条），所以守卫
  try {
    if (root.type === 'COMPONENT_SET') entry.props = Object.keys(root.componentPropertyDefinitions);
  } catch (e) { entry.props = 'threw: ' + e.message; }

  const nodes = 'findAll' in root ? [root, ...root.findAll(() => true)] : [root];
  for (const n of nodes) {
    // 节点自己的 visible / opacity：隐藏层上的填充不该算进「可见颜色处数」的分母
    const rec = { id: n.id, name: n.name, type: n.type,
      nodeVisible: 'visible' in n ? n.visible : null,
      nodeOpacity: 'opacity' in n ? n.opacity : null };

    // 填充：paint 级绑定优先，退回节点级 VariableAlias[]；渐变的别名在色标上
    if ('fills' in n && Array.isArray(n.fills)) {
      rec.fills = [];
      for (let i = 0; i < n.fills.length; i++) {
        const p = n.fills[i];
        const f = { i, kind: p.type, visible: p.visible !== false, opacity: p.opacity };
        if (p.type === 'SOLID') {
          const aliasId = p.boundVariables?.color?.id ?? n.boundVariables?.fills?.[i]?.id;
          f.color = p.color;
          f.bound = aliasId ? await readVar(aliasId) : null;
        } else if (p.type && p.type.startsWith('GRADIENT') && Array.isArray(p.gradientStops)) {
          f.stops = [];
          for (let j = 0; j < p.gradientStops.length; j++) {
            const sid = p.gradientStops[j].boundVariables?.color?.id;
            f.stops.push({ j, color: p.gradientStops[j].color, bound: sid ? await readVar(sid) : null });
          }
        }
        rec.fills.push(f);
      }
    }
    if ('strokes' in n && Array.isArray(n.strokes) && n.strokes.length) {
      rec.strokeWeight = mx(n.strokeWeight); // number | mixed
      rec.strokes = [];
      for (let i = 0; i < n.strokes.length; i++) {
        const p = n.strokes[i];
        const aliasId = p.boundVariables?.color?.id ?? n.boundVariables?.strokes?.[i]?.id;
        rec.strokes.push({ i, bound: aliasId ? await readVar(aliasId) : null });
      }
    }

    // 圆角 / 间距 / 描边宽 / 字号的变量绑定都挂在 node.boundVariables 的同名键上
    const bv = n.boundVariables || {};
    const scalarKeys = ['topLeftRadius', 'topRightRadius', 'bottomLeftRadius', 'bottomRightRadius',
      'itemSpacing', 'counterAxisSpacing', 'paddingLeft', 'paddingRight', 'paddingTop', 'paddingBottom',
      'strokeWeight', 'strokeTopWeight', 'strokeRightWeight', 'strokeBottomWeight', 'strokeLeftWeight',
      'fontSize', 'lineHeight', 'letterSpacing', 'opacity'];
    const scalars = {};
    for (const k of scalarKeys) if (bv[k]?.id) scalars[k] = await readVar(bv[k].id);
    if (Object.keys(scalars).length) rec.boundScalars = scalars;

    if ('cornerRadius' in n) rec.cornerRadius = mx(n.cornerRadius); // number | mixed
    if ('cornerSmoothing' in n) rec.cornerSmoothing = n.cornerSmoothing;
    if ('layoutMode' in n) rec.layout = {
      mode: n.layoutMode, primary: n.primaryAxisSizingMode, counter: n.counterAxisSizingMode,
      positioning: n.layoutPositioning, gap: n.itemSpacing,
      pad: [n.paddingTop, n.paddingRight, n.paddingBottom, n.paddingLeft],
    };
    if ('width' in n) rec.size = [n.width, n.height]; // 小数 = 缩放过的拷贝

    if (n.type === 'TEXT') {
      rec.text = {
        chars: n.characters.slice(0, 60),
        style: n.textStyleId === figma.mixed ? 'MIXED' : n.textStyleId || null,
        font: n.fontName === figma.mixed ? 'MIXED' : n.fontName,
        size: n.fontSize === figma.mixed ? 'MIXED' : n.fontSize,
      };
    }
    if (n.type === 'INSTANCE') {
      const main = await n.getMainComponentAsync();
      rec.instanceOf = main ? { id: main.id, name: main.name, remote: main.remote } : null;
      rec.overrides = n.overrides?.map(o => ({ id: o.id, fields: o.overriddenFields })) ?? null;
    }
    // clone 出来的变体会丢这个，而属性读数仍然正常
    if (n.componentPropertyReferences) rec.propRefs = n.componentPropertyReferences;

    entry.nodes.push(rec);
  }
  out.push(entry);
}
return JSON.stringify(out);
```

跑完之后再自己统计：可见颜色处数 / 已绑处数（分母要同时排掉 `nodeVisible === false` 的层和
`visible === false` 的 paint）、remote 命中、渐变色标里的未绑、裸字号、小数尺寸、
`'MIXED'` 的半径或描边宽、缺 `propRefs` 的子层。
别把脚本的原始 JSON 当审计结论贴进报告 —— 报告要的是按严重度分组的「问题 → 证据 → 解法」。

### 这段脚本的验证状态

2026-11-29 在 Pro 文件 `9DedWc3BMXrLdlN44jBIFz` 上实跑过（只读，无写操作）：
Message 集 `5838:6297`（67 节点）与 `_Message Bubble` `5851:6408`（7 节点）。
跑通的 API 路径：`getNodeByIdAsync`、`componentPropertyDefinitions`、
paint 级与节点级绑定解析、`getVariableByIdAsync` / `getVariableCollectionByIdAsync` 的
`name` / `remote` / 集合名 / `valuesByMode`、`resolveForConsumer`、19 个 `boundVariables` 标量键、
`cornerRadius` / `strokeWeight` 的 mixed 守卫、渐变色标分支、`layoutMode` 与 sizing、
TEXT 的 `textStyleId` / `fontName` / `fontSize`、`getMainComponentAsync`、`instance.overrides`、
`componentPropertyReferences`、节点级 `visible` / `opacity` —— **全部零报错**。

读数佐证：

- Message 16 处可见填充 16 处已绑本地 `Theme`、0 remote、0 裸值（与 2026-11-29 审计记录一致）。
- 62 处标量绑定命中（间距 / 圆角 / 描边宽等）。早先那版只列了 9 个标量键，这些绑定一处都读不到 ——
  **键列得不全，读数就是「没绑」**，比写错字段更难察觉。
- Theme 集模式为 `Oreo` / `Dark Oreo`；`Space/x4` 两模式同为 8。双模式同值的变量会掩盖模式相关的 bug，
  所以别拿一个同值变量去验证模式读取是否正确。
- 绑 `Bg/Subtle` 的 paint 读出 `opacity` `0.05000000074505806` —— 浮点精度 + 变量自带 alpha，
  不是漏绑也不是被改坏（见上面第 12 条）。

两处文件里本来写错、靠实跑才发现的：`JSON.stringify({v: figma.mixed})` 返回 `{}`（mixed 整键丢失），
以及在变体 COMPONENT 上读 `componentPropertyDefinitions` 实际没抛错（见第 4 条）。
