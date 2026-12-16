# Hướng Dẫn Chi Tiết Sử Dụng Skill `/feynman`

Skill **`feynman`** biến AI thành một người đồng hành học tập nhiều phiên theo phương pháp **First Principles + Feynman Technique**: giúp bạn đi từ **1 từ khóa duy nhất** đến khi **hiểu tận gốc bản chất, nắm rõ cây kiến thức (cành chính/phụ + tầng nền thực thi), lưu đầy đủ bài giảng & câu hỏi Socratic vào sổ tay, và tự giảng lại được không lỗ hổng**.

---

## 1. Điểm Khác Biệt Cốt Lõi (Vì Sao Không Hỏi Đáp Thông Thường?)

Khi bạn hỏi AI *"Giải thích nhanh về X"*, AI thường đổ ra một bài tóm tắt trôi chảy nhưng tạo **ảo giác đã hiểu** (*illusion of competence*). `/feynman` chỉ kích hoạt khi bạn chủ đích học sâu có kiểm chứng và khắc phục ảo giác hiểu bằng 6 cơ chế bắt buộc:

1. **Chống lộ đáp án (Spoiler Guard):** Tách riêng **Bài toán & Ràng buộc (Phần A)** khỏi **Kiến trúc chuẩn (Phần B)** để bạn tự suy luận thiết kế của riêng mình trước khi xem đáp án.
2. **Điểm dừng cứng mặc định (Hard Stop Gates):** AI bắt buộc **DỪNG** chờ bạn phản hồi tại **Scope Lock** (chọn 1 nhánh dọc), **Prerequisites Gate** (tự đánh giá kiến thức nền) và **cấm tuyệt đối điền hộ `01-my-design.md`**. Chỉ khi bạn chủ động yêu cầu bỏ qua hoặc chọn hộ, AI mới đi tiếp và gắn nhãn rõ `[USER-SKIPPED]` hoặc `[AUTO-SELECTED]` trong sổ tay.
3. **Khóa phạm vi (Scope Lock):** Với từ khóa quá rộng (`Linux Kernel`, `System Design`, `OpenStack`), AI chia nhỏ thành 3–5 nhánh dọc cốt lõi, lưu các nhánh còn lại vào `Deferred Tracks` trong `tree-progress.md` và dừng chờ bạn chọn **1 nhánh** để học sâu.
4. **Kiểm tra Kiến thức nền (Prerequisites Gate):** Rà soát nền tảng trước khi suy luận; nếu thiếu, AI dạy nhanh *5-Minute Crash Primer* hoặc tạo nhánh `[PREREQ]` để lấp lỗ hổng ngay.
5. **Tầng nền thực thi thích ứng (Adaptive Grounding Layer):** Tự điều chỉnh theo lĩnh vực bằng **Domain Profiler** — không ép kiến thức vận hành/kiến trúc (như SRE) phải gắn gượng vào OS/Kernel, nhưng vẫn đi sâu xuống tầng thật của lĩnh vực đó.
6. **Sổ tay nguồn sự thật duy nhất & Kiểm chứng Feynman (Teach-back):** Mọi tóm tắt bài giảng (`Constraint -> Trade-off -> Why It Survived`, nhãn `Forced/Frozen Accident/Serendipitous/Convergent`, `1-to-1 Analogy`), `Socratic Probes`, kết quả kiểm tra và `Things I Don't Know` đều được lưu có cấu trúc ngay trong `tree-progress.md` để `/feynman resume` nạp đủ ngữ cảnh tức thì.

---

## 2. Cài Đặt & Kích Hoạt

Thư mục skill nằm tại:
```text
E:\Downloads\logmon\feynman\skills\feynman\
```

