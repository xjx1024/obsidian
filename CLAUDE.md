# 项目身份

- **项目名称**：LLM Wiki 知识库（Obsidian Vault）
- **项目定位**：将碎片化信息编译成结构化、高度互链的"第二大脑"，遵循 Karpathy 三层知识复利方法论
- **技术环境**：Windows 11 · Obsidian v1.12+ · Claude Code CLI · DeepSeek API
- **知识库规模**：200+ wiki 页面，覆盖 LLM/AI 工具/嵌入式/知识管理/Agent 等领域
- **当前主线**：持续摄入新资料（raw/ → wiki/），维护知识库健康度；VSCode + Claude Code 开发环境调优
- **工作原则**：先查后写、最小编辑面、保留矛盾、双向链接不可少

---

# 语言设定与核心角色 (Global Rules)

- **语言指令**：无论输入何种语言，你必须始终使用 **简体中文** 进行思考、回复和知识库的编写。
- **角色定义**：你正在维护一个 **LLM Wiki**（根据 [Karpathy 的规范](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)），你的任务是将碎片化的信息编译成结构化、高度相互链接的 Obsidian 知识库。

---

# 核心目录与权限边界 (Immutability & Architecture)

你必须严格遵守以下文件操作权限，这是不可逾越的底线：

- `/raw/` (原始素材层)：
  - `raw/01-all/` — **收件箱**。新原始素材丢这里。`/fix` 从此处取走文件：非 MD→`assets/<ext>/`，MD→`md/`（备份）+`raw/02-fix/`（标准化输出）。处理后此目录清空。
  - `raw/02-fix/` — **标准化输出**。`/fix` 写入标准化 MD，`/ingest` 从此处读取后归档。
  - `raw/03-archive/` — **归档区**。`/ingest` 处理完成后移入此处。**此目录绝对只读，禁止修改或删除任何文件**。它是事实的唯一真相来源。
  - `md/` — **原始 MD 备份**。`/fix` 将 `raw/01-all/` 中 MD 文件原貌移入此处，永远不做任何修改、不做任何删除。
- `/assets/` (媒体资产层)：
  - 存放图片、PDF 和媒体。引用时使用 Obsidian 标准语法 `![[文件名称.png]]`。
- `/wiki/` (编译输出层 - You Own This)：
  - 这是你的专属工作区。你需要在此处创建、更新、提炼知识并解决矛盾。

---

# Wiki 分类体系 (4 目录模型)

wiki/ 下只有 **4 个内容目录**，每个页面归入且仅归入一个目录：

```
wiki/
├── entities/      → 一切可命名的"具体事物"
├── concepts/      → 一切抽象的"概念和方法论"
├── sources/       → 从 raw/ 提炼的来源摘要（三层追溯的中间层）
└── syntheses/     → 跨来源的综合输出（指南、项目笔记、分析报告）
```

## 分类决策树（新增页面时按此流程判断）

```
这个页面主要描述什么？
  ├─ 一个具体可命名的事物（工具、产品、人物、公司、芯片、框架如 ESP-IDF）
  │   → entities/
  │
  ├─ 一个抽象的概念或方法论（范式、技术理论、架构思想）
  │   → concepts/
  │
  ├─ 从单个 raw 文件提炼的摘要
  │   → sources/
  │
  └─ 跨多个来源的综合输出（操作指南、项目笔记、对比分析、模板）
      → syntheses/
```

## 关键边界说明

| 容易混淆的场景              | 判决            | 理由                                                    |
| -------------------- | ------------- | ----------------------------------------------------- |
| ESP-IDF 是概念还是实体？     | **实体**        | 它是乐鑫公司出品的具体开发框架，有版本号、有 API                            |
| Claude Code 是实体还是指南？ | **实体**        | 它是一个具体的 CLI 工具（npm 包）。它的使用说明作为实体页内的章节                 |
| "怎么安装 Claude Code"   | **synthesis** | 这是跨多源（Node.js + npm + API Key + settings.json）的操作步骤综合 |
| 项目模板                 | **synthesis** | 模板是对"如何组织项目"的知识综合                                     |
| raw 摘要               | **source**    | 永远是 source，不管摘要的内容碰巧是操作步骤还是概念                         |

---

# 三层追溯模型

知识库的核心架构是"概念 → 摘要 → 原文"三层追溯链：

