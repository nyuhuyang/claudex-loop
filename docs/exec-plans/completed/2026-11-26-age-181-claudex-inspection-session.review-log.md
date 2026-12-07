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

### Round 4 — Claude inspection (fresh) — REVISE

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-c0uw9lfb/result.json`;
  base `e0fd16b`; 118.3 s; about $0.91; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `33893c7e-38f1-4aa4-9a30-280f5bc7d40a`.
- **Findings and dispositions (all ACCEPTED):**
  - **AGE181-I1 (medium):** no completed dsh run had exercised the other enabled per-session
    writers; the docs overclaimed "never becomes a row under `~/.dsh`". Fix: enumerate the
    `dshHomePath` entries and run a completed authenticated canary with a temporary
    `DSH_HOME`.
  - **AGE181-I2 (low):** `dsh_check_config` did not verify that the redirect roots survived
    composition. Fix: parse both roots from `--dump-config` and refuse a missing or wrong
    one before launch.
  - **AGE181-I3 (low):** the whole `storage-json` backend is redirected; the other storage
    domains were not listed. Fix: record the top-level domains and confirm the `workspace`
    plugin is not in the headless composition.
  - **AGE181-I4 (low):** the compatibility baseline did not state the minimum CLI versions
    for `--no-session-persistence` / `--ephemeral`. Fix: name the verified versions.

### Round 5 — fixes applied

- **I1:** the enabled `dshHomePath` entries are only `session-persistence-jsonl` and
  `storage-json`; `spill-local` uses the system temp directory, `session-query-sqlite` is
  `:memory:`, `session-checkpoint-policy` flushes the redirected session log,
  `image-offload` keeps no store, `attachment-local` writes only attached image bytes, and
  `workspace` is not mounted. A completed authenticated dsh inspection canary on a
  disposable repo then finished `completed`/APPROVED with 5 tool calls in 22.7 s. It wrote
  one session directory and one projection record under the run artifacts; the only new
  file under the temporary `DSH_HOME` was `.anonymous-user-id`, with no `sessions`,
  `storages`, `attachments` or cache directory.
- **I2:** `dsh_check_config` now parses `session-persistence-jsonl` and `storage-json` roots
  from `--dump-config` and refuses a missing or wrong root; the fake-dsh
  `missing_redirect` case tests the refusal, and `dsh_config_root` is tested for folded and
  quoted YAML values.
- **I3:** the plan records the two storage domains and the headless composition;
  `runtime.md` names the only `dshHomePath` entries.
- **I4:** `runtime.md` names Claude Code 2.1.332 and Codex CLI 0.171.0 as the verified
  inspection-flag versions.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 146 tests, OK (1
  skipped); `python3 scripts/validate.py` passed. The completed canary artifacts are kept
  under `/tmp/age181-live` as temporary evidence.
- **Next:** commit this snapshot and run a fresh Claude inspection against `e0fd16b`.

### Round 6 — Claude inspection (fresh) — APPROVED with three low findings

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-qw2brz2e/result.json`;
  base `e0fd16b`; 123.2 s; about $0.86; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `394980b9-c80f-4e4e-99b9-94012524da78`.
- **Verdict:** APPROVED. The reviewer confirmed both redirects, the root check, the
  fresh-only flags, the Codex marker and that credentials live outside `storage-json`.
- **Findings and dispositions (all ACCEPTED):**
  - **AGE181-V1 (low):** `read_image` could still copy bytes into `~/.dsh/attachments`
    before the audit rejects the call. Fix: redirect `attachment-local` through its
    `dshHome` and verify it in `dsh_check_config`.
  - **AGE181-V2 (low):** the Claude and Codex flags have no live evidence. Fix: mark them
    fake-CLI and local `--help` evidence only in `VALIDATION.md`.
  - **AGE181-V3 (low):** the plan said probe directories were removed while the completed
    canary artifacts were kept. Fix: split the item and record the retained location.

### Round 7 — fixes applied

