# Commit message rules

Commits are the provenance record for VetDD public content. Entry files must stay citation-free; the commit carries what was used and where.

## Title (subject line)

- One concise, imperative or descriptive line.
- State *what* was done at summary level.

Examples:

- `Audit VetDD entries against Infectious Diseases of Livestock (2nd ed. Vol 1).`
- `Fix transmission details for ehrlichia-ruminantium`
- `Create new disease salmonella-dublin`

## Body (required at all times)

Write the body as **Markdown** so GitHub renders it cleanly. Cover:

1. **What changed** — scope (which folders/files; correction vs gap-fill vs new entry).
2. **Primary reference(s)** — full bibliographic identity (authors/editors, year, title, edition/volume, publisher or journal; URL if public).
3. **Per-entry / per-section mapping** — which chapter, pages, or URL supported which file (or which section when one file used multiple places).
4. **Method note** (brief) — e.g. facts paraphrased into existing student-summary style; no inline citations added to files.

**Multi-file commits (typical for agents):** the body must list every touched entry under Scope and Per-entry sources. Do not summarise several files as “various entries” without naming each file and its supporting chapter/pages/URL.

If no external reference was used, say so in one line in the body.

## Markdown body template

```markdown
<summary of work in 2–4 sentences>

## Primary reference

- Author/Editor. (Year). *Title* (edition, volume). Place: Publisher.
  - Or: Article / guideline with stable URL

## Scope

- List of paths or entry filenames touched

## Per-entry sources

- `entry-slug.md` — Ch X Title, pp. A–B (notes if useful)
- `other-entry.md` — URL or chapter/pages

## Notes

- Optional: trust/reliability note, acknowledgements, reminder that file blame shows per-line history
```

## Example (information style to follow)

The following mirrors the substance of commit [`d8b6913`](https://github.com/jastejsl/vetdd-public/commit/d8b69131996a2459e104047d7133ffb4dab05c12), reformatted as markdown (the original body carried the right information but was not markdown-structured):

```markdown
Audit of student-summary disease and parasitology entries against
*Infectious Diseases of Livestock*, 2nd Edition, Volume 1 (Coetzer & Tustin),
limited to chapters whose body text is present in that volume. Factual errors
were corrected and important gaps filled while preserving the existing short
student-summary style.

## Primary reference

- Coetzer, J.A.W. & Tustin, R.C. (Eds.). (2004). *Infectious Diseases of Livestock*
  (2nd ed., Vol. 1). Cape Town: Oxford University Press Southern Africa.
- Page citations refer to printed pagination in Volume 1.

## Scope

- Disease files under `student-summaries/diseases/disease-files/`
- Parasitology entries under `student-summaries/parasitology/existing files/`

## Per-entry sources

- `brown-ear-tick.md` — Ch 1 Vectors: Ticks, pp. 3–42; cross-checked Ch 29 East Coast fever, pp. 448–467
- `ehrlichia-ruminantium.md` — Ch 40 Heartwater, pp. 507–535
- …

## Notes

- Information was observed in the source and paraphrased to match existing card style.
- No inline references were added to entry bodies.
```

## PR description

Keep the PR message aligned with the commit: what changed, which entries, and that sources are listed in the commit body. Maintainers use this to review quickly.
