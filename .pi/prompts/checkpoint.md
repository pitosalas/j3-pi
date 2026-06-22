---
description: Run tests, update docs, commit and push
---
Run a full checkpoint in this order:

1. Run all tests with `uv run pytest`
2. Update `02-doc/current.md` with your latest context
3. Apply `/skill:style-guide` — review changed files against the checklist
4. Regenerate literate docs for any changed Python modules using `/skill:literate`, saving results to `01-literate/`
5. Create a commit with a descriptive message
6. Push to GitHub
