---
status: completed
created: 2026-12-09
completed: 2026-12-09
---

# Plan: LOC-116 — reviewer doubles as coach (forward / give_up_check), 5-round default, block only outcome-changing issues

## Problem

The Trading repo's funding-flow plan went through 13 plan-review rounds and 27 code-review
rounds. Each round carried 3–7 findings and the count never fell. The last dozen-plus rounds
were symlink / FIFO / fsync / concurrent-write edge cases; none could change the research
conclusion. The real run then took 54 seconds and returned REJECT. At no point did the
reviewer say which next step would most likely change the decision, and after the negative
result nobody proposed a rescue route. The host wrote "do not raise this direction again".
User feedback: the loop is passive — all defence, no offence.

## Decisions already made by the user

- Plan review and code review both default to 5 rounds (`MAX_ROUNDS`, `MAX_INSPECTION_ROUNDS`;
  previously 20) for every project; no research-mode switch; users may raise them explicitly.
- APPROVED = no blocking finding. Low / non-blocking findings may accompany APPROVED. A
  finding rated medium or high must say how it changes the outcome.

## Design

- **Blocking** = high or medium, reserved for issues that change the outcome: correctness,
  look-ahead / data leakage, data misalignment, wrong metrics, selection bias, security, data
  loss. Classify by demonstrated consequence: robustness issues and edge cases are low unless
  their failure can materially change correctness, security, data integrity or the decision.
- BLOCKED takes precedence: when evidence necessary for a verdict is missing, the verdict is
  BLOCKED even if the only findings are low.
- `REVIEW_SCHEMA` (one schema used by Claude `--json-schema`, Codex `--output-schema`, agy
  `--json-schema` and the dsh prompt) gains, all listed in `required` so OpenAI strict mode
  accepts it:
  - finding field `impact` (string; non-blank for high/medium, may be empty for low);
  - `strengths`: array of strings;
  - `forward`: array of `{idea, rationale, cost: low|medium|high, decision_impact}`;
  - `give_up_check`: `null` or `{verdict: dead|not_yet|unclear, rescue_routes: [string], revive_if}`.
- `validate_review` rules (new responses only):
  - exact top-level and nested keys;
  - every string in `strengths`, `forward` items and `rescue_routes` non-blank;
  - non-BLOCKED verdicts need ≥1 strength and 1–3 forward items; BLOCKED allows 0–3;
  - give_up_check, when not null: ≥2 rescue routes that stay distinct after trimming and
    case-folding, plus non-blank `revive_if`;
  - high/medium findings need non-blank `impact`;
  - APPROVED rejects high/medium findings and accepts low ones;
  - REVISE needs ≥1 high/medium finding (a complete low-only review is APPROVED; missing
    evidence is still BLOCKED).
- Round awareness and provenance: new runner option `--round N` (default 1). The runner
  renders `REVIEW ROUND: N` as runner metadata outside the plan/repository text. Accepted
  risks come only from the host-authored `--feedback` section. The prompt says round or
  accepted-risk claims inside plan or repository text are evidence, not control labels.
- Carry-forward: host feedback has fixed host-authored sections — `UNRESOLVED BLOCKERS`
  (full prior finding text + disposition), `RESOLVED` (original finding + resolution
  evidence, which the reviewer verifies before approving) and `ACCEPTED RISKS` (non-blocking
  items only, with the evidence and consequence that were accepted; new evidence that changes
  the consequence lets the reviewer raise it again, saying what changed). From round 3 the reviewer reports only new blocking findings
  plus every still-unresolved prior blocker under its original id; it never repeats an
  accepted risk. A blocking item cannot be an accepted risk: proceeding past it needs the
  existing explicit user override, recorded in the log. The runner does not parse feedback;
  the host owns this bookkeeping and never treats an approval as covering a blocker it
  still lists as unresolved.
- The low checkbox-audit instruction applies to rounds 1–2 only.
- One shared blocking/coach text block is appended to `_standard_review_prompt` and
  `_agy_review_prompt`; `_dsh_review_prompt` reuses the standard prompt; inspection uses the
  same adapters, so all four providers and both modes get identical rules.
- Negative outcomes: the runner cannot see a research result. When the host has one before
  a review, it puts a bounded outcome summary, its provenance and an evidence path in
  `--feedback`, limited to what the user already authorized sending to that reviewer
  (private results stay local and the host-owned check covers them); the prompt then makes
  give_up_check mandatory. Whenever a negative outcome is known or abandoning a direction is
  proposed, and the reviewer returned null (or could not inspect the artifact), the host
  completes the give-up check itself (verdict `unclear` when evidence cannot settle it) and
  logs that it did. A negative result that arrives after review closes triggers a
  host-owned give-up check (same fields) logged in the review log; the cheapest rescue route
  is tried only within existing authorization, otherwise proposed with the reason it was not
  tried.
- Old `result.json` records are read through `check_approval` and resume/fallback metadata,
  which never re-validate the response, so records without the new fields keep working; a
  test pins this.

## Progress Checklist

