# 交互说明 — 代码参考

## 一、复杂流程拆分

超过 8 步按子流程分节：

```
### 子流程 A：填写表单
1. …
### 子流程 B：提交与结果
1. …
```

## 二、状态机写法

```text
[草稿] --提交--> [审核中]
[审核中] --通过--> [已通过]
[审核中] --驳回--> [已驳回] --重新编辑--> [草稿]
[已通过] --撤回(仅24h内)--> [草稿]
```

每条线补充：触发角色、前置条件、接口、成功/失败 UI。

## 三、通用组件交互模式

以下为默认行为，交互说明中**行为一致可不写**，仅当不同时标注。

### 弹窗/抽屉
| 行为 | 默认规则 |
|------|----------|
| 打开 | 遮罩淡入 + 内容上移 250ms ease-out |
| 关闭 | × / 遮罩点击 / ESC |
| 编辑中关闭 | 二次确认「放弃编辑？」 |
| 多层 | 遮罩叠加变深，关闭只关最上层 |

### 列表
| 行为 | 默认规则 |
|------|----------|
| 分页 | 每页 20 条，下拉加载更多 |
| 搜索 | 防抖 300ms → 重置第 1 页 |
| 无更多 | 底部「没有更多了」 |

### 表单提交
```
点击提交 →
  前端校验 → 不通过 → 标红首个错误字段，滚动可见
              通过 → 按钮 disabled + loading →
                请求 → 成功 → Toast/跳转
                     → 失败 → 提示 + 按钮恢复
```

### 接口错误码 → UI 映射

| HTTP / 错误码 | Web 端 | 移动端 |
|---------------|---------|--------|
| 200 + 有数据 | 渲染列表 | 渲染列表 |
| 200 + 空数据 | 空态 | 空态（居中插画 + 文案） |
| 401 | 跳登录页 | 弹窗「登录已过期」→ 跳登录 → 回原页 |
| 403 | 无权限提示页 | 全屏无权限页（含返回按钮） |
| 409 | 弹窗「数据已更新，请刷新」 | 同左 |
| 500 / timeout | 错误态 + 重试按钮 | 全屏错误页 + 重试 / 下拉刷新重试 |
| 无网络 | 同上 | 顶部横条「网络不可用」+ 全屏断网占位页 |

## 三.B 移动端通用组件交互模式

以下为移动端默认行为，交互说明中**行为一致可不写**。

### ActionSheet / BottomSheet
| 行为 | 默认规则 |
|------|----------|
| 打开 | 底部滑入 300ms ease-out，遮罩淡入 |
| 关闭 | 下滑到底 / 点击遮罩 / 点击「取消」 |
| 安全区 | 底部留出 Home Indicator 安全距离 |

### 移动端列表
| 行为 | 默认规则 |
|------|----------|
| 下拉刷新 | 下拉 > 60px 松手触发，回弹 + loading 指示器 |
| 上拉加载 | 距底部 200px 自动请求下一页，底部 loading 指示器 |
| 列表尾 | 最后一页底部显示「没有更多了」 |
| 空列表 | 居中插画 + 文案（可含操作按钮） |

### 移动端表单
```
点击输入框 → 弹出对应键盘 → 页面上推（避免遮挡）
  填写完成 → 点击「完成」或下一个输入框 → 自动跳转
  点击非输入区域 → 收起键盘
  滚动页面 → 收起键盘
  提交 → 同 Web（校验→loading→结果）
```

### 移动端 Toast
| 行为 | 默认规则 |
|------|----------|
| 位置 | 屏幕居中（非顶部） |
| 时长 | 1.5s 自动消失 |
| 交互 | 不可点击，不阻塞操作 |
| 带图标 | 成功=✓ / 失败=✕ / 加载=spinner |

### 移动端导航
| 行为 | 默认规则 |
|------|----------|
| 返回 | 左上角返回箭头 + iOS 侧滑手势 + Android 系统返回键 |
| 导航栏 | 中间标题，左返回，右操作按钮 |
| Tab 切换 | 保持各 Tab 页面状态和滚动位置 |
| 页面转场 | push → 右滑入；pop → 左滑出 |

