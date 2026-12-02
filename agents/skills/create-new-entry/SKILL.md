# Create new entry

| | |
| --- | --- |
| **Name** | `create-new-entry` |
| **Description** | Create a new VetDD student-summary entry from the category template and submit it via fork/PR. Use when a disease, syndrome, parasite, or other card is missing from `student-summaries/` and should be added. |

## When to use

- The topic is **not** already present under the relevant `student-summaries/` existing-files folder.
- User asks to add a new disease, syndrome, or other card type supported by this repo.

If the file already exists, switch to `edit-existing-entry`.

## Preconditions

Read and follow:

1. [agents/rules/contributing.md](../../rules/contributing.md)
2. [agents/rules/content-standards.md](../../rules/content-standards.md)
3. [agents/rules/commit-messages.md](../../rules/commit-messages.md)

Human overview (may be sparse / slightly outdated on paths): [Create a new entry](https://vetdd.org/docs/feedback-process/create-a-new-entry). Prefer the live paths below.

Also:

1. Search the repo for an existing slug/name (and common synonyms) so you do not duplicate.
2. Check [open PRs](https://github.com/jastejsl/vetdd-public/pulls) for an in-flight new entry on the same topic.

## Paths and templates

| Category | Place the new file | Copy structure from |
| --- | --- | --- |
| Disease | `student-summaries/diseases/new-diseases/<slug>.md` | `student-summaries/diseases/new-diseases/disease-template.md` + peers in `disease-files/` for voice |
| Syndrome | `student-summaries/syndromes/new-syndromes/<slug>.md` | `new-syndromes/` templates (still thin) + peers in `syndrome-files/` |
| Parasitology | `student-summaries/parasitology/new files/<slug>.md` | Peer files in `existing files/` (template is a placeholder) |
| Pathology / toxicology | Matching `new files/` folder | Peer files in the category’s `existing files/` |

Maintainers move accepted new entries into the live `disease-files` / `syndrome-files` / `existing files` folders. Do not drop a brand-new card straight into those live folders unless a maintainer asks you to.

**Filename:** lowercase kebab-case + `.md` (e.g. `salmonella-dublin.md`).

Public docs mention renaming via `user-created/` when using GitHub’s “create file from placeholder” UI. Agents working in a local clone should create the correctly named file in the appropriate `new-*` / `new files` folder directly.

## Workflow

```text
Progress:
- [ ] Confirmed entry does not already exist
- [ ] Open-PR overlap checked
- [ ] Correct category + template/peers chosen
- [ ] File created with complete, student-summary-level content
- [ ] No inline sources in the file
- [ ] Commit title + markdown body with sources prepared
- [ ] PR opened from fork/branch (when asked to submit)
```

### 1. Build from template + peers

1. Copy the category template (or the closest peer card if the template is a placeholder).
2. Fill every section with content at least as useful as typical existing entries.
3. Match **peer** formatting for that category (bold labels vs `###` headings — diseases in `disease-files/` often use bold labels even when the new-disease template uses `###`).
4. Clinical signs: prefer short phrases, not essays.
5. **Hard rule:** do not put references, journal lists, or source links in the entry body. If the template includes “Related Academic Journals/Articles”, omit filling it (or omit the section) and put sources in the commit message instead.

### 2. Quality bar

- Enough detail to be worth adding (compare against 2–3 solid existing cards).
- Species, systems, signs, pathology/mechanism, and diagnosis covered when applicable.
- Credible sources ready to list in the commit body.

### 3. Commit

- **Title format (from public docs):** `Create new [disease/syndrome] [name]`  
  Examples: `Create new disease Salmonella Dublin`, `Create new syndrome fading-puppy-syndrome`
- **Body:** use markdown and list primary references plus any chapter/page/URL mapping. If several new entries are created in one agent PR, name each file and its sources (same multi-file standard as edits).

Only create the git commit when the user asks you to commit.

### 4. Pull request

Fork/branch → push → PR into `jastejsl/vetdd-public`. Title/body should state the new entry name(s), category, and that sources are in the commit. Maintainers may tweak content before it syncs into the app.

## Note on evolving docs

Create-entry documentation and some templates are intentionally thin. Until they are updated, **peer files under `student-summaries/` are the authority for tone and structure**; this skill plus [content-standards.md](../../rules/content-standards.md) govern agent behaviour.
