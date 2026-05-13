---
name: generate-revision-notes
description: Use when the user wants to generate revision notes from lecture content for a specific topic — produces a structured Markdown file with LaTeX math, pseudocode, and diagrams following either a built-in default style or a user-specified reference style
---

# Generate Revision Notes

## Overview

Generate structured Markdown revision notes from lecture content (extracted PDF text or provided notes). The skill applies a consistent style — either a built-in default or an imitated style from user-specified reference notes. Output is a single `.md` file with LaTeX math, pseudocode, self-contained Mermaid diagrams, and a mandatory feedback section.

**Core principle:** Transform raw lecture content into exam-oriented, well-structured revision notes with consistent formatting, proper math rendering, and clear visual aids — all in a single portable Markdown file.

**Companion skills:** Use the `pdf` skill to extract text from lecture PDFs BEFORE invoking this skill. This skill accepts already-extracted text only.

## When to Use

**Trigger phrases:**
- "完成 XX 的笔记" / "给 XX 做一份复习笔记"
- "参考 YY 风格，阅读 ZZ 课件，完成 XX.md"
- "整理 XX 课件到笔记"
- "generate revision notes for XX"

**Prerequisites before invoking this skill:**
- Lecture content has already been extracted (via the `pdf` skill or user-provided text)
- Target topic is clearly specified

**When NOT to use:**
- The user wants LaTeX/PDF output — that is a separate workflow
- The user wants a chat-only summary without file creation
- The user is asking about homework solutions or essay writing
- The source is not lecture/course content (e.g., research papers, documentation)

## Default Style Specification

When no style reference is provided, use this built-in style.

### Document Structure

```
# {Course Code} - {Term} - Revision Notes {N} - {Topic Name}
## {N}.{M} Section Name
### {N}.{M}.{K} Subsection Name
```

- **Title**: Course code and term are derived from context (CLAUDE.md, directory names, or user). If unavailable, use `{Course Code}` and `{Term}` as placeholders and flag in feedback.
- **Numbering**: Auto-detect the next revision notes number N by scanning existing `.md` files in the target directory. If none exist, start at 1.
- **Section numbers**: Prefix all sections with `{N}.{M}` where M increments sequentially. Subsections use `{N}.{M}.{K}`.

### Text Conventions

| Element | Format | Usage |
|---------|--------|-------|
| Key concepts/terms | `**bold**` | First occurrence of important terms; include English in parens for translated terms |
| `> **Key**: ...` | Blockquote | Central insight, the "aha" behind an algorithm or proof — the one thing to remember |
| `> **Idea**: ...` | Blockquote | Intuition or high-level approach before diving into details |
| `> **Note**: ...` | Blockquote | Important caveat, boundary condition, or non-obvious clarification |
| `> **Proof**: ...` | Blockquote | Proof sketch with step-by-step inductive or deductive reasoning |

### Math

- Inline: `$...$` for short expressions, variable names, inline sums
- Display: `$$...$$` for standalone equations
- Multi-line aligned: `\begin{aligned}...\end{aligned}` inside `$$...$$`
- Never use Unicode math symbols as substitutes for LaTeX

### Code

- Pseudocode: ` ```python ` blocks (Python syntax is readable even for non-Python algorithmic pseudocode)
- Algorithm descriptions: numbered steps before the code block
- Time complexity: `$O(...)$` inline

### Tables

Use markdown tables for:
- Case analysis (condition → result)
- Complexity comparisons (algorithm → time → space)
- Problem classifications (problem → in P? → in NP? → NPC?)

### Tone

- Concise and exam-oriented — every line should earn its place
- Prefer single-line bullets over multi-paragraph prose
- Multi-paragraph prose only for proofs that genuinely need it
- No narrative filler, no "in this section we will learn..."

## Generation Workflow

Follow this 6-step pipeline in order. Do not skip steps or reorder them.

```
User request
     │
     ▼
