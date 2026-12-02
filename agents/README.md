# Agents

Tool-agnostic guidance for any agent working in the VetDD public repository.

Human contributor docs live at [vetdd.org/docs](https://vetdd.org/docs). This folder adapts those expectations for agents that edit or create student-summary entries via a fork and pull request.

## Layout

```text
agents/
├── README.md
├── rules/          # Standing constraints — read before changing content
└── skills/         # Task workflows — follow when creating or editing entries
```

## Start here

1. Read [rules/contributing.md](rules/contributing.md) — fork/PR workflow, open-PR checks, current paths.
2. Read [rules/content-standards.md](rules/content-standards.md) — style, tone, sections, no inline references.
3. Read [rules/commit-messages.md](rules/commit-messages.md) — title + markdown body with sources.

Then use the matching skill:

| Task | Skill |
| --- | --- |
| Correct or improve an existing entry | [skills/edit-existing-entry](skills/edit-existing-entry/SKILL.md) |
| Add a disease/syndrome/other entry that does not exist yet | [skills/create-new-entry](skills/create-new-entry/SKILL.md) |

## Content root

All student-facing summaries live under `student-summaries/`. Do not use legacy top-level `diseases/`, `syndromes/`, etc. paths.

| Category | Existing entries | New entries / templates |
| --- | --- | --- |
| Diseases | `student-summaries/diseases/disease-files/` | `student-summaries/diseases/new-diseases/` |
| Syndromes | `student-summaries/syndromes/syndrome-files/` | `student-summaries/syndromes/new-syndromes/` |
| Parasitology | `student-summaries/parasitology/existing files/` | `student-summaries/parasitology/new files/` |
| Pathology (gen) | `student-summaries/pathology/gen-path/existing files/` | `student-summaries/pathology/gen-path/new files/` |
| Pathology (organ) | `student-summaries/pathology/organ-path/existing files/` | `student-summaries/pathology/organ-path/new files/` |
| Toxicology | `student-summaries/toxicology/existing files/` | `student-summaries/toxicology/new files/` |

Merges that touch existing-entry paths under `student-summaries/` can trigger sync into the private VetDD app.
