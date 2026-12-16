# which-skill: design

Status: approved approach, short design. Date: 2026-12-16.

## Why

I have about 40 skills across plugins, uploaded skills and built-ins, and several of them overlap. I want one command that tells me which skill to use for a task, following my own rulings where skills clash. It has to work the same in cloud and local Claude Code sessions, even though the two may load different skill sets.

## Goals

- `/which-skill <task>` recommends **one** skill for the task, names a runner-up, and says which ruling settled it if there was a clash.
- My clash rulings live in a plain file in my repo that I can edit.
- `/glossary` writes a list of every loaded skill I can browse, only when I ask for it.
- It works in cloud and local sessions.

## Non-goals

- No scan at session start and no auto-rebuild. Claude already gets the live skill list (on-disk, built-in and connector skills) at the start of every session. That list is the source of truth.
- No scripts, so nothing depends on the OS (pure markdown plugin).
- It doesn't install, remove or enable skills.

## Anti-goals (it fails if...)

- It costs context tokens in sessions where I never use it.
- It recommends a skill that isn't loaded in the current session.
- It makes up a ruling I never wrote.

## Approaches considered

| | Approach | Trade-off | Verdict |
|---|---|---|---|
| A | Session-start script scans the disk and regenerates a glossary; `/which-skill` combines it with the live list | Repeats data Claude already has, can't see built-in or connector skills, adds tokens to every session, needs a script for each OS | Rejected |
| **B** | Markdown-only plugin: `/which-skill`, `/glossary`, `rulings.md`; reads the live list when invoked | Glossary isn't saved anywhere unless I run `/glossary` | **Chosen** |
| C | Upload `/which-skill` as a claude.ai skill (syncs to sessions automatically) | No install step, but rulings live outside my repo and it's unclear whether it syncs to local Claude Code | Kept as a fallback if cloud install fails |

## Design

**Repo:** my own GitHub repo, set up as a plugin marketplace containing one plugin, `which-skill`.

**`rulings.md`**: one entry per clash: the skills involved, the rule, and an example of when it applies. Seeded with my one ruling:
- *app-build-planner vs superpowers:* use app-build-planner for a brand-new app idea (validation to launch). Use superpowers once building has started.

Other likely clashes are listed under "Undecided" for me to rule on. The plugin does **not** decide them: docs vs docx vs google-workspace; chrome-browser vs built-in-browser vs computer-use; pdf vs pdf-viewer.

**`/which-skill <task>`**: instructions for Claude to:
1. Read the skills loaded in this session (its own list).
2. Shortlist the skills that fit the task.
3. If a ruling covers the shortlist, apply it and quote it. If the clash is under "Undecided", say so and give its best guess labelled as a guess.
4. Answer: the skill, why, the runner-up, and the ruling (if any). Keep it under about 8 lines.
5. If the best skill isn't loaded here (e.g. loaded locally but not in cloud), say so instead of recommending it.

**`/glossary`**: writes `skill-glossary.md` to the current folder: every loaded skill grouped by purpose, a one-line plain description of each, and the clashes with their rulings marked.

**Install:**
- Local: `/plugin marketplace add <me>/<repo>`, then install `which-skill`.
- Cloud: the environment setup script runs `claude plugin marketplace add <me>/<repo>` and `claude plugin install which-skill@<marketplace>`. These commands exist in the cloud CLI. **Still to verify:** that a plugin installed this way loads in the session. If it doesn't, use approach C.

**After it works:** remove `cowork-plugin-management`.

## Left to the builder

- Plugin file layout (command files vs skill folders), file naming, and glossary grouping categories.
- Whether to add `claude plugin eval` cases for `/which-skill` (suggested: three or four tasks with known answers, including the app-build-planner/superpowers clash).
