# Generate Revision Notes

A skill for Claude Code that generates structured, exam-oriented Markdown revision notes from lecture content.

## What it does

Turns raw lecture text (extracted from PDFs or provided directly) into a single self-contained `.md` file with:

- **Consistent structure** — numbered sections, logical dependency ordering
- **LaTeX math** — inline `$...$`, display `$$...$$`, and `\begin{aligned}` environments
- **Pseudocode** — Python-syntax code blocks for algorithms with complexity annotations
- **Mermaid diagrams** — flowcharts, graphs, state machines, Gantt charts, and more
- **Mandatory Feedback section** — documents assumptions, ambiguities, and diagram decisions

## When to use

- "完成 NP 的复习笔记"
- "参考 existing_notes/ 风格，阅读 lecture/ 课件，完成 DP.md"
- "generate revision notes for dynamic programming from this lecture text"
- Any time you need structured revision notes from course materials

## Quick start

### Basic usage

```
User: 完成 NP 的笔记，材料在 lecture_content/np.txt
```

Claude Code will load this skill, follow the 6-step pipeline, and produce `revision_notes/NP.md`.

### Style imitation

Point to a reference notes directory and the skill will extract heading formats, blockquote tags, math conventions, and code block styles from it:

```
User: 参考 ref_notes/ 的风格，为 Divide & Conquer 生成笔记，材料在 content/dc.txt
```

## Prerequisites

1. **Extract text first** — use the [pdf skill](https://github.com/anthropics/claude-code) to extract text from lecture PDFs before invoking this skill. This skill does NOT read PDFs directly.
2. **Markdown Preview Enhanced** (VSCode) — for rendering LaTeX math and Mermaid diagrams in preview. Enable `enableScriptExecution` in MPE settings.

## How it works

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

## Output conventions

| Element | Format |
|---------|--------|
| Key concepts | `**bold**` with English terms in parentheses |
| Central insights | `> **Key**: ...` blockquotes |
| Intuition/approach | `> **Idea**: ...` blockquotes |
| Important caveats | `> **Note**: ...` blockquotes |
| Proof sketches | `> **Proof**: ...` blockquotes |
| Math | `$...$` inline, `$$...$$` display |
| Code | ` ```python ` blocks |
| Diagrams | Mermaid (` ```mermaid `) with ASCII fallback |

## Diagram handling

Diagrams follow a strict priority order:

1. **MCP tools** — specialized diagrams (B+ trees, Gantt charts, ER diagrams, automata)
2. **Mermaid** — general diagrams (graphs, flowcharts, state machines, class diagrams)
3. **ASCII/Text** — last resort for simple structural relations
4. **Text description** — when nothing else works; flagged for manual creation

## Dependencies

- **pdf skill** — must be used before this skill to extract text from lecture PDFs
- **Markdown Preview Enhanced** (VSCode extension) — for rendering output
- Not compatible with the `summarize-slides` skill (different output format)

## Tone

Concise, exam-oriented, bullet-heavy. Every line earns its place. No narrative filler. No "in this section we will learn..." prose.

## License

See the repository license.
