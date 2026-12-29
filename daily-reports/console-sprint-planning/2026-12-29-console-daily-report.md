---
title: "Console daily report, Tue Dec 29"
section: daily-reports/console-sprint-planning
type: dated
date: 2026-12-29
summary: "A quiet holiday Monday with nothing completed in Explorer, two new triage items, and reporting-layer fixes ready for test as a new cycle starts."
layout: article
---

**Console daily report: Tuesday, December 29, 2026**

Monday was a quiet holiday-week day for Explorer and Console: nothing was completed, Christopher filed two new homepage and yield-calculation items, and early this morning Stephen moved three reporting-layer fixes to Ready for Test. The new Explorer cycle started last night with a lot of carried-over work.

## What to look at

1. **Triage the urgent Maturity Date request.** Christopher filed it yesterday: the Upcoming Maturities widget on the Deposit Product Manager homepage shows the top CDs maturing in the next 30 days but not when each one matures, and a client asked for the date column ([EXP-1729](https://linear.app/empyreansolutions/issue/EXP-1729/deposit-product-manager-homepage-upcoming-maturities-add-maturity-date)).

2. **Confirm the yield calculation bug.** On Financial Summary Detail's Trend Yields tab, yield is divided by the absolute value of the average balance, so contra accounts, overdrawn deposits and netted-negative parents show the wrong sign. It's marked High and sitting in Triage ([EXP-1728](https://linear.app/empyreansolutions/issue/EXP-1728/financial-summary-detail-trend-yields-tab-remove-absolute-value-from)).

3. **Answer Jack's Credit Risk question.** Since Dec 22 he's been waiting on you to say whether a loan whose code is missing from the customer's Risk Rating Scale should be labelled "Unmapped" (like the Rating Migration tab) or something else. That answer unblocks the fix that stops Credit Risk cards from using hard-coded code ranges ([EXP-1690](https://linear.app/empyreansolutions/issue/EXP-1690/credit-risk-home-and-credit-risk-detail-risk-groups-and-rating-order)).

4. **Decide whether the Paid Off Loans date change is still needed.** Sinead asked you, Dale and Jack on Dec 22, because the section it applies to was removed ([EXP-821](https://linear.app/empyreansolutions/issue/EXP-821/paid-off-loans-changes-2907)).

5. **Look at the possible entitlement leak.** QA automation found that an unlicensed demo bank still gets Explorer pages in its navigation. It's High and has been in Triage since Dec 20, and the first step is to rule out a test setup problem ([EXP-1723](https://linear.app/empyreansolutions/issue/EXP-1723/entitlement-unlicensed-cecl-demo-bank-still-receives-explorer-pageids)).

## What got done

Nothing in Explorer, or in Data Platform or Dataverse work tied to Explorer, was marked done on Monday or so far this morning. Christopher Kelleher filed the two new items above yesterday morning: the Maturity Date column and the yield sign bug. At about 4:25 AM CT today, Stephen Smyth's three reporting-layer fixes moved to Ready for Test with QA sub-tickets. Together they stop the reporting-layer tables from going stale after a dbt run, rebuild the Income Statement amounts when the refresh runs, and publish a build identity so the report service can catch data that lags the lock list. The first one's description ties it directly to Console and Explorer reporting ([DP-1931](https://linear.app/empyreansolutions/issue/DP-1931/reporting-layer-tables-go-stale-when-a-dbt-api-run-rebuilds-their), [DP-1978](https://linear.app/empyreansolutions/issue/DP-1978/reporting-layer-refresh-rebuilds-the-lock-list-but-not-the-income), [DP-1977](https://linear.app/empyreansolutions/issue/DP-1977/reporting-gold-publish-a-build-identity-or-months-locked-so-the)).

## What people are working on

**Christopher Kelleher** has the two new triage items from yesterday. He also has twelve Report items to wire pipeline data into Commercial Lending Home, Treasury Detail, Customer and Relationship Detail, and the Instrument pages, and none of them has moved since Dec 18 (for example [EXP-1524](https://linear.app/empyreansolutions/issue/EXP-1524/report-treasury-detail-pipeline-summary)).

**Kirthika Krishnan** has about 15 QA-harness bugs in Triage, filed Dec 14 to 21. They include content calls returning 404 or 403 on QA for Customer Detail, Relationship Detail and Residential Mortgage Home, and a Closed Reason doughnut on Deposit Detail that doesn't render ([EXP-1716](https://linear.app/empyreansolutions/issue/EXP-1716/customer-detail-post-contentcustomer-detail-customer-returns-http-404-on)). None of her items has been updated in a week, and her four test-automation items have been "In Progress" for three to four months.

**Jack Wilkins** is waiting on you for the Credit Risk rating answer and hasn't updated anything in six days. **Dale Dawson**'s two Needs More Info items, on Loan Maturities negative values and the Residential Mortgage construction definition, haven't moved in 12 or more days. **Stephen Smyth**'s reporting-layer fixes are waiting on QA. His Explorer item, where the deposit-detail summary panel doesn't reconcile with its breakdown, is High and hasn't moved in 27 days ([EXP-800](https://linear.app/empyreansolutions/issue/EXP-800/deposit-detail-summary-panel-doesnt-reconcile-with-its-breakdown-no)).

**Unassigned urgent work:** Three urgent Console Admin pages are all Blocked with no owner. They are expense hierarchy per page, pledgeable product codes, and pipeline stages, and they exist to unblock Data Platform ([EXP-1263](https://linear.app/empyreansolutions/issue/EXP-1263/admin-console-admin-assign-expense-hierarchy-per-page-unblock-data), [EXP-1260](https://linear.app/empyreansolutions/issue/EXP-1260/admin-pledgeable-product-codes-page-and-tables-unblock-data-platform), [EXP-1257](https://linear.app/empyreansolutions/issue/EXP-1257/admin-pipeline-stages-management-page-unblock-data-platform)). Two older urgent Instrument Detail and Pledged Investments items have been blocked for about 50 days. A High production bug, where Product Library's Pyramid message call returns 400 on page load, is unassigned and hasn't moved in 53 days ([EXP-1478](https://linear.app/empyreansolutions/issue/EXP-1478/product-library-getpyramidmessage-returns-400-on-page-load-prod)).

## Cycle

Explorer's Cycle 26 started last night and ends Jan 11, with 13 days left. It carries 108 open issues: 64 in QA Backlog, 20 Todo, 12 Blocked and 7 In Progress. Linear shows about 21% progress. The risk is high, because nothing closed yesterday and most of the scope is waiting on QA.