---

## 四、Figma 标注卡片代码参考

### 字体加载

```js
let fontFamily = 'Noto Sans SC';
try {
  await figma.loadFontAsync({ family: 'Noto Sans SC', style: 'Regular' });
  await figma.loadFontAsync({ family: 'Noto Sans SC', style: 'Medium' });
  await figma.loadFontAsync({ family: 'Noto Sans SC', style: 'Bold' });
} catch(e) {
  fontFamily = 'Inter';
  await figma.loadFontAsync({ family: 'Inter', style: 'Regular' });
  await figma.loadFontAsync({ family: 'Inter', style: 'Medium' });
  await figma.loadFontAsync({ family: 'Inter', style: 'Bold' });
}
return { fontFamily };
```

### 找空位

```js
let maxBottom = 0;
for (const child of figma.currentPage.children) {
  maxBottom = Math.max(maxBottom, child.y + child.height);
}
const startY = maxBottom + 100;
```

### 颜色预设

```js
const COLORS = {
  feature:    { fill: {r:1,g:0.97,b:0.93},    stroke: {r:0.96,g:0.55,b:0.15}, title: {r:0.85,g:0.3,b:0} },
  navigation: { fill: {r:0.93,g:0.96,b:1},    stroke: {r:0.2,g:0.5,b:0.9},    title: {r:0.1,g:0.3,b:0.7} },
  exception:  { fill: {r:1,g:0.94,b:0.94},    stroke: {r:0.9,g:0.3,b:0.3},    title: {r:0.75,g:0.15,b:0.15} },
  pending:    { fill: {r:0.96,g:0.93,b:1},    stroke: {r:0.6,g:0.3,b:0.9},    title: {r:0.45,g:0.15,b:0.75} },
  variant:    { fill: {r:0.93,g:0.98,b:0.95}, stroke: {r:0.2,g:0.66,b:0.33},  title: {r:0.11,g:0.48,b:0.22} }
};
```

### createCard 函数

```js
function createCard(title, bodyLines, x, y, width, colors) {
  const card = figma.createFrame();
  card.name = '交互标注 - ' + title;
  card.layoutMode = 'VERTICAL';
  card.primaryAxisAlignItems = 'MIN';
  card.counterAxisAlignItems = 'MIN';
  card.paddingLeft = 32; card.paddingRight = 32;
  card.paddingTop = 28; card.paddingBottom = 28;
  card.itemSpacing = 12;
  card.resize(width, 100);
  card.layoutSizingHorizontal = 'FIXED';
  card.layoutSizingVertical = 'HUG';
  card.fills = [{ type: 'SOLID', color: colors.fill }];
  card.cornerRadius = 12;
  card.strokes = [{ type: 'SOLID', color: colors.stroke }];
  card.strokeWeight = 2;
  card.x = x; card.y = y;

  const t = figma.createText();
  t.fontName = { family: fontFamily, style: 'Bold' };
  t.characters = title;
  t.fontSize = 22;
  t.lineHeight = { unit: 'PIXELS', value: 32 };
  t.fills = [{ type: 'SOLID', color: colors.title }];
  t.textAutoResize = 'WIDTH_AND_HEIGHT';
  card.appendChild(t);

  const div = figma.createFrame();
  div.resize(width - 64, 1);
  div.fills = [{ type: 'SOLID', color: { ...colors.stroke, a: 0.4 } }];
  card.appendChild(div);
  div.layoutSizingHorizontal = 'FILL';

  for (const line of bodyLines) {
    if (typeof line === 'string') {
      const isSub = line.startsWith('## ');
      const clean = line.replace(/^## /, '');
      if (clean === '') continue;
      const txt = figma.createText();
      txt.fontName = { family: fontFamily, style: isSub ? 'Medium' : 'Regular' };
      txt.fontSize = isSub ? 16 : 14;
      txt.lineHeight = { unit: 'PIXELS', value: isSub ? 26 : 24 };
      txt.fills = [{ type: 'SOLID', color: isSub
        ? { r: 0.15, g: 0.15, b: 0.15 }
        : { r: 0.3, g: 0.3, b: 0.3 }
      }];
      txt.characters = clean;
      txt.textAutoResize = 'HEIGHT';
      card.appendChild(txt);
      txt.resize(width - 64, txt.height);
    }
  }

  figma.currentPage.appendChild(card);
  return card;
}
```

