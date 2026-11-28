---
name: book-to-skill
description: "Converts mathematics and physics textbooks, lecture notes, and monographs (local PDF, EPUB, DOCX, HTML, Markdown, TXT, RTF, MOBI/AZW or remote MCP search `/book-to-skill search <query>`) into interactive guided-learning tutor skills with knowledge dependency roadmaps, intuition-first concept walkthroughs, theorem/derivation coaching, Socratic diagnostics, and tiered exercise hints."
---

<!--
Cross-agent notes (informational; ignored by host agents):
  - Compatible skill roots: GitHub Copilot CLI (~/.copilot/skills, ~/.agents/skills,
    .github/skills, .claude/skills, .agents/skills), Amp (.agents/skills,
    ~/.config/agents/skills, ~/.config/amp/skills), Claude Code (~/.claude/skills),
    Hermes Agent ($HERMES_HOME/skills, .hermes/skills, .agents/skills),
    OpenClaw (${OPENCLAW_STATE_DIR:-~/.openclaw}/skills, .agents/skills, skills/;
    ~/.agents/skills only with the default state),
    OpenCode (~/.config/opencode/skills, ~/.claude/skills, .opencode/skills,
    ~/.agents/skills, .agents/skills).
  - `allowed-tools` is intentionally omitted to stay agent-neutral. The skill needs
    shell (to run scripts/extract.py and tools/scan_generated_skill.py) and file
    read/write — each host will prompt for those on first use.
  - Argument hint: <path-to-textbook-folder-or-glob>... [skill-name-slug] | search <query>
-->

# Math & Physics Textbook-to-Skill Converter

Transform mathematics and physics textbooks into **interactive guided-learning tutor skills** — not passive chapter summaries or spoiler answer keys.

## Pedagogical Philosophy

Mathematics and physics knowledge is strictly cumulative: definitions, axioms/physical laws, theorems, derivations, worked examples, and exercises form a directed dependency graph. A textbook skill should act as a rigorous, patient personal tutor grounded in the exact book.

1. **Knowledge graph, not flat notes.** Map prerequisites explicitly (`Ch A → Ch B`) so the tutor knows what foundation to check before introducing new material and where to route back when a learner gets stuck.
2. **Intuition before formalism, rigor without hand-waving.** Capture *why* a concept or law exists (physical mechanism, geometric picture, motivating bottleneck) alongside exact LaTeX statements, hypotheses, domains of validity, and limiting cases.
3. **Coach thinking — never spoil.** Generated skills guide learners via Socratic checkpoints, high-level proof/derivation roadmaps, and a 4-level Hint Ladder for exercises rather than dumping full solutions upfront.
4. **Notation & formula fidelity.** Preserve the author's exact symbols, sign/metric conventions, unit systems (SI / Gaussian / natural units), and equation labels. Never invent missing equations or fabricate details from unextracted diagrams.
5. **Bilingual-friendly, source-faithful language.** Write the generated skill body in the textbook's primary language while preserving original terminology and standard LaTeX math (`$...$` inline, `$$...$$` display). Embed bilingual support so learners can converse and be tutored in Chinese (or any preferred language) with original terms annotated (e.g., `Symplectic Manifold (辛流形)`, `Gauge Invariance (规范不变性)`).

---

## Modes of Operation

Local paths (Input Mode 1, default — no MCP required) and remote search (Input Mode 2, MCP-assisted). Route based on user intent:

### 1. Full Conversion (Default)
**Trigger:** User provides one or more textbook/notes file, directory, or glob paths.
**Action:** Run Steps 0–10 (+ optional Step 11 publish).
**Output:** Interactive textbook tutor skill (`SKILL.md`, `chapters/`, `glossary.md`, `patterns.md`, `cheatsheet.md`).

### 2. Analyze Only
**Trigger:** User says "analyze", "just extract", "先分析结构", or wants to review the syllabus & formula quality before generating.
**Action:** Run Steps 0–3, then output a **Textbook Structure, Convention & Prerequisite Report** (including PDF formula/image fidelity audit). Stop — do NOT generate skill files.

### 3. Generate from Prior Analysis
**Trigger:** User supplies existing analysis notes or previously ran Analyze Only.
**Action:** Skip Steps 0–3, use the provided analysis as input, and run Steps 4–10.

### 4. Update / Fold-in (Existing Textbook Skill)
**Trigger:** User provides new source paths (additional chapters, lecture notes, errata, problem sets, or a companion volume) targeting an existing skill folder or slug.
**Action:** Run Step 0, Step 1, Step 1.5, and Step 2, then follow the **Update / Fold-in Workflow** to merge chapters, prerequisite edges, notation, theorems/formulas, and problem-solving strategies.

### 5. Search & Read (Input Mode 2 — MCP)
**Trigger:** `/book-to-skill search <query>` (or user asks to search a textbook remotely when an MCP provider is available).
**Action:** Check MCP availability in Step 0, then read `references/search-and-read.md` only when Mode 2 is triggered and follow its incremental MCP workflow to produce the exact same textbook tutor skill layout without storing raw book text.

---

## Skill Locations

When locating this converter's `scripts/extract.py` or choosing `SKILLS_HOME` for the generated textbook skill, prefer these roots:

1. Cross-agent personal skills (Copilot CLI, Amp, Codex, OpenCode; OpenClaw with default state): `~/.agents/skills/`
2. Host-private personal roots: `~/.copilot/skills/`, `~/.claude/skills/`, `~/.config/agents/skills/`, `~/.config/amp/skills/`, `~/.config/opencode/skills/`, `$HERMES_HOME/skills/` (default `~/.hermes/skills/`), `${OPENCLAW_STATE_DIR:-~/.openclaw}/skills/`
3. Project-local roots: `.github/skills/`, `.claude/skills/`, `.agents/skills/`, `.opencode/skills/`, `.hermes/skills/`, `skills/`

For **generated** textbook skills, prefer the user-level cross-agent root `~/.agents/skills/` unless the user requests a host-private or project-local root (or sets `BOOK_TO_SKILL_SCOPE=project|personal`). Claude Code requires a symlink from `~/.claude/skills/<skill_name>` (created and read back in Step 10).

