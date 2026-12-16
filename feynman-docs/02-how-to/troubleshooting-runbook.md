# [FEYN-01.2.1] Sổ tay xử lý sự cố

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01.2.1
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Điều kiện tiên quyết

Người vận hành cần có quyền đọc thư mục `./feynman/topics/<slug>/` trong workspace hiện hành, có quyền chạy PowerShell hoặc shell tương ứng để kiểm tra cài đặt, và nắm danh sách lệnh cùng mã thoát của `render.mjs` tại [tài liệu tham chiếu lệnh và định tuyến](../03-reference/commands-and-routing.md).

## 2. Cây quyết định chẩn đoán sự cố

Khi phiên học bị dừng bất thường, điều hướng sai chặng hoặc trình biên dịch HTML báo lỗi, nhánh sự cố được người vận hành đối chiếu theo cây quyết định sau để chọn đúng thao tác khắc phục:

```text
Sự cố xảy ra khi dùng kỹ năng /feynman
  |
  +--> Agent không kích hoạt quy trình hoặc trả lời tóm tắt một lượt
  |      +--> Thư mục cài đặt bị thiếu tại workspace hoặc toàn cục --> Cài đặt lại theo hướng dẫn triển khai
  |      +--> Câu hỏi mang tính định nghĩa ngắn hoặc sửa code         --> Gọi tường minh `/feynman <chủ đề>`
  |
  +--> Định tuyến nhầm chặng hoặc bỏ qua bước tự suy luận
  |      +--> Hội thoại quá dài hoặc vừa chạy `/compact`             --> Gửi `/feynman resume <slug>`
  |      +--> Tệp `01-my-design.md` bị thiếu hoặc bị chặn bởi Guard --> Hoàn tất Chặng 2 trước khi gọi `tree`/`check`
  |      +--> Có nhiều thư mục trong `./feynman/topics/`            --> Chỉ định tường minh `<slug>` trong lệnh
  |
  +--> Chặng 1 bị dừng vì nguồn web bị chặn `403` hoặc tường thu phí
  |      +--> Dán đoạn trích văn bản gốc hoặc chỉ định đường dẫn tài liệu cục bộ vào cuộc hội thoại
  |
  +--> Lệnh `render.mjs` báo lỗi hoặc môi trường thiếu Node.js
         +--> Thiếu `node` CLI                                      --> Dùng sơ đồ Mermaid trong `tree-progress.md`
         +--> Mã thoát `2` (thiếu tham số / sai hậu tố `.src.html`) --> Truyền đúng `<tên>.src.html` hoặc cờ `-o`
         +--> Mã thoát `1` (lỗi thẻ `✗` hoặc thiếu `playwright-core`)
                +--> Có dòng `✗` về thẻ `kit` / `aria-label`        --> Sửa `visual-tree.src.html` và biên dịch lại
                +--> Lỗi đến từ `look.mjs` thiếu trình duyệt        --> Chạy lại với cờ `--no-check`
```

## 3. Xử lý lỗi kích hoạt, định tuyến và nguồn tài liệu

### 3.1. Khắc phục khi agent không nhận lệnh hoặc lệch quy trình

- **Triệu chứng mất ngữ cảnh sau hội thoại dài hoặc `/compact`:** Khi ngữ cảnh hội thoại bị nén làm agent quên trạng thái đang học, lệnh `/feynman resume <slug>` được người học gửi lại nhằm buộc agent đọc lại `tree-progress.md` và khôi phục đúng chặng, ghi chú bài giảng, `Socratic Probes` cùng danh sách lỗ hổng mở.
- **Triệu chứng bị từ chối khi gọi `/feynman tree` hoặc `/feynman check`:** Khi tệp `01-my-design.md` chưa được tạo, yêu cầu mở bản đồ hoặc kiểm tra nhánh bị agent chặn lại bởi hàng rào `Spoiler Guard` và chuyển hướng về Chặng 2; người học cần hoàn thành các điểm kiểm tra suy luận gốc hoặc gửi yêu cầu bỏ qua tường minh nếu muốn gắn thẻ `[USER-SKIPPED]`.
- **Triệu chứng nhiều chủ đề gây nhập nhằng:** Khi `./feynman/topics/` chứa nhiều hơn một thư mục `<slug>` cùng khớp hoặc không chỉ định chủ đề khi gọi `resume`, `tree`, `check`, agent sẽ liệt kê danh sách `<slug>` và chờ người học xác nhận một tên duy nhất thay vì tự đoán.

