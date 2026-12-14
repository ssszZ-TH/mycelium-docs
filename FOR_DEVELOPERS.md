# Write project docs that AI (and humans) love

You do not need a PhD in technical writing.

You need a **map**, **short files**, and **one front door**.

Think **mycelium**: tiny threads under the soil.

Each thread knows only the next hop.

The AI reads the same way.

Less ramble in one giant README → fewer tokens → better code.

Agents can save tokens at **runtime** too: if your team prompts in Thai or another language, tell the agent in `AGENTS.md` to use **English only for chain-of-thought reasoning**. Most models reason best in English, and English thought blocks are often shorter than repeating the same logic in another script.

---

## 60-second picture (visual learners)

```mermaid
flowchart LR
  subgraph bad["Old habit 😴"]
    R1["One huge README"]
    R1 --> AI1["AI reads everything"]
    AI1 --> $$$["Tokens burn"]
  end

  subgraph good["Mycelium habit 🍄"]
    A["AGENTS.md<br/>3 rules"]
    I["docs/README.md<br/>one table"]
    F["Small TOPIC.md<br/>only what you need"]
    A --> I --> F
    F --> AI2["AI opens 2–3 files"]
    AI2 --> win["Cheap + correct"]
  end
```

| You write | AI does |
|---|---|
| One index with links | Stops guessing paths |
| One idea per sentence | Parses facts fast |
| Tables for choices | Picks the right file |
| Facts, not chat logs | Skips noise |

---

## VARK cheat sheet (you are probably visual)

| Style | How this doc helps you |
|---|---|
| **Visual** | Mermaid above, tables, emoji path in examples |
| **Auditory** | Read steps out loud: “index → row → file → stop” |
| **Read/write** | Copy the mini-templates in section 5 |
| **Kinesthetic** | Do the 15-minute sprint in section 6 |

Senior devs: skim tables and templates.

Junior devs: follow the sprint once; muscle memory kicks in.

---

## Rule 1 — One home per fact

If two files say where Excel login works, they will drift.

Pick **one** file.

Other files link to it.

**Bad**

```text
README.md          → "Excel uses port 8080, maybe 443 in prod…"
deploy/notes.md    → "Excel is on the web host…"
random-slack.md    → (lost)
```

**Good** (like biprism)

```text
docs/excel/CONNECT.md   → server, catalog, login steps
docs/README.md          → row: Excel → link to CONNECT.md
README.md               → picture + version only
```

---

## Rule 2 — Index first, depth second

The index is a **menu**, not a novel.

Pattern from [docs/README.md](../docs/README.md):

1. First line: what this file is.
2. One folder map table (paths → meaning).
3. Topic tables: “Open” column is the only door you need.

AI rule of thumb: **open the index, one row, one file, stop.**

Humans rule of thumb: **Ctrl+F the index, click once.**

```mermaid
flowchart TD
  Q["Question: How do I run locally?"]
  Q --> IDX["Open docs/README.md"]
  IDX --> ROW["Find row: Local start"]
  ROW --> START["Open run-local/START.md"]
  START --> DONE["Do steps 1–5"]
```

---

## Rule 3 — Short sentences, English, one idea

Write like you explain to a tired teammate at 5 pm.

| Instead of | Write |
|---|---|
| “It should be noted that configuration…” | “Copy `.env.example` to `.env`.” |
| A paragraph on why Docker exists | “Install Docker. Turn on WSL.” |
| Pasting CI log output | “Job `test` must pass.” |

Keep names that live in code or data (e.g. `kpi_plus`, `MONGODB_URI`).

---

## Rule 4 — Agents read AGENTS.md first

Put **behavior** for AI at repo root in `AGENTS.md`:

- Read index next.
- Open only files the task needs.
- Do not grep every markdown file.
- Update docs when code changes.
- If prompts are often non-English: internal reasoning in English only; answer in the human’s language unless they ask otherwise.

Cursor (and friends) can point `.cursor/rules` at that file only.

You maintain **one** agent contract.

---

## Rule 5 — File names that sort in the brain

| Kind | Name | Example |
|---|---|---|
| Agent entry | `AGENTS.md` | repo root |
| Only index + map | `docs/README.md` | folder indexes stay `README.md` |
| Real content | `UPPERCASE.md` | `START.md`, `CONNECT.md` |
| Sub-index | `topic/README.md` | links only, no duplicate facts |

---

## Mini-templates (copy-paste)

### `AGENTS.md` (starter)

```markdown
# Agent guidelines

Read [docs/README.md](docs/README.md) next.

Open only files this task needs.

Do not search every markdown file.

When code changes, update the related doc in the same change.

Docs are English. Short sentences. One idea per sentence.

If the human writes in another language, use English for chain-of-thought reasoning only.
```

### `docs/README.md` (starter)

```markdown
# Docs

This file is the only index and folder map.

## Folder map

| Path | What it holds |
|---|---|
| `src/` | Application code |
| `docs/` | Project documents |

## Start here

| Topic | Open |
|---|---|
| Local run | [run-local/START.md](run-local/START.md) |
| Deploy | [deploy/DEPLOY.md](deploy/DEPLOY.md) |
```

### One topic file (starter)

```markdown
# Start on this machine

1. Install dependencies.
2. Copy `.env.example` to `.env`.
3. Run `docker compose up`.

Ports and env keys are in [ENV_KEYS.md](ENV_KEYS.md).
```

---

## Real biprism snippets (not fiction)

**Root README** — picture + version, not the encyclopedia:

```text
🗄️ Mongo → 🐍 pipeline → 📦 Parquet → 🦆 DuckDB → 🧊 eMondrian → 📊 Excel
```

Details live in `docs/pipeline/`, not in README.

**Agent file** — [AGENTS.md](../AGENTS.md) says: index only in `docs/README.md`, one file names the next, leave other links unread.

That single paragraph saves thousands of tokens per session.

---

## 15-minute sprint (kinesthetic)

1. **Minute 0–3** — Create `AGENTS.md` from the template above.
2. **Minute 3–8** — Create `docs/README.md` with 5 rows you actually use.
3. **Minute 8–12** — Move one long README section into `docs/something/TOPIC.md`.
4. **Minute 12–15** — Replace the old section with one link row in the index.

Ask your AI: “Read `AGENTS.md` and `docs/README.md`, then add a row for feature X.”

If it opens ten random markdown files, your index is still too vague.

Fix the table, not the model.

---

## Boredom killers

| Trick | Why it works |
|---|---|
| Tables for “if this, open that” | Scannable in 2 seconds |
| One mermaid per big idea | Visual anchor |
| Emoji in *paths* only (optional) | Memory hook without cluttering rules |
| Dated facts keep their date | “2026-12-11 comparison” stays honest |
| No test logs in docs | Future you does not wade through green text |

---

## Checklist before you merge

- [ ] New behavior has **one** doc file, linked from the index.
- [ ] Index row exists in `docs/README.md` (or topic README).
- [ ] No duplicate paragraph copied in two places.
- [ ] Sentences are short; tables carry structure.
- [ ] `AGENTS.md` still true after your change.

---

## When you want an AI to fix your repo

Pin [FOR_AGENTS.md](FOR_AGENTS.md) and say:

> Read `how_to_make_proj_document/FOR_AGENTS.md` and reshape our docs to match. Keep facts; cut duplication; add `AGENTS.md` if missing.

---

## Related

- [Mycelium Docs index](README.md)
- [Agent playbook](FOR_AGENTS.md)
- [biprism AGENTS.md](../AGENTS.md)
- [biprism doc index](../docs/README.md)