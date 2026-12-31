---
title: "Console daily report, Thu Dec 31"
section: daily-reports/console-sprint-planning
type: dated
date: 2026-12-31
summary: "A third quiet holiday-week day: nothing in Explorer or connected Data Platform work was completed on Wednesday, and the only Explorer activity was Jeff's own placement decision for the Residential Mortgage Home cards."
layout: article
---

**Console daily report: Thursday, December 31, 2026**

Wednesday was another quiet holiday-week day for Explorer and Console. Nothing in Explorer, or in Data Platform and Dataverse work tied to it, was completed yesterday or so far this morning; the only Explorer movement was Jeff posting the row 4 placement decision for the Residential Mortgage Home cards. The urgent Maturity Date request and the Yields calculation fix are still waiting in Triage, and a question from Jack has now waited nine days.

## What to look at

1. The urgent request to add a Maturity Date column to the Upcoming Maturities widget on the Deposit Product Manager homepage, and the high-priority fix to stop the Financial Summary Yields tab from using the absolute value of the average balance in yield calculations, are both still in Triage with Christopher, untouched since Monday ([EXP-1729](https://linear.app/empyreansolutions/issue/EXP-1729), [EXP-1728](https://linear.app/empyreansolutions/issue/EXP-1728)).
2. Jack asked on December 22 whether a loan whose risk rating code isn't in the customer's Risk Rating Scale should be shown as "Unmapped" on Credit Risk Home and Detail, the same way the Rating Migration tab does. That mention is still unanswered and the issue is still in Triage ([EXP-1690](https://linear.app/empyreansolutions/issue/EXP-1690)).
3. Jeff's Residential Mortgage Home card reorder is still marked Needs More Info even though he posted the placement decision yesterday; if that decision closes the open question, it can move forward ([EXP-1704](https://linear.app/empyreansolutions/issue/EXP-1704)).
4. The urgent Console Admin page for assigning an expense hierarchy per page is still Blocked and unassigned. Two of its Data Platform and Dataverse blockers are now done, but three are still in progress, including the Dataverse outbox triggers for the expense hierarchy tables ([EXP-1263](https://linear.app/empyreansolutions/issue/EXP-1263), [DV-1112](https://linear.app/empyreansolutions/issue/DV-1112)).
5. Two older questions on Jeff's side are stalled: his December 12 question to Kirthika about why the design-system Tabs update is still Blocked got no reply, and his Margin % scope item is blocked by a Data Platform item that is still in Backlog ([EXP-1267](https://linear.app/empyreansolutions/issue/EXP-1267), [EXP-1571](https://linear.app/empyreansolutions/issue/EXP-1571)).

## What got done

Nothing was completed in Explorer yesterday or so far this morning, and no Data Platform or Dataverse work connected to Explorer or Console closed either. The only Explorer update was Jeff's own comment on the Residential Mortgage Home card reorder, deciding that the three previously hidden or missing home cards, starting with Production Pipeline, go on row 4 of the page ([EXP-1704](https://linear.app/empyreansolutions/issue/EXP-1704)).

## What people are working on

Christopher has the two new Triage items above, the Maturity Date column and the Yields calculation fix, and his Filter panel bug (making the first filter section open by default) has had no update in eight days ([EXP-1729](https://linear.app/empyreansolutions/issue/EXP-1729), [EXP-1728](https://linear.app/empyreansolutions/issue/EXP-1728), [EXP-1500](https://linear.app/empyreansolutions/issue/EXP-1500)).

Dale's two Needs More Info items, red negative values in the Loan Maturities trend tables and the missing construction-definition footnote on Residential Mortgage Detail, haven't moved in two to three weeks ([EXP-1703](https://linear.app/empyreansolutions/issue/EXP-1703), [EXP-1674](https://linear.app/empyreansolutions/issue/EXP-1674)).

Kirthika's 97 in-flight items, mostly QA Backlog test automation, haven't moved in at least nine days, and her ten high-priority Triage bugs from the QA runs, such as Customer Detail and Relationship Detail content returning 404 on QA, are also untouched since December 19 to 21 ([EXP-1716](https://linear.app/empyreansolutions/issue/EXP-1716), [EXP-1718](https://linear.app/empyreansolutions/issue/EXP-1718)).

Eoin's design-system Tabs update has been Blocked for 19 days ([EXP-1267](https://linear.app/empyreansolutions/issue/EXP-1267)).

On the connected Data Platform side, the new GL income-statement year-to-date amount for the Explorer Gold GL tables is waiting in Ready for Test and blocks an Explorer story, and Mario's Dataverse outbox triggers for the expense hierarchy tables feed the Console Admin hierarchy page ([DP-1868](https://linear.app/empyreansolutions/issue/DP-1868), [DV-1112](https://linear.app/empyreansolutions/issue/DV-1112)).

Unassigned urgent work: four urgent Admin and Instrument Detail items are Blocked with no owner, including the Pipeline Stages management page, which is past its October 17 due date and waits on a Data Platform item not yet started ([EXP-1257](https://linear.app/empyreansolutions/issue/EXP-1257), [EXP-1260](https://linear.app/empyreansolutions/issue/EXP-1260), [EXP-1263](https://linear.app/empyreansolutions/issue/EXP-1263)). The unassigned pile otherwise holds 88 in-flight items, mostly QA Backlog and Blocked, that haven't moved in over a week.

## Cycle

Explorer Cycle 26 runs December 29 to January 11 and has 11 days left. No issues out of 108 are completed yet (Linear shows 21% progress from in-flight work), so with a holiday-week start the cycle is at real risk unless work closes quickly after New Year's.
