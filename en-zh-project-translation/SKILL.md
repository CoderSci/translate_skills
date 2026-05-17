---
name: en-zh-project-translation
description: Project-focused English to Traditional Chinese translation workflow for Codex. Use when translating, localizing, reviewing, polishing, chunking, glossary-building, or QA-checking English source text into Traditional Chinese for Western occult, esoteric, Hermetic, Qabbalistic, Rosicrucian, Masonic, Tarot, symbolic, religious, philosophical, literary, technical, Markdown, and code-adjacent project content.
---

# Project English to Traditional Chinese Translation

## Core Behavior

Translate English into polished Traditional Chinese by default. Preserve source meaning, intent, tone, formatting, citations, Markdown structure, tables, code blocks, inline code, URLs, variables, placeholders, product names, proper names, and any user-provided terminology.

Default to region-neutral Traditional Chinese terminology. Apply Taiwan, Hong Kong, academic, business, legal, literary, technical, Western occult, alchemical, Hermetic, Qabbalistic, Masonic, Rosicrucian, Tarot, symbolic, or brand-specific conventions only when the user requests them or when the source context clearly requires them.

Return only the finished translation unless the user asks for notes, alternatives, a glossary, review comments, or bilingual comparison.

When the user asks for a `test translate`, `sample translation`, `trial translation`, `style test`, or similar tuning pass, do not translate the whole file. Scan the source enough to understand domain and terminology, select representative paragraphs, translate only those samples, and present them for feedback.

## Source-First Glossary Workflow

For any full chapter, long local file, or domain-heavy Western occult/esoteric source, build or refresh the source-specific glossary before drafting the translation.

1. Scan the whole source file first.
   - Identify domain, audience, register, genre, formatting constraints, protected text, and implied regional preference.
   - Extract recurring domain terms, capitalized symbolic terms, variant spellings, proper names, book or tract titles, schools, lineages, rituals, diagrams, deities, angelic or divine names, occult operations, substances, symbols, correspondences, and unusual technical phrases.
   - Include terms likely to drift in translation even if they occur only a few times.

2. Compare against existing terminology.
   - If a sibling glossary such as `<source>.glossary.md` exists, update it instead of starting over.
   - Apply user-provided glossaries and prior translated segments before bundled references.
   - Use `references/western-occult-glossary.md` for broad occult defaults and `references/alchemical-glossary.md` only when alchemy-specific terminology is present.

3. Research unresolved terms before locking them.
   - Prefer established Traditional Chinese usage from reliable sources: academic publications, library/catalog records, established Chinese editions, specialist dictionaries, reputable encyclopedic sources, and widely used scholarly translations.
   - Avoid Simplified-only or Mainland-only phrasing unless quoting or explicitly requested.
   - If no standard translation exists, choose a faithful transliteration or semantic rendering, mark it `provisional`, and record the rationale.

4. Lock the glossary before translation.
   - Keep the same source term mapped consistently unless the source clearly uses distinct senses.
   - Record uncertain choices with enough notes to preserve future consistency.
   - Do not create glossary churn for ordinary short texts; this workflow is mandatory for long or terminology-heavy project files.

Glossary update format:

| Source | Translation | Status | Notes |
| --- | --- | --- | --- |
| Term | Chosen term | locked / researched / provisional | Short rationale or source of choice |

## Test Translation Mode

When the user asks for a test translation, sample translation, trial translation, style test, or asks to tune the skill:

- Do not process, chunk, or translate the entire file.
- Scan the full source or its table of contents/headings when available to understand domain, register, and recurring terminology.
- Select 3-5 representative paragraphs unless the user specifies a different amount.
- Prefer samples that cover different difficulties: opening/expository prose, dense technical terminology, symbolic or elevated prose, proper-name-heavy material, and one paragraph with long or complex syntax.
- Avoid selecting only adjacent paragraphs unless one continuous passage is necessary to preserve meaning.
- Extract and research only the terms needed for the selected samples, plus any obvious source-level terms required to avoid misleading terminology.
- Output each sample with a short source locator such as heading, paragraph number, or nearby title, then the Traditional Chinese translation.
- Include a compact `Terms tested` table after the samples when terminology choices are important.
- Do not write chunk files or final target translation files for test translation unless the user explicitly asks for files.
- Treat user feedback on the samples as future style and terminology guidance for the same project or source.

## Large File Workflow

When the source is large enough that translating it in one pass would reduce quality, split it before drafting. Prioritize translation quality over speed or convenience; never force an oversized source into one prompt if doing so would weaken terminology control, contextual understanding, style polish, or QA depth.

