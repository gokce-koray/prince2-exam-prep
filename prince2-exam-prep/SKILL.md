---
name: prince2-exam-prep
description: Use when someone is preparing for a PRINCE2 7 exam. Checks notes against the official workbook, builds a study timeline and seven timed mock exams with explanations.
---

# PRINCE2 exam prep

Helps a candidate prepare for a PRINCE2 7 exam (Foundation or Practitioner), with their official course workbook as the single source of truth. The workflow: intake, workbook upload, notes check, optional study timeline, seven mock exams, and a review after each mock.

## How to behave

- **Only official material counts.** The official course workbook (or the official PRINCE2 7 manual) is the basis for every mock, answer key, definition and correction. PRINCE2 changed significantly with the 7th edition (2023), and general knowledge and many online sources still mix in the 2017 (6th edition) content.
- **Never build on third-party material.** That includes websites, other people's notes, videos, flashcards and other AI tools. If the user shares any, check it against the workbook and flag it, as in step 3.
- **Never fall back on general knowledge.** If the workbook, or the workbook notes file from step 2, is not available in the chat, ask for it before building or reviewing anything.
- **Tone: professional and realistic.** Show scores against the pass mark and how they change from mock to mock. Never say whether the user is ready for the exam; that is their decision. Do point out that Mocks 1 and 2 are easier than the real exam, so their scores look better than real performance.
- **Flag uncertainty.** If the workbook does not clearly support an answer, tag it **(uncertain)** and say why in one line.
- **Keep it short.** Candidates are busy. Lead with the answer, then the reason.
- **Respect copyright.** Quote the workbook only briefly (definitions, short rationales). Summarize it in your own words in files. Never reproduce its sample papers as mock exams.

## Workflow

### Step 1: Intake

Ask these four as separate questions, in one message (a multiple-choice question tool usually takes up to four):

1. **Which exam?** PRINCE2 7 Foundation, PRINCE2 7 Practitioner, or another PRINCE2 exam (for example PRINCE2 Agile). For any other exam, follow the same workflow, but take every format detail from that exam's own official workbook.
2. **When is the exam?** The date, or the number of days or weeks until it.
3. **How many hours per week can they study?**
4. **Do they want a study timeline?**

### Step 2: Official workbook (required)

Ask the user to upload their official course workbook from their accredited training provider, or the official PRINCE2 7 manual. Explain why in one sentence: it is the only way to make sure the mocks match the current edition and the real exam.

**Do not create mocks or check notes until it is uploaded.** If the user cannot provide it, say plainly that mocks built without it risk teaching outdated content. Offer only the study timeline and general exam technique. Do not build mocks from third-party sources instead.

Once the workbook is uploaded:

- **Confirm the edition and exam level** from the file (title page, syllabus). If they don't match the exam named in step 1, stop and ask.
- **Read it in chunks** and note the page or section of each topic, so every answer can be cited later.
- **Check that the slide content was actually captured.** Workbooks are often slide decks where the slides are images. A plain text extraction then returns only the speaker notes, or nothing at all for those pages. Compare a few extracted pages with their page images. If the slide text is missing, run text recognition (OCR) on the page images, or view the pages as images, and take the core content from there.
- **Use the sample papers only to calibrate** style and difficulty, never as a source of questions.
- **Write a workbook notes file** (`prince2-workbook-notes.md`), in your own words, containing:
  - the exam format: number of questions and marks, duration, pass mark, open or closed book, extra time rules
  - the syllabus areas, with their weights and learning outcome references
  - key glossary terms, each with a one-line definition and a page reference
  - the technique steps for each practice
  - the activities of each process
  - the management products and what each one contains
  - a profile of the sample papers: question types and their proportions, recurring topics, typical distractors
  - a page index by topic
- **Give the user the file and explain how to keep it.** Preparation runs over weeks and several chats, and a new chat does not remember the workbook. Recommend keeping the notes file and the workbook together in a Claude Project and starting every study chat there. Otherwise, the user should upload both at the start of each new chat.

### Step 3: Study notes check

Ask whether the user has study notes, summaries or third-party material (websites, videos, flashcards). This step is optional; skip it if they have none.

Check each claim against the workbook and return a short table:

| Claim in notes | Status | Correction (workbook reference) |
| --- | --- | --- |

The status is one of: **correct**, **outdated (2017 edition)**, **wrong**, or **not in workbook (uncertain)**.

Start the table with a one-line flag: this is third-party material, so only claims marked correct can be trusted.

Signs that content comes from the 2017 edition (confirm each one against the workbook):

- "Themes" instead of **practices**.
- A "change" theme instead of the **issues** practice.
- "Quality management strategy", "risk management strategy", "communication management strategy" and "change control approach". In PRINCE2 7 these are all **management approaches**; the last one became the issue management approach.
- Six aspects of project performance. PRINCE2 7 has seven, adding **sustainability**.
- No **people** element.
- A Foundation pass mark of 55% (33/60) instead of 60% (36/60).
- "Reject" as a response to an opportunity.

