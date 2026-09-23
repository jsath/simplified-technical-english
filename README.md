# Simplified Technical English ✈️

A Claude skill that kills AI slop using the writing standard built for
aircraft maintenance manuals. It works in Claude Code and can be uploaded to
Claude.ai, for one person or for a whole organization.

Aircraft maintenance manuals cannot afford ambiguity, so the aerospace
industry built **ASD-STE100 Simplified Technical English**: each word usually
has one approved meaning, instructions are 20 words or fewer, every
instruction is a command. A mechanic in any country can read one and do the
right thing.

AI-generated text fails in the exact opposite way. Long sentences. Hedged
claims. "Leverage" and "seamless" and "it's important to note". This skill
applies the STE writing rules to any text and the slop dies mechanically:

- **Approved words, approved meanings** - "follow" means come after, never
  obey. "Check" is a noun, never a verb
- **Hard sentence limits** - 20 words per instruction, 25 per description,
  counted with the STE counting rules
- **One instruction per sentence** - sequences become numbered steps
- **Condition first** - "Before you remove the cover, disconnect the power."
- **Active voice, imperative commands** - "Remove the bolt", never "the bolt
  should be removed"
- **Safety instructions** - WARNING or CAUTION, the command or condition, then
  the risk
- **Word swaps checked against the Issue 9 dictionary** - utilize→use,
  commence→start, enough→sufficient, should→must, however→but
- **An AI-slop blocklist** (a house rule, not STE) - delve, crucial, seamless,
  robust, and friends, deleted on sight

## Aligned to ASD-STE100 Issue 9

The skill restates the writing rules of ASD-STE100 **Issue 9** (2025-01-15) in
its own words and cites the matching rule number for each one. It was checked
rule by rule, and every word swap row by row, against the official Issue 9
text. Rules that are this skill's own additions (the slop blocklist, the
em-dash ban, "keep every fact") are labeled as house rules. A house rule can
be stricter than STE but never makes the text break an STE rule.

The skill does **not** contain the STE dictionary. Strict, certified STE
needs the dictionary, so the skill never claims that its output is certified.

## Install

### Claude Code

```bash
git clone https://github.com/Mabuti/simplified-technical-english.git
cp -r simplified-technical-english/skills/technical-english ~/.claude/skills/
```

### Claude.ai (personal or organization-wide)

Zip the skill folder:

```bash
cd simplified-technical-english/skills
zip -r technical-english.zip technical-english
```

- **Personal:** upload the zip under **Customize > Skills**.
- **Organization-wide (Team or Enterprise):** an owner turns on **Cloud code
  execution and file creation** and **Skills** in **Organization settings >
  Plugins & skills** (Policy tab), then uploads the zip with **Add > Upload a
  skill**. The skill is then on for everyone, and each user can turn it off.

## Use

In Claude Code:

```
/technical-english rewrite the README in this repo
```

```
/technical-english audit: <paste any text>
```

Or just ask naturally: "de-slop this", "make this readable", "apply STE to
this doc". The skill triggers on its own, which is also how it works on
Claude.ai.

Three modes:
- **Rewrite** (default) - full rules, outputs the rewrite plus a violation report
- **Audit** - violation report only, nothing rewritten
- **Light** - for marketing copy with a voice worth keeping, applies only the
  sentence limits, active voice, word swaps, and the house rules. Light mode
  output is not STE, and the skill says so.

## Example

**Before** (one 43-word sentence):

> In order to facilitate the seamless integration of the authentication
> module, it is important to note that developers should ensure that the
> configuration file has been comprehensively updated prior to commencing the
> installation of the module, which can be accomplished via the CLI.

**After** (longest sentence: 15 words):

> Before you install the authentication module, make sure that the
> configuration file is fully updated. A fully updated configuration file
> helps you connect the authentication module to [system missing]. You can
> install the authentication module with the CLI.

The condition comes first. "Ensure" keeps its meaning of "verify" ("make sure that").
"Authentication module" is the same term every time. The source never says
what the module connects to, so the rewrite marks the gap instead of guessing.

## What it will not do

It does not delete facts to look concise. It does not touch code, commands,
or quoted strings. It does not invent a value to complete a sentence, it
marks the gap. It does not claim that its output is certified STE.

## Attribution

Based on the writing rules of ASD-STE100 Simplified Technical English, Issue
9, a standard of the Aerospace, Security and Defence Industries Association
of Europe (ASD), maintained by ASD's Simplified Technical English Maintenance
Group (STEMG). ASD-STE100 is a registered trademark of ASD. This is an
independent skill that restates the rules in its own words. It is not the
official standard and does not contain the STE dictionary. The official
standard is available free of charge from
[asd-ste100.org](https://www.asd-ste100.org).

## License

MIT © Johann Sathianathen

---

Built by [Johann Sathianathen](https://johann.fyi). I build AI systems like
this every week and break them down inside
[AI Operators](https://www.skool.com/ai-operators-5011/about). You do not
need it to use this skill.
