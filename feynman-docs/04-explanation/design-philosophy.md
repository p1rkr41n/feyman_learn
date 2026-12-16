# [FEYN-01.4.1] Về thiết kế chống lộ đáp án và dừng cứng

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01.4.1
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Vì sao cần tách biệt bài toán và kiến trúc chuẩn

### 1.1. Rủi ro ảo giác hiểu trong hỏi đáp thông thường

Khi một hệ thống hội thoại nhận câu hỏi giải thích một chủ đề kỹ thuật và trả về ngay bản tóm tắt trôi chảy về giải pháp hoàn chỉnh, người học dễ rơi vào ảo giác đã hiểu dù chưa từng tự đối mặt với các ràng buộc tạo nên giải pháp đó. Vì lời giải đã lộ sẵn trước mắt, não bộ chỉ thực hiện thao tác nhận diện thụ động thay vì tự truy hồi và chứng minh tính tất yếu của thiết kế.

Để khắc phục hiện tượng đó, tri thức nguồn ở Chặng 1 được tác nhân thu thập tại `references/0-research.md` phân tách cưỡng bức vào hai tệp riêng biệt: `00-problem-context.md` chỉ giữ bài toán gốc, bối cảnh lịch sử, thất bại thế hệ cũ cùng các ràng buộc vật lý hay vận hành, trong khi toàn bộ tên kiến trúc, tên mô-đun và giải pháp thật được cô lập trong `00-reference-bundle.md`. Nhờ sự cô lập vật lý này, người học buộc phải dựng kiến trúc tối giản từ nguyên lý gốc tại `01-my-design.md` trước khi hai bản thiết kế được đặt cạnh nhau để đối chiếu chỗ trùng khớp và chỗ lệch ràng buộc.

### 1.2. Đánh đổi của việc lọc nguồn gốc thay vì đọc tổng hợp đại trà

Các bài viết ôn luyện phỏng vấn hoặc tổng hợp bề mặt thường ghép sẵn kết luận mà lược bỏ bối cảnh lịch sử khiến người học tin nhầm rằng một lựa chọn thiết kế luôn hiển nhiên. Quy trình nghiên cứu vì thế ưu tiên đặc tả gốc, RFC, tài liệu kiến trúc chính thức và phân tích của đội ngũ bảo trì cốt lõi, dù tốc độ thu thập chậm hơn và có thể bị chặn truy cập tại tường thu phí hoặc mã `403`. Khi gặp rào cản truy cập, phiên học chấp nhận dừng hỏi đoạn trích từ người học thay vì rơi trở lại các bài tóm tắt chất lượng thấp.

## 2. Đánh đổi giữa kỷ luật dừng cứng và tốc độ hội thoại

### 2.1. Lý do tồn tại của ba chốt dừng cứng mặc định

Một quy trình nhiều chặng rất dễ bị mô hình ngôn ngữ đẩy trôi một mạch từ khóa nghiên cứu qua tự thiết kế đến dựng cây kiến thức chỉ trong một lượt trả lời dài, dẫn tới việc chính mô hình tự trả lời câu hỏi nền tảng và tự điền sẵn `01-my-design.md`. Khi hiện tượng tự điền xảy ra, giá trị cốt lõi của việc tự suy luận trước khi xem đáp án bị triệt tiêu hoàn toàn, dù tốc độ phản hồi có vẻ mượt hơn.

Vì vậy, bộ điều phối tại `SKILL.md` quy định ba điểm dừng cứng mặc định tại `Scope Lock`, `Prerequisite Gate` và trước khi tạo `01-my-design.md`. Ngay cả khi lời nhắc mở đầu có nêu mục tiêu dài hạn như dựng cây kiến thức hay kiểm tra hiểu sâu, mục tiêu đó vẫn được xử lý qua nhiều lượt tương tác chứ không làm vô hiệu hóa chốt dừng. Ở chiều ngược lại, một số người dùng đã nắm chắc lý thuyết hoặc chỉ muốn có khung mẫu tham khảo để phản biện; thẻ ghi đè `[USER-SKIPPED]` và `[AUTO-SELECTED]` được thiết kế như van xả minh bạch để đáp ứng nhu cầu đó mà vẫn đánh dấu rõ phần nào không phải do người học tự suy luận.

### 2.2. Nguồn sự thật duy nhất tại `tree-progress.md` so với tách tệp theo nhánh

Ở giai đoạn thiết kế sổ tay học tập, dữ liệu giảng dạy và câu hỏi gợi mở có thể được tổ chức theo hai phương án: tách thành nhiều tệp ghi chú riêng theo từng nhánh hoặc gom toàn bộ cấu trúc trạng thái, tóm tắt cơ chế, `Socratic Probes` và lỗ hổng mở vào duy nhất `tree-progress.md`. Phương án tách tệp giúp mỗi tệp ngắn hơn khi một chủ đề kéo dài trên mười nhánh, nhưng lại buộc phiên `/feynman resume` phải quét nhiều tệp rời rạc và dễ bỏ sót các lỗ hổng chéo giữa các nhánh.

Phương án lưu tập trung trong một tệp `tree-progress.md` duy nhất được chọn nhằm bảo đảm toàn bộ trạng thái chuyển pha (`Scope Lock`, `Prerequisite Gate`, `Teaching`, `Feynman Check`), phần `Deferred Tracks`, hàng `[PREREQ]` và log kiểm chứng được khôi phục trong một lần đọc duy nhất. Nhờ yêu cầu gộp tại chỗ ở Chặng 3 thay vì ghi đè, các ghi chú nền tảng hay thẻ ghi đè ở chặng trước luôn được bảo toàn xuyên suốt vòng đời chủ đề.

## 3. Phân loại lựa chọn thiết kế và cơ chế kiểm chứng hiểu thật

### 3.1. Phân biệt tất yếu kỹ thuật và khóa lịch sử

Không phải mọi chi tiết trong một hệ thống lớn đều bắt nguồn từ toán học hay vật lý thuần túy; nhiều giao diện tồn tại chỉ vì quyết định tương thích ngược hoặc ranh giới tổ chức ban đầu. Hướng dẫn tại `references/2-teach.md` yêu cầu mọi cơ chế được phân loại tường minh thành `Forced`, `Frozen Accident`, `Serendipitous` hoặc `Convergent` nhằm ngăn người học lãng phí công sức tìm logic sâu xa cho những điểm thực chất là ràng buộc lịch sử cố định.

### 3.2. Lý do kết hợp bóc thuật ngữ với điểm gãy của phép tương đồng

Người học có thể ghi nhớ trôi chảy các thuật ngữ chuyên ngành mà vẫn không giải thích được quan hệ nhân quả bên dưới. Vòng kiểm tra tại `references/4-feynman-check.md` không sử dụng danh sách từ cấm cố định sẵn mà chọn chính các thuật ngữ người học vừa tự viết ra để buộc họ diễn đạt lại bằng ngôn ngữ đời thường, sau đó đẩy phép tương đồng đi tới điểm gãy và kiểm chứng trên một tình huống mới. Cách làm này phơi bày đúng bước nhảy nhân quả còn thiếu để chuyển thành danh sách đầu mục hành động trong `Things I Don't Know`.
