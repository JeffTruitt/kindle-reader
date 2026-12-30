---
title: "Console daily report, Wed Dec 30"
section: daily-reports/console-sprint-planning
type: dated
date: 2026-12-30
summary: "Another quiet holiday-week day with nothing completed in Explorer, two reporting-layer fixes closed, and several questions waiting on Jeff."
layout: article
---

**Console daily report: Wednesday, December 30, 2026**

Tuesday was another quiet holiday-week day for Explorer and Console: nothing in Explorer was completed or even updated, and the only connected movement was Data Platform closing two reporting-layer fixes. The biggest open items are an urgent untriaged homepage request and several questions that have been waiting on Jeff since December 22.

## What to look at

1. The urgent request to add a Maturity Date column to the Upcoming Maturities widget on the Deposit Product Manager homepage is still sitting in Triage, assigned to Christopher, along with his high-priority fix to stop the Financial Summary Yields tab from dividing by the absolute value of the average balance. Neither has been triaged since Monday ([EXP-1729](https://linear.app/empyreansolutions/issue/EXP-1729/deposit-product-manager-homepage-upcoming-maturities-add-maturity-date), [EXP-1728](https://linear.app/empyreansolutions/issue/EXP-1728/financial-summary-detail-trend-yields-tab-remove-absolute-value-from)).
2. Jack asked Jeff on December 22 whether a loan whose risk-rating code is missing from the customer's Risk Rating Scale should show as "Unmapped" on Credit Risk Home and Credit Risk Detail. That ticket is in Triage waiting on Jeff's answer ([EXP-1690](https://linear.app/empyreansolutions/issue/EXP-1690/credit-risk-home-and-credit-risk-detail-risk-groups-and-rating-order)).
3. Sinead asked on December 22 whether four older items are still needed: the three Residential Mortgage Portfolio Quality changes (Summary change columns, Trend table breakout, Breakdown tab FICO removal) and the Paid Off Loans date-format change, whose sections were removed. All four are in the current cycle under Needs More Info, so a yes or no would clean up the cycle ([EXP-697](https://linear.app/empyreansolutions/issue/EXP-697/residential-mortgage-detail-mortgage-portfolio-quality-summary-add-mom), [EXP-698](https://linear.app/empyreansolutions/issue/EXP-698/residential-mortgage-detail-mortgage-portfolio-quality-trend-tab-table), [EXP-699](https://linear.app/empyreansolutions/issue/EXP-699/residential-mortgage-detail-mortgage-portfolio-quality-breakdown-tab), [EXP-821](https://linear.app/empyreansolutions/issue/EXP-821/paid-off-loans-changes-2907)).
4. The real year-to-date Income Statement amount in the Snowflake GL tables was merged on December 10 and is still Ready for Test. Jeff's Income Statement YTD question is still marked Blocked on it, so it may be ready to unblock once that is verified ([DP-1868](https://linear.app/empyreansolutions/issue/DP-1868/add-gl-income-statement-ytd-amount-to-snowflake-daily-and-month-end), [EXP-1570](https://linear.app/empyreansolutions/issue/EXP-1570/exp-1241-needs-more-info-income-statement-ytd-amount-real-ytd-or-sum)).
5. Five Needs More Info items assigned to Jeff haven't moved since mid-December, led by the high-priority request to reorder the Residential Mortgage home page cards and the Top Depositors issue where the same customer splits into two rows ([EXP-1704](https://linear.app/empyreansolutions/issue/EXP-1704/residential-mortgage-home-reorder-home-page-cards), [EXP-1631](https://linear.app/empyreansolutions/issue/EXP-1631/deposit-detail-top-depositors-cust-inc-cust-dec-ytd-same-customer)).

## What got done

Nothing in Explorer was completed yesterday or so far this morning, and no Explorer issue has been updated since Monday morning. On the Data Platform side, Stephen closed two reporting-layer fixes after checking them on dev: a refresh that rebuilt the lock list but left the Income Statement amounts under it stale, and a build marker so the reporting service can tell when that layer lags behind ([DP-1978](https://linear.app/empyreansolutions/issue/DP-1978/reporting-layer-refresh-rebuilds-the-lock-list-but-not-the-income), [DP-1977](https://linear.app/empyreansolutions/issue/DP-1977/reporting-gold-publish-a-build-identity-or-months-locked-so-the)). These matter to Console because they keep the reporting layer's Income Statement figures in step with the latest run.

## What people are working on

Christopher has the two new Monday items in Triage (the Upcoming Maturities date column, marked urgent, and the Yields calculation fix), plus the Filters panel item where the first section doesn't open by default, which is waiting on more information ([EXP-1729](https://linear.app/empyreansolutions/issue/EXP-1729/deposit-product-manager-homepage-upcoming-maturities-add-maturity-date), [EXP-1728](https://linear.app/empyreansolutions/issue/EXP-1728/financial-summary-detail-trend-yields-tab-remove-absolute-value-from), [EXP-1500](https://linear.app/empyreansolutions/issue/EXP-1500/filter-panel-first-filter-section-isnt-open-by-default-when-the)).

Kirthika's Explorer queue hasn't moved this week: her four in-progress test-automation items (detail pages, homepage, credit risk detail, days past due) haven't been updated since September, and her large QA backlog was last touched on December 21 ([EXP-427](https://linear.app/empyreansolutions/issue/EXP-427/test-automation-detail-pages)).

Dale has two items waiting on more information and Eoin has one blocked item, none updated since mid-December.

Five urgent Explorer items are still blocked with no owner: the Console Admin pages for per-page expense hierarchy, Pledgeable Product Codes and Pipeline Stages, plus the Pledged Investments delete icon and the Instrument Detail chip timing check ([EXP-1263](https://linear.app/empyreansolutions/issue/EXP-1263), [EXP-1260](https://linear.app/empyreansolutions/issue/EXP-1260), [EXP-1257](https://linear.app/empyreansolutions/issue/EXP-1257), [EXP-1393](https://linear.app/empyreansolutions/issue/EXP-1393), [EXP-1409](https://linear.app/empyreansolutions/issue/EXP-1409)). Separately, about 16 high-priority items sit untriaged in Triage, mostly QA findings from December 14 to 21 such as pages returning 404 or 403 on QA and Commercial Lending chart and table getting out of sync.

## Cycle

Explorer Cycle 26 runs December 29 to January 11 with about 12 days left. Linear shows it at about 21% progress, but nothing has moved since it opened and it carries a lot of older in-progress and Needs More Info work, so the risk is mostly carried-over scope rather than new work.
