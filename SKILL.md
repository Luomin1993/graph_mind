---
name: graph_mind
description: "文本化绘图：将概念描述转化为可交互的 HTML 概念图。输入一个待讲解的概念（论文知识点、备课内容等），输出一个 HTML 文件——它引用本地 img/ 素材库的 PNG 图片，以结构化布局+文字标注呈现概念，截图即为教学用概念图。支持树状图、流程图、环状图、对比图、结构解析图、组成架构图等多种图式。所有元素可拖拽、缩放、编辑。当用户需要制作知识讲解图、概念可视化、流程说明图时使用。"
---

# MosaicMind — 文本化绘图技能

## 架构概述 (Route C: HTML片段 + 交互外壳)

```
用户输入概念 ──→ LLM 理解概念 + 扫描 img/ 素材
                       │
                       ▼
              生成「内容片段」(节点 + 箭头 + 标注)
                       │
                       ▼
         注入到 shell.html 模板 → 输出完整 HTML
```

**核心原则**: LLM 只负责生成画布内容片段（节点、连线、文字），交互能力（拖拽/缩放/编辑/导出）全部由预构建的 `shell.html` 外壳提供。这样 token 消耗最低，交互体验最稳定。

---

## 执行流程

### Step 1 — 读取模板
读取技能目录下的模板文件：
```
<skill_dir>/assets/shell.html
```
完整记住 `DIAGRAM_CONTENT_START` 到 `DIAGRAM_CONTENT_END` 之间的标记位置。

### Step 2 — 扫描素材库
用 Glob 扫描用户本地的 `img/` 文件夹（相对于用户工作目录）：
```
img/*.png
img/*.jpg
img/*.svg
```
列出所有可用素材文件名（如 `素材_人1.png`, `素材_单位.png`, `素材_猫.png`），后续布局时从中选取合适的素材。

如果 `img/` 不存在或为空，提示用户创建并放入素材，然后继续——此时用纯文字+箭头+分组容器来绘图，不引用图片。

### Step 3 — 理解概念并选择图式
分析用户给出的概念，判断最适合的图式类型：

| 概念特征 | 推荐图式 | 说明 |
|----------|----------|------|
| 层级、分类、从属 | **树状图** | 根节点在上，逐层展开 |
| 步骤、顺序、因果链 | **流程图** | 线性或分支，带方向箭头 |
| 循环、迭代、互为因果 | **环状图** | 节点排成环形，箭头首尾相连 |
| 两组概念的异同 | **对比图** | 左右两列，无箭头，可有连线 |
| 事物的组成部分 | **结构解析图** | 中心放主体，四周放组成要素+标注 |
| 系统架构、层次分工 | **组成架构图** | 水平分层，每层放置对应模块 |

也可混合使用。如果用户明确指定了图式类型则直接采用。

### Step 4 — 生成内容片段
**只生成** `DIAGRAM_CONTENT_START` 到 `DIAGRAM_CONTENT_END` 之间的 HTML 片段，遵循下方的「内容生成规范」。

### Step 5 — 组装输出
1. 将 `shell.html` 完整复制到用户工作目录，命名为 `<概念名>_diagram.html`
2. 用 Edit 工具，将模板中 `DIAGRAM_CONTENT_START` 和 `DIAGRAM_CONTENT_END` 之间的占位内容替换为 Step 4 生成的内容片段
3. 告知用户在浏览器中打开该文件查看和微调

---

## 内容生成规范

### 元素类型与 CSS 类

#### 1. 节点 `.node`
```html
<div class="node" id="唯一ID" style="left:Xpx; top:Ypx; width:Wpx;">
  <img src="img/素材名.png" alt="描述">
  <div class="label">节点文字</div>
</div>
```
- `id` 必须唯一，用于箭头连接引用
- `left/top` 为画布上的绝对坐标（px）
- `width` 控制节点宽度，图片会自适应；省略则自动宽度
- 如果没有合适的素材图片，可省略 `<img>` 只保留 `.label`
- 可通过内联 style 设置背景色：`background: #e3f2fd; border-radius: 8px;`

#### 2. 箭头定义 `.arrow-def`
```html
<div class="arrow-def"
     data-from="源节点ID"
     data-to="目标节点ID"
     data-label="箭头上的文字（可选）"
     data-type="arrow"
     data-color="#555"
     data-dash=""
></div>
```
- `data-type`: `arrow`(单向,默认) | `line`(无箭头) | `double`(双向)
- `data-color`: 箭头颜色，默认 `#555`
- `data-dash`: 虚线样式，如 `"6,4"`，默认实线
- `data-width`: 线宽，默认 `2`

#### 3. 文字标注 `.text-note`
```html
<div class="text-note" style="left:Xpx; top:Ypx; font-size:14px;">
  自由文字标注内容
</div>
```
- 用于补充说明、注释、公式等
- 支持 `font-size`, `color`, `font-weight`, `max-width` 等内联样式

#### 4. 分组容器 `.group-box`
```html
<div class="group-box" style="left:Xpx; top:Ypx; width:Wpx; height:Hpx;">
  <div class="group-title">分组名称</div>
</div>
```
- 用于圈出一组相关节点，提供视觉分组
- 节点仍然独立定位，group-box 只是背景框
- z-index 自动在节点之下

#### 5. 图表标题 `.diagram-title`
```html
<div class="diagram-title" style="left:40px; top:30px;">
  概念图标题
</div>
```
- 每张图必须有一个标题
- 一般放在左上角 `(40, 30)`

#### 6. 徽标 `.badge`
```html
<div class="badge green" style="left:Xpx; top:Ypx;">标签文字</div>
```
- 颜色类: (默认蓝) `green` `red` `orange` `gray` `purple`
- 用于标记状态、类型、重要程度等

