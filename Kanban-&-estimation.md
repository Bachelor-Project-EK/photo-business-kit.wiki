# Kanban board & estimation

We use a Kanban board to manage work in progress and Fibonacci numbers to estimate task size.

---

## The Kanban board

Each task moves left to right. A task should only move to the next column when its criteria are fully met.

| Column | Purpose |
|---|---|
| Backlog | Defined and estimated tasks ready to be picked up |
| In progress | Actively being worked on |
| Review | Awaiting code or peer review |
| Done | Shipped or accepted |

---

## Estimation — Fibonacci sizing

We use story points from the Fibonacci sequence to estimate effort, not time.
The gaps between numbers grow on purpose — the larger the task, the more uncertain the estimate.

| Points | Label | Guidance |
|---|---|---|
| 1 | Trivial | A quick fix or config change. Pick it up and do it. |
| 2 | Easy | Small, well-understood task. No surprises expected. |
| 3 | Small but with some complexity | Requires care but scope is clear. Fine for a sprint. |
| 5 | Medium complexity | Unknowns exist. Consider a quick spike first. Fine for a sprint. |
| 8 | Complex, risky, or needs collaboration | Can fit in a sprint but flag blockers early. Should not be done solo. |
| 13+ | Too big for a itration| Break it into smaller tasks before picking it up. |

> 💡 **Tip:** If two people disagree on a score by more than one step, discuss why before settling.
> The conversation usually reveals a hidden assumption.