### Cách 1: Cài Toàn Cục (Global — Dùng cho mọi dự án trên Antigravity)
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\skills" | Out-Null
Remove-Item -Recurse -Force "$env:USERPROFILE\.gemini\config\skills\feynman" -ErrorAction SilentlyContinue
Copy-Item -Recurse -Force "E:\Downloads\logmon\feynman\skills\feynman" "$env:USERPROFILE\.gemini\config\skills\feynman"
```

### Cách 2: Cài Riêng Cho Một Workspace (Dự án)
```powershell
New-Item -ItemType Directory -Force -Path ".\.agents\skills" | Out-Null
Remove-Item -Recurse -Force ".\.agents\skills\feynman" -ErrorAction SilentlyContinue
Copy-Item -Recurse -Force "E:\Downloads\logmon\feynman\skills\feynman" ".\.agents\skills\feynman"
```

> **Kiểm tra cài đặt:** Mở Antigravity ở bất kỳ workspace nào và gõ `/feynman ClickHouse` hoặc *"Teach me ClickHouse from first principles with teach-back checks"*.

---

## 3. Các Lệnh & Cách Gọi

| Lệnh | Công dụng | Khi nào dùng |
| :--- | :--- | :--- |
| `/feynman <chủ đề>` | Tự kiểm tra trạng thái thực tế trong `./feynman/topics/<slug>/` để chạy đúng chặng (Research/Scope Lock -> First Principles -> Visual Tree -> Teach/Check) | Bắt đầu chủ đề mới hoặc tiếp tục đúng chặng đang dở |
| `/feynman resume [chủ đề]` | Đọc `tree-progress.md` + trạng thái thực tế để tiếp tục đúng chặng đang dừng (Scope Lock, Prerequisite Gate, Visual Tree, hoặc Teach/Check — không bao giờ vượt rào Spoiler Guard) | Quay lại học tiếp ở phiên mới *(tự nhận diện khi chỉ có 1 topic; nếu có nhiều topic sẽ liệt kê để bạn chọn rõ, không đoán bừa)* |
| `/feynman research <chủ đề>` | Chỉ chạy Chặng 1: áp dụng `sources-policy.md`, Domain Profiler, Scope Lock (nếu rộng), săn Primary Sources và tách Phần A / Phần B | Muốn chuẩn bị tài liệu trước, hoặc chạy lại nghiên cứu sau khi tự sửa `sources-policy.md` |
| `/feynman tree [chủ đề]` | Mở khóa Phần B (chỉ khi đã có `01-my-design.md` hoặc có lệnh skip tường minh), dựng `visual-tree.html` và gộp cập nhật `tree-progress.md` không làm mất `Deferred Tracks` / `[PREREQ]` | Muốn xem hoặc cập nhật bản đồ cây kiến thức & bảng đối chiếu *(tự nhận diện chủ đề nếu chỉ có 1 topic)* |
| `/feynman check [chủ đề] <tên cành>` | Chạy thẳng bài kiểm tra Teach-back cho 1 cành cụ thể (yêu cầu đã có `01-my-design.md` hoặc skip tường minh) và lưu kết quả/probes vào `tree-progress.md` | Muốn kiểm tra hiểu sâu một cành *(nếu bỏ `<chủ đề>`, skill tự nhận diện khi chỉ có 1 topic hoặc 1 topic chứa cành đó; hỏi lại nếu mơ hồ)* |

**Cách gọi tự nhiên (chủ đích học sâu có kiểm chứng):**
- *"Teach me Raft Consensus from first principles with teach-back checks."*
- *"Help me learn Google SRE from scratch and run teach-back verification."*

*(Lưu ý: Skill được siết trigger để **không** bật nhầm quy trình nhiều phiên khi bạn chỉ hỏi nhanh 1 lượt như định nghĩa ngắn, giải thích 1 câu, hay sửa code sản phẩm không liên quan đến học tập.)*

---

## 4. Quy Trình Học Chi Tiết (Từng Chặng)

### Chặng 1: Chính Sách Nguồn (`sources-policy.md`), Domain Profiler, Scope Lock & Săn Primary Sources
- **Chính sách nguồn tự chỉnh (`./feynman/topics/<slug>/sources-policy.md`):**
  - **Khởi tạo không dừng cứng:** Nếu file chưa tồn tại, AI tự tạo từ mẫu `assets/sources-policy.tpl.md` với mặc định `## Allow: - Internet` và `## Deny` trống (kèm ghi chú mẫu), rồi chạy tiếp luôn. Nếu câu lệnh mở đầu có nêu đường dẫn/URL/tổ chức/`Internet` cho `Allow` hoặc `Deny`, AI nạp thẳng vào file khi tạo (nếu câu lệnh giới hạn **chỉ dùng** nguồn cục bộ hoặc whitelist, AI tự ghi `- Internet` vào `## Deny` và bỏ `- Internet` khỏi `## Allow`). Nếu file **đã tồn tại**, AI đọc và tuân thủ 100% trước mọi thao tác tìm kiếm (không ghi đè luật người dùng đã sửa). Muốn đổi nguồn sau này, bạn chỉ cần sửa `sources-policy.md` rồi chạy lại `/feynman research <chủ đề>` (tạo lại Phần A/B mà không ghi đè `01-my-design.md` hay làm lùi trạng thái trong `tree-progress.md`).
  - **Thứ tự ưu tiên & xung đột `Allow` vs. `Deny`:**
    1. Tìm và khai thác các nguồn trong `## Allow` **trước** (file/thư mục cục bộ, URL/tên miền, tổ chức); chỉ tham khảo thêm trên Internet khi nguồn `Allow` chưa đủ **và** `Internet` không bị cấm ở `## Deny`.
    2. **Xung đột cụ thể vs. rộng:** `Allow` cụ thể thắng `Deny` rộng — hỗ trợ cả **Local-only** (`Deny: Internet` + `Allow: ./internal-docs/`) và **Whitelist-only** (`Deny: Internet` + `Allow: https://schema.ocsf.io`, chỉ đọc trong phạm vi host/tiền tố được cho phép và không theo link ngoài). Ngược lại, `Deny` cụ thể (trang web/tổ chức) thắng `Allow: Internet`.
    3. **Trùng đúng cùng một đích** (ví dụ `Internet` nằm ở cả `Allow` và `Deny`): **`Deny` thắng**.
    4. **Thiếu nguồn khi chặn Internet:** Nếu `Deny` chứa `Internet` mà `Allow` trống, sai đường dẫn hoặc không đủ dữ liệu gốc, AI **dừng lại báo rõ khoảng trống nguồn cục bộ/whitelist** thay vì tự ý tìm web hay suy đoán từ trí nhớ.
  - **Bảo mật & Chống lộ đáp án:** Không gửi secret, IP nội bộ hay trích đoạn tài liệu nội bộ ra truy vấn web/sổ tay; khi tách Phần A từ tài liệu nội bộ vẫn lọc sạch tên service/module/kiến trúc nội bộ; Chặng 2 tuyệt đối không đọc lại nguồn gốc trong `## Allow`.