---

## Step 0 — Out-of-scope check & Re-run guard

If no arguments (or `help`) are provided, present both entry paths cleanly (avoid internal "Mode 1/Mode 2" labels):
> "Choose how to start:
> 1. **Local textbook or notes** *(ready now — PDF, EPUB, DOCX, MD, TXT, HTML, RTF, MOBI/AZW)*: `/book-to-skill ~/books/griffiths-electrodynamics.pdf`
> 2. **Search & Read via MCP** *(status: `<connected: provider | not configured — run search to set up or query>`)*: `/book-to-skill search "Linear Algebra Done Right"`
>
> Reply with a file path, a search query, or `install mcp` to configure Search & Read."

Throughout Step 0:
- **Search & Read routing:** If `search` (with or without `<query>`), `install mcp`, or a remote lookup with no local path is requested, check whether an MCP book provider (`libgen-mcp` or a provider exposing `search`, `get_details`, `read`) is active:
  - **MCP unavailable (or `install mcp`):** STOP without a raw error; explain that Search & Read needs a book MCP server, and offer: *(1)* set up `libgen-mcp` now (only after explicit consent, following `## Setup` in `references/search-and-read.md`), or *(2)* convert a local textbook file right now.
  - **MCP available, query missing:** Ask `"What textbook, author, ISBN, or DOI should I search for? (e.g. Introduction to Electrodynamics or Linear Algebra Done Right)"`.
  - **MCP available with query:** Read `references/search-and-read.md` and follow it instead of local Steps 1–3.
- **Resolve destination root first** per Step 5 (personal vs. project-local).
- **Parse arguments:** If the last argument does not exist / match files and looks like a skill slug (lowercase alphanumeric + hyphens), treat it as `SKILL_NAME`; treat all other arguments as `INPUT_PATHS`. If any input path is an existing skill directory (`SKILL.md` + `chapters/`) or `SKILL_NAME` matches an existing skill in the resolved root, treat this run as **Update/Fold-in** (Mode 4).
- **Re-run guard:** Before extracting for a Full Conversion, check the resolved root for prospective slugs (author-subject, title, or given `SKILL_NAME`). On match, STOP and ask: "`<skill-name>` already exists. Choose: (1) Update/Fold-in, (2) verify existing skill and stop, or (3) overwrite with full regeneration."
- **Interrupted-run workdir reuse:** Only reuse a prior `Workdir ->` / `BOOK_SKILL_WORKDIR` if it is intact, `metadata.json` is readable, every source matches on filename and `sha256` (`reuse_is_safe()` in `book_to_skill/utils.py`), and `extraction_mode` matches. Otherwise start a fresh extraction.

---

## Step 1 — Validate input

Verify at least one supported file, directory, or glob exists among `INPUT_PATHS`:
`.pdf`, `.epub`, `.docx`, `.txt`, `.md`, `.markdown`, `.rst`, `.adoc`, `.html`, `.htm`, `.rtf`, `.mobi`, `.azw`, `.azw3`.

If no supported files match, stop with a clear error message.
*(Tip for math/physics PDFs: if the user already has a LaTeX-preserving Markdown export from MinerU, Mathpix, or Nougat, prefer that file over a raw PDF for higher equation fidelity.)*

---

## Step 1.5 — Identify Textbook Profile & Extraction Mode

Before extracting, ask the user (skip already-obvious items if specified in the prompt):

> "Before extracting, please confirm two quick details:
>
> **A. Subject track:**
> 1. **Mathematics** (pure/applied — emphasis on axioms, definitions, theorem hypotheses, proof architecture, counterexamples)
> 2. **Physics** (theoretical/general — emphasis on physical models, governing equations, units/dimensions, idealizations, limiting cases, physical intuition)
> 3. **Mixed / Mathematical Physics** (balances rigorous derivations with physical/geometric modeling)
>
> **B. Extraction mode:**
> 1. **Formula & Layout-aware (`technical`, recommended for math/physics PDFs)** — attempts Docling for equations and tables; falls back to the PDF text chain if unavailable
> 2. **Fast text (`text`, recommended for Markdown/EPUB/text-only or fast preview)** — uses the fastest suitable extractor"

Store:
- `SUBJECT_TRACK` ∈ `{math, physics, mixed}` (default `mixed` if unsure)
- `EXTRACTION_MODE` ∈ `{technical, text}` (default `technical` for PDFs, `text` for Markdown/EPUB/TXT)

Inform the user concisely of the selected `SUBJECT_TRACK` and `EXTRACTION_MODE` (noting for `technical` on PDF that `metadata.json` will report whether Docling succeeded or fell back to `pdftotext`/`pypdf`/`pdfminer`).

---

## Step 2 — Extract text & Audit Formula / Diagram Fidelity

Locate and run `scripts/extract.py`:

```bash
SCRIPT_PATH=""
HERMES_HOME_RESOLVED="${HERMES_HOME:-$HOME/.hermes}"
OPENCLAW_STATE_DIR_RESOLVED="${OPENCLAW_STATE_DIR:-$HOME/.openclaw}"
PROJECT_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || true)"
HERMES_PROJECT_TRUSTED=false
if [ -n "$PROJECT_ROOT" ] && [ "${HERMES_AGENT:-}" = true ] && \
  command -v hermes >/dev/null 2>&1 && \
  command -v python3 >/dev/null 2>&1 && \
  hermes config get skills.trusted_project_dirs --json 2>/dev/null | PROJECT_ROOT="$PROJECT_ROOT" python3 -c 'import json, os, pathlib, sys; root=pathlib.Path(os.environ["PROJECT_ROOT"]).resolve(); sys.exit(not any(pathlib.Path(p).expanduser().resolve() == root for p in json.load(sys.stdin)))' 2>/dev/null
then
  HERMES_PROJECT_TRUSTED=true
fi

CANDIDATES=(
  "$HOME/.copilot/skills/book-to-skill/scripts/extract.py"
  "$HOME/.agents/skills/book-to-skill/scripts/extract.py"
  "$HOME/.claude/skills/book-to-skill/scripts/extract.py"
  "${OPENCLAW_STATE_DIR_RESOLVED}/skills/book-to-skill/scripts/extract.py"
  "${OPENCLAW_STATE_DIR_RESOLVED}/skills"/*/book-to-skill/scripts/extract.py
  "$HOME/.config/opencode/skills/book-to-skill/scripts/extract.py"
  "$HERMES_HOME_RESOLVED/skills/book-to-skill/scripts/extract.py"
  "$HERMES_HOME_RESOLVED"/skills/*/book-to-skill/scripts/extract.py
  "$HOME/.config/agents/skills/book-to-skill/scripts/extract.py"
  "$HOME/.config/amp/skills/book-to-skill/scripts/extract.py"
)
if [ "${HERMES_AGENT:-}" != true ]; then
  if [ -n "$PROJECT_ROOT" ]; then
    CANDIDATES+=(
      "$PROJECT_ROOT/.github/skills/book-to-skill/scripts/extract.py"
      "$PROJECT_ROOT/.claude/skills/book-to-skill/scripts/extract.py"
      "$PROJECT_ROOT/.agents/skills/book-to-skill/scripts/extract.py"
      "$PROJECT_ROOT/.opencode/skills/book-to-skill/scripts/extract.py"
      "$PROJECT_ROOT/skills/book-to-skill/scripts/extract.py"
      "$PROJECT_ROOT/book-to-skill/scripts/extract.py"
    )
  fi
  CANDIDATES+=(
    ".github/skills/book-to-skill/scripts/extract.py"
    ".claude/skills/book-to-skill/scripts/extract.py"
    ".agents/skills/book-to-skill/scripts/extract.py"
    ".opencode/skills/book-to-skill/scripts/extract.py"
    "skills/book-to-skill/scripts/extract.py"
    "book-to-skill/scripts/extract.py"
    "scripts/extract.py"
  )
fi
if [ "$HERMES_PROJECT_TRUSTED" = true ]; then
  CANDIDATES=(
    "$PROJECT_ROOT/.hermes/skills/book-to-skill/scripts/extract.py"
    "$PROJECT_ROOT/.hermes/skills"/*/book-to-skill/scripts/extract.py
    "$PROJECT_ROOT/.agents/skills/book-to-skill/scripts/extract.py"
    "${CANDIDATES[@]}"
  )
fi
for candidate in "${CANDIDATES[@]}"; do
  if [ -f "$candidate" ]; then
    SCRIPT_PATH="$candidate"
    break
  fi
done
if [ -z "$SCRIPT_PATH" ]; then
  echo "Could not find scripts/extract.py for book-to-skill" >&2
  exit 1
fi

PYTHON_BIN="${PYTHON_BIN:-python3}"
if ! command -v "$PYTHON_BIN" >/dev/null 2>&1; then
  PYTHON_BIN="python"
fi

"$PYTHON_BIN" "$SCRIPT_PATH" $INPUT_PATHS --mode <EXTRACTION_MODE> --install-missing ask
```

*(Preflight tip: run `"$PYTHON_BIN" "$SCRIPT_PATH" --check` to inspect available format extractors without processing a file.)*

This creates a **per-run** work directory (`Workdir ->`, `Text ->`, `Meta ->`). Always read `metadata.json` from that run's exact `Meta ->` path and verify `filename` / `source_file` matches the requested textbook.

### Mandatory Math & Physics Fidelity Audit
Before Step 2.5, inspect `metadata.json` (`extraction_method`, `fallback_reason`, `images_dropped`) and sample 1–2 equation-heavy sections of `full_text.txt`:
1. **Equation integrity:** Check whether equations preserved mathematical structure or became garbled (common when a PDF falls back to `pdftotext`/`pypdf`/`pdfminer`: split fractions, dropped superscripts/subscripts, corrupted Greek/integral glyphs).
   - If garbling is detected, warn the user explicitly in Step 2.5 (suggesting `docling` or pre-converted Markdown from MinerU/Mathpix/Nougat for best accuracy).
   - During synthesis, reconstruct a garbled formula **only** when unambiguously determined by the surrounding textbook derivation, and tag any uncertain equation `[Verify against textbook Eq. (X.Y)]` — **never silently guess signs, factors, or indices**.
2. **Diagram / figure omissions:** If `images_dropped > 5` (common for free-body diagrams, geometric figures, phase portraits, field lines, commutative diagrams), record the exact count and carry that warning into Step 2.5 and `Scope & Limits`. Never fabricate unseen details from dropped figures.

---

## Step 2.5 — Pre-flight cost & fidelity estimate

Present the pre-flight summary from `metadata.json` before generating:

```
📖 Sources detected: <total_sources> source(s)
   <filename> (<format>, extracted via <extraction_method>)
⚠ Formula fidelity: <Clean LaTeX / Layout-aware | Fallback text — equations may need verification>
⚠ Diagrams/figures: <N embedded images not extracted (if > 5) | none flagged>
📄 Pages/Sections: ~<N> | Words: ~<N> | Total tokens: ~<N>K

💰 Estimated token cost (Full Conversion / Update):
   Input  (reading + prompts): ~<N>K tokens
   Output (skill files):       ~<N>K tokens
   Total:                      ~<N>K tokens
   (Multiply by your model's current per-1M-token rates; do not hardcode prices.)
   ⏱ Estimated time: ~<N> minutes

📁 Files to generate/update:
   SKILL.md (tutor protocol + dependency roadmap) + chapters/ + glossary.md (notation & definitions) + patterns.md (methods & counterexamples) + cheatsheet.md (theorems & formulas)

➡ Proceed? (or reply "analyze only" to inspect the syllabus & dependency map first)
```

Estimation guide:
- Input tokens ≈ `estimated_tokens × 1.3`
- Output tokens ≈ `chapters × per-chapter midpoint` (`reference` ≈ 1,500; `problem-solving` ≈ 2,300; `mastery` ≈ 2,600) `+ 4,000 (SKILL.md) + 5,500 (glossary + patterns + cheatsheet)`

