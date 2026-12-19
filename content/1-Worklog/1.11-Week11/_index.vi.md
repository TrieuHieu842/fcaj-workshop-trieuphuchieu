---
title: "Worklog Tuần 11"
date: 2026-12-10
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Tích hợp stack INT của TV1 (agripulse-int-data) với TV2, hoàn thiện backfill và cơ chế kiểm soát độ tin cậy dữ liệu.
* Tìm hiểu tổng quan các dịch vụ của các phân hệ khác trong AgriPulse (CloudFront OAC, API Gateway HTTP API, DynamoDB Transactions, Lambda SQS scaling, Amazon SES), tham dự Event 2 và kiểm thử tích hợp.

### Các công việc triển khai trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Day 1 | - Triển khai stack agripulse-int-data và bàn giao SourceTableName, SourceTableArn, SourceStreamArn cho TV2.<br>- Tìm hiểu tổng quan các dịch vụ phân hệ khác dùng trong AgriPulse (CloudFront OAC truy cập S3 private, API Gateway HTTP API CORS, DynamoDB Transactions, Lambda SQS scaling, Amazon SES Sandbox). | 10/12/2026 | 11/12/2026 | 1. <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html><br>2. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html><br>3. <https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html><br>4. <https://docs.aws.amazon.com/ses/latest/dg/Welcome.html> |
| Day 2 | - Tham dự Event 2 (Cloud Mastery x FCAJ - CloudOps Thực Chiến) tại Bitexco.<br>- Thực hiện backfill dữ liệu lịch sử, kiểm tra bản ghi HEALTH, LATEST, SNAPSHOT, cơ chế retry, TTL 30 ngày và bật lịch EventBridge Scheduler có kiểm soát. | 12/12/2026 | 13/12/2026 | 1. <https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html><br>2. <https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule.html> |
| Day 3 | - Chạy các kịch bản kiểm thử tích hợp, kiểm tra CloudWatch Logs, Metrics, Alarms và tổng hợp thông số sử dụng của TV1 phục vụ AWS Pricing Calculator. | 14/12/2026 | 15/12/2026 | 1. <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html><br>2. <https://calculator.aws/> |
| Day 4 | - Rà soát IAM Role theo nguyên tắc Least Privilege cho TV1 và kiểm tra chi phí thực tế DEV/INT trên Billing và Cost Explorer. | 16/12/2026 | 16/12/2026 | <https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html> |

### Kết quả đạt được tuần 11

* Đưa agripulse-int-data vào luồng tích hợp chung, kiểm thử xong pipeline thu thập và giám sát CloudWatch.
* Hoàn thành tham dự Event 2, nắm được cách phối hợp các dịch vụ toàn hệ thống và chuẩn bị số liệu kiểm thử, dự toán chi phí.
