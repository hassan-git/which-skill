---
name: which-skill
description: Recommend which loaded skill fits a task, applying the user's clash rulings.
disable-model-invocation: true
argument-hint: <task>
---

# /which-skill

The user wants to know which skill to use for this task: **$ARGUMENTS**

## If no task was given

If the task above is empty, ask the user what they want a skill for, in one line. Don't recommend anything.

## Steps

1. **Read the rulings.** Read `rulings.md` in this skill's base directory. Use only the rulings written there. Never invent one.
2. **List what's loaded.** The candidates are the skills listed as available in this session (your own skill list, including built-in, plugin and connector skills). A skill that isn't in that list is not loaded here, even if the user mentions it or a ruling names it.
3. **Shortlist** the loaded skills that fit the task.
4. **Settle clashes.**
   - If a "Ruled" entry covers the shortlist, apply it and quote its rule.
   - If a ruling names a skill that isn't loaded, skip that ruling and say it's stale (it names a skill that isn't loaded).
   - If the clash is listed under "Undecided", say it's undecided and label your pick **a guess**.
5. **Answer.**

## Answer format (at most 8 lines)

- **Use:** `<skill>`, why, in one line
- **Runner-up:** `<skill>` (or "none")
- **Ruling:** the quoted rule, "undecided, so this is a guess", or "no clash"

Special cases. These replace the format above:
- **The task needs a skill that isn't loaded** (e.g. the user names one): say it isn't loaded in this session. You may offer a loaded alternative as a fallback.
- **No loaded skill fits:** say so plainly ("No loaded skill fits this; I can do it directly."). Don't stretch an unrelated skill to fit.

Recommend only. Don't start the task or invoke the skill you recommend.
