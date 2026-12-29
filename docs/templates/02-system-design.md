# [Project] [Version] — System Design

| Field | Value |
| --- | --- |
| Status | Draft |
| Revision | 0.1 |
| Owner | [Name] |
| Last updated | [YYYY-MM-DD] |

> **How to use this template**
>
> - Copy this file, replace the text in [brackets], and delete the quoted notes.
> - Keep the six top-level sections. Only the topics in section 3 change
>   from project to project.
> - Link to requirements instead of repeating them. Keep endpoint details in
>   the API design and table details in the data model.
> - Mark each decision and topic with one status:
>   **Proposed** (awaiting review), **Decided** (agreed), or
>   **Verified** (proven by a test or prototype).

## 1. Overview

> Explain the system to someone new to the project. Keep it to one page.

[What the system does, who uses it, and how they reach it, in two or three sentences.]

### 1.1 Design drivers

> List only the requirements and limits that shaped the design, usually
> three to seven.

| Driver | Effect on the design | Source |
| --- | --- | --- |
| [Requirement or limit] | [What it forces or rules out] | [Requirement ID] |

### 1.2 Architecture

```mermaid
flowchart TD
    user["User's browser"] -->|HTTPS| app["Application"]
    app --> db[("Database")]
    app --> files[("File storage")]
```

| Component | Technology | Responsibility |
| --- | --- | --- |
| [Component] | [Technology] | [What it does] |

## 2. Key Decisions

> Record choices that would be costly to reverse or that a reviewer would
> question. Leave out routine choices.

| Decision | Reason | Alternatives rejected | Status |
| --- | --- | --- | --- |
| [Choice] | [Why it fits the design drivers] | [Option, and why not] | Proposed |

## 3. Detailed Design

> Use one subsection per major topic, such as 3.1 Payments. Split a large
> topic into parts, such as 3.1.1 Refunds, and use the layout below for each
> part. Leave out any heading that has nothing useful to say.

### 3.1 [Topic]

**Status:** Proposed<br>
**Covers:** [Requirement IDs]

[The approach in one or two sentences.]

> Add a Mermaid diagram if the flow has several steps, states, or components.

**How it works**

1. [Main step]
2. [Main step]

**When things fail**

> Consider lost connections, restarts, repeated requests, simultaneous
> changes, and unavailable dependencies.

| Failure | What the system does |
| --- | --- |
| [What goes wrong] | [How it responds and recovers] |

**Trade-offs**

- [What this approach gives up, and why that is acceptable]

## 4. Infrastructure and Operations

### 4.1 Environments

| Environment | Where it runs | Data |
| --- | --- | --- |
| [Environment] | [Location] | [Type of data] |

### 4.2 Network and access

[Who and what can reach each component, and how secrets are stored.]

### 4.3 Deployment

[How a change is tested, released, and rolled back, including database changes.]

### 4.4 Monitoring

[Logs, health checks, and alerts, and what must stay out of logs.]

### 4.5 Backup and recovery

[What is backed up, how long it is kept, and how restores are tested.]

### 4.6 Cost

> State the region, usage assumptions, and date of the estimate.

| Item | Monthly estimate |
| --- | ---: |
| [Item] | [Amount] |
| **Total** | **[Amount]** |

## 5. Risks and Prototypes

> List what could prove the design wrong. Test the risks that could change
> the requirements first.

| Risk | How to test it | If it fails | Status |
| --- | --- | --- | --- |
| [Assumption that may be wrong] | [Prototype or measurement] | [Fallback] | Not started |

## 6. Open Questions

> Move each answer into Key Decisions or the relevant topic, then remove the
> question. Write “None” when the list is empty.

| Question | Needed before |
| --- | --- |
| [Decision still to make] | [Work that depends on it] |
