# zedu-ci

Shared review-org workflows for `zedu-hng/zedu-fe`, `zedu-hng/zedu-mobile`, `zedu-hng/zedu-desktop` and `zedu-hng/zedu-be`.
Each repo keeps short caller workflows that set the triggers and permissions, then call the files here.

Nothing here touches `zeduchat` except `upstream-batch.yml` and `upstream-sync.yml`. The batch opens a PR
there with ticket commits only, and leaves out `.github/` in every repo, so the callers never ship upstream.

## Why this repo is public

It holds the CI tooling from the HNG Zedu bootcamp and no Zedu application code. It stays public so the workflows can
be read and reused. The app repos it served have been removed from this org. Their caller workflows, and the settings
they needed, are in [`examples/`](examples/README.md).

## How it fits together

- **Code is pinned.** Callers use `zedu-hng/zedu-ci/.github/workflows/<file>.yml@<commit sha>`, so a
  change here reaches a repo only when that repo bumps the SHA (in a PR, reviewed like any change).
- **Data is live.** `teams.yml` is read from this repo's `main` when a workflow runs, so registering a
  team or changing a lead is one PR here, for all three repos, with no caller bumps.
- **Callers own triggers, concurrency and permissions.** A called workflow can't widen the caller's
  token, so each caller job grants what the called workflow lists under "Caller permissions".
  Concurrency groups live in the callers only: the same group in both would deadlock.
- **Caller file names are fixed.** Workflows dispatch each other and look up runs by file name
  (`lead-approval.yml`, `fork-build.yml`, `pr-checks.yml`, `reviewer-notify.yml`), and by workflow
  name (`Lead approval`, `Lead approval review`, `Fork build`, `PR checks`, `PR scans`).
- **`IS_BOOTCAMP` is checked in the callers**, so a repo without it (a contributor fork) never
  starts these jobs.

## Workflows

| File | What it does | Caller trigger |
|---|---|---|
| `pr-rules.yml` | Branch name, Single author, Protected files, Size, PR title (type and ticket matching the branch, bot commits ignored), PR template, each as a commit status. Inputs `enforce_single_author`, `enforce_branch_name` and `enforce_size` (default true) switch a rule off without removing it: it still posts its status as success ("Not enforced"), so a required check keeps reporting. `enforce_branch_name` off also stops the title being compared to the branch | `pull_request_target` |
| `team-routing.yml` | Requests review from the fork's team leads | `pull_request_target` |
| `lead-approval.yml` | `Lead approved` status, plus a sweep for PRs not green yet | `pull_request_target`, `workflow_dispatch`, `schedule` |
| `lead-approval-relay.yml` | Re-checks Lead approved right after a review | `workflow_run` on `Lead approval review` |
| `review-feedback.yml` | Sets/clears the `changes-requested` label and mentions the author and leads when a review requests changes | `workflow_run` on `Lead approval review` |
| `review-rerequest.yml` | Re-requests the lead after a push on a changes-requested PR | `pull_request_target` (synchronize) |
| `reviewer-notify.yml` | Ready-for-review queue, `cap` unclaimed PRs per team (input, default 5; the rest are queued). Input `build_context` (default `Fork build`; FE passes `Build`) names the status the queue waits for. Input `tester_gate` (`off` default, `shadow`, `on`) reads the `ZeduTester` status: `on` queues only a PR the tester passed, `shadow` writes what `on` would do to the run summary. A red `No merge conflicts` also keeps a PR out | `pull_request_target`, `workflow_run`, `schedule`, `workflow_dispatch` |
| `reviewer-claim.yml` | `/claim`, `/release` (the `claimed` label), 24h escalation and release | `issue_comment`, `schedule`, `workflow_dispatch` |
| `pr-assign.yml` | Assigns a contributor PR to its author | `pull_request_target` |
| `fork-gate.yml` | Closes a PR opened from a personal-account fork | `pull_request_target` (opened, reopened) |
| `pr-conflicts.yml` | `No merge conflicts (<base>)` status on every open PR: red when it conflicts with its base. The base is in the context so two PRs with the same head SHA stay separate. A push to a base branch re-checks every open PR on it; a 1h sweep covers answers GitHub had not computed. Input `enforce_conflict_check` (default true) posts success ("Not enforced") when off. Not a required check; the reviewer queue skips a red PR | `pull_request_target`, `push`, `schedule` (1h), `workflow_dispatch` |
| `pr-nudges.yml` | Nudges unresolved review threads and merge conflicts (4h per PR) | `schedule` (2h), `workflow_dispatch` |
| `update-branch.yml` | Updates behind PR branches; nudges the author and leads if it can't | `schedule` (hourly), `workflow_dispatch` |
| `pr-review-comment.yml` | Posts PR checks / PR scans results as statuses, plus the review bot comment | `workflow_run` on `PR checks`, `PR scans` |
| `pr-review-recheck.yml` | Re-runs checks that failed only on PR review after a rule fix lands | `push` to dev and central-staging |
| `coderabbit-review.yml` | Posts `@coderabbitai review` for each PR head SHA, so public repos under 10 stars get a review without a manual trigger | `pull_request_target`, `workflow_dispatch` |

`lead-approval-review.yml` stays a plain workflow in each repo: it only exists to fire the relay.

### Checks and builds

