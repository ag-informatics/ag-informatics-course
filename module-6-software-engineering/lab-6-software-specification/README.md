# Module 6, Lab 6: Software Specification

## Orientation

You've built a web app. Now you'll extend it like a software engineer might: **write the specification first, then build from it.** You'll specify one new feature (your app's "special sauce"), build it with an AI assistant, and check the result against what you wrote.

> In this lab, you will write requirements for one human-centered feature on your Lab 5 app, implement it with AI assistance from your specification, and verify and validate the result.

The lab runs one pass of the software engineering life cycle, in three parts:
* **Part 1 - Specify (in class, Lecture 6.2):** watch someone use your app, scope one feature from what you see, write its requirements, then break it into tasks.
* **Part 2 - Build:** an AI assistant implements your spec, one task at a time. You read and check each change.
* **Part 3 - Verify:** test the code against each requirement, test the feature with a user, and log what passed.

### Requirements: what the system shall do

A **requirement** says *what* the system shall do, not *how* to build it. Good requirements (Lecture 6.1):
* signal design intentions
* are evidence-based: real users, real needs
* can be traced from concept to deployment (or deprecation), with rationale
* are implementation agnostic: what needs to be built, without over-specifying how
* name the software qualities that matter, not only the functions

There are two kinds:
* **Functional (FR):** something the system does. *"...shall list every flagged operation."*
* **Non-functional (NFR):** a quality the system has: usability, accessibility, performance, security, ... *"...shall pair each color with a text label."*

### Writing requirements with EARS

EARS (the Easy Approach to Requirements Syntax) gives you five sentence patterns. Each one makes a requirement easier to test, because it names the trigger and the response.

| Pattern | Template | Example (default-farm track) |
| --- | --- | --- |
| Ubiquitous (always true) | The *system* shall *response*. | The system shall pair the follow-up color with a text label. |
| Event-driven | **When** *trigger*, the *system* shall *response*. | When the operator flags an operation, the system shall show a "Follow up" label on it. |
| State-driven | **While** *state*, the *system* shall *response*. | While an operation is flagged, the system shall list it on the "Needs follow-up" page. |
| Unwanted behavior | **If** *condition*, **then** the *system* shall *response*. | If no operations are flagged, then the system shall say so on the "Needs follow-up" page. |
| Optional feature | **Where** *feature is included*, the *system* shall *response*. | Where the app has a map page, the system shall mark flagged operations' fields on the map. |

