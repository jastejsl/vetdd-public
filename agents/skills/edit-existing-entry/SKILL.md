# Edit existing entry

| | |
| --- | --- |
| **Name** | `edit-existing-entry` |
| **Description** | Edit existing VetDD student-summary entries (disease, syndrome, parasitology, pathology, or toxicology) while preserving style and recording all sources in the commit message. Use when correcting facts, filling gaps, auditing entries against a textbook or paper, or otherwise improving cards already under `student-summaries/`. |

## When to use

- User asks to fix, update, audit, or improve an entry that already exists.
- User supplies a source (book, paper, guideline) to reconcile against current cards.
- One file or many files — agents may include multiple related entry edits in a single commit/PR when they share one coherent purpose.

Do **not** use this skill to invent a new disease/syndrome file — use `create-new-entry` instead.

## Preconditions

Read and follow:

1. [agents/rules/contributing.md](../../rules/contributing.md)
2. [agents/rules/content-standards.md](../../rules/content-standards.md)
3. [agents/rules/commit-messages.md](../../rules/commit-messages.md)

Then:

1. Check [open PRs](https://github.com/jastejsl/vetdd-public/pulls) for overlap on the same entry/topic.
2. Locate each file under the correct `student-summaries/...` path (see [agents/README.md](../../README.md)).
3. Read the target file **and** 1–2 peer files in the same folder so tone and field set stay consistent.

## Workflow

```text
Progress:
- [ ] Open-PR overlap checked
- [ ] Correct path(s) + file(s) opened
- [ ] Peer style sampled
- [ ] Edits applied (no inline sources)
- [ ] Diff reviewed for voice/section integrity
- [ ] Commit title + markdown body with sources for every file prepared
- [ ] PR opened from fork/branch (when asked to submit)
```

### 1. Decide the edit type

| Intent | Action |
| --- | --- |
| Factual error | Replace the wrong phrase in place; keep surrounding structure |
| Missing important fact | Add a bullet or short clause under the existing section that owns it |
| Multi-entry audit vs one source | Apply the same discipline per file; one coherent commit/PR with a per-entry source map covering every file |

### 2. Edit the markdown

- Keep existing headings/labels (`**Clinical Signs:**`, `**Pathophysiology / Mechanism:**`, etc.).
- Keep density: short bullets, student-readable phrases.
- **Hard rule:** no citations, footnotes, or source links inside the card content.
- Do not delete unrelated correct content to “clean up” style.
- Do not expand into full textbook chapters.

### 3. Self-check before committing

- [ ] Each card still reads like neighbouring student summaries
- [ ] Section order/labels unchanged unless a peer convention clearly requires a missing field
- [ ] Zero inline references in every edited file
- [ ] Every claim added/changed can be pointed to a source in the commit body
- [ ] Multi-file work: every touched filename appears in the commit Scope and Per-entry sources lists

### 4. Commit

- **Title:** clear summary of the edit/audit (covers the whole batch if multi-file).
- **Body (markdown):** primary reference(s), full file list, per-entry source locations, brief method note.
- Follow the template in [commit-messages.md](../../rules/commit-messages.md).

Only create the git commit when the user asks you to commit.

### 5. Pull request

When submitting: branch on a fork → push → open PR into `jastejsl/vetdd-public` with a short summary mirroring the commit (list every entry if several were changed). Leave maintainer edits allowed.

## Path note

Public docs at [Edit existing entries](https://vetdd.org/docs/feedback-process/edit-existing-entries) may still use older folder names. Always use current `student-summaries/` paths from [agents/README.md](../../README.md).