| File | What it does | Caller trigger |
|---|---|---|
| `pr-checks-node.yml` | One job: file policy, Gitleaks, malware heuristics, commit messages, audit, Prettier, ESLint, TypeScript, Jest, PR review, optional build and FE preview image (zedu-mobile, zedu-fe) | `pull_request` |
| `pr-checks-flutter.yml` | One job: forbidden patterns, Lazarus scanner, analyze, format, tests, Trivy (zedu-desktop) | `pull_request` |
| `device-session.yml` | A reviewer's `/test <platform>` comment starts, extends or stops a device session on the PR's own build (see `devices/README.md`) | `issue_comment` |
| `pr-checks-go.yml` | One job: file policy, Gitleaks, malware heuristics, commit messages, dependency audit, format, go vet, build, tests, PR review (zedu-be) | `pull_request` |
| `pr-scans.yml` | Semgrep (optional), ClamAV and the obfuscation scan, with per-repo rule packs, paths and excludes | `pull_request` |
| `obfuscation-sweep.yml` | Weekly full-tree run of the obfuscation scan on a repo's default branch | `schedule`, `workflow_dispatch` (caller) |
| `fork-build.yml` | Relays the fork's PR build as `Fork build`, posts `Backend dependency`, comments the artifacts | `pull_request_target`, `issue_comment`, `workflow_dispatch`, `schedule` |
| `pr-build-react-native.yml` | Fork side: Android APK and iOS simulator build (zedu-mobile) | `push`, `workflow_dispatch` in the fork |
| `pr-build-flutter.yml` | Fork side: macOS, Windows and Linux builds (zedu-desktop) | `push`, `workflow_dispatch` in the fork |
| `build-gate.yml` | Nested in both PR builds: open-PR check, backend and `.env` | called by the two files above |
| `upstream-batch.yml` | Builds the batch of ticket commits zeduchat doesn't have, opens the PR there with the merged PR's own title and body, marks older open batch PRs superseded (link only without `UPSTREAM_TOKEN`) | `push` to `dev`, `workflow_dispatch` (mobile, desktop) |
| `upstream-sync.yml` | Daily merge `zeduchat:central-staging` into `central-staging`, then into `dev`; a sync PR when a merge conflicts or changes review-org paths | `schedule`, `workflow_dispatch` (mobile, desktop) |

Checks run Zedu's own scripts and configs from the base branch, so a PR can't loosen them. Each
check is posted as its own commit status by `pr-review-comment.yml`.

## Backend for builds

Every fork build talks to the live backend, `api.zedu.chat` (reviewers use test accounts), unless the PR description has
a line `Backend URL: https://api.<team>.groups.zedu.chat` (for a PR that needs backend work that isn't
on dev yet). Then:

- the build uses that backend, and `Backend dependency` stays red until the line is removed;
- the fork's build jobs are named `<target> · <backend host>`, and Fork build fails when that host
  doesn't match the PR description (the line changed after the build), until the fork rebuilds.

`.env` is written from `build/<repo>.env` at the same zedu-ci commit as the workflow, with
`{{backend}}` and `{{client}}` filled in. Public values only: anything in `.env` ships inside the app. Contributor forks
need no `APP_ENV_FILE` or other setup.

## preview/

Live settings for zedu-fe PR previews: `zedu-fe.env` (`PREVIEW_ENABLED` kill switch, domain, default
backend host) and `zedu-fe-orgs` (fork orgs that get a preview without a label). Read from `main` when
a workflow runs, like teams.yml, so a change applies at once with no caller bump. A failed read means
no preview and no deploy. The public build env is `build/zedu-fe.env` (pinned with the workflow).

## teams.yml

One entry per team, keyed by the GitHub org that owns the team's forks (the same org for all three
repos). See the comments in the file. Add a team or change leads with a PR here.

## Shared code

Shared shell code lives in `scripts/`, and every workflow that uses it checks this repo out at its
own commit first (`ref: ${{ job.workflow_sha }}`, `path: .zedu-ci`), so the scripts are pinned with
the workflow and need no second SHA in the callers:

| Script | Used by |
|---|---|
| `lib/status.sh` (`status_set`: write a commit status only when it changes) | rules, lead approval, fork build, review comment |
| `lib/teams.sh` (`team_of`, `team_orgs`; teams.yml read live from `main`) | team routing, lead approval, reviewer notify |
| `lib/backend-url.sh` (`backend_from_body`) | build gate (fork side), fork build relay |
| `lib/docs-only.sh` (`docs_only`: a Markdown-only PR needs no build) | build gate (fork side), fork build relay |
| `lib/open-prs.sh` (`open_prs`, `open_prs_merge_state`, `open_prs_with_review_state`: paginated GraphQL reads of every open PR, small pages, one retry) | lead approval and fork build sweeps, reviewer notify, recheck, update-branch, pr-nudges |
| `upstream-batch.sh`, `upstream-pr.sh` (replay ticket commits onto zeduchat's branch, open the PR) | upstream batch |
| `sync-merge.sh` (merge with a merge commit, or report a conflict) | upstream sync |
| `publish-results.sh` (the results format `pr-review-comment.yml` reads) | PR checks (Node, Flutter), PR scans |
| `obfuscation-scan.sh` (hidden or obfuscated code in the lines a PR adds: whitespace padding, giant lines, `_0x` code, loaders wired into `package.json`, disguised fonts; data in `obfuscation-iocs.txt` and `known-bad-blobs.txt`) | PR scans |

In the checks workflows the checkout comes last, so the scanners never see zedu-ci's files. Whole
jobs are shared as nested reusable workflows (`build-gate.yml`, called as
`./.github/workflows/build-gate.yml`, which also resolves to the same commit).

The steps around `publish-results.sh` (checkout, upload, fail) are still repeated YAML, marked
`# shared:publish-results begin/end`; `scripts/check-shared-blocks.rb` fails Lint when the copies
differ.

## Lint

Every PR runs actionlint (with shellcheck), shellcheck and `scripts/test.sh` on `scripts/`, the
shared-block check, and a parse of the data files. CodeRabbit reviews every PR.
