# Hướng Dẫn Sử Dụng Skill `/feynman`

Skill **`feynman`** giúp bạn học sâu bất kỳ chủ đề kỹ thuật hoặc khái niệm nào từ **1 từ khóa duy nhất** cho đến khi **hiểu tận gốc, nắm rõ cây kiến thức (cành chính/phụ + tương tác hệ điều hành) và tự giảng lại được không lỗ hổng**.

---

## 1. Cài đặt & Kích hoạt

Skill nằm tại thư mục:
```text
E:\Downloads\logmon\feynman\skills\feynman\
```

Để AI Agent (Antigravity, Claude Code, Cursor, v.v.) nhận diện và chạy lệnh `/feynman`, copy thư mục `feynman` vào thư mục skills của dự án hoặc global:

- **Theo từng dự án (Workspace):**
  ```powershell
  Copy-Item -Recurse "E:\Downloads\logmon\feynman\skills\feynman" ".\.agents\skills\feynman"
  ```
- **Dùng toàn cục (Global - Antigravity):**
  ```powershell
  Copy-Item -Recurse "E:\Downloads\logmon\feynman\skills\feynman" "$env:USERPROFILE\.gemini\antigravity\skills\feynman"
  ```

> **Lưu ý:** Sau khi copy vào `.agents\skills\feynman`, bạn có thể gõ `/feynman <chủ đề>` hoặc yêu cầu tự nhiên như *"Giúp mình học tận gốc Kubernetes từ nguyên lý gốc"*.

---

## 2. Các Lệnh Hỗ Trợ (Sub-commands)

| Lệnh | Công dụng | Khi nào dùng |
| :--- | :--- | :--- |
| `/feynman <chủ đề>` | Chạy trọn vòng đời từ nghiên cứu đến kiểm tra hiểu sâu | Bắt đầu học một chủ đề hoàn toàn mới (vd: `/feynman Kubernetes`) |
| `/feynman resume <chủ đề>` | Đọc lại tiến độ và học tiếp đúng cành đang dở | Quay lại học tiếp sau khi tạm dừng |
| `/feynman research <chủ đề>` | Chỉ săn nguồn gốc (Primary Sources) và tách Phần A / Phần B | Muốn chuẩn bị tài liệu trước rồi tự suy nghĩ sau |
| `/feynman tree <chủ đề>` | Dựng hoặc cập nhật bản đồ cây (`visual-tree.html` + Mermaid) | Muốn xem tổng quan cây kiến thức và bảng đối chiếu |
| `/feynman check <tên cành>` | Chỉ chạy bài kiểm tra giảng lại (Teach-back) cho 1 cành | Muốn tự kiểm tra lại một phần kiến thức cụ thể |

---

## 3. Quy Trình Học 5 Bước

1. **Săn Primary Sources & Tách đôi A/B:**
   - AI tìm >= 2–3 nguồn gốc uy tín (Whitepaper, RFC/KEP, Official Architecture Docs, Deep-dive từ maintainer; bỏ qua bài viết SEO bề mặt).
   - Tách thành **Phần A (`00-problem-context.md`)** chỉ chứa bài toán gốc + ràng buộc, và **Phần B (`00-reference-bundle.md`)** chứa kiến trúc chuẩn.
2. **Tự Suy Luận First Principles (Chống lộ đáp án):**
   - AI **chỉ đọc Phần A** (tuyệt đối không mở Phần B), dẫn dắt bạn qua từng câu hỏi để tự rút ra >= 3 chân lý gốc (Axioms), bóc tách giả định và tự thiết kế kiến trúc sơ khai vào `01-my-design.md`.
3. **Mở Phần B & Vẽ Bản Đồ Cây Chính/Phụ:**
   - Mở khóa `00-reference-bundle.md`, tạo bảng đối chiếu giữa thiết kế bạn tự nghĩ và kiến trúc thực tế.
   - Xuất sơ đồ cây **Cành Chính / Cành Phụ** và luồng tương tác hệ điều hành ra `visual-tree.html` (kèm sơ đồ Mermaid trong `tree-progress.md`).
4. **Giảng Cơ Chế & Tương Tác Hệ Điều Hành (OS Mechanics):**
   - Học từng cành (ưu tiên Cành Chính trước) qua **Ràng buộc -> Đánh đổi -> Lý do tồn tại**.
   - Phân biệt rõ quyết định nào là **Forced** (bắt buộc bởi ràng buộc) hay **Frozen Accident** (lịch sử/lock-in).
   - Mọi cành chính đều có mục **OS Mechanics** đi từ user-space xuống runtime/kernel (vd: `namespaces`, `cgroups`, `epoll`, `iptables`/`eBPF`, `fsync`).
5. **Kiểm Tra Kiểu Feynman (Teach-back):**
   - **Bạn giảng trước, AI nhận xét sau.**
   - Mỗi lượt chỉ sửa **1–2 lỗ hổng nhỏ nhất** bằng câu hỏi gợi mở Socratic.
   - Ép giải thích lại **không dùng từ khóa chuyên ngành** bạn vừa dùng, tìm điểm gãy của phép tương đồng (analogy), và thử áp dụng vào tình huống mới.
   - Tự động ghi nhận lỗ hổng vào mục **Things I Don't Know** và cập nhật trạng thái `[PENDING]` -> `[IN_PROGRESS]` -> `[DONE]`.

---

## 4. Dữ Liệu Học Tập Được Tạo Ra

Mỗi chủ đề bạn học sẽ được lưu gọn gàng tại workspace hiện tại trong `./feynman/topics/<topic-slug>/`:

```text
./feynman/topics/<topic-slug>/
├── 00-problem-context.md    # Phần A: Bài toán gốc, bối cảnh lịch sử, ràng buộc
├── 00-reference-bundle.md   # Phần B: Kiến trúc chuẩn, OS mechanics, nguồn trích dẫn
├── 01-my-design.md          # Axioms & kiến trúc do bạn tự suy luận ở Bước 2
├── tree-progress.md         # Sổ tay Feynman, sơ đồ Mermaid, trạng thái từng cành & lỗ hổng
├── visual-tree.src.html     # Mã nguồn HTML trực quan
└── visual-tree.html         # Trang web bản đồ cây kiến thức (mở bằng trình duyệt)
```

---

## 5. Yêu Cầu & Dự Phòng

- **Node.js (khuyến nghị):** Dùng để chạy `render.mjs` xuất ra file `visual-tree.html` tự chứa (offline, mở trực tiếp bằng trình duyệt).
- **Không có Node.js:** Skill tự động dùng sơ đồ **Mermaid** trong `tree-progress.md` để bạn xem trực tiếp ngay trong IDE.
- **Ngôn ngữ:** Skill tự động phản hồi theo ngôn ngữ bạn đang chat (tiếng Việt hoặc tiếng Anh).
