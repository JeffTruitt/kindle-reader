---
title: "Console daily report, Fri Jan 1"
section: daily-reports/console-sprint-planning
type: dated
date: 2027-01-01
summary: "New Year's Eve was a fourth quiet holiday-week day: nothing in Explorer or connected Data Platform work was completed, and no Explorer issue moved."
layout: article
---

**Console daily report: Friday, January 1, 2027**

Thursday, New Year's Eve, was another quiet day for Explorer and Console: nothing in Explorer, or in Data Platform and Dataverse work tied to it, was completed, and no Explorer issue was updated. The urgent Maturity Date request and the Yields calculation fix are still waiting in Triage, and Jack's Credit Risk question to Jeff has now waited ten days.

## What to look at

1. The urgent request to add a Maturity Date column to the Upcoming Maturities widget on the Deposit Product Manager homepage, and the high-priority fix to stop the Financial Summary Yields tab from dividing by the absolute value of the average balance, are both still in Triage with Christopher, untouched since Monday ([EXP-1729](https://linear.app/empyreansolutions/issue/EXP-1729), [EXP-1728](https://linear.app/empyreansolutions/issue/EXP-1728)).
2. Jack asked on December 22 whether a loan whose risk rating code isn't in the customer's Risk Rating Scale should show as "Unmapped" on Credit Risk Home and Detail, like the Rating Migration tab. That mention is still unanswered, and his fix to stop using hard-coded rating ranges waits on it ([EXP-1690](https://linear.app/empyreansolutions/issue/EXP-1690)).
3. Jeff's Residential Mortgage Home card reorder is still marked Needs More Info even though he posted the row 4 placement decision on Wednesday; if that settles the question, it can move forward ([EXP-1704](https://linear.app/empyreansolutions/issue/EXP-1704)).
4. The urgent Console Admin page for assigning an expense hierarchy per page is still Blocked and unassigned, with three of its Dataverse and Explorer blockers still in progress; the urgent Pipeline Stages page is past its October 17 due date and still waits on the Data Platform item to expose Pipeline data in Snowflake for Console ([EXP-1263](https://linear.app/empyreansolutions/issue/EXP-1263), [EXP-1257](https://linear.app/empyreansolutions/issue/EXP-1257), [DP-1399](https://linear.app/empyreansolutions/issue/DP-1399)).
5. Two older items on Jeff's side are stalled: his December 12 question to Kirthika about why the design-system Tabs update is Blocked has no reply, and his Margin % scope item is blocked by a Data Platform item still in Backlog ([EXP-1267](https://linear.app/empyreansolutions/issue/EXP-1267), [EXP-1571](https://linear.app/empyreansolutions/issue/EXP-1571)).

## What got done

Nothing was completed in Explorer yesterday or so far this morning, and no Data Platform or Dataverse work connected to Explorer or Console closed. No Explorer issue was updated on New Year's Eve.

## What people are working on

Christopher has the two Triage items above, the Maturity Date column and the Yields calculation fix, and his Filter panel bug (opening the first filter section by default) has had no update in nine days ([EXP-1729](https://linear.app/empyreansolutions/issue/EXP-1729), [EXP-1728](https://linear.app/empyreansolutions/issue/EXP-1728), [EXP-1500](https://linear.app/empyreansolutions/issue/EXP-1500)).

Dale's two Needs More Info items, red negative values in the Loan Maturities trend tables and the missing construction-definition footnote on Residential Mortgage Detail, haven't moved in two to three weeks ([EXP-1703](https://linear.app/empyreansolutions/issue/EXP-1703), [EXP-1674](https://linear.app/empyreansolutions/issue/EXP-1674)).

Kirthika's 97 in-flight items, mostly QA Backlog test automation, haven't moved in at least ten days, and her high-priority Triage bugs from the QA runs, such as Customer Detail and Relationship Detail content returning errors on QA and an unlicensed demo bank still getting Explorer pages, are untouched for 10 to 13 days ([EXP-1716](https://linear.app/empyreansolutions/issue/EXP-1716), [EXP-1718](https://linear.app/empyreansolutions/issue/EXP-1718), [EXP-1723](https://linear.app/empyreansolutions/issue/EXP-1723)).

Eoin's design-system Tabs update has been Blocked for 20 days ([EXP-1267](https://linear.app/empyreansolutions/issue/EXP-1267)).

On the connected Data Platform side, the Explorer Gold contract pack that checks reporting tables against what Explorer expects is in PR Review with Darragh, and the two items to expose Pipeline and Pledged Investments data in Snowflake for Console, which block Explorer Admin and Instrument Detail work, sit in Ready For Work with Christopher Garde ([DP-1480](https://linear.app/empyreansolutions/issue/DP-1480), [DP-1399](https://linear.app/empyreansolutions/issue/DP-1399), [DP-1400](https://linear.app/empyreansolutions/issue/DP-1400)).

Unassigned urgent work: five urgent items are Blocked with no owner: the Console Admin pages for per-page expense hierarchy, Pipeline Stages and Pledgeable Product Codes, plus the Pledged Investments delete icon and the Instrument Detail chip timing check ([EXP-1263](https://linear.app/empyreansolutions/issue/EXP-1263), [EXP-1257](https://linear.app/empyreansolutions/issue/EXP-1257), [EXP-1260](https://linear.app/empyreansolutions/issue/EXP-1260), [EXP-1393](https://linear.app/empyreansolutions/issue/EXP-1393), [EXP-1409](https://linear.app/empyreansolutions/issue/EXP-1409)). The other 88 unassigned in-flight items, mostly QA Backlog and Blocked, haven't moved in over a week.

## Cycle

Explorer Cycle 26 runs December 29 to January 11 with 10 days left. None of its 108 issues are completed yet (Linear shows 21% progress from in-flight work), so the cycle is at real risk unless work closes quickly next week.
