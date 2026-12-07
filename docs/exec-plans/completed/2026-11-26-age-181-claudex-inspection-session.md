---
status: completed
created: 2026-11-26
reopened: 2026-11-26
revised: 2026-11-26
completed: 2026-11-26
---

# Plan: AGE-181 — an inspection run must not leave a durable session

## Goal

A completed claudex-loop inspection must not add a row to the provider's durable session
store for Claude, Codex or DeepSeek; agy's dedicated `~/.claudex-loop/agy-review` profile is
out of scope. Failed or interrupted runs must still leave enough evidence to debug, and the
change must not add a delete path for session data.

The measured store is dsh's. On 2026-10-30 the agentic-os directory held 46 sessions, 45 of
them reviewer/inspector runs. The first implementation redirected
`session-persistence-jsonl`, which held 25 `session-*` headless runs in the agentic-os
directory. Claude's 2026-11-26 inspection found a second durable store: dsh's
`storage-json` backend writes the session projection cache under
`~/.dsh/storages/session_projcache/sessions/`, and that directory held 248 records while
the session tree held 222 directories. This plan is reopened to cover that store and the
other inspection findings.

## Reopened findings (2026-11-26, Claude inspection)

- **AGE181-R1 (high):** redirecting only `session-persistence-jsonl` leaves the dsh
  projection cache in `~/.dsh/storages`. Each record carries the session identity, cwd and
  title, so a completed run can still leave a durable board record there.
- **AGE181-R2 (medium):** Codex `--ephemeral` inspection leaves no rollout, so
  `codex_effective_settings` cannot record `effective_model`, `effective_effort` or
  `effective_sandbox`. The loss must be explicit, not silent.
- **AGE181-R3 (low):** the VALIDATION probe failed before a model turn, so it does not
  prove anything about a completed run's end-of-run writers.
- **AGE181-R4 (low):** `runtime.md` says every failure keeps `command.json`, `stdout.txt`
  and `stderr.txt`; a preflight failure can leave only `result.json` and `prompt.txt`.

## Verified facts (2026-11-26)

- [x] `dsh 0.2.1-rc.2` is the validated binary (`VALIDATED_DSH_CLI`).
- [x] The stock base profile entry is `- id: session-persistence-jsonl` with
      `config.root: !!js dshHomePath('sessions')` and no `compression` override.
- [x] The stock base profile entry is `- id: storage-json` with
      `config.root: !!js dshHomePath('storages')`; the projection cache uses
      `ctx.storageDomain` and writes `<root>/session_projcache/sessions/<id>.json`.
- [x] `~/.dsh/storages/session_projcache/sessions/` held 248 records on 2026-11-26, while
      `~/.dsh/sessions/` held 222 session directories. The cache outlives the session log.
- [x] Other enabled headless writers do not use `dshHomePath`: `spill-local` uses
      `os.tmpdir()`, `session-query-sqlite` is `:memory:` with `openAt: never`,
      `session-checkpoint-policy` flushes the redirected session log, `image-offload` keeps
      no store, and `workspace` is absent from the headless composition.
- [x] `attachment-local` `LocalAttachmentStore.Config` requires `dshHome` (the other keys
      default) and derives `<dshHome>/attachments/v1`; the patch redirects that home to
      `RUN_DIR/dsh-attachments`, and the live dump-config shows the `dshHome` block.
- [x] `dsh-session-log-deepseek` `Config` requires only `enabled` (default true) and
      `maxBytes` (default 8 MiB); its `apply` returns without a contribution when
      `config.enabled` is false. The patch sets `enabled: false`, so `maxBytes` keeps its
      default.
- [x] `~/.dsh/storages` contains only `session_projcache/` and a web-only
      `workspace.json`; the headless reviewer reads the projection cache, not the workspace
      unit.
- [x] A completed live dsh inspection with the current patch (three store redirects plus
      session-log upload disabled) on a **fresh** temporary `DSH_HOME` (disposable repo, 4
      tool calls, 11.9 s, APPROVED) wrote one session directory and one projection record
      under `RUN_DIR`; the only new file under `DSH_HOME` was the non-session
      `.anonymous-user-id`, and no `sessions`, `storages`, `attachments` or cache directory
      existed. The dump-config shows `session-log-deepseek` with `enabled: false`. It did not
      read an image, so the attachment redirect is config- and contract-verified, not
      exercised live.
- [x] A final live Claude inspection through this worktree's runner completed/APPROVED:
      `command.json` contains `stream-json`, `--verbose` and `--no-session-persistence`;
      `stdout.txt` has 80 stream events including the `result` event; session
      `0f19393e-dcd5-43ba-a80e-1d428a2f423d`. This closes the live stream/schema gap.
- [x] The dsh persistence and storage packages document `root` as the only required field
      and say a patch replaces the entry's whole config, so a patch must keep any other
      key it needs.
