# Port progress · Physical Education (048), from the Maths (041) instructions

Ported on 2026-12-14 from `maths-mining-instructions` (main at its B03 merge, 2026-12-12: Batch 0, 2026 and 2025 mined, the 2025 year check done). Maths was chosen because it is the furthest along of her mining projects, and it already carries every Physics lesson and her decisions of 2026-12-04 (papers only, patterns later, packs in `MINING-INSTRUCTOR`). The generic helper fixes her Chemistry project made after the Maths port are folded in too.

- [x] 1. Copied every Maths instruction, tool and helper, renamed MAT → PHE and `mat_` → `phe_`. The Maths vault, logs, reports and sample-paper PDF are not copied: PE starts its own vault at Batch 0.
- [x] 2. Kit (`pyqkit.py`, edition 2026-12-14) for PE:
  - **Codes.** It finds the bare code `75` and treats `75/S` as compartment. A paper is a PE paper when its code starts with 75.
  - **"Attempt any N" sections.** BLUEPRINTS `choice_rule` takes `<section>:any<N>`. The paper check counts only the top N questions of such a section, so a PE paper totals 70 (it would total 80 otherwise).
  - **Question types.** New q_types FIX (fixtures), ASN (asanas) and TST (fitness tests).
  - **Scheme lines.** New step kinds `point`, `procedure` and `fixture`.
  - **Registers.** R01–R08 rebuilt for PE.
  - **Blueprint.** Blueprint class P37, with the PE default sections and choice positions for the mock planner.
- [x] 3. The other tools:
  - **Gate (`phe_gate.py`).** The year planner treats a code of one or two parts (75, 75/S, 75/7) as its own series. So the main and compartment papers are never siblings, and no S4 lines are written.
  - **`phe_s6.py`.** Pattern codes are `PE-<unit>-<serial>`.
  - **`phe_marks.py`.** It reads the PE scheme heading.
  - **Paper and scheme worksheets.** The Chemistry fixes are folded in: footer codes, figure ids in copied rows, and answers that start at 17A/17B or after a bare SECTION A line.
- [x] 4. Documents:
  - **CLAUDE.md.** PE facts, the truth rule on what must come from the image (names, marks, fixtures, asanas, BMI and other formulae), and her work order: Batch 0, then 2026 → 2025 → 2024 → older, on PE's own track.
  - **PHE-00 and PHE-02.** PE notation, figure kinds, question types, scheme "value points", blueprint class P37 and the any-N rule.
  - **RULE-CARD.** Section B-PHE: how a PE page is read.
  - **Reader agent.** Reads section B-PHE.
  - **PHE-03, PHE-07, PHE-08 and PHE-10.** They keep every procedure and lesson, marked as carried history. PHE-08 Y§2 has a PE note on the three papers the inventory gets wrong.
- [x] 5. PHE-05 syllabus: 42 topics in 10 units, RECALLED (the official 2026-27 PDF was not in any repository). Batch 0 verifies every row and fills the unit marks. PHE-06: 74 DRAFT patterns.
- [x] 6. PHE-04 (every fact labelled VERIFIED, REPORTED, RECALLED or UNK; paper facts read from the text layers of her five PE papers), PHE-09 work plan, README.
- [x] 7. Batch 0 rehearsed in a sandbox on copies of her real PE repositories, with a synthetic sample paper, scheme and syllabus and a local remote. Nothing reached GitHub.
  - **Setup.** It stops without `--init` (exit 4). With `--init` it starts batch 0, with the rule card in notes/. Seed: 42 syllabus rows and 74 patterns; validate 16/16.
  - **Inventory.** It found all six of her papers, with codes 75, 75/S and 75/7, and 75/S marked compartment. It got three wrong or weak, and Y§2 now says how each is settled on page 1:
    - 75/7 was filed MAIN; it is the July 2026 compartment paper.
    - The 2026 main has no year.
    - The image-only 2024 main has no kind and no code.
  - **Gate.** An S1 identity unit went through check and commit, packed and pushed. The 2026 and 2025 year plans came out with each paper its own series, no sibling lines, and S6–S8 DEFERRED.
  - **Paper check.** A synthetic 37-question paper totals 70/70 under `B:any5;C:any5;E:any3`. A missing question and a wrong any-N rule are caught. A section with both an any-N rule and an OR question (`C:any5;C:27`) also adds up.
  - **Marks helper.** It reads a real PE paper.
  - **New session.** It restored the vault as B01 (16/16), and `--init` was then refused (exit 7).
- [ ] 8. Merged by her pull request. Then Batch 0, in a new session (README, "How it starts").