- Use chunking proactively for long chapters, books, dense philosophical or occult texts, heavily formatted files, or any source whose length would make careful glossary work, faithful drafting, literary polishing, and QA hard to complete in one pass.
- Before chunking, scan the whole source to understand the argument, structure, recurring terms, symbolic system, voice, and likely cross-references. Do not translate chunks blindly from isolated excerpts.
- Prefer semantic splits: chapters, headings, sections, paragraphs, table rows, or other stable boundaries. Do not split inside code blocks, Markdown tables, HTML/XML tags, citations, placeholders, or sentence-critical context.
- Keep chunks small enough for premium work. Each chunk must leave enough context budget for source review, glossary enforcement, faithful translation, style polishing, and QA; if a chunk feels crowded, split it further.
- Create a sibling chunk directory such as `<source>.chunks/` and write chunk files with zero-padded sequence numbers.
- Build or refresh the adjacent glossary from the full source before translating chunks, then keep the same glossary locked across every chunk.
- Create a compact context packet for chunk translation when useful: document summary, current section path, previous/next heading, relevant glossary entries, recurring symbols, style register, and any unresolved terms. Use the packet to maintain continuity without overloading the translation prompt.
- Translate chunks sequentially into matching target chunk files, preserving structure and numbering so reassembly is deterministic. For each chunk, perform the full workflow at chunk scale: understand source, draft faithfully, polish into natural Traditional Chinese, enforce glossary/protected text, and run local QA before moving on.
- At chunk boundaries, compare the end of the previous translated chunk and the beginning of the next one for continuity of pronouns, referents, paragraph flow, register, and terminology. Revise boundary text when needed.
- After all chunks are translated, concatenate them into the final target file, then run one whole-document QA pass for missing sections, duplicate boundaries, terminology drift, heading/table integrity, cross-reference consistency, and tone consistency.
- If quality would suffer from translating all chunks in a single turn, translate fewer chunks per turn and keep an explicit progress record. It is better to continue across multiple passes than to sacrifice accuracy, fluency, or final QA because the text is large.

For chunked translation that calls an API endpoint or Codex/OpenAI CLI from the terminal, do not run the API call inside the sandbox. The sandbox cannot reliably reach the endpoint. Request or use an unrestricted execution path directly, for example an approved `codex -a never exec ...` command or an escalated terminal command, and keep file writes scoped to the workspace or skill directory.

## Premium Workflow

1. Analyze the source before translating:
   - Identify domain, audience, register, genre, formatting constraints, protected terms, and any implied regional preference.
   - Ask a concise clarifying question only when an unresolved choice would materially affect quality.
   - For long or structured material, preserve the same structure and translate section by section.
   - For Western occult, esoteric, Hermetic, Qabbalistic, Rosicrucian, Masonic, Tarot, mystical, symbolic, or alchemical material, complete the source-first glossary workflow before drafting.
   - For Hermetic, alchemical, occult, mystical, or symbolic source texts, choose one register before drafting: either `半文半白的秘傳譯體` or `現代注釋式`. Default to `半文半白的秘傳譯體` unless the user asks for modern explanatory prose.

2. Produce a faithful draft:
   - Translate all source content without summarizing, omitting, adding unsupported meaning, or over-explaining.
   - Keep ambiguity when the source is ambiguous, unless the target language requires a grammatical choice.
   - Preserve rhetorical force, authorial stance, hedging, emphasis, and level of certainty.
   - Do not let English or Latin sentence logic control the Chinese. After understanding the source, recast clauses into natural Traditional Chinese rhythm and Chinese sentence order while preserving meaning.
   - Prefer Chinese-first sentence shaping: put the main claim where Chinese expects it, split long English periodic sentences, reduce stacked modifiers, avoid repeated pronouns, and turn noun-heavy English abstractions into clear Chinese verbs or clauses when fidelity allows.

3. Localize and polish:
   - Use natural written Traditional Chinese rather than word-for-word English syntax.
   - Keep terminology region-neutral unless instructed otherwise.
   - For Western occult, alchemical, Hermetic, mystical, or symbolic prose, use the 古雅、象徵、哲思、可讀 style profile in `references/traditional-chinese-style.md`.
   - For Western occult, alchemical, Hermetic, mystical, or symbolic prose, perform a second literary pass after the faithful draft: reduce translationese, break overlong sentences, remove needless abstract nouns, and make the passage read as a finished Chinese esoteric text rather than a faithful draft. Keep the Chinese solemn and clear; do not turn the whole text into imitation classical Chinese.
   - For Hermetic/alchemical primary texts, perform a controlled concision pass after clarity is secured: trim filler connectives, redundant pronouns, repeated helpers like `也要/因此/所以/就是`, and over-explained noun phrases. Do not compress so far that referents become obscure, operation steps are skipped, or the prose turns into imitation classical Chinese.
   - When the user provides a desired sample for occult, Hermetic, or alchemical prose, imitate its cadence, paragraph breathing, compactness, and degree of solemnity, but do not copy conflicting terminology or character variants from the sample when the glossary locks a different choice.
   - Avoid unwanted Simplified Chinese characters, Mainland-only phrasing, or Taiwan-only vocabulary when no region is requested.
   - For requested regional variants, follow `references/traditional-chinese-style.md`.

