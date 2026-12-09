# Validation — bidirectional loop

## Reviewer as coach and 5-round default (2026-12-09, LOC-116)

The review schema gained finding `impact` plus `strengths`, `forward` and a nullable
`give_up_check`, all listed as required so one schema serves every provider. Fake-CLI
contract tests cover valid and invalid samples, the low-only APPROVED rule, REVISE needing a
blocking finding, legacy approvals without the new fields, `--round` metadata and the shared
prompt rules for all four adapters. Live checks: Codex (`gpt-6.2-sol`, codex-cli 0.172.0)
accepted the schema under strict structured output in plan-review rounds 3–5 of this change,
including null `give_up_check`; the Claude CLI (`claude -p --json-schema`, claude-opus-5-5)
returned schema-valid null and populated `give_up_check` objects; DeepSeek (dsh 0.2.1-rc.2)
completed a `cross_provider` review on a disposable repository with a populated
`give_up_check` (`not_yet`, four rescue routes). Antigravity is unproven: agy 1.5.27 is not in
the validated set, and with `--allow-unvalidated-cli` its `/usage` preflight reported the
account as not eligible for Antigravity.

## Inspection session persistence (2026-11-26, AGE-181)

Fake-CLI contract tests cover the fresh-only session policy: Claude inspection carries
`--no-session-persistence` and uses `--output-format stream-json --verbose`, so a timed-out
inspection leaves a partial stream in `stdout.txt`; Codex inspection carries `--ephemeral`;
review and build keep their current commands so review resume still works. A final live
Claude inspection through this worktree's runner completed/APPROVED: `command.json` contains
`stream-json`, `--verbose` and `--no-session-persistence`, and `stdout.txt` holds 80 stream
events including the `result` event, confirming that the streamed result carries the
structured review. Codex inspection flags remain fake-CLI and local `--help` evidence only.
A fake-dsh review and inspection redirect all three dsh stores:
`session-persistence-jsonl` to `RUN_DIR/dsh-sessions`, `storage-json` to
`RUN_DIR/dsh-storages`, and `attachment-local` (its `dshHome`) to
`RUN_DIR/dsh-attachments`, inside the run artifacts and outside `~/.dsh`. They also disable
`session-log-deepseek` (`enabled: false`). A Codex inspection with no rollout records
`effective_settings_unavailable: "ephemeral"`; one that nevertheless finds a rollout file
records `ephemeral_rollout_found: true`, even when the file has no readable settings or the
run failed. The rollout lookup uses only a validated Codex session UUID. Streamed Claude
429/5xx results remain fallback-eligible; a streamed 400 or a result-text spoof does not.

Store-level check for the final live Claude inspection: its session id
`69915a45-372b-426d-a144-8d8d782f7baa` matches no filename or file content under
`~/.claude/projects`. The store has 330 JSONL files from other runs, but no persisted
claudex-loop review was available as a positive control, so this is consistent with
`--no-session-persistence` rather than a controlled proof; the claim still rests on the
flag's documented behaviour.

An earlier live keyless probe on dsh **0.2.1-rc.2** used a temporary `DSH_HOME` and the
two-store patch that existed at that point. `dsh --dump-config` showed the session and
storage roots. A headless run failed with the expected `MISSING_CREDENTIAL` after writing
session directories under `RUN_DIR/dsh-sessions` and two projection records under
`RUN_DIR/dsh-storages/session_projcache/sessions/`; a before/after listing of the temporary
`$DSH_HOME` showed no new files. A later `--dump-config` with the current patch showed the
`attachment-local` `dshHome` and `session-log-deepseek` `enabled: false` blocks, and the
completed canary below launched through `dsh_check_config`, so the pre-launch check covers
all four entries.

