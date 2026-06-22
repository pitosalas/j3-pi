---
name: bootstrap
description: Scaffold a new project using the j3-pi methodology. Use when asked to bootstrap or initialize a new project. Creates the full folder structure, AGENTS.md, and starter files.
---

# Bootstrap Scaffold

When asked to bootstrap a new project, assume you are inside the directory of the target. Verify the `.pi/` folder is present and correct. Then create the following files and folders exactly as specified below.

## Folder Structure to Create

```
LICENSE
README.md
.gitignore
AGENTS.md
01-literate/
02-doc/
  spec.md
  current.md
  notes.md
03-features/
  notdone/
  done/
  deferred/
  template.md
04-tasks/
  notdone/
  done/
  deferred/
  template.md
05-issues/
  open/
  closed/
  deferred/
  template.md
run.bash
```

### LICENSE
Copy from `.pi/templates/LICENSE.template` and replace `<YEAR>` and `<AUTHOR NAME>`.

### README.md
Copy from `.pi/templates/README.md.template` and replace `<APP NAME>` and other placeholders.

### .gitignore
Copy from `.pi/templates/.gitignore.template` as-is.

### AGENTS.md
```markdown
# AGENTS.md

This file provides guidance to Pi when working with code in this repository.

Read and always follow all rules in the `.pi/skills/` folder:
- `/skill:process` — development workflow and feature/task tracking rules
- `/skill:style-guide` — coding standards, style rules, and review checklist
- `02-doc/current.md` — session handoff and current status
- `02-doc/notes.md` — semi-permanent project notes

We are developing an app called <APP NAME>. Literate docs are in `01-literate/`,
project docs are in `02-doc/`, features are in `03-features/`, tasks are in
`04-tasks/`, issues are in `05-issues/`, and the spec is in `02-doc/spec.md`.
```

### 03-features/template.md
Copy from `.pi/templates/feature-template.md`.

### 04-tasks/template.md
Copy from `.pi/templates/task_template.md`.

### 05-issues/template.md
Copy from `.pi/templates/issue_template.md`.

### run.bash
```bash
#!/usr/bin/env bash
uv run streamlit run src/app.py
```
Then run: `chmod +x run.bash`

## After Scaffolding

Prompt the user to:
1. Fill in `02-doc/spec.md` with the app description
2. Initialize `02-doc/current.md` as the session handoff file
3. Add any durable architecture notes to `02-doc/notes.md`
4. Replace `<APP NAME>` in `AGENTS.md`, `README.md`, and `LICENSE` with the actual app name, author, and year
5. Define the first feature and matching task file before writing any code