- AI phân tích từ khóa theo **4 trục phổ quát**:
  1. **Độ rộng phạm vi:** Hẹp/cụ thể -> đi tiếp. Rộng (`Linux Kernel`, `OpenStack`, `System Design`) -> khởi tạo `tree-progress.md` (`Current Stage: Scope Lock`, lưu 3–5 nhánh dọc vào `Deferred Tracks`), trình bày Domain Profile + kiến thức nền + 3–5 nhánh dọc rồi **DỪNG CỨNG (HARD STOP)** chờ bạn chọn **1 nhánh**.
  2. **Hệ ràng buộc chính:** Vật lý/Phần cứng/Độ phức tạp, Đồng thời/Mạng/Lỗi, Vận hành/Con người/Kinh tế, hay Bất biến Toán/Logic.
  3. **Tầng nền thực thi (Grounding Substrate):** Nơi lý thuyết chạm vào thực tế.
  4. **Cách kiểm chứng (Falsification Method):** Kiểu bài tập thực chiến sẽ dùng ở Chặng 5.
- Với phạm vi đã khóa, AI tìm tối thiểu **2–3 nguồn gốc uy tín** (Whitepapers, RFCs/KEPs, Official Architecture Docs, Maintainer Deep-Dives; loại bỏ SEO slop) và tách nghiêm ngặt thành:
  - `00-problem-context.md` (**Phần A**): Chỉ có *Domain Profile (phía bài toán), Prerequisites, bối cảnh lịch sử, bài toán gốc, thất bại thế hệ cũ, ràng buộc cứng*. **Cấm tuyệt đối** ghi tên giải pháp hay kiến trúc chuẩn.
  - `00-reference-bundle.md` (**Phần B**): Chứa *triết lý thiết kế, cành Chính/Phụ, Grounding Layer, link nguồn gốc*.

