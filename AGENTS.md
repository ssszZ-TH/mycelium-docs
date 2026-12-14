# Agent guidelines

This file is the **only** place for agent-facing project instructions in this repo.

## Do not document in tool folders

- Do **not** add or grow project documentation under `.cursor/` or `.claude/`.
- Those directories may hold **short pointer rules** only (they must link here, not duplicate content).
- Do **not** add nested `AGENTS.md`, `CLAUDE.md` trees, or copilot-instruction copies in subfolders.

## What to read next

| Task | Open |
|---|---|
| Refactor or bootstrap a repo’s doc system | [FOR_AGENTS.md](FOR_AGENTS.md) |
| Human-oriented doc style and layout | [FOR_DEVELOPERS.md](FOR_DEVELOPERS.md) |
| Repo overview | [README.md](README.md) |

## Working rules

- Open only the files the current task needs.
- Do not search the repo for every markdown file to “understand” the project.
- When behavior or routing changes, update this file or the relevant guide in the same change.
- Docs are English: short sentences, one idea per sentence.

## Runtime optimization (chain of thought)

- The human may write in any language (for example Thai).
- Use **English only** for internal reasoning and chain-of-thought steps.
- Most models are strongest in English; English reasoning uses fewer tokens for the same accuracy.
- Answer the human in the language they used unless they ask otherwise.