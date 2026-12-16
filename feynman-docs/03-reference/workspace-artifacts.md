# [FEYN-01.3.2] Tham chiếu cấu trúc tệp gói và sổ tay học tập

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01.3.2
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Cấu trúc gói kỹ năng nguồn

### 1.1. Danh mục 29 tệp trong gói `feynman`

Gói kỹ năng nguồn tại `E:\Downloads\logmon\feynman\skills\feynman` chứa 29 tệp được sắp xếp thành một tầng tham chiếu từ `SKILL.md`:

```text
feynman/
├── SKILL.md                               # Tệp điều phối chính (68 dòng)
├── references/                            # 5 tệp hướng dẫn theo từng chặng
│   ├── 0-research.md                      # Phân loại 4 trục, khóa phạm vi, săn nguồn và tách A/B
│   ├── 1-first-principles.md              # Chốt nền tảng và 4 điểm kiểm tra tự suy luận
│   ├── 2-teach.md                         # Giảng cơ chế theo ràng buộc và tầng nền thích ứng
│   ├── 3-visual-tree.md                   # Trình dựng HTML, Mermaid dự phòng và gộp sổ tay
│   └── 4-feynman-check.md                 # Kiểm tra teach-back, bóc thuật ngữ và tình huống mới
└── assets/
    ├── problem-context.tpl.md             # Mẫu Phần A
    ├── reference-bundle.tpl.md            # Mẫu Phần B
    ├── tree-progress.tpl.md               # Mẫu sổ tay nguồn sự thật duy nhất
    └── visual-kit/                        # 20 tệp runtime biên dịch HTML và CSS
        ├── kit/                           # 17 tệp gồm render.mjs, flow.mjs, pele.mjs, kit.css
        └── plan/                          # 3 tệp kế thừa bởi kit/render.mjs (plan.css, plan.js, render.mjs)
```

### 1.2. Vị trí triển khai chuẩn trên Antigravity

| Phạm vi triển khai | Đường dẫn thư mục đích | Mức áp dụng |
| :--- | :--- | :--- |
| Toàn cục trên máy người dùng | `$env:USERPROFILE\.gemini\config\skills\feynman` | Có hiệu lực trên mọi workspace Antigravity |
| Riêng từng workspace | `<WORKSPACE_DIR>\.agents\skills\feynman` | Chỉ có hiệu lực bên trong workspace chứa thư mục `.agents` |

## 2. Cấu trúc thư mục học tập cho từng chủ đề

### 2.1. Sáu tệp được sinh trong `./feynman/topics/<slug>/`

Với mỗi chủ đề học tập (tên thư mục `<slug>` định dạng chữ thường ngăn cách bằng dấu gạch ngang), tối đa sáu tệp được tạo ra tại workspace đang làm việc:

| Tên tệp | Nguồn mẫu | Vai trò | Nội dung bị cấm |
| :--- | :--- | :--- | :--- |
| `00-problem-context.md` | `assets/problem-context.tpl.md` | Hồ sơ bài toán bốn trục, điều kiện nền, bối cảnh lịch sử, thất bại cũ, ràng buộc cứng và câu hỏi mở | Tên kiến trúc chuẩn, tên mô-đun, tên thuật toán giải pháp hoặc cách hệ thống đích giải quyết bài toán |
| `00-reference-bundle.md` | `assets/reference-bundle.tpl.md` | Triết lý thiết kế, quyết định `Forced` và `Frozen Accident`, nhánh chính/phụ, tầng nền thực thi và nguồn gốc | Không được đọc hoặc tiết lộ trước khi `01-my-design.md` tồn tại |
| `01-my-design.md` | Không dùng mẫu cứng | Axioms, bản chất bài toán, bảng lật giả định (`>= 5` dòng) và kiến trúc tối giản của người học | Không được viết sẵn hoặc điền hộ bởi agent |
| `tree-progress.md` | `assets/tree-progress.tpl.md` | Nguồn sự thật duy nhất ghi tiến độ, sơ đồ Mermaid, `Deferred Tracks`, ghi chú giảng dạy và lỗ hổng mở | Không để sót dấu giữ chỗ `{{...}}`; không chứa thuật ngữ Phần B khi đang ở `Scope Lock` hoặc `Prerequisite Gate` |
| `visual-tree.src.html` | Khung hợp đồng trong `references/3-visual-tree.md` | Mã nguồn HTML trước khi biên dịch | Không dùng thuộc tính `claim=` hoặc `data-if` của trang plan |
| `visual-tree.html` | Đầu ra của `render.mjs` | Trang HTML độc lập đã nhúng CSS, phông chữ, SVG và tập lệnh tương tác | Không tạo nếu biên dịch thất bại với mã thoát `1` |

## 3. Lược đồ trường dữ liệu trong `tree-progress.md`

### 3.1. Phần đầu quản lý trạng thái

