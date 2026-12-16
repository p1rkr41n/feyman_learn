# [FEYN-01.3.1] Tham chiếu lệnh và định tuyến trạng thái

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01.3.1
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Quy ước đầu vào và điều kiện kích hoạt

### 1.1. Bảng đầu vào của bộ điều phối

Các tham số đầu vào được bộ điều phối tại `SKILL.md` tiếp nhận và phân giải theo quy tắc sau:

| Mức độ | Đầu vào | Quy tắc phân giải |
| :--- | :--- | :--- |
| Bắt buộc | Từ khóa chủ đề hoặc đích lệnh phụ | Một câu hỏi tập trung được agent đặt ra nếu thiếu đầu vào. Khi `<topic>` bị lược bỏ ở lệnh `resume`, `tree` hoặc `check`, định danh `<slug>` được tự động nhận diện nếu `./feynman/topics/` chỉ chứa một chủ đề duy nhất hoặc một chủ đề khớp `<branch>`; nếu nhiều chủ đề tồn tại hoặc cùng khớp, danh sách định danh ứng viên được liệt kê để người học chọn thay vì suy đoán. |
| Tùy chọn | Lệnh phụ `resume`, `research`, `tree`, `check` | Chế độ mặc định được định tuyến theo bảng trạng thái tệp tại mục `2.1.`. |
| Tùy chọn | Ngôn ngữ phản hồi | Ngôn ngữ phản hồi được agent đồng bộ theo ngôn ngữ hội thoại hiện hành của người học. |

### 1.2. Ngữ cảnh kích hoạt và phạm vi loại trừ

- **Cụm từ kích hoạt hợp lệ:** `/feynman`, `"teach me X"`, `"master X"`, `"learn X from first principles"`, `"learn X from scratch"`, `"study X deeply"`, `"guide me through learning X"`, hoặc yêu cầu `"teach-back"`.
- **Ngữ cảnh bị loại trừ:** định nghĩa ngắn một dòng, câu hỏi giải thích một lượt duy nhất, thay đổi mã nguồn sản phẩm không phục vụ học tập, và yêu cầu tóm tắt thụ động khi người học từ chối kiểm chứng chủ động.

## 2. Lệnh `/feynman` và bảng định tuyến trạng thái

### 2.1. Bảng ánh xạ lệnh sang chặng thực thi

Trước khi nạp tài liệu hướng dẫn, thư mục `./feynman/topics/<slug>/` được bộ điều phối kiểm tra nhằm chỉ nạp đúng một tệp hướng dẫn tương ứng trong `references/`:

| Lệnh | Điều kiện tệp trong `./feynman/topics/<slug>/` | Chặng được định tuyến | Tệp hướng dẫn được nạp |
| :--- | :--- | :--- | :--- |
| `/feynman <topic>` | `00-problem-context.md` chưa tồn tại (hoặc `tree-progress.md` đang giữ `Current Stage: Scope Lock`) | Chặng 1 (`Stage 1`) | `references/0-research.md` |
| `/feynman <topic>` | `00-problem-context.md` đã tồn tại và `01-my-design.md` chưa tồn tại | Chặng 2 (`Stage 2`) | `references/1-first-principles.md` |
| `/feynman <topic>` | `01-my-design.md` đã tồn tại và danh sách nhánh chuẩn chưa được điền trong `tree-progress.md` (hoặc `visual-tree.html` chưa tồn tại khi Node.js khả dụng và `Current Stage` chưa là `Teaching` hoặc `Feynman Check`) | Chặng 3 (`Stage 3`) | `references/3-visual-tree.md` |
| `/feynman <topic>` | Các điều kiện trên đã thỏa mãn | Chặng 4–5 (`Stage 4–5`) trên nhánh `[IN_PROGRESS]` hoặc nhánh `[PENDING]` kế tiếp | `references/2-teach.md` hoặc `references/4-feynman-check.md` |
| `/feynman resume [topic]` | `tree-progress.md` và các tệp chủ đề được kiểm tra theo đúng các điều kiện định tuyến ở trên | Chặng tương ứng trạng thái đã lưu (không bỏ qua `Scope Lock`, `Prerequisite Gate` hoặc `Spoiler Guard`) | Tệp hướng dẫn tương ứng chặng được khôi phục |
| `/feynman research <topic>` | Bất kỳ trạng thái đầu vào nào | Chỉ Chặng 1 (`Stage 1`), dừng tại `Scope Lock` nếu rộng hoặc sau khi ghi Phần A và Phần B | `references/0-research.md` |
| `/feynman tree [topic]` | `01-my-design.md` chưa tồn tại và chưa có thẻ ghi đè tường minh | Chặng 2 (`Stage 2`) để thực thi `Spoiler Guard` | `references/1-first-principles.md` |
| `/feynman tree [topic]` | `01-my-design.md` đã tồn tại hoặc có thẻ ghi đè tường minh | Chặng 3 (`Stage 3`) | `references/3-visual-tree.md` |
| `/feynman check [topic] <branch>` | `01-my-design.md` chưa tồn tại và chưa có thẻ ghi đè tường minh | Chặng 2 (`Stage 2`) để thực thi `Spoiler Guard` | `references/1-first-principles.md` |
| `/feynman check [topic] <branch>` | `01-my-design.md` đã tồn tại hoặc có thẻ ghi đè tường minh | Chặng 5 (`Stage 5`) trên `<branch>` | `references/4-feynman-check.md` |