---

## 布局类型定位指南

画布坐标系: 左上角 (0,0)，向右 X 增大，向下 Y 增大。单位 px。

### 树状图
```
标题  (40, 30)
根节点 (center_x, 100)
第1层子节点均匀分布在 y=260, 间距 200px
第2层子节点均匀分布在 y=420, 间距 160px
...每层 y += 160
```
水平居中公式: 若 N 个节点，总宽 = (N-1)*间距，起始 x = center_x - 总宽/2

### 流程图
```
标题  (40, 30)
纵向: 节点从上到下，x 固定, y 每步 +160
横向: 节点从左到右，y 固定, x 每步 +220
分支: 用 group-box 框出并列路径
```

### 环状图
```
标题  (40, 30)
圆心 (cx, cy) = (500, 400), 半径 R = 200
N 个节点均匀分布:
  angle_i = -90° + i*(360°/N)
  x_i = cx + R * cos(angle_i) - 节点宽度/2
  y_i = cy + R * sin(angle_i) - 节点高度/2
箭头: 每个节点指向下一个，最后一个指向第一个
```

### 对比图
```
标题  (40, 30)
左列标题 (200, 100), 右列标题 (600, 100)
左列节点 x=150, 右列节点 x=550
每行 y 对齐，间距 120px
可用 group-box 分别框住左列和右列
连接用 data-type="line"(无箭头)
```

### 结构解析图
```
标题  (40, 30)
中心主体节点 (400, 350), 较大 width
周围要素节点围绕中心，间距 200px
箭头从要素指向中心（或从中心向外）
```

### 组成架构图
```
标题  (40, 30)
用 group-box 做水平层带:
  第1层 (60, 80,  width:800, height:120)  "表示层"
  第2层 (60, 220, width:800, height:120)  "业务层"
  第3层 (60, 360, width:800, height:120)  "数据层"
每层内的模块节点排列在对应 group-box 区域内
层间用箭头连接
```

---

## 样式规范

1. **坐标**: 所有元素使用 `left/top` 绝对定位，单位 px
2. **节点宽度**: 一般 80-140px，根据内容调整
3. **间距**: 节点间至少 120px，避免重叠
4. **配色**: 可通过内联 style 给节点加背景色，推荐柔和色系:
   - 蓝系: `#e3f2fd`, `#bbdefb`
   - 绿系: `#e8f5e9`, `#c8e6c9`
   - 橙系: `#fff3e0`, `#ffe0b2`
   - 紫系: `#f3e5f5`, `#e1bee7`
   - 灰系: `#f5f5f5`, `#eeeeee`
5. **字号**: 标题 22px, 节点标签 13px, 文字标注 14px, 徽标 11px
6. **图片引用**: `src="img/文件名.png"`，路径相对于输出 HTML 文件

---

## 质量检查清单

生成后自检:
- [ ] 有且仅有一个 `.diagram-title`
- [ ] 每个 `.node` 都有唯一 `id`
- [ ] 每个 `.arrow-def` 的 `data-from` 和 `data-to` 引用的 ID 真实存在
- [ ] 引用的 `img/xxx.png` 文件在素材库中确实存在（Step 2 扫描结果）
- [ ] 节点间无遮挡重叠（坐标检查: 任意两节点的矩形不严重相交）
- [ ] 文字标注内容准确，概念解释正确
- [ ] 图式类型与概念特征匹配

---

## 完整示例

**用户输入**: "请讲解 TCP 三次握手过程"

**Step 3 判断**: 步骤、顺序 → **流程图**

**Step 4 生成的内容片段**:

```html
<div class="diagram-title" style="left:40px; top:30px;">TCP 三次握手流程</div>

<!-- 分组：客户端 & 服务器 -->
<div class="group-box" style="left:80px; top:80px; width:200px; height:520px;">
  <div class="group-title">客户端 Client</div>
</div>
<div class="group-box" style="left:520px; top:80px; width:200px; height:520px;">
  <div class="group-title">服务器 Server</div>
</div>

<!-- 节点 -->
<div class="node" id="c1" style="left:110px; top:140px; width:140px; background:#e3f2fd; border-radius:8px;">
  <img src="img/素材_单位.png" alt="客户端">
  <div class="label">CLOSED → SYN_SENT</div>
</div>

<div class="node" id="s1" style="left:550px; top:140px; width:140px; background:#e8f5e9; border-radius:8px;">
  <img src="img/素材_单位.png" alt="服务器">
  <div class="label">LISTEN → SYN_RCVD</div>
</div>

<div class="node" id="c2" style="left:110px; top:340px; width:140px; background:#e3f2fd; border-radius:8px;">
  <div class="label">ESTABLISHED</div>
</div>

<div class="node" id="s2" style="left:550px; top:340px; width:140px; background:#e8f5e9; border-radius:8px;">
  <div class="label">ESTABLISHED</div>
</div>

<!-- 箭头：三次握手 -->
<div class="arrow-def" data-from="c1" data-to="s1" data-label="① SYN seq=x" data-color="#1a73e8"></div>
<div class="arrow-def" data-from="s1" data-to="c2" data-label="② SYN+ACK seq=y, ack=x+1" data-color="#34a853"></div>
<div class="arrow-def" data-from="c2" data-to="s2" data-label="③ ACK ack=y+1" data-color="#ea4335"></div>

<!-- 补充说明 -->
<div class="text-note" style="left:280px; top:510px; max-width:250px; color:#666;">
  三次握手确保双方收发能力正常，建立可靠的全双工连接。
</div>

<div class="badge green" style="left:310px; top:360px;">连接建立完成</div>
```

**Step 5**: 将 shell.html 复制为 `TCP三次握手_diagram.html`，替换内容区域，告知用户打开查看。
