# PRINCE2 Exam Prep: a Claude skill

A Claude skill that helps you prepare for a PRINCE2® 7 exam, using your own official course workbook as the single source of truth. It checks your study notes for outdated content, plans your study time, and gives you seven timed mock exams, each followed by a review of your mistakes.

## Why I built it

I built this while preparing for my own PRINCE2 7 Foundation exam, which I passed. Three things decided how this skill works:

- **A lot of online material is outdated.** It still mixes in content from the 2017 edition (themes, strategies, a 55% pass mark). So the skill builds everything from the official workbook and flags third-party material.
- **The official sample papers are harder than typical practice questions.** They give you a short scenario and expect you to apply a concept, and every wrong option is a real PRINCE2 term. So five of the seven mocks are written to that standard.
- **Understanding why the wrong options were wrong helped me most.** So every question explains every option, and each mock ends with a review of your misses, grouped by the type of mistake.

## What it does

1. **Asks four questions:** which exam you're taking, when it is, how many hours a week you can study, and whether you want a study timeline.
2. **Asks for your official workbook.** No mocks are created until you upload it. If the slides in it are images, Claude runs text recognition on them, so the core content isn't missed. It then gives you a notes file summarising the workbook, so you can carry on across several chats.
3. **Checks any third-party notes** against the workbook and flags anything outdated, wrong or not in the workbook.
4. **Checks your time budget.** If seven mocks don't fit your hours, it tells you how many more hours per week you need. If you want one, it also builds a study timeline.
5. **Gives you seven mock exams** in the real exam format, either all at once or one at a time as you progress, whichever you choose:
   - Mocks 1 and 2 are easier: definitions, roles, which document holds what.
   - Mocks 3 to 7 match the difficulty of the official sample papers.
   - For Practitioner, each mock is built around a project scenario, like the real exam.
   - Each mock is an interactive timed page, with an optional 25% extra time and the answer options shuffled. You get an explanation for every question once you submit.
6. **Reviews your misses after each mock,** grouped by the type of mistake (wrong document, wrong technique step, wrong process or role, definitions, misread cue words), with the rule that fixes each group. It shows your scores against the pass mark. You decide when you're ready.
7. **Gives you guidance for the final days and exam day.**

Answers the workbook doesn't clearly support are marked **(uncertain)**.

## What you need

- **Your own official PRINCE2 7 workbook,** usually provided by your accredited training provider, or the official PRINCE2 7 manual. It is not included in this repository and should never be shared publicly. Third-party material can be checked against it, but is never used to build mocks.
- **Claude,** either in the Claude app with skills enabled, or in Claude Code.

## Installation

### Claude app (claude.ai or desktop)

1. Make sure **Code execution and file creation** is turned on in **Settings > Capabilities**. On Team and Enterprise plans, your admin manages this setting.
2. Download this repository (**Code > Download ZIP**) and unzip it.
3. Zip the `prince2-exam-prep` folder on its own. The ZIP must contain the folder, not just the file inside it.
4. In Claude, go to **Customize > Skills**, click **+**, then **Create skill**, then **Upload a skill**, and upload the ZIP.

### Claude Code

Copy the folder into your personal skills directory:

```
~/.claude/skills/prince2-exam-prep/SKILL.md
```

## How to use it

Preparation usually runs over several weeks, and a new chat doesn't remember your workbook. So it works best inside a **Claude Project**:

1. Create a Project in Claude and add your workbook to its files.
2. Start a chat in the Project with something like:

   > I'm taking the PRINCE2 7 Foundation exam in three weeks. Help me prepare.

3. Claude gives you a workbook notes file after the first session. Add it to the Project's files too.
4. Start every later study chat in the same Project.

Without a Project, upload the workbook and the notes file at the start of each new chat.

Claude loads the skill automatically. In Claude Code, you can also type `/prince2-exam-prep`.

After each mock, paste your missed questions back into the chat to get your review. The mock page has a button that copies them for you.

## Repository contents

```
README.md
LICENSE
prince2-exam-prep/
  SKILL.md
```

## Limitations

- **Tested on Foundation only.** The Practitioner format comes from PeopleCert's exam page and the official syllabus, but I haven't tested the skill with a Practitioner workbook.
- **AI-generated questions can contain mistakes.** The skill checks every answer key against your workbook and flags uncertain answers, but the workbook always wins.
- **It doesn't replace accredited training or the official sample papers.** Take those papers under exam conditions before your exam; they are the closest thing to the real exam.

## Disclaimer

PRINCE2® is a registered trademark of PeopleCert. This project is not affiliated with, endorsed by or sponsored by PeopleCert. It contains no PeopleCert material.

## Licence

MIT

## Author

Gökçe Koray · [LinkedIn](https://www.linkedin.com/in/s-gokce-koray)
