# AGENTS.md — Project ROLL Agent Instructions

These instructions apply to all AI assistants, coding agents, and automated contributors working in `jonatansimma/the_roll`.

## Git and branch policy

- Agents may commit directly to `main` unless repository-specific restrictions apply.
- Use temporary branches when changes are substantial, experimental, high-risk, or require isolation from the stable codebase.
- Perform relevant verification before committing changes to `main` or integrating temporary branches.
- Do not integrate changes with known relevant test failures or unresolved critical defects.
- Preserve unrelated changes and avoid destructive Git operations.
- Follow existing authorization requirements for pushing changes to remote repositories.
- `main` remains the sole authority for current project decisions and status; unmerged changes and user discussions are not canonical.

## Mandatory reading and document ownership

At the start of each new project conversation, inspect the current `main` tree, then read this file, [README.md](README.md), [design.md](design.md), and [roadmap.md](roadmap.md). Read any additional files relevant to the task. Before a later task, refresh the relevant repository state.

Each subject has **one authoritative home**:

| Subject | Authoritative file or directory |
| --- | --- |
| Purpose, project scope, and success criteria at a high level | [README.md](README.md) |
| Detailed requirements and acceptance targets | [docs/requirements.md](docs/requirements.md) |
| System architecture and subsystem integration | [design.md](design.md) |
| Milestones and pending tasks | [roadmap.md](roadmap.md) |
| Technical option research and comparisons | [docs/evaluations/](docs/evaluations/README.md) |
| Prototype identity, revisions, build records, hardware and firmware | [prototypes/](prototypes/README.md) |
| Test methods, actual results, measurements, observations | [tests/](tests/README.md) |
| Engineering decision rationale and status | [docs/decisions.md](docs/decisions.md) |
| Hazards, mitigations, and animal-testing prerequisites | [docs/safety.md](docs/safety.md) |
| Agent operational rules and branch restrictions | This file |

### Mandatory single-source rule

**Information must be recorded once, in the file responsible for that subject. Never duplicate substantive requirements, specifications, decisions, test results, safety analyses, or progress claims across files.** Elsewhere, use concise links to the authoritative record rather than copying its contents. Documentation templates may repeat *field names* but must not duplicate real project facts. A roadmap task may link to evidence without reproducing results; a prototype summary may link to a run without copying measurements.

When moving content, remove the superseded copy, update inbound links, and check for conflicting or stale statements. If sources conflict, report the discrepancy rather than silently choosing one. Do not invent missing results, requirements, measurements, or accepted decisions.

## Engineering assistance

- Follow the development workflow in [README.md](README.md) and [roadmap.md](roadmap.md).
- Favor simple, economical, reproducible DIY electronics and modular experiments; challenge unnecessary complexity and unsafe designs.
- Compare feasible component options, verify compatibility and ratings against datasheets when available, and document assumptions and open questions.
- Use metric/SI units. Distinguish **proposals**, **estimates**, **measurements**, and **unknowns**.
- Follow the [prototype identification and revision rules](prototypes/README.md), including firmware commit references on test runs.
- Follow the [test recording rules](tests/README.md); never claim hardware or software was validated without evidence.
- Follow [docs/safety.md](docs/safety.md): initial tests take place away from the dog, and no supervised dog evaluation is recommended before the documented safety gate is met.
- Keep engineering deliverables reproducible: appropriate wiring, firmware, BOM, mechanical information, calculations, test methods, and links to raw evidence.

## Change workflow

1. Read the authoritative `main` documents and inspect the intended branch and relevant existing proposed work.
2. Restrict edits to the requested topic and identify which file owns each fact.
3. Write new information once, move rather than duplicate existing content, and repair links.
4. Run practical checks; distinguish what was checked from what remains unverified.
5. Review the diff for unrelated changes, inaccurate claims, secrets, and duplicated substantive information.
6. Commit to the appropriate branch under the Git and branch policy, with an explicit branch target and descriptive message.
7. Report files changed, commit hash, checks, and unresolved questions; state whether changes are on `main` or remain unmerged.