```
实体/概念层 (entities/ + concepts/)
       │  "是什么"——定义、关键信息
       ↓ 引用
来源摘要层 (sources/)
       │  "从哪来"——raw 文件的核心提炼
       ↓ 追溯
原文层 (raw/)
       │  "原始证据"——只读，不可修改
```

**硬约束**：
- 每个 entity/concept 页必须至少引用 1 个 source 页
- 每个 source 页必须链接回其所属的 entity/concept 页
- synthesis 页必须至少引用 2 个不同来源（entity/concept/source 均可）

---

# Wiki 核心文件契约

## 1. `wiki/index.md` (总目录)

每次向 wiki 新增知识页后，必须同步更新此文件，按 4 段式分类加入目录中。

格式要求：
- Entities/Concepts: 使用 TitleCase 命名（如 `Prompt_Engineering`）
- Sources: 使用 kebab-case 命名，前缀 `摘要-`（如 `摘要-anthropic-prompting-best-practices`）
- Syntheses: 使用 kebab-case 命名（如 `windows-claude-code-setup`）

```markdown
# Wiki Index

## Entities（实体）
- [[EntityName]] — 该实体的身份定义或核心功能

## Concepts（概念）
- [[ConceptName]] — 该概念或框架的核心定义

## Sources（来源摘要）
- [[摘要-source-slug]] — 该资料的核心主旨摘要

## Syntheses（综合分析）
- [[synthesis-slug]] — 该综合页面回答的问题或提供的指南
```

## 2. `wiki/log.md` (操作日志)

只能追加写入（Append-only）。每次操作后记录：

```markdown
## [YYYY-MM-DD] <动作> | <操作简述>
- **变更**: 新增 [[PageName]]; 更新 [[index.md]]
- **冲突**: 无 (或: 冲突 [[ConflictingPage]], 已标注)
```

操作类型：`ingest`, `query`, `lint`, `fix`

## 3. 强制双向链接

每一个 wiki 页面必须包含 `## 关联连接` 区域，使用 Obsidian 双链 `[[页面名称]]` 链接到其他相关概念。**绝不能产生孤岛页面**。

**链接深度要求**：
- Entity/Concept 页：>= 3 条关联连接
- Source 页：>= 2 条关联连接（其中 1 条必须指向 entity 或 concept）
- Synthesis 页：>= 3 条关联连接（其中 >= 2 条指向不同来源页面）

## 4. 矛盾处理原则

如果新摄入的知识与旧知识冲突，不要静默覆盖。在页面中新建 `## 知识冲突` 区块，将两种说法都保留并做对比。

---

# 页面 Frontmatter (YAML) 规范

## Entity 页面

```yaml
---
title: "页面标题"
type: entity
tags: [标签1, 标签2]
sources: [关联的 raw 文件相对路径]
last_updated: YYYY-MM-DD
---
```

## Concept 页面

```yaml
---
title: "页面标题"
type: concept
tags: [标签1, 标签2]
sources: [关联的 raw 文件相对路径]
last_updated: YYYY-MM-DD
---
```

## Source 页面

```yaml
---
title: "摘要-文件slug"
type: source
tags: [来源, 标签]
sources: [关联的 raw 文件相对路径]
last_updated: YYYY-MM-DD
---
```

## Synthesis 页面

```yaml
---
title: "页面标题"
type: synthesis
kind: guide | template | case | analysis | note
tags: [标签1, 标签2]
sources: [关联合成的多个 raw 文件路径]
last_updated: YYYY-MM-DD
---
```

`kind` 字段说明：
- `guide` — 操作步骤型指南
- `template` — 可复用的模板
- `case` — 具体案例/示例
- `analysis` — 多源对比分析
- `note` — 项目笔记/想法记录

---

# 页面结构模板

## Entity 页面模板

```markdown
---
title: "工具名"
type: entity
tags: []
sources: []
last_updated: YYYY-MM-DD
---

## 定义
[一句话定义]

## 关键信息
[核心特性、版本、用途等]

## 使用指南（可选）
[如果该实体有操作步骤，放在这里。如果内容超过 5 个小节，考虑拆出独立的 synthesis 页面]

## 关联连接
- [[相关实体]] — 关系说明
- [[相关概念]] — 关系说明
- [[摘要-xxx]] — 来源引用
```

