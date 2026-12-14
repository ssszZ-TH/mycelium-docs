# Agent playbook — build an AI-readable doc system

You optimize a repository so **you** read little and work correctly.

This playbook mirrors [biprism AGENTS.md](../AGENTS.md) and [docs/README.md](../docs/README.md).

A developer may pin this file and ask you to refactor their documentation.

---

## Your job in one diagram

```mermaid
flowchart TD
  START["Task from human"]
  START --> AG["Read AGENTS.md"]
  AG --> IDX["Read docs/README.md"]
  IDX --> PICK["Pick rows for this task only"]
  PICK --> OPEN["Open linked files"]
  OPEN --> WORK["Edit code + matching doc"]
  WORK --> RULE{"New topic?"}
  RULE -->|yes| ROW["Add index row + one content file"]
  RULE -->|no| STOP["Stop reading docs"]
  ROW --> STOP
```

---

## Non-negotiable rules

1. **Single index** — The folder map and master link table live in **one** file: `docs/README.md` (or path named in `AGENTS.md`).
2. **No markdown sweep** — Do not open every `*.md` to “understand the project.” Use the index.
3. **One file leads to the next** — If file A does not link to file B, do not open B unless the human named it.
4. **No nested agent files** — One `AGENTS.md` at repo root. Do not add `subdir/AGENTS.md` or duplicate `CLAUDE.md` trees.
5. **Sync with code** — Same pull request as behavior change updates the doc that owns that fact.
6. **Short English** — One idea per sentence. Tables for comparisons and routing.
7. **English chain of thought** — If the human’s prompt is not English, reason internally in English only. Reply in their language unless they ask otherwise. Saves tokens; most models are strongest in English.
8. **Content naming** — Topic bodies use `UPPERCASE.md`. Folder indexes stay `README.md`.
9. **Omit noise** — No pasted CI logs, no “I ran grep and saw…”, no duplicate summaries.

---

## Bootstrap algorithm (empty or messy repo)

Execute in order. Stop early if the step is already satisfied.

| Step | Action | Done when |
|---|---|---|
| 1 | Add or fix root `AGENTS.md` | Points to index; states read limits |
| 2 | Add `docs/README.md` | Folder map + topic tables only |
| 3 | Inventory facts in giant READMEs | List topics, not full text |
| 4 | For each topic | One `docs/<area>/TOPIC.md`; index row |
| 5 | Shrink root `README.md` | Picture, version, links to index |
| 6 | Point IDE rules | `.cursor/rules` → `AGENTS.md` only |
| 7 | Remove duplicates | One home per fact; elsewhere link |

Search code with `rg`, not by reading all markdown.

---

## Example target layout (small fictional app)

Use this as the shape to produce when refactoring.

```text
repo/
  AGENTS.md                 # agent contract (short)
  README.md                 # product one-liner + version
  docs/
    README.md               # ONLY index + folder map
    run-local/
      README.md             # links for this area only
      START.md              # steps to run
      ENV_KEYS.md           # who reads which env var
    deploy/
      README.md
      DEPLOY.md
  src/
    ...
```

---

## Example `AGENTS.md` (gold standard)

```markdown
# Project Context & Agent Guidelines

This file is the first AI instruction in this repo.

Do not add a nested AGENTS.md or copilot-instructions.

The index and folder map live only in docs/README.md.

Open that file next.

From that index, open only the files the current task needs.

Leave the other links unread.

Do not search the repo for every markdown file.

Do not open a summary.md or a nested README unless the file you already opened names that path.

One file names the next file. Then stop.

A folder map or route list has one home.

A new topic gets one new row in docs/README.md and one link from a related doc.

When code changes, update the related doc under docs/ in the same change.

Docs are English. Short sentences. One idea per sentence.

If the human’s prompt is not English, reason in English only (chain of thought). Answer in their language unless they ask otherwise.

Search with rg. New Python tests go in test/.
```

---

## Example `docs/README.md` (gold standard)

