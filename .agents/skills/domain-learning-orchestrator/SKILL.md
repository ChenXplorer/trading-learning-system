---
name: domain-learning-orchestrator
description: Coordinate long-running, multi-track domain learning inside this project. Use when the user says "我想学习...", "继续学习", "继续今天的学习", "复习", "检查有没有跑偏", asks to learn a field or concept over days/weeks/months, wants Codex to ask learning-goal questions, create a learning track directory, keep notes, generate a roadmap, run first-principles/systems/Bayesian/pre-mortem/Socratic learning workflows, or update files under 学习系统/.
---

# Domain Learning Orchestrator

Use this skill as the single entrypoint for low-friction learning. The user should be able to say only "我想学习 X" or "继续 X 学习"; Codex handles track setup, goal calibration, learning sessions, notes, retrieval practice, and drift checks.

## Core Rule

Keep the user's burden low, but do not silently invent their goals. Ask only the minimum question needed for the next irreversible step. If the user has not confirmed a long-term goal, use the `learning-goal` skill process before creating a full roadmap.

## Project Layout

Use this project-local structure:

```text
学习系统/
├── 总控/
│   ├── 学习轨道索引.md
│   ├── 当前学习状态.md
│   └── 跨领域连接.md
└── 领域/
    └── <领域名>/
        ├── 学习目标.md
        ├── 领域地图.md
        ├── 学习路线图.md
        ├── 学习日志.md
        ├── 待复习.md
        ├── 问题清单.md
        └── 学习素材.md
```

When creating or updating these files, read `references/track-files.md`.

## Source Skills

This orchestrator is a router. Prefer the installed source skills over reimplementing their methods:

- `learning-goal`: long-term goal setting, SMART/MCII, obstacles, if-then plans.
- `learning-opportunities`: active learning exercises, prediction, retrieval, teach-back, debugging-style practice.
- `first-principles-thinking` or `thinking-first-principles`: assumption stripping and reasoning from fundamentals.
- `thinking-systems`: system maps, feedback loops, second-order interactions.
- `thinking-bayesian`: prior/evidence/update reasoning.
- `thinking-pre-mortem`: failure pre-analysis for plans.
- `thinking-socratic`: clarifying vague or assumption-heavy requests.
- `thinking-second-order`: downstream consequences.

Before applying one of these methods in detail, open and read that skill's `SKILL.md` from the sibling `.agents/skills/<skill-name>/` directory. For source links and licenses, read `references/source-skills.md`.

## Intent Router

Classify the user's request first:

- **New track**: "我想学习 X", no existing `学习系统/领域/X/`.
- **Existing track continuation**: "继续 X 学习" or active track exists.
- **Single concept inside a track**: "我想学 X 里的 Y", "我对 Y 不懂".
- **Review**: "复习", "考考我", "回顾上次".
- **Drift audit**: "有没有跑偏", "检查目标偏移".
- **Roadmap adjustment**: "我想换目标", "调整计划".
- **Cross-domain integration**: a concept links multiple tracks.

For detailed flows, read `references/session-flows.md`.

## New Track Flow

1. Create the track directory and starter files only if they do not already exist.
2. Use `learning-goal` to elicit the goal. Follow its pause rules; do not answer your own questions.
3. After the user confirms the goal, write `学习目标.md`.
4. Build `领域地图.md` from first principles: core problems, primitives, major subdomains, common traps, and practical applications.
5. Build `学习路线图.md` as a 4-8 week plan unless the user specifies another horizon.
6. Update `总控/学习轨道索引.md` and `总控/当前学习状态.md`.
7. Start the first lesson only after confirming the track goal and first milestone.

## Learning Session Flow

For a normal session:

1. Read the track's `学习目标.md`, `领域地图.md`, `学习路线图.md`, recent `学习日志.md`, and due items in `待复习.md`.
2. State a compact session objective and ask for confirmation only if the objective is ambiguous.
3. Run a retrieval check before new teaching when there are due review questions.
4. Teach by composing source skills:
   - first principles for the concept's root problem;
   - systems thinking for where it sits in the field;
   - Bayesian/probabilistic thinking when evidence or uncertainty is central;
   - pre-mortem when planning practice or evaluating a strategy;
   - Socratic questioning when assumptions are vague.
5. Use `learning-opportunities` for at least one active exercise before the session ends.
6. Append to `学习日志.md`, add review questions to `待复习.md`, update `问题清单.md`, and adjust `当前学习状态.md`.
7. Run a short drift check: connect the session back to the North Star goal or explicitly mark it as an intentional detour.

## Drift Control

Do not let goals drift silently. If the current topic no longer serves the track goal, say so plainly and ask whether to:

- continue as an intentional deep dive,
- return to the roadmap,
- split the topic into a new track,
- update the track's North Star goal.

Run a stronger drift audit every 3-5 sessions or when the user asks.

## Multiple Tracks

Support parallel domains. If the user says "继续学习" and more than one track is active, ask which track to continue. Never mix notes between track directories. Put cross-domain insights in `学习系统/总控/跨领域连接.md` and optionally link them from each involved track's `学习日志.md`.

## Output Style

Keep interaction lightweight. Prefer one clear question at a pause point. End immediately after a learning exercise question when the source skill requires a pause. When writing notes, be concise enough that files remain useful after dozens of sessions.
