---
name: sdf-design
license: MIT
description: >-
  Co-write a design document with the user: agree on what changes against the as-is system, the module
  boundaries, the data shape, and how each acceptance example is satisfied, before any code is written.
  Use after a requirements document is agreed, or when the user says "let's design this".
---

# Design

Agree on **where the current system changes and how**, so that implementation has no surprises. Requirements said what and why; design says how.

The design is reviewed by the AI first. The user reviews it only when it touches an external contract, the database schema, or a trust boundary, or leaves an open question (see "Who reviews"). Do not start implementation until the review it needs is done.

## Flow

1. **Read the input.** Read `requirements.md` (see Output for where) and the as-is code it touches. If there is no requirements document, or its status is not `agreed`, say so and ask whether to write or finish it first.
2. **Find the project's design rules.** See below. Do this before proposing anything.
3. **Show the diff from the as-is first.** Draw the module dependency graph before and after (mermaid, grouped and colored as in "Dependency graph before and after" below), and list what is added, changed, and removed. Use the same module and file names in the graph and the list, so the two can be compared at a glance. This is the first thing a reviewer reads; details come later.
4. **Decide the real forks.** Data model, public interface, module boundaries, UI component split. For each fork choose the recommended option and record it under Decisions with the reason and the alternatives rejected. Do not ask the user here: they see these decisions only if the review escalates (see "Who reviews"). Skip what the project's rules already settle. If a fork cannot be decided from the requirements, the code, or the rules, leave it as an open question.
5. **Trace the acceptance examples.** Map every acceptance example and every quality from the requirements (including what must **not** happen) to the module that satisfies it and the test or check that proves it. An example with no home means the design has a gap.
6. **Cut the implementation into slices.** Each slice is small enough to build and verify on its own. Note ordering constraints, such as which deploy must go before a destructive migration.
7. **Review.** Review the draft in a fresh context (see "Who reviews") and fix what it finds. If a human review is needed, hand the user only the decisions and the reason for the escalation, and fix the draft from their feedback.
8. **Save.** Record each decision with its reason and the review that was done, then save (see Output).

## Find the project's design rules

Projects differ in how they want things built. Do not assume; look.

- **Where:** the project's `CLAUDE.md`, its rules directory (such as `.claude/rules/`), and the list of available skills.
- **What for:** file and layer placement, how public interfaces and errors are shaped, where input is validated, test policy, database and migration handling, UI structure.
- **How:** from skill descriptions, pick only the ones relevant to this design and read those. Do not read everything.
- **If nothing applies:** follow the conventions of the existing code. If they do not decide the question, ask the user.
- **If a project rule conflicts with this skill's flow, the project wins.**

List what you applied in the document, and the areas where no rule was found.

## Who reviews

By default the AI reviews the design alone. Review it in a subagent with a fresh context, so it does not share the draft's assumptions. Pass the reviewer only the requirements, the draft design, the items below, and the output format; do not pass your intent or the conversation. The reviewer reads the code but does not edit. If subagents are unavailable, review it yourself and say so in the Review section. Write the result as a table, one row per item, with a verdict and the reason for it. A verdict without a reason does not count.

| Item | Verdict | Reason |
| --- | --- | --- |
| Every acceptance example and quality from the requirements is traced, and nothing in the design lacks a requirement | OK / Fixed / Open | What was checked, or what was found and how it was fixed |
| The graphs, the lists, the sequence diagrams, the ER diagram, and the interface definitions agree on names and shapes, and with the concepts in the requirements' domain model | OK / Fixed / Open | same |
| The diff from the as-is matches the actual code | OK / Fixed / Open | same |
| Failure paths and the common errors from the requirements are covered | OK / Fixed / Open | same |
| The project's design rules found in step 2 are followed; a deviation is recorded as a decision with its reason | OK / Fixed / Open | same |

Fix what it finds before going on. Anything still `Open` is also listed in Open questions.

Then decide whether the user must review, with the same kind of table. Ask the user, and wait for their approval, when any row says **Yes**.

| Condition | Applies | Reason |
| --- | --- | --- |
| Adds or changes a public interface or a contract with an external system | Yes / No | Which interface or system, or why none is touched |
| Changes the database schema (changing an existing table or column; only adding new ones does not count) | Yes / No | which tables or columns, or why none is changed |
| Touches a trust boundary: authentication, authorization, billing, the handling of secrets and personal data, or a security policy it widens (permissions, capabilities, sandbox, CSP, allowlists) | Yes / No | which boundary or policy, or why none is touched |
| Still has an open question the review could not settle | Yes / No | which question, or that none is left |

