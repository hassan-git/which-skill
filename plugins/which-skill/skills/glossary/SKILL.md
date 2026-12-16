---
name: glossary
description: Write skill-glossary.md listing every loaded skill by job, with its source, a "use when" line, and the user's clash rulings.
disable-model-invocation: true
---

# /glossary

Write `skill-glossary.md` in the current folder: a plain-language list of every skill loaded in this session.

## Steps

1. **Read the rulings** in `../which-skill/rulings.md`, relative to this skill's base directory. Use only the rulings written there. Never invent one.
2. **Check for an earlier glossary.** If `skill-glossary.md` already exists here, read it first and note which skills it lists. You'll overwrite it.
3. **List what's loaded.** Take the skills listed as available in this session (your own skill list: plugin, synced, built-in and connector skills). Don't scan folders on disk for more: only what's loaded counts.
4. **Write the file** in this layout:

```
# Skill glossary
Generated <date>. Only skills loaded in this session; cloud and local can differ.

## Changes since last glossary
New: <skills>   Gone: <skills>      (or "First glossary.")

## <Group>
- **<skill>** (<source>): use when <one plain line>
...

## Clash rulings
- <skill A> vs <skill B>: <rule>        (mark "(stale: <skill> not loaded)" if needed)

## Undecided clashes
- <from rulings.md>

## Possible clashes to rule on
- <skills that overlap but appear in neither section above>, one line each saying why. These are suggestions only. Don't add them to rulings.md.
```

   - **Groups**, in this order, leaving out empty ones: Building apps & sites · Docs & office files · Phone widgets · Research & learning · Browser & computer control · Daily brief · Plugin & skill tooling · Other.
   - **Source**: the plugin name before the `:` (e.g. `superpowers`), "synced skill" for an `anthropic-skills:` or un-prefixed uploaded skill, "built-in" for Claude Code's own commands, or the connector name.
   - **Use when**: one plain-language line, with no jargon.

5. **Report** in at most 5 lines: the file path, how many skills it lists, the new and gone skills, and "Overwrote the previous glossary." if step 2 found one.
