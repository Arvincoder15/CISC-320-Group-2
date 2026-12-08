# Sydney — Engine Architecture / ECS

Secondary responsibility: Repository Design/Maintenance.

## Implementation

`World` manages entity lifetimes and typed component storage with stable entity IDs. The SDL campaign uses it for player transforms, physics bodies, colliders, and contact state.

- Public code: `engine/include/engine/architecture.hpp`
- Implementation: `engine/src/architecture.cpp`
- Tests: `tests/architecture_test.cpp`
- Build: follow [SETUP](../SETUP.md).
- Run the tests: `ctest --test-dir build -C Debug -R '^architecture$' --output-on-failure` (use double quotes in Windows shells).

## General Notes
Development safety net :
- Build in component-storage GitHub branch
- Write thorough tests for each new component
- Run the full system after each stage, not just the architecture subsystem to ensure integration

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
