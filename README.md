# claude-code-skills (DEPRECATED)

> **⚠️ This repository is deprecated.**
>
> The `github-code-review-batch` skill has been migrated to the **[zima-blue-cli](https://github.com/zhuxixi/zima-blue-cli)** Claude Code marketplace as part of the `pr-automation` plugin.
>
> All future development happens there. This repo is preserved for git history only — no new commits will be made here.

## Migration

If you previously installed this skill manually (e.g., copied to `~/.claude/skills/`), switch to the marketplace install:

```
/plugin marketplace add zhuxixi/zima-blue-cli
/plugin install pr-automation@zima-blue
```

The skill behavior, trigger phrases (`batch review pr` / `review pr batch` / `scheduled review pr`), and PR-comment metadata contract are unchanged — the migration is byte-identical.

## What's here (frozen)

- `github-code-review-batch/` — last canonical version (commit `af3702c`, "refactor: apply progressive disclosure"). 1 main + 5 references + 4 scripts, 10 files total.

## Why the move

The skill is driven by the [zima daemon](https://github.com/zhuxixi/zima-blue-cli) scheduler. Co-locating it with zima reduces drift between the daemon's external contract (literal trigger phrases, PR-comment metadata schema) and the skill that fulfils it. Future PR-automation skills (e.g., `pr-monitor`) will land in the same `pr-automation` plugin under the new marketplace.

## License

MIT (unchanged)
