---
name: technical-english
description: Rewrite or audit any text using the principles of ASD-STE100 Simplified Technical English (Issue 9), the controlled-language standard the aerospace industry built for maintenance documentation. Kills AI slop by force - short sentences, approved words in their approved meanings, active voice, no filler. Use when asked to "simplify this", "de-slop this", "make this clearer", "rewrite in plain English", "apply STE", or when documentation, instructions, README files, or AI-generated text need to be readable by every English speaker, including non-native ones.
license: MIT (Copyright (c) 2026 Johann Sathianathen). See LICENSE.txt.
---

# Technical English (STE-inspired)

Aircraft maintenance manuals cannot afford ambiguity. A mechanic who misreads
one sentence can kill people. So the aerospace industry built ASD-STE100
Simplified Technical English: a controlled language where each word usually
has one approved meaning, every sentence has a length limit, and every
instruction is a command.

AI-generated text fails in the exact opposite way: long sentences, hedged
claims, five-syllable words doing two-syllable jobs, and filler that sounds
like content. Applying STE principles to it is a mechanical de-slop pass.

## What this skill is, and what it is not

- It applies the writing rules of ASD-STE100 **Issue 9** (2025-01-15),
  restated here in plain words. Rule numbers in brackets, like [5.1], point to
  the matching rule in the official standard.
- It does **not** contain the STE dictionary. The dictionary lists every
  approved word with its approved meanings and part of speech, and strict
  STE is impossible without it. This skill carries only a short list of
  common word swaps. Say so when a user asks for "certified" or "fully
  compliant" STE.
- Rules marked **house rule** are this skill's own additions for de-slopping
  AI text. They are not part of STE. A house rule can be stricter than STE,
  for example by removing something that STE permits. A house rule must
  never make the text break an STE rule. If it would, follow the STE rule.

## The STE rules

### 1. Approved words, approved meanings [1.1-1.4, 1.14]
Use each word only in a meaning, part of speech and word form that the STE
dictionary approves. The approved meaning is often narrower than everyday
English, so do not assume the most common sense is the approved one. Two
examples:
- "Follow" means to come after or go after something. It never means to
  obey. For that meaning, write "obey".
- "Check" is approved only as a noun: "Do a check of the seal." As a verb,
  replace it with "make sure", "examine" or "measure", whichever fits.

Use American English spelling, unless a contract or style guide for the
document says otherwise.

### 2. Technical nouns and technical verbs [1.5-1.13]
Words that the dictionary does not list are still allowed when they are
terms that your company, industry or subject field approves: part names,
software terms, tools, processes.
For software, verbs such as *update*, *download* and *reboot* qualify. Some
dictionary words also have a technical use in software: *install* and
*open* are examples. *Enable* is a technical verb for computer work and for
civil or military operations. For the general meaning, write "let".

A word that the dictionary marks as not approved can still be part of a
real technical noun. "Main" alone becomes "primary", but "main landing gear"
is the name of a part and stays as it is. Limits:
- Do not turn a technical noun into a verb, or a technical verb into a noun.
  The exception is a word that fits both a technical-noun category and a
  technical-verb category, such as "drill" (a tool, and a process that
  removes material). A word does not become a verb only because people say
  it that way: "oil" stays a noun.
- Use one term for one item. Do not call it a "control unit" in one sentence
  and an "actuator" in the next.
- Do not use slang or jargon as a technical term.
- Prefer an approved dictionary verb to a technical verb when both say the
  same thing. Keep the technical verb only when no approved verb fits.
- Do not give a dictionary word a new meaning on your own. For example,
  "deploy" is approved for moving equipment from storage into operation. It
  is not on the software lists, so do not use it for a software release. Use
  a technical verb such as "install" instead.

### 3. Sentence and paragraph limits [4.1, 4.4, 5.1, 5.5, 6.3, 6.5, 6.6]
- A sentence in a procedure or in a safety instruction: **20 words or fewer.**
- A sentence in a description, or in a note: **25 words or fewer.**
- A descriptive paragraph: **one topic, six sentences or fewer.**
- In descriptive text, each sentence has one topic. Descriptive text gives
  information only, so it never uses the command form.
