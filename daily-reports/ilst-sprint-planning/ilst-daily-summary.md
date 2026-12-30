---
title: ILST daily summary
section: daily-reports/ilst-sprint-planning
type: dated
date: 2026-12-30
summary: Daily status of the ILST project for 2026-12-30, refreshed each weekday.
layout: article
---

# ILST daily summary: Wed Dec 30, 2026

This covers 7:28 AM CT Tue Dec 29 to 7:28 AM CT Wed Dec 30.

## 1. Summary

ILST MVP work on the Liquidity team was quiet. No LIQ issues were created, moved, or updated in the last 24 hours. The only real activity was on ILST Platform Onboarding. Ian O'Reilly finished [PLTENG-2571](https://linear.app/empyreansolutions/issue/PLTENG-2571/tf-tenant-tenant-sql-root-creates-per-tenant-databases-in-the-placed) (the Tenant SQL root creates per-tenant databases in the placed pool), which unblocked [PLTENG-2576](https://linear.app/empyreansolutions/issue/PLTENG-2576/tf-tenant-tf-app-plane-started-bootstrap-job-creates-per-tenant). Cycle 40 runs Dec 28 to Jan 3 and has 2 working days left: today and Dec 31. Jan 1 is New Year's Day and Jan 2 and 3 fall on the weekend. ILST MVP has 0 of its 11 sprint issues done, and no new bugs or defects were opened.

## 2. 2026.12 release status

