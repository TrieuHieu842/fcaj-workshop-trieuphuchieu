---
title: "Blog 1"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Thiết kế Serverless Batch Pipeline với EventBridge Scheduler và DynamoDB GSI: một vài quyết định kiến trúc từ quá trình triển khai

- **Ngày đăng:** 27/11/2026
- **Link bài viết trên AWS Study Group:** <https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351171968981095&locale=vi_VN>

### Tóm tắt nội dung
Bài blog trình bày quá trình thiết kế một serverless batch pipeline phục vụ việc gửi thông báo thời tiết định kỳ cho người dùng đã đăng ký. Thông qua quá trình triển khai, bài viết phân tích các quyết định kiến trúc liên quan đến việc lựa chọn EventBridge Scheduler thay cho Step Functions, thiết kế cơ chế retry và idempotency, tối ưu DynamoDB Global Secondary Index (GSI) theo access pattern, cũng như giảm số lần gọi Weather API bằng cách nhóm subscriber theo khu vực. Mục tiêu là xây dựng một hệ thống đơn giản, tiết kiệm và dễ mở rộng, đồng thời chủ động xử lý các vấn đề về độ tin cậy và khả năng mở rộng ngay từ giai đoạn đầu.

### Các điểm kỹ thuật chính
* Lựa chọn EventBridge Scheduler kết hợp AWS Lambda thay cho Step Functions dựa trên độ phức tạp thực tế của workload, đồng thời cấu hình lịch chạy định kỳ theo múi giờ Việt Nam.

* Phân tích cơ chế retry ở cả EventBridge Scheduler và Lambda asynchronous invocation, triển khai DLQ, failure destination và idempotency nhằm hạn chế xử lý trùng lặp và tăng khả năng phục hồi khi xảy ra lỗi.

* Thiết kế DynamoDB GSI theo access pattern với active_district làm Partition Key và user_id làm Sort Key, sử dụng sparse index để truy vấn subscriber đang hoạt động theo khu vực.

* Tối ưu application logic bằng cách nhóm subscriber theo district và tái sử dụng dữ liệu thời tiết, giảm số lần gọi API từ 25 xuống 3 lần trên dataset thử nghiệm gồm 25 subscriber thuộc 3 khu vực.

* Phân tích giới hạn của kiến trúc single-Lambda và các hướng mở rộng trong tương lai như SQS, xử lý song song theo district, shard và Distributed Map khi workload tăng lên.

### Minh chứng bài đăng
![Minh chứng Blog 1](/images/3-BlogsPosted/blog-1.png)

### Tài liệu tham khảo
1. AWS Step Functions Pricing:  https://aws.amazon.com/step-functions/pricing/
2. Amazon EventBridge Pricing: https://aws.amazon.com/eventbridge/pricing/
3. Distributed Map – ItemReader: https://docs.aws.amazon.com/step-functions/latest/dg/input-output-itemreader.html
4. Invoke a Lambda Function on a Schedule: https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html
5. EventBridge Scheduler – Managing Schedules: https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule.html
6. Configuring a Schedule's Dead-Letter Queue: https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html
7. Amazon DynamoDB – USENIX ATC 2022: https://www.usenix.org/conference/atc22/presentation/elhemali
8. GSI Write Throttling and Back Pressure: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/gsi-throttling.html