- [x] Claude Code 2.1.332 exposes `--no-session-persistence`; Codex CLI 0.171.0 exposes
      `exec --ephemeral`. The codex panel path already uses `--ephemeral`.
- [x] Claude and Codex review rounds can resume their provider session, so making every
      review ephemeral would break `--resume`. Inspection is always fresh and never resumes.
- [x] dsh never resumes: `dsh_command` refuses a session and `run` refuses `--resume` for
      the deepseek provider. Every dsh review or inspection is therefore safe to redirect.
- [x] Codex's `--json` stream has no model, effort or sandbox event; the rollout read by
      `codex_effective_settings` is the only source. An ephemeral inspection has none.

## Decisions

1. **dsh: redirect all three per-session stores into the run artifacts and stop the
   session-log upload.** `dsh_patch` adds `- id: session-persistence-jsonl` with
   `config.root = RUN_DIR/dsh-sessions`, `- id: storage-json` with
   `config.root = RUN_DIR/dsh-storages`, `- id: attachment-local` with
   `config.dshHome = RUN_DIR/dsh-attachments`, and `- id: session-log-deepseek` with
   `config.enabled = false`. The transcript, projection record and any image byte stay
   recoverable in the run directory (and under `--artifacts`), but never land under `~/.dsh`,
   and the session log is not uploaded with the request. No deletion code is added.
2. **Claude inspection: `--no-session-persistence`, with a streaming transcript.**
   Inspection is fresh-only, so the flag cannot break a resume. It also uses
   `--output-format stream-json --verbose` so a timeout or interruption leaves the partial
   event stream in `stdout.txt`; review keeps its JSON envelope and its resumable session.
3. **Codex inspection: `--ephemeral`.** Same reasoning. When the thread id is known and no
   rollout file exists, the record adds `effective_settings_unavailable: "ephemeral"`. If a rollout
   file is found, on success or failure, the record sets `ephemeral_rollout_found: true`
   and keeps any settings it can read, so the persistence regression is visible.
4. **Review keeps its session.** Claude and Codex plan reviews resume that exact session in
   the next round, so their review commands are unchanged. dsh reviews are redirected
   because dsh never resumes.
5. **Failure and interruption.** Once the run directory exists, `result.json` records every
   caught failure; argument-validation errors before that point only print to stderr.
   `prompt.txt` is written after preparation, and `command.json`, `stdout.txt`, `stderr.txt`
   and the redirected dsh stores exist for the stages that were reached. An interrupt
   outside the CLI process can leave `result.json` at `running`. The runner does not delete
   or trash anything.
6. **No cleanup of existing rows.** The historical dsh sessions and projection records stay
   in place; pruning old data is out of scope and the runner must not grow a delete path.

## Non-goals

- Cleaning the existing `~/.dsh/sessions` or `~/.dsh/storages` records.
- Changing review-resume identity or fallback session state.
- Changing agy's dedicated profile or its panel cleanup.
- Adding any retention or delete API.

## Verification

- [x] Unit test: `command("claude", "inspect", ...)` contains `--no-session-persistence`
      and `--output-format stream-json`; review and build keep the JSON envelope.
- [x] Unit test: `command("codex", "inspect", ...)` contains `--ephemeral`;
      `command("codex", "review", ...)` and `command("codex", "build", ...)` do not.
- [x] Unit test: a timed-out Claude inspection leaves the partial stream in `stdout.txt`.
- [x] Unit test: a streamed Claude 429 remains fallback-eligible; a streamed 400 or
      result-text spoof does not.
- [x] Unit test: a rollout file without a `turn_context` still sets
      `ephemeral_rollout_found: true`; a failed Codex inspection with a rollout records it,
      and one without a rollout records `effective_settings_unavailable: "ephemeral"`.
- [x] Contract test: a fake-dsh review and inspection write all three redirect entries
      (`session-persistence-jsonl`, `storage-json`, `attachment-local`) with roots/homes
      under the run artifacts, and disable `session-log-deepseek`.
- [x] Unit test: a Codex inspection records `effective_settings_unavailable: "ephemeral"`
      when no rollout exists; a rollout that is found keeps the settings and sets
      `ephemeral_rollout_found: true`; a malformed thread id gets neither marker.
- [x] `dsh_check_config` refuses a composed profile whose redirect is missing or wrong;
      `dsh_config_value` decodes folded, double-quoted, single-quoted and JSON-escaped `root`
      and `dshHome` values, including non-ASCII paths. The fake covers both a wrong value and
      a missing config block.
- [x] Live `dsh --dump-config` with the current patch shows the
      `session-persistence-jsonl`, `storage-json`, `attachment-local` and
      `session-log-deepseek` blocks, and `dsh_check_config` accepted them for the completed
      canary below. An earlier keyless run with the two-store patch wrote its stores under
      `RUN_DIR` and left `$DSH_HOME` clean; see review-log Round 3.
