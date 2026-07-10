# Lab 3–4 — Resource Assignment & Leveling

This lab puts the **team on the tasks**. Every working task from
[Lab 2](../lab2_Task_Dependencies/) gets one or more of the nine work resources assigned,
MS Project then flags where people are **over-allocated**, and the schedule is **leveled** to
resolve those conflicts.

![Full MS Project schedule with dependencies and resource assignments](../docs/images/schedule-resources.png)

## What changed

`export-import-system.mpp` — same **38 tasks**, now fully resourced. Assigning real people
with finite availability pushed the finish date out:

| | Lab 2 (before) | Lab 3–4 (after) |
|--|:--:|:--:|
| Finish date | 5 Aug 2026 | **20 Aug 2026** |
| Duration | 110 days | **121 days** |

The extra 11 days come from **resolving over-allocation**: once a resource can only do one
thing at a time, tasks that used to overlap have to be sequenced, and the plan gets longer.

## How assignments were made

- **Analysis & management** — Business Analyst and Project Manager on requirements, budget
  and contracts.
- **Build** — Frontend / Backend Developers and Database Admin on database and platform work
  (often paired, e.g. *Design shipment tracking database* = Backend Developer + Database Admin).
- **Quality & release** — QA Tester across the testing tasks, DevOps Engineer on environment
  setup and deployment.
- **Handover** — Technical Writer and Trainer on documentation and staff training.
- **All-hands** — the initial team meeting and the closing celebration pull in the whole team.

## Takeaway

The plan now knows *what*, *in what order*, and *who* — and how long it realistically takes
once people are a constraint. [Lab 5–6](../lab5-6_Baseline_and_Tracking/) freezes this as a
**baseline** and starts tracking progress against it.

→ back to the [repository guide](../README.md)
