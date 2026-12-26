# Game Agent Platform — Project Starter & Spec Kit

**Trạng thái:** Product baseline v1.0 — ngày 2026-12-27  
**Sản phẩm:** Ứng dụng Windows độc lập quản lý nhiều Game Agent cho các game tương tác/livestream.  
**Độc lập hoàn toàn:** Không thuộc Jarvis, không dùng mã nguồn, runtime, repository, roadmap hoặc dịch vụ nội bộ của Jarvis.

## Mục đích gói này

Gói này là nguồn sự thật ban đầu để giữ dự án đúng hướng. Trước khi code, đọc theo thứ tự:

1. `docs/du-an.md` — mục tiêu, phạm vi, nguyên tắc sản phẩm.
2. `spec-kit/constitution.md` — nguyên tắc không được phá vỡ.
3. `spec-kit/agent-contract.md` — ranh giới giữa Claude và ChatGPT.
4. `spec-kit/roadmap.md` — thứ tự phát triển.
5. `spec-kit/specs/001-platform-foundation/spec.md`
6. `spec-kit/specs/001-platform-foundation/plan.md`
7. `spec-kit/specs/001-platform-foundation/tasks.md`

Khi bắt đầu một feature mới, tạo thư mục `spec-kit/specs/NNN-ten-feature/` gồm `spec.md`, `plan.md`, `tasks.md`. Không triển khai feature nếu chưa có spec được duyệt.

## Phân công công việc

- **Claude:** việc khó, nhiều file, kiến trúc sâu, code chính, tích hợp, migration, test phức tạp, sửa lỗi hệ thống. Mỗi đợt giao một prompt đầy đủ, yêu cầu Claude khảo sát trước, thực hiện trọn phần khó, kiểm thử và bàn giao bằng chứng.
- **ChatGPT:** Product/Spec Kit, chia task, giải thích quyết định, review diff/báo cáo, hướng dẫn lệnh PowerShell, lint/test/build, xử lý task nhỏ, cập nhật trạng thái Spec Kit dựa trên bằng chứng.
- Người dùng: quyết định phạm vi, cung cấp quyền truy cập/thiết bị, chạy thao tác cần thiết, phê duyệt các hành động có rủi ro.

## Quy tắc vận hành

- Một task đang thực hiện tại một thời điểm; làm theo dependency.
- Không đánh dấu task hoàn thành nếu thiếu bằng chứng triển khai và kiểm thử.
- Không ghi đè thay đổi cục bộ; luôn kiểm tra `git status` trước khi sửa.
- Không push, merge, release, publish, cài đặt lên máy người dùng, đăng nhập tài khoản LIVE hoặc thay đổi cấu hình/dữ liệu thật nếu chưa được người dùng cho phép rõ ràng.
- Ưu tiên môi trường local/sandbox và game test.
- Không giả định game có API. Phải khảo sát khả năng tích hợp hợp lệ trước.
- Không tự động gửi quà, mua vật phẩm, giao dịch, spam chat, hoặc thực hiện hành động gây chi phí.
- Có Emergency Stop, giới hạn tốc độ thao tác, timeout, và trạng thái fail-safe.
- Không tìm cách vượt CAPTCHA, DRM, anti-cheat, bảo vệ nền tảng hoặc kiểm soát truy cập.
- Dữ liệu LIVE chỉ được thu thập/xử lý qua nguồn được phép và theo điều khoản nền tảng.

## Trạng thái ban đầu

- Product Architecture: baseline đã chốt trong gói này.
- Công nghệ cụ thể: chưa chốt; phải có spike/ADR sau khảo sát.
- Hill Rush Agent: game/agent đầu tiên.
- TikTok LIVE integration: chưa triển khai, là giai đoạn sau.
- Không có tuyên bố rằng API công khai của Hill Rush hoặc TikTok đã được xác nhận.
