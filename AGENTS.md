# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** — it contains 28 Markdown files with AI/ML interview preparation Q&A content and a `Next.txt` progress tracker. There is no application code, no dependencies, no build system, no tests, and no CI/CD pipeline.

### Key facts

- **No package manager or dependencies**: No `package.json`, `requirements.txt`, `pyproject.toml`, or any dependency files exist.
- **No build or test commands**: There are no lint, test, or build steps. Standard `npm test` / `pytest` / etc. do not apply.
- **No services to start**: There is no backend, frontend, or database.
- **Content structure**: All `.md` files are at the repo root, each covering a specific AI/ML topic (Prompt Engineering, RAG, LangChain, PyTorch, etc.). File naming follows the pattern `##_Topic_Name_QA.md`.

### Viewing the content

To browse the files locally with a web UI, use Python's built-in HTTP server:

```sh
python3 -m http.server 6419 --directory /workspace
```

Then open `http://localhost:6419/` in a browser.
