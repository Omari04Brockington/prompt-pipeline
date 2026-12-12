# Retro

Runs as `retro pr=<n>` (or `retro branch=<name>`) at the end of the session that
reviewed and fixed a pipeline pull request, so the review output is in context. It
turns what the review caught into evidence, and evidence into proposals. It changes
nothing the user has not accepted.

## The ledger

`~/.claude/prompt-pipeline/`, outside every repo:

- `ledger.jsonl`: **append-only**. One JSON object per line, never edited or deleted.
  Each later stage of a run appends a new line with the same `run`.
- `lessons.md`: the curated rules Pin reads. At most **20 per scope** (`global`, and one
  section per repo). Each line: `- [L<id>] <rule, stated as what to do> - why: <one
  line> - runs: <run ids>`, plus `(provisional)` when it rests on one run. A new id is
  the highest id ever used + 1; ids are never reused.
- `proposals/<date>-<slug>.md`: one file per proposal, kept after a decision.
- `config.json` *(optional)*: `{"wiki_root": "<absolute path>"}` pointing to an LLM wiki
  vault (`wiki/index.md`, `wiki/log.md`, `wiki/engineering/`) for compounding synthesis
  beyond the 20-rule `lessons.md` cap.

`repo` is the GitHub `owner/name`, or the folder name outside GitHub. The run id is
`<repo>#<pr or branch>`. The retro finds its run by `repo` plus `pr` or `branch`.

`class` takes one value: `bloat`, `fake-test`, `missed-caller`, `wrong-layer`,
`spec-gap`, `edge-case`, `security`, `ux`, `convention`, `other`.

Handed-off record (pipeline step 8):

```json
{"run": "owner/name#123", "stage": "handed-off", "date": "yyyy-mm-dd",
 "repo": "owner/name", "pr": 123, "branch": "<name>", "base_ref": "<sha>",
 "head_sha": "<sha>", "goal": "<one line>", "risky": false,
 "budget": {"add": 0, "del": 0, "files": 0}, "actual": {"add": 0, "del": 0, "files": 0},
 "loops": 0, "loop_stop": "green|cap|no-new-evidence",
 "blind_tests": {"total": 0, "red_on_base": 0, "survived_mutation": 0},
 "test_changes": 0, "not_verified": [], "lessons_applied": ["L3"]}
```

Retro record:

```json
{"run": "owner/name#123", "stage": "retro", "date": "yyyy-mm-dd",
 "findings": [{"severity": "critical|high|medium|low", "class": "bloat",
   "summary": "<one line>",
   "should_have_caught": "scout|grill|pin|build|test|loop|verify|clean",
   "why_missed": "no-rule|rule-ignored|check-too-weak", "lesson": "L3|null"}],
 "fix_lines": {"add": 0, "del": 0},
 "proposals": [{"file": "<name>", "key": "<kind>:<lesson id or step>:<class>"}]}
```

Decided record:

```json
{"run": "owner/name#123", "stage": "decided", "date": "yyyy-mm-dd",
 "decisions": [{"key": "<same key>", "decision": "accepted|rejected"}]}
```

Counts and trends come from reading the ledger, so they live in one place.

## Steps

1. **Gather.** The review findings from this session (or the pull request's review
   comments), the fixes (`git diff <head_sha>..HEAD`), and the run's `handed-off`
   record. If the record is missing, rebuild what you can from the pull request
   description and mark it `"reconstructed": true`.
2. **Classify** every material finding: `class`, the earliest step that should have
   caught it, and why it slipped. A finding that a lesson in `lessons_applied` should
   have prevented is `rule-ignored`: a signal about wording, not a missing rule.
3. **Append** the retro record.
4. **Propose**, from the whole ledger, not this run alone:
   - **New lesson** when one `class` appears in 2 or more runs, or once at critical or
     high severity. A lesson from one run is `(provisional)`; the next retro in that
     scope that sees the class again confirms it, and one that runs 5 times without it
     drops it.
   - **Reworded lesson** when a lesson is `rule-ignored` in 2 or more runs. Sharpen the
     words or turn it into a **Done when** check.
   - **Skill edit** when 2 or more runs have findings at the same `should_have_caught`
     step with `why_missed` of `no-rule` or `check-too-weak`. Quote the current text and
     the replacement.
   - **Retire** a lesson absent from `lessons_applied` and uncited by any finding for the
     last 10 runs in its scope. With fewer than 10 runs in a scope, retire nothing. A
     scope at its cap retires one lesson for each it adds.
   - Skip any proposal whose `key` the ledger shows rejected, unless runs after that
     decision add evidence.

   Each proposal file holds the exact diff, the run ids behind it, and the measure it
   should move (for example: fewer `bloat` findings, actual closer to budget).
5. **Decide.** Show the proposals with `AskUserQuestion`, at most 4 per call, accept or
   reject each. Apply accepted lesson changes to `lessons.md`. Apply accepted skill
   edits to a clone of the plugin source repo (`Omari04Brockington/prompt-pipeline`) on
   a new branch, never to the installed plugin cache; when the repo has an eval set,
   run it through `anthropic-skills:skill-creator` and show before and after. Commit or
   push only as the user allows. Append the decided record.
   - **Wiki sync (optional):** When `config.json` sets `wiki_root` and
     `<wiki_root>/wiki/index.md` exists, synthesize the run's accepted or retired
     lessons and key failure patterns into
     `<wiki_root>/wiki/engineering/prompt-pipeline-retros.md` (linking relevant pages
     under `<wiki_root>/wiki/projects/`), update `<wiki_root>/wiki/index.md`, and append
     a dated `retro` entry to `<wiki_root>/wiki/log.md`. Keep `lessons.md` terse; put
     full failure scenarios, cross-run patterns, and retired lessons in the wiki.
6. **Report** the trend over the last 10 runs: actual versus budget, loops per run,
   findings per run grouped by `class` and by `should_have_caught`, and blind tests
   that survived mutation. One short table, then the accepted changes.

Done when the retro and decided records are appended and the trend is reported.
