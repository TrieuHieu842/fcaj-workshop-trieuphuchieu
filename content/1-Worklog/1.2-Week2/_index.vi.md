---
title: "Worklog Tuần 2"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

* IAM, Billing, S3 & CLI
* Quản lý truy cập và lưu trữ cơ bản trên AWS

### Các công việc triển khai trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Day 1 | - Tìm hiểu về AWS IAM.<br>- Thực hành:<br>&emsp;+ Tạo IAM Groups, Policies, Users<br>&emsp;+ Đăng nhập tài khoản user IAM vào trình duyệt<br>&emsp;+ Triển khai IAM Roles (IAM identity management, AWS policy attachment methods, inline policy implementation, IAM user authentication, role assumption and switching) | 12/10/2026 | 14/10/2026 | 1. <https://docs.aws.amazon.com/IAM/latest/UserGuide/id.html><br>2. <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> |
| Day 2 | - Tìm hiểu Amazon S3 cơ bản (Buckets, Objects, quy tắc đặt tên, Block Public Access và Versioning).<br>- Thực hành:<br>&emsp;+ Tạo S3 bucket và upload dữ liệu thử nghiệm<br>&emsp;+ Bật Versioning, kiểm tra cấu hình quyền truy cập rồi xóa bucket sau khi hoàn thành | 15/10/2026 | 15/10/2026 | 1. <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html><br>2. <https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html><br>3. <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html> |
| Day 3 | - Thực hành cấu hình và sử dụng AWS CLI:<br>&emsp;+ Cấu hình Access Key, Secret Key và Region mặc định bằng aws configure<br>&emsp;+ Kiểm tra kết nối bằng aws sts get-caller-identity và aws s3 ls | 16/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html> |
| Day 4 | - Tìm hiểu tổng quan các gói AWS Support và các khái niệm cơ bản trong AWS Billing. | 17/10/2026 | 17/10/2026 | 1. <https://aws.amazon.com/premiumsupport/plans/><br>2. <https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html> |

### Kết quả đạt được tuần 2

* Nắm được cách quản lý danh tính và phân quyền cơ bản với IAM Users, Groups, Policies và Roles.
* Cấu hình thành công AWS CLI và thực hiện được các thao tác cơ bản với Amazon S3.
