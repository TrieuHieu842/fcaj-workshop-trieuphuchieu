---
title: "Worklog Tuần 10"
date: 2026-12-03
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Kiểm tra cấu hình CloudWatch Logs, cảnh báo lỗi và theo dõi chi phí Free Tier.
* Chuẩn hóa lại repository báo cáo Hugo theo quy định chấm điểm của FCAJ.
* Khởi động dự án AgriPulse theo vai trò TV1 – Cloud Data Engineer với AWS SAM và bảng SourceData.

### Các công việc triển khai trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Day 1 | - Tìm hiểu thiết lập Log Retention cho CloudWatch Log Groups và cấu hình CloudWatch Alarm gửi thông báo qua email.<br>- Kiểm tra Billing và Free Tier usage để theo dõi chi phí của các dịch vụ Serverless đã triển khai. | 03/12/2026 | 03/12/2026 | 1. <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html><br>2. <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html><br>3. <https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/tracking-free-tier-usage.html> |
| Day 2 | - Rà soát bộ tiêu chí chấm điểm FCAJ đối với Worklog, Blogs, Events, Proposal và Workshop.<br>- Đọc tổng quan 5 trụ cột của AWS Well-Architected Framework để đối chiếu với kiến trúc hiện tại. | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |
| Day 3 | - Cập nhật link bài đăng và hình ảnh minh chứng cho Blog 1, đồng thời chuẩn hóa nội dung Worklog và tài liệu tham khảo chính thức từ AWS trên Hugo repository. | 05/12/2026 | 05/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html> |
| Day 4 | - Tìm hiểu AWS SAM / CloudFormation cơ bản và quyền IAM PassRole khi triển khai nhóm.<br>- Chốt schema v1 của AgriPulse, kiểm tra nguồn dữ liệu giá/thời tiết và coverage các API Open-Meteo. | 06/12/2026 | 07/12/2026 | 1. <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html><br>2. <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html><br>3. <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html> |
| Day 5 | - Tìm hiểu DynamoDB Streams, TTL và chế độ On-Demand RRU/WRU.<br>- Dựng SAM stack DEV agripulse-dev-tv1 (bảng SourceData, Lambda DataCollector, lịch EventBridge Scheduler) chạy với fixture. | 08/12/2026 | 09/12/2026 | 1. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html><br>2. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> |

### Kết quả đạt được tuần 10

* Kiểm soát được mức tiêu thụ tài nguyên nằm trong giới hạn Free Tier / Budget đã thiết lập.
* Hoàn thiện và đồng bộ song ngữ mục Worklog tới ngày 05/12/2026 cùng thông tin Blog 1 trên trang báo cáo.
* Dựng khung DEV stack cho phân hệ thu thập dữ liệu TV1 của AgriPulse.
