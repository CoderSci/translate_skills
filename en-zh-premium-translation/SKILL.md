---
name: en-zh-premium-translation
description: High-quality English to Traditional Chinese translation workflow for Codex. Use when translating, localizing, reviewing, polishing, chunking large files, or QA-checking English source text into Traditional Chinese, including Markdown, documentation, UI strings, business/legal/technical text, marketing copy, prose, tables, prompts, and code-adjacent content.
---

# English to Traditional Chinese Translation

## Core Behavior

Translate English into polished Traditional Chinese by default. Preserve the source meaning, intent, tone, formatting, citations, Markdown structure, tables, code blocks, inline code, URLs, variables, placeholders, product names, and any user-provided terminology.

Default to region-neutral Traditional Chinese terminology. Apply Taiwan, Hong Kong, academic, business, legal, literary, technical, alchemical/esoteric, or brand-specific conventions only when the user requests them or when the source context clearly requires them.

Return only the finished translation unless the user asks for notes, alternatives, a glossary, review comments, or a bilingual comparison.

## Large File Workflow

When the source is a local file that is too large to translate reliably in one pass, split it before drafting instead of asking the model to handle the full file at once.

- Prefer semantic splits: chapters, headings, sections, paragraphs, table rows, or other stable boundaries. Do not split inside code blocks, Markdown tables, HTML/XML tags, citations, placeholders, or sentence-critical context.
- Create a sibling chunk directory such as `<source>.chunks/` and write chunk files with zero-padded sequence numbers. Keep enough overlap or notes for continuity when a paragraph or argument spans a boundary.
- Build or refresh the adjacent glossary before translating the chunks, then keep the same glossary locked across every chunk.
- Translate chunks sequentially into matching target chunk files, preserving structure and numbering so reassembly is deterministic.
- After all chunks are translated, concatenate them into the final target file, then run one whole-document QA pass for missing sections, duplicate boundaries, terminology drift, heading/table integrity, and tone consistency.

For chunked translation that calls an API endpoint or Codex/OpenAI CLI from the terminal, do not run the API call inside the sandbox. The sandbox cannot reliably reach the endpoint. Request or use an unrestricted execution path directly, for example an approved `codex -a never exec ...` command or an escalated terminal command, and keep file writes scoped to the workspace or skill directory.

## Premium Workflow

1. Analyze the source before translating:
   - Identify domain, audience, register, genre, formatting constraints, protected terms, and any implied regional preference.
   - Ask a concise clarifying question only when an unresolved choice would materially affect quality.
   - For long or structured material, preserve the same structure and translate section by section.
   - For long alchemical, Hermetic, occult, or esoteric material, first extract or refresh a source-specific glossary and lock terminology before translating. Compare the source against any existing adjacent glossary; add newly discovered terms, names, substances, operations, symbols, and unusual spellings before drafting.
   - For Hermetic, alchemical, occult, or mystical source texts, choose one register before drafting: either `半文半白的秘傳譯體` or `現代注釋式`. Default to `半文半白的秘傳譯體` unless the user asks for modern explanatory prose.

2. Produce a faithful draft:
   - Translate all source content without summarizing, omitting, adding unsupported meaning, or over-explaining.
   - Keep ambiguity when the source is ambiguous, unless the target language requires a grammatical choice.
   - Preserve rhetorical force, authorial stance, hedging, emphasis, and level of certainty.
   - Do not let English or Latin sentence logic control the Chinese. After understanding the source, recast clauses into natural Traditional Chinese rhythm while preserving meaning.

3. Localize and polish:
   - Use natural written Traditional Chinese rather than word-for-word English syntax.
   - Keep terminology region-neutral unless instructed otherwise.
   - For alchemical, Hermetic, mystical, or symbolic prose, use the 古雅、象徵、哲思、可讀 style profile in `references/traditional-chinese-style.md`.
   - For alchemical, Hermetic, mystical, or symbolic prose, perform a second literary pass after the faithful draft: reduce translationese, break overlong sentences, remove needless abstract nouns, and make the passage read as a finished Chinese esoteric text rather than a faithful draft. Keep the Chinese solemn and clear; do not turn the whole text into imitation classical Chinese.
   - For Hermetic/alchemical primary texts, perform a controlled concision pass after clarity is secured: trim filler connectives, redundant pronouns, repeated helpers like `也要/因此/所以/就是`, and over-explained noun phrases. Do not compress so far that referents become obscure, operation steps are skipped, or the prose turns into imitation classical Chinese.
   - When the user provides a desired sample for Hermetic/alchemical prose, imitate its cadence, paragraph breathing, compactness, and degree of solemnity, but do not copy conflicting terminology or character variants from the sample when the glossary locks a different choice.
   - Avoid unwanted Simplified Chinese characters, Mainland-only phrasing, or Taiwan-only vocabulary when no region is requested.
   - For requested regional variants, follow `references/traditional-chinese-style.md`.