- **V1:** `dsh_patch` now sets `attachment-local` `dshHome` to `RUN_DIR/dsh-attachments`;
  `dsh_check_config` verifies that value along with the two `root` values, and the fake-dsh
  tests cover the third entry and a missing redirect.
- **V2:** `VALIDATION.md` now says the Claude and Codex inspection flags are fake-CLI and
  local `--help` evidence only.
- **V3:** the plan has separate checkboxes for the removed keyless probe and the retained
  completed-canary artifacts.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 146 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** commit this snapshot and run a fresh Claude inspection against `e0fd16b`.

### Round 8 — Claude inspection (fresh) — REVISE

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-v2pd_i38/result.json`;
  base `e0fd16b`; 110.4 s; about $0.75; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `6c812a1b-5085-4d4f-97f7-90d6cff09fb9`.
- **Findings and dispositions (all ACCEPTED):**
  - **AGE181-X1 (medium):** the live probe and canary predated the `attachment-local`
    redirect, so no live run exercised the current pre-launch check. Fix: rerun the
    dump-config probe and a completed canary with the current patch, and record the
    `dshHome` block.
  - **AGE181-X2 (low):** `runtime.md` said an inspection does not persist a session, but an
    agy inspection keeps its conversation in the dedicated profile. Fix: qualify the
    sentence and the plan Goal.
  - **AGE181-X3 (low):** `dsh_config_value` stripped quotes but did not decode JSON escapes,
    so a non-ASCII `--artifacts` path would fail closed. Fix: decode double-quoted values
    with `json.loads` and test a non-ASCII path.

### Round 9 — fixes applied

- **X1:** the current three-redirect patch's `--dump-config` shows
  `session-persistence-jsonl`, `storage-json` and `attachment-local` blocks. A completed
  canary through the current runner (disposable repo, temporary `DSH_HOME`) finished
  `completed`/APPROVED with 5 tool calls in 17.8 s; it wrote one session directory and one
  projection record under `RUN_DIR`, with no new files and no `sessions`, `storages` or
  `attachments` directory under `DSH_HOME`.
- **X2:** `runtime.md` now limits the no-session-persistence claim to Claude, Codex and
  DeepSeek inspections and says agy keeps its conversation in its dedicated profile; the
  plan Goal names the same scope.
- **X3:** `dsh_config_value` decodes JSON-quoted escapes and single-quoted values; the parser
  test includes a non-ASCII path with backslashes.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 146 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** commit this snapshot and run a fresh Claude inspection against `e0fd16b`.

### Round 10 — Claude inspection (fresh) — APPROVED with two low findings

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-9dwjyidh/result.json`;
  base `e0fd16b`; 98.5 s; about $0.76; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `bfa85dd0-598f-4bd4-a270-0d7e0296c488`.
- **Findings and dispositions (both ACCEPTED):**
  - **AGE181-Y1 (low):** the failure-artifact wording still said `result.json` is written on
    every exit path, but argument-validation errors happen before the run directory exists,
    and a preparation failure can predate `prompt.txt`. Fix: scope the guarantee to after
    the run directory exists and name the interrupt exception.
  - **AGE181-Y2 (low):** the fake `missing_redirect` case only covered a wrong value, not a
    missing config block, so the `value is None` branch was untested. Fix: add a
    `missing_config` case.

### Round 11 — fixes applied

- **Y1:** `runtime.md` and plan Decision 5 now say `result.json` covers caught failures once
  the run directory exists, argument-validation errors only print to stderr, `prompt.txt`
  follows preparation, and an interrupt outside the CLI process can leave `running`.
- **Y2:** the fake-dsh `missing_config` case omits the `attachment-local` config block; the
  profile-composition test asserts the launch is refused with the redirect message.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 146 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** commit this snapshot and run a fresh Claude inspection against `e0fd16b`.

