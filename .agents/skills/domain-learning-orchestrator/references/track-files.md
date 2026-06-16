# Track File Conventions

Use these files for every learning track under `学习系统/领域/<领域名>/`.

## 学习目标.md

Purpose: the North Star that prevents drift.

Recommended sections:

```markdown
# <领域名>学习目标

## 北极星目标

## 为什么重要

## 当前基础

## 时间与投入

## 成功标准

## 障碍与 If-Then 计划

## 最近一次显式调整
```

Only write goal content the user has confirmed. If the goal is provisional, mark it as `待确认`.

## 领域地图.md

Purpose: the map of the domain.

Recommended sections:

```markdown
# <领域名>领域地图

## 领域解决的根本问题

## 核心概念

## 子领域

## 常见误区

## 实践路径

## 与其他领域的连接
```

Keep it alive. Update it when a new important concept appears.

## 学习路线图.md

Purpose: pacing over weeks.

Recommended sections:

```markdown
# <领域名>学习路线图

## 总周期

## 阶段计划

## 当前阶段

## 下一步

## 调整记录
```

Use 4-8 weeks by default. Shorten or lengthen based on the user's stated time horizon.

## 学习日志.md

Purpose: session memory.

Append entries; do not rewrite history except to fix typos.

Entry format:

```markdown
## YYYY-MM-DD - <主题>

- 本节目标:
- 学到的关键点:
- 主动练习:
- 用户当前理解:
- 暴露的问题:
- 与北极星目标的关系:
- 下一步:
```

## 待复习.md

Purpose: retrieval queue.

Use concrete questions. Prefer questions that require the learner to generate an answer, not recognize one.

```markdown
# 待复习

## Due Now

## Later

- [ ] YYYY-MM-DD | <主题> | <问题>
```

## 问题清单.md

Purpose: open loops.

```markdown
# 问题清单

## 未解决

## 已解决
```

## 学习素材.md

Purpose: source list and user-provided materials.

```markdown
# 学习素材

## 待读

## 已读

## 值得复读
```

## 总控 Files

`学习系统/总控/学习轨道索引.md` tracks all domains, status, current stage, and next suggested action.

`学习系统/总控/当前学习状态.md` tracks the active domain, last session, due reviews, and immediate next step.

`学习系统/总控/跨领域连接.md` records reusable ideas that connect multiple tracks.