```markdown
# Docs

This file is the only index and the only folder map.

Agents read AGENTS.md first, then open this file.

Open one file from the lists below. Leave the other links unread.

## Folder map

| Path | What it holds |
|---|---|
| src/api/ | HTTP handlers |
| src/web/ | Svelte app |
| docs/run-local/ | Machine setup and .env keys |

## Start here

| Topic | Open |
|---|---|
| Local start | [run-local/START.md](run-local/START.md) |
| Deploy | [deploy/DEPLOY.md](deploy/DEPLOY.md) |

## Related

- [Root README](../README.md)
- [Agent first file](../AGENTS.md)
```

---

## Example topic file `docs/run-local/START.md`

```markdown
# Start on this machine

1. Install Node 20 and Docker.
2. Copy `.env.example` to `.env`.
3. Run `docker compose up -d --build`.
4. Open http://localhost:8080.

Env key meanings are in [ENV_KEYS.md](ENV_KEYS.md).
```

Index row (already in example index):

| Topic | Open |
|---|---|
| Local start | run-local/START.md |

---

## How you read during a task (concrete)

**Human asks:** “Add `REDIS_URL` to local compose and document it.”

| Order | File | Why |
|---|---|---|
| 1 | `AGENTS.md` | Read limits |
| 2 | `docs/README.md` | Find “Local” or “env” row |
| 3 | `docs/run-local/ENV_KEYS.md` | Edit key table |
| 4 | `docs/run-local/START.md` | Only if compose steps change |

Do **not** open `docs/deploy/DEPLOY.md` unless START or ENV_KEYS links there.

---

## How you write during a task

| Change type | Doc action |
|---|---|
| New env var | Row in `ENV_KEYS.md`; index unchanged if file exists |
| New feature area | New `docs/<area>/FEATURE.md` + row in `docs/README.md` |
| Moved folder | Update folder map table only in index |
| Deprecated flow | Delete body text; leave one dated line in REVIEWS or KNOWN_GAPS if needed |

First line of every content file: **what this file is**, then numbered steps or rules.

---

## Refactor prompts you should expect

When the human says “optimize our docs for AI,” run the bootstrap algorithm.

Deliver:

1. PR-sized diff: new `AGENTS.md`, `docs/README.md`, moved sections.
2. Short chat summary: what moved where (human-readable paths only).
3. No new duplicate indexes.

**Anti-patterns to remove**

| Anti-pattern | Fix |
|---|---|
| 2000-line root README | Split by topic; index rows |
| Wiki with random `summary.md` | Merge into topic file or delete |
| Five “architecture” docs | One DESIGN index + UPPERCASE files |
| Logs and screenshots in docs | Link to ticket or `test/` notes |

---

## Token math (why this matters)

Each unnecessary markdown file costs context window.

An index-guided session often reads:

- `AGENTS.md` (~400 tokens)
- `docs/README.md` (~1500–4000 tokens for large repos)
- 1–3 topic files (~500–2000 tokens each)

Versus opening 40 markdown files: often **10×** more text, much of it stale or duplicate.

Correctness drops when stale paragraphs contradict code.

### Non-English prompts and reasoning language

| Surface | Language |
|---|---|
| Human prompt | Any (e.g. Thai, Japanese) |
| Your hidden reasoning / CoT | English only |
| Final answer to human | Match prompt language unless they specify |

Reasoning in English is usually shorter and more reliable than mirroring the prompt language in long thought blocks.

Put the same rule in each repo’s root `AGENTS.md` if teams routinely prompt in non-English locales.

---

## biprism reference paths (real repo)

| File | Role |
|---|---|
| [../AGENTS.md](../AGENTS.md) | Agent entry |
| [../docs/README.md](../docs/README.md) | Only full index |
| [../README.md](../README.md) | ASCII art, data path picture, version |
| [../docs/run-local/START.md](../docs/run-local/START.md) | Numbered local steps |

When comparing your work to a known good system, diff structure against these files, not against chat memory.

---

## Self-check before you finish

- [ ] `validate_report` N/A — instead, grep for duplicate facts you introduced.
- [ ] Index has exactly one folder map.
- [ ] Every index “Open” path exists on disk.
- [ ] `AGENTS.md` does not copy the whole index (link only).
- [ ] You did not add a second master README for agents.

---

## Related

- [Mycelium Docs index](README.md)
- [Human guide](FOR_DEVELOPERS.md)