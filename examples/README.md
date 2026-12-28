# Caller examples

The caller workflows from the four app repos that used zedu-ci, copied as they ran in December 2026. The app repos are
gone, so these are the record of how the pieces connect. Nothing in this folder runs: GitHub only starts
workflows from a repo's own `.github/workflows/`.

| Folder | Stack | What it shows |
|---|---|---|
| `zedu-be` | Go | PR rules, team review, checks and scans |
| `zedu-fe` | Next.js, pnpm | The same, plus one build that also makes a preview image, deployed to Coolify |
| `zedu-mobile` | React Native | The same as `zedu-be`, plus builds in the contributor's fork, `/test android`, and upstream sync and batch |
| `zedu-desktop` | Flutter | The same as `zedu-mobile`, with `/test desktop` |

## Connect a repo

1. Copy the folder closest to your stack into your repo. Keep the file names: workflows look each other up by name.
2. Replace the `zedu-hng/<repo>` checks in the `if:` lines and the `uses:` owner if you forked zedu-ci. The scripts here
   also read `teams.yml` and `preview/` from `zedu-hng/zedu-ci`, so a fork must change those too.
3. Pin every `uses:` line to one zedu-ci commit. The examples keep the commits they last ran with.
4. Add the settings below. Set `IS_BOOTCAMP` last: most callers do nothing without it.

The checks also run scripts and configs that belonged to the app repos (the PR review bot, the malware heuristics and their
configs). Those are not included. Read `pr-checks-*.yml` for the paths each check expects.

## Settings

Names only. Values never belong in this repo.

| Kind | Name | Used by |
|---|---|---|
| Variable | `IS_BOOTCAMP` | All repos: `true` turns the callers on |
| Variable | `UPSTREAM_REPO`, `UPSTREAM_BRANCH` | Upstream sync and batch |
| Variable | `COOLIFY_URL`, `COOLIFY_PREVIEW_APP` | zedu-fe previews |
| Variable | `PREVIEW_CAP`, `PREVIEW_TTL_HOURS` | zedu-fe previews, optional (30 and 48) |
| Variable (org) | `ZEDU_CI_BOT_APP_ID` | `update-branch.yml` |
| Secret (org) | `ZEDU_CI_BOT_PRIVATE_KEY` | `update-branch.yml` |
| Secret (org) | `UPSTREAM_TOKEN` | Upstream batch, optional: without it the run only links a prefilled PR |
| Secret | `SYNC_DEPLOY_KEY` | Upstream sync: a write deploy key that can bypass the branch rulesets |
| Secret | `DEVICE_TOKEN` | `/test` sessions (mobile, desktop) |
| Secret | `COOLIFY_TOKEN` | zedu-fe previews |
| Environment | `fork-build-wait` | Fork build re-checks (mobile, desktop): a 3 minute wait timer, so a wait holds no runner |

### Branch rulesets

| | `dev` | `central-staging` |
|---|---|---|
| Merge method | squash | merge commit |
| Approvals | 1, after the last push | 1, after the last push |
| Review threads | resolved | resolved |
| Deletion and force push | blocked | blocked |
| Required checks | mobile, desktop: `Branch name`, `Single author`, `Protected files`, `Fork build` | none |

### Labels

| Label | Meaning |
|---|---|
| `config-change-approved` | A reviewer approved a change to protected files |
| `size-override` | A reviewer approved a PR over the size limit |
| `sync`, `hotfix` | Rules waived for a sync or an urgent fix |
| `lead-verified` | A reviewer confirmed the lead's approval outside GitHub |
| `review-org-only` | Never sent upstream |
| `ready-for-review`, `queued`, `claimed`, `escalated-review` | Where a PR is in the reviewer queue |
| `changes-requested` | The latest review requested changes |
| `preview`, `preview-live`, `preview-queued` | zedu-fe previews |
