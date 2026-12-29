---
title: ILST daily summary
section: daily-reports/ilst-sprint-planning
type: dated
date: 2026-12-28
summary: Daily status of the ILST project for 2026-12-28, refreshed each weekday.
layout: article
---

**ILST daily summary: Mon Dec 28, 2026** (covers Fri Dec 25, 7:30 AM to Mon Dec 28, 7:30 AM CT)

## 1. Summary
There was no ILST Linear activity over the holiday weekend across ILST MVP, ILST Platform Onboarding or ILST Data Adapter. Cycle 39 closed at 11 of 22 ILST MVP issues done, and Cycle 40 (Mon Dec 28 to Sun Jan 3) started today with 4 working days left (Fri Jan 1 is New Year's Day). All 11 open ILST MVP issues carried over, so Cycle 40 starts at 0 of 11 done, alongside 41 non-ILST Liquidity issues. No new bugs or defects were opened.

## 2. 2026.12 release status
[Release 2026.12](https://linear.app/empyreansolutions/pipeline/ilst-prod-deployment/release/202612-383657918882) holds at 67 issues, with no count changes since Friday:

- Done: 50
- In Progress: 4
- Todo: 7
- Backlog: 2
- In Review: 1
- Ready for QA: 1
- Canceled: 1
- Duplicate: 1

The release is 75% done (77% excluding Canceled and Duplicate), with the Dec 31 target 3 days away. Fifteen issues remain open, and the QA deploy [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833) is still Todo 5 days past its Dec 23 due date, putting the Dec 31 prod deploy [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834) (In Progress) at real risk.

## 3. Update per individual

**Bryan Cliffe:** No activity since Friday. He owns most of the open sprint and release work.

- [LIQ-699](https://linear.app/empyreansolutions/issue/LIQ-699): Run a production-sized SP_RUN_JOB and profile it. In Progress, release, overdue (Dec 23), stale.
- [LIQ-573](https://linear.app/empyreansolutions/issue/LIQ-573): Calc engine contract for ILST. In Progress, release, overdue (Dec 18), stale.
- [LIQ-523](https://linear.app/empyreansolutions/issue/LIQ-523): Connect ILST to the liquidity Snowflake share. In Progress, High, release, stale.
- [LIQ-588](https://linear.app/empyreansolutions/issue/LIQ-588): Build the ILST gold pipeline from the share. Todo, High, release, stale.
- [LIQ-685](https://linear.app/empyreansolutions/issue/LIQ-685): Snowflake CI engine parity tests. In Progress, stale since Dec 10.
- [LIQ-680](https://linear.app/empyreansolutions/issue/LIQ-680): Snowflake CI parallel integration job. In Review, stale since Dec 10.
- Release items outside Cycle 40: [LIQ-695](https://linear.app/empyreansolutions/issue/LIQ-695) and [LIQ-690](https://linear.app/empyreansolutions/issue/LIQ-690) (tf-app grants), [LIQ-712](https://linear.app/empyreansolutions/issue/LIQ-712), [LIQ-714](https://linear.app/empyreansolutions/issue/LIQ-714) and [LIQ-715](https://linear.app/empyreansolutions/issue/LIQ-715) (Todo user stories), and [LIQ-800](https://linear.app/empyreansolutions/issue/LIQ-800) (BE position upload, Backlog).

**Joey McCarthy:** No activity since Friday.

- [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692): Data Platform decisions before pilot apply. Ready for QA, release, stale.
- [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833): Open Data Platform decisions left from LIQ-692. In Review, release, stale.
- [LIQ-590](https://linear.app/empyreansolutions/issue/LIQ-590): Excel ingest for local/dev testing. In Progress, High, stale since Dec 12.
- [LIQ-550](https://linear.app/empyreansolutions/issue/LIQ-550): Derivative collateral calls. In Progress, stale since Dec 16.

**Darragh Madden:** No activity since Friday.

- [LIQ-775](https://linear.app/empyreansolutions/issue/LIQ-775): Projects create and pin tests. In Progress, High, stale since Dec 18.

**Eoin Cronin:** No ILST activity since Friday.

- [LIQ-801](https://linear.app/empyreansolutions/issue/LIQ-801): FE position data upload. Backlog, High, release, due Dec 31, not in Cycle 40.

**Ian O'Reilly (Platform Engineering):** No activity since Friday.

- [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833): Deploy ILST to QA. Todo, Urgent, overdue (Dec 23).
- [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834): Deploy ILST to prod. In Progress, Urgent, due Dec 31.

**Unassigned:** None in the sprint.

## 4. New bugs opened
None.

## 5. What moved to QA
Nothing moved. Only [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692) sits in Ready for QA (since Dec 21); nothing is in QA testing.

## 6. Action items for Jeff
1. Confirm a QA deploy date with Ian for PLTENG-3833, then decide whether PLTENG-3834 can still hit Dec 31 or the 2026.12 target needs to move.
2. Pull LIQ-800, LIQ-801, LIQ-712, LIQ-714 and LIQ-715 into Cycle 40, or move them to a later release.
3. Update the overdue Dec 18 to 23 dates on LIQ-573, 699, 523, 588, 695 and 690.
4. Pull LIQ-695 and LIQ-690 (runtime-role grants) into Cycle 40, since the prod run likely depends on them.
5. Move LIQ-692 through QA, and push LIQ-833 and LIQ-680 out of review.
6. Consider rebalancing Bryan's load (12 open sprint and release items) onto Joey, Darragh or Eoin.
7. Backlog candidates once capacity opens: LIQ-842, LIQ-843, LIQ-847, LIQ-849 and LIQ-820 (all High, unassigned).
8. Close LIQ-839, which Jessica confirmed works as designed.
