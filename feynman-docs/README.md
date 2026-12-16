# [FEYN-01] Tài liệu sử dụng kỹ năng feynman

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Cổng điều phối sử dụng

Bộ tài liệu này được biên soạn theo cấu trúc phân tách rạch ròi theo từng mục tiêu đọc nhằm giúp người học cài đặt, vận hành các phiên học `/feynman`, xử lý sự cố thực thi, tra cứu thông số tệp và hiểu lý do thiết kế đằng sau từng cơ chế. Mỗi tệp phục vụ một nhu cầu độc lập; người đọc chọn đúng nhóm tài liệu tương ứng với việc đang thực hiện tại bảng chỉ mục dưới đây.

## 2. Bảng chỉ mục tài liệu

| Mã phân mục | Tài liệu | Liên kết | Nhu cầu phục vụ |
| :--- | :--- | :--- | :--- |
| `FEYN-01.0` | Tổng quan hệ thống kỹ năng feynman | [00-overview/system-overview.md](00-overview/system-overview.md) | Nắm bức tranh tổng thể về bốn thành phần vận hành và luồng vòng đời năm chặng |
| `FEYN-01.1` | Thực hành khởi chạy phiên học đầu tiên | [01-tutorials/quickstart.md](01-tutorials/quickstart.md) | Thực hành trọn vẹn một tuyến thẳng từ cài đặt workspace đến biên dịch `visual-tree.html` |
| `FEYN-01.2.1` | Sổ tay xử lý sự cố | [02-how-to/troubleshooting-runbook.md](02-how-to/troubleshooting-runbook.md) | Chẩn đoán lỗi kích hoạt, sai định tuyến, kẹt nguồn gốc hoặc lỗi biên dịch `render.mjs` |
| `FEYN-01.2.2` | Cách cài đặt và đồng bộ gói kỹ năng | [02-how-to/install-and-deploy.md](02-how-to/install-and-deploy.md) | Triển khai gói kỹ năng toàn cục hoặc theo workspace và đối chiếu `29` tệp bằng SHA-256 |
| `FEYN-01.2.3` | Cách điều hành phiên học và chọn nhánh nền tảng | [02-how-to/session-workflow.md](02-how-to/session-workflow.md) | Biết khi nào cần gọi lại lệnh, cách chọn `1` hay `2`, xử lý đa chủ đề và chuyển thể nền tảng web |
| `FEYN-01.2.4` | Cách áp dụng kỹ năng theo nhóm lĩnh vực | [02-how-to/domain-adaptation.md](02-how-to/domain-adaptation.md) | Đặt lệnh và định hướng kiểm chứng cho lưu trữ, nhân hệ điều hành, SRE, đa dịch vụ và lược đồ OCSF |
| `FEYN-01.3.1` | Tham chiếu lệnh và định tuyến trạng thái | [03-reference/commands-and-routing.md](03-reference/commands-and-routing.md) | Tra cứu cú pháp kích hoạt, bảng năm lệnh `/feynman`, thẻ ghi đè cổng và cờ CLI `render.mjs` |
| `FEYN-01.3.2` | Tham chiếu cấu trúc tệp gói và sổ tay học tập | [03-reference/workspace-artifacts.md](03-reference/workspace-artifacts.md) | Tra cứu danh mục `29` tệp gói, sáu tệp chủ đề, trường `tree-progress.md` và hợp đồng `visual-kit` |
| `FEYN-01.4.1` | Về thiết kế chống lộ đáp án và dừng cứng | [04-explanation/design-philosophy.md](04-explanation/design-philosophy.md) | Hiểu lý do tách Phần A/B, ba chốt dừng cứng, sổ tay duy nhất và bốn nhãn phân loại cơ chế |
| `FEYN-01.4.2` | Về mô hình phân loại bốn trục và tầng nền thích ứng | [04-explanation/domain-profiling-and-grounding.md](04-explanation/domain-profiling-and-grounding.md) | Hiểu cơ chế tách tầng nền thực thi theo bốn nhóm lĩnh vực thay vì ép vào nhân hệ điều hành |
