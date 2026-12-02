# Content standards for student-summary entries

These rules apply whenever an agent edits or creates markdown under `student-summaries/`.

## Hard rules

1. **No references inside entry content.** Do not add inline citations, footnotes, “(Author, Year)”, bibliography blocks, “Related Academic Journals/Articles” fill-ins, or source links inside the page body. Sources belong only in the commit message (and optionally the PR description).
2. **Preserve existing style.** Match the tone, formatting, field labels, bullet density, and language already used in that file and its neighbours in the same folder. Do not rewrite a card into a textbook chapter or a different template style.
3. **Stay succinct.** Prefer short phrases and tight bullets students can scan. Expand only where the gap is clinically important and still fits the card’s density.
4. **Respect section structure.** Keep the entry’s existing headings/fields. Do not invent a new information architecture for an established card. Add a section only when peer entries in the same category already use it and the content clearly belongs there.
5. **Do not invent facts.** Only correct or add information supported by credible sources you can name in the commit message (textbooks, peer-reviewed literature, official guidelines). Prefer publicly verifiable sources when possible.

## Style cues (from existing entries)

Existing disease/parasitology cards typically use bold field labels and compact bullets, for example:

```markdown
**Common names:** Heartwater; waterhart (Afrik.)

**Affects:** Cattle; sheep; goats

**Primary Organ System:** Nervous system

**Clinical Signs:**

- High fever; respiratory distress
- Neurological signs — especially cattle
```

When editing:

- Keep bold `**Label:**` fields where the file already uses them.
- Do not introduce new bold `**Label:**` fields - use the ones already present only.
- Keep clinical signs / pathology / diagnosis as short bullets or short mechanism chains.
- Prefer veterinary phrasing already in the corpus (species lists, organ systems, “Pathophysiology / Mechanism”, etc.).
- Do not introduce academic essay prose, long paragraphs of differentials, or treatment protocols unless that section already exists and peers include similar detail.

## What “good” edits look like

| Do | Don't |
| --- | --- |
| Fix a factual error in place, same wording density | Paste a paragraph from a textbook |
| Add a missing vector, host, or key lesion as a bullet | Add `(Coetzer & Tustin, 2004, p. 520)` in the body |
| Mirror neighbouring cards’ field set | Reorder every heading to match a personal template |
| Paraphrase into student-summary voice | Leave quotation-heavy or citation-heavy text |

## New entries

New cards should follow the category template under the relevant `new-*` folder and the create-entry skill. Where a template still contains a sources/journals section, **leave sources out of the file** and record them in the commit message instead (hard rule above takes precedence over outdated template prompts).
