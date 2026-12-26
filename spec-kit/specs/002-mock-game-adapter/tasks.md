# TASKS-002 — Deterministic Mock Game Adapter

Status legend: `[ ]` Todo, `[~]` In progress, `[x]` Done (requires evidence).

## Contract and types
- [ ] T201 Review SPEC-001 adapter and Agent lifecycle contracts.
- [ ] T202 Define versioned mock observation, state, action, and result types.
- [ ] T203 Define deterministic state transition table and confidence gate.

## Implementation
- [ ] T204 Implement MockGameAdapter lifecycle.
- [ ] T205 Implement MockStateMachine and explicit test driver.
- [ ] T206 Implement simulated action recorder.
- [ ] T207 Implement fault injection for unknown state, timeout, and adapter failure.
- [ ] T208 Add deterministic scenario fixtures.

## Integration and verification
- [ ] T209 Integrate mock adapter with Agent Manager/Runtime Host.
- [ ] T210 Add unit and contract tests.
- [ ] T211 Add integration tests for lifecycle, failure isolation, and Emergency Stop.
- [ ] T212 Verify offline-only behavior and absence of OS input/network integrations.
- [ ] T213 Run lint, typecheck, unit/integration tests, and Windows build; record exact outputs.
- [ ] T214 Update task status and architecture docs with evidence.

Do not mark tasks complete without implementation evidence and reproducible test output.