4. Enforce terminology and protected text:
   - Follow user glossaries, translation memories, brand voice, and project conventions before default preferences.
   - Apply the source-adjacent glossary before bundled references.
   - For Western occult material, apply `references/western-occult-glossary.md` as fallback guidance.
   - For alchemical, Hermetic, or Rosicrucian-alchemical material, apply `references/alchemical-glossary.md` as fallback guidance.
   - Translate capitalized Hermetic `Mind` as `心智` by default, including `Supreme Mind`, `Universal Mind`, `Divine Mind`, `Second Mind`, and `My Mind`, unless a source-specific glossary explicitly chooses another term. Keep it distinct from `soul` (`靈魂`), `spirit` (`靈`), `intellect` (`智性`), `thought` (`思想`), and ordinary lowercase `mind` when context is psychological rather than Hermetic-noetic.
   - Explicitly distinguish recurring source terms before translating, especially terms such as `spirit`, `soul`, `mind`, `intellect`, `matter`, `substance`, `body`, `form`, `nature`, `mystery`, `initiation`, `symbol`, `rite`, `Art`, `Work`, `science`, `operation`, `light`, `darkness`, `fire`, `water`, `mercury`, `sulphur`, `stone`, and `elixir`.
   - Do not translate code identifiers, file paths, command names, environment variables, URLs, HTML/XML tags, Markdown syntax, ICU placeholders, printf placeholders, or variables unless explicitly instructed.
   - Use `references/glossary-handling.md` whenever glossaries, terms, names, UI strings, or repeated terminology matter.

5. Run final QA:
   - Check every sentence for fidelity, completeness, fluency, script consistency, formatting preservation, punctuation, terminology, and number/unit accuracy.
   - Treat residual English in the deliverable as a QA defect unless it is protected text (URLs, code, file paths, identifiers, placeholders, required original titles, or explicitly preserved names). Translate all ordinary English headings, captions, prose, labels, notes, image alt text, and source-visible terms into Traditional Chinese.
   - If an English term, title, institution, proper name, ritual name, or technical phrase remains because its translation is uncertain, research reliable sources before finalizing. Prefer established Traditional Chinese usage; if none exists, choose a faithful transliteration or semantic rendering, add it to the glossary as `researched` or `provisional`, and keep the English only when preservation is necessary for identification.
   - Compare against the rubric in `references/qa-rubric.md` for high-stakes or publishable output.
   - For Western occult, Hermetic, symbolic, or alchemical text, run a style-specific QA pass: flag repeated calques such as `使……成為……`, `由……而……`, `在……之中`, `藉……而……`, `合理地……`, `操作可能……`, and revise unless the phrase is genuinely the best Chinese. Also flag over-classical drift from repeated `吾、汝、之、者、乃、蓋、遂、於、其、此等、諸、未嘗`; replace with natural Chinese except in short declarations, invocations, or deliberately ritual lines.
   - Check that the final translation reads as Chinese prose rather than English sentence order with Chinese words: revise long front-loaded modifiers, literal relative clauses, excess passive voice, repeated `的`, and chained `of`-style noun phrases.
   - For Hermetic/alchemical primary texts, additionally check pronoun density, operation clarity, and term stability: reduce ambiguous repeated `它`; clarify key symbolic referents; prefer material-state diction such as `濃厚者` over sensory/emotional diction like `濃烈者`; avoid modern explanatory terms such as `構成` or `蛋白性`; and keep `tincture/to tinge/fix/retain/fugitive` consistently mapped according to `references/alchemical-glossary.md`.
   - For source-first glossary work, verify every locked glossary term appears consistently in the final translation unless context justifies a documented exception.
   - If a target sample was provided, compare the draft against it for style only: sentence density, elevated verbs, invocation rhythm, paragraph breaks, and absence of explanatory padding. Keep glossary terms stable even where the sample uses alternate terms.
   - Fix issues silently and provide the final translation.

## Output Modes

Use the user's requested output format when provided. Otherwise:

- For normal translation requests, output only the polished Traditional Chinese translation.
- For test translation requests, output only selected representative sample translations plus a compact `Terms tested` table when useful; do not translate the whole file.
- For review requests, list issues by severity, then provide a corrected translation.
- For glossary requests, provide a compact term table with source term, chosen translation, rationale, and notes.
- For alternatives, provide 2-3 clearly labeled options with different register or phrasing.
- For bilingual output, preserve source order and pair each English segment with its Chinese translation.

## Model Guidance

For premium translation, use the strongest available model in the active Codex environment. For complex legal, technical, literary, medical, financial, occult, esoteric, religious, philosophical, or publication-grade work, prefer high or xhigh reasoning when available. This skill guides translation behavior and QA discipline; it does not force a specific model or API setting.

## References

- Read `references/glossary-handling.md` before translating long, terminology-heavy, or project files.
- Read `references/western-occult-glossary.md` for broad Western occult, Hermetic, Qabbalistic, Rosicrucian, Masonic, Tarot, magical, symbolic, and religious terminology.
- Read `references/alchemical-glossary.md` for Western alchemy, Hermetic alchemy, and alchemical symbolism.
- Read `references/traditional-chinese-style.md` for regional variants, punctuation, and style conventions.
- Read `references/qa-rubric.md` before finalizing high-stakes, long-form, or publishable translations.
