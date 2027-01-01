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

Start a new requirements document or system design from its
[requirements template](templates/01-requirements.md) or
[system design template](templates/02-system-design.md).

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

End with **Appendix A. Terminology**. Define each special term there once,
using the standard industry term where one exists. Link to it where the term
is introduced.

### Requirement status

Use one Status column for every FR, FC, NFR, and AC. Each entry has its
own status for the version being documented. Show it with the
colored labels below.

| &numsp;&numsp;Status&numsp;&numsp; | Meaning |
| --- | --- |
| ![Proposed][proposed] | Planned for this release and awaiting implementation. |
| ![Deferred][deferred] | Outside this release, available for later consideration. |
| ![Implemented][implemented] | The behavior is built or the acceptance test is ready to run. Verification is pending. |
| ![Verified][verified] | The acceptance test passed or all in-scope tests covering the requirement passed for this version. |
| ![Retired][retired] | Previously supported behavior or a test has been discontinued or replaced. |

A release is complete when every in-scope requirement and acceptance
criterion is **Verified**. Each in-scope FR, FC, and NFR needs at least
one in-scope AC with an observable outcome. Proposed and Implemented
entries block release. Deferred and Retired entries do not.

#### Table templates

Copy the relevant table into the PRD and replace the placeholders.
Group functional requirements and file constraints into one numbered
subsection per [category](#categories) and [group](#groups), with
constraints after the requirements they affect. Group non-functional
requirements by category, and acceptance criteria by category and group. Use
the same category and group numbers in every section.
Use the version number in the file constraint header.

```markdown
| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-x.x.x | Feature | What the owner can do | ![Proposed][proposed] |

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-x.x.x | Property | Limit or rule | ![Proposed][proposed] |

| ID | Quality | Release criteria | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| NFR-x.x.x | Quality | Observable outcome | ![Proposed][proposed] |

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-x.x.x | Starting state | Action | Expected result | FR-x.x.x | ![Proposed][proposed] |

[proposed]: ../assets/status/proposed.svg
[deferred]: ../assets/status/deferred.svg
[implemented]: ../assets/status/implemented.svg
[verified]: ../assets/status/verified.svg
[retired]: ../assets/status/retired.svg
```

Put the link definitions once at the end of the PRD. The spaces around
“Status” keep GitHub from shrinking the labels. In an HTML table, use
`<img src="../assets/status/proposed.svg" alt="Proposed">`.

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

Write each ID as `TYPE-category.group.number`, such as `FR-1.2.3`.

| Part | Meaning |
| --- | --- |
| Type | FR for functional requirements, FC for file constraints, NFR for non-functional requirements, AC for acceptance criteria |
| Category | The product area, with the same number for every type |
| Group | One function within the category |
| Number | Starts at 1 with no leading zeros, counted separately for each type and group |

For example, `FR-7.2.1` and `AC-7.2.1` both concern the session lock, but
they are not a pair. The Covers column shows what each AC verifies.

#### Categories

| Number | Category | Groups in V1 |
| --- | --- | --- |
| 1 | Access control | 1.1 Owner verification, 1.2 Direct links |
| 2 | File and folder management | 2.1 Folders and navigation, 2.2 Rename and move, 2.3 Deletion, 2.4 Locks and concurrency |
| 3 | File properties and naming | 3.1 Names, 3.2 Size, 3.3 File types |
| 4 | Upload | 4.1 Single upload, 4.2 Batch upload, 4.3 Resume and cleanup, 4.4 Cancel, 4.5 Concurrency, 4.6 Uploads during session lock |
| 5 | Preview | 5.1 Formats and fallback, 5.2 Size limits, 5.3 Thumbnails, 5.4 Additional details, 5.5 Changes while open, 5.6 Optimized previews |
| 6 | Download | 6.1 Original files, 6.2 Concurrency, 6.3 Downloads during session lock |
| 7 | Encryption | 7.1 Protecting items, 7.2 Session lock, 7.3 Master password, 7.4 Recovery key, 7.5 Protection conversion |
| 8 | User experience | 8.1 Folder view, 8.2 Sorting and grouping, 8.3 Live updates, 8.4 Responsive layout, 8.5 Browser support |
| 9 | File safety | 9.1 Content validation, 9.2 Execution prevention, 9.3 Preview isolation, 9.4 Download safety |
| 10 | Trash and recovery | 10.1 Trash bin |
| 11 | Backup and disaster recovery | 11.1 Drive backup and restore |
| 12 | Performance | 12.1 Responsiveness, 12.2 File transfers |

#### Groups

- Give each function its own group, even if it has only one requirement,
  so that it can grow independently.
- Add a new function as the next unused group in its category. For example,
  account registration could become 1.3 under Access control. Add a new
  category after the last one. Update the table above first.
- Never renumber existing groups or categories to make room.
- Do not create a group in the PRD until it has a requirement.

Search, sharing, version history, and storage management are possible future
categories. They carry no release commitment and have no numbers yet.

#### Assigning and verifying IDs

- Choose the group of the primary behavior for entries that span several groups. List every
  requirement a scenario verifies in its Covers column.
- Use the next unused number within the group.
- IDs may be renumbered only before implementation starts. After that, keep
  every ID, even if its requirement moves to another group.
- Assign question IDs (Q) sequentially. Leave gaps when questions are removed.
- Keep IDs stable when reordering entries and never reuse a retired ID.
- When a question is resolved, update the relevant requirements and
  acceptance criteria, then remove the question from Open Questions.

## Revision checklist

- [ ] Each change belongs in this document and adds useful information.
- [ ] Each ID matches the category and group of the subsection it is in.
- [ ] Terms, scope, statuses, and assumptions are consistent.
- [ ] The PRD stays technology-independent and distinguishes open decisions.
- [ ] In-scope requirements have testable outcomes and valid ID references.
- [ ] Links still work, and affected documents and metadata are up to date.

[proposed]: assets/status/proposed.svg
[deferred]: assets/status/deferred.svg
[implemented]: assets/status/implemented.svg
[verified]: assets/status/verified.svg
[retired]: assets/status/retired.svg