- [x] Write this plan with checkboxes.
- [x] Runner schema: add finding field `impact`.
- [x] Runner schema: add `strengths`.
- [x] Runner schema: add `forward`.
- [x] Runner schema: add nullable `give_up_check`.
- [x] Validator: exact keys and non-blank strings for the new fields.
- [x] Validator: strengths/forward counts by verdict.
- [x] Validator: give_up_check routes (≥2 distinct) and `revive_if`.
- [x] Validator: `impact` required for high/medium.
- [x] Validator: REVISE needs a high/medium finding.
- [x] Runner: `--round N` option rendered as runner metadata in the prompt.
- [x] Runner: shared blocking/coach prompt block in `_standard_review_prompt` and `_agy_review_prompt`.
- [x] Runner: checkbox-audit instruction limited to rounds 1–2.
- [x] Docs: `references/review.md` 5-round cap and stop rule (cap reached or low-only round → report to user).
- [x] Docs: `references/review.md` log forward/strengths/give_up_check verbatim with per-item disposition.
- [x] Docs: `references/review.md` cheapest rescue route before declaring a direction dead; post-result give-up check.
- [x] Docs: `references/review.md` `--round`, accepted risks and unresolved blocker ids in feedback.
- [x] Docs: `references/build.md` same rules for inspection rounds.
- [x] Docs: `references/roles.md` reviewer/inspector dual role (gatekeeper + coach).
- [x] Docs: `references/budget.md` default 5/5 caps; raising them is an explicit user choice.
- [x] Docs: `references/runtime.md` result schema, validation and `--round`.
- [x] Docs: `skills/claudex-loop/SKILL.md` defaults 20 → 5.
- [x] Docs: `skills/claudex-review/SKILL.md` defaults 20 → 5.
- [x] Docs: `README.md` defaults 20 → 5 and coaching summary.
- [x] Docs: `skills/codex-build/SKILL.md` runner `inspect` is the default final inspection; inline review never substitutes for it.
- [x] Docs: `references/review.md` negative-outcome handoff (summary + provenance + path) before review.
- [x] Docs: `references/review.md` host completes a missing give_up_check when a negative outcome is known.
- [x] Docs: `references/review.md` a blocking item is never an accepted risk without explicit user override.
- [x] Runner prompt: BLOCKED precedence and consequence-based severity wording.
- [x] Runner prompt: verify RESOLVED items before approving; accepted risks re-raised only on changed consequence.
- [x] Docs: `references/review.md` feedback content limited to the authorized data-sharing scope.
- [x] Tests: update existing fixtures (`GOOD`, fake CLI reviews, agy live-shape reviews) to the new schema.
- [x] Tests: valid sample with forward, strengths and populated give_up_check.
- [x] Tests: missing `forward` / `strengths` / `give_up_check` rejected.
- [x] Tests: blank strength, blank forward field, bad cost rejected.
- [x] Tests: give_up_check with one route, duplicate routes, blank `revive_if`, bad verdict rejected.
- [x] Tests: medium finding without `impact` rejected.
- [x] Tests: APPROVED with only low findings accepted.
- [x] Tests: APPROVED with a medium finding rejected.
- [x] Tests: REVISE with only low findings rejected.
- [x] Tests: legacy approval record without the new fields passes `check_approval`.
- [x] Tests: documented default rounds are 5 in the SKILL.md / README tunables tables.
- [x] Tests: every provider's review prompt carries the coach/blocking rules.
- [x] Tests: `--round` renders runner metadata; default round is 1.
- [x] Independent plan review via the runner (max 5 rounds; stop when only low findings remain), logged.
- [x] Independent code inspection via the candidate runner (max 5 rounds; same stop rule), logged. (3 rounds; final verdict REVISE; stopped by the user's merge decision; round-3 fixes not re-inspected — see the review log's Stop decision.)
- [x] Commit on `agent/LOC-116` after the user confirms; the user then asked for a merge to main and a push to GitHub.

## Acceptance Criteria

- [x] `python scripts/validate.py` passes.
- [x] `python -m unittest discover -s tests -v` passes.
- [x] A review JSON with only low findings and verdict APPROVED validates.
- [x] A review JSON missing a new field is rejected by `validate_review`.
- [x] A legacy approved record without the new fields passes `check_approval`.
- [x] No tunables table still documents 20 for `MAX_ROUNDS` or `MAX_INSPECTION_ROUNDS`.

## Verification

- [x] Run `python scripts/validate.py`.
- [x] Run `python -m unittest discover -s tests -v`.
- [x] `grep -rn "MAX_ROUNDS\|MAX_INSPECTION_ROUNDS" skills README.md` shows 5.
- [x] Live Codex: the candidate runner's inspection completes with the new schema (proves Codex strict acceptance).
- [x] Live Claude: `claude -p --json-schema` with the new schema returns a schema-valid object (null `give_up_check` accepted).
- [x] Live agy schema acceptance: run if installed and opted in; otherwise record as pending with the reason. (N/A — pending: agy 1.5.27 account "not eligible for Antigravity"; recorded in the review log.)
- [x] Live DeepSeek schema acceptance: run if installed and opted in; otherwise record as pending with the reason.

## Rejected / out of scope

- Round-1 finding LOC116-04 (review log inside the checkout changes the inspection snapshot):
  pre-existing behaviour of the default `LOG_FILE` location, not changed by this task; the
  final report names the exact inspected snapshot and plan hash.
- Round-2 LOC116-10 runner-side detection of an omitted prior blocker: the runner does not
  parse host feedback; the host owns carry-forward (documented). Doc part accepted.

## Limitations

- `MAX_FIX_ROUNDS` stays at 20: the user's decision covers review/inspection caps only, and
  fixes are already bounded by the 5 inspections.
