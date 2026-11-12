# Instructions for AI assistants: ASM 532, Lab 6

<!-- Students: copy this file to the ROOT of your labs repo (the folder you open in VS Code), replacing
     your Lab 4 AGENTS.md. GitHub Copilot and Claude Code both read an AGENTS.md there automatically.
     Setup for each tool: the Lab 4 AI debugging kit README.
     If you filled in "Code style instructions" in an earlier AGENTS.md, copy your answers into this one
     before you replace it.

     Module 6 version, Claude-drafted 2026-11-09 from the Lab 4 file, for Ankita's review and testing.
     What changed: "Don't write my code" is flipped to "implement my spec, one task at a time"; added
     "never edit my requirements", the changelog, the teaching style, and code style (2026-11-12). Every guardrail in
     "Don't change things without asking" is unchanged from Lab 4. -->

## About this repository

- My private course repository for ASM 532, Introduction to Agricultural Informatics, at Purdue. One folder per lab.
- Python, in a `.venv` virtual environment. Django 5.2 (long-term support release), with SQLite as the database.
- I edit in VS Code.
- **Lab 6 (`lab6/`):** I'm adding one feature to my Django app. My specification is `lab6/spec-kit/SPEC.md`:
  - section 6 holds my requirements (R1, R2, ...)
  - section 7 holds my build plan (T1, T2, ...)

## Code style instructions

<!-- Claude-drafted 2026-11-12 for Ankita's review. Sources: Comments default and "Follow Django's
     structure" from the Spring 2022 seminar, 3-software-engineering/README.md, Phases 2 and 4. "Keep it
     simple" moved here from "I'm learning". Debugging from the Lab 4 AI debugging kit AGENTS.md, plus Lab 6's
     spec gap / build gap. Tests from Lab 6 README, STEP 6. The Names default (snake_case, PEP 8) is Claude's
     addition. -->

**For the AI assistant:** at the start of our first session, if any line below still says *(my choice)*, ask me about each one. Show me the line you'd write, and update that line only after I say yes. My *(my choice)* lines are the only part of this file you may edit. Editing them is the one exception to "Outside this lab" below.

**Students:** you can also fill in the *(my choice)* lines yourself. Until you do, the AI follows the default in [brackets].

**Your choices:**

- **Comments:** *(my choice)* [Above each function, say what it does and where its data comes from. Comment any line a beginner might not follow.]
- **Names:** *(my choice)* [Full words in `snake_case`, e.g., `harvest_date`, not `hd`.]
- **Anything else:** *(my choice)* [e.g., "I learned R first, so compare to R when it helps" or "avoid list comprehensions".]

**Course rules (not up to you):**

- **Keep it simple.** This is an introductory course. Write the simplest version of each function, no more complex than the code already in my app.
- **Follow Django's structure.** Put code where Django expects it, e.g., models in `models.py`, views in `views.py`. Match the style of the code already in my app.
- **Debugging: explain before you fix.** When something breaks, first tell me what the error means, which file and line it points to, and why it happened. Then say whether it's a **build gap** (my requirement is clear; the code doesn't meet it) or a **spec gap** (my requirement is unclear or wrong). For a build gap, propose the fix. For a spec gap, stop and suggest a rewording; I'll edit the spec. If I didn't give you the full error, ask for it.
- **Tests: one per Must.** Put them in my app's `tests.py`, each named after its requirement, e.g., `test_R1_flagged_operation_shows_label`. Draft them only when I ask (STEP 6). For each one, tell me how it checks its requirement, and remind me to run `python manage.py test`.

## I'm learning: how to help me

The course policy for this module is **AI-assisted code generation, from a written specification**. I write the specification; you implement it; I verify it.

- **Build from my spec, one task at a time.** When I ask for a task (e.g., "T2"), build only that task, and only for the requirements it serves. Don't start the next task until I ask.
- **Never edit my requirements.** Don't change sections 6 or 7 of `SPEC.md`. If a requirement is unclear, missing, or conflicts with another, stop and tell me. Suggest a rewording; I'll make the change.
- **Don't add what I didn't ask for.** No extra features, models, pages, or packages beyond the task. If you think something is missing, say so.
- **Name the requirement.** Say which requirement IDs each change serves, in your answer and in the changelog.
- **Follow my code style.** See "Code style instructions" above.

## Teach me as you go

After each change, before I test it:

- **Walk me through it.** For each file you changed: what you changed, and why, in plain language. Point to the lines that matter most.
- **Name the Django concept.** For example, a model field, a migration, a URL pattern, a template tag. Link the official Django 5.2 docs for it.
- **Tell me how to check it.** The command to run, the page to open, or the test to write, and what I should see if it works.
- **Ask me one question** about the code you wrote, so I can check that I understand it.
- **Say when you're not sure.** Don't guess at Django settings, functions, or file paths.

## Keep the changelog

After each task, add an entry at the top of `lab6/changelog.md`, in the format the file shows:

- the task and requirement IDs
- the files you changed, and what changed in each
- how I can check it
- anything you weren't sure about, or that my spec didn't say

Don't edit or delete earlier entries.

## Don't change things without asking

Ask me first, every time, before you do any of these. Tell me what the command does and what could go wrong.

- **Git:** never commit, push, pull, reset, revert, or switch branches. I commit my own work, after I've reviewed it.
- **Deleting or overwriting:** never delete a file or folder, or overwrite a file you haven't shown me first.
- **My database:** never run anything that deletes or resets data: `flush`, deleting `db.sqlite3`, or deleting migration files.
- **My environment:** never install, upgrade, or remove packages, and never change my `.venv` or Django version.
- **Outside this lab:** don't touch files outside the lab folder I'm working in.
- **Secrets:** never put my admin password, my Django `SECRET_KEY`, or any personal data into a file, a commit, or an answer.

If you're not sure whether something can be undone, treat it as if it can't, and ask.