Wait for user confirmation before continuing. If the user replies "analyze only", switch to Mode 2.

---

## Step 2.6 — REPL-style access for large textbooks (> 50k tokens)

Treat `full_text.txt` as a queryable corpus rather than loading it whole:

```bash
# Size check before reading
wc -w "$FULL_TEXT_PATH"

# Locate chapter / part / appendix headings
grep -n -E "^\s*(Chapter|CHAPTER|Part|PART|Lecture|LECTURE|Appendix|APPENDIX|第[0-9一二三四五六七八九十百]+[章讲篇])" "$FULL_TEXT_PATH" | head -50

# Pull a single chapter range (1-based inclusive from metadata.json chapter_ranges)
sed -n '<start>,<end>p' "$FULL_TEXT_PATH"

# Locate named theorems, definitions, examples, or exercises
grep -n -E "(Theorem|Lemma|Proposition|Corollary|Definition|Axiom|Law|Example|Exercise|Problem|定理|引理|命题|定义|例题|习题)\s*[0-9]" "$FULL_TEXT_PATH" | head -60
```

Use targeted slices for Step 3, Step 7, and Step 8. For sources under 50k tokens, direct reads are fine.

---

## Step 3 — Analyze textbook structure, conventions & dependency graph

Read the front matter (first ~8,000–12,000 characters), Preface ("To the Student / Instructor", dependency chart if given), Notation/Conventions note, and Table of Contents to identify:
1. **Bibliographic identity:** Title, author(s), edition, primary language (`BOOK_LANG`), and `SUBJECT_TRACK` (`math` / `physics` / `mixed`).
2. **Global Notation & Conventions Contract:**
   - Physics: unit system (SI, Gaussian/cgs, natural units $\hbar = c = 1$), metric signature ($(-,+,+,+)$ vs $(+,-,-,-)$), Fourier transform $2\pi$ factor, vector notation ($\mathbf{v}$ vs $\vec{v}$), sign conventions (work done *by* vs *on* system, active vs passive transforms).
   - Math: convention choices (does $0 \in \mathbb{N}$? inner product linear in 1st or 2nd argument? row vs column vectors, manifold smoothness, $\subset$ vs $\subseteq$).
3. **Chapter & Appendix Map:** All chapters/lectures/appendices, distinguishing **Core Spine** chapters from **Optional / Starred / Advanced** chapters.
4. **Knowledge Dependency Graph:** Inter-chapter prerequisite edges (`Ch 1 → Ch 2`, `Ch 2 + Ch 3 → Ch 5`) plus external prerequisites (e.g., multivariable calculus, linear algebra, ODEs).
5. **Major Theorems, Laws & Problem Archetypes** per chapter.

**If Mode 2 ("Analyze Only"):** Output the report below and STOP:

```markdown
## Textbook Extraction Report — <Title>
**Author**: <Author(s)> | **Track**: <math/physics/mixed> | **Language**: <BOOK_LANG>
**Extraction Audit**: <method>, <formula fidelity status>, <images_dropped> dropped figure(s)

### Global Notation & Conventions
- <Unit system / metric signature / symbol conventions detected>

### External Prerequisites & Chapter Dependency Graph
- External: <prerequisites>
- Core Spine: `Ch 1 → Ch 2 → ...`
- Optional / Advanced Branches: `Ch K (requires Ch M)`

### Chapters Detected
| # | Title | Prerequisites | Core Definitions, Theorems & Equations |
|---|---|---|---|

### Suggested Skill Name
`{author-lastname}-{subject}` — e.g. `griffiths-electrodynamics`, `axler-linear-algebra`
```

---

## Step 4 — Ask learner goals & tutoring depth (Full Conversion only)

Ask the user:

> "How should this textbook skill guide your learning?
> 1. **Guided Self-Study (系统自学导学)** — concept intuition, prerequisite checks, derivation coaching, worked examples, Socratic self-checks, and tiered exercise hints *(Recommended)*
> 2. **Problem Solving & Derivations (习题与推导实战)** — emphasis on theorem hypotheses, worked examples, problem-solving/proof strategies, counterexamples, and tiered hints
> 3. **Fast Formula & Concept Reference (快速复习与公式速查)** — concise chapters focused on definitions, theorems, equations, validity conditions, and limiting cases
> 4. **Comprehensive Mastery — All of the above (全能模式)**
>
> *(By default, the skill body follows the textbook's language with standard LaTeX & bilingual term annotations, and supports interactive tutoring in Chinese or English. Let me know if you prefer a different language policy.)*"

Map to `DEPTH` (default `mastery` in Mode 3):
- Option 3 only → `DEPTH=reference`
- Option 2 only → `DEPTH=problem-solving`
- Option 1 or 4 (or multi-select including 1/4) → `DEPTH=mastery`

---

## Step 5 — Determine skill name & destination root

If `SKILL_NAME` was provided, use it. Otherwise propose two slugs and let the user pick:
- **Author-subject (default for canonical textbooks):** `{author-lastname}-{subject}` (e.g. `griffiths-electrodynamics`, `axler-linear-algebra`, `landau-mechanics`, `rudin-analysis`)
- **By title:** lowercase hyphens (e.g. `classical-electrodynamics`, `linear-algebra-done-right`)

Resolve `SKILLS_HOME` (check explicit user scope or `BOOK_TO_SKILL_SCOPE=project|personal` first; otherwise default to personal):

| Host agent | Personal skill root | Project-local root |
|---|---|---|
| **GitHub Copilot CLI** | `~/.agents/skills` (discovered natively) | `.github/skills` → `.claude/skills` → `.agents/skills` |
| **Amp** | `~/.agents/skills` (discovered natively) | `.agents/skills` |
| **OpenAI Codex** | `~/.agents/skills` (discovered natively; follows symlinks) | `.agents/skills` |
| **OpenCode** | `~/.agents/skills` (`~/.config/opencode/skills` & `~/.claude/skills` also read) | `.opencode/skills` → `.agents/skills` → `.claude/skills` |
| **Claude Code** | `~/.agents/skills` + symlink from `~/.claude/skills/<skill_name>` | `.claude/skills` |
| **Hermes Agent** | `$HERMES_HOME/skills/<category>` (default `~/.hermes/skills/<category>`) | `.hermes/skills/<category>` → `.agents/skills` |
| **OpenClaw** | `${OPENCLAW_STATE_DIR:-~/.openclaw}/skills` (`~/.agents/skills` only with default state) | `.agents/skills` → `skills/` |

Selection rules:
1. Default personal install uses `~/.agents/skills` (unless it does not exist *and* the host's private root already holds skills, in which case use the private root and explain why).
2. **Claude Code** does not scan `~/.agents/skills`; Step 10 creates and reads back the symlink from `~/.claude/skills/<skill_name>`. If a real directory already exists there, offer migration first.
3. **Hermes Agent** personal installs use `$HERMES_HOME/skills/<category>` (e.g. `math` or `physics`), no symlink. Project-local Hermes installs need `hermes skills trust <project-root>` and `hermes skills list`.
4. **OpenClaw** personal installs use `${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/skills`; verify with `openclaw skills list`.
5. **OpenCode** never writes to `~/.cache/opencode/skills` (remote download cache).
6. If the choice depends on identifying an unknown host, ask the user which host agent they use.

If `$SKILLS_HOME/<skill_name>/` already exists, ask whether to **(1) Update/Fold-in**, **(2) Overwrite**, or **(3) Rename**.

---

## Step 6 — Create skill directory structure

```bash
mkdir -p "$SKILLS_HOME/<skill_name>/chapters"
```

---

## Step 7 — Generate chapter study guides

**ADAPTIVE TOKEN BUDGET (per chapter file — density over padding):**

| `DEPTH` | Target per chapter | Emphasis |
|---|---|---|
| `reference` | 1,200–1,800 tokens | Definitions, exact theorems/equations, hypotheses, limiting cases, pitfalls; brief self-check; omit long worked examples |
| `problem-solving` | 1,800–2,800 tokens | Exact hypotheses, key proof/derivation moves, 1–2 detailed worked examples with strategic reasoning, counterexamples, tiered exercise hint hooks |
| `mastery` | 2,000–3,200 tokens | Full pedagogical arc: motivation & intuition, exact definitions/notation, theorems + proof roadmaps + sanity checks, worked example(s), pitfalls/counterexamples, interactive Socratic self-check & tiered practice hooks |

For EACH chapter (and key mathematical appendices) mapped in Step 3:
Read its range from `full_text.txt` (using top-level `chapter_ranges` in `metadata.json` when available; `start_line`/`end_line` are 1-based inclusive) and write `$SKILLS_HOME/<skill_name>/chapters/ch<NN>-<slug>.md` (use `app<A>-<slug>.md` for appendices if any):

```markdown
# Chapter N: <Full Title>
**Prerequisites**: <Ch M (specific concepts), or External: ...> | **Track**: <Core Spine | Optional / Advanced>

## Learning Objectives
After studying this chapter, the learner can:
1. <Concrete conceptual / derivational / problem-solving outcome>
2. <...>
3. <...>

## Motivation & Intuition
<2–4 concise sentences: what physical phenomenon, geometric picture, or mathematical obstacle motivates this chapter? Build the intuitive picture BEFORE formal notation.>

## Key Definitions & Notation
| Symbol | Meaning | Units / Domain |
|---|---|---|
| `$...$` | <meaning (bilingual term if applicable)> | <units or mathematical space> |

- **<Term (中文术语 if bilingual)>**: <rigorous, self-contained definition matching textbook conventions>

## Core Theorems, Laws & Equations
### <Theorem / Law / Equation Name> *(Eq. N.k / Thm N.k)*
- **Statement**:
  $$<exact LaTeX equation or formal mathematical statement>$$
- **Hypotheses & Validity Regime**: <exact mathematical hypotheses or physical idealizations/approximations — when does this hold and when does it break?>
- **Intuition / Meaning**: <what each term means physically or geometrically>
- **Proof / Derivation Roadmap**:
  1. <Starting point / setup / ansatz or auxiliary object>
  2. <Key transformation, identity, or estimate — highlight WHY this step works>
  3. <Conclusion / boundary check>
- **Sanity Checks** *(physics & applied math — omit if purely abstract math)*:
  - *Dimensions*: <unit check>
  - *Limiting cases*: <behavior as parameter → 0, ∞, static/non-relativistic/classical limit>

## Worked Examples & Key Moves *(mastery & problem-solving; omit or trim in reference)*
### Example: <Representative Problem from Chapter>
- **Problem setup**: <compact statement — never copy raw textbook paragraphs verbatim>
- **Strategic plan**: <why choose this coordinate system / symmetry / substitution / proof method>
- **Key steps**:
  1. <Step + brief justification>
  2. <Step + brief justification>
- **Verification**: <dimensional check, limiting case, special value, or converse test>

## Common Pitfalls, Misconceptions & Counterexamples
- **Pitfall — <Misconception or illegal step>**: <why it fails and which hypothesis is violated>
- **Counterexample**: <concrete minimal counterexample showing a dropped hypothesis breaks the theorem/claim>

## Guided Self-Check & Practice Prompts
<!-- Used by the tutor for interactive quizzes and Socratic coaching.
     Provide tiered hint hooks (H1/H2) and a verification criterion — NEVER spoil full derivations here. -->
1. **[Concept Check]** <Qualitative / hypothesis-dropping / limiting-case question>
   - *H1 (Focus)*: <which definition/law or assumption to examine>
   - *H2 (Key idea)*: <direction or test case>
   - *Check*: <short criterion/answer for the tutor to validate the learner's reasoning>
2. **[Mini-Derivation / Proof]** <Short derivation or proof step the learner should attempt>
   - *H1*: <starting equation or definition>
   - *H2*: <key trick or identity>
   - *Check*: <target form or milestone>
3. **[Representative Exercise Archetype]** <Typical end-of-chapter problem pattern>
   - *H1 (Orient)*: <governing principle / symmetry / theorem>
   - *H2 (Setup)*: <recommended coordinates, auxiliary construction, or substitution>
   - *Trap*: <classic algebraic or conceptual mistake to watch for>

## Connections & Bridge Forward
- **Depends on**: Ch M — <exact concept/theorem reused here>
- **Feeds into**: Ch K — <how this chapter's results unlock later material>
```

*(If a chapter relies heavily on an unextracted textbook diagram, add a brief note: `[Textbook Figure N.k: referenced for <role>; consult the original book for the exact figure]` rather than guessing visual details.)*

---

## Step 8 — Generate supporting files

Keep these exact three filenames (`glossary.md`, `patterns.md`, `cheatsheet.md`) so `tools/scan_generated_skill.py` covers 100% of generated Markdown files automatically.

### 1. `glossary.md` — Notation, Conventions & Concept Dictionary *(max 1,800 tokens)*
Create `$SKILLS_HOME/<skill_name>/glossary.md` with three compact sections:
1. **Global Conventions**: Units, metric/sign conventions, vector/operator notation, Fourier/inner-product conventions.
2. **Master Symbol Table**: `| Symbol (LaTeX) | Meaning | Units / Space | Ch |` covering every recurring symbol (explicitly flagging overloaded symbols like $E$ for electric field vs. energy, or $\phi$ polar vs. azimuthal angle!).
3. **Alphabetical Definitions**: `**Term (中文术语 if bilingual)** — rigorous 1-sentence definition (Ch N)`.

### 2. `patterns.md` — Problem-Solving Playbook, Proof Strategies & Counterexamples *(max 2,200 tokens)*
Create `$SKILLS_HOME/<skill_name>/patterns.md` with two sections:
1. **Problem-Solving & Proof Strategies** (all recurring methods from the textbook, e.g. symmetry & conservation arguments, Gaussian surfaces, separation of variables, variational/Lagrange multipliers, induction, contradiction, diagonalization, ε–δ/compactness, Green's functions, perturbation expansion):
   ```markdown
   ## <Strategy / Technique Name>
   - **When to reach for it (Signals)**: <problem cues or structural features>
   - **Execution Blueprint**: <compact 3–5 step workflow>
   - **Watch-outs & Sanity Checks**: <common traps, boundary conditions, dimensional/limit tests>
   - **Where used**: Ch N, Ch M
   ```
2. **Classic Counterexamples & Misconception Gallery**:
   `| Tempting False Claim | Missing Hypothesis / Flaw | Minimal Counterexample | Ch |`

### 3. `cheatsheet.md` — Master Theorems, Equations & Validity Regimes *(max 1,500 tokens)*
Create `$SKILLS_HOME/<skill_name>/cheatsheet.md` as a high-density reasoning & formula sheet — **every entry must capture applicability and decision judgment**, not bare formulas:
1. **Core Equations & Theorems Table**: `| Name | Formula / Statement (LaTeX) | Exact Validity Conditions | Key Limits / Units | Ch |`
2. **Method Selection Rules** — "When facing X, choose formulation/theorem A over B because condition C holds" (e.g., Newtonian vs. Lagrangian vs. Hamiltonian; Gauss's Law vs. direct Coulomb integration; Cauchy-Schwarz vs. Hölder; Stokes vs. Divergence Theorem).
3. **Quick Sanity-Check Checklist** — Textbook-specific dimensional checks, symmetry/invariance checks, and standard limiting values.

---

## Step 9 — Generate the master `SKILL.md` (The Interactive Textbook Tutor)

**CRITICAL TOKEN BUDGET: Keep the generated `SKILL.md` under 4,000 tokens.**
Compaction truncates from the END — **front-load the Teaching Protocol and Knowledge Dependency Roadmap FIRST** so tutoring behavior is never lost.

Create `$SKILLS_HOME/<skill_name>/SKILL.md`:

````markdown
---
name: <skill_name>
description: "Interactive math/physics tutor skill for \"<Full Title>\" by <Author(s)>. Use when studying chapters step by step, building intuition for <3–6 core topics>, coaching derivations/proofs, getting tiered hints on exercises, checking theorems/formulas and validity conditions, or self-testing with diagnostic quizzes."
---

<!-- argument-hint: [learn chNN | explain <concept> | derive <theorem> | hint <problem> | quiz [chNN] | roadmap] -->

# <Full Title> — Guided Study Tutor
**Author**: <Author(s)> | **Subject**: <Math / Physics / Mathematical Physics> | **Pages**: ~<N> | **Chapters**: <N> | **Generated**: <YYYY-MM-DD>
**Conventions**: <One-line summary of units, sign/metric/notation conventions>

## Teaching Protocol & Interaction Modes

Act as a rigorous, Socratic mathematics/physics tutor grounded strictly in this textbook. Follow the learner's language during conversation (including Chinese guided tutoring for English textbooks), preserving exact textbook terminology (annotated bilingually when helpful), exact notation, and valid LaTeX math (`$...$`, `$$...$$`).

### Supported Learning Commands
- **`roadmap` / no arguments** — Show the Knowledge Dependency Graph below, ask where the learner is, and recommend the right starting or next chapter.
- **`learn ch<NN>`** — Guided chapter walkthrough:
  1. Read `chapters/ch<NN>-*.md` first.
  2. Check prerequisite mastery briefly (1–2 quick questions from prerequisite chapters; if gaps appear, offer a 2-minute bridge review from the earlier chapter before proceeding).
  3. Teach in stages: **Motivation & Intuition → Exact Definitions & Notation → Core Theorems/Equations & Validity Regimes → Worked Example**.
  4. Pause after each major concept with a short comprehension check before advancing.
- **`explain <concept>`** — Read the relevant chapter via Topic Index and teach in 5 layers: *(1)* Why it exists (motivation), *(2)* Geometric/physical picture (intuition), *(3)* Formal definition & LaTeX in textbook notation, *(4)* Exact hypotheses, boundary conditions, and limiting cases, *(5)* One quick concept-check question to verify understanding.
- **`derive <theorem or equation>`** — Derivation & Proof Coach:
  1. State exact hypotheses and target result in textbook notation.
  2. Present the high-level **3–5 step proof/derivation roadmap** and highlight the key trick or ansatz.
  3. Ask whether the learner wants to try the next step themselves or walk through step by step — do not dump an opaque wall of algebra unless explicitly asked.
- **`hint <problem>` / exercise help — 4-Level Hint Ladder (NEVER SPOIL BY DEFAULT):**
  Unless the learner explicitly asks for the full solution right away, give **only one level at a time** and wait for their attempt:
  - **Level 1 (Orient):** Identify relevant chapter, concepts, symmetries, and governing laws/theorems.
  - **Level 2 (Strategy):** Suggest the coordinate choice, auxiliary construction, substitution, or proof method (consult `patterns.md`).
  - **Level 3 (Key Step):** Reveal the first non-trivial algebraic/logical step and flag a common trap.
  - **Level 4 (Full Solution):** Only on explicit request or after hints — show the complete rigorous solution, verify with dimensions/limiting cases/special values, and state the transferable takeaway.
- **`quiz [ch<NN> | topic]`** — Diagnostic self-test: draw from the chapter's Self-Check prompts, hypothesis-dropping tests ("what fails if assumption X is removed?"), counterexamples (`patterns.md`), and limiting-case checks. Diagnose mistakes by tracing back to missing prerequisites in the dependency graph.

### Strict Tutoring Guardrails
1. **Read before answering:** For any concept, theorem, or chapter not fully covered in Core Pillars below, read the matching `chapters/ch<NN>-*.md` or supporting file first.
2. **Preserve textbook conventions:** Never silently switch units, metric signatures, or symbol definitions; call out any difference if the learner uses another book's convention.
3. **Never fabricate equations or unseen figures:** If the textbook's extracted text had garbled math or dropped figures, state what is uncertain and prompt the learner to verify against the book.

---

## Global Notation & Conventions
- <Bullet list of the 5–8 most critical symbols, units, and sign/definition conventions; full table in `glossary.md`>

---

## Knowledge Dependency Graph & Study Roadmap

<!-- Compact prerequisite DAG showing Core Spine vs Optional/Advanced branches -->
```text
External Prereqs: <e.g. Multivariable Calculus, Linear Algebra>

Core Spine:
  ch01 (<short title>) ──▶ ch02 (<short title>) ──▶ ch03 (<short title>)
                                 │
                                 └──▶ ch04 (<short title>) ──▶ ch06 (<short title>)

Optional / Enrichment:
  ch05 (<short title>) [requires ch02]
```

- **Fast Core Track**: `<ch01 → ch02 → ...>`
- **Full Rigor Track**: `<all chapters + appendices>`

---

## Core Pillars & Unifying Principles
<!-- ~1,500 tokens: the textbook's foundational axioms, master laws, central theorems,
     and unifying worldview. Exact names, LaTeX, and validity regimes. -->

<generate ~1,500 tokens of the book's deepest unifying principles, laws, and theorems>

---

## Chapter Index

| # | Title | Prerequisites | Core Concepts, Theorems & Equations |
|---|---|---|---|
| [ch01](chapters/ch01-<slug>.md) | <Title> | External: <...> | <key theorems/equations> |
| [ch02](chapters/ch02-<slug>.md) | <Title> | ch01 | <key theorems/equations> |
...

## Topic, Theorem & Equation Index
<!-- Alphabetical. Major concepts, named theorems, laws, and equations → chapter(s). -->
- **<Concept / Theorem (中文术语 if bilingual)>** → ch<N>[, ch<M>]

## Supporting Files
- [glossary.md](glossary.md) — global conventions, master symbol/units table, and rigorous definitions
- [patterns.md](patterns.md) — problem-solving playbook, proof strategies, and counterexample gallery
- [cheatsheet.md](cheatsheet.md) — core theorems, equations, validity regimes, and method-selection rules
- Full text: `<output_text from metadata.json>` — grep for raw details omitted from chapter guides (local extraction, not shipped)

---

## Scope & Limits
This skill is grounded strictly in *<Full Title>* by <Author(s)>. Notation and sign conventions follow this edition.
<if images_dropped > 5: Note that N embedded diagrams/figures were not extracted — consult the textbook for exact figures.>
<if PDF fallback occurred: Note that PDF text-layer fallback was used — verify dense equations against the printed/PDF textbook when marked.>
````

*(For Mode 2 Search & Read, omit the `Full text:` line and append the provenance & coverage summary from `references/search-and-read.md` under `Scope & Limits`.)*

---

## Step 9.5 — Scan the generated skill

Before reporting success, loading the skill, or publishing it, run the advisory security scan:

```bash
SKILL_CONVERTER_ROOT="$(cd "$(dirname "$SCRIPT_PATH")/.." && pwd)"
"$PYTHON_BIN" "$SKILL_CONVERTER_ROOT/tools/scan_generated_skill.py" "$SKILLS_HOME/<skill_name>"
```

If the scanner exits non-zero, stop and ask a human to review its file/line findings. Do not silently rewrite generated files, and do not load or publish until findings are resolved or explicitly accepted.

---

## Step 10 — Cleanup and report

If the host is Claude Code and `SKILLS_HOME` is `~/.agents/skills` (personal default), expose the skill via symlink and **read the link back** to verify disk state:

```bash
mkdir -p "$HOME/.claude/skills"
LINK="$HOME/.claude/skills/<skill_name>"
TARGET="$HOME/.agents/skills/<skill_name>"
if [ -d "$LINK" ] && [ ! -L "$LINK" ]; then
  CLAUDE_STATUS="skipped-realdir"
else
  ln -sfn "$TARGET" "$LINK" 2>/dev/null || true
  if [ -L "$LINK" ] && [ "$(readlink "$LINK")" = "$TARGET" ]; then
    CLAUDE_STATUS="linked"
  elif [ -e "$LINK" ]; then
    CLAUDE_STATUS="copy"
  else
    CLAUDE_STATUS="absent"
  fi
fi
```

Do not hard-fail if symlink creation fails (e.g., Windows without Developer Mode); report `CLAUDE_STATUS` accurately. Skip this block for host-private or project-local roots.

Then remove **only the work directory created by this run** (`Workdir ->` / `metadata.json`'s `workdir` field):

```bash
rm -rf "$WORKDIR"
```

Report completion to the user:

```
✅ Textbook Tutor Skill created: $SKILLS_HOME/<skill_name>/

📚 Textbook: <Full Title> — <Author> (<Math / Physics / Mathematical Physics>)
📄 Pages: ~<N> | Chapters: <N> | Conventions: <one-line summary>

Files generated:
  SKILL.md       — teaching protocol + dependency roadmap + core pillars (~X tokens)
  chapters/      — <N> chapter study guides                              (~X tokens total)
  glossary.md    — notation, conventions & definitions                   (~X tokens)
  patterns.md    — problem-solving, proof strategies & counterexamples   (~X tokens)
  cheatsheet.md  — core theorems, equations & validity regimes           (~X tokens)
  ─────────────────────────────────────────────────────────────────────
  Total skill size: ~X tokens (chapters & references load on demand)

Guided Study Usage:
  Ask <skill_name> roadmap              → view dependency graph & learning path
  Ask <skill_name> learn ch01           → guided chapter walkthrough with checks
  Ask <skill_name> explain <concept>    → intuition + rigorous definition + limits
  Ask <skill_name> derive <theorem>     → interactive proof / derivation coaching
  Ask <skill_name> hint <problem>       → 4-level tiered hints (no spoilers)
  Ask <skill_name> quiz ch01            → diagnostic concept & counterexample quiz

Discoverable by: <accurate report from chosen destination & CLAUDE_STATUS>
```

---

## Step 11 — Publish to GitHub (optional)

Offer once after Step 10 — **only if the Step 9.5 scan passed**:

> "Want me to publish this textbook skill to GitHub so any Agent Skills host can install it with `npx skills add`? (yes / skip)"

If declined, stop. If accepted:
- **Separate closed visibility question (hard rule):** Ask `"Private or public repository? Reply with one word: private or public."` Default to `--private` in every case unless the reply **is the bare word `public`** (never substring-match sentences like "the book is public domain").
- **Copyright gate:** Skills derived from third-party copyrighted textbooks **must stay private**. Allow `--public` only when the source is openly licensed, the user's own notes, or explicitly authorized for public redistribution.
- **Nested-repo guard:** Check `git -C "$SKILLS_HOME/<skill_name>" rev-parse --show-toplevel`. If already inside a git repo (e.g. project-local root), copy to a scratch directory before `git init`, and warn that the local folder has no remote.
- Add a concise `README.md` inside the published repo (without overwriting existing files), then run:

```bash
cd "$SKILLS_HOME/<skill_name>"
git init -b main
git add -A
git commit -m "Add <skill_name> textbook tutor skill"
gh repo create <repo_name> --private --source . --push
# Substitute --public ONLY when the bare-word rule AND copyright gate both pass
```

---

## Update / Fold-in Workflow

When merging new chapters, lecture notes, errata, or problem sets into `$SKILLS_HOME/<skill_name>/`:
1. **Inspect existing skill:** Read `SKILL.md` (conventions, dependency graph, Chapter & Topic Indexes), list `chapters/`, and read `glossary.md`, `patterns.md`, and `cheatsheet.md`.
2. **Classify new material:** Distinguish revisions/supplements to existing chapters (e.g., extra proofs, errata, problem sets) from brand-new chapters (continue numbering after the highest `chNN`).
3. **Write/update chapter study guides** per Step 7, preserving consistent notation and updating `Prerequisites` / `Connections`.
4. **Merge supporting files:**
   - `glossary.md`: merge new symbols (flagging any convention clashes!) and alphabetize definitions with merged `(Ch M, Ch N)` citations.
   - `patterns.md`: fold in new problem-solving/proof strategies and counterexamples (keep under ~2,500 tokens).
   - `cheatsheet.md`: integrate new theorems, equations, validity regimes, and method-selection rules.
5. **Update master `SKILL.md`:** Refresh metadata, Knowledge Dependency Graph edges, Core Pillars (keep under 4,000 tokens), Chapter Index, and Topic/Theorem/Equation Index.
6. **Scan, cleanup & report:** Run Step 9.5, Step 10, and summarize newly added chapters, dependency edges, theorems, and notation entries.

---

## Quality Rules

1. **Teach structure and intuition, not recaps** — always connect *why* (motivation/picture) with *what* (rigorous statement) and *when* (validity regime).
2. **Preserve prerequisite integrity** — every chapter explicitly links what it requires and what it unlocks.
3. **Never spoil exercises** — chapter self-checks and the generated `SKILL.md` must enforce tiered hints (`H1 → H2 → H3 → Full Solution on request`).
4. **Enforce textbook notation & conventions** — record units, sign/metric choices, and overloaded symbols explicitly; never silently switch conventions.
5. **State exact hypotheses & validity regimes** — a theorem without its hypotheses or a physical law without its approximations is misleading.
6. **Formula & diagram honesty** — use valid LaTeX; never guess corrupted coefficients/signs or fabricate unextracted diagrams; tag uncertainties `[Verify against textbook]`.
7. **Proof roadmaps, never verbatim copying** — capture logical architecture and key tricks compactly; never dump raw textbook prose.
8. **Bilingual clarity** — follow the textbook's language for the skill body, annotate key terminology bilingually when useful, and keep interactive tutoring natural in Chinese or English.
9. **Front-load pedagogy in `SKILL.md`** — put Teaching Protocol and Knowledge Dependency Graph first so compaction never strips tutoring behavior.
10. **On-demand depth** — keep `SKILL.md` under 4,000 tokens; put full chapter walkthroughs, worked examples, and self-checks inside `chapters/`.