### 3.2. Khắc phục khi thiếu nguồn gốc hoặc bị chặn truy cập

Khi trình thu thập nguồn ở Chặng 1 gặp mã `403`, tường thu phí hoặc thu được ít hơn hai nguồn gốc đáng tin cậy, URL bị lỗi được agent thông báo trực diện; đoạn trích văn bản từ đặc tả gốc hoặc đường dẫn tệp tài liệu đã tải về workspace được người học cung cấp lại để agent tiếp tục phân tách Phần A và Phần B.

## 4. Xử lý lỗi biên dịch `render.mjs` và thiếu Node.js

### 4.1. Bảng ánh xạ lỗi thực thi của `render.mjs`

| Dấu hiệu đầu ra | Nguyên nhân gốc | Thao tác xử lý của người vận hành | Kết quả đạt được |
| :--- | :--- | :--- | :--- |
| Lỗi không tìm thấy lệnh `node` | Máy trạm chưa cài đặt Node.js | Chuyển sang đọc khối sơ đồ Mermaid tại mục `## 1.` trong `./feynman/topics/<slug>/tree-progress.md` | Agent chuyển `Current Stage` sang `Teaching` mà không kẹt lại Chặng 3 |
| Mã thoát `2` kèm thông báo thiếu `.src.html` | Đường dẫn đầu vào không kết thúc bằng `.src.html` và thiếu `-o` | Đổi tên tệp nguồn thành `visual-tree.src.html` hoặc bổ sung cờ `-o ./feynman/topics/<slug>/visual-tree.html` | Tham số dòng lệnh được `render.mjs` chấp nhận để bắt đầu phân tích |
| Dòng lỗi `✗` thiếu `<link data-ve-kit>` hoặc sai `data-register` | Tệp nguồn thiếu thẻ móc bộ công cụ hoặc dùng tên giao diện ngoài bốn giá trị hợp lệ | Bổ sung `<link rel="stylesheet" href="kit.css" data-ve-kit>` trong `<head>` và chọn một trong bốn giá trị tại [tham chiếu tệp gói](../03-reference/workspace-artifacts.md) | Bộ công cụ được nhúng nội tuyến và tạo tệp `visual-tree.html` thành công |
| Dòng lỗi `✗` về `claim=`, `data-if`, hoặc `aria-label` | Sử dụng thuộc tính dành riêng cho `plan` trên trang `kit` hoặc thiếu `aria-label` trên `<pre class="mermaid">` | Xóa thuộc tính `claim`/`data-if`, đổi thành `data-ref`, và bổ sung `aria-label="..."` | Kiểm tra cấu trúc tĩnh của `render.mjs` đạt không lỗi |
| Dòng lỗi từ `look.mjs` về trình duyệt headless | Môi trường thiếu gói `playwright-core` để kiểm tra hình ảnh | Chạy lại lệnh biên dịch kèm cờ `--no-check` | Tệp `visual-tree.html` được xuất ra sạch sẽ cùng báo cáo số phần tử |
| Thẻ `<ve-node shape="queue">` hoặc `.chip.info` không hiển thị đúng | Thuộc tính không tồn tại trong `flow.mjs` và `kit.css` | Đổi về `shape="db"` cho khối lưu trữ và dùng `.chip.ok`, `.chip.warn` hoặc `.chip.risk` | Giao diện HTML hiển thị đúng hình khối và màu trạng thái |

### 4.2. Lệnh kiểm chứng sau khi sửa `visual-tree.src.html`

Sau khi chỉnh sửa tệp nguồn HTML, lệnh kiểm tra tĩnh được người vận hành thực thi từ thư mục gốc workspace nhằm xác nhận không còn lỗi `✗` trước khi xuất tệp:

```powershell
node "<skill-root>/assets/visual-kit/kit/render.mjs" "./feynman/topics/<slug>/visual-tree.src.html" --lint
```
