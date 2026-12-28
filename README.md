# prompt-pipeline

Version 4 includes two skills and a retrospective procedure.

- **prompt-pipeline** selects light, standard or critical verification based on the consequences of a mistake. Standard and critical work include a review handoff.
- **deep-review** independently checks changes, user impact, specification coverage and test integrity. Select a PR, branch, revision range or local snapshot.
- **retro** runs through prompt-pipeline. It uses the handoff and review evidence to propose improvements for approval.

## Install

```
/plugin install prompt-pipeline --marketplace Omari04Brockington/prompt-pipeline
```

Or in two steps:

```
/plugin marketplace add Omari04Brockington/prompt-pipeline
/plugin install prompt-pipeline@omari-skills
```

## Use in Claude Code

```
/prompt-pipeline:prompt-pipeline <request>
/prompt-pipeline:deep-review pr=<number>
/prompt-pipeline:prompt-pipeline retro run=<id>
```

Start a fresh session for review. Keep the companion file `retro.md` beside the prompt-pipeline skill when installing manually.

## License

MIT - see [LICENSE](./LICENSE).