### Chặng 2: Prerequisites Gate & Tự Suy Luận (Spoiler-Free)
- AI **chỉ đọc Phần A** (tuyệt đối không mở Phần B).
- **Prerequisites Gate (HARD STOP):** AI liệt kê kiến thức nền *Required / Helpful* từ Phần A, hỏi 1 câu tự đánh giá rồi **DỪNG CỨNG** chờ bạn trả lời. Nếu thiếu nền tảng, bạn chọn:
  - **5-Minute Crash Primer** ngay tại chỗ, hoặc
  - Ghi thành nhánh **`[PREREQ]`** ở đầu `tree-progress.md`.
- **Suy luận First Principles (Cấm điền hộ `01-my-design.md`):** AI dẫn dắt từng chặng (1 câu hỏi trọng tâm mỗi lượt, chờ bạn suy luận):
  1. Rút ra >= 3 chân lý bất biến (**Axioms**).
  2. Chốt bài toán cốt lõi & tiêu chí thành công đo được.
  3. Lật lại >= 5 giả định mặc định và kiểm chứng với Axioms.
  4. Dựng kiến trúc tối giản của riêng bạn -> lưu vào `01-my-design.md`.
- *(Ngoại lệ tường minh: Chỉ khi bạn yêu cầu rõ "skip" hoặc "chọn/phác thảo hộ", AI mới đi tiếp và ghi thẻ `[USER-SKIPPED]` / `[AUTO-SELECTED]` vào `Gate Overrides` trong `tree-progress.md`.)*

### Chặng 3: Mở Phần B & Dựng Bản Đồ Cây Kiến Thức
- Mở khóa `00-reference-bundle.md` và **gộp cập nhật tại chỗ (merge in place)** vào `tree-progress.md` (giữ nguyên `Deferred Tracks`, `Gate Overrides`, nhánh `[PREREQ]` và tiến độ cũ; không để sót placeholder `{{...}}`).
- Tạo `visual-tree.src.html` và biên dịch ra `visual-tree.html` qua `render.mjs`, đồng thời cập nhật sơ đồ **Mermaid** trong `tree-progress.md` gồm 3 góc nhìn:
  1. **Cây kiến thức phân tầng:** Gốc (Bài toán) -> Thân (Triết lý) -> **Cành Chính** vs. **Cành Phụ** -> Lá.
  2. **Bảng đối chiếu:** Thiết kế bạn tự suy luận (`01-my-design.md`) vs. Kiến trúc thực tế (`00-reference-bundle.md`).
  3. **Luồng Grounding Layer:** Cơ chế đi từ lớp cao xuống tầng nền thực tế.

