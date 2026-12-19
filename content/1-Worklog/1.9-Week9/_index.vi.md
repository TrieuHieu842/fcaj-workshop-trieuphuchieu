---
title: "Worklog Tuần 9"
date: 2026-11-26
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Tìm hiểu và cài đặt các dịch vụ cho dự án Serverless Batch Pipeline.
* Viết bài Blog liên quan tới chủ đề làm project.

### Các công việc triển khai trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Day 1 | - Thực hành:<br>&emsp;+ Tạo bảng DynamoDB Subscribers với sparse GSI (active_district làm PK, user_id làm SK) và bảng Idempotency | 26/11/2026 | 26/11/2026 | 1. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/gsi-throttling.html><br>2. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-indexes-general.html> |
| Day 2 | - Thực hành:<br>&emsp;+ Triển khai hàm Lambda gom subscriber theo khu vực, giảm số lần gọi Weather API từ 25 xuống 3 lần trên dataset thử nghiệm gồm 25 subscriber thuộc 3 khu vực | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html> |
| Day 3 | - Vẽ sơ đồ kiến trúc hệ thống bằng draw.io.<br>- Viết và đăng Blog 1 (Thiết kế Serverless Batch Pipeline với EventBridge Scheduler và DynamoDB GSI) lên nhóm AWS Study Group VN. | 27/11/2026 | 28/11/2026 | 1. <https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html><br>2. [Bài viết Blog 1](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351171968981095&locale=vi_VN) |
| Day 4 | - Cấu hình EventBridge Scheduler chạy định kỳ 06:30 theo múi giờ Việt Nam (Flexible time window: OFF).<br>- Kiểm thử điều kiện ghi attribute_not_exists để xác nhận các lần gọi lặp lại không xử lý trùng. | 29/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule.html> |
| Day 5 | - Rà soát và thu hẹp IAM Role của Lambda theo nguyên tắc Least Privilege (chỉ cấp quyền thao tác trên hai bảng DynamoDB liên quan và CloudWatch Logs). | 01/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html> |

### Kết quả đạt được tuần 9

* Triển khai thành công luồng xử lý chính EventBridge Scheduler -> Lambda -> DynamoDB và tối ưu số lần gọi Weather API.
* Xuất bản hoàn chỉnh Blog 1 lên cộng đồng AWS Study Group VN.