### Round 12 — Claude inspection (fresh) — APPROVED with two low findings

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-_53mxozk/result.json`;
  base `e0fd16b`; 118.2 s; about $0.90; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `798c78da-7df7-4154-b1e8-43b29a14e775`.
- **Findings and dispositions (both ACCEPTED):**
  - **AGE181-Z1 (low):** `runtime.md` said the three redirected entries are the only enabled
    headless entries whose config uses `dshHomePath`, but `attachment-local` uses
    `dshHome`. Fix: describe the entries that actually write per-session data and cite the
    full fresh-`DSH_HOME` before/after check.
  - **AGE181-Z2 (low):** the Round 9 canary reused a `DSH_HOME` that already held
    `.anonymous-user-id`, so "no new file" was not a fresh-home check. Fix: rerun on a fresh
    home and state the non-session file explicitly.

### Round 13 — fixes applied

- **Z1:** `runtime.md` now names the session log, the projection cache through
  `storage-json`, and attachment bytes through `attachment-local`'s `dshHome` as the
  per-session writers; it no longer makes the `dshHomePath` sort claim.
- **Z2:** a completed canary ran the current patch on a **fresh** `DSH_HOME` (disposable
  repo): `completed`/APPROVED, 6 tool calls, 17.2 s, session
  `session-7223c14d-c81c-4ad6-82b1-7ee405bc4861`. It wrote one session directory and one
  projection record under `RUN_DIR`; the only new file under `DSH_HOME` was
  `.anonymous-user-id`, with no `sessions`, `storages`, `attachments` or cache directory.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 146 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** commit this snapshot and run a fresh Claude inspection against `e0fd16b`.

### Round 14 — Claude inspection (fresh) — APPROVED with one low finding

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-vq3fw997/result.json`;
  base `e0fd16b`; 139.8 s; about $1.14; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `97c15c92-8e35-49a9-bae1-02504c614452`.
- **Finding and disposition (ACCEPTED):**
  - **AGE181-W1 (low):** `session-log-deepseek` sends the canonical session log to the
    DeepSeek API with each request, and `DSH_TELEMETRY_MODE=DISABLED` does not stop it.
    Fix: disable the contribution with `enabled: false`, verify the dump-config value before
    launch, and rerun the canary.

### Round 15 — fixes applied

- **W1:** `dsh_patch` adds `- id: session-log-deepseek` with `enabled: false`; the entry
  stays enabled so the allowlist is unchanged. `dsh_check_config` refuses a composition
  where that value is not `false`, and the fake-dsh tests cover a `session_log_enabled`
  refusal and the disabled patch block.
- **Final canary:** the current patch on a **fresh** `DSH_HOME` (disposable repo) finished
  `completed`/APPROVED with 4 tool calls in 11.9 s, session
  `session-c6572d59-b401-4701-af42-a0a79c386a5e`. It wrote one session directory and one
  projection record under `RUN_DIR`; the only new file under `DSH_HOME` was
  `.anonymous-user-id`, with no `sessions`, `storages`, `attachments` or cache directory.
  `dsh-config.txt` shows `session-log-deepseek` with `enabled: false`.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 146 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** commit this snapshot and run a fresh Claude inspection against `e0fd16b`.

### Round 16 — Claude inspection (fresh) — REVISE

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-o2035hb7/result.json`;
  base `e0fd16b`; 132.2 s; about $1.07; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `a45e16f8-a983-4513-821b-c696e8751426`.
- **Findings and dispositions (both ACCEPTED):**
  - **AGE181-INS-1 (medium):** Claude inspection used `--output-format json`, so a timeout
    or interruption killed the run before the single envelope was written; with
    `--no-session-persistence` that lost the transcript. Fix: stream inspection events so
    `stdout.txt` keeps the partial transcript, and parse the final result event.
  - **AGE181-INS-2 (low):** a Codex inspection that found a rollout despite `--ephemeral`
    completed silently. Fix: record `ephemeral_rollout_found: true` and test it.

### Round 17 — fixes applied

- **INS-1:** Claude inspection now runs `--output-format stream-json --verbose`; the
  Claude parser auto-detects a multi-line stream, finds the single `result` event, and keeps
  the existing envelope validation. A fake-CLI timeout test asserts the partial init event
  remains in `stdout.txt`. Review keeps its JSON envelope.
- **INS-2:** a Codex inspection with an `effective_*` setting from a found rollout now
  records `ephemeral_rollout_found: true`; the no-rollout case still records
  `effective_settings_unavailable: "ephemeral"`. Both tests assert the signal.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 147 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** commit this snapshot and run a fresh Claude inspection against `e0fd16b`.

### Round 18 — Claude inspection (fresh) — REVISE

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-tzzra_yy/result.json`;
  base `e0fd16b`; 107.8 s; about $0.96; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `14745cde-9daa-4334-aede-bcda76ee73dd`.
