---
name: prompt-pipeline
description: Builds features, refactors, migrations, and non-trivial bug fixes end to end as a graph - scout, grill, pin a plan, fork into a build branch and a blind test branch, merge them in a bounded loop, verify in the running app, clean, hand off to a fresh-session review, then run a retro that proposes improvements to this skill. Also runs the retro alone with `retro pr=<n>`.
when_to_use: Invoke for a real code change that spans more than a couple of files or is not fully specified, and with `retro` after a pipeline pull request has been reviewed and fixed. Skip for questions, explanations, diagnosis, and one-line edits.
---

# Prompt Pipeline

A graph, not a line. One state file, `pipeline.md`, carries a run. One ledger,
`~/.claude/prompt-pipeline/`, carries what every run taught.

```
Scout -> Grill -> Pin <---------------------------------------+
                   |                                          |
          +--------+--------+                                 |
        Build            Test (blind)                         |
          +--------+--------+                                 |
                 Merge <-> Loop (max 3)                       |
                   |                                          |
          Verify -> Clean -> Handoff                          |
                               |                              |
              (fresh session) Review -> Fix -> Retro ---------+
```

Retro feeds Pin, never Scout. Pin calls Scout again only for a named unknown.

Run silently. Speak only to ask, to report a blocker, or to deliver the result. Write
every user-facing word in ASD-STE100 Simplified Technical English: short sentences,
active voice, one word for one meaning.

Stance for every step that writes code: **lean**. The smallest change that fully meets
**Done when**, in the structure the repo already has. Code nobody asked for goes under
open items in the pull request description, not into the diff.

## 0 - Route

- Args start with `retro`: read [retro.md](retro.md) and run only that.
- A question, explanation, diagnosis without a fix, or small obvious edit: do it
  directly, with verification that fits its size. This skill stops here.
- Otherwise run the graph from step 1.

## 1 - Scout

Find what already exists before anything is designed. Stop at the first level that
answers the need:

1. **This repo**: code, helpers, patterns, past attempts. Delegate to one `Explore`
   agent so file dumps stay out of the main context. Ask for a brief under 40 lines with
   `path:line` references, the governing instruction files, the CI checks and how to run
   them, and what is built versus placeholder versus only documented.
2. **Its dependencies**: features of the libraries and frameworks it already uses.
3. **The outside world**: launch `researcher` agents, one per independent question, at
   most three, in parallel. Give each the problem, the stack and versions, and ask for
   candidate approaches, a recommendation, pitfalls, and dated primary sources.

Skip level 3 for work with no outside parallel (renames, repo-specific glue) and say
so in one line. If the request is too vague to search, ask at most two framing
questions first.

Done when every level you reached has a written brief and the options are listed.

## 2 - Grill

Invoke `mattpocock-skills:grilling` with the scout brief. Ask only real unknowns:
choices between the scouted options, scope, and how to tell it worked. Anchor each
question in evidence (`path:line` or a dated source). When the goal is a look or a flow
that is hard to describe, build a throwaway with `mattpocock-skills:prototype` and let
the user react.

Skip when the user says so, or when the request already names the outcome, the scope,
and the proof. Say so in one line.

Done when no outcome-changing decision is open.

## 3 - Pin

Create `pipeline.md` in the session scratchpad, outside the target, never committed:

- **Goal**: what the user gets, one or two sentences.
- **Prior art**: what the scout found, the approach chosen, why. Link sources.
- **Decisions**: one line each, with the rejected option where it matters.
- **Out of scope**.
- **Lessons applied**: each line from the ledger's `lessons.md` (global and this repo)
  that bears on this run, and how the plan honours it. When
  `~/.claude/prompt-pipeline/config.json` sets `wiki_root`, also check
  `<wiki_root>/wiki/index.md` for matching project, decision, or engineering pages
  (such as `prompt-pipeline-retros.md`) and cite any guardrails applied.
- **Budget**: non-test lines added, lines removed, and files touched, each with a
  one-line reason. A lean change usually removes code too. Locked once the plan check
  is done; only the user changes it after that.
- **Build order**: files to touch and the sequence. List the Build-owned files and the
  Test-owned files separately; no file is owned twice.
- **Test contract**: the public interface the tests call (names and signatures, each
  marked `new` or `existing`), the boundaries that may be faked (network, clock,
  third-party services), the setup and test commands, and one example test file.
- **Reproduction**: bug fixes only. The exact user-level steps and what they show now.
- **Done when**: each observable thing that must be true, one per line, with the
  command, test, or app check that proves it, and slots for before and after. Mark
  each line `change` (red before, green after) or `preserve` (green before and after,
  for behaviour a refactor or migration must keep).
- **Start point**: absolute target path and `base_ref` (a SHA, or `none` outside git).
- **risky**: `yes` if the work touches logins or permissions, secrets, migrations,
  deployment, money or client-facing financial output, or anything hard to undo.
- **Loop log** and **Progress**: empty for now.

Write it so an agent with no memory of the conversation can build from it alone.
Update it first whenever a decision changes.

**Plan check.** Give one `general-purpose` agent only `pipeline.md` and the repo path.
Ask it for missed callers, wrong assumptions, unprovable **Done when** lines, file
ownership collisions, and a **Budget** that looks too large or too small for the Goal.
Fold accepted fixes in; return to step 2 only for a decision it reopens.