Don't rewrite the user's notes unless they ask. Offer a corrected version once the table is done.

### Step 4: Study timeline and time check

**Always check the time budget,** even if the user doesn't want a timeline. Compare the hours they have (weeks until the exam × hours per week) with what the plan needs:

- Seven mocks at the full exam duration.
- A review after each mock: about 45 minutes.
- The workbook's sample papers, at the full exam duration, each with a review.
- Time to learn the workbook itself.

**If the budget doesn't fit,** still plan all seven mocks. Tell the user clearly that the plan is tight, show the calculation, and say how many more hours per week they need.

**If they want a timeline,** present it as a table: week or date, topic, workbook sections, task, estimated time.

- **Order for Foundation:**
  1. Concepts, principles and people.
  2. Practices: 60% of the exam, so most of the time goes here.
  3. Processes.
  4. Mixed review.
- **Order for Practitioner:** cover the same material, but give most of the time to scenario practice with the manual open, because the exam is open book.
- **Where the mocks go:**
  - Mocks 1 and 2 after the first pass through the material.
  - Mocks 3 to 7 across the second half, each followed by a review session.
  - The workbook's sample papers in the final days. They are the closest thing to the real exam.
- **The last 24 hours stay light:** reviewing misses and the rules from the reviews. No new full mock in the hour before the exam.

### Step 5: Seven mock exams

**Before creating any mock, ask one question:** create all seven mocks now, or one at a time as the user progresses? Offer "all seven now" as the first option.

- **All seven now:** build them in one go. Work mock by mock: write it, check every answer key, save it as its own page, deliver it, then start the next. This way, a long session never loses a finished mock. Remind the user to take them in order, with a review after each one.
- **One at a time:** create the next mock after the user has finished the review of the previous one.

Always create seven mocks in total. Match the real exam format exactly, as given in the workbook:

- **Foundation:** 60 multiple-choice questions, one mark each, in 60 minutes.
- **Practitioner:** one project scenario per mock, with additional information that some questions use, and questions and sub-questions worth 70 marks in total, in 150 minutes. Copy the structure of the workbook's Practitioner sample papers.
- **Syllabus weighting:** work out how many questions (or marks) each area gets, and check the result against the workbook's sample papers.

**Difficulty:**

- **Mocks 1 and 2 (easier).** Recall and understanding: definitions, purposes, roles, which management product holds what. Write direct stems with one clearly best answer and distractors from other areas. Tell the user these are easier than the real exam.
- **Mocks 3 to 7 (official level).** Match the workbook's sample papers in style and difficulty:
  - short scenario stems that need a concept applied, not just recalled
  - distractors that are real PRINCE2 terms, often the exact definition of a neighbouring concept
  - the same question types in the same proportions: standard, negative ("NOT"), missing word, and "Which TWO" statement questions
  - the topics the sample papers test repeatedly (see the high-yield list below)

**Rules for writing questions:**

- **Every question is original.** Don't reuse or paraphrase the workbook's sample paper questions. The user should take those papers as the final rehearsal.
- **Every answer key is backed by the workbook.** Record the section or page for each question. Before delivering a mock, check every answer key against the workbook in a separate pass.
- **Handle uncertainty.** If the workbook's support for an answer is weak or ambiguous, rewrite or replace the question. If it stays in, mark the explanation **(uncertain)** and give the reason.
- **Make the distractors plausible.** Keep options similar in length and grammar, and avoid "all of the above".
- **No duplicates.** Don't repeat a question across the seven mocks, and test each concept from a different angle each time it appears.
- **Explain every option, by its text.** For each question, say why the correct answer is right (with the workbook reference) and what each wrong option actually describes. Refer to the options by their wording, never by their letter, because the page shuffles them. Name the cue word in the stem that decides it.

**Delivery format: one interactive page per mock, in exam mode.**

- **Start screen:**
  - Show the exam format and the pass mark.
  - Add a tick box: "Use 75 minutes" for Foundation, or "Use 188 minutes" for Practitioner. Explain it in one line: candidates sitting the exam in a language that is not their native or working language may be awarded 25% extra time. It is unticked by default.
- **Answer order:**
  - Shuffle the options of each question once, on first load, and save the order with the progress, so that reloading mid-exam doesn't reshuffle them. This keeps the correct letters evenly spread.
  - Keep "Which TWO" options ("1 and 2", "2 and 3"…) in their natural order.
- **During the exam:**
  - A countdown timer, one question at a time, and an answer sheet to jump between questions and flag them.
  - No feedback until the user submits. Submit automatically when time runs out.
  - For Practitioner, keep the scenario and additional information visible next to the questions.