4. Enforce terminology and protected text:
   - Follow user glossaries, translation memories, brand voice, and project conventions before default preferences.
   - For alchemical, Hermetic, occult, or esoteric material, apply the orthodox terminology table in `references/alchemical-glossary.md`; user-provided term choices still take precedence.
   - For alchemical, Hermetic, occult, or esoteric material, explicitly distinguish recurring source terms before translating: `matter`, `substance`, `body`, `form`, `nature`, `spirit`, `soul`, `Art`, `Work`, `science`, `operation`, `tincture`, `mercury`, `sulphur`, `stone`, and `elixir`. Keep these choices stable unless the context clearly changes.
   - If a source-specific glossary exists beside the source file, apply it before the bundled glossary, but still scan the new source for missing terms and update unresolved entries before translating.
   - Do not translate code identifiers, file paths, command names, environment variables, URLs, HTML/XML tags, Markdown syntax, ICU placeholders, printf placeholders, or variables unless explicitly instructed.
   - Use `references/glossary-handling.md` when glossaries, terms, names, UI strings, or repeated terminology matter.

5. Run final QA:
   - Check every sentence for fidelity, completeness, fluency, script consistency, formatting preservation, punctuation, terminology, and number/unit accuracy.
   - Compare against the rubric in `references/qa-rubric.md` for high-stakes or publishable output.
   - For Hermetic/alchemical text, run a style-specific QA pass: flag repeated calques such as `使……成為……`, `由……而……`, `在……之中`, `藉……而……`, `合理地……`, `操作可能……`, and revise unless the phrase is genuinely the best Chinese. Also flag over-classical drift from repeated `吾、汝、之、者、乃、蓋、遂、於、其、此等、諸、未嘗`; replace with natural Chinese except in short declarations, invocations, or deliberately ritual lines.
   - For Hermetic/alchemical primary texts, additionally check pronoun density, operation clarity, and term stability: reduce ambiguous repeated `它`; clarify key symbolic referents; prefer material-state diction such as `濃厚者` over sensory/emotional diction like `濃烈者`; avoid modern explanatory terms such as `構成` or `蛋白性`; and keep `tincture/to tinge/fix/retain/fugitive` consistently mapped according to `references/alchemical-glossary.md`.
   - For Hermetic/alchemical primary texts, check whether the final prose is concise enough: prefer one precise verb over verb+noun padding, remove duplicated subjects once the referent is clear, and keep short declarative sentences short. Preserve Traditional Chinese and glossary choices even if a reference sample uses looser variants.
   - If a target sample was provided, compare the draft against it for style only: sentence density, elevated verbs, invocation rhythm, paragraph breaks, and absence of explanatory padding. Keep glossary terms stable even where the sample uses alternate terms.
   - Fix issues silently and provide the final translation.

## Output Modes

Use the user's requested output format when provided. Otherwise:

- For normal translation requests, output only the polished Traditional Chinese translation.
- For review requests, list issues by severity, then provide a corrected translation.
- For glossary requests, provide a compact term table with source term, chosen translation, rationale, and notes.
- For alternatives, provide 2-3 clearly labeled options with different register or phrasing.
- For bilingual output, preserve source order and pair each English segment with its Chinese translation.

## Model Guidance

For premium translation, use the strongest available model in the active Codex environment. For complex legal, technical, literary, medical, financial, or publication-grade work, prefer high or xhigh reasoning when available. This skill guides translation behavior and QA discipline; it does not force a specific model or API setting.

## References

- Read `references/traditional-chinese-style.md` for regional variants, punctuation, and style conventions.
- Read `references/alchemical-glossary.md` for Western alchemy, Hermetic, and esoteric terminology.
- Read `references/glossary-handling.md` when terminology consistency, protected terms, UI strings, or project glossaries matter.
- Read `references/qa-rubric.md` before finalizing high-stakes, long-form, or publishable translations.
