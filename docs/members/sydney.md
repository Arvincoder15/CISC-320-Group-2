# Sydney — Engine Architecture / ECS

Secondary responsibility: Repository Design/Maintenance.

## What is here

World stores transforms with stable IDs; this is not a full ECS.

- Public code: `engine/include/engine/architecture.hpp`
- Implementation: `engine/src/architecture.cpp`
- Example tests: `tests/architecture_test.cpp`
- Build: follow [SETUP](../SETUP.md).
- Run your tests: `ctest --test-dir build -C Debug -R '^architecture$' --output-on-failure` (use double quotes in Windows shells).

## Why this subsystem exists

Your reusable subsystem should expose a small interface other teammates can test independently. Read [architecture and contracts](../ARCHITECTURE.md) before expanding it; Elemental co-op rules stay in `games/elemental_coop/`.

## First development tasks

1. **Component storage and entity lifecycle** — Add typed component add/get/remove operations, reject stale IDs, and test deletion cleanup. Proposed effort: 6 hours.

2. **Fixed-step loop and scenes** — Run a fixed simulation step with a capped accumulator; test two-player input consumption, scene reset and round identity across multiple ticks. Proposed effort: 6 hours.

3. **Events and integrated world** — Agree event payloads with gameplay/physics/networking; demonstrate create, update, destroy without dangling references. Proposed effort: 5 hours.

## Coordinate with

Blake, D'Artagnan, Henry; Arvin for shared types and lifetime review.

## Before opening a PR

Create a real Jira task, confirm any shared interface change with its owner, implement one reviewable increment, run your tests and the integration suite, and record results in your [diary](../templates/diary.md). Describe unfinished behavior clearly. The generated skeleton does not replace your substantive individual implementation.

## General Notes 

Development safety net :

1. Build in component-storage GitHub branch

2. Write thorough tests for each new component

3. Run the full system after each stage, not just the architecture subsystem to ensure integration

Commit after every confirmed working stage

Using cmake for build management → all tests passed 10/15/2026 

How are stale IDs managed:

IDs are never reused, once an entity is deleted, the ID is gone
An ID is alive if it exists in the current map

Component template:

add - adds a component, takes an entity id and component value and returns a reference to the stored component 

Returns a reference so that callers can fill in fields right after adding 

If the entity already has a component → make a decision

get - takes an entity id and returns a pointer 

Will have a const and non-const version 

remove - removes a component, takes an entity id and returns a bool indicating if it was removed 

If an entity already has a component value, add will overwrite it 
Need to decide how to store each component “column” in a non type specific way

## Development Task Tracker

| Task | Sprint | Start Date | End Date | Status | Notes |
|---|---|---|---|---|---|
| Decide entity ID format and how stale IDs are rejected | Sprint 1 | 2026-10-16 | — | In Progress | |
| Plan necessary component types for each subsystem | Sprint 1 | 2026-10-15 | — | In Progress | |
| Discuss each subsystem's required components and document them to prevent overlap | Sprint 1 | — | — | — | |
| Add `alive()` + tests | Sprint 1 | 2026-10-16 | 2026-10-16 | Done | Defined as const for networking calls |
| Hardcode a component prototype with add, get, and remove operations + tests | Sprint 1 | 2026-10-16 | 2026-10-16 | Done | Known problem: destroy doesn't remove the component yet |
| Turn component prototype into template add/get/remove functions | Sprint 1 | 2026-10-16 | 2026-10-18 | Done | All templates must be in the header file. Transform is already built in, so attempting to add it as a component will cause an error |
| Decide component storage strategy + implement it | Sprint 1 | 2026-10-16 | 2026-10-18 | Done | |
| Implement a destroy loop that removes entity IDs from component columns | Sprint 1 | 2026-10-18 | 2026-11-07 | Done | Doesn't decide when an entity is destroyed; gameplay systems handle that |
| Fix bugs from first commit | Sprint 1 | 2026-10-29 | 2026-10-29 | Done | |
| Create tests and trial components for destroy loop | Sprint 1 | 2026-11-07 | 2026-11-07 | Done | |
| Prepare design and plan tasks for Sprint 2 | Sprint 2 | 2026-11-16 | 2026-11-20 | Done | |

