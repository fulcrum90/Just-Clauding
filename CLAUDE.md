# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

**Just Clauding** is a personal playground repo where web-based mini-games and experiments are built using vanilla HTML, CSS, and JavaScript. No frameworks, no build tools — every project is a single self-contained `.html` file that runs by opening it directly in a browser.

Current projects:
- `tictactoe.html` — 2-player and vs-CPU Tic Tac Toe game with score tracking and win animations

## Git Workflow (Always Follow This)

After every file creation or modification, immediately commit and push to GitHub without asking the user for confirmation. Use clean, specific commit messages that describe what changed and why.

```bash
git add <file>
git commit -m "Descriptive message explaining the change"
git push
```

- Never skip committing after a change
- Never ask the user whether to commit — just do it
- Commit messages should be concise but meaningful (not "update file")

## Repository

GitHub: https://github.com/fulcrum90/Just-Clauding
Branch: `master`
Remote: `origin`

## Architecture

Each project is a **single self-contained HTML file** with inline `<style>` and `<script>`. There are no dependencies, no package.json, no bundler, and no server. Open any file directly in a browser on Windows with:

```bash
start <filename>.html
```