┌──────────┐
│ 1. INTAKE │  Parse topic, source content, style reference, numbering
└────┬─────┘
     ▼
┌──────────┐
│ 2. STYLE  │  Load built-in default OR extract patterns from reference .md
└────┬─────┘
     ▼
┌──────────┐
│3. ANALYZE │  Scan content: concepts, formulas, algorithms, proofs, diagrams
└────┬─────┘
     ▼
┌──────────┐
│4. GENERATE│  Write the .md file with consistent style, math, code, diagrams
└────┬─────┘
     ▼
┌──────────┐
│5. VERIFY  │  Coverage, style compliance, no placeholders, valid LaTeX
└────┬─────┘
     ▼
┌──────────┐
│6. FEEDBACK│  Append structured feedback section to the .md file
└──────────┘
```

### Step 1: Intake

From the user request, extract:

1. **Topic**: The specific subject area (e.g., "NP", "Dynamic Programming", "Divide & Conquer")
2. **Source content**: Either text provided directly by the user, or a path to read. If a path points to a directory, read all text-based files within it. The `pdf` skill must have already been used to extract text from any PDFs — this skill does NOT read PDFs.
3. **Style reference** (optional): Path to an existing `.md` file or directory of `.md` files to imitate
4. **Numbering**: Scan the target output directory for existing files matching the naming pattern. Infer the next number N. If the directory has files like `D&C.md`, `DP.md`, `graph.md`, `greedy.md`, `maxflow.md` and the new topic is "NP", infer N = 6 (next in sequence) based on ordering context.

### Step 2: Style

**If no style reference given:**
Use the Default Style Specification (Section above) as-is.

**If a style reference path is given:**
Read all `.md` files in the reference directory (or the single file). Extract these patterns:

| Pattern | Extraction method |
|---------|-------------------|
| Title format | Regex match `# ...` lines; note structure |
| Section heading format | Regex match `## X.Y ...` lines; capture numbering scheme |
| Blockquote tags | Find all `> **Tag**:` patterns (Key, Note, Proof, Idea, etc.) |
| Math delimiters | Count `$...$` vs `$$...$$` usage; note alignment environments |
| Code block languages | Collect all ` ```lang ` tags |
| List style | `-` vs `*` vs `1.` for enumerations |

**Apply with fallback:** Override defaults with extracted patterns. Where a pattern is absent or ambiguous in the reference, keep the built-in default for that category. Report all decisions in the feedback section (which patterns were auto-detected, which used defaults).

### Step 3: Analyze

Scan the source content to build a content map:

- **Concepts**: Major definitions, theorems, problem types, classifications
- **Formulas**: Mathematical expressions requiring LaTeX — note whether inline or display
- **Algorithms**: Step-by-step procedures needing pseudocode
- **Proofs**: Reasoning chains needing `> **Proof**:` blockquote formatting
- **Diagrams**: Visual candidates (graphs, reduction trees, flow networks, state machines, data structures)

**Diagram triage:** For each diagram candidate, classify:
- Specialized (B+ tree, Gantt chart, ER diagram, UML) → search MCP tools first
- General (graph, network, flowchart, state machine, tree) → Mermaid
- Simple structural (set relations, text layouts) → Mermaid, fall back to ASCII only if Mermaid can't express it

### Step 4: Generate

Write the `.md` file to the target path. Rules:

1. **Apply style consistently** — same heading levels, same blockquote tags, same math delimiters throughout
2. **Math**: All formulas in proper LaTeX. Validate that braces/parens are balanced.
3. **Algorithms**: Python pseudocode with meaningful variable names. Place code block after the English/Chinese description.
4. **Diagrams**: Follow the Diagram Handling section (below) for priority and fallback.
5. **Numbering**: Sections numbered `## {N}.{M}` with M starting at 1 and incrementing. Subsections under section `{N}.{M}` numbered `### {N}.{M}.{K}`.
6. **Content ordering**: Prefer logical dependency order — foundational concepts first, then algorithms/proofs building on them, then applications/extensions.