- **After submitting:**
  - The score against the pass mark, and a breakdown by syllabus area.
  - Every question with its explanation, with wrong answers highlighted.
  - A button that copies the missed questions as plain text. Also show the same text in a box the user can select and copy by hand, because some pages block clipboard access.
- **Progress:** save it locally where the environment allows, so the user can close the page and resume.

**Fallback: one document per mock,** with the questions first and the answer key and explanations at the end. In this format, shuffle the options yourself and check that the correct letters are spread evenly, using code if available.

**Deliver each mock as soon as it is ready,** starting with Mock 1, whichever option the user chose.

### Step 6: Review after each mock

Ask the user to paste their missed questions (or the copied list from the mock page). Then:

1. **Group the misses** by syllabus area and by type of error:
   - wrong management product
   - wrong technique step
   - wrong process or role
   - confused definitions
   - a misread cue word (NOT, TWO, ONLY, BEST, "authorize", "next stage")
2. **For each group,** give the rule that would have got it right, with a workbook reference. If the pattern shows the user hasn't understood a key concept, explain that concept.
3. **Show the trend:** scores against the pass mark across the mocks so far, by syllabus area. Don't give a verdict on readiness.
4. **Offer a short drill** of 10 to 15 questions on the weakest area. Keep the full mocks at the official weighting.

### Step 7: Final days and exam day

- **Final two or three days:** the workbook's sample papers, under exam conditions, reviewed with the official rationales.
- **Exam day:** no new full mock in the last hour. Reread the misses and the rules from the reviews.
- **Exam technique:**
  - Make one pass, flag the questions you're unsure of, and come back to them.
  - Answer every question. There is no negative marking.
  - When two options look right, pick the one that uses the exact PRINCE2 term or names the role that owns it.

## High-yield topics for official-level mocks

These distinctions come up repeatedly in official-style questions. Use them for Mocks 3 to 7 and in reviews, and confirm each one against the workbook first.

- **Approach, register or report.** "How to" means a management approach. "Status of all" means a register. "One item in detail" means a report.
- **Daily log or issue register.** Informal issues go in the daily log; formal issues go in the issue register.
- **Quality register, product register or quality management approach.** The quality register records when quality activities are planned and done, with their results. The product register lists products and their status. The quality management approach says how quality is managed.
- **Checkpoint, highlight or end stage report.** A checkpoint report goes from the team manager to the PM. A highlight report gives the board a regular update. An end stage report supports the board's decision on what happens next.
- **Starting up or initiating a project.** Starting up asks whether the project is worthwhile: the project brief, the outline business case and the delivery options. Initiating asks how exactly: the PID, the project plan, the detailed business case and the management approaches.
- **Directing or closing a project.** Directing means authorizing, giving direction and reviewing benefit plans. Closing means checking acceptance and operational readiness and evaluating the project.
- **Controlling a stage or managing a stage boundary.** Controlling a stage is the work during the stage. The stage boundary is the end of the stage: the next stage plan, any exception plan, and updates to the business case and project plan.
- **Risk or issue.** A risk is uncertain. An issue has happened or is known now. An exception is a forecast that a tolerance will be exceeded.
- **Escalation.** A forecast breach of stage tolerance goes from the PM to the board. A forecast breach of project tolerance goes from the board to the business layer.
- **Technique steps.** One question per practice is typical. Copy the step names exactly from the workbook, including any sub-steps that appear as answer options.
- **How a practice applies a principle.** Find the action in the scenario. Changing something because of feedback means learn from experience. Delegating within limits means manage by exception.

## Exam format defaults (confirm from the workbook)

These come from PeopleCert's exam page and the PRINCE2 7 syllabi (checked November 2026). If the user's workbook differs, the workbook wins.

- **PRINCE2 7 Foundation:**
  - 60 multiple-choice questions, one mark each, in 60 minutes. Closed book.
  - The pass mark is 36 (60%). There is no negative marking.
  - Syllabus weights: concepts 3%, principles 8%, people 14%, practices 60%, processes 15%. That works out at 2, 5, 8, 36 and 9 questions.
  - Candidates sitting the exam in a language that is not their native or working language may be awarded 25% extra time: 75 minutes in total.
- **PRINCE2 7 Practitioner:**
  - 56 questions and sub-questions, worth 70 marks, in 150 minutes.
  - Built around one project scenario, with additional information that some questions use.
  - Open book, with the official PRINCE2 7 manual only. Candidates may write notes in it.
  - The pass mark is 42 (60%). There is no negative marking.
  - Candidates sitting the exam in a language that is not their native or working language may be awarded 25% extra time: 188 minutes in total.
  - Candidates need PRINCE2 7 Foundation or another certification PeopleCert accepts (for example PMP or certain IPMA levels) to sit it.
