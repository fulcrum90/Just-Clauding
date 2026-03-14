# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

GitHub: https://github.com/fulcrum90/Just-Clauding

## Git Workflow

Always commit and push to GitHub automatically after creating or modifying files. Use clean, descriptive commit messages. No confirmation needed from the user.

```bash
git add <file>
git commit -m "Short descriptive message"
git push
```

## Project Structure

This is a vanilla web project — no build tools, no package manager, no framework. Everything runs directly in the browser by opening the HTML file.

- `tictactoe.html` — self-contained single-file game (HTML + CSS + JS inline)

## Architecture

Each game/page is a **single self-contained HTML file** with embedded `<style>` and `<script>` blocks. There is no bundler, no server, and no external dependencies. Files can be opened directly in a browser (`start <file>.html` on Windows).
