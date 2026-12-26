# SPEC-002 — Deterministic Mock Game Adapter

## Goal

Provide a deterministic, local-only game simulation that validates Game Agent Platform contracts without connecting to a real game, account, LIVE session, network service, or external input device.

## Scope

### In scope
- A Mock Game Adapter implementing the conceptual `IGameAdapter` contract from SPEC-001.
- Deterministic state transitions driven by explicit test commands.
- Synthetic observations and confidence values.
- Simulated action recording for assertions.
- Fault injection for timeout, adapter failure, and unknown state.
- Integration tests for Agent lifecycle, state handling, and emergency stop.

### Out of scope
- Connecting to Hill Rush or TikTok.
- Reading real game windows, screen capture, OCR, computer vision, keyboard/mouse input, or process injection.
- LIVE events, gifts, payments, purchases, subscriptions, chat, or account authentication.
- Reverse engineering or bypassing any product/platform control.

## State model

- `READY`: simulated session is ready.
- `RUNNING`: simulated session is active.
- `PAUSED`: simulated session is paused.
- `FINISHED`: simulated session has ended.
- `UNKNOWN`: state is deliberately unavailable or confidence is below the configured threshold.
- `FAILED`: adapter reports a controlled failure.

All transitions are deterministic and explicitly driven by the test harness. No uncontrolled background loop is required.

## Functional requirements

- FR-001: Mock adapter runs entirely locally and performs no network requests.
- FR-002: Mock adapter implements the same versioned contract expected of future game adapters.
- FR-003: Test harness can set or advance the synthetic state deterministically.
- FR-004: Every simulated action is recorded with sequence number, requested action, result, and resulting state.
- FR-005: `UNKNOWN` or low-confidence observations reject state-dependent actions.
- FR-006: Emergency Stop prevents further simulated actions until explicitly reset by the test harness.
- FR-007: Fault injection can simulate adapter timeout, crash, and malformed observation.
- FR-008: Test runs are repeatable from the same fixture and seed.
- FR-009: The adapter exposes health and a clean detach/dispose lifecycle.
- FR-010: No real input, real game process, external account, LIVE event, or paid action can be invoked.

## Non-functional requirements

- NFR-001: Tests run offline.
- NFR-002: Tests do not require elevated privileges.
- NFR-003: No secrets or personal data are required.
- NFR-004: State transitions and action logs are deterministic.
- NFR-005: Mock adapter failures are isolated from the Platform Manager.

## Acceptance criteria

- A mock Agent can initialize, start, pause, resume, and stop through the runtime.
- The mock adapter returns deterministic observations.
- Unknown/low-confidence state blocks state-dependent actions.
- Emergency Stop blocks subsequent simulated actions.
- Injected adapter failure does not crash the Agent Manager.
- Tests prove no network or external input provider is used.
- Offline unit and integration tests pass.
