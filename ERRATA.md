# Errata: why this fork exists

This fork carries fixes that [riley-gc-packs](https://github.com/rileywhite/riley-gc-packs) needs before upstream [gastownhall/gascity-packs](https://github.com/gastownhall/gascity-packs) merges them. Each fix below names the upstream issue and pull request to watch.

**Goal:** drop each fix as upstream resolves it, then delete the fork.

## What the fork is

| | |
|---|---|
| Branch that riley-gc-packs imports | `compound-check-asset-paths` |
| Based on | upstream `main` at `0f07496` (2026-11-13) |
| Fork commits | one per fix, listed below |

The branch name comes from the first fix. It stays the same as fixes are added, because the riley-gc-packs import URLs name it.

Do not put fork-only fixes on `fix/compound-check-asset-paths`. That branch is the head of upstream PR #676 and must hold only that fix.

## Fixes in this fork

| # | Problem | Fork commit | Upstream issue | Upstream fix | Files |
|---|---|---|---|---|---|
| 1 | Compound check gates point at `.gc/scripts/checks`, which nothing creates, so every gate fails to launch | `b7318e5` | [#675](https://github.com/gastownhall/gascity-packs/issues/675) | [#676](https://github.com/gastownhall/gascity-packs/pull/676) (open) | `compound-engineering/formulas/*`, `compound-engineering/assets/workflows/**`, two `tests/` files |
| 2 | The implementation-review gate uses the Bash 4 expansion `${known,,}`, which fails on macOS Bash 3.2 | `531a4e9` | [#521](https://github.com/gastownhall/gascity-packs/issues/521) | [#445](https://github.com/gastownhall/gascity-packs/pull/445) (open) | `gascity/assets/scripts/checks/implementation-review-approved.sh` |
| 3 | A conditional code-review gate that skips its reviewer cannot close it, so the gate fails and the round loses synthesis and the fix step | `0aef14e` | [#686](https://github.com/gastownhall/gascity-packs/issues/686) | none yet | `compound-engineering/assets/workflows/compound-code-review/{target}.conditional-review-gate.md`, `compound-engineering/agents/ce-code-review-selector/prompt.template.md` |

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
- **Remove when:** upstream merges a fix for #686. If that fix works differently, for example a graph-level skip in gascity, check that skipped lanes still leave a no-op artifact for synthesis. Related gascity work on when a scope check completes: [gascity#9609](https://github.com/gastownhall/gascity/issues/9609) and [PR #9612](https://github.com/gastownhall/gascity/pull/9612).

## Workaround kept outside this fork

| Problem | Upstream issue | Where the workaround lives |
|---|---|---|
| Compound plan-review setup never writes the `<review-context>` block, so the coherence, feasibility and scope reviewers get no `Document type:` or `Origin:` | [#685](https://github.com/gastownhall/gascity-packs/issues/685) | riley-gc-packs 0.15.0+: the `ce-plan-review-context` fragment in the compound-engineering pack |

This one needs no fork change: an appended prompt fragment covers it. #685 was closed on 2026-12-08, but no upstream change has landed. The riley-gc-packs compound-engineering README says how to remove the workaround.

## How to remove a fix

1. Confirm the upstream fix is on upstream `main`.
2. Rebase `compound-check-asset-paths` onto the new upstream `main`, dropping the fork commit for that fix. Run the fix's tests.
3. Delete the fix's row and section here.
4. Push the branch, then move all three riley-gc-packs pins to the new sha together: `gc` and `roles` in the gc pack, `compound-engineering` in the compound-engineering pack.

## How to retire the fork

When the "Fixes in this fork" table is empty:

1. Point the three riley-gc-packs imports back at `https://github.com/gastownhall/gascity-packs`, pinned to an upstream sha.
2. Remove the fork notes from the riley-gc-packs READMEs and `pack.toml` comments.
3. Release riley-gc-packs, then delete this branch or the fork.