- [x] Completed live dsh inspection canary with the current patch on a disposable repo with
      a **fresh** temporary `DSH_HOME`: `status=completed`, 4 tool calls, 11.9 s, APPROVED;
      one session directory and one projection record under `RUN_DIR`; the only new file
      under `DSH_HOME` was the non-session `.anonymous-user-id`, and no `sessions`,
      `storages`, `attachments` or cache directory existed. The dump-config shows
      `session-log-deepseek` with `enabled: false`. The canary did not read an image, so the
      attachment redirect is config- and contract-verified rather than exercised live.
- [x] `python3 scripts/validate.py` passes.
- [x] `python3 -m unittest discover -s tests -v` passes: 153 tests, OK (1 skipped).
- [x] A final live Claude inspection through this worktree's runner completed/APPROVED
      with `stream-json`, `--verbose` and `--no-session-persistence`; `stdout.txt` has 80
      stream events including the `result` event. Its session id is absent from
      `~/.claude/projects`, but no persisted review was available as a positive control, so
      the Claude store claim still rests on the flag's documented behaviour. Codex
      inspection has fake-CLI and local `--help` evidence only, which VALIDATION.md states.
- [x] Re-inspect the new snapshot with Claude; the final live inspection through this
      worktree's runner was APPROVED, and the two low findings it raised were fixed in tests
      and evidence without production-code changes.
- [x] No test-created files are left in the worktree before the commit.

## Progress Checklist

- [x] Record the current store counts and CLI flag support under Verified facts.
- [x] `runner.py`: append the `session-persistence-jsonl` root redirect in `dsh_patch`.
- [x] `runner.py`: append the `storage-json` root redirect in `dsh_patch`.
- [x] `runner.py`: append the `attachment-local` `dshHome` redirect in `dsh_patch`.
- [x] `runner.py`: add `--no-session-persistence` to the Claude inspection command.
- [x] `runner.py`: stream Claude inspection events so a timeout leaves a partial transcript.
- [x] `runner.py`: read streamed Claude result events in the failure diagnostic so a
      structured 429/5xx stays fallback-eligible.
- [x] `runner.py`: add `--ephemeral` to the Codex inspection command.
- [x] `runner.py`: set `effective_settings_unavailable: "ephemeral"` when the thread id
      is known and no rollout file exists (success or failure), and
      `ephemeral_rollout_found: true` whenever a rollout file exists, even without readable
      settings.
- [x] `runner.py`: use only a validated Codex session id for the rollout lookup.
- [x] `runner.py`: verify all three dsh redirects in `dsh_check_config` and refuse a missing
      or wrong value before launch.
- [x] `runner.py`: disable `session-log-deepseek` in the patch and verify `enabled: false`
      in `dsh_check_config`.
- [x] `tests/test_runner.py`: cover the Claude and Codex inspection flags and the untouched
      review/build commands.
- [x] `tests/test_runner.py`: cover a timed-out Claude inspection's partial stream, the
      streamed 429/400/spoof eligibility cases, and the Codex rollout/missing-rollout and
      malformed-thread-id signals on success and failure.
- [x] `tests/test_runner.py`: cover all three redirected dsh stores and the disabled
      session-log upload from an actual fake-dsh run.
- [x] `tests/test_runner.py`: cover the Codex inspection's deliberate missing-settings
      record.
- [x] `tests/test_runner.py`: cover the missing and wrong redirect refusal and folded,
      double-quoted, single-quoted, escaped and non-ASCII `root`/`dshHome` parsing.
- [x] `skills/claudex-loop/references/runtime.md`: document the dsh store redirects, the
      disabled session-log upload, the streaming Claude transcript, the Codex `effective_*`
      trade-off and rollout signal, the accurate failure-artifact statement, the agy
      exception, and the minimum inspection CLI versions.
- [x] `VALIDATION.md`: narrow the probe claim, record the live Claude stream evidence and
      the Codex fake-CLI-only limit, and add the full-DSH_HOME check plus the dsh canary.
- [x] Run validation and the full test suite; record the result.
- [x] Run the keyless dsh probe; remove its probe directory.
- [x] Run the completed dsh canary with the current patch on a fresh `DSH_HOME`; keep its
      artifacts under `/tmp/age181-live/artifacts4` as temporary evidence.
- [x] Run the final live Claude inspection through this worktree's runner; record that
      `command.json` has `stream-json`/`--verbose`/`--no-session-persistence` and the stream
      contains the `result` event (artifacts under `/tmp/age181-final`).
- [x] Check the final live session id under `~/.claude/projects`; record that it is absent
      and that no persisted review is available as a positive control.
- [x] Re-inspect with Claude and log the round (rounds 1-27).
- [x] Mark this plan completed, move it and the review log to `completed/`, and commit.
