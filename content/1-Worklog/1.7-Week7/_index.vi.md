---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Tìm hiểu chuyên sâu hơn về Amazon DynamoDB (thiết kế khóa và Global Secondary Index).
* Tìm hiểu các dịch vụ trigger Serverless (API Gateway, EventBridge Scheduler) và quy chuẩn vẽ sơ đồ kiến trúc AWS.

### Các công việc triển khai trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Day 1 | - Tìm hiểu Amazon DynamoDB cơ bản (Table, Item, Attribute, Partition Key, Sort Key).<br>- Thực hành:<br>&emsp;+ Tạo bảng DynamoDB thử nghiệm trên Console và thêm dữ liệu JSON mẫu | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html> |
| Day 2 | - Tìm hiểu sự khác biệt giữa Query và Scan, nguyên tắc thiết kế theo access pattern và Global Secondary Index (GSI).<br>- Thực hành:<br>&emsp;+ Tạo GSI thử nghiệm và thực hiện Query theo thuộc tính phụ | 17/11/2026 | 18/11/2026 | 1. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-query-scan.html><br>2. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> |
| Day 3 | - Tìm hiểu tổng quan Amazon API Gateway và Amazon EventBridge Scheduler để kích hoạt AWS Lambda. | 19/11/2026 | 20/11/2026 | 1. <https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html><br>2. <https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html> |
| Day 4 | - Xem hướng dẫn thiết kế sơ đồ kiến trúc chuẩn icon AWS trên draw.io. | 21/11/2026 | 21/11/2026 | — |

### Kết quả đạt được tuần 7

* Nắm được cách thiết kế Partition Key, Sort Key và GSI trong DynamoDB để truy vấn hiệu quả thay cho Scan.
* Hiểu được các lựa chọn trigger phổ biến cho AWS Lambda và định hướng lựa chọn đề tài Serverless cho Workshop cá nhân.
