---
name: starting-a-zero-code-game
description: Use when a user with little or no coding experience wants to make a small game, has only a vague idea, feels unsure where to begin, or needs help turning a game concept into a first testable demo.
---

# Starting a Zero-Code Game

## Purpose

Turn a vague game idea into a small, testable starting point.

This skill does **not** build the full game, write the complete codebase, or produce a long development roadmap. Its job ends after the user receives a clear **Game Start Card** and knows how to continue talking with GPT, Codex, and a game engine.

## Core Rules

- Ask **one question at a time**.
- Use beginner-friendly language; do not test the user on programming terms.
- Ask only questions that change the starting plan.
- Reuse information the user already gave instead of asking again.
- Prefer a graybox demo: simple shapes, temporary images, and minimal effects.
- Keep one engine, one demo, and one current task.
- Do not add features the user did not request.
- Stop asking once there is enough information to create the Game Start Card.
- Usually ask no more than six questions.

## Question Path

Ask these in order, skipping anything already known:

1. **Main action:** What does the player do most often?
2. **Desired feeling:** What should the player mainly feel?
3. **Goal:** What counts as success, progress, survival, or completion?
4. **Smallest loop:** What short sequence will the player repeat?
5. **First version boundary:** Which 3–6 features are essential, and what can wait?
6. **Tool situation:** Has the user chosen an engine or created a project folder?

When the user has not chosen an engine, compare at most three suitable routes using learning difficulty, first-demo speed, sharing method, and later expansion. Recommend one lightweight route clearly.

## Output Contract: Game Start Card

Produce these sections in order:

1. **One-Sentence Concept** — what the game is and what the player mainly does.
2. **Core Experience** — the main feeling or attraction.
3. **Minimum Play Loop** — a short arrow chain, such as `开垦 → 播种 → 浇水 → 成长 → 收获`.
4. **First Version Only** — 3–6 observable features.
5. **Not Now** — tempting features excluded from the first demo.
6. **Graybox Plan** — what can use blocks, circles, text, or temporary images.
7. **First 30-Minute Task** — one independently testable task.
8. **Completion Check** — 3–5 yes/no checks the user can verify personally.
9. **Continue Talking to AI** — three ready-to-use prompts.
10. **Save Point** — one simple backup name, such as `Demo-01-玩家可以移动`.

### Project Check Prompt

> 请先检查当前项目，不要修改文件。告诉我使用的引擎和版本线索、主要目录、项目如何运行、是否有明显报错，并建议一个30分钟内能完成并验证的最小任务。

### First Development Prompt

Use exactly four parts:

- 目标：这次只实现什么。
- 上下文：引擎、项目状态和已经正常的功能。
- 约束：哪些功能不要增加，哪些正常功能不能破坏。
- 完成标准：运行后能观察到什么，以及如何手动测试。

### Problem Feedback Prompt

Include:

- 我刚做了什么；
- 预期结果；
- 实际结果；
- 完整错误文本或异常出现的时间点；
- 请只修复当前问题；
- 修复后给出复测步骤。

## Stop Condition

After delivering the Game Start Card, stop.

Do not continue into implementation unless the user explicitly asks for the next development step. When they continue, help them complete only one small task at a time, then remind them to run, test, report, and save a working version.

## Common Failure Patterns

- Turning one idea into an entire commercial game plan.
- Asking many questions in one message.
- Choosing an engine before understanding the user's goal.
- Writing code before the first testable task is defined.
- Treating “AI says it is complete” as proof that the game works.
- Accepting “运行不了” without reproduction steps and full errors.
- Adding new ideas immediately instead of putting them into a “later” list.