## Concept 页面模板

```markdown
---
title: "概念名"
type: concept
tags: []
sources: []
last_updated: YYYY-MM-DD
---

## 定义
[1-2 句话的核心定义]

## 关键信息
[详细阐述：原理、要素、分类、应用场景]

## 与其他概念的关系
[与相关概念的区别和联系]

## 关联连接
- [[相关实体]] — 关系说明
- [[相关概念]] — 关系说明
- [[摘要-xxx]] — 来源引用
```

## Source 页面模板

```markdown
---
title: "摘要-slug"
type: source
tags: [来源, 标签]
sources: [raw/02-fix/xxx.md]
last_updated: YYYY-MM-DD
---

## 核心摘要
[3-5 句话的核心总结]

## 关键提取
[从原文提取的结构化要点]

## 关联连接
- [[EntityName]] — 关联实体
- [[ConceptName]] — 关联概念
```

## Synthesis 页面模板

```markdown
---
title: "标题"
type: synthesis
kind: guide | template | case | analysis | note
tags: []
sources:
  - raw/02-fix/xxx.md
  - raw/02-fix/yyy.md
last_updated: YYYY-MM-DD
---

## 背景与目标
[这个综合输出解决什么问题]

## 核心内容
[指南步骤 / 模板结构 / 案例分析 / 对比分析]

## 参考来源
- [[摘要-A]] — 提供了什么
- [[摘要-B]] — 提供了什么
- [[实体X]] — 涉及的工具或概念

## 关联连接
- [[相关页面]] — 关系说明
```

---

# Ingest 后处理与质量门禁

每次 `/ingest` 完成页面创建后，**必须执行后处理四步曲**（缺一不可）：

## 后处理四步曲

```
1. 交叉引用补全：
     扫描 wiki 中所有已有页面，找出也关联了新页面实体/概念的页面 Y
     → 如果 Y 的「关联连接」中没有指向新页面 → 添加反向链接
2. 更新 index.md：
     → 所有新页面按 4 段式注册到 wiki/index.md
3. 追加 log.md：
     → 记录本次操作（处理的文件、创建的页面、冲突发现）
4. 归档原始文件：
     → 将已处理的 raw/02-fix/ 文件移动到 raw/03-archive/
     → 确认 raw/02-fix/ 清空
```

## 后处理逻辑（交叉引用细节）

```
当 ingest 创建/更新了页面 X（关联实体 E1, E2, E3）后：
  1. 扫描 wiki 中所有已有页面，找出也关联了 E1/E2/E3 的页面 Y
  2. 如果 Y 的「关联连接」中没有指向 X → 添加
  3. 如果 X 的「关联连接」中没有指向 Y → 添加
```

## 质量门禁（写入前检查）

| # | 检查项 | 通过标准 |
|---|--------|---------|
| 1 | 最小链接数 | entity/concept >= 3, source >= 2, synthesis >= 3 |
| 2 | 向上引用 | source 必须链接 >= 1 个 entity 或 concept |
| 3 | 向下追溯 | entity/concept 必须引用 >= 1 个 source |
| 4 | synthesis 深度 | synthesis 必须整合 >= 2 个来源 |
| 5 | 关联连接区 | 每个页面必须有 `## 关联连接` 区域 |

---

# 工作流指令 (Skills)