**Gate.** Always show the user a one-line summary: Goal and Budget. When `risky: yes`,
or when the user asked for approval, also show Decisions and Build order and wait for
an explicit go. Otherwise continue.

**Red first.** Run every command and app check in **Done when** on `base_ref` and record
the "before" result (test-backed lines go red in step 4). A `change` check that already
passes proves nothing: rewrite it until it is red for the right reason. A `preserve`
check must be green now. For a bug fix, run the **Reproduction** and see the bug. If it
does not appear, stop and find the real problem before building.

Leave the user's uncommitted changes alone. If your edits would land on them, ask.

## 4 - Fork

Start both branches in one message so they run in parallel.

**Build** (you, the lead). Implement the **Build order** files, lean. Build design-heavy
and `risky: yes` work yourself; hand bulk mechanical edits to a Sonnet subagent with the
state file path and the repo's instructions. Run the repo's formatter, linter, and type
checker as you go.

**Test** (one Sonnet `general-purpose` agent with `isolation: "worktree"`). It is
**blind**: its brief holds only Goal, Out of scope, Test contract, Done when,
Reproduction, `base_ref`, and the Test-owned file list, never the conversation or the
Build diff. Its rules:

- First `git checkout -b pipeline-tests <base_ref>` and confirm `git rev-parse HEAD`
  equals `base_ref`. Run the setup commands, then one existing passing test, so a red
  result can only come from the behaviour.
- One or more tests per `change` and `preserve` line, each naming the line it proves.
- Call the system under test through the Test contract interface. Fake only the
  boundaries the contract lists.
- Run every new test on `base_ref`. A `change` test must be red because the behaviour
  is missing; an import or attribute error on a symbol the contract marks `new` counts,
  any other error does not. A `preserve` test must be green. Report the output per test.
- Write only the Test-owned files. Commit them and return the commit SHA, the file
  list, and the lines it could not cover.

Done when Build compiles and lints, and the Test agent has returned its commit. Each
line it could not cover gets an app check in step 6 or goes back to step 3.

## 5 - Merge and loop

Bring the tests into the build tree (`git checkout <test-sha> -- <test-owned files>`),
then remove the Test worktree. Reject any new test that fakes something outside the
contract's boundaries (grep for mocks and patches) and send it back to a blind Test
agent. Run the full **Done when** set and the repo's own test suite.

Tests are the referee, so the Build side works only on Build-owned files. When a test
looks wrong, it is a question about the spec: record it in the **Loop log**, amend that
**Done when** line in step 3, and have a fresh blind Test agent rewrite the test, red on
`base_ref` again. The pull request description lists every such change with its reason.

Loop on red:

1. Write the failing check and its output into the **Loop log**.
2. Fix the Build side using that evidence, then re-run.
3. Stop the loop when everything is green, after **3 iterations**, or when an
   iteration produces the same failure as the one before (no new evidence). Before
   stopping on iteration 3 or on a repeated failure, run
   `superpowers:systematic-debugging` once; if still red, report the blocker with the log.

After green:

- **Mutation spot-check.** Revert the Build hunk at the heart of each `change` line and
  run its tests. They must go red. A test that stays green tests nothing: send it back
  to a blind Test agent.
- **Budget check.** When non-test lines added exceed 1.5 x Budget, or files touched
  exceed Budget + 1, run the lean pass in step 7 first, then, if still over, ask the
  user before going on.

## 6 - Verify in the running app

Passing tests are not proof. Invoke `run` and walk every user-facing **Done when** line
through the real interface, capturing screenshots, logs, or responses. For a bug fix,
run the **Reproduction** again and see it gone. For a library or script, call its public
interface from a throwaway script and record the output.

Be picky about what you see and fix what clearly looks wrong nearby. A check you could
not run is "not verified", never a pass. Record every result in `pipeline.md`.

## 7 - Clean

Invoke `deslop` on the diff since `base_ref`, with the lean stance: every line earns its
place against **Done when**, and code removed beats code added. Re-run the checks.

## 8 - Handoff

1. Confirm `git diff <test-sha> HEAD -- <test-owned files>` shows only the logged test
   changes. Commit and push only as the user's instructions allow; otherwise ask.
2. Write the pull request description with `pr-implementation-docs`. Include Goal, Done
   when with before and after results, Decisions as requirements, Budget versus actual,
   the Loop log, every test change made in step 5 with its reason, risks, and open
   items. Leave out your own verdicts.
3. Append a run record to the ledger (format in [retro.md](retro.md)) with
   `stage: handed-off`.
4. Tell the user the next two commands, for one fresh session:
   `/prompt-pipeline:deep-review pr=<n>` (or `branch=<name>`), then, after its fixes,
   `/prompt-pipeline:prompt-pipeline retro pr=<n>` in that same session.
5. Delete `pipeline.md`.

## Done

A run is finished when every `change` line was red before and is green after, every
`preserve` line stayed green, the blind tests passed the mutation spot-check, the app
check passed, `deslop` ran, and the diff is within budget or the user approved the
overrun. Anything less is reported as
unfinished with its blocker. The review and the retro close the loop in a later session.