### Chặng 4: Giảng Cơ Chế & Lưu Tóm Tắt Có Cấu Trúc
- Học từng cành (ưu tiên `[PREREQ]` nếu có, sau đó đến **Cành Chính** rồi mới tới **Cành Phụ**).
- Mỗi cơ chế đi theo khung **Ràng buộc -> Đánh đổi -> Lý do tồn tại**, gắn nhãn rõ **Forced / Frozen Accident / Serendipitous / Convergent**, định nghĩa mọi thuật ngữ ngay câu đầu xuất hiện, dùng phép tương đồng 1-1 trước cơ chế, và luôn có mục **Grounding Layer** đúng loại lĩnh vực:
  - *Hệ thống / Runtime:* `User-space -> Runtime -> Kernel/Syscall` (`epoll`, `cgroups`, `namespaces`, `fsync`).
  - *Thuật toán / Lưu trữ:* `Query -> Memory/Disk layout & CPU cache -> Chi phí I/O`.
  - *Vận hành / Phương pháp (SRE):* `Policy -> Tín hiệu vận hành -> Vòng lặp phản hồi` (`SLO -> Error Budget -> Burn-rate Alert -> Release Freeze`).
  - *Hệ sinh thái đa dịch vụ (OpenStack):* `Control-plane API -> Message bus -> Data-plane/Hypervisor` + phân tích *Conway's Law / legacy lock-in*.
- Sau khi giảng mỗi cành, AI **lưu ngay bản tóm tắt có cấu trúc** (`Constraint -> Trade-off -> Why It Survived`, nhãn phân loại, `1-to-1 Analogy`, `Grounding Layer Trace`, và `Socratic Probes`) vào mục **§4** của `tree-progress.md`.

### Chặng 5: Kiểm Tra Kiểu Feynman (Teach-back) & Cập Nhật Sổ Tay
1. **Bạn giảng trước, AI nhận xét sau** (tự giải thích cành vừa học).
2. **Sửa 1–2 lỗ hổng nhỏ nhất mỗi lượt** (không đổ lại cả giáo trình).
3. **Gợi mở Socratic** trước khi đưa đáp án.
4. **Strip Jargon:** AI chọn 2–3 từ khóa chuyên ngành *chính bạn vừa dùng* và yêu cầu giải thích lại bằng ngôn ngữ đời thường.
5. **Analogy Stress-Test & Transfer:** Tìm ít nhất 1 điểm phép tương đồng bị gãy, rồi giải một **tình huống mới** đúng *Falsification Method* của lĩnh vực.
6. Lưu toàn bộ `Socratic Probes`, điểm gãy phép tương đồng, kết quả kiểm tra và lỗ hổng mở (`Things I Don't Know`) vào `tree-progress.md`. Chỉ đánh dấu `[DONE]` khi vượt qua đủ cả 4 tiêu chí.

---

## 5. Mẹo Đặt Lệnh Theo Từng Loại Chủ Đề

| Loại lĩnh vực | Ví dụ từ khóa hay dùng | Lưu ý khi gọi |
| :--- | :--- | :--- |
| **Thuật toán & Lưu trữ vật lý** | `/feynman ClickHouse`<br>`/feynman LSM-Tree & RocksDB` | Tập trung vào storage/query engine để đi sâu tới disk layout, cache & chi phí I/O. |
| **Hệ thống / Kernel** | `/feynman Linux Kernel`<br>`/feynman Linux Virtual Memory` | Nếu gõ rộng (`Linux Kernel`), skill sẽ dừng cứng ở **Scope Lock** để bạn chọn 1 nhánh dọc. |
| **Vận hành & Tổ chức** | `/feynman Google SRE` | Ở Chặng 5, giải thích bằng số liệu cụ thể (SLO, burn rate, MTTR). |
| **Hệ sinh thái đa dịch vụ** | `/feynman OpenStack` | Chọn 1 luồng end-to-end (vd: *VM Provisioning Flow*) ở bước Scope Lock. |
| **Kiến thức tổng hợp** | `/feynman System Design`<br>`/feynman Raft Consensus` | Skill tự khóa về 1 building block cốt lõi thay vì tóm tắt bề mặt kiểu luyện phỏng vấn. |

---

## 6. Dữ Liệu Học Tập Được Tạo Ra

Mọi tiến độ và ghi chú đều lưu tại workspace hiện tại trong `./feynman/topics/<topic-slug>/`:

