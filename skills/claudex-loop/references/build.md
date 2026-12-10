# Build and final inspection

Resolve the shared runner from the installed claudex-loop skill. Keep the spec and run artifacts available to both providers. Preserve user-selected toolchains and carry exact acceptance criteria and proof commands into the build.

Read [the role contract](roles.md) for agent capabilities and provider-specific settings. `claudex-review kind=code` uses the verification/inspection section below without starting a build. Preserve independent `reviewer`, `builder` and `inspector` selections through handoffs; examples below show defaults. Settle [the launch budget](budget.md) before delegated builds or inspections.

## Preparation

Capture the pre-build commit before changing code. For a new project, establish an initial Git baseline with the user's authorization; never claim a full Git diff without one. A host build may preserve and account for existing changes, but a delegated build requires an isolated clean checkout. Use a worktree for unrelated or live changes instead of stashing another session's work. Do not create commits merely to satisfy the gate without authorization.

The runner requires a clean checkout for delegated builds. Plan/log files written by the loop can themselves make it dirty: keep those artifacts outside the build checkout, or include them in an authorized baseline. When moving to a worktree, re-review the copied plan in that worktree before using its approval there; approval is bound to the repository path. Resolve source paths against the build worktree so the builder cannot accidentally target the original checkout. A worktree is isolation for diffs, not an operating-system sandbox.

## Delegated build

```text
python RUNNER build --host claude --builder codex --repo PROJECT --plan PLAN_PATH --approval APPROVED_RESULT --proof "python -m unittest discover"
python RUNNER build --host codex --builder claude --repo PROJECT --plan PLAN_PATH --approval APPROVED_RESULT --proof "npm test"
python RUNNER build --host deepseek --builder claude --repo PROJECT --plan PLAN_PATH --approval APPROVED_RESULT --proof "npm test"
```

A DeepSeek host implements directly in its `dsh` session instead of using the runner's `build` mode. The runner has no `dsh` build adapter: `build --builder deepseek` is refused. Implement in the host session, then pass `--builder deepseek` to the fresh inspection so the inspector differs from the author. Delegating from a DeepSeek host to `--builder claude|codex` uses the same runner path as the examples above.

Codex builds with `workspace-write` and noninteractive approvals, not a global sandbox bypass; apps, plugins and the notify hook are disabled because they act outside that sandbox. Claude builds keep normal configured permissions and `acceptEdits`, but user hooks are off and no MCP servers are loaded, since both act outside the checkout; commands still requiring approval are denied in headless mode. Confirm any required proof-command permissions using the provider's supported configuration before launch. Never respond to a denial by silently turning on permission bypass. If the external builder cannot perform required work, report it or have the already-authorized host perform that portion and log authorship.

For an explicitly requested standalone work order without plan review, replace `--approval` with `--unreviewed-spec`; record the missing review. This does not waive independent inspection of the final code.

Use `--resume PREVIOUS_BUILD_RESULT --feedback FIX_LIST` for fixes. The clean-checkout gate only applies to the first build; resumed fixes must remain against the same recorded baseline, and the host must ensure intervening changes belong to this build. The build result's `base` identifies the initial commit. Do not trust a builder's success report or proof output as independent verification.

## Verify and inspect

Read all changes relative to the pre-build commit, including staged changes, deletions, binary assets and untracked files. For changed tests, check that assertions express the acceptance criteria or valid regressions rather than merely confirming whatever the implementation happens to do. Existing necessary regression tests need not correspond to a new spec sentence. Run the agreed proof commands yourself, and add relevant manual/visual verification when the deliverable calls for it.

```text
python RUNNER inspect --host claude --builder codex --repo PROJECT --plan PLAN_PATH --base BASE_COMMIT
python RUNNER inspect --host codex --builder claude --repo PROJECT --plan PLAN_PATH --base BASE_COMMIT
python RUNNER inspect --host deepseek --builder deepseek --inspector claude --repo PROJECT --plan PLAN_PATH --base BASE_COMMIT
python RUNNER inspect --host deepseek --builder deepseek --inspector agy --repo PROJECT --plan PLAN_PATH --base BASE_COMMIT
python RUNNER inspect --host codex --reviewer deepseek --builder codex --inspector claude --repo PROJECT --plan PLAN_PATH --base BASE_COMMIT
```

