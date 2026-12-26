# Game Agent Platform Constitution

Các nguyên tắc bắt buộc cho mọi thay đổi.

## I. Product Independence
- Đây là sản phẩm độc lập với Jarvis.
- Không import, copy hoặc phụ thuộc vào repository, runtime, service, database hay kiến trúc nội bộ Jarvis.
- Tên, package, app identity và tài liệu phải dùng Game Agent Platform.

## II. Spec-first Development
- Spec Kit là nguồn sự thật về ý định sản phẩm.
- Không code feature chưa có spec, plan và task.
- Mỗi quyết định ảnh hưởng kiến trúc phải có ADR.
- Nếu code và spec lệch nhau, dừng và đề xuất cập nhật spec trước khi tiếp tục.

## III. Modular Agent Architecture
- Core không chứa logic riêng của một game.
- Mỗi game có Agent package và Adapter riêng.
- Agent chỉ dùng capability qua contract được cấp; không truy cập tùy tiện tài nguyên hệ thống.
- Phiên bản Agent/Adapter phải được định danh và tương thích rõ ràng.

## IV. Safety and Control
- Pause, Stop và Emergency Stop là chức năng nền tảng.
- Mọi input automation phải có giới hạn, timeout và xác minh trạng thái.
- Fail-safe: trạng thái không rõ, mất kết nối hoặc perception confidence thấp thì không tiếp tục hành động mù.
- Không tự động gửi quà, mua vật phẩm, thanh toán, spam hoặc hành động tạo chi phí.
- Không bypass anti-cheat, DRM, CAPTCHA, access control hoặc cơ chế bảo vệ.
- Chỉ tích hợp API/sự kiện được phép, tuân thủ điều khoản nền tảng.

## V. Evidence-based Quality
- Task chỉ Done khi có bằng chứng: file/commit/diff, lệnh đã chạy, kết quả test.
- Không bịa kết quả test.
- Phải có unit test cho logic thuần; integration test cho adapter/runtime; manual QA cho UI/game thực.
- Regression tests phải được giữ lại khi sửa bug.

## VI. Local-first and Privacy
- MVP ưu tiên xử lý local.
- Không upload screenshot, video, LIVE event hoặc dữ liệu người dùng ra ngoài nếu chưa được phê duyệt.
- Secrets không được commit; dùng Windows Credential Manager hoặc giải pháp lưu trữ bí mật phù hợp sau khi được thiết kế.
- Logs phải tránh lưu token, cookie, thông tin cá nhân không cần thiết.

## VII. Change Discipline
- Kiểm tra git status và diff trước khi sửa.
- Không xóa hoặc ghi đè thay đổi chưa được xác nhận.
- Không tự push, merge, release, deploy hay thay đổi tài khoản/dữ liệu thật.
- Thực hiện task theo dependency, mỗi lần một task hoặc một nhóm task có ranh giới rõ.
- Sau mỗi thay đổi phải đồng bộ tài liệu, task status và dữ liệu dự án liên quan.

## VIII. Resource-aware Windows App
- MVP nhắm Windows desktop.
- Thiết kế giới hạn CPU/RAM/GPU và số Agent đồng thời.
- Multi-agent scheduler phải có admission control và giới hạn tài nguyên.
- Không khởi chạy nhiều Agent hơn cấu hình máy có thể đáp ứng.
