# PYQ Pattern Mining · Physical Education (048)

Every CBSE Class 12 Physical Education board paper and marking scheme she supplies, mined into a verified question ledger. Ported on 2026-12-14 from her Maths (041) mining project (the one furthest along: Batch 0, 2026 and 2025 mined and year-checked), which carries every rule her Physics (042) project learned. Like Maths, this repository mines papers, sample papers and marking schemes only; patterns wait for the pattern phase, and packs, mocks and predictions are the Mining Instructor's, in the `MINING-INSTRUCTOR` repository.

## Files
| File | What it is |
|---|---|
| `CLAUDE.md` | Read first by every session: authority, truth rules, boot, the per-paper loop, her decisions |
| `PHE-00-CUSTOM-INSTRUCTIONS.md` | The project's law (CI§) |
| `PHE-02-PROTOCOL.md` | Schemas, reading rules for a PE page, blueprint class P37 with its "attempt any N" sections, registers (P§) |
| `PHE-03-MISTAKES-LEDGER.md` | Every lesson from the Physics project, carried as history |
| `PHE-04-CBSE-INTELLIGENCE.md` | What is known of PE (048) papers and CBSE's rules, each fact labelled VERIFIED, REPORTED or RECALLED |
| `PHE-05-SYLLABUS-2026-27.csv` | The syllabus, ten units, topic by topic (RECALLED; Batch 0 verifies every row and fills the unit marks) |
| `PHE-06-ARCHETYPE-SEED.csv` | 74 DRAFT patterns to start from; none counts until a real question verifies it |
| `PHE-07-CLAUDE-CODE-RUNBOOK.md` | Procedures and commands (R§) |
| `PHE-08-YEAR-PLAYBOOK.md` | How a year is mined (Y§) |
| `PHE-09-WORK-PLAN.md` | The order of work and its arithmetic |
| `PHE-10-PATTERN-SORTING.md` | How every row gets its pattern (S6): only in a `Patterns <year>.` session, when the Mining Instructor plans it |
| `RULE-CARD.md` | The readers' rules, with section B-PHE for reading PE |
| `.claude/agents/phe-reader.md` | The reader subagent |
| `pyqkit.py`, `phe_code_env.py`, `phe_gate.py`, `phe_marks.py`, `phe_s6.py` | The kit and tools, tested on her real PE papers at the port |
| `outputs/tools/` | Claude Code's own helpers: page bands, crop sheets, the paper and scheme worksheets, the usage measure, the notes filer |
| `PORT-PROGRESS.md` | What the port did, step by step |

## What is different from Maths
- **One paper per exam**, Q.P. Code 75 (main) and 75/S or 75/7 (compartment): no regional sets, so no sibling units; each paper is its own series origin.
- **Sections answered in part** ("Attempt any 5" in B and C, "any 3" in E): written `B:any5;C:any5;E:any3` in the blueprint's choice rule, so the kit totals each paper to 70.
- **New question types** FIX (fixtures), ASN (asanas), TST (fitness tests), and scheme line kinds `point`, `procedure`, `fixture`; registers rebuilt for PE.

## How it starts
1. She adds, once, to the root of this repository: the official 2026-27 Physical Education syllabus PDF and the 2026-27 sample paper with its marking scheme. Her year papers are already in `phe-2026`, `phe-2025-` and `phe-2024`; the schemes go in `phe-2026-ms` (and one repository per year's schemes, any name).
2. In a session on this repository, with those repositories added, she types `Batch 0.`; then `Go.` each session after that.
3. Patterns (only when the Mining Instructor plans them): `Patterns <year>.` in a session on this repository. Packs, mocks, tests and predictions: a session on the `MINING-INSTRUCTOR` repository.
