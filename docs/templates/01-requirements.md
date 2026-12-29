# [Project] [Version] — Product Requirements Document

| Field | Value |
| --- | --- |
| Status | In Progress |
| Revision | 0.1 |
| Owner | [Name] |
| Last updated | [YYYY-MM-DD] |

> **How to use this template**
>
> - Copy this file, replace the text in [brackets], and delete the quoted notes.
> - Keep the eight top-level sections and the appendix. Only the categories
>   and groups in sections 5 to 7 change from project to project.
> - Describe what users can do and observe. Put technologies, providers, and
>   implementation choices in the system design.
> - State each rule once and link to it elsewhere.
> - Replace vague words such as “fast” with a limit and the conditions for
>   measuring it.
>
> **IDs** use the form `TYPE-category.group.number`, such as `FR-1.2.3`.
>
> | Part | Meaning |
> | --- | --- |
> | Type | **FR** functional requirement, **FC** functional constraint, **NFR** non-functional requirement, **AC** acceptance criterion |
> | Category | A product area, with the same number in sections 5, 6, and 7 |
> | Group | One independent function, even if it has only one requirement today |
> | Number | Starts at 1 with no leading zeros, counted separately for each type and group |
>
> Add new categories, groups, and numbers after the last one. Once
> implementation starts, never renumber or reuse an ID.
>
> **Statuses**
>
> | Status | Meaning |
> | --- | --- |
> | Proposed | Planned for this release |
> | Deferred | Outside this release, kept for later consideration |
> | Implemented | Built, or the test is ready to run, but not yet verified |
> | Verified | The acceptance tests passed |
> | Retired | Discontinued or replaced |
>
> The release is complete when every entry that is not Deferred or Retired
> is Verified.

## 1. Overview

> Two short paragraphs that someone new to the project can understand.

[What the product is, who it is for, and what it lets them do.]

[What this version delivers, and the long-term direction.]

## 2. Problem Statement

> Describe the need in the user’s words. Leave out the solution.

[I want to … so that … Today, …]

## 3. Goals and Non-Goals

**[Version] goals**

- [Outcome the user can achieve]

**Out of scope for [Version]**

> Name what a reader might reasonably expect but will not get.

- [Excluded capability]

## 4. Target Users and Use Cases

[Who the users are, how they reach the product, which devices they use, and
what they are responsible for.]

> Write each use case as a short real situation. Include at least one where
> something goes wrong.

- **[Goal].** [Situation, what the user does, and the result.]
- **[Recovery].** [What goes wrong, and how the user recovers.]

## 5. Functional Requirements

**Proposed** entries are planned for [Version]. **Deferred** entries are
outside it.

> Use one subsection per category and one per group. List requirements first,
> then constraints. For each function, consider:
>
> - What happens when it succeeds, fails, or is canceled?
> - What happens after a lost connection, a refresh, or a closed page?
> - What if two people or devices act at the same time?
> - Who is allowed to do it, and what do others see?
> - What exact message appears? Show on-screen messages in **bold**.
> - Which limits apply, and are they configurable?

### 5.1 [Category]

#### 5.1.1 [Group]

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-1.1.1 | [Feature] | [What the user can do and what they observe. On failure, show **“[Message].”**] | Proposed |
| FR-1.1.2 | [Feature] | [Useful idea for a later version.] | Deferred |

**Constraints**

| ID | Constraint | Rule | Status |
| --- | --- | --- | --- |
| FC-1.1.1 | [Property] | [Limit, its default, and whether it is configurable] | Proposed |

> Add a diagram only when a function has several states or branches. Use a
> table for side-by-side outcomes. Keep diagrams collapsible, as below.

<details>
<summary><strong>[Function] diagram:</strong> [what it shows]</summary>

```mermaid
stateDiagram-v2
    [*] --> Active: User starts
    Active --> Interrupted: Connection drops
    Interrupted --> Active: Resumes in time
    Active --> Completed: Work finishes
    Interrupted --> Ended: Time runs out
    Completed --> [*]
    Ended --> [*]
```

This is a summary. The requirements above have the full rules.

</details>

## 6. Non-Functional Requirements

> Use the category numbers from section 5 and omit categories with no
> entries. Give a quality that spans the whole product, such as performance,
> its own category. Consider performance, reliability, data integrity,
> security, privacy, accessibility, and compatibility.

### 6.1 [Category]

| ID | Quality | Release criteria | Status |
| --- | --- | --- | --- |
| NFR-1.1.1 | [Quality] | [Observable outcome, with a limit and test conditions. For example: “95% of searches show results within 1 second on a 100 Mbps connection with 10,000 records.”] | Proposed |

### Operating constraints

> List limits on running the product, such as budget, region, or support hours.

- [Constraint]

## 7. Success Metrics and Acceptance Criteria

[What must be true before users rely on this release, such as all in-scope
scenarios passing and no data lost.]

> Every in-scope FR, FC, and NFR needs at least one acceptance criterion.
> Test failures and limits as well as the normal case. An AC and an FR with
> the same number are not a pair. The Covers column links them.

### 7.1 [Category]

#### 7.1.1 [Group]

| ID | Given | When | Then | Covers | Status |
| --- | --- | --- | --- | --- | --- |
| AC-1.1.1 | [Starting state] | [Action] | [Result that can be observed] | FR-1.1.1, NFR-1.1.1 | Proposed |
| AC-1.1.2 | [Input at the limit, and just over it] | [Action] | [The first succeeds. The second is rejected with the FR-1.1.1 message.] | FR-1.1.1, FC-1.1.1 | Proposed |

## 8. Open Questions

> Number questions in order and never reuse a number. When one is answered,
> update the requirements and acceptance criteria, then remove it. Write
> “None” when the list is empty.

| ID | Question | Options | Affects |
| --- | --- | --- | --- |
| Q-1 | [Decision still to make] | [Choices, with a recommendation] | [Requirement IDs] |

## Appendix A. Terminology

> Define each special term once. Use the standard industry term where one
> exists, and avoid one word with two meanings. Group the terms by topic if
> the list grows long.

| Term | Meaning | Rules |
| --- | --- | --- |
| **[Term]** | [Short definition] | [Requirement IDs] |