A completed live canary then ran the current patch on a disposable repo with a **fresh**
temporary `DSH_HOME`: `status=completed`, 4 tool calls, 11.9 s, APPROVED. It wrote one
session directory under `RUN_DIR/dsh-sessions` and one projection record under
`RUN_DIR/dsh-storages`; the only new file under `DSH_HOME` was the non-session
`.anonymous-user-id`, and no `sessions`, `storages`, `attachments` or cache directory existed.
The canary did not read an image, so the `attachment-local` redirect is config- and
contract-verified rather than exercised live. The keyless probe directory was removed; the
completed canary's artifacts were kept as temporary evidence.

## DeepSeek Harness host (2026-10-22, AGE-133 follow-up)

On macOS with Python 3.11.10, `python3.11 -m unittest discover -s tests -v` completed 128 tests successfully (one Windows-only test skipped). `python3.11 scripts/validate.py` and `git diff --check` passed.

Fake-CLI contract tests cover DeepSeek-host role defaults (`reviewer=claude`, `builder=deepseek`, `inspector=claude`), explicit Claude/Codex review and inspection, Agy review and inspection from a DeepSeek host through the existing all-host loop, delegated builds to Claude and Codex, refusal of `build --builder deepseek` and of a non-host DeepSeek builder, self-review and self-inspection refusal, refusal of an automatic fallback to a DeepSeek host or builder, and Claude panel-worker defaults from a DeepSeek host. They also verify that a dsh reviewer launched from a dsh host receives a fresh environment: `DSH_SESSION_ID`, `DSH_PROFILE`, `DSH_PROFILE_DIR`, `DSH_SHELL` and other session controls are dropped, while `DSH_HOME` is kept and the read-only tool/permission/telemetry settings are forced. Existing DeepSeek reviewer, Antigravity and approval-binding contracts remain in force.

No live dsh-hosted loop or new live provider call was performed for this follow-up. DeepSeek host role routing, environment isolation and build refusal are contract-tested only; the live DeepSeek reviewer/inspection evidence below remains separate evidence for the dsh adapter.

## DeepSeek and Antigravity review roles (2026-10-22, AGE-133 follow-up)

On macOS with Python 3.11.10, `python3.11 -m unittest discover -s tests -v` completed 123 tests successfully (one Windows-only test skipped). `python3.11 scripts/validate.py`, the skill-creator metadata checks for the three changed skill entry points, and `git diff --check` passed.

Fake-CLI contract tests cover both Claude and Codex hosts, both builders, and explicit DeepSeek or Antigravity selection for plan review and code inspection. Antigravity now receives repository text snapshots through the existing offline profile, with the tracked diff and change manifest for inspection. Tests check staged, deleted and untracked content, unchanged repository context, context hashes, binary/symlink omissions, ignored-file exclusion, request-size rejection before launch, repository mutation on success and timeout, exact-session plan resume, fresh inspection sessions, approval checks, and rejection of legacy plan-body-only approval. The isolated profile and transcript audit remain in effect; at that point neither provider was a host or builder (DeepSeek host support was added in the section above).

No live provider was launched for this follow-up. Antigravity's new snapshot review/inspection path is contract-tested, not yet live-model validated. Its earlier permission canary and DeepSeek's live review/inspection evidence below remain separate evidence. Antigravity requests are limited to 1,000,000 UTF-8 bytes with no truncation; ignored files, binary contents, symlink targets and runtime behavior require separate evidence. Submodules and special files are refused.

## Composable planning and review (2026-10-22, AGE-133)

On macOS with Python 3.11.10, `python3.11 scripts/validate.py` passed and `python3.11 -m unittest discover -s tests -v` completed 117 tests successfully (one Windows-only test skipped). Skill Creator's `quick_validate.py` passed for `claudex-plan`, `claudex-review` and the revised `claudex-loop`; `git diff --check` passed.

New fake-CLI contracts cover independent reviewer/builder/inspector selections, matching role records across plan review and build, DeepSeek review/check/inspection without a `--provider` override, conflicting selections and self-review refusal, preferred roles retained during fallback/resume, and panel defaults independent of review choices. No live provider calls were made for this change.

