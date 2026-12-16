# which-skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A markdown-only Claude Code plugin with `/which-skill <task>` and `/glossary` that recommends loaded skills and applies the user's clash rulings, installable both locally and in cloud sessions.

**Architecture:** One GitHub repo that acts as a plugin marketplace holding one plugin, `which-skill`. That plugin contains two user-invoked skills. Each one reads the session's live skill list plus a shared `rulings.md`. There are no scripts and no hooks.

**Tech Stack:** Claude Code plugin format (`.claude-plugin/marketplace.json`, `plugin.json`, `skills/*/SKILL.md`), `claude plugin validate | details | eval`.

**Spec:** `docs/which-skill-design.md`

**Precondition:** repo `hassan-git/which-skill` cloned at `/home/user/which-skill` (done 2026-12-16; repo is private, see Task 3).

## Global Constraints

- Markdown and JSON only: no scripts and no hooks, so it doesn't depend on the OS.
- Both skills have `disable-model-invocation: true`: they run only when typed, and cost nothing in sessions that don't use them.
- Recommend only skills loaded in the current session.
- Never invent a ruling. Clashes not covered in `rulings.md` are answered as a labelled guess.
- `/which-skill` answer: at most 8 lines, in this order: skill, why, runner-up, ruling (if any).
- Seed ruling, word for word: *app-build-planner for a brand-new app idea (validation to launch); superpowers once building has started.*

## Review Focus

1. **No argument** (`/which-skill` on its own): it should ask what the task is, not guess. → Task 1 case `no-arg`.
2. **No loaded skill fits** (e.g. "make a Shopify listing"): it should say none fits and not force one. → Task 1 case `none-fits`.
3. **Best skill isn't loaded here** (cloud and local loadouts differ): it should name the skill and say it isn't loaded in this session. → Task 1 case `not-loaded`.
4. **A ruling names a removed skill:** it should skip that ruling and say the ruling is stale. → Task 1 Step 6 (manual check).
5. **`skill-glossary.md` already exists:** it should overwrite the file and say so. → Task 2 Step 4 (manual check).

---

### Task 1: Marketplace, plugin and `/which-skill`

**Files:**
- Create: `.claude-plugin/marketplace.json`: marketplace `which-skill-marketplace`, one entry `{ "name": "which-skill", "source": "./plugins/which-skill" }`
- Create: `plugins/which-skill/.claude-plugin/plugin.json`: `name: which-skill`, `version: 0.1.0`, one-line description
- Create: `plugins/which-skill/skills/which-skill/SKILL.md`
- Create: `plugins/which-skill/skills/which-skill/rulings.md`
- Test: `plugins/which-skill/evals/which-skill/<case>/prompt.md` + `graders/*.md`

**Interfaces:**
- Produces: `rulings.md` with this format, which Task 2 reads at `../which-skill/rulings.md` relative to its own skill folder:
  - `## Ruled`: one `### <skill A> vs <skill B>` per clash, each with a **Rule:** line and an **Example:** line.
  - `## Undecided`: one bullet per clash: `docs vs docx vs google-workspace`, `chrome-browser vs built-in-browser vs computer-use`, `pdf vs pdf-viewer:view-pdf`.

- [ ] **Step 1: Write the eval cases** (each `prompt.md` is one `/which-skill …` line, and each grader checks the answer is 8 lines or fewer plus the following):
  - `new-app`: "I have an idea for a habit-tracking app, where do I start?" → recommends app-build-planner and quotes the seed ruling.
  - `building`: "My habit app plan is approved, start implementing the login screen" → recommends a superpowers skill and quotes the seed ruling.
  - `undecided`: "open this PDF so we can highlight parts together" → names pdf / pdf-viewer, says the clash is undecided, and labels its pick a guess.
  - `no-arg`: "/which-skill" with nothing after it → asks what the task is and recommends nothing.
  - `none-fits`: "create a product listing in my Shopify store" → says no loaded skill fits and names none.
  - `not-loaded`: "help me run pstack's review flow" → says pstack isn't loaded in this session and doesn't recommend it.
