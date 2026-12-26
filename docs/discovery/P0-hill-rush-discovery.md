# P0 Discovery — Hill Rush

**Status:** Preliminary desk research; T001/T002 are not complete.  
**Date:** 2026-12-27  
**Scope:** Public product information only. No game installation, account access, LIVE session, purchase, reverse engineering, or automated control was performed.

## 1. Findings from the publisher's public pages

The publisher's Hill Rush product page describes a hill-climb game in which viewer interactions affect vehicle actions. It states that the game runs inside the publisher's TikPilot application on Windows and macOS, and describes the game as fully automated in the sense that a new run starts automatically.

Sources:
- [Hill Rush product page](https://tiklivegames.io/game/hill-rush-tiktok-live-game)
- [Publisher's overview of interactive racing games](https://tiklivegames.io/articles/tiktok-live-racing-games)

These are publisher claims, not independent verification of runtime behavior. The phrase "fully automated" must not be interpreted as evidence that a third-party agent can freely control the game or that an official external API exists.

## 2. Integration surface assessment

| Surface | Finding | Confidence |
|---|---|---|
| Supported desktop environment | Publisher lists Windows and macOS for the TikPilot-hosted game | Public-page claim |
| Automatic run lifecycle | Product page says a new run starts automatically | Public-page claim; not tested |
| Third-party API/SDK | No public third-party developer API/SDK documentation was identified in this desk research | Inconclusive; absence not proven |
| UI/accessibility contract | No supported third-party automation contract identified | Inconclusive |
| LIVE event source | Publisher describes TikTok LIVE events, but this project has not verified an authorized third-party event interface | Not verified |

The publisher's terms state that the games depend on TikTok APIs/platform functionality and that availability can change when the platform changes. This reinforces the need for a documented, authorized integration boundary rather than assumptions about event access.

Source:
- [Publisher's Terms of Service](https://tiklivegames.io/vi/terms-of-service)

## 3. Product and safety boundary

- Do not purchase, install, sign into, or operate the commercial LIVE product as part of this discovery task.
- Do not connect a TikTok account or LIVE session.
- Do not send gifts, trigger paid interactions, or test any cost-generating action.
- Do not reverse engineer, decompile, bypass protections, or automate undocumented controls.
- Any future real-game integration requires documented permission and an explicitly approved test environment.

## 4. Conclusions

1. Hill Rush is a useful first *domain example*, but its public product page does not establish a supported third-party control API.
2. The publisher's automatic-run description means we must not assume that starting/restarting a run is a responsibility of our Agent.
3. Build and validate the platform contract against a deterministic Mock Game Adapter first.
4. Keep the Hill Rush adapter as a thin, unimplemented integration boundary until an authorized and documented interface is established.
5. Keep TikTok LIVE event integration out of the MVP and out of current testing.

## 5. Remaining work

- T001: Inspect the launch environment and supported integration surfaces using public documentation only. Do not install or access the commercial service.
- T002: Ask the publisher for written developer documentation/permission if a future legitimate integration is required. No direct integration until received and reviewed.
- T003: Measure machine resource baseline for local mock workloads only.
- T004-T005: Compare desktop stacks and write ADRs after the mock workload and machine constraints are understood.

## 6. Decision recommendation

**Proceed with Mock Game Adapter only.** Do not implement a real Hill Rush controller, LIVE event listener, screen automation, or input automation at this stage.
