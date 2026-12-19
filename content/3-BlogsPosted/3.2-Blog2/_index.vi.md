---
title: "Blog 2"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Khi Serverless không báo lỗi nhưng công việc vẫn thất bại: Retry, DLQ, Idempotency và CloudWatch

- Ngày đăng: 18/12/2026
- Link bài viết trên AWS Study Group: <https://www.facebook.com/groups/660548818043427/?multi_permalinks=2374940433270915&locale=vi_VN>

### Tóm tắt nội dung
Bài blog chia sẻ kinh nghiệm thiết kế độ tin cậy cho các tác vụ Serverless chạy theo lịch trong quá trình làm đồ án thu thập dữ liệu và gửi bản tin tự động trên AWS. Nội dung tập trung vào hai rủi ro thường gặp khi API ngoài chập chờn: lỗi âm thầm không kịp phát hiện và xử lý trùng dữ liệu do cơ chế tự động thử lại, cùng cách kết hợp Retry, Dead-Letter Queue (DLQ), Idempotency trong DynamoDB và giám sát qua CloudWatch.

### Các điểm kỹ thuật chính
* Phân tách hai tầng Retry và DLQ giữa EventBridge Scheduler (lỗi không chuyển được sự kiện tới Lambda, giới hạn thử lại tối đa 2 lần và tuổi sự kiện 1 giờ) với AWS Lambda asynchronous invocation (lỗi thực thi bên trong hàm, thiết lập 0-2 lần thử lại và On-failure Destination).
* Lưu ý rằng DLQ không tự sửa lỗi; mọi sự kiện thất bại rơi vào DLQ cần được kiểm tra nguyên nhân gốc trước khi đưa trở lại hệ thống.
* Áp dụng Idempotency bằng DynamoDB với khóa định danh theo ngày gửi, mã bản tin, người nhận và biểu thức điều kiện attribute_not_exists, kết hợp quản lý trạng thái, thời hạn khóa, trường hợp chưa xác định kết quả gửi và TTL để dọn bản ghi hết hạn.
* Cấu hình CloudWatch Alarm với TreatMissingData = notBreaching cho các khung giờ không chạy, đồng thời bổ sung cơ chế kiểm tra hoàn thành độc lập theo lịch (thống nhất múi giờ Asia/Ho_Chi_Minh) để phát hiện cả trường hợp Scheduler không kích hoạt hoặc code bắt lỗi rồi thoát thành công.

### Minh chứng bài đăng
![Minh chứng Blog 2](/images/3-BlogsPosted/blog-2.png)

### Tài liệu tham khảo
1. AWS Lambda - How Lambda handles errors and retries with asynchronous invocation: <https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html>
2. Amazon EventBridge Scheduler - Configuring a dead-letter queue: <https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html>
3. AWS Well-Architected Framework - Make mutating operations idempotent: <https://docs.aws.amazon.com/wellarchitected/latest/framework/rel04-bp04.html>
4. Amazon DynamoDB - Condition expressions: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html>
5. Amazon CloudWatch - Configuring how CloudWatch alarms treat missing data: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html>
