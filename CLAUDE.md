# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

As of this writing, the repository is an empty scaffold. The only tracked file besides `.git/` metadata is `README.md`, which contains a single line: `# Codex114514`. There is no source code, package manifest, build system, test suite, lint configuration, CI pipeline, or framework-specific configuration present.

Because nothing has been chosen yet, there are **no project-specific build, test, or lint commands** to document. Future Claude Code sessions should not assume a language, runtime, or toolchain — confirm with the user (or infer from newly added files) before proposing commands.

## When the project is initialized

Once the user begins adding code, update this file to capture:

- The chosen language/runtime and how to install dependencies.
- The commands for build, run, test (including running a single test), and lint/format.
- The high-level architecture once it spans multiple files — entry points, module boundaries, and any non-obvious cross-cutting concerns.
- Any Cursor (`.cursor/rules/` or `.cursorrules`) or Copilot (`.github/copilot-instructions.md`) rules that get added.

Until then, keep edits scoped to what the user actually requests and avoid scaffolding speculative structure.

## Git workflow

- Default branch: `main`.
- Active development branch for documentation work: `claude/add-claude-documentation-gsgBt`.
- Push with `git push -u origin <branch-name>`; do not push to `main` without explicit permission.
- Do not open pull requests unless the user explicitly asks.
