# SPEC-001 — Platform Foundation

## Goal
Tạo nền tảng Windows độc lập để quản lý vòng đời Game Agent và mở đường cho Hill Rush Agent.

## User Stories
1. Là người vận hành, tôi muốn xem danh sách Agent và trạng thái của chúng.
2. Tôi muốn khởi chạy, tạm dừng, tiếp tục và dừng một Agent.
3. Tôi muốn chạy một Agent ở single-agent mode.
4. Tôi muốn bật multi-agent mode khi tài nguyên và phiên game cho phép.
5. Tôi muốn xem logs, health và kết quả session.
6. Tôi muốn Emergency Stop ngăn mọi input automation ngay lập tức.

## Functional Requirements
- FR-001: Ứng dụng chạy trên Windows desktop.
- FR-002: Core không phụ thuộc logic của game cụ thể.
- FR-003: Agent manifest khai báo ID, version, game target, capabilities, resource estimate và compatibility.
- FR-004: Agent Manager quản lý lifecycle: discovered, stopped, starting, running, pausing, paused, stopping, failed.
- FR-005: Runtime chỉ cấp capability đã được cấp rõ ràng.
- FR-006: Input Controller phải hỗ trợ global pause/stop và emergency stop.
- FR-007: Unknown/low-confidence state không được tự động phát input.
- FR-008: Multi-agent scheduler có resource admission control.
- FR-009: Không cho nhiều Agent điều khiển cùng một game session nếu chưa có arbitration được kiểm thử.
- FR-010: Logs không chứa secrets.
- FR-011: Cấu hình và profiles được lưu local.
- FR-012: Không thực hiện giao dịch, mua vật phẩm, gửi quà hoặc chat spam.

## Non-functional Requirements
- NFR-001: Lỗi của một Agent không làm sập toàn bộ ứng dụng.
- NFR-002: Có log có cấu trúc và mã lỗi có thể chẩn đoán.
- NFR-003: Runtime có timeout cho adapter/input operations.
- NFR-004: Có test cho lifecycle, permissions, scheduler và emergency stop.
- NFR-005: Có giới hạn tài nguyên cấu hình được.
- NFR-006: Không gửi dữ liệu ra ngoài mặc định.

## Acceptance Criteria
- Có thể mở app và xem Agent mẫu.
- Có thể start/pause/resume/stop Agent mẫu.
- Emergency Stop vô hiệu hóa input ngay cả khi Agent đang chạy.
- Scheduler từ chối khởi chạy nếu vượt resource budget.
- Một Agent crash không làm crash manager.
- Tests và build đạt trên Windows.
