# PLAN-002 — Deterministic Mock Game Adapter

## Architecture

The mock adapter is a test implementation of the same interface future game-specific adapters must implement. It belongs in the test/support layer or a clearly isolated mock package; it must not become game-specific logic inside Platform Core.

### Components

1. **MockGameAdapter** — implements initialize/attach, observe, execute-supported-action, health, detach/dispose.
2. **MockStateMachine** — validates deterministic transitions among READY, RUNNING, PAUSED, FINISHED, UNKNOWN, and FAILED.
3. **MockClock / Test Driver** — advances synthetic time only when explicitly instructed by tests.
4. **Action Recorder** — records simulated commands and results; never forwards them to OS input.
5. **Fault Injector** — injects timeout, crash, malformed observation, and low-confidence state.
6. **Fixtures** — versioned scenarios for normal lifecycle and failure paths.

## Contract rules

- Use the versioned adapter contract from SPEC-001.
- Do not add mock-only methods to the production contract unless an ADR justifies them.
- Keep test-control methods behind a test harness interface.
- Make every state transition explicit and deterministic.
- Treat Emergency Stop as an independent higher-priority control owned by the platform.

## Suggested scenario fixtures

- `normal-lifecycle`: READY → RUNNING → PAUSED → RUNNING → FINISHED.
- `unknown-state`: RUNNING → UNKNOWN; action request is rejected.
- `adapter-timeout`: operation times out; runtime marks adapter unhealthy.
- `adapter-crash`: adapter fails; manager remains responsive.
- `emergency-stop`: active simulated session is stopped; later actions are rejected until reset.
- `repeatability`: same fixture and seed produce identical observation/action logs.

## Verification

- Unit tests for transition validation and confidence gates.
- Contract tests shared with future adapters.
- Integration tests through Agent Manager and Runtime Host.
- Assert no network client, screen capture provider, or OS input provider is instantiated.
- Run all tests offline on Windows.

## Implementation sequencing

1. Confirm SPEC-001 contract shape.
2. Define mock state and observation types.
3. Implement deterministic state machine and recorder.
4. Add fault injection and fixtures.
5. Integrate with mock Agent and Agent Manager.
6. Add contract/integration tests.
7. Record test output and update tasks only with evidence.