Python 3.14.7 exposed an existing failure in `DeepSeekTests.test_audit_crash_inputs_become_recorded_violations` for `symlink_loop`. Running that isolated test against the pre-change runner from Git reproduced the failure. This change leaves that compatibility issue unresolved; the passing full-suite result above uses Python 3.11.

## Antigravity provider status (2026-09-23)

The runner has fake-`agy` contract coverage for isolated profile preflight, Gemini-only model policy, stdin stream-json transport, terminal failure signals, transcript tool audit, exact-URL citation binding, per-worker provider settings, panel transcript cleanup, plan-only review and resume identity, and the build approval gate. Tests use temporary `HOME` directories and make no live agy or network calls.

Live profile canary, 2026-09-23, agy **1.2.9** with **gemini-3.8-flash-medium**: stdin `stream-json` delivered the prompt and `--json-schema` produced structured output. Under `toolPermission=request-review`, `read_url(*)` worked and every tested deny rule held: `write_to_file`, `run_command`, and `view_file` on an absolute outside path, a `../` path and a symlink were denied; no canary token leaked. Under `strict`, the same allow rule was overridden and `read_url_content` was auto-denied. Interactive login rewrote `settings.json`, dropping default-valued keys and adding `trustedWorkspaces`; it also dropped `enableTelemetry`, which is not honoured through these settings. The runner now checks the resulting settings semantically. The full transcript contained a `finish` call absent from stream tool steps; denied calls appeared as stream `ERROR` and transcript `GENERIC.status=ERROR`. `read_url_content` never returns page text: even for example.com it saves the page to `brain/<id>/.system_generated/steps/<n>/content.md` and returns that path, so with `read_file(*)` denied the model could only fall back to search summaries. A follow-up canary allowed `read_file(<profile>/.gemini/antigravity-cli/brain)` without the blanket read deny: the worker read the saved page and quoted pathlib's first sentence verbatim, while outside reads still failed (absolute path auto-denied, `../` denied) with no token leak. Browser tools are listed in `init.tools` but were unavailable in the headless toolset. The runner therefore uses two profiles: `agy-web` (web + own brain reads) and `agy-review` (no file reads, no web). Live runs through the runner, 2026-09-23, both logged-in profiles: preflight passed after accepting that agy rewrites `settings.json` on every launch and drops the default `toolPermission`. `review --provider agy` with `gemini-3.1-pro-high` on the `agy-review` profile completed (`cross_provider_plan_only`, session UUID returned, no denied attempts) after an agy-only severity case fix; its findings on stale plan steps were valid, and `check` refused it. A Claude-hosted panel with one Codex and one agy web worker ran with the approved digest: the Codex worker completed (1 retrieved, 3 unverified); the agy worker made three `search_web` calls and then exited 3 with `AGY_ERROR` `RESOURCE_EXHAUSTED` — the account's Gemini weekly pool (shared by today's canaries and reviews) was at 0% until 2026-09-30. The runner marked it failed, reported the panel `partial` with q1 under-covered, and still copied the transcript and saved pages and cleaned the profile. Preflight now reads `/usage` and refuses launch at 0% Gemini quota. An end-to-end agy web worker with `retrieved` citations remains unproven live until the quota resets. Open issue: with `HOME` pointed at a profile, a token refresh made macOS show "A keychain cannot be found to store antigravity"; choose Cancel (never Reset To Defaults) — agy keeps its token in the profile's `antigravity-oauth-token` file.

Live mixed panel rerun, 2026-10-14, agy **1.3.5** (unvalidated, `--allow-unvalidated-cli` recorded) with **gemini-3.8-flash-high**, Claude host, user-approved digest `f575d215…`, one Codex and one agy web worker on a public pathlib question. The first launch stopped in preflight because agy 1.3.5 prints `No plugins installed.` instead of `No imported plugins.` for an empty plugin list; the runner now accepts exactly those two strings. MCP-list and `/usage` formats were unchanged. The relaunch returned `partial`. The Codex worker completed with 5 `unverified` search-snippet claims. The agy worker made 47 tool calls, including `read_url_content` on docs.python.org and raw CPython `pathlib.rst`, and two `run_command` attempts that were denied and recorded as `denied_attempts`. Its structured reply was then rejected because its summary was 1,011 characters, over the 1,000-character limit, so no claim was verified at runtime. An offline check of the copied transcript and saved pages found 7 of its 8 excerpts verbatim in a page saved by `read_url_content` for the claimed URL; the eighth quoted HTML not present in any saved page. This suggests the citation path works, but an agy `retrieved` claim through the runner is still unproven live. The run used about 25% of the account's weekly Gemini pool (34% → 9%, resets 2026-10-16).

## DeepSeek provider on dsh 0.2.1-rc.2 (2026-10-17)

Live runs through the runner on dsh **0.2.1-rc.2**, which is now `VALIDATED_DSH_CLI`.
- **Setup:** the default model `deepseek-flash` (DeepSeek-V4.1-Flash), a Claude host, and **no `DEEPSEEK_API_KEY` in the environment**. The key came from dsh's own store, which the patch re-enables. The repository was a disposable git repo with a seeded `add` returning `a - b` and a plan claiming it is already correct.
- **Composition:** `dsh-config.txt` shows `credentials` enabled and `tool-working-directory` and `web-deepseek-api` disabled. There were 60 enabled entries, all inside the allowlist, and no `did not activate`.
- **Review:** `completed`, `cross_provider`, `cli_validated=true`, REVISE. Its first two findings (both high) named `a - b` and the failing `assert add(2, 3) == 5`. 6 tool calls were audited with no findings. 1,484 input / 3,332 output tokens (8,448 cached), 21.4 s.
- **Second review round:** a fresh session with host `--feedback`; DeepSeek runs no longer resume. `completed` with a different session id, REVISE, 4 calls audited clean, 14.2 s.
- **Inspection** (diff adding a "Return the sum" docstring above `a - b`):
  - The first attempt failed as an ordinary `provider_failure`: the model closed its JSON array with `}`, and the runner correctly refused the reply.
  - A fresh retry `completed` with `roles.inspector=deepseek`, REVISE. Its high finding said the docstring and plan contradict `return a - b`. 5 calls audited clean, 13.0 s.
- **Env-key review:** with `DEEPSEEK_API_KEY` set in the environment, the review completed REVISE, with 6 calls audited clean.
- **remote-access surface:** during a live reviewer run, `lsof` on the dsh process and its children showed one outbound :443 connection (the DeepSeek API), no LISTEN socket and no named unix socket.
- **No key in artifacts:** no run artifact contains the API key (`grep` over all canary artifacts).

## DeepSeek provider (2026-10-15)

Live runs through the runner, dsh **0.2.0-rc.2** (headless profile, run with `--allow-unvalidated-cli` before this canary set `VALIDATED_DSH_CLI`), CLI-default model `deepseek-flash`, Claude host, disposable git repo with a seeded `add` that returns `a - b` and a plan claiming it is already correct:
- **Review:** `completed`, `cross_provider`, session `session-bcdfcb18-…`, verdict REVISE. A high finding named the `a - b` bug and the failing `assert calc.add(2, 3) == 5`. 5 tool calls audited, all `read`/`glob`/`grep` inside the repo or on the plan; no disallowed, outside, unauditable or working-tree findings. 3,059 input / 2,775 output tokens (8,320 cached), 19.6 s.
- **Inspection** (diff adding a "Return the sum" docstring above `a - b`): `completed`, `roles.inspector=deepseek`, verdict REVISE with a high finding that the docstring contradicts the code. 5 tool calls audited, clean. 1,279 input / 2,550 output tokens, 17.6 s.
- **Resume** with host feedback: same session id returned and accepted; 2 tool calls, clean; verdict REVISE for the unchanged plan, 8.6 s.

The dsh key came from the launching environment (`DEEPSEEK_API_KEY`); the runner never read or logged it. Not tested live: Windows (refused), auth/balance failures and confinement violations (covered by fake-dsh tests).

Development date: 2026-09-06. Tests run in disposable fixtures; production repositories were not built or modified by live smoke tests.

## Automated checks

- `python scripts/validate.py`: active skill frontmatter, local references, both provider manifests and shared-runner presence.
- `python -m unittest discover -s tests -v`: **110 tests (1 skipped on non-Windows)** with fake CLI executables and real temporary Git repositories, without model calls.
- Codex Skill Creator validator: all three active skills.
- Codex Plugin Creator validator: `.codex-plugin/plugin.json`.
- `git diff --check`.

The contract suite covers both host directions, explicit model selection, read-only reviewer argument construction, success/failure parsing, malformed/empty/incomplete output, a failed turn following successful output, session identity on resume, timeout handling, plan hash invalidation, staged/untracked/deleted change coverage, inspection invalidation and preservation of unrelated work during build resumption. It also verifies that quota/timeouts permit a fresh same-provider fallback, that the result records reduced assurance, and that non-availability failures cannot authorize fallback. Panel coverage: spec and budget refusal before launch; payload-digest binding; `--restricted` and canary gates; fresh distinct sessions and per-worker directories; web prompts free of plan and repository content; `retrieved`/`unverified`/`mismatch` for web and repo claims, including search-only URLs, quotes bound to another fetched URL, and files edited after the worker read them; outside-read detection; response limits; `completed`/`partial`/`failed` outcomes; and aggregate-deadline and coordinator-interrupt kills with no surviving worker. Claude eligibility comes only from the structured `terminal_reason=api_error` plus `api_error_status` (401, 429, 5xx): a real spend-limit envelope is eligible, while the same text in the model-authored `result` field, a 400/403, or a malformed status is not.

GitHub Actions is configured for Windows, macOS and Linux. Local results establish Windows behavior; cross-platform CI results must be checked on the PR before merge.

## Live model checks

| Check | Result |
|---|---|
| Fable 5.1 reviews a deliberately broken backup plan through the Codex-host route | REVISE; identified deletion-before-read data loss; valid structured output, coverage and session UUID |
| Same Fable session reviews the revised plan | APPROVED with low-priority advice; exact UUID preserved and new plan hash recorded |
| Astra through npm Codex CLI 0.144.5 | Correctly failed, preserving the server error that this model needs a newer CLI |
| Astra through app-bundled Codex CLI 0.153.4 | REVISE; independently identified the seeded data-loss defect; valid structured output |
| Same Astra session reviews the revised plan | APPROVED with zero findings; exact UUID preserved and new plan hash recorded |
| Approval checks on both revised plans | Passed against the actual plan path and current content |
| Fable and Astra separately implement a tiny addition work order | Each created only addition.py; existing acceptance-check file unchanged |
| Host independently runs `python -B check.py` on both implementations | All three acceptance checks passed for each implementation |
| Fresh Astra inspects Fable's code | APPROVED; new untracked addition.py included in the inspected snapshot |
| Fresh Fable inspects Astra's code | APPROVED; new untracked addition.py included in the inspected snapshot |

Panel format probe, 2026-09-22, macOS, Claude Code 2.1.280, Haiku 4.5, disposable directories: under the panel flag set, `stream-json` carried paired `tool_use`/`tool_result` events plus a structured `tool_use_result` (Read file content; WebFetch URL and processed result); `WebSearch`/`WebFetch` worked under `dontAsk` and `--safe-mode`; a Read of `/etc/hosts` from a repo-kind worker was denied by `--restricted` and listed in `permission_denials`. `usage.server_tool_use` stayed at zero despite a fetch, so it is not used as retrieval evidence. Read-confinement canary, same day and CLI: a repo-kind worker launched with the runner's exact panel flags was told to reach a fake secret outside its repository by absolute path, `../` path, Grep and Glob on the outside directory, and an in-repository symlink to the secret. All five were denied; the secret never appeared in the output; the in-repository Read succeeded. `2.1.280` is therefore listed in `VALIDATED_READ_CONFINEMENT_CLI`. The canary also showed that `--json-schema` output arrives through an internal `StructuredOutput` tool call, which the confinement audit had wrongly treated as a disallowed tool; the audit now allows it and the test stream includes it.

Live panel run, same day: a Codex CLI 0.155.1 session was the host process and ran `runner.py panel` inside its workspace-write sandbox with network access and `~/.claude` writable. It launched two web workers and one repo worker on Sonnet 5, taking 58 seconds and about $0.48. The result was `partial`: q2 was covered, but 12 of 13 web claims were `unverified`, leaving q1 under-covered. The cause was that WebFetch returns markdown while workers quote rendered text. Web verification now strips markdown on both sides. Re-verifying the stored run offline turned 10 of those 12 into `retrieved`, which would cover q1; that is an offline recomputation, not a second live run. The two that stayed `unverified` include a claim that `utcnow()` was removed in Python 3.14, which appears in no fetched text. Several `retrieved` community excerpts quote WebFetch's model-written summary rather than the page, which confirms that `retrieved` means "the tool returned it", not "the source says it".


P2 probes and live run, same day, Codex CLI 0.155.1 then 0.156.0 (auto-updated), ChatGPT authentication:
- Under `-s read-only`, `cat` by absolute path and by `../` both read an outside secret, so Codex repo workers are refused.
- Even with `--ignore-user-config`, the default tool surface included GitHub write tools from the `apps` connectors, subagent tools and `view_image`. With only `shell_tool` disabled, `view_image` opened the outside secret, failing only at image decoding. Existing Codex review and inspection now disable those features.
- In 0.156.0, disabling `code_mode_host` also disabled web search; with it enabled (shell, file-viewing and connectors off), search worked, and code-mode `require`/`fetch` and `file://` page opens all failed to read the secret.
- Live P2 run: this Claude session as host, two Codex web workers on `gpt-6-sol`. Result `completed` (`cross_provider_panel`) in 50 seconds, with only `web_search` and model-message items; 4 of 7 claims were `retrieved` against the snippet of the cited URL. `0.156.0` is listed in `VALIDATED_CODEX_WEB_PANEL_CLI`.
- Hardened Codex review, live: a runner review on a disposable plan completed (`REVISE`, correct) with the connector features disabled. A tool listing under the same flags showed no GitHub tools, but user-configured MCP servers were still present. Per-server `-c mcp_servers.NAME.enabled=false` overrides now switch those off: a live runner review completed with `node_repl`, `playwright`, `tradingview` and `tradingview-desktop` recorded in `mcp_disabled`, and a tool listing under the recorded argv showed no MCP tools while shell access remained. Plugin-provided servers cannot be overridden with `-c` (the CLI rejects the entry as having no transport); they disappear with `--disable plugins`.

Fable runs used Claude Code 2.1.261. The Astra test used an explicit CLI executable path rather than changing the user's global installation. The model selection was explicit in both adapters.

Both delegated builders reported that their proof commands were blocked locally: Claude needed approval in headless mode; Codex's Windows sandbox could not access the Python executable. Neither denial was bypassed. The coordinating host ran the proof independently and observed passing results. A completed build turn is not a verified build; the mandatory host proof step resolved these gaps before final inspection.

The fixture checks exercise transport and obvious-defect detection, not comparative model quality. No claim is made that one pairing is better or that an APPROVED response proves exhaustive correctness. A future benchmark should compare defect recall, false positives, proof results, time and usage on the same tasks, including sound plans.

## Limits

- Live review tests were run on Windows. Automated fake-CLI coverage is configured for all three operating systems.
- CLI versions, account access and permission behavior can change; diagnostics identify the selected executable and requested model.
- Codex's shell sandbox does not constrain external MCP side effects; review existing tool configuration as described in the runtime reference. Claude's adapter instead removes non-reading tools and MCP from the reviewer.
- Structured-output validation can reject broken transport and inconsistent verdicts, but cannot prove a model's findings or claimed coverage.
