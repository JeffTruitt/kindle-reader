---
title: ILST daily summary
section: daily-reports/ilst-sprint-planning
type: dated
date: 2026-12-29
summary: Daily status of the ILST project for 2026-12-29, refreshed each weekday.
layout: article
---

## Summary

The last 24 hours were quiet on the build side, which fits the holiday week. No ILST MVP issue changed status. Most of the activity was your own triage on Dec 28: you re-dated 13 ILST tickets to Jan 6–8 and raised priorities on several of them. Ian O’Reilly closed three ILST Platform Onboarding tickets and canceled one. The sprint is Cycle 40 on the Liquidity team, running Dec 28, 2026 to Jan 3, 2027. It has 3 working days left (Dec 29–31), since Jan 1 is the New Year's holiday and Jan 2–3 is a weekend. So far 0 of the 11 ILST MVP sprint issues are done. No new bugs or defects were opened anywhere on the Liquidity team.

## 2026.12 release status

The [2026.12 release](https://linear.app/empyreansolutions/pipeline/ilst-prod-deployment/release/202612-383657918882) has 54 issues, and 50 of them are done (93%, or 96% if you leave out the canceled and duplicate tickets). The target is Dec 31, 2026, which is 2 days away. Here is the count by status:

- Done: 50 (no change since the previous weekday)
- In Review: 1, [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833/ilst-open-data-platform-decisions-left-from-liq-692-schema-history) (no change)
- Ready for QA: 1, [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq) (no change)
- Canceled: 1, [LIQ-589](https://linear.app/empyreansolutions/issue/LIQ-589/stand-up-ilst-app-connection-and-read-from-ilst-gold) (no change)
- Duplicate: 1, [LIQ-799](https://linear.app/empyreansolutions/issue/LIQ-799/be-calc-engine-one-job-per-ilst-scenario-adr-0023) (no change)

No release ticket changed status in the period. The notable risk is the deploy work. The QA deploy [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there) is still Todo, and the prod deploy [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run) is In Progress. Both now have a Jan 6, 2027 due date, which is after the Dec 31 target. Neither ticket is in the release's issue list.

## Update per individual

### Jeff Truitt

You did a planning pass on Dec 28. You moved due dates to Jan 6–8 and set or raised priorities on the ILST tickets listed below. You also lowered both deploy tickets from Urgent to High.

- [LIQ-800](https://linear.app/empyreansolutions/issue/LIQ-800/be-upload-position-data-from-a-file-excel-or-csv-into-the-data): Back-end upload of position data from Excel or CSV. You raised it to Urgent and set it due Jan 8. It is in Backlog and assigned to Bryan Cliffe.
- [LIQ-801](https://linear.app/empyreansolutions/issue/LIQ-801/fe-upload-position-data-template-download-file-upload-and-result): Front-end upload screen for position data. You raised it to Urgent and set it due Jan 8. It is in Backlog and assigned to Eoin Cronin.
- [LIQ-573](https://linear.app/empyreansolutions/issue/LIQ-573/calc-engine-contract-for-ilst-what-ilst-sends-and-expects-back-built), [LIQ-523](https://linear.app/empyreansolutions/issue/LIQ-523/connect-ilst-to-the-liquidity-snowflake-share-and-read-cp-via-an-ilst), [LIQ-588](https://linear.app/empyreansolutions/issue/LIQ-588/build-ilst-gold-pipeline-from-share), [LIQ-699](https://linear.app/empyreansolutions/issue/LIQ-699/ilst-run-one-production-sized-sp-run-job-finish-and-profile-it-and): Sprint items, re-dated to Jan 6–8.
- [LIQ-690](https://linear.app/empyreansolutions/issue/LIQ-690/tf-app-grant-app-ilst-data-create-table-to-ilst-runtime-role-sp-run), [LIQ-695](https://linear.app/empyreansolutions/issue/LIQ-695/tf-app-grant-usage-on-fn-walk-mode-b-to-ilst-runtime-role), [LIQ-712](https://linear.app/empyreansolutions/issue/LIQ-712/project-data-step-what-the-dataset-holds-what-didnt-map-and-the-data), [LIQ-714](https://linear.app/empyreansolutions/issue/LIQ-714/aggregate-and-measure-m6-each-runs-saved-results), [LIQ-715](https://linear.app/empyreansolutions/issue/LIQ-715/results-summary-the-overview-by-scenario-and-horizon): Non-sprint Todo items, re-dated to Jan 6–8.
- [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there), [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run): Deploy tickets, re-dated to Jan 6 and changed from Urgent to High.

### Bryan Cliffe

Bryan made no changes of his own in the period. The Dec 28 updates on his tickets were your date and priority edits. He owns 7 of the 11 ILST sprint items, plus more Todo work due Jan 6–8.

- [LIQ-523](https://linear.app/empyreansolutions/issue/LIQ-523/connect-ilst-to-the-liquidity-snowflake-share-and-read-cp-via-an-ilst): Connect ILST to the liquidity Snowflake share and read CP. It is In Progress, High priority, due Jan 6.
- [LIQ-573](https://linear.app/empyreansolutions/issue/LIQ-573/calc-engine-contract-for-ilst-what-ilst-sends-and-expects-back-built): Calc engine contract (what ILST sends and gets back). It is In Progress, High priority, due Jan 6.
- [LIQ-588](https://linear.app/empyreansolutions/issue/LIQ-588/build-ilst-gold-pipeline-from-share): Build the ILST gold pipeline from the share. It is Todo, High priority, due Jan 6.
- [LIQ-699](https://linear.app/empyreansolutions/issue/LIQ-699/ilst-run-one-production-sized-sp-run-job-finish-and-profile-it-and): Run and profile one production-sized SP_RUN_JOB. It is In Progress, Medium priority, due Jan 8.
- [LIQ-685](https://linear.app/empyreansolutions/issue/LIQ-685/snowflake-ci-run-the-engine-parity-slow-tests-on-prs-that-change-run): Snowflake CI, run the engine parity tests on PRs. It is In Progress and stale (last update Dec 10).
- [LIQ-680](https://linear.app/empyreansolutions/issue/LIQ-680/snowflake-ci-run-the-integration-job-in-parallel-pytest-xdist-and-tier): Snowflake CI, run the integration job in parallel. It is In Review and stale (last update Dec 10).
- [LIQ-800](https://linear.app/empyreansolutions/issue/LIQ-800/be-upload-position-data-from-a-file-excel-or-csv-into-the-data): Back-end position-data upload. It is in Backlog, Urgent, due Jan 8, and not in the sprint.
- [LIQ-690](https://linear.app/empyreansolutions/issue/LIQ-690/tf-app-grant-app-ilst-data-create-table-to-ilst-runtime-role-sp-run), [LIQ-695](https://linear.app/empyreansolutions/issue/LIQ-695/tf-app-grant-usage-on-fn-walk-mode-b-to-ilst-runtime-role): tf-app grants (CREATE TABLE and FN_WALK_MODE_B usage) for the ILST runtime role. Both are Todo, High priority, due Jan 6, and not in the sprint.
- [LIQ-712](https://linear.app/empyreansolutions/issue/LIQ-712/project-data-step-what-the-dataset-holds-what-didnt-map-and-the-data), [LIQ-714](https://linear.app/empyreansolutions/issue/LIQ-714/aggregate-and-measure-m6-each-runs-saved-results), [LIQ-715](https://linear.app/empyreansolutions/issue/LIQ-715/results-summary-the-overview-by-scenario-and-horizon): Project Data step, the aggregate and measure step (M6), and the results summary. All are Todo, Medium priority, due Jan 8, and not in the sprint.

### Joey McCarthy

Joey had no activity in the period. All four of his sprint items are stale.

- [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq): Decisions to settle with Data Platform before the pilot. It has been Ready for QA since Dec 21, its due date (Dec 18) has passed, and it is a release item.
- [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833/ilst-open-data-platform-decisions-left-from-liq-692-schema-history): Open Data Platform decisions left over from LIQ-692. It has been In Review since Dec 22, is stale, and is a release item.
- [LIQ-550](https://linear.app/empyreansolutions/issue/LIQ-550/derivative-collateral-calls-market-move-and-downgrade-replaces-the-day): Derivative collateral calls (market move and downgrade). It is In Progress and stale (last update Dec 16).
- [LIQ-590](https://linear.app/empyreansolutions/issue/LIQ-590/enable-loading-via-into-ilst-via-excel-ingest-for-localdev-testing): Load data into ILST through Excel ingest for local and dev testing. It is In Progress and stale (last update Dec 12).

### Darragh Madden

Darragh had no activity in the period.

- [LIQ-775](https://linear.app/empyreansolutions/issue/LIQ-775/projects-create-and-pin-tests): Projects create and pin tests. It is In Progress, High priority, stale since Dec 18, and overdue (due Dec 17).

### Eoin Cronin

Eoin had no activity of his own. His one ILST ticket was re-prioritized by you.

- [LIQ-801](https://linear.app/empyreansolutions/issue/LIQ-801/fe-upload-position-data-template-download-file-upload-and-result): Front-end position-data upload. It is in Backlog, Urgent, due Jan 8, and not in the sprint.

### Ian O’Reilly

Ian did a ticket cleanup pass in ILST Platform Onboarding on Dec 28. He closed three tickets, canceled one, and estimated both deploy tickets at 5 points.

- [PLTENG-3074](https://linear.app/empyreansolutions/issue/PLTENG-3074/empyrean-deployment-config-deploy-ilst-api-and-ui-to-staging): Deploy the ILST API and UI to staging. He completed it in the period.
- [PLTENG-3738](https://linear.app/empyreansolutions/issue/PLTENG-3738/ilst-backend-api-platform-asks-for-the-calc-engine-orchestrator): Platform asks for the calc engine orchestrator. He completed it in the period, which resolved the blocker on LIQ-539.
- [PLTENG-2598](https://linear.app/empyreansolutions/issue/PLTENG-2598/empyrean-cli-emp-deploy-and-promote-across-both-deployment-config): emp deploy and promote across both deployment config repos. He completed it in the period.
- [PLTENG-3040](https://linear.app/empyreansolutions/issue/PLTENG-3040/tf-tenant-spike-one-tenant-onboarding-path-instantiation-and-content): Tenant onboarding spike. He canceled it in the period as superseded by PLTENG-3743.
- [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there): Release 1 deploy to QA with an end-to-end project run. It is Todo, High priority, due Jan 6.
- [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run): Release 1 deploy to prod with an end-to-end project run. It is In Progress, High priority, due Jan 6.

### Unassigned

There are no unassigned ILST items in the sprint. ILST Data Adapter had no activity.

Other Cycle 40 work outside ILST is 41 issues: Security Findings 17, FR2052a Thin Slice 13, FR2052a MVP 5, liquidity-regulatory-engine 3, 2052a UI 1, and 2 with no project.

## New bugs opened

No new issues were created on the Liquidity team in the period. That means no new Bug-labeled issues and no new defects.

## What moved to QA

No ILST issue moved into Ready for QA or QA testing in the period. [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq) (Joey McCarthy) is the only ILST sprint item in a QA state. It has been in Ready for QA since Dec 21. Nothing in the sprint is in QA testing.

## Action items for Jeff

1. Decide on the release date mismatch. Either move the 2026.12 target past Dec 31, or confirm the deploy tickets [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there) and [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run) (now due Jan 6) can land earlier. Also consider adding them to the release.
2. Close out the last two open release items. Get [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq) tested, since it has sat in Ready for QA for 8 days. Push for review on [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833/ilst-open-data-platform-decisions-left-from-liq-692-schema-history), which has been In Review since Dec 22.
3. Bring the Urgent upload stories [LIQ-800](https://linear.app/empyreansolutions/issue/LIQ-800/be-upload-position-data-from-a-file-excel-or-csv-into-the-data) and [LIQ-801](https://linear.app/empyreansolutions/issue/LIQ-801/fe-upload-position-data-template-download-file-upload-and-result) out of Backlog into Cycle 40 or the next cycle, since both are due Jan 8.
4. Pull the tf-app grants [LIQ-690](https://linear.app/empyreansolutions/issue/LIQ-690/tf-app-grant-app-ilst-data-create-table-to-ilst-runtime-role-sp-run) and [LIQ-695](https://linear.app/empyreansolutions/issue/LIQ-695/tf-app-grant-usage-on-fn-walk-mode-b-to-ilst-runtime-role) (due Jan 6) into the sprint, since they support Bryan's SP_RUN_JOB work in [LIQ-699](https://linear.app/empyreansolutions/issue/LIQ-699/ilst-run-one-production-sized-sp-run-job-finish-and-profile-it-and).
5. Check Bryan Cliffe's load. He has 7 sprint items plus 5 more Todo items due Jan 6–8 ([LIQ-712](https://linear.app/empyreansolutions/issue/LIQ-712/project-data-step-what-the-dataset-holds-what-didnt-map-and-the-data), [LIQ-714](https://linear.app/empyreansolutions/issue/LIQ-714/aggregate-and-measure-m6-each-runs-saved-results), [LIQ-715](https://linear.app/empyreansolutions/issue/LIQ-715/results-summary-the-overview-by-scenario-and-horizon), [LIQ-690](https://linear.app/empyreansolutions/issue/LIQ-690/tf-app-grant-app-ilst-data-create-table-to-ilst-runtime-role-sp-run), [LIQ-695](https://linear.app/empyreansolutions/issue/LIQ-695/tf-app-grant-usage-on-fn-walk-mode-b-to-ilst-runtime-role)).
6. Follow up with Darragh Madden on [LIQ-775](https://linear.app/empyreansolutions/issue/LIQ-775/projects-create-and-pin-tests), which is overdue and stale.
7. Clean up the sprint by moving long-dated, stale items out of Cycle 40: [LIQ-590](https://linear.app/empyreansolutions/issue/LIQ-590/enable-loading-via-into-ilst-via-excel-ingest-for-localdev-testing), [LIQ-550](https://linear.app/empyreansolutions/issue/LIQ-550/derivative-collateral-calls-market-move-and-downgrade-replaces-the-day), [LIQ-685](https://linear.app/empyreansolutions/issue/LIQ-685/snowflake-ci-run-the-engine-parity-slow-tests-on-prs-that-change-run), and [LIQ-680](https://linear.app/empyreansolutions/issue/LIQ-680/snowflake-ci-run-the-integration-job-in-parallel-pytest-xdist-and-tier) (due Jan 15–29, no updates for 2+ weeks).