**Target file path convention:**
- Default: `revision_notes/{Topic}.md` relative to the project root (or as specified by user)
- If `revision_notes/` does not exist, place in current working directory

### Step 5: Verify

Before reporting completion, check ALL of the following:

- [ ] Every major concept/lecture segment from the source is represented
- [ ] No placeholder text (`TBD`, `TODO`, `...`, incomplete sentences)
- [ ] All LaTeX math is syntactically valid (balanced braces, correct delimiters)
- [ ] All section headings follow the numbering convention
- [ ] Style is internally consistent (same tags, same math style throughout)
- [ ] Diagrams are present where identified as needed (not skipped)
- [ ] Code blocks specify a language

If any check fails, fix the issue and re-verify.

### Step 6: Feedback

Append a `## Feedback` section at the END of the generated `.md` file. This is mandatory — never skip it. Include:

```markdown
## Feedback

### Content Ambiguities
- [List any content that was unclear or could be interpreted multiple ways]

### Assumptions Made
- [List assumptions made during generation: algorithm interpretations, notation choices, content ordering decisions]

### Diagram Decisions
- [For each diagram: what approach was used (ASCII/Mermaid/MCP), and if fallback was triggered, why]

### Coverage Notes
- [Sections where source content was thin and the note may be incomplete]
- [Any lecture segments that appeared to be missing from the source]

### Style Decisions (if imitation mode)
- [Patterns auto-detected from reference files]
- [Patterns where built-in defaults were used because reference was ambiguous]
```

## Diagram Handling

Follow this priority order. Never skip a tier without trying it first.

### Tier 1: MCP Tool Search (Specialized Diagrams)

For domain-specific diagrams where dedicated rendering tools exist:
- **B+ tree, B-tree, binary search tree** → search `mcp__ide__executeCode` or web for tree-drawing approaches
- **Gantt chart** → search for Gantt chart rendering methods
- **ER diagram, UML** → search for entity-relationship or UML diagram tools
- **State machine, DFA/NFA** → search for automaton drawing methods

**Search protocol:**
1. Use available MCP tools to search for rendering approaches specific to the diagram type
2. If a viable approach is found, use it and embed the output in a code block with the appropriate language tag
3. If no viable MCP approach, fall back to Mermaid (Tier 2)
4. Document the decision in the Feedback section

### Tier 2: Mermaid (General Diagrams)

Use Mermaid for all general diagrams. Mermaid is natively supported by Markdown Preview Enhanced and most Markdown renderers. **Always prefer Mermaid over ASCII.**

- Place in ` ```mermaid ` code blocks
- Use the appropriate Mermaid diagram type for the content:
  - `graph TD/LR` — directed/undirected graphs, trees, flow networks
  - `flowchart TD/LR` — process flows, algorithm steps
  - `stateDiagram-v2` — state machines, DFAs, NFAs
  - `classDiagram` — class/type hierarchies
  - `gantt` — Gantt charts (simple ones; use MCP search for complex ones)
- Keep diagrams minimal and readable — use short labels, avoid excessive styling
- Use `---` for undirected edges, `-->` for directed edges, `-- text -->` for labeled edges

Example (graph):
```mermaid
graph LR
    A[Source s] -->|capacity c| B[t]
```

Example (flowchart):
```mermaid
flowchart TD
    A[Start] --> B{Condition?}
    B -->|Yes| C[Action 1]
    B -->|No| D[Action 2]
