# [FEYN-01.1] Thực hành khởi chạy phiên học đầu tiên

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01.1
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Điều kiện tiên quyết

Máy trạm cần cài sẵn PowerShell 5.1 trở lên, Node.js phiên bản `20` trở lên, trình soạn thảo Antigravity đã kích hoạt hỗ trợ kỹ năng, và thư mục nguồn `E:\Downloads\logmon\feynman\skills\feynman` hiện hữu trên ổ đĩa.

---

Trong bài hướng dẫn này, chúng ta sẽ cài đặt gói kỹ năng `feynman` vào một workspace sạch, khởi tạo một phiên học cho chủ đề `Write-Ahead Logging` qua bước tự suy luận nguyên lý gốc và biên dịch bản đồ cây kiến thức ra tệp `visual-tree.html`.

## 2. Cài đặt gói kỹ năng vào workspace

Chúng ta mở PowerShell tại thư mục workspace thực hành (kí hiệu là `<WORKSPACE_DIR>`) và sao chép trọn bộ `29` tệp nguồn vào `.agents\skills\feynman`:

```powershell
New-Item -ItemType Directory -Force -Path ".\.agents\skills" | Out-Null
Copy-Item -Recurse -Force "E:\Downloads\logmon\feynman\skills\feynman" ".\.agents\skills\feynman"
(Get-ChildItem -Path ".\.agents\skills\feynman" -Recurse -File).Count
```

Đầu ra hiển thị chính xác số `29`, chứng tỏ toàn bộ bộ điều phối, năm hướng dẫn chặng, ba mẫu tệp và hai mươi tệp runtime trực quan đã được chép vào đúng vị trí của workspace.

## 3. Khởi tạo phiên nghiên cứu và chốt điều kiện nền

Chúng ta mở workspace `<WORKSPACE_DIR>` trong Antigravity và gửi một lệnh duy nhất cho agent:

```text
/feynman write-ahead-logging
```

Do `Write-Ahead Logging` là một cơ chế lưu trữ hẹp nên bước khóa phạm vi được bỏ qua và hai tệp Phần A cùng Phần B được agent khởi tạo sau khi thu thập nguồn gốc. Kết thúc lượt phản hồi đầu tiên, chúng ta sẽ thấy cấu trúc tệp sau đã xuất hiện trong workspace:

```text
./feynman/topics/write-ahead-logging/
├── 00-problem-context.md
├── 00-reference-bundle.md
└── tree-progress.md
```

Hãy chú ý rằng `tree-progress.md` đang giữ trạng thái `Current Stage: Prerequisite Gate`, `00-reference-bundle.md` chưa bị agent tiết lộ và agent dừng lại hỏi chúng ta đã vững phần kiến thức nền nào. Chúng ta dùng cách tách Phần A và Phần B này để tự đối mặt với ràng buộc gốc trước khi xem đáp án; xem thêm [bài giải thích thiết kế chống lộ đáp án](../04-explanation/design-philosophy.md).

Chúng ta trả lời ngay trong cùng hội thoại để xác nhận đã nắm cơ chế ghi tệp tuần tự trên đĩa và bước vào vòng suy luận bốn bước. Qua từng lượt hỏi đáp, bốn khối nội dung gồm tối thiểu ba tiên đề, bản chất bài toán, bảng lật ít nhất năm giả định và kiến trúc tối giản của chính chúng ta được agent tổng hợp để lưu vào `./feynman/topics/write-ahead-logging/01-my-design.md`.

## 4. Dựng bản đồ cây kiến thức và kiểm chứng bằng `render.mjs`

Ngay sau khi `01-my-design.md` được ghi, tệp `00-reference-bundle.md` được agent mở khóa nhằm tạo bảng đối chiếu giữa thiết kế tự suy luận với kiến trúc chuẩn, gộp cây nhánh vào `tree-progress.md` và sinh mã nguồn `visual-tree.src.html`.

Để kiểm chứng độc lập tệp HTML nguồn không chứa lỗi cấu trúc, chúng ta chạy lệnh kiểm tra tĩnh bằng `node` ngay tại thư mục gốc workspace:

```powershell
node ".\.agents\skills\feynman\assets\visual-kit\kit\render.mjs" ".\feynman\topics\write-ahead-logging\visual-tree.src.html" --lint
```

Đầu ra kỳ vọng xác nhận bộ công cụ được nhúng sạch với số lượng phần tử hợp lệ:

```text
✓ kit inlined
  Page: 2 figures · 1 flow · 39 prose words outside figures
```

Tiếp theo, chúng ta biên dịch tệp nguồn thành trang HTML hoàn chỉnh bằng lệnh truyền cờ `--no-check`:

```powershell
node ".\.agents\skills\feynman\assets\visual-kit\kit\render.mjs" ".\feynman\topics\write-ahead-logging\visual-tree.src.html" --no-check
```

Đầu ra xác nhận đường dẫn tệp `visual-tree.html` đã được tạo ra:

```text
✓ <WORKSPACE_DIR>\feynman\topics\write-ahead-logging\visual-tree.html  kit inlined
  Page: 2 figures · 1 flow · 39 prose words outside figures
```

Khi mở `visual-tree.html` trên trình duyệt, chúng ta sẽ thấy ba khu vực gồm sơ đồ cây phân tầng kiến thức, bảng đối chiếu thiết kế và sơ đồ luồng xuống tầng nền. Từ đây, chúng ta tiếp tục nhắn trả lời bình thường để bước vào lượt giảng nhánh đầu tiên và vòng kiểm tra Teach-back.