### bodyLines 内容格式

```js
const bodyLines = [
  '## 小节标题',
  '• 正文条目',
  '• 条件 → 结果',
  '',
  '## 另一个小节',
  '⚠️ 待确认：问题描述'
];
```

---

## 五、变体可视化代码参考

### 收集页面内组件信息

```js
const components = [];
const componentSets = [];

function collectComponents(node) {
  if (node.type === 'COMPONENT_SET') {
    componentSets.push({
      id: node.id, name: node.name,
      children: node.children.map(c => ({ id: c.id, name: c.name, type: c.type }))
    });
  } else if (node.type === 'COMPONENT') {
    components.push({
      id: node.id, name: node.name, key: node.key,
      parent: node.parent ? { id: node.parent.id, name: node.parent.name, type: node.parent.type } : null
    });
  }
  if ('children' in node) {
    for (const child of node.children) collectComponents(child);
  }
}

for (const child of figma.currentPage.children) collectComponents(child);
return { components, componentSets };
```

### 创建变体展示行

```js
function createVariantRow(parentCard, cardWidth) {
  const row = figma.createFrame();
  row.name = '变体展示';
  row.layoutMode = 'HORIZONTAL';
  row.primaryAxisAlignItems = 'MIN';
  row.counterAxisAlignItems = 'MIN';
  row.itemSpacing = 20;
  row.paddingLeft = 16; row.paddingRight = 16;
  row.paddingTop = 16; row.paddingBottom = 16;
  row.cornerRadius = 8;
  row.resize(cardWidth - 64, 100);
  row.fills = [{ type: 'SOLID', color: { r: 1, g: 1, b: 1 } }];
  row.strokes = [{ type: 'SOLID', color: { r: 0.9, g: 0.9, b: 0.9 } }];
  row.strokeWeight = 1;
  row.layoutSizingVertical = 'HUG';
  row.layoutWrap = 'WRAP';

  parentCard.appendChild(row);
  row.layoutSizingHorizontal = 'FILL';
  return row;
}
```

### 创建变体项

```js
async function createVariantItem(row, label, componentNode, variantProps) {
  const item = figma.createFrame();
  item.name = label;
  item.layoutMode = 'VERTICAL';
  item.primaryAxisAlignItems = 'CENTER';
  item.counterAxisAlignItems = 'CENTER';
  item.itemSpacing = 8;
  item.fills = [];
  item.layoutSizingHorizontal = 'HUG';
  item.layoutSizingVertical = 'HUG';

  const txt = figma.createText();
  txt.fontName = { family: fontFamily, style: 'Medium' };
  txt.characters = label;
  txt.fontSize = 12;
  txt.lineHeight = { unit: 'PIXELS', value: 18 };
  txt.fills = [{ type: 'SOLID', color: { r: 0.4, g: 0.4, b: 0.4 } }];
  txt.textAutoResize = 'WIDTH_AND_HEIGHT';
  item.appendChild(txt);

  let instance;
  if (componentNode.type === 'COMPONENT') {
    instance = componentNode.createInstance();
  } else if (componentNode.type === 'COMPONENT_SET') {
    const target = componentNode.children.find(c =>
      Object.entries(variantProps).every(([key, val]) => c.name.includes(key + '=' + val))
    );
    instance = target ? target.createInstance() : componentNode.defaultVariant.createInstance();
  }

  if (instance) item.appendChild(instance);
  row.appendChild(item);
  return item;
}
```

### 团队库组件导入

```js
const component = await figma.importComponentByKeyAsync(componentKey);
const instance = component.createInstance();
instance.setProperties({ 'State': 'Hover' });
```

