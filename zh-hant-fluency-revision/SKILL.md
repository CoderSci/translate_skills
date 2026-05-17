---
name: zh-hant-fluency-revision
description: Review and revise already translated Traditional Chinese prose, especially Markdown files, by directly improving sentences that are unnatural, unclear, illogical, translationese, or not idiomatic Chinese while preserving meaning, structure, terminology, citations, and tone. Use for in-place polishing of Traditional Chinese literary, religious, philosophical, occult, Masonic, esoteric, technical, or long-form project texts.
---

# Traditional Chinese Fluency Revision

## Core Behavior

Review already translated Traditional Chinese and directly improve prose that is 不符合中文語句、不通順、邏輯不通, sentence flow is too long or tangled, or the logic is weakened by missing 連接詞 or 轉折詞. Preserve meaning strictly.

For local files, default to editing the file in place unless the user asks for comments, a report, alternatives, or a separate revised copy. Return a concise completion summary after editing.

When the user provides a folder or directory path, expand it only to Markdown files ending in `.md`. Do not process backup files or alternate copies such as `.bak`, `.md.bak`, `.bak.md`, temporary files, hidden files, or editor swap files unless the user explicitly names those files.

When the user provides multiple files, review each file deliberately and completely. Do not sample, skim, or randomly browse among files; process each provided file paragraph by paragraph with enough surrounding context to preserve local terminology, rhythm, and argument flow.

Do not retranslate from scratch. Treat the current Chinese text as the base text and revise only where fluency, logic, rhythm, punctuation, sentence length, or clarity requires it.

## What To Fix

- Unnatural Chinese sentence order, English-style relative clauses, stacked modifiers, or noun-heavy translationese.
- Sentences whose logic is hard to follow because subjects, referents, contrasts, causes, or sequence are unclear.
- Overlong sentence chains that should be split, reordered, or recast for Chinese readability.
- Missing or weak 連接詞 and 轉折詞 where the relationship between clauses is unclear, such as contrast, cause, concession, sequence, conclusion, or example.
- Redundant connectives, repeated pronouns, repeated `的`, weak helper phrases, padded abstractions, and false connectors that make logic look connected while remaining unclear.
- Awkward punctuation, malformed quotation flow, or paragraph rhythm that impedes reading.
- Register drift where a sentence becomes too colloquial, too stiff, or too classical compared with its surrounding text.

## Sentence Flow And Logic

Actively inspect sentence length and clause logic, especially in translated literary, religious, philosophical, occult, or academic prose.

- If a sentence carries multiple claims, nested modifiers, citations, contrasts, or cause-effect turns, prefer splitting it into two or more natural Chinese sentences unless the long rhythm is clearly intentional and readable.
- When splitting, preserve the original order of ideas unless Chinese logic requires a small reorder for clarity.
- Add a light connector only when the relationship is already implied by context and the Chinese sentence needs it to read smoothly. Common functions include `然而`, `因此`, `於是`, `同時`, `換言之`, `其後`, `由此`, `此外`, `尤其`, `但`, and `則`.
- Do not add a connector that changes the argument, strengthens a weak claim, turns sequence into causation, or turns parallel ideas into contrast.
- Prefer Chinese-native flow over mechanical connectors. Sometimes the best repair is to split the sentence, repeat a clear subject, or move the main claim forward rather than adding `因此/然而`.
- Check paragraph-to-paragraph transitions when a paragraph opens abruptly after a quote, image caption, page marker, or dense argument. Add or adjust wording only if the relation is clear from context.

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
2. If a folder is provided, list only `.md` files from that folder and exclude `.bak`, `.md.bak`, `.bak.md`, hidden, temporary, or editor swap files unless explicitly requested.
3. If multiple files are provided, handle every file in turn and complete a paragraph-by-paragraph pass for one file before moving to the next. Keep brief notes on repeated terminology or style choices that should remain consistent across files.
4. Review paragraph by paragraph, using surrounding context before changing a sentence. For long files, continue systematically through the file rather than selecting only the most visible or easiest passages.
5. Identify overlong sentences and decide whether to split, reorder, or recast them so they read as natural Traditional Chinese.
6. Check whether each sentence and paragraph has enough logical linkage. Add or adjust 連接詞/轉折詞 only when the implied relationship is clear and the current Chinese feels abrupt or logically underconnected.
7. Make targeted sentence-level or paragraph-level edits only where the Chinese is awkward, unclear, illogical, too long, underconnected, or syntactically unnatural.
8. Preserve Markdown and protected text exactly unless prose inside it needs polishing.
9. Run a final QA pass:
   - Meaning is unchanged.
   - Traditional Chinese script is consistent.
   - Markdown still parses.
   - Terminology remains stable.
   - Every provided file has been reviewed paragraph by paragraph, without random sampling or partial browsing.
   - Folder inputs included only intended `.md` files and excluded backup, hidden, temporary, and swap files unless explicitly requested.
   - Punctuation and quotation marks are coherent.
   - Overlong sentences have been split or justified by readable rhythm.
   - Connectors and transitions clarify existing logic without adding new meaning.
   - The revised prose reads naturally as Chinese, not as source-language syntax with Chinese words.

## Output Modes

- Default for local files: edit in place and summarize the result briefly.
- If the user asks for review comments: list the main issue types and representative examples.
- If the user asks for before/after: provide compact comparisons for representative passages, not the entire file unless requested.
- If the user asks for no edits: provide findings only.
