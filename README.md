# which-skill

A small Claude Code plugin that helps you pick the right skill.

- `/which-skill <task>`: recommends one loaded skill for the task, names a runner-up, and applies your own clash rulings.
- `/glossary`: writes `skill-glossary.md`, a plain-language list of every loaded skill grouped by job, showing what's new or gone since the last one and suggesting clashes to rule on.

Both only run when you type them, and both read the skills loaded in the session you're in, so cloud and local sessions each get an accurate answer.

## Your rulings

Edit `plugins/which-skill/skills/which-skill/rulings.md` to decide which skill wins when several fit. Neither command ever invents a ruling.

## Install

```
/plugin install which-skill --marketplace hassan-git/which-skill
```

## Tests

`claude plugin eval plugins/which-skill --tag sandbox --runs 1 --ablation none --no-publish --allow-tools Write`
Cases tagged `needs-loaded-skills` need your real skills loaded, so check them by hand with `claude -p "/which-skill ..."`.
