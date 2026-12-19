---
title: "Worklog Tuần 4"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

* Thực hành thiết kế VPC tùy chỉnh gồm Public Subnet và Private Subnet.
* Tìm hiểu cách cấp quyền cho EC2 bằng IAM Role và tổng quan S3 Static Website, CloudFront.

### Các công việc triển khai trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Day 1 | - Tìm hiểu cách chia dải CIDR, Public/Private Subnet, Route Table và Internet Gateway.<br>- Thực hành:<br>&emsp;+ Tạo VPC tùy chỉnh (10.0.0.0/16) gồm 1 Public Subnet và 1 Private Subnet<br>&emsp;+ Gắn Internet Gateway, cấu hình Route Table cho Public Subnet và xóa VPC sau khi kiểm tra | 26/10/2026 | 27/10/2026 | 1. <https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html><br>2. <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html> |
| Day 2 | - Tìm hiểu IAM Roles for Amazon EC2 (Instance Profile) để cấp quyền cho ứng dụng chạy trên EC2 thay vì lưu Access Key.<br>- Đọc tổng quan AWS Systems Manager Session Manager để kết nối an toàn không cần mở port 22. | 28/10/2026 | 29/10/2026 | 1. <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html><br>2. <https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html> |
| Day 3 | - Tìm hiểu S3 Static Website Hosting và tổng quan dịch vụ CDN Amazon CloudFront.<br>- Đọc sơ lược về Amazon Lightsail và trường hợp sử dụng. | 30/10/2026 | 30/10/2026 | 1. <https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html><br>2. <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> |

### Kết quả đạt được tuần 4

* Tự cấu hình được VPC gồm Public/Private Subnet và phân biệt rõ vai trò của Route Table với Security Group.
* Nắm được nguyên tắc cấp quyền an toàn cho EC2 thông qua IAM Role.