- **Findings and dispositions (both ACCEPTED):**
  - **AGE181-F1 (medium):** `provider_failure_diagnostic` still read Claude stdout as one
    JSON object, so a streamed inspection 429/5xx was not structured and lost
    `fallback_eligible`. Fix: parse streamed result events there too, and test inspection
    mode.
  - **AGE181-F2 (low):** `ephemeral_rollout_found` depended on readable settings, not on the
    rollout file's existence, so an unreadable rollout stayed silent. Fix: detect the file
    separately and test a rollout without `turn_context`.

### Round 19 — fixes applied

- **F1:** the Claude branch of `provider_failure_diagnostic` now tries the single envelope
  first and falls back to per-line events, reading only `result` events; a streamed 429
  remains fallback-eligible while a streamed 400 or result-text spoof does not. The fake
  `claude_429`/`claude_400`/`claude_result_spoof` cases emit an init line plus the result
  when stream-json is requested.
- **F2:** `codex_rollout_path` detects the rollout file independently of
  `codex_effective_settings`; `run()` sets `ephemeral_rollout_found: true` whenever the file
  exists. A rollout with only `session_meta` is tested.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 150 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** commit this snapshot and run a fresh Claude inspection against `e0fd16b`.

### Round 20 — Claude inspection (fresh) — APPROVED with three low findings

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-5f7pxvw7/result.json`;
  base `e0fd16b`; 145.6 s; about $1.09; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `ff2bff52-3c9e-4ca7-9166-9c132f87c0e9`.
- **Findings and dispositions (all ACCEPTED):**
  - **AGE181-R20-1 (low):** plan Decision 3 said the unavailable marker is set when no
    `effective_*` field is read; the code sets it when no rollout file exists. Fix: reword
    the decision and state that a rollout without readable settings still gets the
    `ephemeral_rollout_found` signal.
  - **AGE181-R20-2 (low):** the rollout signal ran only after a successful parse; a failed
    Codex inspection that wrote a rollout stayed silent. Fix: read the thread id from
    `stdout.txt` and mark the rollout on failure too.
  - **AGE181-R20-3 (low):** the compatibility sentence's "or" implied one flag covers both
    providers. Fix: say each inspection needs its provider's own flag.

### Round 21 — fixes applied

- **R20-1:** Decision 3 now says the unavailable marker is for a missing rollout file, and
  a found rollout sets `ephemeral_rollout_found` on success or failure.
- **R20-2:** `codex_stream_session` reads `thread.started` from a captured stream;
  `mark_ephemeral_rollout` runs on both the success and failure paths. A fake `turn_failed`
  run that writes a rollout is tested.
- **R20-3:** `runtime.md` now says a Claude inspection needs `--no-session-persistence` and
  a Codex inspection needs `exec --ephemeral`.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 151 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** commit this snapshot and run a fresh Claude inspection against `e0fd16b`.

### Round 22 — Claude inspection (fresh) — APPROVED with three low findings

- **Result:** `/var/folders/m8/4hrqm2bj12g979q4vvks3_q00000gn/T/claudex-cknwlgzv/result.json`;
  base `e0fd16b`; 107.5 s; about $0.85; observed `claude-opus-5-5`;
  `assurance=cross_provider`; session `5b059001-ab77-4233-99dd-a800bb28416e`.
- **Findings and dispositions (all ACCEPTED):**
  - **AGE181-RV-1 (low):** the real streamed Claude `result` event carrying
    `structured_output` was not exercised live, because every review used the installed
    runner. Fix: run the final inspection through this worktree's runner.
  - **AGE181-RV-2 (low):** the claim that `enabled: false` stops the session-log upload
    lacked a source citation. Fix: cite the dsh plugin's `apply` guard and `Config` fields.
  - **AGE181-RV-3 (low):** Decision 3 said the unavailable marker is not limited to
    successful runs, but the code set it only on success. Fix: set it on failure when the
    thread id is known and no rollout exists, and test it.

### Round 23 — fixes applied

- **RV-2:** the plan's Verified facts cite `dsh-session-log-deepseek`'s `Config`
  (`enabled`, `maxBytes`) and its `apply` guard that returns without a contribution when
  `enabled` is false.
- **RV-3:** `mark_ephemeral_rollout` now sets `effective_settings_unavailable: "ephemeral"`
  when the thread id is known and no rollout file exists, on both success and failure; the
  success-only block is gone. A failed `turn_failed` inspection with no rollout is tested.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 152 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** run the final inspection through this worktree's runner to close RV-1 live.

### Round 24 — Claude inspection via this worktree's runner — APPROVED with one low finding

- **Result:** `/private/tmp/age181-final/claudex-v6lbffer/result.json`; base `e0fd16b`;
  94.6 s; about $0.81; observed `claude-opus-5-5`; `assurance=cross_provider`; session
  `0f19393e-dcd5-43ba-a80e-1d428a2f423d`.
- **Live flag evidence:** `command.json` contains `stream-json`, `--verbose` and
  `--no-session-persistence`; `stdout.txt` has 80 stream events including the `result`
  event. This closes RV-1: the streamed result supplied the structured review.
- **Finding and disposition (ACCEPTED):**
  - **AGE181-RI-1 (low):** `mark_ephemeral_rollout` used a `thread_id` from a failed stream
    without validating it, so a malformed id containing glob characters could match an
    unrelated rollout or produce markers. Fix: require `valid_session("codex", session)`
    before the lookup and test a malformed `*` id.

### Round 25 — fixes applied

- **RI-1:** `mark_ephemeral_rollout` returns unless `valid_session("codex", session)` is
  true. A failed inspection whose stream reports `thread_id: "*"`, with an unrelated
  rollout present, records neither `ephemeral_rollout_found` nor
  `effective_settings_unavailable`.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 153 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** commit this snapshot and run a final fresh inspection against `e0fd16b`.

### Round 26 — final live Claude inspection via this worktree's runner — APPROVED with two low findings

- **Result:** `/private/tmp/age181-final2/claudex-cfwl942v/result.json`; base `e0fd16b`;
  114.6 s; about $1.00; observed `claude-opus-5-5`; `assurance=cross_provider`; session
  `69915a45-372b-426d-a144-8d8d782f7baa`.
- **Live flag evidence:** `command.json` contains `stream-json`, `--verbose` and
  `--no-session-persistence`; the stream contains the `result` event.
- **Findings and dispositions (both ACCEPTED):**
  - **AGE181-REV-1 (low):** the parser test did not cover the single-quoted branch. Fix:
    add a `root: '/tmp/it''s/dsh-sessions'` case.
  - **AGE181-REV-2 (low):** no store-level check showed the live Claude inspection wrote no
    session. Fix: check `~/.claude/projects` for the live session id and record the
    positive-control limitation.

### Round 27 — fixes applied

- **REV-1:** `test_dsh_config_root_parses_folded_and_quoted_yaml` now covers a single-quoted
  path with a doubled quote and asserts the decoded value.
- **REV-2:** `VALIDATION.md` records that the final live session id matches no filename or
  content under `~/.claude/projects`; no persisted review was available as a positive
  control, so the claim still rests on the flag's documented behaviour.
- **Verification:** `python3 -m unittest discover -s tests -v` ran 153 tests, OK (1
  skipped); `python3 scripts/validate.py` passed.
- **Next:** mark the plan complete, move it and this log to `completed/`, and commit.


