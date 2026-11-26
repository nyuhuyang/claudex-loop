---
status: in-progress
created: 2026-11-26
reopened: 2026-11-26
---

# Plan: AGE-181 — an inspection run must not leave a durable session

## Goal

A completed claudex-loop inspection must not add a row to the provider's durable session
store. Failed or interrupted runs must still leave enough evidence to debug, and the change
must not add a delete path for session data.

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
      no store, `attachment-local` writes only attached image bytes under
      `DSH_HOME/attachments`, and `workspace` is absent from the headless composition.
- [x] `~/.dsh/storages` contains only `session_projcache/` and a web-only
      `workspace.json`; the headless reviewer reads the projection cache, not the workspace
      unit.
- [x] A completed live dsh inspection (disposable repo, temporary `DSH_HOME`, 5 tool calls,
      22.7 s, APPROVED) wrote one session directory and one projection record under
      `RUN_DIR`; the only new file under `DSH_HOME` was `.anonymous-user-id`, and no
      `sessions`, `storages`, `attachments` or cache directory appeared.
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

1. **dsh: redirect both per-session stores into the run artifacts.** `dsh_patch` adds
   `- id: session-persistence-jsonl` with `config.root = RUN_DIR/dsh-sessions` and
   `- id: storage-json` with `config.root = RUN_DIR/dsh-storages`. The transcript and the
   projection record stay recoverable in the run directory (and under `--artifacts`), but
   never land under `~/.dsh`. No deletion code is added.
2. **Claude inspection: `--no-session-persistence`.** Inspection is fresh-only, so the
   flag cannot break a resume.
3. **Codex inspection: `--ephemeral`.** Same reasoning. Because the rollout is absent, the
   record adds `effective_settings_unavailable: "ephemeral"` when no `effective_*` field
   was read, and the docs state the trade-off instead of implying the settings are always
   recorded.
4. **Review keeps its session.** Claude and Codex plan reviews resume that exact session in
   the next round, so their review commands are unchanged. dsh reviews are redirected
   because dsh never resumes.
5. **Failure and interruption.** `result.json` is written on every exit path. `prompt.txt`,
   `command.json`, `stdout.txt`, `stderr.txt` and the redirected dsh stores exist for the
   stages that were reached; a preflight failure can leave only the first two. The runner
   does not delete or trash anything.
6. **No cleanup of existing rows.** The historical dsh sessions and projection records stay
   in place; pruning old data is out of scope and the runner must not grow a delete path.

## Non-goals

- Cleaning the existing `~/.dsh/sessions` or `~/.dsh/storages` records.
- Changing review-resume identity or fallback session state.
- Changing agy's dedicated profile or its panel cleanup.
- Adding any retention or delete API.

## Verification

- [x] Unit test: `command("claude", "inspect", ...)` contains `--no-session-persistence`;
      `command("claude", "review", ...)` and `command("claude", "build", ...)` do not.
- [x] Unit test: `command("codex", "inspect", ...)` contains `--ephemeral`;
      `command("codex", "review", ...)` and `command("codex", "build", ...)` do not.
- [x] Contract test: a fake-dsh review and inspection write both the
      `session-persistence-jsonl` and `storage-json` patch entries with roots under the run
      artifacts.
- [x] Unit test: a Codex inspection records `effective_settings_unavailable: "ephemeral"`
      when no rollout exists, and still records the settings when a rollout is present.
- [x] `dsh_check_config` refuses a composed profile whose redirected root is missing or
      wrong; `dsh_config_root` parses both folded and quoted dump-config values.
- [x] Live `dsh --dump-config` probe (temporary `DSH_HOME` under this worktree) shows both
      redirected roots; a keyless headless run wrote session directories under
      `RUN_DIR/dsh-sessions` and two projection records under `RUN_DIR/dsh-storages`, and
      left no new files, `sessions` or `storages` under `$DSH_HOME`.
- [x] Completed live dsh inspection canary on a disposable repo with a temporary
      `DSH_HOME`: `status=completed`, 5 tool calls, 22.7 s; one session directory and one
      projection record under `RUN_DIR`; only `.anonymous-user-id` appeared under
      `DSH_HOME`, with no `sessions`, `storages`, `attachments` or cache directory.
- [x] `python3 scripts/validate.py` passes.
- [x] `python3 -m unittest discover -s tests -v` passes: 146 tests, OK (1 skipped).
- [ ] Re-inspect the new snapshot with Claude; all findings are resolved or explicitly
      reported.
- [ ] No test-created files are left in the worktree before the commit.

## Progress Checklist

- [x] Record the current store counts and CLI flag support under Verified facts.
- [x] `runner.py`: append the `session-persistence-jsonl` root redirect in `dsh_patch`.
- [x] `runner.py`: append the `storage-json` root redirect in `dsh_patch`.
- [x] `runner.py`: add `--no-session-persistence` to the Claude inspection command.
- [x] `runner.py`: add `--ephemeral` to the Codex inspection command.
- [x] `runner.py`: record `effective_settings_unavailable: "ephemeral"` for a Codex
      inspection with no rollout.
- [x] `runner.py`: verify both redirected roots in `dsh_check_config` and refuse a missing
      or wrong root before launch.
- [x] `tests/test_runner.py`: cover the Claude and Codex inspection flags and the untouched
      review/build commands.
- [x] `tests/test_runner.py`: cover both redirected dsh patch roots from an actual fake-dsh
      run.
- [x] `tests/test_runner.py`: cover the Codex inspection's deliberate missing-settings
      record.
- [x] `tests/test_runner.py`: cover the missing-redirect refusal and folded/quoted root
      parsing.
- [x] `skills/claudex-loop/references/runtime.md`: document the dsh storage redirect, the
      Codex `effective_*` trade-off, the accurate failure-artifact statement, and the
      minimum inspection CLI versions.
- [x] `VALIDATION.md`: narrow the probe claim and record the full-DSH_HOME check plus the
      completed canary.
- [x] Run validation and the full test suite; record the result.
- [x] Run the keyless and completed dsh probes; remove their probe directories.
- [ ] Re-inspect with Claude and log the round.
- [ ] Mark this plan completed, move it and the review log to `completed/`, and commit.