```text
./feynman/topics/<topic-slug>/
├── sources-policy.md        # Chính sách nguồn tự chỉnh (## Allow / ## Deny) áp dụng ở Chặng 1
├── 00-problem-context.md    # Phần A: Hồ sơ lĩnh vực, Prerequisites, bài toán gốc, ràng buộc
├── 00-reference-bundle.md   # Phần B: Kiến trúc chuẩn, Grounding Layer, Primary Sources
├── 01-my-design.md          # Axioms, giả định đã bóc tách & thiết kế do chính bạn suy luận
├── tree-progress.md         # Nguồn sự thật duy nhất: Tiến độ, Mermaid, Deferred Tracks, Ghi chú bài giảng, Socratic Probes, Active Gaps
├── visual-tree.src.html     # Mã nguồn HTML trực quan
└── visual-tree.html         # Trang web bản đồ cây kiến thức (mở bằng trình duyệt)
```

---

## 7. Xử Lý Sự Cố & Dự Phòng

- **Máy chưa cài Node.js:** Không tạo được `visual-tree.html` qua `render.mjs`, nhưng toàn bộ sơ đồ cây vẫn có sẵn bản **Mermaid** trong `tree-progress.md` để xem trực tiếp trong IDE, và skill tự chuyển sang Chặng 4 (`Current Stage: Teaching`) không bị lặp vô hạn ở Chặng 3.
- **Nguồn tài liệu gốc bị chặn truy cập (paywall / 403):** AI sẽ dừng và báo đúng URL bị chặn để bạn dán đoạn trích hoặc cung cấp tài liệu thay thế.
- **Chế độ Local-only / Whitelist-only thiếu nguồn (`Deny: Internet`):** Nếu `## Allow` trống hoặc tài liệu cục bộ/whitelist chưa đủ để tách Phần A/B, AI sẽ dừng lại báo rõ thiếu nguồn thay vì tự tìm trên Internet; bạn chỉ cần bổ sung đường dẫn/URL vào `./feynman/topics/<slug>/sources-policy.md` rồi chạy lại `/feynman research <chủ đề>`.
- **Học dở dang nhiều ngày:** Chỉ cần mở lại workspace và gõ `/feynman resume` (hoặc `/feynman resume <tên chủ đề>`), AI đọc `tree-progress.md` để nạp lại toàn bộ ghi chú bài giảng, `Socratic Probes` đã hỏi và lỗ hổng mở.

---

## 8. Bộ Tài Liệu Phân Tách Theo Nhu Cầu Đọc (`feynman-docs`)

Toàn bộ hướng dẫn sử dụng, quy tắc chọn nhánh nền `1`/`2`, sổ tay xử lý sự cố, tài liệu tra cứu kỹ thuật và phân tích thiết kế đã được chuẩn hóa tại [feynman-docs/README.md](../feynman-docs/README.md):

- [00-overview/](../feynman-docs/00-overview/system-overview.md) — Tổng quan bốn thành phần vận hành và luồng vòng đời năm chặng của kỹ năng `feynman`.
- [01-tutorials/](../feynman-docs/01-tutorials/quickstart.md) — Bài thực hành một tuyến thẳng từ cài đặt workspace đến biên dịch bản đồ `visual-tree.html`.
- [02-how-to/](../feynman-docs/02-how-to/troubleshooting-runbook.md) — Các kịch bản thao tác cài đặt, điều hành hội thoại, chọn nhánh nền tảng `1` hay `2`, áp dụng theo lĩnh vực và xử lý sự cố.
- [03-reference/](../feynman-docs/03-reference/commands-and-routing.md) — Bảng tra cứu trung tính về lệnh `/feynman`, điều kiện định tuyến, CLI `render.mjs`, cây `29` tệp và hợp đồng `visual-kit`.
- [04-explanation/](../feynman-docs/04-explanation/design-philosophy.md) — Phân tích bối cảnh và đánh đổi thiết kế đằng sau cơ chế tách Phần A/B, chốt dừng cứng và tầng nền thích ứng.
