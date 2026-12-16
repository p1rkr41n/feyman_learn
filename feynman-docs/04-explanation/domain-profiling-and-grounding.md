# [FEYN-01.4.2] Về mô hình phân loại bốn trục và tầng nền thích ứng

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01.4.2
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Hạn chế của việc ép mọi chủ đề vào tầng hệ điều hành

Trong phiên bản định hướng ban đầu thiên về phần mềm hệ thống, khái niệm đi sâu xuống tầng nền thường đồng nghĩa với việc truy vết xuống lời gọi hệ thống, bộ lập lịch hoặc quản lý bộ nhớ của nhân hệ điều hành. Tuy nhiên, khi áp dụng sang các lĩnh vực như thực hành vận hành tin cậy hoặc thiết kế chuẩn lược đồ dữ liệu liên kết đa hãng, việc gượng ép quy chiếu xuống cơ chế nhân làm sai lệch trọng tâm của bài toán gốc, bởi giới hạn quyết định của những lĩnh vực đó nằm ở vòng lặp ngân sách lỗi, chi phí phối hợp tổ chức hoặc tính tương thích ngược của dữ liệu qua thời gian.

Đồng thời, những từ khóa quá rộng như nhân hệ điều hành hay kiến trúc hệ thống tổng quát chứa hàng chục phân hệ độc lập nên không thể gom vào một lần suy luận nguyên lý gốc duy nhất. Hai vấn đề này đòi hỏi một tầng phân loại trước khi nghiên cứu sâu và một cơ chế thích ứng tầng nền theo từng nhóm tri thức.

## 2. Kiến trúc quan hệ giữa bộ phân loại, kho tệp và trình dựng bản đồ

Thành phần điều phối và dữ liệu của hệ thống học tập được kết nối theo cấu trúc phân lớp dưới đây nhằm tách rời khâu phân loại phạm vi, vùng suy luận cô lập và khâu trực quan hóa:

```text
+-------------------+       Lệnh & phản hồi       +------------------------------+
|    Người học      | --------------------------> |  Bộ điều phối SKILL.md       |
|  (Antigravity)    | <-------------------------- |  (Định tuyến theo trạng thái)|
+-------------------+     Chốt dừng / Bài giảng   +------------------------------+
                                                         |               |
                     +-----------------------------------+               +-------------------------+
                     v                                                                             v
+----------------------------------------+                                    +------------------------------------+
| Bộ phân loại 4 trục & Khóa phạm vi     |                                    | Hợp đồng HTML & visual-kit         |
| (`references/0-research.md`)           |                                    | (`render.mjs` + Mermaid dự phòng)  |
+----------------------------------------+                                    +------------------------------------+
          |                     |                                                                  ^
          v                     v                                                                  |
+--------------------+   +--------------------+    Mở khóa sau khi có      +-----------------------+
| Phần A: Bài toán   |   | Phần B: Đáp án     | -------------------------> | Bản đồ & Sổ tay       |
| 00-problem-context |   | 00-reference-bundle|    01-my-design.md         | tree-progress.md      |
+--------------------+   +--------------------+                            | visual-tree.html      |
                                                                           +-----------------------+
```

Nhờ cấu trúc này, bộ phân loại bốn trục chạy tại `references/0-research.md` quyết định cả hình thái tầng nền sẽ giảng ở Chặng 4 lẫn phương pháp kiểm chứng thực chiến ở Chặng 5, trong khi bộ đôi tệp Phần A và Phần B vẫn giữ nguyên ranh giới bảo vệ đáp án.

## 3. Phân tích bốn trục phân loại và bốn nhóm tầng nền thực thi

### 3.1. Vai trò phân luồng của bốn trục phân loại

1. **Độ rộng phạm vi:** Tách rạch ròi giữa chủ đề hẹp hoặc phương pháp luận thống nhất bởi một vòng lặp phản hồi (đi thẳng vào thu thập nguồn) với hệ sinh thái đa phân hệ rộng (bắt buộc kích hoạt `Scope Lock` để khóa về một khối cơ chế đơn lẻ hoặc một luồng đầu cuối, lưu phần còn lại vào `Deferred Tracks`).
2. **Trục ràng buộc chính:** Xác định lực cản chi phối thật sự của chủ đề thuộc nhóm vật lý phần cứng, đồng thời và lỗi mạng, vận hành con người và kinh tế, hay bất biến toán học.
3. **Loại tầng nền thực thi:** Đặt trước tầng thực tế nơi lý thuyết chạm đất ngay từ Phần A ở mức phân lớp chung nhằm giữ không lộ chi tiết kiến trúc chuẩn của Phần B.
4. **Phương pháp kiểm chứng thực chiến:** Ghép cặp loại bài tập ở Chặng 5 cho khớp với trục ràng buộc thay vì dùng một mẫu câu hỏi lý thuyết chung cho mọi ngành.

### 3.2. Sự khác biệt bản chất giữa bốn nhóm tầng nền thực thi

- **Nhóm hệ thống và runtime:** Tầng nền nằm tại ranh giới giữa không gian người dùng, thư viện runtime và nhân hệ điều hành hoặc mạng (`epoll`, `cgroups`, `namespaces`, `fsync`). Bài kiểm tra xác thực tập trung vào truy vết lời gọi hệ thống, tranh chấp tài nguyên và trạng thái lỗi cục bộ.
- **Nhóm thuật toán và lưu trữ vật lý:** Tầng nền nằm tại bố cục bộ nhớ, đường đệm CPU, khối đĩa và hệ số khuếch đại đọc ghi. Sự hiểu đúng chỉ được xác nhận khi người học tính được chi phí I/O và độ phức tạp gắn với kích thước khối thực tế.
- **Nhóm vận hành và phương pháp luận:** Tầng nền nằm tại tín hiệu đo lường, ngưỡng cảnh báo và cơ chế phản hồi tổ chức như chuỗi từ `SLO` sang ngân sách lỗi, cảnh báo tốc độ tiêu hao và đóng băng phát hành. Yếu tố con người và động lực giữa đội phát triển với đội vận hành đóng vai trò ràng buộc tương đương ràng buộc kỹ thuật.
- **Nhóm hệ sinh thái đa dịch vụ và chuẩn lược đồ liên thông:** Tầng nền nằm tại ranh giới giữa mặt phẳng điều khiển, hàng đợi thông điệp, mặt phẳng dữ liệu hoặc lớp tương thích lược đồ qua nhiều nhà cung cấp. Tại đây, quy luật `Conway's Law` và ràng buộc tương thích ngược thường giải thích những điểm rẽ bất thường mà tư duy thuần túy từ trang giấy trắng dễ bỏ sót.
