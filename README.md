# Agent Skills

A curated collection of reusable agent skills organized as flat top-level directories. Each skill is self-contained and follows the standard `SKILL.md` frontmatter format.

## Skills

| Skill | Description |
|---|---|
| [`deep-citation`](./deep-citation/SKILL.md) | Research and enrich long-form essays with verified references, counterpoints, and primary sources from a curated pool of original essayists before expanding to broad web search. |

## Usage

Copy any skill directory (or symlink it) into your agent's skills folder (for example `~/.agents/skills/<skill-name>/`), or install directly with your skills CLI:

```bash
npx skills add gusye1234/skills
```

## Contributing

Each skill lives in its own top-level folder containing a `SKILL.md` file with YAML frontmatter (`name`, `description`) and optional `references/`, `scripts/`, or `examples/` subdirectories.
