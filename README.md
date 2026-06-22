# j3-pi

Portable Pi methodology kit. Drop `.pi/` into any project and Pi gets a structured, disciplined development process: spec → features → tasks → code → tests.

**Core rule:** no code without a task, no task without a feature, no feature without a spec.

## Requirements

- [Pi](https://pi.dev) coding agent CLI

## Quickstart

```bash
git clone https://github.com/pitosalas/j3-pi.git
cp -r j3-pi/.pi/ myproject/.pi/
```

Open your project in Pi and say: **"bootstrap this project"** (or type `/bootstrap`)

Pi scaffolds the folder structure, generates starter files, and blocks you from writing code until a spec and feature exist.

## What's in `.pi/`

| Path | Purpose |
|------|---------|
| `skills/bootstrap/SKILL.md` | Scaffold instructions — run once on a new project |
| `skills/process/SKILL.md` | Workflow rules: spec → feature → task → code → test |
| `skills/style-guide/SKILL.md` | Python coding standards, style rules, review checklist (v3.2) |
| `skills/literate/SKILL.md` | Generates literate-program Markdown walkthroughs of source files |
| `prompts/start.md` | `/start` — orients Pi at session start |
| `prompts/checkpoint.md` | `/checkpoint` — runs tests, updates docs, commits, pushes |
| `prompts/bootstrap.md` | `/bootstrap` — scaffolds a new project |
| `templates/` | Starter files: LICENSE, README, .gitignore, feature/task/issue templates |
| `settings.json` | Pre-approved bash commands |

## Project Structure Created by Bootstrap

```
AGENTS.md                  ← auto-loads skills every session
LICENSE
README.md
.gitignore
run.bash                   ← run the app
01-literate/               ← generated literate-program docs
02-doc/
  spec.md                  ← describe what your app does here
  current.md               ← session handoff: what's in progress
  notes.md                 ← architecture decisions, research, gotchas
03-features/
  notdone/                 ← FNN-slug.md mini-specs
  done/
  deferred/
04-tasks/
  notdone/                 ← TFNN-slug.md task files (NN matches feature)
  done/
  deferred/
05-issues/
  open/                    ← bugs not yet converted to features
  closed/
  deferred/
```

## Workflow

1. Fill `02-doc/spec.md` — describe the app
2. Create feature file `03-features/notdone/F01-slug.md`
3. Create task file `04-tasks/notdone/TF01-slug.md` (NN matches feature)
4. Write code, write tests task by task
5. `/checkpoint` — review, commit, push
6. When all tasks done → move task file to `done/`, move feature file to `done/`

## Naming Conventions

- Features: `FNN-slug.md` (e.g. `F01-add-auth.md`)
- Tasks: `TFNN-slug.md` where `NN` matches the feature (e.g. `TF01-add-auth.md`)

## Prompt Templates (Slash Commands)

| Command | What it does |
|---------|-------------|
| `/start` | Reads current status, open features, open tasks — orients Pi at session start |
| `/checkpoint` | Runs tests, regenerates literate docs, commits, pushes |
| `/bootstrap` | Scaffolds a new project (first-time setup) |

## Skills (On-Demand Rules)

| Skill | What it does |
|-------|-------------|
| `/skill:process` | Workflow enforcement rules |
| `/skill:style-guide` | Code review checklist |
| `/skill:literate` | Literate programming doc generator |
| `/skill:bootstrap` | Full scaffold instructions |

## How Pi Differs from Claude Code

| Concept | Claude Code (j3) | Pi (j3-pi) |
|---------|-----------------|------------|
| Context file | `CLAUDE.md` | `AGENTS.md` (Pi loads both) |
| Slash commands | `.claude/commands/*.md` | `.pi/prompts/*.md` |
| Rule/process files | `.claude/process.md` etc. | `.pi/skills/*/SKILL.md` |
| Settings | `.claude/settings.json` | `.pi/settings.json` |
| Templates | `.claude/templates/` | `.pi/templates/` |

## Propagating Updates to Child Projects

Projects that copy `.pi/` from j3-pi will drift over time. When j3-pi changes, sync:

```bash
cp j3-pi/.pi/skills/style-guide/SKILL.md myproject/.pi/skills/style-guide/SKILL.md
cp j3-pi/.pi/skills/process/SKILL.md myproject/.pi/skills/process/SKILL.md
cp j3-pi/.pi/templates/feature-template.md myproject/.pi/templates/feature-template.md
cp j3-pi/.pi/templates/task_template.md myproject/.pi/templates/task_template.md
```

## License

MIT — see [LICENSE](LICENSE)
