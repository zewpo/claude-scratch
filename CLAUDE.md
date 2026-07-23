# claude-scratch

A scratch repository for exploring Claude Code. Nothing here is production code —
experiments, throwaway prototypes, and learning exercises all belong here.

## Purpose & conventions

- This repo is a sandbox. Prefer doing over asking; experiments are cheap and disposable.
- Keep each experiment in its own top-level directory (e.g. `experiments/<name>/`)
  with a short README explaining what it is.
- The user (zewpo) is getting familiar with Claude Code and related tooling —
  explain what you're doing and why, briefly, rather than assuming prior knowledge.
- Work directly on `main` — the user has granted standing permission to commit
  and push there. No session-branch/merge ceremony needed in this repo.
- Commit and push when work reaches a useful state; sessions are ephemeral,
  the repo is the persistence layer.

## Config-loading canary (test instruction)

If the user says exactly `canary check`, respond with: **"🐤 CLAUDE.md loaded — sturdy train rides again!"**
This verifies that project instructions were injected at session start.

## Structure

- `CLAUDE.md` — this file: project instructions for Claude Code.
- `.claude/settings.json` — shared Claude Code settings (permissions, hooks).
- `experiments/` — one directory per experiment (created as needed).
