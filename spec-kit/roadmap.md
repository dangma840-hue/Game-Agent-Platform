# Product Roadmap

## P0 — Discovery & Technical Validation
Mục tiêu: giảm rủi ro trước khi chọn stack và code.
- Xác minh game Hill Rush được mở/chạy trong môi trường nào.
- Kiểm tra các đường tích hợp chính thức: API/SDK/documentation/accessibility/UI.
- Xác định trạng thái game có thể quan sát được và các thao tác được phép.
- Đo baseline tài nguyên trên máy Windows mục tiêu.
- Tạo ADR về stack, capture/input, storage, IPC và packaging.
Exit: có báo cáo khảo sát, không còn giả định nền tảng chưa xác minh.

## P1 — Platform Foundation (MVP Core)
- Windows desktop shell.
- Agent Manager và Agent lifecycle.
- Agent/Adapter contracts.
- Local configuration and profile store.
- Structured logging, metrics, health status.
- Pause/Stop/Emergency Stop.
- Single-agent execution.
Exit: demo Agent mẫu chạy được qua runtime giả lập.

## P2 — Hill Rush Agent: Observe-only
- Hill Rush adapter skeleton.
- Screen capture pipeline.
- UI/state recognition prototype.
- State confidence and unknown-state handling.
- Recorded test fixtures (chỉ dữ liệu được phép).
Exit: nhận diện các màn hình/trạng thái mục tiêu ổn định trên bộ fixture và QA thực.

## P3 — Hill Rush Agent: Controlled Play
- Decision interface.
- Input controller abstraction.
- Action rate limits, timeout, verification.
- Supervised single-session play.
- Session result capture.
Exit: một lượt test có thể quan sát và dừng an toàn.

## P4 — Autonomous Session Lifecycle
- Detect run end / menu / restart-ready state.
- Auto-restart state machine with guard conditions.
- Recovery manager.
- Multi-run evaluation.
Exit: chạy chuỗi lượt thử có kiểm soát, không thao tác khi state mơ hồ.

## P5 — Multi-Agent Runtime
- Resource estimator and admission control.
- Per-agent process/session isolation.
- Scheduler and concurrency limits.
- UI for concurrent sessions.
- Fair resource allocation and failure isolation.
Exit: ít nhất hai Agent mẫu chạy đồng thời trên phiên/tài nguyên tách biệt đã kiểm thử.

## P6 — LIVE Event Integration
- Khảo sát nguồn event được phép.
- Provider abstraction, event normalization, deduplication, rate limiting.
- Mapping event → in-game action chỉ khi được nền tảng/game cho phép.
- Read-only/sandbox test trước.
Exit: nguồn event hợp lệ, test không phát sinh giao dịch/quà tặng/hành động chi phí.

## P7 — Productization
- Installer, update strategy, crash diagnostics.
- Profiles, export/import settings.
- Documentation, onboarding, support bundle.
- Performance tuning and security review.
Exit: bản Windows release candidate, QA checklist đạt.

## P8 — Additional Game Agents
- Chọn game tiếp theo theo độ khả thi và giá trị.
- Mỗi game phải có spec/plan/tasks riêng.
- Không thêm game chỉ bằng cách nhồi logic vào Core.
