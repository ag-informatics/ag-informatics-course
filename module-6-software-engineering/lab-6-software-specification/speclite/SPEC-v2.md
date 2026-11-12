# speclite v2: sections 6-8

<!-- Lab 6 starter. Paste sections 6, 7 and 8 below the end of your Lab 5 spec-kit/SPEC.md (after
     section 5), then replace every YOUR ANSWER HERE. Also change the first line of your SPEC.md
     from "Spec kit v1" to "speclite v2".

     Version 1 (Lab 5) was the user-interface half of your specification. Version 2 adds the
     requirements for one new feature, the build plan, and how you checked the result.

     Where each section comes from:
       Lecture 6.2 walkthrough (Lab 6, STEP 1)  -> section 6, Evidence
       Lab 6, STEP 2                            -> section 6, Requirements
       Lab 6, STEP 3                            -> section 7
       Lab 6, STEPs 6-8                         -> section 8

     The example rows are for the default-farm (ACRE) track. Delete them once you've written your own.
     Claude-drafted 2026-11-09 for Ankita's review: the example feature, its rows, and both
     reflection questions. -->

## 6. Feature and requirements (Lab 6, STEPs 1-2)

### Evidence

What you saw in the walkthrough of your app (Lecture 6.2). One line per observation.

- YOUR ANSWER HERE (e.g., *"My partner couldn't tell which operations still needed a follow-up visit."*)

### The feature

**F0:** YOUR ANSWER HERE: one sentence. What will a user be able to do that they can't do now, and which observation above does it answer?

*Example: F0: An operator can flag an operation for follow-up and see every flagged operation in one place (answers: "couldn't tell which operations still needed a follow-up visit").*

### Requirements

The fixed set: **3-5 Musts, at least 1 NFR, and at least 1 Won't.** Write each one with an EARS pattern (see the lab README). Say *what* the system shall do, not *how* to build it.

| ID | Requirement (EARS) | FR / NFR | Evidence | Priority | Acceptance check |
| --- | --- | --- | --- | --- | --- |
| R1 | YOUR ANSWER HERE | | | Must | |
| R2 | YOUR ANSWER HERE | | | | |
| R3 | YOUR ANSWER HERE | | | | |
| R4 | YOUR ANSWER HERE | | | Won't | — |

*Example rows (default-farm track):*

| ID | Requirement (EARS) | FR / NFR | Evidence | Priority | Acceptance check |
| --- | --- | --- | --- | --- | --- |
| R1 | When the operator marks an operation for follow-up, the system shall show a "Follow up" label on that operation in the operations list. | FR | walkthrough, obs. 1 | Must | Code test: flag an operation; the list page shows "Follow up" beside it |
| R2 | While an operation is flagged, the system shall list it on a "Needs follow-up" page. | FR | walkthrough, obs. 1 | Must | Code test: flag 2 of 3 operations; the page lists exactly those 2 |
| R3 | The system shall pair the follow-up color with a text label. | NFR (accessibility) | WCAG: color is never the only signal | Must | User test: my partner finds the flagged operations with the colors turned off |
| R4 | The system won't send reminders about flagged operations. | FR | out of scope for Lab 6 | Won't | — |

**New models:** YOUR ANSWER HERE (how many, and their names; at most 3)

## 7. Build plan (Lab 6, STEP 3)

Break the feature into **tasks**: parts small enough to build, and check, one at a time. Each task names the requirements it serves. Build them in this order.

| Task | What gets built | Serves | Done? |
| --- | --- | --- | --- |
| T1 | YOUR ANSWER HERE | R? | y/n |
| T2 | YOUR ANSWER HERE | R? | y/n |
| T3 | YOUR ANSWER HERE | R? | y/n |

*Example tasks (default-farm track):*

| Task | What gets built | Serves | Done? |
| --- | --- | --- | --- |
| T1 | A follow-up field on `Operation`, and its migration | R1, R2 | y |
| T2 | A button on the operation's detail page that flags or un-flags it | R1 | y |
| T3 | The "Follow up" label in the operations list template | R1, R3 | y |
| T4 | The "Needs follow-up" page: URL, view and template, linked from the navbar | R2 | y |

## 8. Verification and validation log (Lab 6, STEPs 6-8)

One row per requirement (Musts and NFRs). **Verification:** did we build it right (a code test)? **Validation:** did we build the right thing (a user test)?

| ID | How it was checked | Result | If not a pass: spec gap or build gap? |
| --- | --- | --- | --- |
| R1 | YOUR ANSWER HERE (the test's name in `tests.py`, or what your user did) | pass / partial / fail | |
| R2 | | | |
| R3 | | | |

- **Spec gap:** the requirement was unclear, missing, or wrong, so the code did what it said but not what you meant.
- **Build gap:** the requirement was clear, and the code doesn't meet it.

**Files touched:** YOUR ANSWER HERE (every file the feature added or changed)

### Reflection

<!-- [ANKITA] Claude-drafted from goals G5, G6 and G9; review and update. -->

1. Pick one piece of code the AI wrote for you. What does it do, and how did you check that it meets its requirement?
   - YOUR ANSWER HERE
2. Where did your spec help the AI most, and where did it fall short: a requirement it couldn't build from, or built differently from what you meant? What would you change in section 6?
   - YOUR ANSWER HERE
