# Retro

Use from `/prompt-pipeline:prompt-pipeline retro run=<id>`, `retro pr=<n>` or `retro branch=<name>` after a review. This companion file also defines the build handoff. When the builder consults it for the record format, do not start a retro.

Learn from observed failures. Keep the product, installed tools and standing instructions unchanged until the user accepts a specific proposal. A retro can succeed with zero proposals.

## 1. Locate one run

Prefer the supplied run ID. Otherwise match repository plus PR or branch, then the reviewed revision and date. Support legacy IDs such as `owner/name#123` by exact lookup in the ledger. Never use a legacy ID or user-supplied selector as a filesystem path. For file lookup accept a single safe ID matching `^[A-Za-z0-9][A-Za-z0-9_-]{0,95}$`. If several runs match, ask which one.

Use the current review, original issue, scoped handoff, initial candidate, reviewed revision, verified fixes and subsequent user observations. If a fresh session lacks review evidence, retrieve the authorized review or ask for it. Never convert an unavailable review into zero findings. Reconstruct only supported fields and mark `reconstructed: true`. Keep unknown metrics null.

If the user disabled persistence, work in the session only and give a compact report. Never manufacture or backfill a review.

## 2. Private handoff and ledger

Use `~/.claude/prompt-pipeline/` outside the target project. Keep secrets, private source excerpts, raw customer data, credential-bearing URLs and unnecessary personal data out of the ledger, proposals and wiki. Use sanitized examples and local references. Respect project isolation. Keep rejected proposals and evidence private.

- `runs/<id>/handoff.md` holds the goal, authoritative issue references, approved scope, decisions, numbered criteria, anonymized before/after evidence, changes to tests, remaining gaps and reproduction steps. Reference the exact base and candidate. Use a stable fingerprint of scoped paths and contents for a dirty snapshot. Include new files, renamed paths and deletions. Do not save raw diffs in the ledger.
- `ledger.jsonl` contains append-only JSON objects, one per line. Preserve old fields and older records. Add fields without rewriting history. Use an exclusive local write lock or serialized writer for concurrent updates. Detect a repeated event before appending. Never silently truncate corrupt input. Report malformed entries and exclude them from trend calculations.
- `lessons.md` holds at most 20 accepted rules per scope, global or per project. Keep permanent unique IDs, rule, rationale, sources, state and review condition.
- `proposals/` holds dated, uniquely named suggestions with source IDs, exact proposed edits, confirmation status and how to measure success. Never overwrite an earlier decision.
- An optional `config.json` may designate an authorized private wiki. A configured location alone does not authorize publishing or cross-project transfers.

### Dirty snapshot handoff

List the base commit, current HEAD and the union of paths touched by the task, including any uncommitted test files. For each path record the project-relative path, kind, executable bit if relevant and a Git blob ID of the actual final bytes using `git hash-object --no-filters -- <path>` for regular files. Record deletions as absent and symlinks by their link text without following them. Include both sides of a rename. Keep the list sorted and local. Preserve starting IDs for pre-existing edits. Never include secrets or file contents. If any required path cannot be represented safely, record the limit. The reviewer recomputes this list, checks for additional scoped changes and investigates differences before reusing verification. A manifest establishes snapshot identity only. It cannot recover missing file contents.

### Record contract

Use one immutable `run` across stages. Generate an opaque safe ID for a new build. Include `schema: 2` and a unique `eventId`. Deduplicate by run, stage, reviewed candidate and review revision or decision key as applicable. Check inside the write lock. Reprocessing the same review produces no extra finding or proposal. Record materially new evidence as a linked event, never as a second independent run.

These are illustrative JSONL records. Replace every example value with an observation. A null SHA requires a precise snapshot reference when known. Keep `risky` for older readers. Use `true` for Critical mode.

```jsonl
{"schema":2,"eventId":"r17-h1","run":"r17","stage":"handed-off","date":"2026-12-27","repo":"owner/project","pr":17,"branch":"fix-total","base_ref":"BASE","head_sha":"HEAD","snapshot":null,"mode":"critical","risky":true,"goal":"Reconcile corrected totals","budget":{"add":40,"del":5,"files":3},"actual":{"add":38,"del":4,"files":3},"loops":1,"loop_stop":"green","blind_tests":{"total":2,"red_on_base":1,"survived_mutation":0},"test_changes":0,"not_verified":["C4"],"lessons_applied":["L3"]}
{"schema":2,"eventId":"r17-r1","run":"r17","stage":"retro","date":"2026-12-27","repo":"owner/project","reviewed":"HEAD","fixed":"FIX","verdict":"Fix before merging","open_checks":["C4"],"findings":[{"id":"F1","severity":"high","class":"edge-case","mechanism":"duplicate-row-counted","summary":"Repeated input inflated the total","should_have_caught":"test","why_missed":"check-too-weak","lesson":null,"disposition":"fixed","proof":"duplicate-ID test passed on FIX"}],"fix_lines":{"add":6,"del":1},"proposals":[{"file":"20261227-r17-duplicate.md","key":"project:test:duplicate-row-counted"}]}
{"schema":2,"eventId":"r17-d1","run":"r17","stage":"decided","date":"2026-12-27","repo":"owner/project","decisions":[{"key":"project:test:duplicate-row-counted","decision":"accepted","application":"pending"}]}
```