Source: [EARS](https://alistairmavin.com/ears/), Alistair Mavin.

**Priority** uses [MoSCoW](https://en.wikipedia.org/wiki/MoSCoW_method): **Must** (the feature fails without it), Should, Could, **Won't** (out of scope this time, written down so everyone knows). Won'ts are how you keep a feature small.

### Verification and validation

* **Verification:** did we build it right? Does the code meet the requirement? You check this with **code tests** in Django's `tests.py`.
* **Validation:** did we build the right thing? Does the feature help the user? You check this with a **user test**.

A failed check is either a **spec gap** (the requirement was unclear or wrong) or a **build gap** (the requirement was clear; the code doesn't meet it). Both are useful to find.

## AI Use Policy for this Lab

Across these learning modules, we will move through three levels of AI-assisted programming (see [course readme](../../README.md) for details).

This lab involves:

<!-- AI Use Policy menu. Canonical text: documentation/ankita course design and evaluation materials/SNIPPETS.md, "AI Use Policy". This lab uses option 3.

     1. No AI-generated code. (Modules 1-3 default.) Do not use AI tools to generate code for
        this lab — hand-crafting code is the point. Discussion/ideation with AI is fine per the
        general Academic Integrity policy; writing your code is not.

     2. AI for debugging/exploration only. (Modules 3-5 default.) Write your pseudocode and
        function outlines by hand first; use AI only to debug, explore alternatives, or ask
        thoughtful questions once you're stuck — not to generate the initial code.

     3. AI-assisted "vibecoding." (Module 6 only.) AI-assisted code generation is expected and
        taught here, from a written specification.
-->

> **AI-assisted "vibecoding."** (Module 6 only.) AI-assisted code generation is expected and taught here, from a written specification.

What that means in this lab:
* **You write the specification** (sections 6 and 7 of your spec). The AI doesn't write or edit it. You can ask an AI to point out ambiguity in your requirements, but the wording is yours.
* **The AI writes the code,** one task at a time, from your spec.
* **You verify it.** You read each change, test it, and commit it yourself. You're responsible for every line you submit.

## BEFORE THE LAB

### STEP 0: Set up your Lab 6 folder

Before Lecture 6.2, bring your Lab 5 app, running.

1. **Copy your `lab5` folder to a new `lab6` folder** in your labs repo: your Django project and your `spec-kit/`. If your Lab 5 app doesn't run, start from the [Lab 5 reset skeleton](../../module-5-user-interfaces/lab-5-ui-prototype/README.md) and ask us for help.
2. **Copy the [`speclite/`](speclite/) files:**

| File | Put it | What it does |
| --- | --- | --- |
| [`SPEC-v2.md`](speclite/SPEC-v2.md) | paste its sections 6-8 at the end of `lab6/spec-kit/SPEC.md` | Your feature, requirements, build plan, and V&V log. Change your SPEC.md's first line to "speclite v2" |
| [`AGENTS.md`](speclite/AGENTS.md) | the **root** of your labs repo, **replacing** your Lab 4 one | Tells your AI tool to build from your spec, one task at a time; never to edit your requirements; to explain each change; and to keep the changelog |
| [`changelog.md`](speclite/changelog.md) | `lab6/` | Your AI tool adds an entry after each task. It has a sample entry |

3. **Your AI tool:** the same one you set up in Lab 4. See the [AI debugging kit](../../module-4-web-applications/lab-4-web-app/ai-debugging-kit/README.md) for GitHub Copilot or Claude Code in VS Code.
4. **Skim** Django's [testing overview](https://docs.djangoproject.com/en/5.2/topics/testing/overview/) and the [tutorial's testing part](https://docs.djangoproject.com/en/5.2/intro/tutorial05/). You'll write tests in STEP 6.

## Part 1 - SPECIFY (in class)

### STEP 1: Watch someone use your app

In Lecture 6.2, pair up.
* Your partner uses your app for the use case in your spec's section 1, thinking aloud. You don't help.
* You write down every place they hesitate, get stuck, or want something the app doesn't do.
* Then swap.

> SPECLITE: Write your observations under **Evidence** in section 6.

### STEP 2: Scope one feature and write its requirements

Pick **one** feature your evidence points to. This is your app's "special sauce".
* **Keep it small.** The spec and the checking are the work, not the size of the feature. At most **3 new models**.
* It must be **human-centered**: it answers something a user needed, from STEP 1.
* Write it as **F0**: one sentence, with the observation it answers.

Then write its requirements, in EARS. **The fixed set:** 3-5 Musts, at least 1 NFR, and at least 1 Won't. Every Must gets an acceptance check: how you'll know it's met.

Before you leave class, swap tables with your partner. They mark every requirement they couldn't test as written. Fix those.

> SPECLITE: Fill in **The feature** and **Requirements** in section 6.

### STEP 3: Break the feature into tasks

Coding tools that work from specs (for example, GitHub's Spec Kit and OpenSpec) break a feature into **tasks** before building it. You'll do the same, by hand.
* A task is a part small enough to build and check in one go: a model field, one view, one template change.
* Each task names the requirements it serves. Every Must should be served by at least one task.
* Order them so each one builds on the last: usually models, then views and URLs, then templates.

> SPECLITE: Fill in the **Build plan**, section 7.

## Part 2 - BUILD

### STEP 4: Set up your AI tool for this lab

* Check that your new `AGENTS.md` is at the root of your repo, and `changelog.md` is in `lab6/`.
* Start a new chat. Ask your tool to read `lab6/spec-kit/SPEC.md` and tell you, in its own words, what F0 and each Must mean. If it gets one wrong, your requirement may be unclear: fix it now (that's a spec gap, found early).

### STEP 5: Build one task at a time

For each task in your build plan, in order:
1. **Ask for one task:** *"Build T1 from section 7 of my SPEC.md."*
2. **Read the change** and the AI's explanation. Ask about anything you don't understand.
3. **Check it** the way the AI suggests: run the server, open the page, run the migration.
4. **Read the changelog entry**, and add your own note under "My check".
5. **Commit**, with the task and requirement IDs in the message: *"T2: flag button on operation detail page (R1)"*.
6. Mark the task done in section 7.

If the AI builds something your spec didn't ask for, or can't build a task from what you wrote, stop. Is it a spec gap? Fix the requirement, then ask again.

## Part 3 - VERIFY

### STEP 6: Code tests (verification)

Write **one test per Must** in your app's `tests.py`, named after its requirement, e.g., `test_R1_flagged_operation_shows_label`. Your AI tool can draft them; you check that each test really checks its requirement.

Run them:
```bash
python manage.py test
```

See Django's [testing overview](https://docs.djangoproject.com/en/5.2/topics/testing/overview/).

> IMAGE UPLOAD: Take a screenshot of your test run, with the filename **'tests'**.

### STEP 7: A user test (validation)

In Lecture 6.3, your STEP 1 partner tries your feature: the same use case, plus the new feature. Did it fix what they ran into? Note what they say.

> IMAGE UPLOAD: Take a screenshot of your feature in use, with the filename **'feature'**.

### STEP 8: The V&V log

For each Must and NFR: how you checked it, whether it passed, and, if not, whether it was a spec gap or a build gap. List every file the feature touched. Answer the two reflection questions.

> SPECLITE: Fill in section 8.

## OPTIONAL: Deploy your app (ungraded)

Put your app on the web for others to use. 
* **[PythonAnywhere](https://www.pythonanywhere.com/pricing/)** has a free Beginner account for hosting a small Django app.
* Follow their guide: [Deploying an existing Django project on PythonAnywhere](https://help.pythonanywhere.com/pages/DeployExistingDjangoProject/).
* Never commit your `SECRET_KEY` or admin password, and set `DEBUG = False` on a public site.

We may change this option if it proves hard to set up. Ask us in lab.

## How to Submit your Lab - GitHub + Brightspace

- Push to your private `YOURNAME-ASM532-Labs` repo, in the `lab6` folder:
   - your spec: `spec-kit/SPEC.md`, now with sections 6-8
   - your `changelog.md`
   - your README, with a line disclosing your AI use (which tool, for what)
   - the images listed in each step
   - your Django project, with its fixtures, your tests in `tests.py`, and a `.gitignore` that leaves out `db.sqlite3`
- `AGENTS.md` stays at the root of your repo.
- **4+ commits**, each naming the task and requirement IDs it serves.
- Then submit the repo link on Brightspace. Check Brightspace for the deadline.

```
AGENTS.md                     <-- at the root of your labs repo
lab6/
  .gitignore                  <-- contains: db.sqlite3
  README.md                   <-- AI disclosure
  changelog.md                <-- one entry per task
  spec-kit/
    SPEC.md                   <-- speclite v2: sections 0-8
    img/
  images/
    tests.png
    feature.png
  acre/                       <-- your Django project (default-farm names shown)
    manage.py
    acre/
    acrelog/
        migrations/
        templates/acrelog/
        models.py
        tests.py              <-- one test per Must
        urls.py
        views.py
```

### Academic Integrity Reminder

<!-- Submission Policy snippet — see documentation/ankita course design and evaluation materials/SNIPPETS.md, edit there first -->

**I will trust that you are doing the right thing, unless I see evidence to the contrary.**

**Your private ASM532 assignment repositories will contain one folder per lab.** Make sure you keep this repo private for the duration of the course. This will also prevent others from copying your code, while still letting you share your code's history with us.

**For each lab, you should have 4+ "commits" to your repo.** For example, you'll push your code at the beginning and end of each lab — but since it's good practice to commit between major changes, I hope you'll end up with more than 4 commits! Don't commit your entire lab 5 minutes before the deadline — we'll check your commit history to assess your version control skills.

**Each commit should have a meaningful commit message that explains how/why you changed your code.** For example, if you'd just written the code to render a graph of your processed data, your commit message could read something like: "used matplotlib to plot corn commodity prices over time for 5 states. yay!"

## License

This work by [Ankita Raturi, Purdue University](https://github.com/ag-informatics/ag-informatics-course) is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

<!-- Rubrics live in the module README, not here. Further reading goes on a closing "Learn More"
     slide in the lecture deck, not in any README. -->