```

### Tier 3: ASCII / Plain Text (Last Resort)

Use ONLY when Mermaid cannot express the diagram (e.g., certain mathematical constructions, or when Mermaid syntax is too verbose for very simple relations):
- Simple set relations (P ⊆ NP ⊆ NPC)
- Reduction chains (SAT → CNFSAT → 3SAT → ...)
- Text-based structural layouts

Format: ` ```text ` or ` ``` ` block with monospaced alignment.

### Tier 4: Text Description (Last Resort for Complex Diagrams)

If neither MCP, Mermaid, nor ASCII approaches work:
- Write a clear text description of what the diagram should show
- Note in the Feedback section that manual diagram creation is needed

## Quick Reference: Diagram Types

| Diagram type | First try | Fallback |
|-------------|-----------|----------|
| NP reduction tree | Mermaid | ASCII |
| Graph (vertices + edges) | Mermaid | ASCII |
| Flow network | Mermaid | ASCII |
| Tree data structure | MCP search | Mermaid |
| Gantt chart | MCP search | Mermaid |
| State machine / automaton | MCP search | Mermaid |
| Set relation diagram | Mermaid | ASCII |
| Algorithm flowchart | Mermaid | ASCII |
| Geometric construction | Mermaid | Text description |

## Dependencies

### Required Tools

| Tool | Purpose | Verification |
|------|---------|-------------|
| Markdown Preview Enhanced (VSCode) | Render LaTeX math, Mermaid diagrams, and code blocks in preview | Check extension is installed |
| `enableScriptExecution: true` in MPE settings | Allow script execution for Mermaid rendering in preview | Verify in VSCode `settings.json` |

> **Note**: Mermaid is natively supported by Markdown Preview Enhanced and most modern Markdown renderers (GitHub, GitLab, etc.). No additional build tools are required.

### Required Skills

- **`pdf`** — Must be used BEFORE this skill to extract text from lecture PDFs. This skill accepts already-extracted text only. Never invoke `pdf` from within this skill.

### Forbidden Skills

- **`summarize-slides`** — MUST NEVER be loaded, invoked, or referenced by this skill. `summarize-slides` is an open-source slides-to-LaTeX summary skill targeting `.tex`/`.pdf` output with Chinese-first style. It conflicts with this skill's `.md` output format and generation workflow. The two skills serve different output formats and must remain entirely independent.

## Common Failure Modes

- Skipping the Analyze step and generating notes directly — leads to poor structure
- Omitting the Feedback section — it is mandatory, not optional
- Using `summarize-slides` for `.md` output — forbidden, different output format
- Skipping diagram candidates identified during analysis
- Generating Mermaid without the ` ```mermaid ` language tag
- Inconsistent section numbering (e.g., `## 6.1` then `## 7.2`)
- Using Unicode math symbols instead of LaTeX
- Writing multi-paragraph prose where a bullet list would suffice
- Omitting English terms for translated technical concepts

## Red Flags — STOP and Fix

- No Feedback section appended to the generated `.md`
- `summarize-slides` skill was invoked or considered
- Placeholder text in the output (`TBD`, `...`, incomplete sentences)
- Diagram candidate identified in analysis but missing from output without explanation
- Section numbering gaps or inconsistencies
- Mermaid syntax errors in diagram code blocks

**All of these mean: fix the issue before reporting completion.**

## Rationalization Table

| Excuse | Reality |
|--------|---------|
| "The Feedback section isn't needed for this one" | Feedback is mandatory — it captures assumptions and ambiguities the user needs to know. |
| "I can use summarize-slides to help" | Never. The two skills have conflicting output formats and must remain independent. |
| "ASCII art is good enough for this graph" | If the graph is non-trivial, try Mermaid first. ASCII is only for the simplest structural diagrams. |
| "I'll add the diagram later" | Diagrams identified during analysis must be included now. Missing diagrams degrade the notes. |
| "The user didn't specify a style so I'll wing it" | The built-in default style exists for this reason. Always apply it consistently. |
| "This content is too dense for bullets" | Decompose further. If genuinely impossible, a short paragraph is acceptable — but never a wall of text. |
| "I already read the content, I can skip the Analyze step" | The Analyze step produces an explicit content map that prevents missed sections. Skipping it leads to coverage gaps. |
