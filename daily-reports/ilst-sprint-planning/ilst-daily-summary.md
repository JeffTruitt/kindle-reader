---
title: ILST daily summary
section: daily-reports/ilst-sprint-planning
type: dated
date: 2027-01-01
summary: Daily status of the ILST project for 2027-01-01, refreshed each weekday.
layout: article
---

# ILST daily summary: Friday, January 1, 2027

Period covered: Thursday, December 31, 2026, 7:28 AM CT to Friday, January 1, 2027, 7:32 AM CT.

## 1. Summary

It was a very quiet holiday period for ILST. No ILST MVP issue changed status; the only ILST MVP activity was Dylan McMahon linking DV-782 as a related issue to [LIQ-800](https://linear.app/empyreansolutions/issue/LIQ-800/be-upload-position-data-from-a-file-excel-or-csv-into-the-data) and [LIQ-824](https://linear.app/empyreansolutions/issue/LIQ-824/be-position-load-core-template-file-checks-and-load-into-the-data). In ILST Platform Onboarding, Ian O'Reilly moved [PLTENG-2576](https://linear.app/empyreansolutions/issue/PLTENG-2576/tf-tenant-tf-app-plane-started-bootstrap-job-creates-per-tenant) (per-tenant SQL users bootstrap job) from Backlog to In Progress and attached a PR, and ILST Data Adapter had no activity. The sprint is Liquidity Cycle 40 (Monday, December 28, 2026 to Sunday, January 3, 2027), with 0 working days left because today is New Year's Day and the weekend follows; Cycle 41 starts Monday, January 4. ILST MVP has 0 of 11 cycle issues done (7 In Progress, 2 In Review, 1 Ready for QA, 1 Todo), and no new bugs or defects were opened.

## 2. 2026.12 release status

The [2026.12 release](https://linear.app/empyreansolutions/pipeline/ilst-prod-deployment/release/202612-383657918882) (ILST Prod Deployment pipeline) has 54 issues:

- Done: 50
- In Review: 1 ([LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833/ilst-open-data-platform-decisions-left-from-liq-692-schema-history))
- Ready for QA: 1 ([LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq))
- Canceled: 1 ([LIQ-589](https://linear.app/empyreansolutions/issue/LIQ-589/stand-up-ilst-app-connection-and-read-from-ilst-gold))
- Duplicate: 1 ([LIQ-799](https://linear.app/empyreansolutions/issue/LIQ-799/be-calc-engine-one-job-per-ilst-scenario-adr-0023))

That is 50 of 54 done (92.6%), or 50 of 52 (96.2%) if you leave out the canceled and duplicate items. The December 31, 2026 target passed yesterday, so the release is 1 day past its target. All counts are unchanged from the previous weekday. The deploy tickets are not finished: [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there) (QA deploy) is still Todo and [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run) (prod deploy) is In Progress, and both now show a due date of January 6, 2027 in Linear, not December 23 and December 31.

## 3. Update per individual

### Bryan Cliffe

No ILST changes in the period; all of Bryan's sprint items were last touched on December 28 or earlier.

- [LIQ-523](https://linear.app/empyreansolutions/issue/LIQ-523/connect-ilst-to-the-liquidity-snowflake-share-and-read-cp-via-an-ilst): Connect ILST to the liquidity Snowflake share and read CP through an ILST gold view. In Progress, stale (last update December 28).
- [LIQ-573](https://linear.app/empyreansolutions/issue/LIQ-573/calc-engine-contract-for-ilst-what-ilst-sends-and-expects-back-built): Calc engine contract for ILST (what ILST sends and expects back). In Progress, stale (December 28).
- [LIQ-699](https://linear.app/empyreansolutions/issue/LIQ-699/ilst-run-one-production-sized-sp-run-job-finish-and-profile-it-and): Run and profile one production-sized SP_RUN_JOB, and measure setup save. In Progress, stale (December 28).
- [LIQ-588](https://linear.app/empyreansolutions/issue/LIQ-588/build-ilst-gold-pipeline-from-share): Build the ILST gold pipeline from the share. Todo, stale (December 28).
- [LIQ-685](https://linear.app/empyreansolutions/issue/LIQ-685/snowflake-ci-run-the-engine-parity-slow-tests-on-prs-that-change-run): Snowflake CI, run the engine parity tests on PRs that change run-engine SQL. In Progress, stale (December 10).
- [LIQ-680](https://linear.app/empyreansolutions/issue/LIQ-680/snowflake-ci-run-the-integration-job-in-parallel-pytest-xdist-and-tier): Snowflake CI, run the integration job in parallel and tier the slow engine tests. In Review, stale (December 10).
- [LIQ-800](https://linear.app/empyreansolutions/issue/LIQ-800/be-upload-position-data-from-a-file-excel-or-csv-into-the-data): Back end for uploading position data from Excel or CSV. Backlog, Urgent, not in the sprint; DV-782 was linked as related yesterday.

### Joey McCarthy

No status changes in the period.

- [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq): Decisions to settle with Data Platform before the pilot apply. Ready for QA, stale (December 21).
- [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833/ilst-open-data-platform-decisions-left-from-liq-692-schema-history): Open Data Platform decisions left from LIQ-692. In Review, stale (December 22).
- [LIQ-550](https://linear.app/empyreansolutions/issue/LIQ-550/derivative-collateral-calls-market-move-and-downgrade-replaces-the-day): Derivative collateral calls for market move and downgrade. In Progress, stale (December 16).
- [LIQ-590](https://linear.app/empyreansolutions/issue/LIQ-590/enable-loading-via-into-ilst-via-excel-ingest-for-localdev-testing): Load data into ILST through Excel ingest for local and dev testing. In Progress, stale (December 12).
- [LIQ-824](https://linear.app/empyreansolutions/issue/LIQ-824/be-position-load-core-template-file-checks-and-load-into-the-data): Back end for the position load core (template, file checks, load). Done (completed earlier, in Cycle 39); DV-782 was linked as related yesterday.

### Darragh Madden

No activity in the period.

- [LIQ-775](https://linear.app/empyreansolutions/issue/LIQ-775/projects-create-and-pin-tests): Projects create and pin tests. In Progress, stale (December 18).

### Dylan McMahon

Dylan linked DV-782 as a related issue to [LIQ-800](https://linear.app/empyreansolutions/issue/LIQ-800/be-upload-position-data-from-a-file-excel-or-csv-into-the-data) and [LIQ-824](https://linear.app/empyreansolutions/issue/LIQ-824/be-position-load-core-template-file-checks-and-load-into-the-data) on December 31. He has no assigned ILST sprint work.

### Ian O'Reilly (ILST Platform Onboarding)

Ian started work on the per-tenant SQL users bootstrap job and attached a PR last night.

- [PLTENG-2576](https://linear.app/empyreansolutions/issue/PLTENG-2576/tf-tenant-tf-app-plane-started-bootstrap-job-creates-per-tenant): Plane-started bootstrap job creates per-tenant contained users. Moved from Backlog to In Progress on December 31 at 6:54 PM CT.
- [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there): Deploy ILST to QA and prove an end-to-end run. Todo, due January 6, stale (December 28).
- [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run): Deploy ILST to prod and prove an end-to-end run. In Progress, due January 6, stale (December 28).

### Unassigned

There are no unassigned ILST MVP items in Cycle 40.

## 4. New bugs opened

No new bugs were opened in the period, and no new issues that are effectively defects were created in ILST MVP, ILST Platform Onboarding or ILST Data Adapter. ILST MVP has no open issues with the Bug label.

## 5. What moved to QA

Nothing moved into Ready for QA or QA testing in the period. [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq) (Joey McCarthy) is still sitting in Ready for QA, where it has been since about December 21, and nothing is in QA testing.

## 6. Action items for Jeff

1. Confirm the new plan for the 2026.12 release: the December 31 target has passed with [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833/ilst-open-data-platform-decisions-left-from-liq-692-schema-history) In Review and [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq) Ready for QA, so either move the target date to January 6 to match [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there) and [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run), or move those two issues out of the release.
2. Check the order of the deploy tickets with Ian O'Reilly: the prod deploy [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run) is In Progress while the QA deploy [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there) is still Todo.
3. Get someone to QA [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq), which has waited in Ready for QA for about 11 days.
4. Before Cycle 41 starts Monday, review the Cycle 40 carry-over: all 11 ILST items are unfinished, and [LIQ-590](https://linear.app/empyreansolutions/issue/LIQ-590/enable-loading-via-into-ilst-via-excel-ingest-for-localdev-testing), [LIQ-550](https://linear.app/empyreansolutions/issue/LIQ-550/derivative-collateral-calls-market-move-and-downgrade-replaces-the-day), [LIQ-685](https://linear.app/empyreansolutions/issue/LIQ-685/snowflake-ci-run-the-engine-parity-slow-tests-on-prs-that-change-run) and [LIQ-680](https://linear.app/empyreansolutions/issue/LIQ-680/snowflake-ci-run-the-integration-job-in-parallel-pytest-xdist-and-tier) have been stale since mid-December.
5. Consider bringing these Urgent backlog items into Cycle 41: [LIQ-800](https://linear.app/empyreansolutions/issue/LIQ-800/be-upload-position-data-from-a-file-excel-or-csv-into-the-data) (back end for the position upload, Bryan Cliffe) and [LIQ-801](https://linear.app/empyreansolutions/issue/LIQ-801/fe-upload-position-data-template-download-file-upload-and-result) (front end for the position upload, Eoin Cronin), plus the Todo grants [LIQ-690](https://linear.app/empyreansolutions/issue/LIQ-690/tf-app-grant-app-ilst-data-create-table-to-ilst-runtime-role-sp-run) and [LIQ-695](https://linear.app/empyreansolutions/issue/LIQ-695/tf-app-grant-usage-on-fn-walk-mode-b-to-ilst-runtime-role) that the SP_RUN_JOB work depends on.
6. Assign owners to the high-priority unassigned backlog items [LIQ-842](https://linear.app/empyreansolutions/issue/LIQ-842/load-the-corrected-30-sep-data-set-into-demoacme-and-verify-known), [LIQ-843](https://linear.app/empyreansolutions/issue/LIQ-843/test-data-add-temporary-fhlb-and-discount-window-capacity-rows-to), [LIQ-847](https://linear.app/empyreansolutions/issue/LIQ-847/be-loan-rollover-applies-to-all-principal-received-after-the-inflow), [LIQ-849](https://linear.app/empyreansolutions/issue/LIQ-849/be-read-reported-fhlb-and-discount-window-capacity-from-pledged), [LIQ-813](https://linear.app/empyreansolutions/issue/LIQ-813/securities-outside-the-buffer-calc-engine-cash-flows-plus-the-inflow) and [LIQ-820](https://linear.app/empyreansolutions/issue/LIQ-820/golden-run-sql-checks-for-manual-go-live-comparison).
7. Follow up on [LIQ-783](https://linear.app/empyreansolutions/issue/LIQ-783/decide-open-automation-blockers) (Decide open automation blockers, Urgent, Darragh Madden), which has been in Todo since December 17.

Non-ILST Cycle 40 noise: the other 41 Liquidity cycle issues had no updates in the period.
