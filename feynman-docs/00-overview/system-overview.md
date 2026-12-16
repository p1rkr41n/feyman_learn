# [FEYN-01.0] Tổng quan hệ thống kỹ năng feynman

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01.0
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Thành phần vận hành của hệ thống

Hệ thống kỹ năng `feynman` được đóng gói thành `29` tệp chạy hoàn toàn từ thư mục kỹ năng mà không cần dịch vụ nền hay cơ sở dữ liệu ngoài:

- **Bộ điều phối trạng thái (`SKILL.md`):** Tiếp nhận lệnh `/feynman`, kiểm tra trạng thái thực tế trong `./feynman/topics/<slug>/` và nạp duy nhất một tệp hướng dẫn chặng đang cần.
- **Năm hướng dẫn thực thi (`references/0..4*.md`):** Quy định luật phân loại bốn trục, chốt dừng cứng, cấu trúc giảng cơ chế, hợp đồng HTML trực quan và vòng kiểm tra Teach-back.
- **Ba mẫu khởi tạo (`assets/*.tpl.md`):** Chuẩn hóa tệp Phần A (`00-problem-context.md`), tệp Phần B (`00-reference-bundle.md`) và sổ tay nguồn sự thật duy nhất (`tree-progress.md`).
- **Trình biên dịch trực quan (`assets/visual-kit/kit/render.mjs`):** Chạy trên Node.js để nhúng CSS, phông chữ, biểu đồ Mermaid và sơ đồ `<ve-flow>` từ `visual-tree.src.html` thành một tệp `visual-tree.html` độc lập.

## 2. Luồng vòng đời năm chặng và các tệp tạo sinh

Toàn bộ phiên học được dẫn dắt qua năm chặng tuần tự kèm các chốt dừng cứng mặc định và hàng rào bảo vệ đáp án theo luồng dữ liệu sau:

```text
  Lệnh /feynman <chủ đề>
         |
         v
  [Chặng 1] Phân loại 4 trục & Khóa phạm vi (references/0-research.md)
         |   -- Chủ đề rộng? --> DỪNG: Scope Lock (ghi Deferred Tracks vào tree-progress.md)
         v
  Ghi tách biệt:  00-problem-context.md (Phần A)  |  00-reference-bundle.md (Phần B - Khóa)
         |
         v
  [Chặng 2] Chốt điều kiện nền -> 4 bước suy luận (references/1-first-principles.md)
         |   -- DỪNG: Prerequisite Gate (chọn 1: học ngắn hoặc 2: nhánh [PREREQ])
         |   -- Người học tự suy luận --> lưu 01-my-design.md
         v
  [Chặng 3] Mở khóa Phần B & Dựng bản đồ cây (references/3-visual-tree.md)
         |   -- Gộp tree-progress.md + biên dịch render.mjs -> visual-tree.html
         v
  [Chặng 4 -> 5] Giảng cơ chế & Kiểm tra Teach-back (2-teach.md -> 4-feynman-check.md)
         |   -- Lưu tóm tắt, Socratic Probes & Things I Don't Know vào tree-progress.md
         +--> Đánh dấu [DONE] khi đạt 4 tiêu chí -> Chuyển sang nhánh kế tiếp
```

## 3. Lộ trình tiếp cận bộ tài liệu

Để cài đặt và vận hành phiên học đầu tiên theo một tuyến thẳng, [bài thực hành khởi chạy phiên học đầu tiên](../01-tutorials/quickstart.md) được người mới sử dụng làm điểm xuất phát. Toàn bộ cú pháp lệnh, điều kiện định tuyến và lược đồ tệp được tra cứu tại [tài liệu tham chiếu lệnh và định tuyến](../03-reference/commands-and-routing.md), trong khi cơ sở thiết kế đằng sau cơ chế tách Phần A/B và phân loại bốn trục được trình bày tại [bài giải thích triết lý thiết kế](../04-explanation/design-philosophy.md).
