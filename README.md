# sdf-skills

Structured Development Flow (sdf): agent skills for working through a feature with an AI agent, one agreed step at a time.

```
request → requirements → design → implement → pull request
              ▲             ▲          ▲             ▲
           you review    AI reviews  review in     you review
                         (you, when  a fresh       and merge
                         it touches  context
                         a boundary)
```

Each step produces a short document or a change that you review before the next step starts. The agent digs into the *why* with you, shows what changes against the current system, and proves the result against what you agreed.

## Skills

| Skill | Use it when | Produces |
| --- | --- | --- |
| `sdf-requirements` | You have a feature request. Digs into the why, checks the as-is, and agrees on the use cases, their error handling, scope, and acceptance examples | `docs/changes/<YYYYMMDD>-<feature>/requirements.md` |
| `sdf-design` | Requirements are agreed. Agrees on the diff from the as-is, module boundaries, data shape, a sequence diagram per cross-module use case, and how each acceptance example is satisfied | `docs/changes/<YYYYMMDD>-<feature>/design.md` |
| `sdf-implement` | The design is agreed. Builds slice by slice (one commit each), reviews in a fresh context against the requirements and design, and opens a pull request | Commits and a pull request |

Run them in separate sessions if you like. The documents are the hand-off, and progress during implementation is readable from git.

## What each skill does

### sdf-requirements

Agree on what the user can do and why, not how it is built.

```mermaid
flowchart TD
  A["Read the as-is: code, screens, data the request touches"] --> B{"Already covered?"}
  B -- yes --> C["Say so, ask: change or extend?"]
  B -- no --> D["Dig into the why: problem, for whom, need behind the ask"]
  C --> D
  D --> E["Draft the document"]
  E --> F["Review with you, record each decision with its reason"]
  F --> G{"Approved?"}
  G -- no --> E
  G -- yes --> H["Save docs/changes/YYYYMMDD-feature/requirements.md"]
```

The document always has Why, Goal, Out of scope, Use cases, Error handling (common errors defined once, referenced from each use case), Acceptance examples (including what must not happen), and Decisions. It uses diagrams actively wherever they help the reader: a user flow when a use case crosses screens or branches, a state transition diagram for stateful features, a domain model when the change adds or relates concepts, and a data flow diagram per use case for external systems. For any UI change beyond an obvious style tweak, it adds a throwaway UI sketch on an Artifact plus display rules.

### sdf-design

Agree on where the current system changes and how, so implementation has no surprises.

```mermaid
flowchart TD
  A["Read requirements and the as-is code"] --> B["Find the project's design rules"]
  B --> C["Show the diff from the as-is: dependency graph before and after, added / changed / removed"]
  C --> D["Decide real forks by the recommended option, recorded with the reason"]
  D --> E["Trace every acceptance example to a module and a test or check"]
  E --> F{"Any example without a home?"}
  F -- yes --> D
  F -- no --> G["Cut implementation into slices"]
  G --> R["AI review in a fresh context: traces, consistency, as-is, failure paths, project rules"]
  R --> Q{"External contract, schema change, or trust boundary?"}
  Q -- yes --> H["Review with you, record decisions and rejected alternatives"]
  Q -- no --> I
  H --> I["Save docs/changes/YYYYMMDD-feature/design.md"]
```

By default the AI reviews the design alone. You review it only when it adds or changes a public interface or an external contract, changes an existing database table or column, touches a trust boundary (authentication, authorization, billing, secrets, personal data, or a security policy it widens such as permissions or CSP), or leaves an open question the AI review could not settle. The document records the review as two tables (each check and each escalation condition, with a verdict and its reason).

The dependency graphs group modules in subgraphs by directories with a clear boundary, and mark the diff by node border: red for removed modules on the as-is graph, green for added and yellow for changed modules on the to-be graph. A database change gets an ER diagram before and after, marked the same way. Use cases that cross modules or external systems get a sequence diagram, including failure paths. A UI change beyond an obvious style tweak is shown on an Artifact with the component split. Project rules (structure, interfaces, tests, migrations, UI) are found in `CLAUDE.md`, the rules directory, and the available skills. The project's rules win, and the design lists which ones it applied.

### sdf-implement

Build what the design says, in order, and prove it before asking you to review.

```mermaid
flowchart TD
  A["Read requirements and the agreed design"] --> B["Find where you are: slices in the design vs commits in git"]
  B --> C["Find the project's rules: branch, commit, checks, review"]
  C --> D["Next slice: build, verify, commit"]
  D --> E{"Does the design hold?"}
  E -- small deviation --> F["Go on, mention it in the pull request"]
  E -- design changes --> G["Stop, show evidence and options, ask. Fix the design after agreement"]
  E -- requirements fail --> H["Back to requirements"]
  F --> I{"More slices?"}
  G --> D
  I -- yes --> D
  I -- no --> J["Review in a fresh context: against the requirements and design, plus general review"]
  J --> K{"Must-fix items?"}
  K -- yes --> L["Fix, review again"]
  L --> J
  K -- no --> M["Set documents to implemented, open the pull request"]
```

Orchestration of an ordered use case is marked with `// STEP: <name>` comments that match the design's sequence diagram. Progress lives in git (one commit per slice), so a compact or a new session can resume from the log. The review follows the project's own procedure when there is one; otherwise it reports must fix, needs clarification, or OK.

## Principles

- **Loosely coupled.** The skills do not depend on other skills. Where a project has its own rules for structure, tests, or review, the skills look for them and follow them. The project's rules win.
- **Agree, then record.** Decisions are written down with their reasons. After implementation the code is the source of truth; the documents stay as the record of what was agreed.
- **Thin.** Only what a reviewer needs to agree on is written. Details are left to implementation.
- **Stop when the plan breaks.** If implementation shows the design does not hold, the agent stops and asks instead of drifting.

## Install

With the GitHub CLI:

```bash
gh skill install syakoo/sdf-skills sdf-requirements --agent claude-code --scope project
gh skill install syakoo/sdf-skills sdf-design --agent claude-code --scope project
gh skill install syakoo/sdf-skills sdf-implement --agent claude-code --scope project
```

Or copy (or symlink) the skill directories into your project's `.claude/skills/`.

## Output location

Documents go to `docs/changes/<YYYYMMDD>-<feature>/` by default. If your project's `CLAUDE.md` names another location for sdf documents, the skills use that.

## Status

Experimental. Tried end to end on one personal project so far.
