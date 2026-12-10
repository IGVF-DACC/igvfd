# Plan: Enable GitHub merge queue on `igvfd` `dev`

## Context
`dev` currently requires (a) passing status checks, (b) branches up to date before merging (strict), and (c) linear history. Because of (b), every time one PR lands, every other open PR must "Update branch" and re-run the full CircleCI suite (igvfd-pytest is the slow one) before it can merge. A merge queue gives the same guarantee — each change is tested against the latest `dev` plus everything ahead of it in the queue — without authors doing that by hand. The goal is to enable "Require merge queue" on `dev` without breaking required checks, deploys, or the linear history.

## What I found in this repo / CI

- **CircleCI** (`.circleci/config.yml`): one workflow `igvf-tests` (lint → cdk-mypy, cdk-pytest, cdk-lambda-runtime-pytest, igvfd-pytest, igvfd-check-opensearch-mappings). It has **no branch filters**, so once CircleCI builds a `gh-readonly-queue/dev/...` push, the whole suite runs. You don't need to change the config to get coverage.
- **Integration type**: statuses on `dev` HEAD (27bdcb0a) are commit statuses named `ci/circleci: <job>`. That is the **OAuth / legacy GitHub integration**, not the CircleCI GitHub App. This matters because:
  - The "Pushes to merge queues" trigger preset exists only for GitHub App pipelines.
  - On OAuth projects, the deciding factor is the project's **"Only build pull requests"** advanced setting. If it's ON, pushes to non-default branches (including `gh-readonly-queue/*`) are not built, the required checks never report, and every queue entry times out. This is the known failure mode in [community discussion #38199](https://github.com/orgs/community/discussions/38199). **Decision: "Only build pull requests" stays OFF for igvfd and won't be turned on**, so this failure mode doesn't apply. The `merge-queue-test` demo (S2) confirmed that with it OFF, queue branches build and report all `ci/circleci: <job>` statuses with no config change.
- **Other status reporters** on `dev` commits:
  - `AWS CodeBuild us-west-2 (ContinuousIntegrationigvfdC-…)`: defined in `cdk/infrastructure/constructs/ci.py` (`Source.git_hub(webhook=True)`, no filter groups, so it fires on every push, queue branches included).
  - `coverage/coveralls` and `coverage/coveralls (push)`. `coverage/coveralls` is currently **failure** on dev HEAD.
- **Deploys**: the dev CodePipeline (`cdk/infrastructure/constructs/pipeline.py`) uses a CodeStar connection on branch `dev`. Queue merges are ordinary pushes to `dev`, so deploys keep working, though one deploy may now carry several PRs when they merge as a group. Demo pipelines are deployed by hand (`-c branch=…`), and queue branch names exceed the 44-char limit in `cdk/infrastructure/build.py` anyway, so queue branches can't trigger an accidental demo deploy.
- The squash-style history (`<ticket> (#NNNN)`) suggests squash merges are in use today.

## Consequences of "Require branches to be up to date before merging" (strict)

1. **It's redundant once the queue is required.** GitHub describes the queue as giving "the same benefits as" strict, without requiring authors to update their branch. The queue builds a temporary `gh-readonly-queue/dev/pr-<N>-<sha>` commit = latest `dev` + PRs ahead + this PR, and runs required checks on that.
2. **If left ON, it can undo the point of the queue.** GitHub's docs don't say whether strict is still enforced when a PR enters the queue. If it is, authors still have to "Update branch" (with linear history that's rebase or squash, never a merge commit) and wait for a full CI run on the PR before they can queue. The queue then runs CI a second time, so you get double igvfd-pytest runs and no time saved.
3. **Recommendation:** turn strict **OFF** in the same change that turns on "Require merge queue". Keep "Require status checks to pass" ON with the same check list. PRs then need green checks on their own head, even if behind `dev`, to be queued, and the queue re-validates against current `dev`. Admins who bypass protections could then merge a stale branch directly. That is acceptable, but note it.
4. **Semantic conflicts are still caught.** For example, two PRs that each pass alone but together break mappings (`igvfd-check-opensearch-mappings`) or tests. The queue's combined build fails, the PR is ejected, and the PRs behind it are rebuilt. **Textual conflicts** (e.g. both PRs regenerating mapping JSON) can't be merged by the queue: the later PR is removed and must be rebased as today. The custom mapping merge driver in README.md still helps there.
5. **Coupled check names.** The queue requires the *same* required check contexts on the merge-group commit as on the PR. Any required context that doesn't run on push to `gh-readonly-queue/dev/*` blocks every merge. That rules out PR-only checks, and any Coveralls status that only appears on PR events.

## CI run count: today vs. merge queue
Assumptions:
- CircleCI (OAuth) builds every push.
- A full run = the whole `igvf-tests` workflow. CodeBuild adds a parallel run on each push too.
- k PRs become ready together. "Initial" = the green PR run that made each one ready.

| | Today (strict) | Merge queue (strict OFF) |
|---|---|---|
| Per PR before merging | initial + **1 rebase run** for each PR that isn't first (more if another PR wins the race after you rebase) | initial + **1 queue run** (`gh-readonly-queue/...`) |
| k PRs, best case | k + (k−1) | k + k |
| k PRs, racing / eager rebases | up to k + k(k−1)/2 | k + k (fixed) |
| Push-to-`dev` runs | k (one per squash merge) | 1 per **merged group** (k if group size is 1) |
| Cost of a failure | only the failing PR re-runs | the failing PR **plus every PR queued behind it** that was building on it (up to build concurrency) |

Takeaways:
- **No real reduction in total CI runs.** The queue run *replaces* the rebase run, one for one. GitHub's "merge limits" (grouping) **don't combine builds**: each queued PR still gets its own cumulative build. Grouping only cuts the push-to-`dev` runs.
- **What improves:** no rerun when someone else merges first, no human rebase-and-wait loop, and runs happen in parallel (build concurrency) instead of strictly one after another. **What gets worse:** failures and ejections (e.g. mapping case 2) cascade into rebuilding the PRs behind.
- **Optional saving, since each PR is already tested once:** the push-to-`dev` run tests the exact SHA the queue already tested, because squash fast-forwards to the tested commit. You could skip it in CircleCI (e.g. a `when` on `pipeline.git.branch != "dev"`), but that loses the dev README badge and Coveralls baseline. Recommendation: keep it at first. A cheaper middle ground is to skip only igvfd-pytest on dev.

## Merge conflicts in the queue
| When | What happens |
|---|---|
| **PR conflicts with `dev` before queuing** | It can't be queued: "Merge when ready" is blocked until the author rebases. This is the same as today. |
| **PR is behind `dev` but merges cleanly** | It can be queued (with strict OFF). No update is needed, because the queue builds it on current `dev`. |
| **PR conflicts with a PR *ahead of it* in the queue** | GitHub can't build the temporary `gh-readonly-queue` commit, so it **removes the PR** and notes this on the PR timeline. The author has to wait until the PR ahead lands in `dev` (its changes aren't in `dev` until then), rebase, and re-queue. The PRs behind are rebuilt without it. |
| **Clean textual merge, but broken together** (semantic conflict) | The combined build fails CI, so the PR is ejected and the PRs behind it are rebuilt. |

### Opensearch mappings (the main risk)
Background:
- `src/igvfd/mappings/<type>.json` is generated by `scripts/pyramid/generate-opensearch-mappings.sh` (snovault `generate-mappings`).
- Each file starts with a content-derived `"hash"` and an `"index_name": "<type>_<hash8>"` (lines 2–3).
- CI job `igvfd-check-opensearch-mappings` runs `generate-mappings --raise-on-diff` (`scripts/pyramid/diff-opensearch-mappings.sh`). It fails when the committed mappings don't match what the merged code generates.

Cases when two queued PRs (A ahead, B behind) both affect mappings:
1. **Both change the same `<type>.json`.** Both rewrite the `hash`/`index_name` lines with different values, so there is **always a textual conflict**, even when they edit different properties. B is ejected before CI runs. A wrong hash can never be merged silently. B's author waits for A to land, rebases with the local `generated-mappings` driver (README "Enable custom merge driver"), regenerates, pushes, and re-queues.
   - `.gitattributes` (`merge=generated-mappings`) has **no effect on GitHub's server-side merge**. The driver only exists in local git config via `include.path ../.gitconfig`, so the queue gives no automatic resolution.
2. **Disjoint files, but the combination needs a different mapping.** For example, B newly embeds a field from type X in type Y, while A changes that X field. B's `Y.json` was generated without A's change, the merge is textually clean, and the result is stale. `igvfd-check-opensearch-mappings` runs on the `gh-readonly-queue` commit, fails, and B is ejected; the fix is the same as case 1. The PRs behind B are rebuilt without B.
3. **Disjoint files and independent changes.** This merges cleanly and the check passes. Today strict would have forced B to rebase and regenerate anyway, for nothing. This is the case where the queue saves the most.

So stale mappings can't land on `dev`, **as long as `igvfd-check-opensearch-mappings` is a required check** (it's in step 1's list) and it runs on queue branches (step 2). That job is the safety net; without it, case 2 would merge a stale mapping and break indexing on deploy.

How often this happens: over the last 100 commits on `dev`, 31 touched `src/igvfd/mappings/`, and only 4 times did *consecutive* merges touch the same mapping file. Ejections from case 1 should be occasional, and each costs about what a strict-mode rebase costs today.

Optional mitigations:
- Keep max group size small (e.g. 3–5). When a mapping-stale PR fails in a group, only the PRs after it are rebuilt.
- Suggest that authors of large mapping-heavy PRs (new types, embed changes) queue them alone or at quiet times.
- Possible later improvement, out of scope here: a bot or CI step that regenerates mappings automatically. It can't run inside the queue, because queue branches are read-only.
- **Schema `version` bumps and upgrade steps.** Two PRs bumping the same schema usually conflict textually and are ejected. Otherwise tests catch it.
- **Version bump PRs** (`src/igvfd/__init__.py`): queue them only when nothing else touching that file is in flight.

Net effect compared with today: conflict *resolution* is the same manual rebase. The difference is that it's only needed when there's a real conflict, not every time `dev` moves.

## Linear history interaction
The queue does its own merge using the method set in the "Require merge queue" settings. Set it to **Squash** (or Rebase). Never "Merge", which would violate linear history and make the queue fail. Leave "Require linear history" ON. With squash, the commit tested in the queue is the one fast-forwarded onto `dev`, so the tested SHA is the deployed SHA.

## Steps

### 1. Pre-checks (read-only, admin)
- In **GitHub → Settings → Branches → dev rule**, write down the exact required status check list. It **must include `ci/circleci: igvfd-check-opensearch-mappings`**; that check is what keeps stale mappings off `dev`. Confirm the rule pattern is literally `dev`: wildcard patterns can't use a merge queue. If `dev` is covered by a ruleset rather than classic protection, use a **repo-level** ruleset.
- In **CircleCI → Project Settings → Advanced**, confirm **"Only build pull requests"** is **OFF** (it stays OFF; see step 2).
- Note the typical igvfd-pytest wall-clock time from CircleCI Insights. It sets the queue timeout.

### 2. Make CircleCI build queue branches
- Nothing to do. "Only build pull requests" is OFF and stays OFF, so every branch push builds, `gh-readonly-queue/*` included. No branch override (`advanced.pr_only_branch_overrides`) or CircleCI support request is needed.
- Optional `.circleci/config.yml` change: none required. Possible follow-up: skip `coveralls/upload` on `gh-readonly-queue/*` via `pipeline.git.branch`, to avoid noise from queue branches in Coveralls.

### 3. Decide what to do with other status reporters
- **CodeBuild CI** (`cdk/infrastructure/stacks/ci.py`): it already runs on queue pushes. If it is a required check, no change. If it isn't, consider filtering it out of queue branches, or retiring it: it duplicates igvfd-pytest and doubles cost per queue entry.
- **Coveralls**: should **not** be a required check, since it's already red on dev and is event-dependent. If it is required, remove it from the required list before enabling the queue.

### 4. Change the `dev` protection (one sitting, admin)
- ✅ Require a pull request before merging (unchanged).
- ✅ Require status checks to pass, with the same contexts (CircleCI jobs, plus CodeBuild if required).
- ⛔ **Uncheck** "Require branches to be up to date before merging".
- ✅ Require linear history (unchanged).
- ✅ **Require merge queue**, with these settings:
  - Merge method: **Squash**.
  - Build concurrency: start at 2–3. Each entry runs the full suite, including 3 `machine` jobs. Raise it if the queue backs up.
  - Group size: min 1, max 5. Wait time before merging with fewer than the minimum: 5 min.
  - "Only merge non-failing pull requests": **ON** (safer, since flaky tests then eject a PR rather than slip through).
  - Status check timeout: about 1.5× the longest CI wall-clock time, for example 60–90 min.
- Repo setting: keep "Automatically delete head branches" as is. GitHub deletes the queue branches itself.

### 5. Tell the team
- Use **"Merge when ready"** (or `gh pr merge`, which queues the PR or sets auto-merge) instead of "Squash and merge".
- No more "Update branch" before merging, unless there is a textual conflict.
- A PR ejected from the queue shows why on its timeline. Fix it and re-queue.
- Update `docs/staging_deploy.md` if it says to merge the version-bump PR directly. The `dev → main` ff-only flow is unaffected, because `main` doesn't get a queue.

## Verification
1. Open a trivial PR (e.g. whitespace in a doc), let its checks pass, then click "Merge when ready".
2. Confirm a `gh-readonly-queue/dev/pr-…` pipeline appears in CircleCI, and that each `ci/circleci: <job>` status (plus CodeBuild if required) reports on the merge-group SHA. In GitHub's queue view (`/IGVF-DACC/igvfd/queue/dev`), confirm the entry merges.
3. Confirm `dev` advanced with a single squash commit (linear), the queue branch was deleted, and the dev CodePipeline started.
4. Queue two small PRs back-to-back to confirm grouping and concurrency behave as configured.
5. **Rollback:** uncheck "Require merge queue" and re-check "Require branches to be up to date". No code changes need reverting.

## Sources
- [GitHub: Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)
- [GitHub: About protected branches](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/about-protected-branches)
- [CircleCI: GitHub trigger event options](https://circleci.com/docs/guides/orchestrate/github-trigger-event-options/)
- [GitHub community #38199: CircleCI stuck pending with merge queue](https://github.com/orgs/community/discussions/38199)
