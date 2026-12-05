# skills

Claude Code plugins and skills. Each top-level folder is one plugin; `.claude-plugin/marketplace.json` lists them, so the repo works as a plugin marketplace.

| Plugin | What it does |
|---|---|
| [`pr-reviewer`](pr-reviewer/) | Pre-reviews a PR before you open it (one you name, one you were asked to review, or any open PR in a repo you watch): checks it against generic rules (general, architecture, database, concurrency, tests, frontend, ML, Python, TypeScript), the project's profile and the repo's `AGENTS.md`, and drafts the findings as your pending review. |

## Install

In Claude Code:

```
/plugin marketplace add kirkocha1/skills
/plugin install pr-reviewer@kirkocha1-skills
```

Or zip a plugin folder and upload it to claude.ai as a personal plugin.

## pr-reviewer layout

```
pr-reviewer/skills/review-prs/
  SKILL.md        workflow, limits, report format, which rule files to read
  rules/          generic rules, applied to every project
    lang/         language rules (python, typescript)
  projects/       one profile per project: repos, layers, runtime, known AGENTS.md disagreements
```

To add a rule, append it to the right file in `rules/` with the next free ID. To add a project, copy a file in `projects/`; only **Repos** and **Watch** are required.

Which PRs it picks:

- `pre-review owner/repo#123`: that PR, whoever wrote it.
- `pre-review my review queue`: open PRs that ask you for a review, in every profiled repo.
- `pre-review my watched repos`: open PRs picked by each profile's **Watch** line (`requested` or `all`). A PR you already have a review on at its current head commit is skipped, so a scheduled run can repeat safely.
