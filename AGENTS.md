# AGENTS.md

<!-- Baseline rules: https://github.com/noevilstar/claude-master -->
<!-- Local clone:    /Users/ms-claus/Projects/claude-master/CLAUDE.md -->
<!-- Freshness:      git -C /Users/ms-claus/Projects/claude-master pull --ff-only -->
<!-- If missing:     git clone https://github.com/noevilstar/claude-master.git /Users/ms-claus/Projects/claude-master -->

> **This project's rules live in `CLAUDE.md`, not here.**
> `AGENTS.md` is a thin pointer for agents that read this convention (ChatGPT Codex and others). The single source of truth is `CLAUDE.md` and the baseline it imports from `claude-master`.

---

## If you are an agent reading this file

1. **Read `./CLAUDE.md`** in this project root. It defines project-specific rules and overrides.
2. **Read the shared baseline.** Use `../claude-master/CLAUDE.md` when it resolves. In a nested worktree, use the absolute `Local clone` path in this file's header instead. On this Mac that is `/Users/ms-claus/Projects/claude-master/CLAUDE.md`. Claude Code's `@` imports are not resolved automatically by other agents.
3. If neither local path exists, fetch the baseline from `https://github.com/noevilstar/claude-master` (raw `CLAUDE.md`). Do not mistake a broken worktree-relative path for a missing canonical clone.
4. The baseline references modules under `claude-master/modules/`. Read the ones relevant to your task (see the "Modules Reference" table at the bottom of the baseline `CLAUDE.md`).
5. Apply baseline rules unless this project's `CLAUDE.md` has an "Overrides" section that supersedes them.

---

## Why this file exists

Different agentic CLIs read different convention files. Claude Code reads `CLAUDE.md` and resolves `@` imports natively. ChatGPT Codex and similar tools read `AGENTS.md`. Rather than duplicate rules (which causes drift), every tool-specific file in this project is a pointer back to the same `CLAUDE.md`.

The mechanism is documented in `claude-master/modules/agent-files.md`.
