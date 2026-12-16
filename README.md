# which-skill

A small Claude Code plugin that helps you pick the right skill.

- `/which-skill <task>`: recommends one loaded skill for the task, names a runner-up, and applies your own clash rulings.
- `/glossary`: writes `skill-glossary.md`, a plain-language list of every loaded skill grouped by job, showing what's new or gone since the last one and suggesting clashes to rule on.

Both only run when you type them, and both read the skills loaded in the session you're in, so cloud and local sessions each get an accurate answer.

## Your rulings

`plugins/which-skill/skills/which-skill/rulings.md` decides which skill wins when several fit. Neither command ever invents a ruling.

**Changing a ruling.** Each session reads its installed copy, not the repo, so editing the file isn't enough. The easy way is to ask Claude: *"Add this ruling to which-skill and release it: …"*. By hand:
1. Edit `rulings.md`, raise `version` in `plugins/which-skill/.claude-plugin/plugin.json` (e.g. 0.2.1 → 0.2.2), commit and push.
2. Cloud sessions pick it up automatically the next time a fresh session starts.
3. On your computer, run `/plugin marketplace update which-skill-marketplace`, then `/plugin update which-skill@which-skill-marketplace`, then restart Claude Code.

## Install

On your computer, in Claude Code:
```
/plugin marketplace add hassan-git/which-skill
/plugin install which-skill@which-skill-marketplace
```
Cloud sessions install it through the environment's setup script.

## Tests

`claude plugin eval plugins/which-skill --tag sandbox --runs 1 --ablation none --no-publish --allow-tools Write`
Cases tagged `needs-loaded-skills` need your real skills loaded, so check them by hand with `claude -p "/which-skill ..."`.