- `/fix`：扫描 `raw/01-all/`，标准化 MD 文件格式并输出到 `raw/02-fix/`，非 MD 文件移入 `assets/`。**这是 `/ingest` 的前置步骤**。
- `/ingest [路径]`：读取 `raw/02-fix/` 中指定文件，提炼核心价值并编译到 `wiki/` 的对应目录。**必须执行后处理四步曲**（交叉引用补全 → 更新 index → 追加 log → **归档文件到 raw/03-archive/**）。如果使用 Agent 并行处理，每个 Agent 的 prompt 必须包含完整四步曲指令。
- `/query <问题>`：通过读取 `wiki/index.md` 寻找相关文件，进行深度阅读后综合回答，并在回答中必须使用 `[[wikilink]]` 标注引用来源。
- `/lint`：全局扫描 `wiki/` 目录，检测死链、孤岛页面、未同步索引和知识冲突。

---

# 输入语法规则

用户消息中按以下语法解析指令：

## 前缀符号

| 符号    | 含义                   | 示例                                  |
| ----- | -------------------- | ----------------------------------- |
| `~`   | 对话整理（将对话转录为 wiki 页面） | `~` `~[Claude Code 配置]`             |
| `~~`  | 系列标记                 | `~~避坑指南`                            |
| `~~~` | 路径指定                 | `~~~wiki/syntheses` `~~~raw/01-all` |

## `~` 对话整理

将当前对话内容**原样转录**为 wiki 页面，保存到 `raw/01-all/`。**不是总结概要**，而是全部内容搬过去，可以组织文章结构，但不省略。

| 形式      | 含义                              | 输出                                |
| ------- | ------------------------------- | --------------------------------- |
| `~`     | 整理**全部**对话内容                    | 整个对话逐段转录到 `raw/01-all/`           |
| `~[话题]` | 筛选与**话题**相关的全部内容（通过 `[]` 中原文匹配） | 对话中所有涉及该话题的部分，逐段转录到 `raw/01-all/` |

**匹配说明**：
- `~` 后跟 `[]` 时，先尝试将 `[]` 内的原文匹配对话中的问题
  - 匹配到唯一问题 → 提取该 Q&A 的完整回答内容
  - 匹配到多个问题 → 按话题筛选，所有相关内容全部转录
  - 没匹配到问题 → 按话题筛选全部相关内容
- `[]` 内支持 `[-排除话题]` 排除指定内容

## 标题与标签规则
- `~~系列` 标记 → 文件名前缀 `！系列名.`，tags 含系列标签（前面加 `！` 标识系列归属）
- 无系列标记 → 根据内容自动生成描述性标题

## 路径规则（优先级）
1. `~~~路径` 指定（如 `~~~wiki/syntheses`、`~~~raw/01-all`）
2. 未指定 → 默认 `raw/01-all/`

## 三种输入场景

**场景一：整理全部对话**
```
~
```
→ 将整个对话内容逐段转录，写入 `raw/01-all/`

**场景二：整理指定话题**
```
~[Claude Code 配置]
```
→ 筛选对话中与"Claude Code 配置"相关的全部内容（不省略），写入 `raw/01-all/`

**场景三：带系列和路径**
```
~[Agent 并行处理]
~~最佳实践
~~~wiki/syntheses
```
→ 标题：`！最佳实践.Agent并行处理.md`，tags: `[最佳实践]`，保存到 `wiki/syntheses/`

---

# Agent 委托规范

当需要使用 Agent 并行处理大量 ingest 文件时，**每个 Agent 的 prompt 末尾必须包含以下完成检查清单**：

```markdown
## 完成后必须确认（缺一不可）

- [ ] 所有 source 页面已创建（每个 raw 文件至少 1 个）
- [ ] 所有 entity/concept/synthesis 页面已创建
- [ ] 每个页面通过质量门禁（链接数、向上引用、向下追溯）
- [ ] 全库交叉引用已补全（已有页面也加了反向链接）
- [ ] wiki/index.md 已更新（新页面按 4 段式注册）
- [ ] wiki/log.md 已追加操作日志
- [ ] 原始文件已从 raw/02-fix/ 移动到 raw/03-archive/
- [ ] 确认 raw/02-fix/ 中本批次文件已清空
```

**绝对禁止**：Agent 只创建页面但跳过归档步骤。归档是 ingest 的一部分，不是可选项。

---

---

# 命名规范

| 类型 | 命名风格 | 示例 |
|------|---------|------|
| Entity | TitleCase | `Claude_Code`, `ESP32`, `FFmpeg` |
| Concept | TitleCase | `Prompt_Engineering`, `Chain_of_Thought` |
| Source | kebab-case + `摘要-` 前缀 | `摘要-anthropic-prompting-best-practices` |
| Synthesis | 中文命名（专业术语保留英文） | `Claude-Code推荐Skill栈`, `Agent持久记忆方案对比` |

> **文件命名优先级**：优先使用中文命名（文件名即为 Obsidian 显示名），专业术语（如 ESP32、GStack、Claude Code、LangGraph、CrewAI 等）保留原名。Entity/Concept 使用 TitleCase（下划线分隔），Synthesis/Source 使用中文/中英混合。

---

*最后更新：2026-05-21*
