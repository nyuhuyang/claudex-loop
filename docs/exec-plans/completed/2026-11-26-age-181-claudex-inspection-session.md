---
status: completed
created: 2026-11-26
completed: 2026-11-26
---

# Plan: AGE-181 — an inspection run must not leave a durable session

## Goal

A completed claudex-loop inspection must not add a row to the provider's durable session
store. Failed or interrupted runs must still leave enough evidence to debug, and the change
must not add a delete path for session data.

The measured store is dsh's. On 2026-10-30 the agentic-os directory held 46 sessions, 45 of
them reviewer/inspector runs. Today the same directory holds 28 sessions: 25 are
`session-*` headless runs with the read-only permission preset, and 3 are host sessions.
The runner's dsh adapter currently composes the stock headless profile, whose
`session-persistence-jsonl` entry stores every run under `dshHomePath('sessions')`, so each
fresh review or inspection survives as a board row.

## Verified facts (2026-11-26)

- [x] `dsh 0.2.1-rc.2` is the validated binary (`VALIDATED_DSH_CLI`).
- [x] The stock base profile entry is `- id: session-persistence-jsonl` with
      `config.root: !!js dshHomePath('sessions')` and no `compression` override.
- [x] The dsh persistence package documents `root` as the only required field and says a
      patch replaces the entry's whole config, so a patch must keep any other key it needs.
- [x] The current agentic-os session directory contains 28 entries: 25 are `session-*`
      read-only headless runs and 3 are plain-UUID host sessions. The leak is still live.
- [x] Claude Code 2.1.332 exposes `--no-session-persistence`; Codex CLI 0.171.0 exposes
      `exec --ephemeral`. The codex panel path already uses `--ephemeral`.
- [x] Claude and Codex review rounds can resume their provider session, so making every
      review ephemeral would break `--resume`. Inspection is always fresh and never resumes.
- [x] dsh never resumes: `dsh_command` refuses a session and `run` refuses `--resume` for
      the deepseek provider. Every dsh review or inspection is therefore safe to redirect.

## Decisions

1. **dsh: redirect the persistence root into the run artifacts.** `dsh_patch` adds
   `- id: session-persistence-jsonl` with `config.root` set to
   `RUN_DIR/dsh-sessions`. The transcript is recoverable in the run directory (and under
   `--artifacts`), but never lands in `~/.dsh/sessions`. No deletion code is added.
2. **Claude inspection: `--no-session-persistence`.** Inspection is fresh-only, so the
   flag cannot break a resume.
3. **Codex inspection: `--ephemeral`.** Same reasoning; the codex panel path already does
   this.
4. **Review keeps its session.** Claude and Codex plan reviews resume that exact session in
   the next round, so their review commands are unchanged. dsh reviews are redirected
   because dsh never resumes.
5. **Failure and interruption.** `stdout.txt`, `stderr.txt` and `result.json` remain in the
   run directory on every exit path, and the redirected dsh transcript joins them. The
   runner does not delete or trash anything.
6. **No cleanup of existing rows.** The 25 historical dsh sessions stay in place; pruning
   old data is out of scope and the runner must not grow a delete path.

## Non-goals

- Cleaning the existing `~/.dsh/sessions` rows.
- Changing review-resume identity or fallback session state.
- Changing agy's dedicated profile or its panel cleanup.
- Adding any retention or delete API.

## Verification

- [x] Unit test: `command("claude", "inspect", ...)` contains `--no-session-persistence`;
      `command("claude", "review", ...)` and `command("claude", "build", ...)` do not.
- [x] Unit test: `command("codex", "inspect", ...)` contains `--ephemeral`;
      `command("codex", "review", ...)` and `command("codex", "build", ...)` do not.
- [x] Contract test: a fake-dsh review and inspection write a `session-persistence-jsonl`
      patch entry whose `root` is `<artifacts>/dsh-sessions`.
- [x] `python3 scripts/validate.py`: "Skill metadata, references and manifests passed."
- [x] `python3 -m unittest discover -s tests -v`: 143 tests, OK (1 skipped).
- [x] Live `dsh --dump-config` probe (temporary `DSH_HOME` under this worktree) showed
      `session-persistence-jsonl` with the redirected root; a keyless headless run failed
      with `MISSING_CREDENTIAL` but wrote both session directories under
      `RUN_DIR/dsh-sessions`, and none under `$DSH_HOME/sessions`. The probe directory was
      removed.
- [x] No test-created files are left in the worktree before the commit.

## Progress Checklist

- [x] Record the current store counts and CLI flag support under Verified facts.
- [x] `runner.py`: append the `session-persistence-jsonl` root redirect in `dsh_patch`.
- [x] `runner.py`: add `--no-session-persistence` to the Claude inspection command.
- [x] `runner.py`: add `--ephemeral` to the Codex inspection command.
- [x] `tests/test_runner.py`: cover the Claude and Codex inspection flags and the untouched
      review/build commands.
- [x] `tests/test_runner.py`: cover the dsh patch root from an actual fake-dsh run.
- [x] `skills/claudex-loop/references/runtime.md`: document the inspection/session rule.
- [x] `VALIDATION.md`: record the contract coverage for this change.
- [x] Run validation and the full test suite; record the result.
- [x] Run the dump-config probe and remove it.
- [x] Mark this plan completed, move it and the review log to `completed/`, and commit.

