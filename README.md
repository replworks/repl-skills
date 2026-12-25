# repl-skills

Agent Skills for [REPL Works](https://www.repl.net) projects.

| Skill               | Does                                                                     |
| ------------------- | ------------------------------------------------------------------------ |
| `repl-product-spec` | Generates PRODUCT_SPEC.md from product information.                      |
| `repl-tech-stack`   | Generates TECH_STACK.md: languages, libraries, and constraints.          |
| `repl-architecture` | Generates ARCHITECTURE.md: components, responsibilities, and data flows. |
| `repl-tasks`        | Generates TASKS.md: ordered, verifiable tasks.                           |
| `repl-auto-run`     | Runs the tasks in TASKS.md according to AGENTS.md.                       |

The skills expect a project created with [`repl init`](https://github.com/replworks/repl-cli).

## Claude Code

```bash
claude plugin marketplace add replworks/repl-skills
```

```bash
claude plugin install repl@repl-skills
```

Skills are invoked with the plugin name, for example `/repl:repl-tasks`.

Update:

```bash
claude plugin marketplace update repl-skills
```

```bash
claude plugin update repl@repl-skills
```

To update automatically, turn on auto-update for `repl-skills` in `/plugin` > Marketplaces.

## Other agents

Install for Codex, Cursor, and other agents with the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add replworks/repl-skills -g
```

Update:

```bash
npx skills update -g
```

## Releasing

The plugin sets no `version`, so every commit on `main` is an update. Merge to `main` only what is ready to ship.
