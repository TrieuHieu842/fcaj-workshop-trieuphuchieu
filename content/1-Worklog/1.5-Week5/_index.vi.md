---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Tìm hiểu dịch vụ cơ sở dữ liệu quản lý sẵn (Amazon RDS) và khái niệm caching.
* Làm quen với AWS Lambda và CloudWatch Logs cho các tác vụ Serverless.

### Các công việc triển khai trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Day 1 | - Tìm hiểu sự khác biệt giữa Amazon RDS và tự cài đặt database trên EC2.<br>- Thực hành:<br>&emsp;+ Khởi tạo một RDS MySQL Free Tier để xem cấu hình Endpoint và Security Group<br>&emsp;+ Xóa RDS instance (không giữ final snapshot) sau khi kiểm tra xong | 02/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html> |
| Day 2 | - Đọc tổng quan về Amazon ElastiCache (Redis, Memcached) và các trường hợp sử dụng bộ nhớ đệm. | 04/11/2026 | 04/11/2026 | <https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html> |
| Day 3 | - Tìm hiểu nguyên lý hoạt động của AWS Lambda (event-driven, hàm handler, đối tượng event và context).<br>- Thực hành:<br>&emsp;+ Tạo một hàm AWS Lambda sử dụng Python trên Console<br>&emsp;+ Tạo JSON test event và chạy kiểm thử kết quả trả về | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html> |
| Day 4 | - Tìm hiểu cách AWS Lambda đẩy log về Amazon CloudWatch Logs.<br>- Thực hành:<br>&emsp;+ Kiểm tra Log Groups và Log Streams tại /aws/lambda/...<br>&emsp;+ Theo dõi các chỉ số cơ bản (Invocations, Duration, Errors) khi chạy thử lỗi | 06/11/2026 | 07/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html> |

### Kết quả đạt được tuần 5

* Nắm được quy trình khởi tạo và dọn dẹp Amazon RDS đúng cách để tránh phát sinh chi phí.
* Viết và chạy thử thành công hàm Lambda Python đầu tiên, đồng thời biết cách đọc log lỗi trên CloudWatch.
