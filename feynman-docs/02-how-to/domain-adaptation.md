# [FEYN-01.2.4] Cách áp dụng kỹ năng theo nhóm lĩnh vực

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01.2.4
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Điều kiện tiên quyết

Người học cần cài đặt xong gói kỹ năng `/feynman` tại workspace hoặc toàn cục theo [hướng dẫn cài đặt và đồng bộ](install-and-deploy.md) và nắm cách điều phối câu trả lời giữa các chặng tại [hướng dẫn điều hành phiên học](session-workflow.md).

## 2. Chuẩn bị nguồn tài liệu cục bộ khi có sẵn đặc tả

Khi workspace đang làm việc đã chứa sẵn đặc tả kỹ thuật, lược đồ JSON, tài liệu thiết kế hoặc mã nguồn (ví dụ bộ lược đồ chuẩn tại workspace nghiên cứu OCSF), người học nên mở phiên `/feynman` ngay trong chính workspace đó hoặc cung cấp đường dẫn tệp cục bộ ở Chặng 1. Tài liệu cục bộ được agent ưu tiên đọc song song với nguồn gốc trực tuyến để ánh xạ đúng vào thực tế hệ thống đang khảo sát thay vì chỉ phân tích ở mức khái niệm chung; xem thêm cơ chế phân loại bốn trục tại [bài giải thích mô hình phân loại và tầng nền](../04-explanation/domain-profiling-and-grounding.md).

## 3. Lựa chọn lệnh khởi tạo và trọng tâm kiểm chứng theo năm nhóm lĩnh vực

| Nhóm lĩnh vực | Ví dụ lệnh khởi tạo | Hành vi khóa phạm vi dự kiến | Điểm cần tập trung ở Chặng 4–5 |
| :--- | :--- | :--- | :--- |
| Thuật toán và lưu trữ vật lý | `/feynman ClickHouse`<br>`/feynman LSM-Tree & RocksDB` | Đi thẳng vào Chặng 1 nếu phạm vi hẹp theo một engine lưu trữ cụ thể | Truy vết từ câu truy vấn xuống bố cục bộ nhớ/đĩa, `CPU cache` và hệ số khuếch đại I/O bằng con số cụ thể |
| Hệ thống và nhân hệ điều hành | `/feynman Linux Kernel`<br>`/feynman Linux Virtual Memory` | Dừng tại `Scope Lock` nếu gọi rộng `Linux Kernel` để người học chọn một nhánh dọc | Truy vết từ thành phần `User-space` qua `syscall`, cấu trúc nhân, đồng bộ khóa và phần cứng |
| Phương pháp vận hành và tổ chức | `/feynman Google SRE` | Có thể đi thẳng như một phương pháp luận thống nhất bởi một vòng lặp phản hồi | Kiểm chứng bằng chuỗi tín hiệu vận hành (`SLO -> Error Budget -> Burn-rate Alert -> Deployment Freeze`) và kịch bản sự cố định lượng |
| Hệ sinh thái đa dịch vụ và ảo hóa | `/feynman OpenStack` | Dừng tại `Scope Lock` để chọn một luồng đầu cuối như luồng cấp phát máy ảo | Truy vết ranh giới `Control-plane API -> Message bus -> Data-plane/Hypervisor` và tách rõ ảnh hưởng của `Conway's Law` hay khóa lịch sử |
| Kiến trúc hệ thống và chuẩn lược đồ dữ liệu | `/feynman System Design`<br>`/feynman OCSF Metaschema, Profiles and Extensions` | Dừng tại `Scope Lock` nếu gọi tổng quát để khóa về một khối cơ chế đơn lẻ (`Consistent Hashing`, `Raft Consensus`, `Rate Limiting`) | Với chuẩn lược đồ như OCSF, tập trung ánh xạ log hãng sang `category_uid`/`class_uid`, phân biệt `Profile` với `Extension` và chi phí tương thích ngược trên SIEM |

## 4. Tiếp tục các nhánh còn lại từ `Deferred Tracks`

Sau khi hoàn thành và đóng `[DONE]` toàn bộ nhánh của phần phạm vi đang khóa, danh sách các nhánh còn lại trong `Deferred Tracks` của `tree-progress.md` được người học kiểm tra lại và khởi tạo thành phiên mới bằng cách gọi `/feynman <tên nhánh dọc>` để đào sâu từng mảng tiếp theo mà không làm loãng phiên trước.
