# Glossary and Terminology Handling

## Precedence

Follow terminology in this order:

1. Explicit user-provided glossary or instructions.
2. Existing project glossary, translation memory, or prior translated segments supplied in the prompt.
3. Domain-specific reference files bundled with this skill, including `alchemical-glossary.md`.
4. Official product, company, API, legal, or domain terminology.
5. Stable common Traditional Chinese usage.
6. A clear region-neutral translation chosen for this task.

If two instructions conflict and the choice materially affects quality, ask one concise clarification question. If the conflict is minor, choose the option that best preserves source meaning and note the choice only if the user asked for notes.

## Protected Text

Do not translate or alter these unless explicitly instructed:

- Code identifiers, function names, class names, variables, constants, file paths, CLI commands, package names, branch names, environment variables.
- URLs, email addresses, issue IDs, ticket IDs, commit hashes, API endpoints.
- Markdown syntax, HTML/XML tags, JSX props, placeholders, ICU variables, printf tokens, template variables, and escaped characters.
- Brand names, product names, trademarks, and proper nouns without established translations.

## Repeated Terms

- Use one translation for the same source concept throughout the task unless context demands a distinction.
- Track recurring terms mentally before finalizing long translations.
- For UI strings, keep action verbs consistent and concise.
- For technical documentation, prefer clear domain terms over decorative phrasing.
- For alchemical material, keep technical-symbolic terms consistent with `alchemical-glossary.md`; do not alternate between near-synonyms for style.

## Long Alchemical Texts

Before translating a long alchemical, Hermetic, occult, or esoteric source:

1. Extract recurring capitalized terms, substances, operations, symbolic figures, author names, and stage names from the full source.
2. Compare the extracted terms against any existing source-adjacent glossary named like `<source>.glossary.md`.
3. Add terms that are new, unresolved, unusually spelled, or likely to drift in translation. Include proper names, historical substances, variant spellings, allegorical figures, operations, and stage names.
4. Resolve the glossary before translating; user choices override bundled defaults.
5. For any missing or uncertain term, research the best standard Traditional Chinese rendering before locking it:
   - Prefer source-adjacent/user glossaries first, then bundled references.
   - For historical alchemical, Hermetic, religious, classical, or proper-name terms not covered locally, consult reliable references when available: specialist dictionaries, academic sources, library/catalog records, established Chinese editions, or reputable encyclopedic sources.
   - Prefer broadly intelligible Traditional Chinese forms; avoid Mainland-only simplified variants unless quoting or explicitly requested.
   - If no standard translation is established, choose a faithful transliteration or semantic rendering, record the rationale briefly in the glossary, and keep it consistent.
6. Translate with the glossary locked.
7. QA the finished translation for forbidden alternates, missing newly found terms, and term drift.

Glossary update format:

| Source | Translation | Status | Notes |
| --- | --- | --- | --- |
| Term | Chosen term | locked / researched / provisional | Short rationale or source of choice |

Do not create glossary churn for ordinary short texts. For long esoteric works, update the adjacent glossary when new terms appear even if the user only asked for translation.

## Names and Titles

- Keep personal names in the form requested by the user.
- If no preference is given, preserve English names unless a well-established Chinese form exists.
- Translate roles, titles, and departments when they are descriptive; preserve them when they are official names.

## Optional Glossary Output

When the user asks for glossary notes, use a compact table:

| Source | Translation | Reason |
| --- | --- | --- |
| Term | Chosen term | Short rationale |