Use `--inspector` to select the code reviewer independently of the plan reviewer. A DeepSeek host has no delegated `dsh` builder; it implements directly and then records `--builder deepseek` for inspection, so Claude, Codex or Antigravity supplies the independent review. Keep all explicit role flags on fallback launches; `--provider BUILDER` changes only the executing provider. DeepSeek and Antigravity inspection require repository-specific opt-in and have no same-provider fallback. Antigravity receives the repository text snapshot, manifest and diff through stdin using its offline review profile; it does not open files or execute proofs.

If the selected other-provider inspector fails with `fallback_eligible=true`, immediately run a fresh same-provider inspection, unless `fallback=off` was selected:

```text
python RUNNER inspect --host codex --builder codex --provider codex --repo PROJECT --plan PLAN_PATH --base BASE_COMMIT --fallback-from FAILED_CLAUDE_RESULT --round N --feedback CARRY_FORWARD
python RUNNER inspect --host claude --builder claude --provider claude --repo PROJECT --plan PLAN_PATH --base BASE_COMMIT --fallback-from FAILED_CODEX_RESULT --round N --feedback CARRY_FORWARD
```

The fallback result is `degraded_same_provider`. It is useful adversarial review from a clean context, but it is not cross-provider validation. The failed primary result must describe the same base commit and code snapshot; after any code change, try the primary inspector again before falling back. Preserve both attempt records and surface the primary failure and reduced assurance in the final report. A DeepSeek builder has no automatic same-provider fallback: if the selected inspector is unavailable, select another explicit non-host inspector and record the switch. A DeepSeek planner can still launch a builder-provider fallback when the builder is Claude or Codex.

The runner supplies the tracked diff plus a manifest of all changed and untracked files. The reviewer must read added files, either through file tools or the supplied Antigravity repository snapshot. It fingerprints the inspected state and refuses approval if code changes during inspection. Ignored files are not enumerated by Git: inspect any ignored build deliverables separately. Changed submodules require an explicit inspection path rather than a silently incomplete diff.

Log findings, coverage, limitations, assurance and host dispositions. When a disposition changes what the build must do, edit the plan in the same fix round: change or mark every passage that states the superseded behaviour (an addendum alone leaves them standing) and log the new plan SHA256, so the next inspection judges the build against the revised contract. Fix accepted findings, rerun affected proof checks, then inspect again with a fresh session; prefer the other provider and repeat the validated fallback only if it remains unavailable. An inspection applies to the recorded snapshot only. Later edits invalidate it. If the host takes over, choose the inspector opposite the new builder. For mixed authorship, log the split and have each provider review the other's changes; disclose remaining gaps if the round budget is exhausted.

Inspection follows the [gatekeeper and coach](review.md#gatekeeper-and-coach) rules: pass `--round N`, carry `UNRESOLVED BLOCKERS`, `RESOLVED` and `ACCEPTED RISKS` in `--feedback` (every inspection is fresh, so the carry-forward is the only memory), log `strengths`, `forward` and `give_up_check` verbatim with a disposition per item under the same recipient-scoped logging rule (restricted material stays in a private artifact outside the checkout), and try the cheapest rescue route before reporting a direction as failed.

`MAX_INSPECTION_ROUNDS` defaults to 5; only the user raises it. Stop and report to the user when that budget or the fix budget is reached, or when an inspection leaves only low findings; do not reinspect until APPROVED. Report unresolved findings rather than claiming approval. An explicit `inspect=off` remains a logged opt-out. The final human-facing result includes proof, inspected snapshot, deviations, residual findings and any unreviewed edits. Commits, pushes and releases follow the user's existing authorization.