## 3. Điểm dừng cứng, thẻ ghi đè và nhãn trạng thái

### 3.1. Điểm dừng cứng mặc định

Quá trình thực thi bị dừng bởi bộ điều phối tại ba chốt mặc định cho tới khi người học phản hồi:

1. **Chốt khóa phạm vi (`Scope Lock`):** Áp dụng khi chủ đề thuộc nhóm tổng hợp rộng; `tree-progress.md` được khởi tạo với `Current Stage: Scope Lock` và `3–5` nhánh dọc trong `Deferred Tracks`.
2. **Chốt điều kiện nền (`Prerequisite Gate`):** Áp dụng ở đầu Chặng 2; danh sách kiến thức nền từ `00-problem-context.md` và một câu hỏi tự đánh giá được trình bày trước khi mở vòng suy luận.
3. **Chốt bảo vệ tệp thiết kế (`01-my-design.md`):** Tệp `01-my-design.md` chỉ được ghi từ câu trả lời của người học qua bốn điểm kiểm tra; các lời nhắc mở đầu có nêu trước chặng sau không được xem là yêu cầu bỏ qua chốt.

### 3.2. Ký hiệu trạng thái và thẻ ghi đè

| Ký hiệu | Vị trí lưu | Ý nghĩa trạng thái |
| :--- | :--- | :--- |
| `[PREREQ]` | Bảng tiến độ trong `tree-progress.md` | Nhánh kiến thức nền được chèn vào đầu bảng khi người học thiếu điều kiện bắt buộc |
| `[PENDING]` | Bảng tiến độ trong `tree-progress.md` | Nhánh chưa được giảng hoặc chưa bắt đầu kiểm chứng |
| `[IN_PROGRESS]` | Bảng tiến độ trong `tree-progress.md` | Nhánh đang được giảng hoặc đang trong vòng kiểm tra |
| `[DONE]` | Bảng tiến độ trong `tree-progress.md` | Nhánh đã vượt qua đủ bốn tiêu chí kiểm tra ở Chặng 5 |
| `[USER-SKIPPED]` | Mục `Gate Overrides` trong `tree-progress.md` (và `01-my-design.md` nếu bỏ qua) | Người học đã yêu cầu tường minh việc bỏ qua một chốt dừng |
| `[AUTO-SELECTED]` | Mục `Gate Overrides` và `Active Scope` trong `tree-progress.md` | Người học đã yêu cầu tường minh việc agent tự chọn một nhánh |

Để hiểu lý do thiết kế đằng sau cơ chế tách Phần A/B và các chốt dừng, tham chiếu [tài liệu giải thích thiết kế](../04-explanation/design-philosophy.md). Đối với kịch bản vận hành chọn giữa bước học ngắn và nhánh `[PREREQ]`, tham chiếu [hướng dẫn điều hành phiên học](../02-how-to/session-workflow.md).

## 4. Giao diện dòng lệnh `render.mjs`

### 4.1. Cú pháp thực thi

Trình biên dịch HTML trực quan nằm tại `<skill-root>/assets/visual-kit/kit/render.mjs` kế thừa quy ước đường dẫn từ thư mục gốc workspace:

```text
node "<skill-root>/assets/visual-kit/kit/render.mjs" <page.src.html> [-o <page.html>] [--root <repo>] [--lint] [--open] [--no-check]
```

### 4.2. Tham số, cờ tùy chọn và mã thoát

| Thành phần | Chức năng | Giá trị mặc định / Điều kiện |
| :--- | :--- | :--- |
| `<page.src.html>` | Tệp nguồn đầu vào | Bắt buộc đặt hậu tố `.src.html` hoặc `.src.htm` nếu không truyền `-o` |
| `-o <page.html>` | Đường dẫn tệp HTML đầu ra | Suy diễn bằng cách bỏ `.src` trước `.html` nếu lược bỏ `-o` |
| `--root <repo>` | Thư mục gốc để nạp mô hình cho `<ve-flow>` | Thư mục làm việc hiện hành (`process.cwd()`) |
| `--lint` | Kiểm tra hợp lệ cấu trúc mà không ghi tệp đầu ra | Trả về báo cáo số `figure`, thẻ dữ liệu, luồng và từ |
| `--open` | Mở tệp đầu ra bằng trình mặc định của hệ điều hành sau khi ghi | Không bật nếu không truyền cờ |
| `--no-check` | Bỏ qua bước kiểm tra trình duyệt headless tại `look.mjs` | Hữu ích khi môi trường thiếu `playwright-core` |

| Mã thoát | Điều kiện xảy ra |
| :--- | :--- |
| `0` | Biên dịch thành công và không phát hiện lỗi bố cục |
| `1` | Tồn tại lỗi phân tích HTML/thẻ bộ công cụ hoặc phát hiện lỗi hiển thị qua `look.mjs` |
| `2` | Thiếu đường dẫn đầu vào hoặc tên tệp đầu vào thiếu `.src.html` khi không có `-o` và `--lint` |
