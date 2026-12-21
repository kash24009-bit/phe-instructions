# B06-SYL · official PE (048) syllabus 2026-27, read on the page images (batch 6)

File FL-5a063f5bdc = /home/user/phe-instructions/outputs/sources/PhysicalEducation_SecP2_2026-27.pdf (26 pp, born-digital A4, Arial, text layer present).
Pages read: p1, p3-p25 as 180 dpi top/bottom bands (`phe_bands.py`; a whole A4 page at 180 dpi is 2105 px, over the 1568 px image limit, so the brief's whole-page `p<p>` renders were replaced by bands), in `/home/claude/render/B06-SYL/bands/p<N>-top.png` / `-bot.png`.
400 dpi crops: `/home/claude/render/B06-SYL/crops/` (headers), `/home/claude/render/B06-SYL/crops400/` (19 crops), tiled into `/home/claude/render/B06-SYL/sheets/` (weight_1-4, u3_1-4, u67_1-6, xi_1-3).
Draft compared: `/home/claude/render/B06-SYL/DRAFT-text-layer-class12.txt`. The text layer was used only to cross-check (it agrees with every hyphen and dash the image shows).

Conventions here: words split only by a line wrap inside a narrow cell ("Responsibiliti / es", "Katichakrasan / a") are joined; a hyphen or dash that the page prints is kept, also when it falls at a line end (marked "line-end hyphen"; whether a space follows it cannot be seen). Spellings are as printed; (sic) marks the ones that differ from the usual spelling.
Labels: CONFIRMED = the image agrees with the draft; DIFFERS = the image differs (printed text given); PRINTED = no draft line exists for this item, text read from the image; UNK = unreadable (none in this unit).

## 1. Session in the headers

- p1: "Physical Education (Subject Code 048)" / "Class XI-XII (2026-27)". PRINTED. Image: bands/p1-top.png; 400 dpi crop crops/p1-head-01.png.
- p13: "Physical Education (Subject Code 048)" / "Class XII (2026-27)". PRINTED. Image: bands/p13-top.png; crop crops/p13-head-13.png.
- p3 (checked too): "Class XI (2026-27)". Crop crops/p3-head-03.png.
- "(2025-26)" struck through? NO. The images (180 dpi and 400 dpi crops) show only "(2026-27)": no "(2025-26)" and no strike-through line is visible on p1, p3 or p13. The live session is (2026-27).
- Text-layer note (cross-check only): the text layer of p1, p3 and p13 also holds a hidden "(2025-26)" header line at almost the same position (p1 "Class XI-XII ... (2025-26)", p3 "CLASS XI (2025-26)", p13 "Class XII (2025-26)"; pdftotext -bbox). It does not render: it is covered by the "(2026-27)" header. A text-layer-only reader would see both sessions; the page shows one.

## 2. Class XII weightage table (p13)

Image: bands/p13-top.png, bands/p13-bot.png; values on 400 dpi crops sheets/weight_1.png, sheets/weight_2.png (crops400/p13-weight.png). PRINTED (the draft has no weightage table).
Header: "UNIT NO. | UNIT NAME | THE WEIGHTAGE (MARKS) ALLOTTED".

| Unit no. | Unit name (as printed) | Weightage (as printed) |
|---|---|---|
| UNIT 1 | Management of Sporting Events | 05 + 04b* |
| UNIT 2 | Children and Women in Sports | 07 |
| UNIT 3 | Yoga as Preventive measure for Lifestyle Disease | 06+01 b* |
| UNIT 4 | Physical Education & Sports for (CWSN) | 04+04 b* |
| UNIT 5 | Sports & Nutrition | 07 |
| UNIT 6 | Test and Measurement in Sports | 08 |
| UNIT 7 | Physiology & Injuries in Sport | 04+04 b* |
| UNIT 8 | Biomechanics and Sports | 10 |
| UNIT 9 | Psychology and Sports | 07 |
| UNIT 10 | Training in Sports | 09 |
| PRACTICAL (LAB)# | Including 3 Practical | 30 |
| TOTAL | Theory 10 + Practical 3 | Theory 70 + Practical 30 = 100 |

- Spacing as printed: "05 + 04b*" (spaces round +, no space before b*); "06+01 b*", "04+04 b*" (no spaces round +, a space before b*). "b*" is bold italic.
- Note line (bold), as printed: "Note: b*are the Concept based questions like Tactile diagram/data interpretation/case base study for visually Impaired Child" (no space after "b*", no full stop).
- Sum check (script): the printed unit values add to 67 + 13 (b*) = 80, not the printed "Theory 70". Class XI (p3) adds to 58 + 12 = 70. Reported as a printed inconsistency of the syllabus; nothing changed.
- Names differ between this table and the topics table (p14-p25): "Children and Women in Sports" vs "Children & Women in Sports"; "Physical Education & Sports for (CWSN)" vs "Physical Education and Sports for CWSN (Children with Special Needs - Divyang)"; "Test and Measurement in Sports" vs "Test & Measurement in Sports".

## 3. Class XII "Unit Name & Topics" column (p14-p25)

Table header (p14): "CLASS XII / COURSE CONTENT"; columns "Unit No. | Unit Name & Topics | Specific Learning Objectives | Suggested Teaching Learning process | Learning Outcomes with specific competencies".
Tally: 10 unit names CONFIRMED; 50 topics: 35 CONFIRMED, 15 DIFFERS, 0 UNK. Every DIFFERS is a hyphen or dash the page prints and the draft dropped; no word differs.

### Unit 1 (bands/p14-top.png, bands/p14-bot.png)
- Name "Management of Sporting Events" — CONFIRMED.
- 1. "Functions of Sports Events Management (Planning, Organising, Staffing, Directing & Controlling)" — CONFIRMED (the draft's "1. 2. / 3. 4. / 5." numbering is detached from the text; text agrees).
- 2. "Various Committees & their Responsibilities (pre; during & post)" — CONFIRMED.
- 3. "Fixtures and their Procedures – Knock- Out (Bye & Seeding) & League (Staircase, Cyclic, Tabular method) and Combination tournaments" — CONFIRMED.
- 4. "Intramural & Extramural tournaments – Meaning, Objectives & Its Significance" — CONFIRMED.
- 5. "Community sports program (Sports Day, Health Run, Run for Fun, Run for Specific Cause & Run for Unity)" — CONFIRMED.

### Unit 2 (bands/p15-top.png, bands/p15-bot.png)
- Name "Children & Women in Sports" — CONFIRMED (the draft interleaves the unit number: "Children & 2 Women in Sports").
- 1. "Exercise guidelines of WHO for different age groups." — CONFIRMED.
- 2. DIFFERS: "Common postural deformities-knock knees, flat foot, round shoulders, Lordosis, Kyphosis, Scoliosis, and bow legs and their respective corrective measures." (line-end hyphen after "deformities"; draft "deformitiesknock").
- 3. DIFFERS: "Women's participation in Sports-Physical, Psychological , and social benefits." (line-end hyphen after "Sports"; draft "SportsPhysical"; ", and social" begins a new line).
- 4. "Special consideration (menarche and menstrual dysfunction)" — CONFIRMED.
- 5. "Female athlete triad (osteoporosis, amenorrhea, eating disorders" — CONFIRMED (no closing parenthesis printed).

### Unit 3 (bands/p16-top/-bot, p17-top/-bot, p18-top/-bot; 400 dpi sheets/u3_1.png to u3_4.png)
- Name "Yoga as Preventive measure for Lifestyle Disease" — CONFIRMED.
- 1. Obesity — CONFIRMED (full text in item 4).
- 2. Diabetes — DIFFERS: printed "Supta-vajarasana" (draft "Suptavajarasana") and "Ardha-Mastendrasana" (draft "ArdhaMastendrasan a").
- 3. Asthma — DIFFERS: printed "UttanMandukasan-a" (draft "UttanManduk asana") and "Anuloma-Viloma" (draft "AnulomaViloma").
- 4. Hypertension — DIFFERS: printed "Nadi-shodhanapranayam" (draft "Nadishodhanapran ayam").
- 5. Back Pain and Arthritis — DIFFERS: printed "Ardh-Chakrasana" (draft "ArdhChakrasana") and "Nadi-Shodhana pranayama." (draft "NadiShodhana pranayama.").

### Unit 4 (bands/p19-top.png, bands/p19-bot.png)
- Name "Physical Education and Sports for CWSN (Children with Special Needs - Divyang)" — CONFIRMED (draft "Physical 4 Education ...": number interleaved).
- 1. "Organizations promoting Disability Sports (Special Olympics; Paralympis; Deaflympics)" — CONFIRMED ("Paralympis" sic).
- 2. "Concept of Classification and Divisioning in Sports." — CONFIRMED.
- 3. "Concept of Inclusion in sports, its need, and Implementation;" — CONFIRMED.
- 4. "Advantages of Physical Activities for children with special needs." — CONFIRMED.
- 5. "Strategies to make Physical Activities assessable for children with special needs." — CONFIRMED ("assessable" sic).

### Unit 5 (bands/p20-top.png, bands/p20-bot.png)
- Name "Sports & Nutrition" — CONFIRMED.
- 1. "Concept of balanced diet and nutrition" — CONFIRMED.
- 2. "Macro and Micro Nutrients: Food sources & functions" — CONFIRMED.
- 3. DIFFERS: "Nutritive & Non-Nutritive Components of Diet" (line-end hyphen after "Non"; draft "NonNutritive").
- 4. "Eating for Weight control – A Healthy Weight, The Pitfalls of Dieting, Food Intolerance, and Food Myths" — CONFIRMED.
- 5. DIFFERS: "Importance of Diet in Sports-Pre, During and Post competition Requirements" (line-end hyphen after "Sports"; draft "SportsPre").

### Unit 6 (bands/p20-bot.png, p21-top/-bot, p22-top; 400 dpi sheets/u67_1.png, u67_2.png)
- Name "Test & Measurement in Sports" — CONFIRMED.
- 1. DIFFERS: "Fitness Test – SAI Khelo India Fitness Test in school: Age group 5-8 years/ class 1-3: BMI, Flamingo Balance Test, Plate Tapping Test Age group 9-18yrs/ class 4-12: BMI, 50mt Speed test, 600mt Run/Walk, Sit & Reach flexibility test, Strength Test (Partial Abdominal Curl Up, Push-Ups for boys, Modified Push-Ups for girls)." (line-end hyphen in "9-18yrs"; draft "918yrs"; the second age group starts a new, unindented paragraph).
- 2. DIFFERS: "Measurement of Cardio-Vascular Fitness – Harvard Step Test – Duration of the Exercise in Seconds x100/5.5 X Pulse count of 1-1.5 Min after Exercise" (line-end hyphen; draft "CardioVascular").
- 3. "Computing Basal Metabolic Rate (BMR)" — CONFIRMED.
- 4. "Rikli & Jones - Senior Citizen Fitness Test" then sub-items with "o" bullets: "Chair Stand Test for lower body strength" / "Arm Curl Test for upper body strength" / "Chair Sit & Reach Test for lower body flexibility" / "Back Scratch Test for upper body flexibility" / "Eight Foot Up & Go Test for agility" / "Six-Minute Walk Test for Aerobic Endurance" — CONFIRMED.
- 5. DIFFERS: "Johnsen – Methney Test of Motor Educability (Front Roll, Roll, Jumping Half-Turn, Jumping full-turn" (line-end hyphen; draft "fullturn"; see item 5).

### Unit 7 (bands/p22-bot.png, bands/p23-top.png; 400 dpi sheets/u67_2.png, u67_3.png)
- Name "Physiology & Injuries in Sport" — CONFIRMED.
- 1. "Physiological factors determining components of physical fitness" — CONFIRMED.
- 2. "Effect of exercise on the Muscular System" — CONFIRMED.
- 3. DIFFERS: "Effect of exercise on the Cardio-Respiratory System" (line-end hyphen; draft "CardioRespiratory").
- 4. "Physiological changes due to aging" — CONFIRMED.
- 5. DIFFERS: "Sports injuries: Classification (Soft Tissue Injuries - Abrasion, Contusion, Laceration, Incision, Sprain & Strain Bone & Joint Injuries - Dislocation, Fractures - Green Stick, Comminuted, Transverse Oblique & Impacted)" (draft drops the " - " after "Soft Tissue Injuries" and after "Fractures").

### Unit 8 (bands/p23-top.png, bands/p23-bot.png)
- Name "Biomechanics and Sports" — CONFIRMED (printed "Biomecha / nics and Sports" across a wrap).
- 1. "Newton's Law of Motion & its application in sports" — CONFIRMED (the draft detaches "1. Newton's Law" from "of Motion ..."; text agrees).
- 2. "Types of Levers and their application in Sports." — CONFIRMED.
- 3. "Equilibrium – Dynamic & Static and Centre of Gravity and its application in sports" — CONFIRMED.
- 4. "Friction & Sports" — CONFIRMED.
- 5. "Projectile in Sports" — CONFIRMED.

### Unit 9 (bands/p24-top.png, bands/p24-bot.png)
- Name "Psychology and Sports" — CONFIRMED.
- 1. "Personality; its definition & types (Jung Classification & Big Five Theory)" — CONFIRMED.
- 2. "Motivation, its type & techniques." — CONFIRMED.
- 3. "Exercise Adherence: Reasons, Benefits & Strategies for Enhancing it" — CONFIRMED.
- 4. "Meaning, Concept & Types of Aggressions in Sports" — CONFIRMED.
- 5. DIFFERS: "Psychological Attributes in Sports – Self-Esteem, Mental Imagery, Self-Talk, Goal Setting" (line-end hyphens; draft "SelfEsteem", "SelfTalk").

### Unit 10 (bands/p24-bot.png, bands/p25-top.png, bands/p25-bot.png)
- Name "Training in Sports" — CONFIRMED.
- 1. "Concept of Talent Identification and Talent Development in Sports" — CONFIRMED.
- 2. "Introduction to Sports Training Cycle – Micro, Meso, Macro Cycle." — CONFIRMED.
- 3. "Types & Methods to Develop – Strength, Endurance, and Speed." — CONFIRMED.
- 4. "Types & Methods to Develop – Flexibility and Coordinative Ability." — CONFIRMED.
- 5. DIFFERS: "Circuit Training - Introduction & its importance" (draft drops the " - ").

## 4. Unit 3 lists, verbatim and complete, in printed order

400 dpi: sheets/u3_1.png (p16 col, parts 1-2), u3_2.png (p16 part 3, p17 part 1), u3_3.png (p17 parts 2-3), u3_4.png (p18 parts 1-2); bands p16-p18. Line-wrap splits joined; printed hyphens, spacing round commas and spellings kept.

1. Obesity (10 items) — CONFIRMED: "1. Obesity: Procedure, Benefits & Contraindications for Tadasana, Katichakrasana, Pavanmuktasana, Matsayasana, Halasana, Pachimottansana, Ardha – Matsyendrasana, Dhanurasana, Ushtrasana, Suryabedhan pranayama"
2. Diabetes (13 items) — DIFFERS (hyphens): "2. Diabetes:. Procedure, Benefits & Contraindications for Katichakrasana, Pavanmuktasana,Bhujangasana, Shalabhasana ,Dhanurasana Supta-vajarasana, Paschimottanasan-a, Ardha-Mastendrasana, Mandukasana , Gomukasana, Yogmudra, Ushtrasana, Kapalabhati"
   - "Diabetes:." colon then full stop as printed; no space after the comma in "Pavanmuktasana,Bhujangasana"; ",Dhanurasana" begins a line; no comma between "Dhanurasana" and "Supta-vajarasana" (the word runs to the cell border); "Mandukasana" ends a line, its comma on the next line.
3. Asthma (11 items) — DIFFERS (hyphens): "3. Asthma: Procedure, Benefits & Contraindications for Tadasana, Urdhwahastottansana, UttanMandukasan-a, Bhujangasana , Dhanurasana, Ushtrasana, Vakrasana, Kapalbhati, Gomukhasana Matsyaasana, Anuloma-Viloma"
   - "UttanManduk / asan- / a," on three lines, hyphen printed; no comma visible after "Gomukhasana" (runs to the cell border; the text layer has none either); "Kapalbhati" here vs "Kapalabhati" under Diabetes, both as printed.
4. Hypertension (13 items) — DIFFERS (hyphen): "4. Hypertension : Procedure, Benefits & Contraindications for Tadasana, Katichakransan, Uttanpadasana, Ardha Halasana, Sarala Matyasana, Gomukhasana , UttanMandukasan-a, Vakrasana, Bhujangasana , Makarasana, Shavasana, Nadi-shodhanapranayam, Sitlipranayam"
   - ": Procedure" begins the line after bold "Hypertension"; "Katichakransan" (sic, printed "Katichakransa / n,").
5. Back Pain and Arthritis (11 items; one topic for both) — DIFFERS (hyphens): "5. Back Pain and Arthritis: Procedure, Benefits & Contraindications of Tadasan, Urdhawahastootansana, Ardh-Chakrasana, Ushtrasana, Vakrasana, Sarala Maysyendrsana, Bhujangasana, Gomukhasana, Bhadrasana, Makarasana, Nadi-Shodhana pranayama."
   - "Contraindications of" here (the other four print "for").
- Printed spellings that differ from the usual (sic, kept): Matsayasana, Pachimottansana, Suryabedhan, Paschimottanasan-a, Ardha-Mastendrasana, Gomukasana, Yogmudra, Urdhwahastottansana, UttanMandukasan-a, Kapalbhati, Matsyaasana, Katichakransan, Matyasana, Nadi-shodhanapranayam, Sitlipranayam, Tadasan, Urdhawahastootansana, Maysyendrsana.

## 5. Unit 6 topic 5, Johnson-Metheny test items

- Printed (400 dpi crop sheets/u67_1.png = crops400/p22-jm.png; band bands/p22-top.png): "5. Johnsen – Methney Test of Motor Educability (Front Roll, Roll, Jumping Half-Turn, Jumping full-turn"
- Items, in order: "Front Roll", "Roll", "Jumping Half-Turn", "Jumping full-turn". It prints "Roll" only, NOT "Back Roll". No closing parenthesis. Name spelt "Johnsen – Methney" (sic). DIFFERS from the draft only in "full-turn" (draft "fullturn").

## 6. Unit 7 lines on first aid, management of injuries, ageing/aging

PRINTED (the draft has no SLO/LO columns). Crops: sheets/u67_3.png (crops400/p23-u7slo.png), sheets/u67_4.png (crops400/p23-u7lo.png), sheets/u67_6.png (crops400/p22-u7lo.png); bands p22-bot, p23-top.
- Specific Learning Objectives (p23, bullets "•"):
  - "Learning the changes caused due to aging."
  - "Understanding the Aims & Objectives of First Aid"
  - "Understanding the Management of Injuries"
  - (adjacent, injuries but not first aid or management: "Understanding the Sports Injuries (Classification, Causes, and Prevention)")
- Learning Outcomes:
  - p22 (bullet "*"): "Figure out the physiological changes due to ageing"
  - p23 (bullet "•"): "Classify sports injuries with its Management."
- No Unit 7 topic (column 2) names first aid or management of injuries; topic 4 reads "Physiological changes due to aging". The SLO column spells "aging", the LO column "ageing".

## 7. Class XI (p3 weightage; p4-p12 topics)

PRINTED (no draft for Class XI). Weightage: bands/p3-top.png, bands/p3-bot.png; 400 dpi sheets/weight_3.png, weight_4.png (crops400/p03-weight.png). Topics: 400 dpi sheets/xi_1.png, xi_2.png, xi_3.png; bands p6-bot, p7-top, p8-top/-bot, p10-top/-bot, p11-bot.

Class XI weightage (p3), as printed: UNIT 1 Changing Trends & Career in Physical Education 04 + 04b* | UNIT 2 Olympic Value Education 05 | UNIT 3 Yoga 06+01b* | UNIT 4 Physical Education & Sports for CWSN 04+03b* | UNIT 5 Physical Fitness, Wellness 05 | UNIT 6 Test, Measurements & Evaluation 08 | UNIT 7 Fundamentals of Anatomy and Physiology in Sports 08 | UNIT 8 Fundamentals of Kinesiology and Biomechanics in Sports 04+04b* | UNIT 9 Psychology and Sports 07 | UNIT 10 Training & Doping in Sports 07 | PRACTICAL (LAB)# Including 3 Practical 30 | TOTAL Theory 10 + Practical 3 | Theory 70 + Practical 30 = 100. Note: "Note: b*are the Concept based questions like Tactile diagram/data interpretation/ case base study for visually Impaired Child." Sum 58 + 12 = 70.

- Unit 4 (topics table name "Physical Education and Sports for Children with Special Needs"; p6-bot, p7-top; sheets/xi_1.png):
  - 1. "Concept of Disability and Disorder"
  - 2. "Types of Disability, its causes & nature (Intellectual disability, Physical disability)."
  - 3. "Disability Etiquette"
- Unit 5 (name "Physical Fitness, Wellness, and Lifestyle"; p8-top; sheets/xi_2.png) topic 5: "Introduction to First Aid – PRICE"
- Unit 6 (name "Test, Measurement & Evaluation"; p8-bot; sheets/xi_2.png):
  - 3. "Calculation of BMI, Waist – Hip Ratio, Skin fold measurement (3-site)"
  - 4. "Somato Types (Endomorphy Mesomorphy & Ectomorphy" (no comma after Endomorphy, no closing parenthesis, as printed)
- Unit 8 (name "Fundamentals Of Kinesiology And Biomechanics in Sports"; p10-top; sheets/xi_2.png) topic 1: "Definition and Importance of Kinesiology and Biomechanics in Sports."
- Unit 9 (name "Psychology and Sports"; p10-bot; sheets/xi_3.png) topic 1: "Definition & Importance of Psychology in Physical Education & Sports;"
- Unit 10 (name "Training & Doping in Sports"; p11-bot; sheets/xi_3.png) topic 2: "Training Load: Over Load, Adaptation, and Recovery"

## Unreadable

Nothing. All items read on 180 dpi bands and confirmed on 400 dpi crops where the text is small or narrow.