### 通过实例 clone 切换变体

```js
const existingInstance = await figma.getNodeByIdAsync(instanceNodeId);
const cloned = existingInstance.clone();
cloned.setProperties({ 'State': 'Hover' });
row.appendChild(cloned);
```

---

## 六、缺失变体补全代码参考

### 从组件库拉取 ComponentSet 变体

```js
const compSet = await figma.importComponentSetByKeyAsync(componentSetKey);
const variantProps = compSet.componentPropertyDefinitions;
const variants = {};
for (const [key, def] of Object.entries(variantProps)) {
  if (def.type === 'VARIANT') {
    variants[key] = def.variantOptions;
  }
}
return { name: compSet.name, id: compSet.id, variantCount: compSet.children.length, variants };
```

### 批量创建缺失变体实例

```js
async function createMissingVariantRow(compSetKey, variantNames, parentCard, cardWidth) {
  const compSet = await figma.importComponentSetByKeyAsync(compSetKey);
  const row = createVariantRow(parentCard, cardWidth);

  for (const vName of variantNames) {
    const variant = compSet.children.find(c => c.name === vName);
    if (variant) {
      const inst = variant.createInstance();
      await createVariantItem(row, vName.split(', ').pop(), compSet, {});
    }
  }
  return row;
}
```

---

## 七、MD 备份内容要求

与 Figma 标注卡片内容一致，另外增加：

1. **文档头**：版本、需求链接、适用端、Figma 链接
2. **跳转关系图谱**：表格化（Figma 上是连线，MD 里用表格快速索引）
3. **画板信息**：重命名后的所有画板列表
4. **变体在 MD 中的表示**：

```markdown
| 状态 | 变体属性 | 来源贴纸/文字 | Figma 参考 |
|------|---------|-------------|-----------|
| 错误态 | State=Error | 「金额超限 → 红框」 | [查看](figma链接) |
```

---

## 八、连线工厂代码参考

### 8.1 颜色常量

```js
// 统一连线颜色 #6047FF
const CONN_COLOR = { r: 96/255, g: 71/255, b: 255/255 };  // {r:0.376, g:0.278, b:1.0}
```

### 8.2 通用工厂 `mkConnector`（自动选择路径方案）

```js
async function getBox(id) {
  const n = await figma.getNodeByIdAsync(id);
  return n ? n.absoluteBoundingBox : null;
}

// 主入口：根据源/目标空间关系自动选择路径方案
async function mkConnector(srcId, dstId, label, opts = {}) {
  const sb = await getBox(srcId);
  const db = await getBox(dstId);
  if (!sb || !db) return null;

  const color = opts.color || CONN_COLOR;
  const dashed = opts.dashed || false;
  const mxOffset = opts.mxOffset || 50;  // 多条同源/同终连线时错开用

  // 判断源·目标空间关系
  const srcRight = sb.x + sb.width;
  const dstLeft  = db.x;
  const dstRight = db.x + db.width;
  const srcCenterX = sb.x + sb.width/2;
  const dstCenterX = db.x + db.width/2;
  const verticallyAligned = Math.abs(srcCenterX - dstCenterX) < Math.max(sb.width, db.width) / 2;

  if (verticallyAligned && db.y > sb.y) {
    // 目标在源正下方 → 绕左空白 → 顶部进入
    return _connFromTop(sb, db, label, color, dashed, mxOffset);
  } else if (verticallyAligned && db.y < sb.y) {
    // 目标在源正上方 → 绕右空白 → 底部进入
    return _connFromBottom(sb, db, label, color, dashed, mxOffset);
  } else if (dstLeft > srcRight) {
    // 目标在源右侧 → 标准右进入
    return _connFromLeft(sb, db, label, color, dashed, mxOffset);
  } else if (srcRight > dstRight) {
    // 目标在源左侧 → 从右进入
    return _connFromRight(sb, db, label, color, dashed, mxOffset);
  }
  return _connFromLeft(sb, db, label, color, dashed, mxOffset);  // 兜底
}
```

### 8.3 路径方案 A：从目标左侧进入（最常用）

