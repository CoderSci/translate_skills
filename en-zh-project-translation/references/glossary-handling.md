# Glossary and Terminology Handling

## Precedence

Follow terminology in this order:

1. Explicit user-provided glossary or instructions.
2. Source-adjacent glossary such as `<source>.glossary.md`.
3. Existing project glossary, translation memory, or prior translated segments supplied in the prompt.
4. Bundled domain references: `western-occult-glossary.md`, then `alchemical-glossary.md` when relevant.
5. Researched standard Traditional Chinese usage from reliable sources.
6. Official product, company, API, legal, or domain terminology.
7. Stable common Traditional Chinese usage.
8. A clear region-neutral translation chosen for this task.

If two instructions conflict and the choice materially affects quality, ask one concise clarification question. If the conflict is minor, choose the option that best preserves source meaning and note the choice only if the user asked for notes.

## Protected Text

Do not translate or alter these unless explicitly instructed:

- Code identifiers, function names, class names, variables, constants, file paths, CLI commands, package names, branch names, environment variables.
- URLs, email addresses, issue IDs, ticket IDs, commit hashes, API endpoints.
- Markdown syntax, HTML/XML tags, JSX props, placeholders, ICU variables, printf tokens, template variables, and escaped characters.
- Brand names, product names, trademarks, and proper nouns without established translations.

## Source-First Glossary Extraction

Before translating a full chapter, long local file, or terminology-heavy Western occult/esoteric text:

1. Scan the full source before drafting.
2. Extract terms that are likely to affect consistency:
   - Repeated technical terms, symbolic concepts, capitalized abstractions, titles, diagrams, operations, correspondences, ritual terms, philosophical categories, schools, lineages, and unusual spellings.
   - Proper names, divine names, angelic names, deities, classical figures, places, book titles, tract titles, organizations, orders, and initiatory grades.
   - Domain-specific terms from Hermeticism, Qabbalah, Rosicrucianism, Freemasonry, Tarot, ceremonial magic, mystery religions, symbolic philosophy, and alchemy.
3. Compare the extracted terms against any existing source-adjacent glossary named like `<source>.glossary.md`.
4. Add terms that are new, unresolved, unusually spelled, or likely to drift in translation.
5. Resolve the glossary before translating; user choices override bundled defaults.
6. Translate with the glossary locked.
7. QA the finished translation for missing terms, forbidden alternates, and term drift.

Glossary update format:

| Source | Translation | Status | Notes |
| --- | --- | --- | --- |
| Term | Chosen term | locked / researched / provisional | Short rationale or source of choice |

Do not create glossary churn for ordinary short texts. For long project files, update the adjacent glossary when new terms appear even if the user only asked for translation.

## Test Translation Glossary Scope

When the user asks for a test translation, sample translation, trial translation, or style tuning pass:

- Do not build a full source glossary unless the user explicitly asks for one.
- Scan enough of the source to select representative paragraphs and avoid obvious terminology mistakes.
- Extract and research only terms needed for the selected samples, plus source-level terms that clearly govern those samples.
- Present key choices in a compact `Terms tested` table when they affect style, doctrine, names, or future consistency.
- Mark uncertain choices as `provisional` so the user can tune them before full translation.
- Do not update a source-adjacent glossary file unless the user asks for persistent glossary updates.

## Research Rules

For any missing, uncertain, historically loaded, or proper-name term:

- Prefer source-adjacent/user glossaries first, then bundled references.
- Consult reliable references when available: specialist dictionaries, academic sources, library/catalog records, established Chinese editions, reputable encyclopedic sources, and common Traditional Chinese scholarly usage.
- Prefer broadly intelligible Traditional Chinese forms; avoid Simplified-only or Mainland-only variants unless quoting or explicitly requested.
- For transliterations, prefer established Traditional Chinese spellings when they exist. If multiple forms exist, choose the one best supported by Traditional Chinese scholarly or publishing usage and note meaningful alternatives.
- If no standard translation is established, choose a faithful transliteration or semantic rendering, mark it `provisional`, record the rationale briefly, and keep it consistent.

## Repeated Terms

- Use one translation for the same source concept throughout the task unless context demands a distinction.
- Track recurring terms mentally before finalizing long translations.
- For UI strings, keep action verbs consistent and concise.
- For technical documentation, prefer clear domain terms over decorative phrasing.
- For Western occult material, keep symbolic and technical terms consistent with the source-adjacent glossary and `western-occult-glossary.md`.
- For alchemical material, keep technical-symbolic terms consistent with `alchemical-glossary.md`; do not alternate between near-synonyms for style.

## Names and Titles

- Keep personal names in the form requested by the user.
- If no preference is given, preserve English names unless a well-established Chinese form exists.
- Translate roles, titles, and departments when they are descriptive; preserve them when they are official names.
- For ancient, biblical, classical, divine, angelic, and mythological names, research established Traditional Chinese forms before inventing a new rendering.
- For book and tract titles, preserve the source title in notes when a Chinese title is provisional or when multiple Chinese titles circulate.

## Optional Glossary Output

When the user asks for glossary notes, use a compact table:

| Source | Translation | Reason |
| --- | --- | --- |
| Term | Chosen term | Short rationale |
