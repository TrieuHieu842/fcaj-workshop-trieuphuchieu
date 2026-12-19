---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Thiết kế giải pháp cho bài toán pipeline gửi thông báo thời tiết định kỳ theo hướng Serverless.
* Tìm hiểu cơ chế xử lý lỗi (Retry, Dead-Letter Queue) và chống xử lý trùng (Idempotency).

### Các công việc triển khai trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Day 1 | - Xác định luồng xử lý cho bài toán gửi thông báo thời tiết buổi sáng.<br>- So sánh chi phí và độ phức tạp giữa AWS Step Functions với EventBridge Scheduler kết hợp Lambda; lựa chọn EventBridge Scheduler + Lambda cho giai đoạn hiện tại. | 23/11/2026 | 23/11/2026 | 1. <https://aws.amazon.com/step-functions/pricing/><br>2. <https://aws.amazon.com/eventbridge/pricing/> |
| Day 2 | - Tìm hiểu cơ chế retry của Lambda asynchronous invocation và cấu hình DLQ trên EventBridge Scheduler.<br>- Tìm hiểu điều kiện ghi attribute_not_exists trong DynamoDB để đảm bảo idempotency. | 24/11/2026 | 24/11/2026 | 1. <https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html><br>2. <https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html><br>3. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html> |
| Day 3 | - Thiết kế schema bảng DynamoDB (bảng Subscribers nhóm theo district và bảng lưu trạng thái Idempotency).<br>- Viết script Python kiểm thử gọi Weather API ở máy cá nhân trước khi tích hợp lên Lambda. | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html> |

### Kết quả đạt được tuần 8

* Chốt được kiến trúc Serverless Batch Pipeline gọn nhẹ và tối ưu chi phí.
* Hoàn thiện thiết kế bảng DynamoDB và phương án đảm bảo độ tin cậy (DLQ, Idempotency) để triển khai ở Tuần 9.
