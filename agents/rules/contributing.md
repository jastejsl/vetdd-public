# Contributing rules for agents

Adapted from [Rules for contributors](https://vetdd.org/docs/feedback-process/start-here/rules-for-contributers) and the feedback-process docs. Agents edit a **fork**, then open a **pull request** into `jastejsl/vetdd-public` so maintainers can review and merge.

## Hard workflow rules

| Rule                  | Detail                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Work on a fork        | Never push directly to `main` on the upstream public repo. Clone/fork, branch, commit, open a PR.                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Review open PRs first | Before changing an entry, check [open pull requests](https://github.com/jastejsl/vetdd-public/pulls). Do not duplicate work that is already pending review for the same disease, parasite, syndrome, or related file.                                                                                                                                                                                                                                                                                                         |
| PR scope              | **Human PRs:** keeping one clear intent (one entry, or one tightly related change) is prerferred; advanced users can follow Agent PR process. **Agent PRs:** multiple files in a single PR are allowed when the edits share one coherent purpose (e.g. one source audit across several cards). The commit title must summarise that purpose, and the commit body must account for **every** changed file (per-entry source map). See [commit-messages.md](commit-messages.md). Unrelated topics still belong in separate PRs. |
| Be specific           | Prefer concrete corrections and additions over vague commentary. When describing a change in the PR, say what moved from what to what.                                                                                                                                                                                                                                                                                                                                                                                        |
| Traceability          | The commit title + commit body (and PR description) are the audit trail. Sources belong there — not in entry bodies. See [commit-messages.md](commit-messages.md).                                                                                                                                                                                                                                                                                                                                                            |

## How agents edit content

Edit the student-summary markdown itself — correct errors, fill important gaps, keep the existing voice. Put every external reference in the **commit message** (markdown). Do not add parenthetical citations, footnotes, or source links inside card content.

## Repository paths (current)

Public docs may still say “diseases folder” in older wording. The live layout is under `student-summaries/`:

- Edit existing disease cards in `student-summaries/diseases/disease-files/`
- Edit existing syndrome cards in `student-summaries/syndromes/syndrome-files/`
- Edit existing parasitology cards in `student-summaries/parasitology/existing files/`
- New disease/syndrome work starts from templates under the matching `new-*` folders (see [README](../README.md))

Filename convention for entries: lowercase kebab-case with a `.md` extension (e.g. `ehrlichia-ruminantium.md`).

## Before opening a PR

1. Confirm no overlapping open PR for the same entry/topic.
2. Confirm paths are under `student-summaries/` and files are named correctly.
3. Confirm [content-standards.md](content-standards.md) and [commit-messages.md](commit-messages.md) are satisfied.
4. Write a short PR summary of what changed and why (sections touched, entries touched). For multi-file agent PRs, list every entry included.
