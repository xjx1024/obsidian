---
name: input
description: 快速存入知识库。支持三种目标：/input/all → raw/01-all/（默认），/input/syntheses → wiki/syntheses/。自动生成文件名和 YAML frontmatter。
user-invocable: true
---

# input 技能：快速存入知识库

## 核心目标

将对话中的高价值内容一键存入知识库，省去手动新建文件的步骤。

```
对话内容 → /input/all       → raw/01-all/     → /fix → /ingest → wiki/
         → /input/syntheses → wiki/syntheses/ → 直接入库
         → /input（默认）   → raw/01-all/
```

## 触发条件

- `/input` 或 `/input/all` → 存入收件箱
- `/input/syntheses` → 直接存入综合分析
- 用户说"存入收件箱"、"新建synthesis"、"放入wiki"

## 执行流程

### 步骤 1：解析目标

| 命令 | 目标目录 | 用途 |
|------|---------|------|
| `/input` | `raw/01-all/` | 原始素材，待后续处理 |
| `/input/all` | `raw/01-all/` | 同上 |
| `/input/syntheses` | `wiki/syntheses/` | 综合输出，直接入库 |

### 步骤 2：获取标题

- `/input 标题` → 直接使用
- 只 `/input` → 询问标题

### 步骤 3：生成文件名

- `raw/01-all/`：`YYYY-MM-DD_标题.md`
- `wiki/syntheses/`：`标题.md`（kebab-case 风格，不带日期）

### 步骤 4：收集内容

从当前对话提取，或根据用户口述整理。内容必须**自包含**。

### 步骤 5：添加 frontmatter

**存入 raw/01-all/ 时：**
```yaml
---
title: "标题"
source: "Claude Code 对话"
created: YYYY-MM-DD
description: "一句话概述"
tags: [3-5个标签]
---
```

**存入 wiki/syntheses/ 时：**
```yaml
---
title: "标题"
type: synthesis
kind: analysis | guide | note
tags: [3-5个标签]
sources: [引用来源]
last_updated: YYYY-MM-DD
---
```

`kind` 取值：`analysis`（对比分析）、`guide`（操作指南）、`note`（项目笔记）

### 步骤 6：确认

```
✅ 已存入 raw/01-all/2026-05-07_标题.md
后续 /fix → /ingest 即可入库。
```

或：

```
✅ 已存入 wiki/syntheses/标题.md
记得更新 wiki/index.md 和 wiki/log.md。
```

---

## 硬约束

- `/input/all` 必须写入 `raw/01-all/`，`/input/syntheses` 必须写入 `wiki/syntheses/`
- raw 文件名带日期前缀 `YYYY-MM-DD_`，wiki 文件名不带
- 内容必须自包含，不依赖对话上下文
- 同名文件先询问覆盖还是改名
- 存入 syntheses 后提示用户更新 index.md 和 log.md
