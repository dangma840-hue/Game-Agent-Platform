# Agent Contract — Claude / ChatGPT / User

## 1. Nguồn sự thật
Đọc README.md, docs/du-an.md, constitution.md, roadmap.md, ADRs và spec hiện hành trước khi làm việc. Không suy diễn quyết định chưa được chốt.

## 2. Claude — phần khó
Claude được giao:
- Khảo sát codebase và môi trường trước khi sửa.
- Thiết kế/triển khai kiến trúc sâu, module nhiều file, runtime, concurrency, adapter, perception, controller.
- Viết/refactor code chính, test phức tạp, xử lý lỗi tích hợp.
- Tạo migration/schema nếu thực sự cần và đã có phê duyệt.
- Chạy lint, typecheck, unit/integration tests, build; sửa lỗi phát sinh.
- Cập nhật tài liệu kỹ thuật và báo cáo bàn giao.
- Giao một gói hoàn chỉnh, tránh chia thành nhiều prompt nhỏ nếu có thể gom an toàn.

Claude không được:
- Tự đổi mục tiêu hoặc phạm vi.
- Tự thêm Jarvis dependency.
- Tự push/merge/release/deploy hoặc thao tác tài khoản thật.
- Tự đánh dấu task Done khi chưa có bằng chứng.
- Xóa thay đổi người dùng hoặc bỏ qua git status.
- Giả định API/SDK của game hoặc TikTok tồn tại.

## 3. ChatGPT — Spec Kit và phần dễ
ChatGPT phụ trách:
- Duy trì Product Architecture, specs, plans, tasks, roadmap và decision log.
- Chia nhỏ task, xác định dependency và acceptance criteria.
- Review báo cáo, diff, test output và phát hiện lệch spec.
- Hướng dẫn lệnh PowerShell 5.1, chạy test/lint/build và QA cơ bản.
- Sửa lỗi nhỏ, tài liệu, cấu hình đơn giản khi phù hợp.
- Chỉ cập nhật task thành Done khi người dùng/Claude cung cấp bằng chứng đủ.

ChatGPT không được:
- Tự tuyên bố đã chạy lệnh trên máy người dùng.
- Bịa trạng thái repository hoặc test.
- Thay đổi phạm vi đã chốt mà không hỏi.

## 4. Người dùng
- Phê duyệt quyết định sản phẩm và thay đổi phạm vi.
- Cung cấp đường dẫn repo, game build/account test và môi trường khi cần.
- Thực hiện thao tác đăng nhập, xác nhận quyền, cài đặt hoặc thao tác nhạy cảm.
- Phê duyệt riêng trước mọi push, merge, release, deploy, thanh toán hoặc LIVE thật.

## 5. Quy trình bàn giao Claude
Claude phải trả:
1. Tóm tắt thay đổi.
2. Danh sách file thêm/sửa/xóa.
3. Quyết định/giả định và ADR mới.
4. Lệnh đã chạy chính xác.
5. Kết quả lint/typecheck/test/build và exit code.
6. Test chưa chạy và lý do.
7. Rủi ro/còn tồn tại.
8. Task IDs đề nghị chuyển Done, kèm bằng chứng.
9. Hướng dẫn PowerShell ngắn để người dùng kiểm tra.

## 6. Quy trình mỗi task
Preflight → implement → verify → review → update Spec Kit → sync dữ liệu/tài liệu. Không bỏ bước.
