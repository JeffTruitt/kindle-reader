---
title: ILST daily summary
section: daily-reports/ilst-sprint-planning
type: dated
date: 2026-12-31
summary: Daily status of the ILST project for 2026-12-31, refreshed each weekday.
layout: article
---

# ILST Daily Summary — Thursday, Dec 31, 2026

## Summary

The last 24 hours (Dec 30, 7:28 AM CT to Dec 31, 7:28 AM CT) were quiet over the holiday: no ILST MVP issue was created, moved, or updated, and none of the 52 issues in the Liquidity cycle changed either. The only related activity was on ILST Platform Onboarding, where [PLTENG-2571](https://linear.app/empyreansolutions/issue/PLTENG-2571) (tf-tenant per-tenant databases) was marked Done by Ian O'Reilly late on Dec 29 and picked up two automated attachments on Dec 30. Cycle 40 runs Dec 28, 2026 to Jan 3, 2027; with New Year's Day (Fri, Jan 1) a holiday, today is the last working day of the sprint. ILST stands at 0 of 11 cycle issues done (7 In Progress, 2 In Review, 1 Ready for QA, 1 Todo). No new bugs or defects were opened.

## 2026.12 release status

The [2026.12 release](https://linear.app/empyreansolutions/pipeline/ilst-prod-deployment/release/202612-383657918882) (ILST Prod Deployment pipeline, target Dec 31, 2026 — today, 0 days left) has 54 issues:

- Done: 50 (no change)
- In Review: 1 (no change) — [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833)
- Ready for QA: 1 (no change) — [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692)
- Canceled: 1 (no change) — [LIQ-589](https://linear.app/empyreansolutions/issue/LIQ-589)
- Duplicate: 1 (no change) — [LIQ-799](https://linear.app/empyreansolutions/issue/LIQ-799)

That is 92.6% done (50 of 54), or 96% (50 of 52) if Canceled and Duplicate are excluded. The two open items are both Data Platform decision tickets owned by Joey McCarthy that haven't moved since Dec 21–22. Note that the deploy tickets [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833) (QA) and [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834) (prod) had their due dates moved to Jan 6, 2027 on Dec 28 (priority lowered from Urgent to High), so the release's Dec 31 target no longer matches the deploy plan. [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833) is still Todo; I didn't see a status change on [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834) in its recent history.

## Update per individual

### Bryan Cliffe

No ILST activity in the period. His last updates were on Dec 28.

- [LIQ-523](https://linear.app/empyreansolutions/issue/LIQ-523) — Connect ILST to the liquidity Snowflake share and read CP via an ILST gold view — In Progress (no update since Dec 28)
- [LIQ-573](https://linear.app/empyreansolutions/issue/LIQ-573) — Calc engine contract for ILST (what ILST sends and expects back) — In Progress (no update since Dec 28)
- [LIQ-699](https://linear.app/empyreansolutions/issue/LIQ-699) — Run one production-sized SP_RUN_JOB and profile it — In Progress (no update since Dec 28)
- [LIQ-588](https://linear.app/empyreansolutions/issue/LIQ-588) — Build ILST gold pipeline from share — Todo (no update since Dec 28; not started)
- [LIQ-685](https://linear.app/empyreansolutions/issue/LIQ-685) — Snowflake CI: run engine parity tests on PRs that change run-engine SQL — In Progress (stale, last update Dec 10)
- [LIQ-680](https://linear.app/empyreansolutions/issue/LIQ-680) — Snowflake CI: parallel integration job and tiered slow engine tests — In Review (stale, last update Dec 10)

### Joey McCarthy

No ILST activity in the period.

- [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692) — Decisions to settle with Data Platform before the pilot apply — Ready for QA (stale, last update Dec 21; in 2026.12 release)
- [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833) — Open Data Platform decisions left from LIQ-692 — In Review (stale, last update Dec 22; in 2026.12 release)
- [LIQ-590](https://linear.app/empyreansolutions/issue/LIQ-590) — Enable loading into ILST via Excel ingest for local/dev testing — In Progress (stale, last update Dec 12)
- [LIQ-550](https://linear.app/empyreansolutions/issue/LIQ-550) — Derivative collateral calls: market move and downgrade — In Progress (stale, last update Dec 16)

### Darragh Madden

No ILST activity in the period.

- [LIQ-775](https://linear.app/empyreansolutions/issue/LIQ-775) — Projects create and pin tests — In Progress (stale, last update Dec 18)

### Ian O'Reilly (ILST Platform Onboarding)

His tf-tenant work finished just before the period; no ILST MVP items in the sprint.

- [PLTENG-2571](https://linear.app/empyreansolutions/issue/PLTENG-2571) — Tenant SQL root creates per-tenant databases in the placed pool — Done (completed Dec 29, 11:58 PM CT; it unblocked PLTENG-2576, PLTENG-3970, PLTENG-4061, and PLTENG-4062)
- [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833) — ILST QA deploy — Todo, due Jan 6, 2027
- [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834) — ILST prod deploy — due Jan 6, 2027

### Unassigned

There are no unassigned ILST items in Cycle 40. (The ILST MVP project has 33 open unassigned issues outside the sprint.)

Non-ILST cycle noise: the other 41 cycle issues (Security Findings 17, FR2052a Thin Slice 13, FR2052a MVP 5, regulatory engine 3, 2052a UI 1, no project 2) also had no updates in the period.

## New bugs opened

None. No issues were created on the Liquidity team in the period, and none of the three ILST projects had new issues.

## What moved to QA

Nothing moved into Ready for QA or QA testing in the period. Currently sitting in QA states:

- [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692) — Data Platform decisions before the pilot apply — Joey McCarthy — Ready for QA (last updated Dec 21)

Nothing is in QA testing.

## Action items for Jeff

1. Reconcile the 2026.12 release date: the target is today (Dec 31) but [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833) and [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834) are now due Jan 6, 2027. Either move the [release](https://linear.app/empyreansolutions/pipeline/ilst-prod-deployment/release/202612-383657918882) target or confirm the plan with Ian O'Reilly.
2. Close out the last two open release items: get [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692) through QA (or mark it Done, since it's a decisions ticket) and push [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833) out of In Review, both with Joey McCarthy.
3. Sprint cleanup before Cycle 40 ends Jan 3: none of the 11 ILST items is done, so plan the rollover. Ask for status on the stale items [LIQ-590](https://linear.app/empyreansolutions/issue/LIQ-590), [LIQ-550](https://linear.app/empyreansolutions/issue/LIQ-550), [LIQ-685](https://linear.app/empyreansolutions/issue/LIQ-685), [LIQ-680](https://linear.app/empyreansolutions/issue/LIQ-680), and [LIQ-775](https://linear.app/empyreansolutions/issue/LIQ-775), and decide whether [LIQ-588](https://linear.app/empyreansolutions/issue/LIQ-588) (still Todo) should carry over.
4. Bring urgent backlog into the next cycle: [LIQ-800](https://linear.app/empyreansolutions/issue/LIQ-800) [BE] and [LIQ-801](https://linear.app/empyreansolutions/issue/LIQ-801) [FE] upload position data (both Urgent, Backlog), and [LIQ-783](https://linear.app/empyreansolutions/issue/LIQ-783) decide open automation blockers (Urgent, Todo, not in a cycle).
5. Assign owners to high-priority unassigned backlog items: [LIQ-849](https://linear.app/empyreansolutions/issue/LIQ-849), [LIQ-847](https://linear.app/empyreansolutions/issue/LIQ-847), [LIQ-843](https://linear.app/empyreansolutions/issue/LIQ-843), [LIQ-842](https://linear.app/empyreansolutions/issue/LIQ-842), and [LIQ-813](https://linear.app/empyreansolutions/issue/LIQ-813).