| Trường tiêu đề | Giá trị hợp lệ | Thời điểm cập nhật |
| :--- | :--- | :--- |
| `Topic Slug` | `<slug>` chữ thường | Khi khởi tạo tệp |
| `Active Scope` | `[AWAITING_SLICE_SELECTION]` hoặc tên nhánh dọc đã khóa | Chặng 1 (`Scope Lock`) |
| `Deferred Tracks` | Danh sách `3–5` nhánh dọc kèm tóm tắt một dòng, hoặc `None` | Chặng 1, giữ nguyên khi gộp ở Chặng 3 |
| `Gate Overrides` | `None` hoặc thẻ `[USER-SKIPPED]` / `[AUTO-SELECTED]` | Khi người học yêu cầu bỏ qua chốt dừng |
| `Current Stage` | `Scope Lock`, `Research Complete`, `Prerequisite Gate`, `Teaching`, hoặc `Feynman Check` | Chuyển pha ở các chặng 1–5 |
| `Active Branch` | `None` hoặc tên nhánh đang học | Chặng 4–5 |

### 3.2. Năm phân mục nội dung cố định

1. **Mục `## 0. Domain Profile & Prerequisites (Spoiler-Free)`:** Chứa `Primary Constraint Axis`, `Grounding Substrate Class`, `Falsification Method`, `Required Prerequisites`, và `Helpful Prerequisites`.
2. **Mục `## 1. Knowledge Tree Map (Mermaid Fallback)`:** Chứa khối biểu đồ `flowchart TD` từ bài toán gốc tới triết lý, nhánh chính/phụ và tầng nền.
3. **Mục `## 2. Branch Progress`:** Bảng năm cột gồm `Branch`, `Tier` (`PREREQ`, `Primary`, `Secondary`), `Status`, `Grounding Layer Covered`, và `Last Checked`.
4. **Mục `## 3. Things I Don't Know (Active Gaps)`:** Danh sách đánh dấu `- [ ]` cho lỗ hổng chưa đóng và `- [x]` cho lỗ hổng đã đóng.
5. **Mục `## 4. Branch Teaching Notes, Socratic Probes & Verification Log`:** Lưu từng nhánh gồm `Constraint -> Trade-off -> Why It Survived`, `Design Classification`, `1-to-1 Analogy & Break Boundary`, `Grounding Layer Trace`, `Socratic Probes`, và `Feynman Check Result`.

## 4. Hợp đồng thẻ và lớp CSS của `visual-kit`

### 4.1. Bộ giao diện `data-register` hợp lệ

Thuộc tính `data-register` trên thẻ `<html>` nhận đúng một trong bốn giá trị được khai báo tại `FONTS` trong `render.mjs`:

| Giá trị | Nhóm phông chữ được nhúng | Ngữ cảnh áp dụng |
| :--- | :--- | :--- |
| `blueprint` | `IBM Plex Sans`, `IBM Plex Mono` | Kiến trúc, hệ thống, luồng dữ liệu trên lưới `24px` |
| `instrument` | `Geist`, `Geist Mono` | Số liệu đo đạc, trạng thái, bảng so sánh |
| `paper` | `Newsreader`, `Atkinson Hyperlegible Next`, `Atkinson Hyperlegible Mono` | Tài liệu khái niệm dạng bài viết dài |
| `editorial` | `Instrument Serif`, `Instrument Sans`, `JetBrains Mono` | Tường thuật phân tích |

### 4.2. Thành phần giao diện và thẻ tùy biến hợp lệ

- **Mốc nhúng bộ công cụ:** `<link rel="stylesheet" href="kit.css" data-ve-kit>` (chỉ xuất hiện một lần trong `<head>`).
- **Thẻ trạng thái hợp lệ trong `kit.css`:** `<span class="chip ok">`, `<span class="chip warn">`, `<span class="chip risk">` (lớp `.chip.info` không tồn tại trong `kit.css`).
- **Sơ đồ lưới `<ve-flow>`:** Bắt buộc có thuộc tính `label="..."`. Thẻ con `<ve-node>` dùng `at="col row"` theo chỉ số từ `1`, hỗ trợ `sub="..."`, `key`, `new`, `gone`, `data-ref="..."` và chỉ hỗ trợ `shape="db"` cho hình khối khác hình chữ nhật (thuộc tính `shape="queue"` không được hỗ trợ trong `flow.mjs`). Thẻ `<ve-edge>` dùng `from`, `to`, `label` tối đa `12` ký tự cùng cờ `hot`, `async`, `new`, `gone`.
- **Biểu đồ Mermaid nhúng ngoại tuyến:** `<pre class="mermaid" aria-label="...">` đặt bên trong `<div class="frame">` của thẻ `<figure>` có `<figcaption>`.
- **Thẻ dữ liệu bổ sung:** `<ve-bars>`, `<ve-waffle>`, `<ve-stack>` đặt trong `.kpi` hoặc `<figure>`; thuật ngữ liên kết chéo dùng `<span class="ve-ref" data-ref="id" tabindex="0">`.
