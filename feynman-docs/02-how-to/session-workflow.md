# [FEYN-01.2.3] Cách điều hành phiên học và chọn nhánh nền tảng

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01.2.3
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Điều kiện tiên quyết

Gói kỹ năng `/feynman` phải đã được cài đặt vào môi trường Antigravity (theo [hướng dẫn cài đặt và đồng bộ](install-and-deploy.md)), và người học cần nắm cấu trúc lệnh tại [tài liệu tham chiếu lệnh và định tuyến](../03-reference/commands-and-routing.md).

## 2. Điều phối lệnh giữa các lượt trong hội thoại và khi mở phiên mới

### 2.1. Trong cùng một phiên hội thoại đang mở

Sau khi lệnh `/feynman <chủ đề>` được gọi một lần ở đầu cuộc trò chuyện, quy trình của kỹ năng đã được nạp vào ngữ cảnh để agent tự điều hướng qua từng chốt dừng và từng chặng. Người học chỉ nhắn câu trả lời thông thường (chọn nhánh dọc, trả lời tự đánh giá `1` hoặc `2`, trả lời bốn điểm kiểm tra, hoặc tự giảng lại cơ chế) mà **không cần gõ lặp lại `/feynman`** ở mỗi lượt.

Lệnh phụ chỉ được người học gọi lại giữa chừng trong cùng hội thoại khi rơi vào một trong ba tình huống sau:

1. **Chủ động dựng hoặc cập nhật bản đồ cây:** Gọi `/feynman tree` sau khi đã có `01-my-design.md`.
2. **Kiểm tra trực tiếp một nhánh xác định:** Gọi `/feynman check <tên nhánh>` để thực hiện vòng teach-back ngay trên nhánh đó.
3. **Khôi phục kỷ luật quy trình sau hội thoại dài hoặc `/compact`:** Gọi `/feynman resume` để agent đọc lại `tree-progress.md` và kéo trạng thái về đúng chặng đang dở.

### 2.2. Khi mở một hội thoại mới hoặc học tiếp nhiều ngày

Khi một cuộc trò chuyện mới được mở lại ở ngày khác, lệnh `/feynman resume` (hoặc `/feynman resume <slug>` nếu có nhiều chủ đề) được người học gọi một lần duy nhất ở đầu phiên để agent nạp `tree-progress.md`, khôi phục ghi chú bài giảng, `Socratic Probes`, lỗ hổng mở và tiếp tục đúng chốt dừng trước đó mà không lặp lại phần đã qua.

## 3. Chọn phương án `1` hay `2` tại chốt điều kiện nền

Tại điểm dừng Chặng 2, khi agent chỉ ra các kiến thức nhóm bắt buộc còn thiếu và hỏi chọn giữa bài giảng ngắn `1` hay nhánh `[PREREQ]` số `2`, quyết định được người học xác định bằng ma trận ba tiêu chí trong mười giây dưới đây:

| Tiêu chí tự đánh giá | Chọn phương án `1` | Chọn phương án `2` |
| :--- | :--- | :--- |
| Độ rộng của kiến thức thiếu | Một khái niệm đơn lẻ, giải thích gọn bằng một ví dụ | Cả một mảng lớn gồm nhiều cơ chế đan xen |
| Mức độ quen thuộc của người học | Đã từng nghe hoặc dùng qua, chỉ còn mơ hồ ranh giới | Mới hoàn toàn, chưa hình dung được cơ chế vận hành |
| Mức độ phụ thuộc ở các nhánh sau | Chỉ cần trực giác đúng để tránh suy luận lệch ở Chặng 2 | Là nền móng bắt buộc để truy vết tầng thực thi và kiểm tra Chặng 5 ở nhiều nhánh |

Nếu từ **hai tiêu chí trở lên** rơi vào cột phương án `2` — hoặc đang thiếu đồng thời từ hai mục bắt buộc trở lên — phương án `2` được chọn để chèn nhánh `[PREREQ]` vào đầu `tree-progress.md` nhằm học và kiểm chứng riêng trước khi sang nhánh chính. Trong các trường hợp còn lại (chỉ thiếu một khái niệm nhỏ như phân biệt kế thừa và kết hợp thành phần, hoặc quên sự khác biệt giữa trung bình và `p99`), phương án `1` được chọn để giữ mạch suy luận liên tục.

Khi người học còn phân vân, phương án `1` có thể được chọn thử trước; nếu sau bài giảng ngắn mà vẫn chưa tự giải thích lại được bản chất, người học chỉ cần yêu cầu agent chuyển phần đó sang nhánh `[PREREQ]` để ghi nhận vào sổ tay.

## 4. Xử lý khi nhiều chủ đề cùng tồn tại hoặc muốn vượt chốt chủ động

### 4.1. Chọn đúng chủ đề khi `resume`, `tree` hoặc `check`

Khi `./feynman/topics/` chỉ lưu một chủ đề, tên `<topic>` được lược bỏ để agent tự nhận diện. Khi tồn tại từ hai chủ đề trở lên và lệnh thiếu `<topic>`, danh sách `<slug>` ứng viên được agent liệt kê để người học chọn tường minh một tên hoặc gọi lại kèm `<slug>` đầy đủ (ví dụ `/feynman resume consistent-hashing`).

### 4.2. Ghi đè chốt dừng có kiểm soát

Các điểm dừng tại `Scope Lock`, `Prerequisite Gate` và `01-my-design.md` luôn được agent giữ ở trạng thái khóa mặc định; ngay cả lời nhắc mở đầu có nêu trước việc dựng cây kiến thức cũng không làm chốt dừng bị bỏ qua. Nếu người học chủ đích muốn agent chọn hộ nhánh hoặc phác thảo khởi điểm thay vì tự làm từ đầu, yêu cầu bỏ qua phải được nêu tường minh trong tin nhắn để agent gắn thẻ `[AUTO-SELECTED]` hoặc `[USER-SKIPPED]` vào mục `Gate Overrides` của `tree-progress.md`. Để hiểu lý do cơ chế này được thiết kế như vậy, xem [tài liệu giải thích triết lý thiết kế](../04-explanation/design-philosophy.md).

## 5. Vận dụng quy trình bên ngoài Antigravity

Khi học trên các nền tảng web không có hệ thống tệp cục bộ và không có Node.js, quy trình vẫn được áp dụng bằng cách điều chỉnh nơi lưu trữ trạng thái:

- **Trên Gemini Web (`Gems` + `Canvas`):** Toàn bộ tệp trong `skills/feynman/` được nạp vào mục kiến thức của `Gem`; bảng `tree-progress.md` và bản xem trước HTML được chuyển hướng lưu trên `Gemini Canvas`, kèm chỉ thị cấm mở kiến trúc chuẩn trước khi người học nộp thiết kế tự suy luận.
- **Trên NotebookLM:** Bộ tài liệu gốc (RFC, đặc tả OCSF, sách hệ thống) được tải lên làm kho trích dẫn sạch; khung chỉ dẫn tùy biến được cấu hình để yêu cầu kiểm tra nền tảng trước, giảng theo `Constraint -> Trade-off -> Why It Survived`, hỏi Socratic và chạy vòng kiểm tra bóc thuật ngữ.