```js
async function _connFromLeft(sb, db, label, color, dashed, mxOffset) {
  const page = figma.currentPage;
  const x1 = sb.x + sb.width;            // 源右边
  const y1 = sb.y + sb.height / 2;       // 源竖中
  const x2 = db.x - 10;                  // 终点(目标左边 - 10)
  const y2 = db.y + db.height / 2;       // 目标竖中
  const mx = x1 + mxOffset;              // 转弯 x
  const ox = Math.min(x1, mx, x2);
  const oy = Math.min(y1, y2);

  const v = figma.createVector();
  v.name = 'PoC·连线·' + label;
  v.x = ox; v.y = oy;
  v.vectorPaths = [{
    windingRule: 'NONE',
    data: `M ${x1-ox} ${y1-oy} L ${mx-ox} ${y1-oy} L ${mx-ox} ${y2-oy} L ${x2-ox} ${y2-oy}`
  }];
  v.strokes = [{ type:'SOLID', color }];
  v.strokeWeight = 2.5;
  v.strokeCap = 'NONE';
  if (dashed) v.dashPattern = [10, 6];
  page.appendChild(v);

  // 终点三角形箭头（朝右）
  const arrow = figma.createVector();
  arrow.name = 'PoC·箭头·' + label;
  arrow.x = x2; arrow.y = y2 - 5;
  arrow.vectorPaths = [{ windingRule: 'NONZERO', data: 'M 0 0 L 0 10 L 10 5 Z' }];
  arrow.fills = [{ type:'SOLID', color }];
  arrow.strokes = [];
  page.appendChild(arrow);

  // 标签
  const t = figma.createText();
  t.fontName = { family: 'Inter', style: 'Medium' };
  t.fontSize = 14;
  t.characters = label;
  t.fills = [{ type:'SOLID', color }];
  t.x = mx + 6;
  t.y = (y1 + y2) / 2 - 22;
  page.appendChild(t);

  return { vectorId: v.id, arrowId: arrow.id, labelId: t.id };
}
```

### 8.4 路径方案 B：从目标顶部进入（同 column 向下）

```js
async function _connFromTop(sb, db, label, color, dashed, mxOffset) {
  const page = figma.currentPage;
  const x1 = sb.x;                        // 源左边（往左绕）
  const y1 = sb.y + sb.height / 2;
  const dst_top_x = db.x + db.width / 2;  // 目标顶部中心
  const dst_top_y = db.y - 10;
  const lx = x1 - mxOffset;               // 左侧转弯 x（负值，画板外）
  const my = db.y - 40;                   // 顶部上方 40px
  const ox = Math.min(x1, lx, dst_top_x);
  const oy = Math.min(y1, my, dst_top_y);

  const v = figma.createVector();
  v.name = 'PoC·连线·' + label;
  v.x = ox; v.y = oy;
  v.vectorPaths = [{
    windingRule: 'NONE',
    data: `M ${x1-ox} ${y1-oy} L ${lx-ox} ${y1-oy} L ${lx-ox} ${my-oy} L ${dst_top_x-ox} ${my-oy} L ${dst_top_x-ox} ${dst_top_y-oy}`
  }];
  v.strokes = [{ type:'SOLID', color }];
  v.strokeWeight = 2.5;
  v.strokeCap = 'NONE';
  if (dashed) v.dashPattern = [10, 6];
  page.appendChild(v);

  // 终点三角形箭头（朝下）
  const arrow = figma.createVector();
  arrow.name = 'PoC·箭头·' + label;
  arrow.x = dst_top_x - 5;
  arrow.y = dst_top_y;
  arrow.vectorPaths = [{ windingRule: 'NONZERO', data: 'M 0 0 L 10 0 L 5 10 Z' }];
  arrow.fills = [{ type:'SOLID', color }];
  arrow.strokes = [];
  page.appendChild(arrow);

  // 标签（贴在左侧竖向折线右下方）
  const t = figma.createText();
  t.fontName = { family: 'Inter', style: 'Medium' };
  t.fontSize = 14;
  t.characters = label;
  t.fills = [{ type:'SOLID', color }];
  t.textAutoResize = 'WIDTH_AND_HEIGHT';
  page.appendChild(t);
  t.x = lx - t.width - 8;
  t.y = y1 - 20;

  return { vectorId: v.id, arrowId: arrow.id, labelId: t.id };
}
```

