# Errata: why this fork exists

This fork carries fixes that [riley-gc-packs](https://github.com/rileywhite/riley-gc-packs) needs before upstream [gastownhall/gascity-packs](https://github.com/gastownhall/gascity-packs) merges them. Each fix below names the upstream issue to watch, and the upstream pull request where there is one. Fixes 5 and 6 have no upstream pull request on purpose: the bugs are filed upstream, but only fixed here.

**Goal:** drop each fix as upstream resolves it, then delete the fork.

## What the fork is

| | |
|---|---|
| Branch that riley-gc-packs imports | `fork-fixes` |
| Based on | upstream `main` at `0f07496` (2026-11-13) |
| Fork commits | one per fix, listed below |

Until 2026-12-09 the branch was called `compound-check-asset-paths`, after the first fix. riley-gc-packs 0.15.0 to 0.17.0 still name that branch in their import URLs. They keep working, because gc clones the whole repository and checks out the pinned commit; it does not use the branch name. Those pinned commits must stay reachable from a branch or tag (see "How to remove a fix").

Do not put fork-only fixes on `fix/compound-check-asset-paths`. That branch is the head of upstream PR #676 and must hold only that fix.

## Fixes in this fork

| # | Problem | Fork commit | Upstream issue | Upstream fix | Files |
|---|---|---|---|---|---|
| 1 | Compound check gates point at `.gc/scripts/checks`, which nothing creates, so every gate fails to launch | `b7318e5` | [#675](https://github.com/gastownhall/gascity-packs/issues/675) | [#676](https://github.com/gastownhall/gascity-packs/pull/676) (open) | `compound-engineering/formulas/*`, `compound-engineering/assets/workflows/**`, two `tests/` files |
| 2 | The implementation-review gate uses the Bash 4 expansion `${known,,}`, which fails on macOS Bash 3.2 | `531a4e9` | [#521](https://github.com/gastownhall/gascity-packs/issues/521) | [#445](https://github.com/gastownhall/gascity-packs/pull/445) (open) | `gascity/assets/scripts/checks/implementation-review-approved.sh` |
| 3 | A conditional code-review gate that skips its reviewer cannot close it, so the gate fails and the round loses synthesis and the fix step | `0aef14e` | [#686](https://github.com/gastownhall/gascity-packs/issues/686) | [#689](https://github.com/gastownhall/gascity-packs/pull/689) (open) | `compound-engineering/assets/workflows/compound-code-review/{target}.conditional-review-gate.md`, `compound-engineering/agents/ce-code-review-selector/prompt.template.md` |
| 4 | Code-review rounds after a fix reuse the round-1 context and reviewer selection, so reviewers can assess a stale commit | `4810167` | [#687](https://github.com/gastownhall/gascity-packs/issues/687) | [#690](https://github.com/gastownhall/gascity-packs/pull/690) (open) | `compound-engineering/formulas/compound-code-review.formula.toml`, 22 prompts in `compound-engineering/assets/workflows/compound-code-review/` |
| 5 | The code-review synthesizer is never told that coverage must account for every upstream id, so second-round reports fail validation at the finalize step | `883c300` | [#698](https://github.com/gastownhall/gascity-packs/issues/698) | none (fork only) | `compound-engineering/assets/workflows/compound-code-review/{target}.synthesize-code-review.md` |
| 6 | The implement prompts record the summary path on the step and source anchor, but the artifact check reads only the workflow root | `f781e0a` | [#699](https://github.com/gastownhall/gascity-packs/issues/699) | none (fork only) | `compound-engineering/assets/workflows/compound-work/implement.md`, `compound-engineering/assets/workflows/compound-work-item/implement-item.md` |

### 1. Check gates resolve from the gascity pack's assets

- **Symptom:** in compound-build, compound-code-review and compound-plan-review, every ralph check gate stops with `control_dispatch_error`. A rig that symlinks `.gc/scripts` to the pack cache is quarantined instead, which skips review lanes.
- **Fix:** the 12 check paths use `../assets/scripts/checks/<name>.sh`, which gc resolves to the gascity pack layer. The step prompts and tests match.
- **Remove when:** upstream merges #676, or another fix that closes #675.

### 2. Implementation-review gate works on Bash 3.2

- **Symptom:** on macOS `/bin/bash` (3.2) the check stops with "bad substitution" for every verdict.
- **Fix:** downcase the known verdicts with `tr`, as the candidate side already does. This is PR #445's one-file change, unchanged.
- **Remove when:** upstream merges #445, or another fix that closes #521. [#528](https://github.com/gastownhall/gascity-packs/pull/528) bundles the same fix with unrelated changes. Closed [#667](https://github.com/gastownhall/gascity-packs/pull/667) reports that on Bash 3.2 the gate can exit 0 and approve everything; check that the upstream fix covers that too.

### 3. A skipped conditional reviewer is force-closed

- **Symptom:** when the reviewer manifest skips a conditional lane, the gate's close of the paired reviewer is refused: "cannot close blocked issue ... (use --force to override)". graph.v2 blocks the reviewer on the gate's scope check, which closes only after the gate does. The gate fails, and synthesis and the fix step are skipped for that round.
- **Fix:** the gate closes the paired reviewer with `gc bd close --force` and `gc.outcome=skipped`, then closes itself as before. This is how gc closes scope members that will never run. The reviewer is never routed to a reviewer session, and synthesis still reads the no-op lane artifact.
- **Upstream PR:** [#689](https://github.com/gastownhall/gascity-packs/pull/689) started as this commit. Its reviewed version is stricter: the gate tries a plain close first, adds `--force` only when `bd` refuses because the reviewer is blocked, and fails unless the reviewer then reads back as closed. That plain-close-first order matters for stores with split storage.
- **Remove when:** upstream merges #689, or another fix for #686. If that fix works differently, for example a graph-level skip in gascity, check that skipped lanes still leave a no-op artifact for synthesis. Related gascity work on when a scope check completes: [gascity#9609](https://github.com/gastownhall/gascity/issues/9609) and [PR #9612](https://github.com/gastownhall/gascity/pull/9612).

### 4. Each code-review round prepares its own context

- **Symptom:** `compound-code-review` wrote its review context and chose its conditional reviewers once, before the review loop. After a fix commit, later rounds still read a context naming the old commit, so reviewers could assess different code. A reviewer that the fix made relevant, such as data migration, stayed skipped.
- **Fix:** setup and reviewer selection are now the first two steps of every loop round. Setup pins the worktree's `HEAD` as the round's commit (`Head` in the context, `gc.build.code_review_head` on the workflow root). Each lane reviews that commit and records it (`reviewed_head:` in its artifact, `code_review.reviewed_head` on its bead). Synthesis does not approve unless every selected lane names the pinned commit. The fix step commits its changes. Each later round adds a setup session and a selector session.
- **Known gap:** setup pins the `HEAD` of one implementation worktree. With the `separate` drain policy, each work item gets its own worktree, based on the remote default branch. A build with several work items can therefore have several heads, and one pinned commit covers only one of them. Builds with one work item, the common case, are not affected.
- **Upstream PR:** [#690](https://github.com/gastownhall/gascity-packs/pull/690) started as this commit. Its reviewed version closes the gap: it pins a head for every implementation worktree, lists changed files across all of them, and does not approve a round with uncommitted changes.
- **Remove when:** upstream merges #690, or another fix for #687. If that fix keeps setup outside the loop, for example by having the fix step rewrite the context, check that reviewer selection is also redone each round. Related: [#517](https://github.com/gastownhall/gascity-packs/issues/517) (one commit for review, fixes and publication across the build workflows) and [PR #188](https://github.com/gastownhall/gascity-packs/pull/188) (stop the loop repeating on unchanged code). `gascity`'s `build-basic-review` has the same structure but was left alone: its fix step closes the review itself, so it rarely runs a second round.

### 5. The code-review synthesizer covers every upstream id

- **Symptom:** the finalize step of `compound-code-review` fails its artifact check with "coverage must account for every upstream ID, missing: [...]", usually after a second review round. The report lists ids such as `context`, `reviewer-selection` and `apply-summary-iteration-1` under `trace.upstream` but not in `trace.coverage`. Nothing validates the report before the finalize step.
- **Fix:** the synthesizer prompt states the validator's rule (every id under `trace.upstream[].ids` needs a coverage row), says inputs holding no findings take no `ids`, and has the synthesizer run the validator on the report before closing.
- **Upstream PR:** none. The bug is filed as #698; this fork carries the fix alone.
- **Remove when:** upstream fixes #698. If that fix adds a check to the synthesize step instead of, or as well as, the prompt rule, drop this commit.

### 6. The implement steps record the summary path on the workflow root

- **Symptom:** the `implement` step of `compound-work`, or `implement-item` of `compound-work-item`, fails its `build-artifact-valid.sh` check with "no artifact path recorded on workflow root". The prompts said to record the summary path on the step and the source anchor; the check reads it only on the workflow root.
- **Fix:** both prompts also record the summary's absolute path on the workflow root (`gc.root_bead_id` on the step) as `gc.implementation.summary_path`, as the base `do-work` prompts already do.
- **Upstream PR:** none. The bug is filed as #699; this fork carries the fix alone. `gstack` and `superpowers` may have the same gap; riley-gc-packs does not use them, so they are left alone.
- **Remove when:** upstream fixes #699, or changes the check to read the step as well.

## Workaround kept outside this fork

| Problem | Upstream issue | Where the workaround lives |
|---|---|---|
| Compound plan-review setup never writes the `<review-context>` block, so the coherence, feasibility and scope reviewers get no `Document type:` or `Origin:` | [#685](https://github.com/gastownhall/gascity-packs/issues/685) | riley-gc-packs 0.15.0+: the `ce-plan-review-context` fragment in the compound-engineering pack |

This one needs no fork change: an appended prompt fragment covers it. #685 was closed on 2026-12-08, but no upstream change has landed. The riley-gc-packs compound-engineering README says how to remove the workaround.

## How to remove a fix

1. Confirm the upstream fix is on upstream `main`.
2. Tag the current head before rewriting the branch, for example `git tag pinned/<short sha> && git push origin pinned/<short sha>`. Released riley-gc-packs versions pin that commit, and the tag keeps it fetchable.
3. Rebase `fork-fixes` onto the new upstream `main`, dropping the fork commit for that fix. Run the fix's tests.
4. Delete the fix's row and section here.
5. Push the branch, then move all three riley-gc-packs pins to the new sha together: `gc` and `roles` in the gc pack, `compound-engineering` in the compound-engineering pack.

## How to retire the fork

When the "Fixes in this fork" table is empty:

1. Point the three riley-gc-packs imports back at `https://github.com/gastownhall/gascity-packs`, pinned to an upstream sha.
2. Remove the fork notes from the riley-gc-packs READMEs and `pack.toml` comments.
3. Release riley-gc-packs, then delete this branch or the fork.
