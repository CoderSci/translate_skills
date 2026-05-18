---
name: article-reviewer-improve
description: Run the local Article Reviewer npm command to improve Markdown files in place. Use when the user asks to improve, polish, refine, or rewrite one Markdown file or all top-level .md files in a folder using npm run improve:file from tools/article-reviewer.
---

# Article Reviewer Markdown Improve

## Purpose

Use the local Article Reviewer CLI to improve Markdown files in place:

```bash
npm run improve:file -- <file-or-folder>
```

The command edits target Markdown files directly and creates a sibling `.bak` backup before overwriting each file.

## When To Use

Use this skill when the user asks to:

- Improve one local Markdown file with Article Reviewer.
- Improve all top-level `.md` files in a folder.
- Run `npm run improve:file -- ...`.
- Polish or refine Markdown files with the existing `tools/article-reviewer` workflow instead of manually editing prose.

## Required Approval Preflight

Before running the command on real user content, tell the user clearly that this workflow sends the target Markdown contents to the configured external Article Reviewer AI provider, currently OpenRouter, for rewriting.

If the user has not already explicitly approved that data export in the current request, stop and ask for approval before running the command. Use direct wording like:

```text
This will send the Markdown contents under <target> to OpenRouter for rewriting. Please explicitly approve that data export before I run it.
```

Only proceed once the user explicitly approves sending the file or folder contents to OpenRouter. A request to "improve this file" or invocation of this skill is not, by itself, enough approval for external data export.

## Workflow

1. Identify the repository root. In this project it is usually `/Users/hanson/Documents/lightcoder`.
2. Confirm the Article Reviewer package exists at `tools/article-reviewer/package.json` and has the `improve:file` script.
3. Run the Required Approval Preflight above before executing the command on real content.
4. Convert the user target to a path that is valid from `tools/article-reviewer`.
   - For a repo-root target like `books/example.md`, use `../../books/example.md`.
   - For an absolute path, either pass the absolute path or convert it to a relative path from `tools/article-reviewer`.
5. Run the command from `tools/article-reviewer`:

```bash
npm run improve:file -- ../../books/example.md
```

or:

```bash
npm run improve:file -- ../../books/some-folder
```

6. Watch the command output. It should report found Markdown files, processed chunks, saved files, and `.bak` backup paths.
7. If sandboxed execution fails with `fetch failed` or another likely network error, rerun the same `npm run improve:file` command with escalated permission and a concise justification that references the user's explicit OpenRouter data-export approval.
8. If the command fails for any other reason, report the exact failure and do not manually patch around partial results unless the user asks.
9. Only after the full command completes without error, delete the `.bak` backup files created by that successful run. Use the command output and target scope to identify only those sibling `filename.md.bak` files; do not delete backups from failed or partial runs.
10. After success and backup cleanup, summarize the files improved and mention that the successful-run `.bak` files were removed.

## Command Semantics

- File input must be a `.md` file.
- Folder input processes only top-level `.md` files in that folder, sorted by filename.
- Empty files fail.
- The script stops on the first failed file.
- Each successful file replacement is written through a temporary file and backed up to `filename.md.bak`.
- Successful-run `.bak` files should be treated as temporary safety files and cleaned up after the entire approved command finishes without error.

## Operational Notes

- This command calls the configured Article Reviewer AI provider, so network access may be required.
- The current implementation sends file contents to OpenRouter. Treat that as external data export and require explicit user approval first.
- If sandboxed execution fails due to network restrictions after approval, rerun the same `npm run improve:file` command with escalated permission and a concise justification.
- Do not start a dev server for this workflow.
- Do not run the command from the repo root; the `improve:file` script is in `tools/article-reviewer`.
