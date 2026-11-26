# Review log: AGE-181 inspection sessions

- **Plan:** `docs/exec-plans/active/2026-11-26-age-181-claudex-inspection-session.md`
- **Roles:** the implementation run planned and implemented directly in the claudex-loop
  worktree. A later Claude code inspection was run with the installed runner:
  `--host deepseek --builder deepseek --inspector claude`.
- **History:** the previous AGE-181 run was in an agentic-os worktree and stopped because
  the ticket's `## Where` named the installed plugin and said "Not this repository". The
  user then moved the ticket to claudex-loop; the fix now belongs in
  `skills/claudex-loop/scripts/runner.py`.
- **Authorization:** the human asked to continue and revise after moving the ticket, then
  asked for a Claude review and authorized fixing what it found. That covers the runner
  change, its tests, the plan move and the local commit. It does not cover a push or a
  publication.

## Rounds

### Round 1 — implementation run — verified, then reopened

- Read the current runner and confirmed the dsh adapter's stock profile persists under
  `dshHomePath('sessions')`; the session store still holds 25 headless runs for agentic-os.
- Chose the artifact redirect for dsh instead of a delete or trash path, and fresh-only
  ephemeral flags for Claude and Codex inspection. Review keeps its session because the
  next round resumes it.
- Implemented the three changes in `skills/claudex-loop/scripts/runner.py`.
- Contract coverage: `python3 -m unittest discover -s tests -v` ran 143 tests, OK (1
  skipped). `python3 scripts/validate.py` passed.
- First live probe on dsh 0.2.1-rc.2 with a temporary `DSH_HOME` checked only
  `$DSH_HOME/sessions`. It failed before a model turn, so it did not exercise end-of-run
  writers. Round 2 found the missing storage store.

### Round 2 — Claude inspection (fresh) — REVISE

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-u8ocjb6e/result.json`;
  base `e0fd16b`; plan sha `2fb6de73…`; 91.3 s; about $0.85; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `d707e23c-bc58-4549-8002-070a94f7dfb2`.
- **Findings and dispositions (all ACCEPTED):**
  - **AGE181-R1 (high):** redirecting only `session-persistence-jsonl` leaves dsh's
    projection cache under `~/.dsh/storages/session_projcache/sessions/`; 248 records
    versus 222 session directories. Fix: redirect `storage-json` into the run artifacts
    too and verify the whole `$DSH_HOME`.
  - **AGE181-R2 (medium):** Codex `--ephemeral` removes the rollout that supplies
    `effective_model`, `effective_effort` and `effective_sandbox`. Fix: record
    `effective_settings_unavailable: "ephemeral"` when no `effective_*` field is read and
    document the trade-off.
  - **AGE181-R3 (low):** the VALIDATION probe claim covers more than the keyless failure
    exercised. Fix: narrow the claim and rerun the probe with a full `$DSH_HOME`
    before/after check.
  - **AGE181-R4 (low):** `runtime.md` overstates which artifacts every failure leaves. Fix:
    say `result.json` is always kept and name the stages that produce the rest.

### Round 3 — fixes applied

- **R1:** `dsh_patch` now also redirects `storage-json` to `RUN_DIR/dsh-storages`. The
  projection cache writes through that backend, so its per-session records stay in the
  artifacts with the transcript.
- **R2:** a Codex inspection with no `effective_*` field now records
  `effective_settings_unavailable: "ephemeral"`; a rollout that is present still supplies
  the settings. `runtime.md` states the trade-off.
- **R3:** `VALIDATION.md` now says the probe covers the pre-model failure path, not a
  completed model turn. The probe was rerun with both stores patched: it wrote session
  directories under `RUN_DIR/dsh-sessions` and two projection records under
  `RUN_DIR/dsh-storages/session_projcache/sessions/`; a before/after listing of the
  temporary `$DSH_HOME` showed no new files and no `sessions`/`storages` directory.
- **R4:** `runtime.md` now says `result.json` is always written, `prompt.txt` is written
  before launch, and the remaining artifacts exist once their stages are reached.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 145 tests, OK (1
  skipped); `python3 scripts/validate.py` passed. The probe directory was removed.
- **Next:** commit this snapshot and run a fresh Claude inspection against `e0fd16b`.