### 8.5 路径方案 C/D：从右侧 / 从底部（简略，按需扩展）

`_connFromRight`：目标在源左侧 → 镜像 _connFromLeft，箭头朝左 `M 10 0 L 10 10 L 0 5 Z`。

`_connFromBottom`：目标在源正上方 → 镜像 _connFromTop，绕右空白，箭头朝上 `M 0 10 L 10 10 L 5 0 Z`。

### 8.6 多条同源/同终连线错开

```js
// 同源 → 不同目标：mxOffset 错开 50px / 条
await mkConnector('home.account-row', 'page.account',  '点击', { mxOffset: 50 });
await mkConnector('home.settings-row', 'page.settings', '点击', { mxOffset: 100 });
await mkConnector('home.about-row',   'page.about',    '点击', { mxOffset: 150 });

// 不同源 → 同终：mxOffset 都用默认 50，末段自然重合到 dst left，箭头堆叠 OK
await mkConnector('about.user-agreement-row', 'page.content', '用户协议·点击');
await mkConnector('about.privacy-row',         'page.content', '隐私·点击', { dashed: true });
await mkConnector('about.third-party-row',     'page.content', '第三方·点击', { dashed: true });
```

### 8.7 批量统一连线颜色

```js
// 把所有 PoC 连线/箭头/标签的颜色改为 #6047FF
const C = { r: 96/255, g: 71/255, b: 255/255 };
const page = figma.currentPage;
for (const v of page.findAll(n => n.type==='VECTOR' && n.name && n.name.startsWith('PoC·连线·'))) {
  v.strokes = [{ type:'SOLID', color: C }];
}
for (const v of page.findAll(n => n.type==='VECTOR' && n.name && n.name.startsWith('PoC·箭头·'))) {
  v.fills = [{ type:'SOLID', color: C }];
}
// 标签：按 characters 内容识别
const LABELS = new Set(['点击','未设置·点击','已设置·点击','用户协议·点击','隐私·点击','第三方·点击','确定','完成']);
for (const t of page.findAll(n => n.type==='TEXT' && LABELS.has(n.characters))) {
  t.fills = [{ type:'SOLID', color: C }];
}
```

---

## 九、贴纸工厂代码参考

### 9.1 颜色常量

```js
const STICKY_COLORS = {
  yellow: {  // STATE / RULES / ACTION / PERM / CONTENT
    fill:  { r: 1,    g: 0.96, b: 0.78 },   // #FFF5C7
    stroke:{ r: 0.93, g: 0.74, b: 0.18 },   // #EDBC2D
    title: { r: 0.5,  g: 0.36, b: 0.04 }    // #806004
  },
  purple: {  // ⚠️ TODO
    fill:  { r: 0.96, g: 0.93, b: 1    },   // #F5EDFF
    stroke:{ r: 0.6,  g: 0.3,  b: 0.9  },   // #994DE6
    title: { r: 0.45, g: 0.15, b: 0.75 }    // #7326BF
  },
  green: {   // 变体补全（大卡片用）
    fill:  { r: 0.93, g: 0.98, b: 0.95 },
    stroke:{ r: 0.2,  g: 0.66, b: 0.33 },
    title: { r: 0.11, g: 0.48, b: 0.22 }
  }
};
```

### 9.2 贴纸工厂 `mkSticky`

