# Changelog: Lab 6

<!-- Students: copy this file into your lab6/ folder. Your AI tool adds an entry at the top after each
     task (your AGENTS.md tells it to). Read each entry before you test and commit. You can add your own
     notes under "My check". Delete the sample entry once you have your first real one.
     Claude-drafted 2026-11-09 for Ankita's review. -->

Newest entry first.

---

## T1: a follow-up field on `Operation` (R1, R2) — SAMPLE ENTRY

**Changed:**
- `acrelog/models.py`: added `needs_follow_up = models.BooleanField(default=False)` to `Operation`, so each operation can be flagged or not. Existing operations start unflagged.
- `acrelog/migrations/0002_operation_needs_follow_up.py`: new. Django made it with `makemigrations`; it adds the column to the database.

**How to check it:**
- Run `python manage.py migrate`, then open an operation in the admin site: it now has a "Needs follow up" checkbox.

**Not sure / not in the spec:**
- R1 and R2 don't say whether flagging an operation should record *who* flagged it, or when. I left that out. Add a requirement if you want it.

**My check:** *(yours)* Ran migrate, ticked the box on operation 3 in the admin site, and it stayed ticked after a reload. Committed as "T1: follow-up field on Operation (R1, R2)".