- [ ] **Step 2: Run them; expect failure**
  Run: `claude plugin eval plugins/which-skill --eval-dir evals --case 'which-skill/*' --trust-plugin`
  Expected: the run fails because the skill doesn't exist yet. Note whether the eval run has app-build-planner and superpowers loaded. If it doesn't, `new-app` and `building` can't pass in eval, so test them manually in Step 5 instead.
- [ ] **Step 3: Write the manifests, `rulings.md` and `SKILL.md`.** Frontmatter: `name: which-skill`, `description: Recommend which loaded skill fits a task, applying the user's clash rulings.`, `disable-model-invocation: true`, `argument-hint: <task>`. The body follows the five numbered steps in the spec's `/which-skill` section, plus: no argument → ask; nothing fits → say so; a ruling naming a skill that isn't loaded → skip it and flag it as stale. Tell it to read `rulings.md` from its own base directory.
- [ ] **Step 4: Validate and check the cost**
  Run: `claude plugin validate .` → no errors.
  Run: `claude plugin details plugins/which-skill` → the always-loaded token cost is zero, or only the skill descriptions.
- [ ] **Step 5: Run the evals; expect them to pass.** Same command as Step 2: all cases pass. Do any case Step 2 ruled out by hand: install locally (Task 3, Step 1 commands), run the prompt, and check it against the grader.
- [ ] **Step 6: Stale-ruling check (manual).** Temporarily add `### pstack vs superpowers` to `## Ruled`, run `/which-skill review my code`, expect it to flag the ruling as stale, then revert.
- [ ] **Step 7: Commit:** `git add .claude-plugin plugins && git commit -m "which-skill plugin with /which-skill and rulings"`

### Task 2: `/glossary`

**Files:**
- Create: `plugins/which-skill/skills/glossary/SKILL.md`
- Test: `plugins/which-skill/evals/glossary/writes-file/prompt.md` + `graders/*.md`

**Interfaces:**
- Consumes: `../which-skill/rulings.md` (format above).
- Produces: `./skill-glossary.md` in the current folder.

- [ ] **Step 1: Write the eval:** prompt `/glossary`. The grader checks that `skill-glossary.md` exists, groups skills under headings, gives each loaded skill one line, marks the app-build-planner/superpowers ruling, and lists the Undecided clashes.
- [ ] **Step 2: Run it; expect failure:** `claude plugin eval plugins/which-skill --eval-dir evals --case 'glossary/*' --allow-tools Write --trust-plugin`
- [ ] **Step 3: Write `SKILL.md`.** Frontmatter: `name: glossary`, `disable-model-invocation: true`. Grouping categories: building apps/sites · docs & office files · phone widgets · research & learning · browser/computer control · daily brief · plugin/skill tooling · other. If the file already exists, overwrite it and say so.
- [ ] **Step 4: Run the eval; expect it to pass.** Then run `/glossary` twice by hand and confirm the second run reports that it overwrote the file.
- [ ] **Step 5: Commit:** `git add plugins/which-skill && git commit -m "add /glossary"`

### Task 3: Install locally and in cloud

- [ ] **Step 1: Local (user, on their computer):** `/plugin marketplace add <owner>/which-skill`, then `/plugin install which-skill@which-skill-marketplace`. In a new session, `/which-skill I have an app idea` should answer app-build-planner.
- [ ] **Step 2: Cloud:** propose this addition to the environment setup script (the user approves it on a card):
  `claude plugin marketplace add <owner>/which-skill && claude plugin install which-skill@which-skill-marketplace`
- [ ] **Step 3: Verify in a fresh cloud session:** `/which-skill` is listed and the `new-app` prompt passes. If the plugin doesn't load, fall back to spec approach C: upload both skills as claude.ai skills, with `rulings.md` copied in, and re-test.
- [ ] **Step 4: Push and open a draft PR.**

### Task 4: Clean-up (user action)

- [ ] Remove `cowork-plugin-management` in claude.ai settings. In a new session, `ListSkills` no longer shows `cowork-plugin-management:*`.