```js
async function mkSticky(frameId, title, lines, colors) {
  const page = figma.currentPage;
  const fb = (await figma.getNodeByIdAsync(frameId)).absoluteBoundingBox;

  const f = figma.createFrame();
  f.name = 'PoC·贴纸·' + title;
  f.layoutMode = 'VERTICAL';
  f.primaryAxisAlignItems = 'MIN';
  f.counterAxisAlignItems = 'MIN';
  f.paddingLeft = 12; f.paddingRight = 12;
  f.paddingTop = 10; f.paddingBottom = 10;
  f.itemSpacing = 6;
  f.resize(fb.width, 100);
  f.layoutSizingHorizontal = 'FIXED';
  f.layoutSizingVertical = 'HUG';
  f.fills = [{ type:'SOLID', color: colors.fill }];
  f.cornerRadius = 8;
  f.strokes = [{ type:'SOLID', color: colors.stroke }];
  f.strokeWeight = 1.5;
  // 关键定位：画板下方 100px、左对齐
  f.x = fb.x;
  f.y = fb.y + fb.height + 100;

  // 标题
  const t = figma.createText();
  t.fontName = { family: 'Inter', style: 'Bold' };
  t.fontSize = 12;
  t.characters = title;
  t.fills = [{ type:'SOLID', color: colors.title }];
  t.textAutoResize = 'WIDTH_AND_HEIGHT';
  f.appendChild(t);

  // 正文（每行单独 Text）
  const BODY = { r: 0.3, g: 0.3, b: 0.3 };
  for (const line of lines) {
    const txt = figma.createText();
    txt.fontName = { family: 'Inter', style: 'Regular' };
    txt.fontSize = 11;
    txt.lineHeight = { unit: 'PIXELS', value: 16 };
    txt.characters = line;
    txt.fills = [{ type:'SOLID', color: BODY }];
    txt.textAutoResize = 'HEIGHT';
    f.appendChild(txt);
    txt.resize(fb.width - 24, txt.height);
  }
  page.appendChild(f);
  return f.id;
}
```

### 9.3 使用示例

```js
await mkSticky('271:18018', 'STATE · 账号与安全', [
  'mount: GET /api/user/info',
  '接口error → 顶部红条 + 重试',
  '401 → 跳登录·回原页'
], STICKY_COLORS.yellow);

await mkSticky('271:18057', 'RULES · 密码校验', [
  '长度 8-16',
  '/[a-z]/ /[A-Z]/ /[0-9]/ /[!@#$%^&*]/',
  'types.filter(Boolean).length ≥ 2',
  '新≠原 · POST /api/pwd/change'
], STICKY_COLORS.yellow);

await mkSticky('271:18086', '⚠️ TODO · 安全密钥', [
  '首次设置：2 个输入框',
  '修改：3 个 (含原密钥)',
  '⚠ 后端是否合用一个接口？'
], STICKY_COLORS.purple);
```

---

## 十、画板重命名代码参考

```js
const renames = [
  ['271:18394', '我的-主页'],
  ['271:18018', '账号与安全'],
  ['271:18260', '修改头像-BottomSheet'],
  ['271:18332', '退出登录-Dialog'],
  // ...
];

for (const [id, name] of renames) {
  const n = await figma.getNodeByIdAsync(id);
  if (n) n.name = name;  // 安全：不触发字体校验
}
```

---

## 十一、完整工作流示例

```js
// === Step 1: 加载字体 ===
await figma.loadFontAsync({ family: 'Inter', style: 'Regular' });
await figma.loadFontAsync({ family: 'Inter', style: 'Medium' });
await figma.loadFontAsync({ family: 'Inter', style: 'Bold' });

// === Step 2: 重命名画板 ===
for (const [id, name] of renamesList) {
  const n = await figma.getNodeByIdAsync(id);
  if (n) n.name = name;
}

// === Step 3: 画连线 ===
await mkConnector('home.account-row', 'page.account-security', '点击', { mxOffset: 50 });
await mkConnector('home.settings-row', 'page.settings', '点击', { mxOffset: 100 });
// ... 所有跳转

// === Step 4: 创建贴纸 ===
await mkSticky('page.account-security', 'STATE · 账号与安全', [...], STICKY_COLORS.yellow);
// ... 所有贴纸

// === Step 5: 变体补全（绿色大卡片）===
// 见 §五-六 原有代码

// === Step 6: 验证 ===
// get_screenshot 关键节点
```
