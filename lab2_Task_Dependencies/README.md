# Lab 2 — Work Breakdown & Task Dependencies

The real coursework project starts here: the **Export / Import Management System**. This lab
builds the full **Work Breakdown Structure**, links the tasks with **dependencies**, and
defines the **resource pool** that later labs will assign.

## What's in the plan

`export-import-system.mpp` — **38 tasks** across three phases, **110 working days**
(2 Mar → 5 Aug 2026).

### Work Breakdown Structure
- **Preparatory Phase** — system requirements analysis, budget & contracts, team setup
- **Execution Phase** — database design, platform development, testing phase
- **Finalization Phase** — deployment, documentation & training, project closure

### Task dependencies
Tasks are linked with all four relationship types rather than a single chain:

| Type | Meaning | Example in the plan |
|------|---------|---------------------|
| **FS** — Finish-to-Start | B starts when A finishes | *Define user requirements* → *Technical specifications* |
| **SS** — Start-to-Start | B starts when A starts | *Backend API development* starts with *Frontend development* |
| **FF** — Finish-to-Finish | B finishes when A finishes | *Initial team meeting* ends with the setup tasks |

### Resource pool (defined, not yet assigned)
Twelve resources are created for later use:
- **9 work resources** — Project Manager, Business Analyst, Frontend / Backend Developer,
  Database Admin, QA Tester, DevOps Engineer, Technical Writer, Trainer
- **2 cost resources** — Server hosting, Software licenses
- **1 material resource** — Training materials

## Takeaway

At this stage the schedule knows *what* has to happen and *in what order*, but not *who* does
it. [Lab 3–4](../lab3-4_Resource_Assignment/) assigns the team and deals with the
over-allocation that follows.

→ back to the [repository guide](../README.md)