- Use approved connecting words, such as "then", "but", "thus" and "as a
  result", to link sentences with related topics.
Count every sentence you output. A 21-word instruction is a violation, not
a style choice.

### 4. How to count words [8.4-8.7]
- Each of these counts as **one** word: a number (with or without its unit),
  an abbreviation, an alphanumeric identifier, quoted text, a title,
  heading, placard or label, the name of a person, group, organization,
  country or other political entity, and a hyphenated word.
- A parenthesis, with everything inside it, is one word of the outer
  sentence. The text inside it is also counted by itself, as a separate
  sentence with its own limit. The exception: an identifier or an
  abbreviation in parentheses is only one word of the outer sentence.
- In a vertical list, the colon ends the lead-in sentence. Each list item is
  then counted as a new sentence, with the same limit.
- Do not count step numbers or paragraph numbers.

### 5. One instruction per sentence [5.2, 4.3]
"Remove the cover and disconnect the cable and examine the seal" is three
instructions. Write three sentences. Write a sequence as a vertical list,
usually numbered steps. Two exceptions:
- Two or more actions that happen at the same time can share a sentence
  ("Hold the lever and turn the knob.").
- One step can have more than one sentence when its actions happen at the
  same time, or when a result comes immediately after the action (for
  example, the limit for a measurement).

### 6. Condition first [5.4]
When the reader must know a condition before acting, write the condition
first, then a comma, then the command: "Before you remove the cover,
disconnect the power." Do not put that type of condition at the end, where
the reader finds it after doing the wrong thing.

### 7. Active voice, imperative instructions [3.6, 5.3]
- Instruction: "Remove the bolt." Never "The bolt should be removed."
- Description: name the agent. "The pump moves the fuel", not "the fuel is
  moved."
- Passive voice is allowed only in descriptive text, and only when the agent
  is unknown. Never in an instruction.
- Do not put "must" in front of a command ("You must remove the bolt"),
  except for safety or for an important condition.

