# Lab 5–6 — Baseline, Milestones & Tracking

The plan stops being a forecast and becomes something you **track against reality**. This lab
saves a **baseline**, adds **control-point milestones**, records **actual progress**, and
reports the resulting **schedule and cost variance**.

This folder contains both the plan and its written report:
- `export-import-system.mpp` — the tracked schedule (**45 tasks**, **134 working days**)
- [`progress-report.pdf`](progress-report.pdf) — the full L5–6 report (baseline vs. current,
  critical path, costs, milestones, delays, % completion)

## What was added

### Baseline
A snapshot was frozen **before** any changes: **123 days / 2 640 h / 176 080 zł**. Every later
number is measured against it.

### Seven control-point milestones
A 0-day checkpoint marks the end of each main block of work:

| Milestone | Planned finish | Status (June 2026) |
|-----------|:--------------:|:------------------:|
| Control Point — Preparatory | 18 Mar 2026 | ✓ Complete |
| Control Point — Database | 30 Mar 2026 | ✓ Complete |
| Control Point — Platform | 22 May 2026 | ⚠ Late |
| Control Point — Testing | 30 Jul 2026 | Pending |
| Control Point — Deployment | 21 Aug 2026 | Pending |
| Control Point — Documentation | 26 Aug 2026 | Pending |
| Control Point — Closure | 07 Sep 2026 | Pending |

### Tracking and the 11-day slip
Four tasks were extended to reflect realistic needs — most importantly **unit testing
(+16 days)** — and an **over-allocation of the Backend Developer** was fixed by re-linking
*integration testing* to start **after** *unit testing* (FS) instead of in parallel. The
cascade moved the finish from the baseline's **24 Aug** to **8 Sep**.

| | Baseline | Current | Variance |
|--|:--:|:--:|:--:|
| Duration | 123 d | 134 d | **+11 d** |
| Work | 2 640 h | 2 888 h | +248 h |
| Cost | 176 080 zł | 190 960 zł | **+14 880 zł** |

### Status at the reporting date
**37 %** complete by duration, **31 %** by work (908 of 2 888 h), **30.7 %** of cost incurred.

## Reports produced (see the PDF)
Cost overview dashboard, tracking Gantt with the critical path, milestone report, delayed-task
list, and per-phase % completion — all reproduced as figures in the
[repository guide](../README.md#key-results).

## Takeaway

The plan is now a live tracking instrument. [Lab 7–8](../lab7-8_Summary_Report/) writes the
whole thing up as a stakeholder-facing summary report.

→ back to the [repository guide](../README.md)
