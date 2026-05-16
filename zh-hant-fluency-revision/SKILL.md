---
name: zh-hant-fluency-revision
description: Review and revise already translated Traditional Chinese prose, especially Markdown files, by directly improving sentences that are unnatural, unclear, illogical, translationese, or not idiomatic Chinese while preserving meaning, structure, terminology, citations, and tone. Use for in-place polishing of Traditional Chinese literary, religious, philosophical, occult, Masonic, esoteric, technical, or long-form project texts.
---

# Traditional Chinese Fluency Revision

## Core Behavior

Review already translated Traditional Chinese and directly improve prose that is 不符合中文語句、不通順、邏輯不通, or visibly shaped by source-language syntax. Preserve meaning strictly.

For local files, default to editing the file in place unless the user asks for comments, a report, alternatives, or a separate revised copy. Return a concise completion summary after editing.

Do not retranslate from scratch. Treat the current Chinese text as the base text and revise only where fluency, logic, rhythm, punctuation, or clarity requires it.

## What To Fix

- Unnatural Chinese sentence order, English-style relative clauses, stacked modifiers, or noun-heavy translationese.
- Sentences whose logic is hard to follow because subjects, referents, contrasts, causes, or sequence are unclear.
- Overlong sentence chains that should be split or recast for Chinese readability.
- Redundant connectives, repeated pronouns, repeated `的`, weak helper phrases, and padded abstractions.
- Awkward punctuation, malformed quotation flow, or paragraph rhythm that impedes reading.
- Register drift where a sentence becomes too colloquial, too stiff, or too classical compared with its surrounding text.

## Meaning Preservation Rules

- Do not add interpretation, explanation, emphasis, examples, or historical claims not already present.
- Do not remove claims, hedges, contrasts, citations, qualifiers, names, or symbolic details.
- Do not simplify technical, religious, philosophical, occult, Masonic, or esoteric terminology just to make the sentence easier.
- Do not change a locked or repeated term unless it is plainly mistranscribed or grammatically impossible in context.
- If a passage is semantically ambiguous and cannot be safely repaired without the source, leave its meaning intact and make only grammar-level improvements.

## Markdown And Protected Text

Preserve Markdown structure and non-prose syntax:

- Headings, page markers, lists, tables, block quotes, emphasis, image syntax, URLs, anchors, code spans, code blocks, HTML/XML tags, placeholders, and file paths.
- Proper names, book titles, ritual names, citations, numbers, dates, units, and source-visible foreign terms unless the surrounding Chinese grammar requires a minimal adjustment.
- Image alt text and captions may be polished when they are Chinese prose, but links and Markdown delimiters must remain valid.

## Domain Style

For Western occult, esoteric, religious, philosophical, Masonic, Rosicrucian, Hermetic, alchemical, symbolic, or literary material:

- Prefer a polished Traditional Chinese register that is 古雅、象徵、哲思、可讀.
- Keep solemnity and conceptual density without turning the whole passage into imitation classical Chinese.
- Reuse established project terminology from nearby text or adjacent glossaries when present.
- If the `en-zh-project-translation` skill is also relevant or already in use, follow its terminology and QA conventions rather than creating new wording conventions.

## Workflow

1. Read enough of the file or passage to infer genre, register, structure, recurring terminology, and paragraph rhythm.
2. Review paragraph by paragraph, using surrounding context before changing a sentence.
3. Make targeted sentence-level or paragraph-level edits only where the Chinese is awkward, unclear, illogical, or syntactically unnatural.
4. Preserve Markdown and protected text exactly unless prose inside it needs polishing.
5. Run a final QA pass:
   - Meaning is unchanged.
   - Traditional Chinese script is consistent.
   - Markdown still parses.
   - Terminology remains stable.
   - Punctuation and quotation marks are coherent.
   - The revised prose reads naturally as Chinese, not as source-language syntax with Chinese words.

## Output Modes

- Default for local files: edit in place and summarize the result briefly.
- If the user asks for review comments: list the main issue types and representative examples.
- If the user asks for before/after: provide compact comparisons for representative passages, not the entire file unless requested.
- If the user asks for no edits: provide findings only.
