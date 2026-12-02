---
name: todo-plan-writer
description: Use when the user asks to整理需求为代办计划、待办文档、todo 文档、分阶段跟踪清单、验收清单, especially for project work that should be tracked over multiple future implementation sessions.
---

# Todo Plan Writer

## Overview

Use this skill to turn a large or multi-phase request into a durable todo plan document. The output should be a trackable implementation plan, not prose notes: it must include current problems, proposed solution, phased steps, acceptance criteria, open questions, and a final completion checklist.

## When to Use

Use when the user asks to:

- 整理成代办文档、待办计划、todo 文档
- 记录后续要做什么、哪些做了哪些没做
- 把一批需求拆成阶段和执行步骤
- 生成可以长期跟踪的开发计划

Do not use when the user is asking to implement immediately without needing a tracking document.

## File Location and Naming

Default behavior:

- If the repo has `docs/todo/`, create the file there.
- Otherwise create `docs/todo/` unless the user gives another location.
- Use Chinese filename when the user is working in Chinese.
- Filename format: `<主题>-未完成-YYYY-MM-DD.md`.
- If the plan is later completed, rename or update to `已完成` only when the user asks or when all checklist items are actually done.

Example:

```text
docs/todo/执行历史批次化与新增用例恢复改造-未完成-2026-06-02.md
```

## Required Document Shape

Use this structure unless the user requests a different format.

```markdown
# <主题>待办计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** <一句话说明最终目标。>

**Architecture:** <说明整体设计、模块关系、数据流或核心思路。>

**Tech Stack:** <列出涉及的技术栈、框架、已有模块。>

---

## 当前问题

### 1. <问题标题>

<说明当前问题、影响和根因。>

### 2. <问题标题>

<继续列出问题。>

---

## 解决方案

### 总体方案

<说明推荐方案。>

### 设计原则

- <原则 1>
- <原则 2>

---

## 交互边界

### <模块或页面>

<说明这个模块负责什么，不负责什么。>

---

## 状态规则

- [ ] <需要明确跟踪的规则或状态。>
- [ ] <另一条规则。>

---

## 分阶段计划

### Phase 1: <阶段名称>

**目标:** <该阶段完成后的结果。>

**Files:**
- Modify: `path/to/file`
- Create: `path/to/file`
- Test: `path/to/test`

- [ ] **Step 1: <步骤名>**

  <具体执行说明。>

  Expected:
  - <预期结果>

- [ ] **Step 2: <步骤名>**

  <具体执行说明。>

**验收标准:**

- <可验证标准 1>
- <可验证标准 2>

---

### Phase 2: <阶段名称>

...

---

## 待确认问题

- [ ] <需要用户或后续实现确认的问题。>

---

## 跟踪清单

- [ ] Phase 1 完成：<阶段名称>。
- [ ] Phase 2 完成：<阶段名称>。
```

## Writing Rules

- Match the user’s language. For Chinese project conversations, write the document in Chinese.
- Be concrete enough for future implementation: include file hints, API/data model implications, state rules, and test expectations when known.
- Keep implementation steps actionable. Avoid vague items such as “优化页面” unless paired with explicit behavior and acceptance criteria.
- Use checkbox syntax for all trackable work: `- [ ]`.
- Separate “当前问题”, “解决方案”, “分阶段计划”, “验收标准”, “待确认问题”, and “跟踪清单”.
- Do not mark anything complete unless it has already been implemented and verified.
- If requirements are too large, preserve the full scope but split phases so the first phase is independently shippable.
- If some details are uncertain, do not block the document; record them under “待确认问题”.

## Quality Checklist

Before finishing, verify:

- [ ] File path follows the requested or default location.
- [ ] Filename includes `未完成` and the current date.
- [ ] The document has Goal, Architecture, Tech Stack.
- [ ] Current problems explain why the work is needed.
- [ ] Each phase has a goal, files, steps, and acceptance criteria.
- [ ] There is a final tracking checklist.
- [ ] Open questions are captured instead of hidden.
- [ ] The final response links to the created file.