At handoff, `blind_tests` is null when no independent tests ran. Use zero only for measured counts. Record surviving mutations separately from inconclusive attempts. If no PR or commit exists, use null and retain the local run ID. The original handoff always refers to the pre-review candidate.

## 3. Separate defects from missing evidence

For every material concern identify the trigger, observed effect, first stage able to catch it and the eventual disposition. Compare only attributable changes between the reviewed and fixed snapshots. A new commit alone proves no fix.

- **Confirmed defect.** Classify and retain the evidence that confirms the failure. Use `fixed`, `open`, `deferred` or `disputed` with proof. A fix needs a check on the corrected candidate.
- **Verification gap.** Record skipped tests, missing environment, stale source, unavailable independent review or unresolved high-impact hypotheses in `open_checks`. Record a verified process failure separately if a gate incorrectly passed. Keep suspected product defects out of confirmed counts.
- **Product feedback.** Capture observable confusion, abandonment or an incorrect decision with the relevant workflow. Label the observation separately from a proposed explanation.
- **Dismissed.** A disproved concern can improve review precision. Never count it as a shipped defect.

Use the existing classes `bloat`, `fake-test`, `missed-caller`, `wrong-layer`, `spec-gap`, `edge-case`, `security`, `ux`, `convention` or `other`. Add a short stable mechanism, such as `stale-approval-accepted`. Choose the earliest relevant stage from `scout`, `grill`, `pin`, `build`, `test`, `loop`, `verify`, `clean` or `review`. Use `no-rule`, `rule-ignored` or `check-too-weak` where supported. If evidence is insufficient, leave the cause unknown. A lesson ID in a plan proves it was referenced, not followed.

## 4. Choose the smallest effective intervention

Prefer, in order, a focused failing regression, an enforced invariant at the correct boundary, an automatic discovery or CI check, and then a durable instruction. Choose the layer that owns the failure. If a check already prevents recurrence, avoid adding a redundant rule. Record the original failure and one observable way the proposed change could fail.

- Group by project, mechanism and stage across distinct runs. Two unrelated findings sharing a broad class do not establish recurrence. Count a reopened run only once.
- Propose a focused regression for one verified defect when useful. Consider a new standing rule after two distinct matching runs, or one confirmed High or Critical incident. Mark single-incident rules provisional.
- Reword an existing rule after two confirmed misses of the same mechanism despite its use. Prefer making the decision executable. A recurring process weakness can justify a targeted edit to the responsible section.
- Confirm a provisional rule after another independent matching case. After five relevant runs without supporting evidence, review it for retirement. Consider inactive rules after ten relevant runs with no use or citation. Never remove a protection solely because it worked. At capacity, propose a replacement explicitly. Retain the old rule until approved.
- Keep project lessons local. A global proposal needs independent supporting examples across projects and explicit permission. Never carry private examples between projects.
- Respect previous rejections. Reopen only when new material evidence changes the case. Cite what changed.

Use a stable proposal key consisting of scope, stage and mechanism. Include evidence IDs, proposed before/after text or test, expected benefit, possible burden, validation method and rollback. Avoid duplicating an open proposal. Append the retro event after preparing the evidence and proposal list.

## 5. Decide, validate and report

Present up to four actionable proposals at once. Offer accept, reject or defer individually, using plain questions if no choice tool exists. An unanswered suggestion is pending. Record explicit choices. Distinguish approval from application. A decision about a proposed rule does not authorize unrelated code changes, publishing or deployment.

Apply accepted lessons only in the approved scope. For a tooling edit, use a separate branch of the user's authorized plugin source when permitted. Leave the installed cache untouched. Test the change against the original case, a nearby variation and a clean control. Compare behavior before and after. If unable to validate, mark the edit unverified. Record later application or reversal as a new linked event. Update a private wiki only on explicit permission and with sanitized accepted lessons.

Report reviewed revision, verified fixes, outstanding checks and the next high-value action. For up to ten recent comparable runs show sample size, repeated mechanisms, verified escapes, incomplete checks, surviving mutations and review effort where measured. State denominators, omit unsupported percentages and separate modes. Do not infer improvement from fewer reviews or declare release readiness from a retro. A quiet run can end with “No standing rule proposed.”
