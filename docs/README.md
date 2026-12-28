# Cloud Drive documentation guidelines

Use these guidelines when creating or revising any version of the product
documentation. The links below point to V1.

## Where information belongs

| Document | What it defines |
| --- | --- |
| [Product requirements](v1/01-requirements.md) | User needs, scope, expected behavior, constraints, and measures of success |
| [System design](v1/02-system-design.md) | Architecture, technology choices, trade-offs, and how components work together |
| [API design](v1/03-api-design.md) | Operations, requests, responses, and errors |
| [Data model](v1/04-data-model.md) | Entities, fields, relationships, and data constraints |
| [Implementation plan](v1/05-implementation-plan.md) | Milestones, dependencies, delivery order, and verification tasks |

## Shared writing principles

- **Be concise.** Lead with the decision or behavior. Remove repetition and
  background that does not help the reader act or decide.
- **Define each fact once.** Keep it in the document that owns it. Elsewhere,
  link to that document and cite the relevant ID. For example, define an
  upload limit in the PRD and describe how the API handles a violation in
  the API design.
- **Use precise language.** Use one term for each concept. Include units and
  conditions for measurable limits. Replace vague claims such as “fast”
  with an agreed target or an open question.
- **Distinguish decisions from proposals.** Label assumptions and proposed
  behavior. Record unresolved product decisions in the PRD's Open Questions.
  Keep future ideas separate from current release commitments.

## Document lifecycle

Each document has its own status. Changing it leaves individual requirement
and acceptance criterion statuses unchanged.

| Status | Meaning |
| --- | --- |
| Draft | The initial scope and decisions are under discussion. |
| In Progress | The document guides active work and can evolve during design and implementation. |
| Released | The version has been delivered and verified. Preserve the document as released. |
| Archived | A later version has superseded this document. |

While the PRD is In Progress, record new product questions in Open Questions.
Discuss them before changing scope. Update affected requirements and
acceptance criteria together when a decision is made. Defer nonessential
features to future versions.

## Product requirements

Keep the PRD technology-independent. Describe what the owner can do, why
it matters, and what outcome they can observe. Put provider names, services,
frameworks, and implementation choices in the system design.

For example, “The owner can upload a file into the selected folder” belongs
in the PRD. The choice to use presigned upload URLs belongs in system design.

Use the following eight sections in order.

1. **Overview** summarizes the product and its long-term direction.
2. **Problem Statement** explains the user need.
3. **Goals and Non-Goals** sets the release boundary.
4. **Target Users and Use Cases** identifies the users and their workflows.
5. **Functional Requirements** defines capabilities and visible interactions.
6. **Non-Functional Requirements** defines quality expectations and operating constraints.
7. **Success Metrics and Acceptance Criteria** explains how to verify the release.
8. **Open Questions** tracks decisions that still need an answer.

### Requirement status

Use one Status column for every FR, FC, NFR, and AC. Each entry has its
own status for the version being documented. Include the colored
marker with the status name.

| Status | Meaning |
| --- | --- |
| 🔵 Proposed | Planned for this release and awaiting implementation. |
| ⚪ Deferred | Outside this release, available for later consideration. |
| 🟡 Implemented | The behavior is built or the acceptance test is ready to run. Verification is pending. |
| 🟢 Verified | The acceptance test passed or all in-scope tests covering the requirement passed for this version. |
| 🔴 Retired | Previously supported behavior or a test has been discontinued or replaced. |

A release is complete when every in-scope requirement and acceptance
criterion is **Verified**. Each in-scope FR, FC, and NFR needs at least
one in-scope AC with an observable outcome. Proposed and Implemented
entries block release. Deferred and Retired entries do not.

#### Table templates