[Release 2026.12 (ILST Prod Deployment)](https://linear.app/empyreansolutions/pipeline/ilst-prod-deployment/release/202612-383657918882) has 54 issues, the same as yesterday.

- Done: 50, no change
- In Review: 1 ([LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833/ilst-open-data-platform-decisions-left-from-liq-692-schema-history)), no change
- Ready for QA: 1 ([LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq)), no change
- Canceled: 1 ([LIQ-589](https://linear.app/empyreansolutions/issue/LIQ-589/stand-up-ilst-app-connection-and-read-from-ilst-gold)), no change
- Duplicate: 1 ([LIQ-799](https://linear.app/empyreansolutions/issue/LIQ-799/be-calc-engine-one-job-per-ilst-scenario-adr-0023)), no change

The release is 93% done (50 of 54), or 96% (50 of 52) without the canceled and duplicate tickets. The Dec 31 target is 1 day away. The two deploy tickets aren't in the release's issue list and are due Jan 6: [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there) (QA deploy, Todo) and [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run) (prod deploy, In Progress). So the actual deploy will likely land after the Dec 31 target.

## 3. Update per individual

### Ian O'Reilly

Ian closed one ILST Platform Onboarding ticket overnight, and three of his other tickets got automatic nudges for having no activity in 3+ days.

- [PLTENG-2571](https://linear.app/empyreansolutions/issue/PLTENG-2571/tf-tenant-tenant-sql-root-creates-per-tenant-databases-in-the-placed): The Tenant SQL root creates per-tenant databases in the placed pool. It's Done as of 11:58 PM CT Dec 29 (**completed in period**). He moved it from Backlog to In Progress and merged tf-tenant #124 through #126 the same evening.
- [PLTENG-2561](https://linear.app/empyreansolutions/issue/PLTENG-2561/tf-infra-tenant-catalog-in-10160-with-product-enablement-as-the-single): Tenant catalog with product enablement as the single source of truth. In Progress, **stale** (nudged Dec 29).
- [PLTENG-3072](https://linear.app/empyreansolutions/issue/PLTENG-3072/empyrean-deployment-config-deploy-ilst-api-and-ui-to-qa): Deploy the ILST API and UI to QA. In Progress, **stale** (nudged Dec 29).
- [PLTENG-3075](https://linear.app/empyreansolutions/issue/PLTENG-3075/empyrean-deployment-config-deploy-ilst-api-and-ui-to-prod): Deploy the ILST API and UI to prod. In Progress, **stale** (nudged Dec 29).
- [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there): Release 1 deploy to QA, proving an end-to-end project run. Todo, High, due Jan 6. No update since Dec 28.
- [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run): Release 1 deploy to prod, proving an end-to-end project run. In Progress, High, due Jan 6. No update since Dec 28.

### Bryan Cliffe

Bryan had no Linear activity in the period. He has 6 of the 11 ILST sprint issues.

- [LIQ-523](https://linear.app/empyreansolutions/issue/LIQ-523/connect-ilst-to-the-liquidity-snowflake-share-and-read-cp-via-an-ilst): Connect ILST to the liquidity Snowflake share and read CP through an ILST gold view. In Progress, High.
- [LIQ-573](https://linear.app/empyreansolutions/issue/LIQ-573/calc-engine-contract-for-ilst-what-ilst-sends-and-expects-back-built): Calc engine contract for ILST, covering what ILST sends and gets back. In Progress, High.
- [LIQ-588](https://linear.app/empyreansolutions/issue/LIQ-588/build-ilst-gold-pipeline-from-share): Build the ILST gold pipeline from the share. Todo, High.
- [LIQ-699](https://linear.app/empyreansolutions/issue/LIQ-699/ilst-run-one-production-sized-sp-run-job-finish-and-profile-it-and): Run one production-sized SP_RUN_JOB and profile it. In Progress.
- [LIQ-685](https://linear.app/empyreansolutions/issue/LIQ-685/snowflake-ci-run-the-engine-parity-slow-tests-on-prs-that-change-run): Snowflake CI runs the engine parity tests on PRs that change run-engine SQL. In Progress, **stale** (no update since Dec 10).
- [LIQ-680](https://linear.app/empyreansolutions/issue/LIQ-680/snowflake-ci-run-the-integration-job-in-parallel-pytest-xdist-and-tier): Snowflake CI runs the integration job in parallel and tiers the slow engine tests. In Review, **stale** (no update since Dec 10).

### Joey McCarthy

Joey had no Linear activity in the period.

- [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq): Decisions to settle with Data Platform before the pilot apply. Ready for QA, **stale** (no update since Dec 21).
- [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833/ilst-open-data-platform-decisions-left-from-liq-692-schema-history): Data Platform decisions still open after LIQ-692. In Review, **stale** (no update since Dec 22).
- [LIQ-550](https://linear.app/empyreansolutions/issue/LIQ-550/derivative-collateral-calls-market-move-and-downgrade-replaces-the-day): Derivative collateral calls for market moves and downgrades. In Progress, Medium, **stale** (no update since Dec 16).
- [LIQ-590](https://linear.app/empyreansolutions/issue/LIQ-590/enable-loading-via-into-ilst-via-excel-ingest-for-localdev-testing): Excel ingest into ILST for local and dev testing. In Progress, High, **stale** (no update since Dec 12).

### Darragh Madden

Darragh had no Linear activity in the period.

- [LIQ-775](https://linear.app/empyreansolutions/issue/LIQ-775/projects-create-and-pin-tests): Tests for creating and pinning projects. In Progress, High, **stale** (no update since Dec 18).

### Unassigned

No ILST sprint items are unassigned. On ILST Platform Onboarding, [PLTENG-2576](https://linear.app/empyreansolutions/issue/PLTENG-2576/tf-tenant-tf-app-plane-started-bootstrap-job-creates-per-tenant) (a bootstrap job creates per-tenant contained users) is now unblocked but still in Backlog with no owner. ILST Data Adapter had no activity. Cycle 40 also has 41 issues outside ILST, mostly Security Findings and FR2052a, and none of them changed in the period.

## 4. New bugs opened

There were none. No issues were created on the Liquidity team in the period, and no ILST project got a new issue that looks like a defect.

## 5. What moved to QA

Nothing moved into Ready for QA or QA testing in the period. [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq) (Joey McCarthy) is still the only ILST item in Ready for QA, where it has sat since Dec 21. Nothing is in QA testing.

## 6. Action items for Jeff

These are recommendations only. Nothing was changed in Linear.

1. **Settle the release date.** [Release 2026.12](https://linear.app/empyreansolutions/pipeline/ilst-prod-deployment/release/202612-383657918882) targets Dec 31, but [PLTENG-3833](https://linear.app/empyreansolutions/issue/PLTENG-3833/release-1-deploy-ilst-to-qa-and-prove-an-end-to-end-project-run-there) and [PLTENG-3834](https://linear.app/empyreansolutions/issue/PLTENG-3834/release-1-deploy-ilst-to-prod-and-prove-an-end-to-end-project-run) are due Jan 6 and aren't in the release. Check with Ian whether to move the target to Jan 6 or add the deploy tickets to the release.
2. **Get a status on the deploy work.** [PLTENG-3072](https://linear.app/empyreansolutions/issue/PLTENG-3072/empyrean-deployment-config-deploy-ilst-api-and-ui-to-qa) and [PLTENG-3075](https://linear.app/empyreansolutions/issue/PLTENG-3075/empyrean-deployment-config-deploy-ilst-api-and-ui-to-prod) (deploying the ILST API and UI to QA and prod) were flagged as stale. Ask Ian for an update, since they gate the release.
3. **Close the two open release items.** Get someone to QA [LIQ-692](https://linear.app/empyreansolutions/issue/LIQ-692/ilst-decisions-to-settle-with-data-platform-before-the-pilot-apply-liq), which has been in Ready for QA for 9 days, and push [LIQ-833](https://linear.app/empyreansolutions/issue/LIQ-833/ilst-open-data-platform-decisions-left-from-liq-692-schema-history) through review after 8 days.
4. **Plan the Cycle 40 rollover now.** With 2 working days left and 0 of 11 done, re-scope or move these stale items before they carry over: [LIQ-590](https://linear.app/empyreansolutions/issue/LIQ-590/enable-loading-via-into-ilst-via-excel-ingest-for-localdev-testing), [LIQ-685](https://linear.app/empyreansolutions/issue/LIQ-685/snowflake-ci-run-the-engine-parity-slow-tests-on-prs-that-change-run), [LIQ-680](https://linear.app/empyreansolutions/issue/LIQ-680/snowflake-ci-run-the-integration-job-in-parallel-pytest-xdist-and-tier), [LIQ-550](https://linear.app/empyreansolutions/issue/LIQ-550/derivative-collateral-calls-market-move-and-downgrade-replaces-the-day), and [LIQ-775](https://linear.app/empyreansolutions/issue/LIQ-775/projects-create-and-pin-tests).
5. **Check on the gold pipeline.** [LIQ-588](https://linear.app/empyreansolutions/issue/LIQ-588/build-ilst-gold-pipeline-from-share) (High) is still in Todo. Ask Bryan whether it's blocked on Data Platform, and think about moving one of his 6 items to someone else.
6. **Assign an owner to [PLTENG-2576](https://linear.app/empyreansolutions/issue/PLTENG-2576/tf-tenant-tf-app-plane-started-bootstrap-job-creates-per-tenant).** It's unblocked now that PLTENG-2571 is done.
