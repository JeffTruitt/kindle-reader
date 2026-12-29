---
title: Console daily report, Mon Dec 28
section: daily-reports/console-sprint-planning
type: dated
date: 2026-12-28
summary: Quiet holiday weekend for Explorer and Console; Cycle 25 closes today with about a quarter of its work done.
layout: article
---

**Console daily report: Mon Dec 28, 2026** (covers Fri Dec 25 to Sun Dec 27)

It was a quiet holiday weekend. Nothing in Explorer was completed or updated after Dec 23, and the only related activity was Data Platform work on keeping Explorer's reporting layer fresh. Cycle 25 ends today at 6:00 PM Central with about a quarter of its work done.

## What to look at

1. **Credit Risk rating label.** Jack asked on Dec 22 whether a loan whose code isn't in the customer's Risk Rating Scale should show as "Unmapped" (like Rating Migration) or "Unrated" (like Trend and Breakdown). ([EXP-1690](https://linear.app/empyreansolutions/issue/EXP-1690))
2. **Cycle 25 ends today.** 64 of its 140 items are in QA Backlog and 12 are blocked, so most of it will roll over.
3. **Urgent Console Admin pages are still blocked and unassigned.** The per-page expense hierarchy page (its Snowflake blocker cleared Dec 21) and the Pipeline Stages page, overdue since Oct 17. ([EXP-1263](https://linear.app/empyreansolutions/issue/EXP-1263), [EXP-1257](https://linear.app/empyreansolutions/issue/EXP-1257))
4. **Sinead is asking whether four older items are still needed.** The Paid Off Loans change and three Residential Mortgage Portfolio Quality tweaks. ([EXP-821](https://linear.app/empyreansolutions/issue/EXP-821), [EXP-697](https://linear.app/empyreansolutions/issue/EXP-697), [EXP-698](https://linear.app/empyreansolutions/issue/EXP-698), [EXP-699](https://linear.app/empyreansolutions/issue/EXP-699))
5. **Residential Mortgage Home needs sign-off.** Christopher's Expense Hierarchy widget and the home page card reorder are both waiting. ([EXP-1239](https://linear.app/empyreansolutions/issue/EXP-1239), [EXP-1704](https://linear.app/empyreansolutions/issue/EXP-1704))

## What got done

No Explorer or Console work was completed Friday through Sunday. On Data Platform, Stephen fixed Explorer's reporting gold model going stale when a dbt run rebuilds the tables it reads from; it is in Ready for Test ([DP-1931](https://linear.app/empyreansolutions/issue/DP-1931)). Related work on Income Statement amounts that don't refresh, and on detecting when that data lags, is still in progress ([DP-1978](https://linear.app/empyreansolutions/issue/DP-1978), [DP-1977](https://linear.app/empyreansolutions/issue/DP-1977)).

## What people are working on

**Christopher's** 13 open Explorer items haven't moved since Dec 23. His queue includes the Relationship Detail Loan Portfolio Pipeline and Treasury Detail Pipeline Product Mix reports ([EXP-1531](https://linear.app/empyreansolutions/issue/EXP-1531), [EXP-1527](https://linear.app/empyreansolutions/issue/EXP-1527)), and his Filter Panel default-open bug is waiting on a product call ([EXP-1500](https://linear.app/empyreansolutions/issue/EXP-1500)).

**Kirthika** last updated her items on Dec 21. Her High-priority Novus prep work has been blocked since Dec 11 ([EXP-1608](https://linear.app/empyreansolutions/issue/EXP-1608)). She filed about 13 High-priority QA findings into Triage between Dec 18 and 22, including 404 errors on Customer Detail and Relationship Detail, an unlicensed demo bank still seeing Explorer pages, and a missing Explorer Reader level in User Manager ([EXP-1716](https://linear.app/empyreansolutions/issue/EXP-1716), [EXP-1718](https://linear.app/empyreansolutions/issue/EXP-1718), [EXP-1723](https://linear.app/empyreansolutions/issue/EXP-1723), [EXP-1717](https://linear.app/empyreansolutions/issue/EXP-1717)).

**Dale's** two Needs More Info items have been quiet since Dec 17, and **Eoin's** design-system Tabs work has been blocked since Dec 11 ([EXP-1267](https://linear.app/empyreansolutions/issue/EXP-1267)).

Five urgent Explorer items remain blocked and unassigned: the Console Admin pages for per-page expense hierarchy, Pipeline Stages and Pledgeable Product Codes, plus the Pledged Investments delete icon and the Instrument Detail chip timing check ([EXP-1260](https://linear.app/empyreansolutions/issue/EXP-1260), [EXP-1393](https://linear.app/empyreansolutions/issue/EXP-1393), [EXP-1409](https://linear.app/empyreansolutions/issue/EXP-1409)).

## Cycle

Cycle 25 ends today at 6:00 PM Central with 32 of 140 items done (23%): 64 in QA Backlog, 20 in Todo, 12 blocked and 7 in progress. Most of the cycle will carry over, and the QA backlog is the biggest risk.
