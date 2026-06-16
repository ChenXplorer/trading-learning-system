# Session Flows

## New Domain Track

Use when the user says "我想学习 X" and the track does not exist.

1. Normalize the domain name into a directory-safe track name.
2. Create `学习系统/领域/<领域名>/` with the standard files from `track-files.md`.
3. Open `.agents/skills/learning-goal/SKILL.md` and follow its goal-setting process.
4. Ask one goal question at a time. Do not provide examples after a pause question unless the source skill permits it.
5. After the user confirms the goal, write `学习目标.md`.
6. Draft the first `领域地图.md` and `学习路线图.md`. Mark uncertain parts as provisional.
7. Ask the user to confirm the first milestone before starting lesson one.

## Continue Existing Track

Use when the user says "继续学习" or "继续 <领域> 学习".

1. If the domain is ambiguous, ask which active track to continue.
2. Read the track goal, roadmap, recent log, and due review questions.
3. Start with due retrieval if any item is due.
4. State the session objective in one sentence.
5. Teach the next roadmap item or the user's requested concept.
6. Use at least one `learning-opportunities` style exercise.
7. Update logs and review queue.

## Learn a Concept

Use when the user asks for a concept inside a domain.

1. Identify the parent domain. If unclear, ask.
2. Check whether the concept supports the current track goal.
3. Apply first principles:
   - What problem does this concept solve?
   - What are the irreducible facts?
   - Which assumptions are conventions?
4. Apply systems thinking:
   - Where does it sit in the domain?
   - What inputs, outputs, feedback loops, and failure modes surround it?
5. Use examples only after the foundation is clear.
6. Ask an active exercise question and pause for the user.

## Review Session

Use when the user asks to review or be tested.

1. Read `待复习.md`.
2. Ask one retrieval question at a time.
3. Wait for the user's answer before giving feedback.
4. Mark questions as reinforced, still weak, or needs reteaching.
5. Add follow-up questions for weak areas.

## Drift Audit

Use every 3-5 sessions or on request.

1. Read `学习目标.md`, `学习路线图.md`, and the last 3-5 `学习日志.md` entries.
2. Compare actual topics with the North Star goal and current stage.
3. Classify recent work:
   - On-track
   - Useful detour
   - Unclear detour
   - New track candidate
4. If there is drift, ask the user to choose: continue detour, return to roadmap, split a new track, or revise the goal.
5. Write the decision to `学习路线图.md` and `当前学习状态.md`.

## Cross-Domain Link

Use when a concept clearly helps another track.

1. Write the connection in `总控/跨领域连接.md`.
2. Add a short pointer in each involved track's `学习日志.md` or `领域地图.md`.
3. Do not merge track goals unless the user explicitly asks.