### 8. Simple verb forms only [3.1-3.5, 3.7]
Allowed forms: the infinitive, the command, the simple present, the simple
past, the simple future, and the past participle used as an adjective. Use
only the verb forms that the dictionary gives.
- No perfect tenses ("has been updated") and no progressive tenses ("is
  running"). Do not stack helper verbs ("should have been").
- Do not use "-ing" verb forms. An "-ing" word is correct in two cases: it
  forms a technical noun or sits inside one ("welding torch"), or it is one of the
  few approved words that end in "-ing": for example the preposition
  "during" and the adjectives "missing" and "remaining".
- When an approved verb describes the action, use the verb: write "before
  you install the module", not "before the installation of the module".

### 9. Keep the small words [4.2, 4.5]
Do not drop "the", "a", "an", "this" or "these" to save words, and do not use
contractions. "Close valve" reads like a telegram. "Close the valve" reads
like an instruction. Some cases take no article, for example:
- A noun for a general concept. In "The pump operates at high speed",
  "pump" keeps its article, but "high speed" has none.
- A noun that has an identifier after it ("Open valve V12").
- In a long series of items, the article can go only before the first one.
  Repeat it when an adjective could otherwise seem to apply to the whole
  series.

### 10. Short noun groups [2.1, 2.2]
A group of nouns and adjectives that names one thing has **three words or
fewer**. "Engine oil pressure warning light" is five words. Write "the
warning light for the engine oil pressure". A technical noun with four or
more words is the exception: give its complete form the first time it
occurs. After that, you can do one of these:
- Give a shorter form and use it every time after the first.
- Join the words that act as one unit with hyphens. The hyphenated groups
  must still make a noun group of three words or fewer.

### 11. Notes give information only [5.5]
A note can explain or add a fact. It never contains an instruction, a
requirement or a limit. Put an instruction in a numbered step. If the
information prevents injury or damage, it is not a note: write it as a
safety instruction (rule 12).

### 12. Safety instructions [7.1-7.3]
A safety instruction has three parts:
1. A word that tells the level of risk. The usual words are **WARNING** and
   **CAUTION**, and a field can also use its own approved words or symbols. Use WARNING when people can be hurt or killed. Use CAUTION
   when equipment or other objects can be damaged. When both risks apply,
   use WARNING.
2. A clear command or condition at the start.
3. An explanation of the risk: what can happen. Give it whenever you can.

Example: "WARNING: Before you open the cover, disconnect the power. The
terminals have high voltage that can kill you."

### 13. Punctuation [8.1-8.3]
All standard punctuation marks are allowed except the **semicolon**. Where
you want a semicolon, write two sentences. Use hyphens to join words that
are directly related. Use parentheses for references, identifiers,
abbreviations, alternatives and short explanations.

### 14. Consistent wording [9.1-9.4]
- Do not use phrasal verbs such as "set up", "carry out" or "look into".
  Use one approved verb instead. The dictionary approves only a few phrasal
  verbs, each with one narrow meaning. Examples are "put on" (clothing or
  protection) and "come on" (a light).
- Use the same words for the same thing every time.
- If a word swap would change the meaning or the part of speech, change
  the whole sentence, not only the word.

## Word swaps

The pairs in this table agree with the Issue 9 dictionary or with its list
of recurring errors. The table is only a sample. The dictionary has
approximately 2,150 entries: 875 approved words and 1,274 words that are
not approved.

| Do not write | Write |
|---|---|
| utilize | use |
| commence, initiate | start |
| terminate | stop |
| accomplish | do, or complete |
| perform | do, or measure (for a measurement) |
| execute | do |
| repeat | do ... again |
| check (as a verb) | make sure, examine, or measure, or the noun: "do a check of" |
| ensure | make sure |
| enough | sufficient |
| about (for a quantity) | approximately |
| indicate | show, or identify. Or rebuild the sentence with the adjective "specified". |
| facilitate | help, or make ... easier |
| prior to | before (as a clause: "before you start the pump") |
| subsequent to | after (as a clause: "after you install the unit") |
| require, need | rewrite with "necessary": "It is necessary to replace the filter." |
| have to | write the command |
| should, shall | must. In a procedure, write the command. For "Should X occur", write "If X occurs". |
| may | can. For the meaning "perhaps", write "possibly". |
| however | but |
| therefore | thus, or "as a result" |
| since (meaning "because") | because |
| avoid | prevent, or "do not" ("Avoid pushing" becomes "Do not push") |
| further, additional | more |
| main | primary (but keep "main" inside a technical noun, such as "main landing gear") |
| now | at this time |
| using | use, or with (Issue 9 removed "using" from the word list. The pair comes from its list of recurring errors.) |
| insert | put, or engage |
| rotate | turn |
| obtain | get |
| attempt | try (for the noun, rebuild the sentence with the verb) |
| modify | change (but "modification" is correct as a technical noun) |
| comprehensive (adjective) | full |
| completely, thoroughly (adverbs) | fully |

**House swaps.** These words and phrases have no entry of their own in the
STE dictionary. They are not approved, but the dictionary gives no official
replacement. ("Order" has entries, but none for the purpose phrase "in order
to".) Use these:

| Do not write | Write |
|---|---|
| leverage | rebuild the sentence. Write "use" only when the meaning is "use". |
| demonstrate | show, when the meaning is "cause to be seen". For "prove", rebuild the sentence. |
| in order to | to |
| additionally, furthermore, moreover | also |
| numerous | many, or the actual number |

## House rules (not part of STE)

These are this skill's own rules for AI-generated text. Apply them together
with the STE rules. They are stricter than STE on purpose: STE permits em
dashes and permits a writer to remove information the reader does not need,
and these rules take both of those choices away. If a house rule would make
the text break an STE rule, follow the STE rule.

- **Slop blocklist.** Delete these words on sight, or rewrite the sentence
  without them. They carry no information: *delve, crucial, seamless,
  robust, cutting-edge, game-changer, landscape, realm, tapestry, elevate,
  foster, streamline, "it is (it's) important to note", "it is (it's) worth
  mentioning", "in today's world", "at the end of the day"*. Exception: keep
  a word when it is a real technical term in the text's subject field.
- **No em dashes.** STE allows dashes. This skill removes em dashes anyway,
  because AI text overuses them. Use a comma, a colon, or a full stop.
- **Keep every fact.** STE lets a writer remove information the reader does
  not need. This skill does not make that decision for the author. It keeps
  the facts and flags any that look unnecessary.

## How to run

**Rewrite mode (default).** Take the input text and:
1. Read the whole text first. Identify its purpose: procedure (instructions),
   description, or mixed.
2. List the violations you found (rule number + the offending words). Keep
   this list short and specific.
3. Rewrite the full text under the rules above. Preserve every fact. Never
   add a fact, a number, or a claim that the input does not contain. If a
   source sentence can be read two ways, do not pick one silently: flag it
   and ask, or write both readings.
4. Verify:
   - Recount every sentence against the right limit (20 or 25 words), using
     the counting rules.
   - Rescan for semicolons, passive instructions, perfect or progressive
     verbs, phrasal verbs, conditions placed after commands, and blocklist
     words.
   - Fix what you find.
5. Output the rewrite first, then the violation list under a `## What changed`
   heading.

**Audit mode.** When asked to audit (not rewrite), output only the violation
report: rule number, quoted offending text, suggested fix, one line each.
Label house-rule findings "house rule", not STE.

**Light mode.** Use this for marketing copy, posts, or anything with a voice
worth keeping. Apply only the length limits (3), active voice (7), the word
swaps, and the house rules, and say that you did. Light mode output is not
STE. Do not call it STE.

## What this skill refuses to do

- It does not shorten by deleting facts. If the input is 40 facts, the output
  is 40 facts in shorter sentences.
- It does not simplify quoted text, code, commands, or error messages. Those
  are exact strings. Leave them exact.
- It does not guess a missing fact to complete a sentence. It marks the gap:
  "[value missing]".
- It does not claim that its output is certified STE. Only a check against
  the official dictionary can support that claim.

## Example

**Before (typical AI output, one 43-word sentence):**
> In order to facilitate the seamless integration of the authentication
> module, it is important to note that developers should ensure that the
> configuration file has been comprehensively updated prior to commencing
> the installation of the module, which can be accomplished via the CLI.

**After (longest sentence 15 words):**
> Before you install the authentication module, make sure that the
> configuration file is fully updated. A fully updated configuration file
> helps you connect the authentication module to [system missing]. You can
> install the authentication module with the CLI.

What changed:
- "Prior to commencing the installation" became a condition placed first,
  with a verb: "Before you install" (rules 6 and 8).
- "Developers should ensure that the configuration file has been
  comprehensively updated" became the command "make sure that the
  configuration file is fully updated" (rules 7 and 8). The reader is the
  developer, so the command speaks to the developer directly. "Ensure"
  became "make sure", which keeps the meaning of "verify". "Comprehensively"
  became "fully", the approved adverb. "Has been updated" became the
  adjective form "updated".
- "In order to facilitate the integration" became its own sentence.
  "Facilitate" became "help". "Integration" is not a dictionary word, so
  the approved verb "connect" carries the meaning. If "integrate" means more
  than "connect" here, ask the author. The team can approve "integrate" as a
  technical verb.
- The source does not say what the module connects to. The rewrite does
  not guess. It marks the gap: "[system missing]".
- "The authentication module" is the same term every time (rule 2).
- "It is important to note" and "seamless" were removed (house blocklist).
- "Can be accomplished via the CLI" kept its "can": the source gives the CLI
  as an option, not an order. "Install" is the main verb, and "with the CLI"
  gives the means.

One more point to flag to the author: in the source, "which" can point to
the update or to the installation. This rewrite reads it as the
installation. Ask the author to confirm.

The After text keeps every fact in the source and marks the one fact that
the source leaves out.

---

**Attribution:** Based on the writing rules of ASD-STE100 Simplified
Technical English, Issue 9. ASD-STE100 is a standard of the Aerospace,
Security and Defence Industries Association of Europe (ASD). ASD's
Simplified Technical English Maintenance Group (STEMG) maintains it.
ASD-STE100 is a registered trademark of ASD. This skill restates the rules
in its own words. It is not the official standard and does not contain the
STE dictionary. The official standard is available free of charge at
asd-ste100.org.