When the user must review, show them the decisions and these two tables rather than the whole document. If every row says No, the design can be marked `agreed` without waiting for the user.

## Document

Always include:

| Section | Content |
| --- | --- |
| Approach | The chosen design in a few lines |
| Diff from as-is | Added, changed, removed, plus the dependency graph before and after |
| Acceptance trace | Each acceptance example and quality → module and test or check that satisfy it. A check that is not automated (looking at the screen, opening a file in the real app) says what to do and what to see |
| Decisions | Each decision with its reason and the alternatives rejected |
| Slices | Implementation order, with ordering constraints |
| Open questions | Only what is still undecided. Things to confirm while implementing go in a separate list, not here |
| Applied rules | Which project rules shaped the design; areas with none |
| Review | Both tables from "Who reviews", and `AI only` or `Human` as the outcome |

Add by condition:

| Condition | Artifact |
| --- | --- |
| It touches the database | ER diagram before and after (below), and migration order |
| It adds or changes a boundary | Interface of the new or changed boundary: inputs, outputs, errors, preconditions |
| A use case involves two or more modules or an external system | Sequence diagram per use case (below) |
| It has a UI | Component split, and which display rule from the requirements each one carries. Unless the change is only an obvious style tweak, show it on an Artifact (below) |

### Dependency graph before and after

Draw the as-is and the to-be as separate graphs.

**Group by boundary.** Put modules in a `subgraph` per directory with a clear boundary: an app or package, or a layer the project's rules define (`apps/api`, `routes` / `core` / `shared`). Nest them as the boundaries nest, and label each with its path. Skip folders that exist only for tidiness. An edge leaving a subgraph is a boundary crossing.

**Mark the diff** with node borders:

- **As-is:** **red** on each module that will be removed.
- **To-be:** **green** on each added module, **yellow** on each changed one.
- Added or removed edges follow the same colors where the renderer allows (`linkStyle`).

```mermaid
flowchart LR
  subgraph api["apps/api"]
    subgraph routes["routes"]
      R[chat]
    end
    subgraph core["core"]
      C[chat] --> S[store]
    end
  end
  R --> C
  classDef removed stroke:#d32f2f,stroke-width:3px
  classDef added stroke:#2e7d32,stroke-width:3px
  classDef changed stroke:#f9a825,stroke-width:3px
  class S added
  class C changed
```

### ER diagram before and after

- Include the tables the change touches and the tables they reference directly.
- Show column types, keys (`PK`, `FK`, `UK`), and cardinality.
- Comment added, changed, and removed columns (`"added"`, ...); color entities as in the dependency graph where the renderer allows.
- Use the domain model's concepts. Explain any table or column that is not one (a join table, an ordering column, a cached value).
- Write the constraints the diagram cannot show (checks, unique indexes, cascades) next to it.

### UI on an Artifact

When the change touches the UI, beyond an obvious style tweak (a color, a spacing, a font size), build an Artifact that shows the screens after the change and labels each component of the split with the display rules it carries. Start from the requirements' UI sketch if there is one. Save its HTML next to the document (`sketch/`) and link the published Artifact URL from the document. If Artifacts are unavailable, say so and use a static HTML file or an image instead.

### Sequence diagram per use case

Draw one for each use case that crosses modules or talks to an external system; skip single-module ones. Use the use case ID from the requirements as the title.

- Show the failure paths too (`alt` / `opt`), and which module handles each common error from the requirements. Common errors are handled in one place, not per use case.
- Name each message after the step it performs. Implementation reuses these names (see `sdf-implement`).
- In the Acceptance trace, point each use case to its diagram.

## Output

Save to `docs/changes/<YYYYMMDD>-<feature>/design.md`, next to `requirements.md`. If the project's CLAUDE.md names another location for sdf documents, use that instead.

Start the file with the date and a status (`draft`, `agreed`, `implemented`). After implementation the code is the source of truth for the current behavior; this file stays as the record of what was agreed and why.

## Principles

- Write for the reviewer, human or AI: stop at what they must agree on: boundaries, data, and decisions with their reasons. Leave pixel values, CSS, and component props to implementation.
- Drop sections that do not apply.
- If a state-heavy rule is hard to confirm by reading, say so and propose a stronger check (a formal spec tool or a model check) instead of silently trusting prose.
