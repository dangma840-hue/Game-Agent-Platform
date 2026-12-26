# Dự án: Game Agent Platform

## 1. Tầm nhìn

Xây dựng ứng dụng Windows độc lập cho phép tạo, cấu hình, chạy, giám sát và đánh giá nhiều AI Agent chuyên biệt theo từng game. Mỗi game có Agent và Game Adapter riêng; nền tảng cung cấp runtime, quản lý vòng đời, quan sát, điều khiển, lưu kết quả và giao diện quản trị dùng chung.

Sản phẩm không liên quan đến Jarvis dưới bất kỳ hình thức kiến trúc, mã nguồn hay vận hành nào.

## 2. Người dùng mục tiêu và giá trị

Người vận hành livestream/game muốn:
- Chọn một game và Agent tương ứng.
- Cho Agent tự chơi hoặc hỗ trợ người chơi.
- Chạy một Agent hoặc nhiều Agent đồng thời, tùy năng lực máy và game.
- Quan sát trạng thái, tạm dừng, tiếp tục và dừng khẩn cấp.
- Lưu hồ sơ cấu hình và lịch sử hiệu suất.
- Mở rộng thêm Agent mới mà không viết lại Core.

## 3. Phạm vi sản phẩm

### In-scope
- Windows desktop application.
- Agent Manager và Agent Runtime.
- Plugin/Adapter contract cho từng game.
- Screen capture và perception pipeline.
- Input abstraction có giới hạn và kiểm soát.
- Decision Engine theo từng Agent.
- Single-agent mode và multi-agent mode.
- Session lifecycle, logs, metrics, replay/debug dữ liệu đã thu thập hợp lệ.
- Profiles, cấu hình, versioning và health monitoring.
- Hill Rush là Agent đầu tiên.
- LIVE event integration là khả năng mở rộng sau khi xác minh nguồn tích hợp hợp lệ.

### Out-of-scope ở giai đoạn đầu
- Jarvis integration hoặc dùng chung code với Jarvis.
- Hỗ trợ mọi game ngay từ phiên bản đầu.
- Tự động gửi quà, mua vật phẩm, thanh toán hoặc hành động tạo chi phí.
- Tự động đăng nội dung, spam chat hoặc thao túng tương tác.
- Vượt cơ chế bảo vệ, anti-cheat, DRM, CAPTCHA hay giới hạn truy cập.
- Cloud orchestration, mobile app và macOS app trong MVP.
- Machine learning tự huấn luyện phức tạp trước khi có dữ liệu đáng tin cậy.

## 4. Quyết định đã chốt

| Chủ đề | Quyết định |
|---|---|
| Sản phẩm | Ứng dụng riêng, độc lập Jarvis |
| Nền tảng đầu tiên | Windows desktop |
| Vận hành | Hỗ trợ single-agent và multi-agent |
| Kiến trúc | Shared Platform Core + Game-specific Agents |
| Agent đầu tiên | Hill Rush |
| Điều khiển | Hybrid: API/UI adapter nếu hợp lệ; nếu không, screen perception + input |
| Tự động hóa Hill Rush | Mục tiêu tự chơi và tự khởi tạo lượt mới trong phạm vi game cho phép |
| LIVE | Tích hợp sau, qua nguồn sự kiện được phép |
| Phát triển | Claude làm phần khó; ChatGPT làm Spec Kit/review/task dễ |

## 5. Định nghĩa chế độ chạy

### Single-agent mode
Một Agent được cấp quyền điều khiển phiên game mục tiêu. Đây là chế độ mặc định cho MVP và QA.

### Multi-agent mode
Nhiều Agent có thể chạy đồng thời nếu mỗi Agent có tài nguyên/phiên game riêng hoặc adapter chứng minh được tính an toàn. Không cho hai Agent cùng điều khiển một cửa sổ/phiên game trừ khi có cơ chế arbitration được thiết kế và kiểm thử rõ ràng.

## 6. Tiêu chí thành công MVP

- Ứng dụng Windows khởi chạy ổn định.
- Agent Manager hiển thị trạng thái Agent.
- Hill Rush Agent nhận diện được trạng thái màn hình cần thiết với độ tin cậy đo được.
- Agent thực hiện được vòng lặp quan sát → quyết định → hành động → xác minh.
- Có Pause, Stop và Emergency Stop hoạt động đáng tin cậy.
- Có thể hoàn tất một phiên thử nghiệm trong môi trường kiểm soát và ghi lại kết quả.
- Tự bắt đầu lượt mới chỉ khi game đang ở trạng thái hợp lệ, không lặp thao tác khi trạng thái chưa rõ.
- Multi-agent mode có kiểm soát tài nguyên và cô lập input.
- Lint, typecheck, unit/integration tests và build đều đạt.
- Không có hành động tốn tiền hoặc tương tác LIVE ngoài ý muốn.

## 7. Rủi ro và giả định

- Chưa xác minh Hill Rush cung cấp API/SDK chính thức. Không thiết kế dựa trên giả định đó.
- Khả năng nhận diện bằng hình ảnh phụ thuộc độ phân giải, giao diện, animation và thay đổi phiên bản game.
- Multi-agent có thể bị giới hạn bởi GPU/CPU/RAM và số cửa sổ/phiên game.
- Nguồn sự kiện TikTok LIVE và quyền truy cập phải được khảo sát riêng; không giả định có API phù hợp.
- Phải kiểm tra điều khoản sử dụng của game/nền tảng trước khi tự động hóa.
