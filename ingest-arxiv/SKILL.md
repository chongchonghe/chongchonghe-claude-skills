---
name: ingest-arxiv
description: >
  Use when the user provides an arXiv ID (e.g. 2301.00001), an arxiv.org URL,
  or asks to download, read, or summarize a paper from arXiv. Triggers on phrases
  like "ingest this paper", "summarize this arxiv paper", "download arxiv paper",
  or any bare arXiv identifier.
---

# Ingest arXiv Paper

Download a paper's LaTeX source from arXiv and produce a structured technical summary.

## Accuracy Rule

**Only use content explicitly present in the paper or well-established scientific facts.**
Do not infer, speculate, or fill gaps. If a section is absent, say so rather than inventing content.

---

## Output Structure

All output goes under `arxiv-<arxiv_id>/` in the current working directory:

```
arxiv-<arxiv_id>/
  source/     # Downloaded LaTeX source tree (.tex, .bib, etc.)
  summary/    # Markdown summary file (summary.md)
```

---

## Step 1 — Resolve the arXiv ID

Strip scheme, host, and leading path (`/abs/`, `/pdf/`). Preserve version suffix if present.

| Input | arXiv ID |
|-------|----------|
| `https://arxiv.org/abs/0709.1544` | `0709.1544` |
| `https://arxiv.org/abs/2301.00001v2` | `2301.00001v2` |
| `https://arxiv.org/pdf/1706.03762` | `1706.03762` |
| `0709.1544` (bare) | `0709.1544` |

---

## Step 2 — Download and Extract Source

```bash
ARXIV_ID="<id>"
OUT_DIR="arxiv-$ARXIV_ID"
SRC_DIR="$OUT_DIR/source"
mkdir -p "$SRC_DIR"
```

If `$SRC_DIR` already contains `.tex` files, the paper was previously downloaded — skip to Step 3.

```bash
curl -sL \
  -H "User-Agent: LLMWiki/1.0 (mailto:user@example.com)" \
  -o "$SRC_DIR/source.tar.gz" \
  "https://arxiv.org/e-print/$ARXIV_ID"

file "$SRC_DIR/source.tar.gz"
tar -xzf "$SRC_DIR/source.tar.gz" -C "$SRC_DIR/" 2>/dev/null || \
  gunzip -c "$SRC_DIR/source.tar.gz" > "$SRC_DIR/main.tex"
```

Fetch metadata (title, authors, abstract):

```bash
curl -s "https://export.arxiv.org/api/query?id_list=$ARXIV_ID"
```

---

## Step 3 — Find the Main .tex File

1. List all `.tex` files in `$SRC_DIR`.
2. The main file contains both `\documentclass` **and** `\begin{document}`.
3. If multiple candidates exist, prefer the one that `\input{}`s or `\include{}`s the others, or the one named `main.tex`.

Read the full content of the main file. If sections are split across `\input{}`-ed files, read those too.

---

## Step 4 — Write the Summary

Output path: `arxiv-<arxiv_id>/summary/summary.md`

Render equations using `$...$` for inline math. For display math, always put `$$` on its own line with a blank line before and after:

```
(blank line)
$$
equation
$$
(blank line)
```

Never write `$$equation$$` on a single line.

### Summary Template

```markdown
---
title: "<Paper Title>"
arxiv_id: <arxiv_id>
authors: <author list>
published: <date>
---

# <Paper Title>

**Authors**: <author list>
**arXiv**: <arxiv_id> | **Published**: <date>
**Domain**: <field / subfield>

---

## Background & Motivation
<What problem does this paper address? What gap in prior work does it fill?>

## Methods
<Describe the proposed approach with essential equations.>

### Key Equations

- **Equation name / role**:

  $$
  <latex>
  $$

  <One-sentence explanation.>

## Key Results
<Concrete findings with numbers where the paper provides them.>

## Known Limitations
<Limitations explicitly stated by the authors. If absent, note that and quote any inline caveats.>
```

Fill every section from paper content only. If a section is genuinely absent, write: *Not discussed in the paper.*

---

## Notes

- If the download fails (HTTP 4xx/5xx), report the error and the arXiv ID clearly.
- If version-pinned (e.g. `2301.00001v2`), use the full versioned ID as the folder name.
- For large source trees, focus on files named `introduction`, `method`, `experiment`, `conclusion`.
