# 📐 graph_mind — 文本化绘图技能

> **一句话版**：把你的概念丢给 AI，它从你的素材盒里挑积木，自动拼出一张可编辑的讲解图。
>
> **One-liner**: Toss your concept to AI — it picks pieces from your asset box and assembles an editable explanatory diagram.

---

## 🤔 这是什么？ / What is this?

你有没有过这种经历——

脑子里装满了概念关系，想画张图梳理一下，结果在 PPT 里拖框拖了两小时，对齐还没对上？

**graph_mind** 换了个思路：你攒素材，AI 来排版。

Ever spent two hours dragging boxes in PowerPoint just to explain one concept, only to end up with misaligned arrows and a headache?

**graph_mind** flips the script: *you collect the pieces, AI does the layout.*

---

## 💡 核心 Idea / The Big Idea

```
┌─────────────┐      ┌──────────────────┐      ┌────────────────┐
│  🧱 素材库  │ ───→ │  🤖 AI 智能建筑师│ ───→ │  🖼️ 可编辑活图  │
│  Your PNGs  │      │  LLM Architect   │      │  Editable HTML │
└─────────────┘      └──────────────────┘      └────────────────┘
```

把概念图制作从**创作问题**变成了**检索 + 排列组合问题**——而后者恰恰是 AI 最擅长的。

It turns diagram-making from a *creative problem* into a *retrieval + arrangement problem* — exactly what AI excels at.

---

## 🧱 三个角色 / Three Roles

| 角色 Role | 谁来做 Who | 比喻 Metaphor |
|---|---|---|
| **素材库** `img/` | 你 You | 🧱 乐高积木盒 — LEGO brick box |
| **AI 引擎** LLM | graph_mind | 👷 智能建筑师 — Smart architect |
| **外壳模板** `shell.html` | 预构建 Pre-built | 🏗️ 预制画布框架 — Pre-fab canvas |

你负责攒积木，AI 负责看图纸拼房子，外壳负责让一切可拖可改可交互。

You collect bricks. AI reads the blueprint and builds. The shell makes everything draggable, editable, and interactive.

---

## 🔄 工作流程 / Workflow

```
  📝 输入概念                    🔍 扫描素材库
  "TCP三次握手"       ──→      img/ 里有什么？
       │                            │
       ▼                            ▼
  🧠 AI 分析语义         ←──   匹配最贴近的 PNG
       │
       ▼
  📐 选择图式类型（六选一）
       │
       ▼
  ✂️ 生成 HTML 内容片段
       │
       ▼
  📦 注入 shell.html 模板
       │
       ▼
  🌐 输出：浏览器打开即用！
```

---

## 📊 六种图式 / Six Diagram Types

| 图式 Type | 图标 | 适用场景 When to use |
|---|---|---|
| **树状图** Tree | 🌳 | 层级、分类、从属关系 — Hierarchies |
| **流程图** Flow | ➡️ | 步骤、因果、过程推进 — Sequences |
| **环状图** Cycle | 🔄 | 循环、闭环、迭代反馈 — Loops |
| **对比图** Compare | ⚖️ | 并列对照（无箭头）— Side-by-side |
| **结构解析** Decompose | 🎯 | 整体拆解为部件 — Part breakdown |
| **架构图** Architecture | 🏗️ | 系统分层、模块协作 — System layers |

AI 会根据你的概念自动选型。当然，你也可以直接指定。

AI auto-selects the best type for your concept. Or you can just tell it which one.

---

## ✨ 输出的不是死图！/ It's Alive!

生成的 HTML 页面自带完整交互能力：

| 能力 Feature | 说明 Description |
|---|---|
| ☝️ **拖拽** Drag | 所有节点、文字、箭头均可拖动 |
| ✏️ **编辑** Edit | 双击文字即可修改内容 |
| 🔍 **缩放** Resize | 拖拽手柄调整图片大小 |
| ➕ **增删** Add/Delete | 工具栏一键添加文字、箭头，或删除选中元素 |
| 📷 **截图** Export | 浏览器截图即为最终成品 |

---

## 🚀 四大优势 / Why It's Cool

- ⚡ **省 Token** — 复用本地 PNG，不让 AI 从零画图，token 消耗极低
  *Low token cost — reuses local PNGs instead of generating graphics from scratch*

- 🎨 **高复用** — 同一套素材换个概念就能出新图，边际成本趋近于零
  *High reusability — same asset library, infinite diagrams*

- ✏️ **可编辑** — 输出是活的 HTML，不是死的截图，随时微调
  *Fully editable — it's a living HTML page, not a static image*

- 🎯 **智能匹配** — AI 自动分析概念结构、选择图式、匹配素材
  *Smart matching — AI auto-analyzes concept structure, picks diagram type & assets*

---

## 📁 文件结构 / File Structure

```
your-project/
├── img/                    ← 🧱 你的素材库 Your asset library
│   ├── 素材_人1.png
│   ├── 素材_猫.png
│   ├── 素材_单位.png
│   └── ...随便攒！Just keep collecting!
│
├── assets/
│   └── shell.html          ← 🏗️ 交互外壳模板 Interactive shell
│
└── output/
    └── TCP三次握手_diagram.html  ← 🌐 生成的概念图 Generated diagram
```

---

## 🎮 快速开始 / Quick Start

**第一步**：在 `img/` 文件夹里丢一些 PNG 素材（图标、人物、符号……越杂越好）

**Step 1**: Drop some PNG assets into `img/` (icons, characters, symbols… the messier the better)

**第二步**：告诉 AI 你想讲解什么概念

**Step 2**: Tell AI what concept you want to explain

```
请用 graph_mind 讲解"TCP 三次握手过程"
```

**第三步**：打开生成的 HTML，微调布局，截图分享 🎉

**Step 3**: Open the generated HTML, tweak the layout, screenshot & share 🎉

---

## 🧠 设计哲学 / Design Philosophy

> **"人类攒素材，AI 排版布局。"**
>
> *"Humans curate assets. AI arranges them."*

这不是让 AI 当画家——而是让 AI 当**建筑师**。

画家从白纸开始创作（昂贵、不可控）。建筑师从现有材料出发，理解需求，设计结构，把材料放到最合适的位置（高效、可预测、可调整）。

This doesn't ask AI to be a *painter* — it asks AI to be an **architect**.

A painter starts from a blank canvas (expensive, unpredictable). An architect starts from existing materials, understands requirements, designs structure, and places materials where they belong (efficient, predictable, adjustable).

---

*Built with 🧱 + 🤖 + ☕ — graph_mind*