Copy the relevant table into the PRD and replace the placeholders.
Group functional requirements and file constraints into one numbered
subsection per [shared category](#shared-categories), with constraints after
the requirements they affect. The heading replaces a Category column. In NFR
and AC tables, choose the category matching the ID block for each row,
including acceptance criteria that cover multiple categories.
Use the version number in the file constraint header.

```markdown
| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-xxx | Feature | What the owner can do | 🔵 Proposed |

| ID | Constraint | V1 rule | Status |
| --- | --- | --- | --- |
| FC-xxx | Property | Limit or rule | 🔵 Proposed |

| ID | Category | Quality | Release criteria | Status |
| --- | --- | --- | --- | --- |
| NFR-xxx | Category | Quality | Observable outcome | 🔵 Proposed |

| ID | Category | Given | When | Then | Covers | Status |
| --- | --- | --- | --- | --- | --- | --- |
| AC-xxx | Category | Starting state | Action | Expected result | FR-xxx | 🔵 Proposed |
```

#### Planning the next version

- Preserve the released PRD. Carry unchanged requirements and tests into
  the new version with their IDs. Reverify them before release.
- Review Deferred entries. Move selected ones to Proposed and add new ideas
  as Proposed or Deferred. Keep unresolved decisions in Open Questions.
- Keep the same ID for wording changes that preserve behavior. When behavior
  changes, mark the old entry Retired in the new PRD, cite its replacement,
  and give the replacement a new ID and Proposed status.
- Review affected acceptance criteria and their Covers references. Retire
  obsolete scenarios and assign new IDs to replacement scenarios.

### Identifiers and verification

For every ID series, reserve numbers 000–099 and all numbers ending in
`00`. Start at `101`. In a sequential series, skip from `199` to `201`.

#### Shared categories

Use the same category blocks for functional requirements (FR), file
constraints (FC), non-functional requirements (NFR), and acceptance
criteria (AC). Each series numbers its entries independently.

| Block | Category | Scope |
| --- | --- | --- |
| 101–199 | Upload | Progress, interruption, resume, cancellation, cleanup |
| 201–299 | Download | Retrieval, original formats, content integrity |
| 301–399 | Preview | Supported formats, preview behavior, thumbnails |
| 401–499 | File and folder management | Navigation, creation, rename, move, deletion, editable metadata |
| 501–599 | Access control | Owner verification, permissions, direct links |
| 601–699 | Encryption | Protection, locking, unlocking, key recovery |
| 701–799 | File properties and naming | Size, file types, names, Unicode, duplicate detection |
| 801–899 | File safety | Content validation, execution prevention, preview isolation |
| 901–999 | User experience | Responsive layout, accessibility, usability |

#### Potential future categories

These proposed blocks carry no release commitments.

| Block | Category | Scope |
| --- | --- | --- |
| 1001–1099 | Search | Queries, filters, results |
| 1101–1199 | Sharing | Shared links, invitations, revocation |
| 1201–1299 | User management | Registration, accounts, user administration |
| 1301–1399 | Version history | Prior versions and rollback |
| 1401–1499 | Trash and recovery | Deleted items, retention, restoration |
| 1501–1599 | Storage management | Usage, quotas, capacity alerts |
| 1601–1699 | Backup and disaster recovery | Automated library backups, restoration, recovery testing |

#### Assigning and verifying IDs

- Choose the primary behavior for cross-category entries. List every
  requirement a scenario verifies in its Covers column.
- Use the next unused ID within the block. Leave unused blocks empty.
  Record new categories here before assigning IDs.
- Assign question IDs (Q) sequentially. Leave gaps when questions are removed.
- Keep IDs stable when reordering entries and never reuse a retired ID.
- When a question is resolved, update the relevant requirements and
  acceptance criteria, then remove the question from Open Questions.

## Revision checklist

- [ ] Each change belongs in this document and adds useful information.
- [ ] Each FR and FC is in the subsection for its category. Each NFR and AC
  category matches its ID block.
- [ ] Terms, scope, statuses, and assumptions are consistent.
- [ ] The PRD stays technology-independent and distinguishes open decisions.
- [ ] In-scope requirements have testable outcomes and valid ID references.
- [ ] Links still work, and affected documents and metadata are up to date.
