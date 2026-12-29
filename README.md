# EDH Dashboard Sample

This repository is a Databricks dashboard that uses the shared CI/CD workflows from `edh-platform-github-action-template`.

## What this repo contains

- `databricks.yml` and `resources/hello_dashboard.yml`
- `src/hello_dashboard.lvdash.json`
- `application.properties`
- `cicd/pipelines/jobConfigs.json`
- `cicd/pipelines/databricksHosts.json`
- `.github/workflows/dashboard-build.yml`
- `.github/workflows/dashboard-deploy-pipeline.yml`
- `.github/workflows/back-merge.yml`
- `.github/workflows/rollback.yml`

The callers use `dashboard-build-pipeline.yml`, `dashboard-deploy-pipeline.yml`, `back-merge-pipeline.yml`, and `dashboard-rollback-pipeline.yml` on branch `refactor/unified-dbx-cicd`.

## First GitHub setup

1. Push this repository to GitHub.
2. Allow this repository to call the template repository.
3. Add secrets:
   - `EDH_DBXWF_DENG_DEV_CLIENT_ID`
   - `EDH_DBXWF_DENG_DEV_CLIENT_SECRET`
   - matching secrets for `TST`, `STG`, `PRD`, and `SBX` when those environments are used
   - `EDH_SONAR_TOKEN`
   - `EDH_ARTIFACT_AWS_DENG_ROLE_ARN` when publishing artifacts to S3
4. Create GitHub environments `dev`, `tst`, `stg`, `prd`, `sbx`, and `prd-approver`.
5. Set Actions variables `SONAR_HOST_URL` and `SONAR_ORGANIZATION` for SonarQube Cloud.
6. This sample currently uses `ubuntu-latest`. Enterprise callers keep `org-arc-runner-set`.

Replace the workspace URLs in `databricks.yml` and `cicd/pipelines/databricksHosts.json` before using a different workspace. Replace the warehouse name if `Serverless Starter Warehouse` does not exist there.

## How to use the CI/CD workflow

1. Create a feature branch from `develop`.
2. Change the dashboard, for example the table title or query in `src/hello_dashboard.lvdash.json`.
3. Commit and push the feature branch.
4. GitHub starts **Build**. On `feature/*` that run validates the bundle, runs SonarQube, and deploys the local dashboard.
5. Merge to `develop` to publish the bundle and auto-deploy to DEV.
6. Cut `release/v1.0.0` to deploy TST and STG.
7. Merge to `main` to deploy PRD after approval.

A merged `bugfix/*` pull request into `release/*` back-merges that release branch into `develop`. A merged `hotfix/*` pull request into `main` back-merges `main` into `develop` and into each open `release/*` branch. A conflict leaves the back-merge pull request open and fails **Back merge**.

Manual deploy: **Actions** → **Deploy** → **Run workflow**. DEV deploys from `develop`, TST and STG from `release/*`, and PRD from `main`.

Manual rollback: **Actions** → **Rollback** → **Run workflow** from the same branch that owns the environment. Leave `rollback_to` empty to restore the previous successful deployment. Rollback redeploys that published artifact and opens a revert pull request. It does not rebuild the dashboard.

Back-merge verification note.

Rollback verification note.
