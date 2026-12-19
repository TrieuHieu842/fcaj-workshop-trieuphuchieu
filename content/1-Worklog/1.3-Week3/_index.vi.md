---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

* Tìm hiểu cách khởi tạo máy ảo Amazon EC2 và kết nối SSH.
* Tìm hiểu cấu trúc VPC mặc định, Security Group và quản lý ổ đĩa EBS.

### Các công việc triển khai trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Day 1 | - Tìm hiểu Amazon EC2 cơ bản (AMI, Instance Types, Key Pair).<br>- Thực hành:<br>&emsp;+ Khởi tạo EC2 instance t2.micro (Free Tier, Amazon Linux) và tải file key pair | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html> |
| Day 2 | - Tìm hiểu cách Security Group kiểm soát lưu lượng vào/ra trên EC2.<br>- Thực hành:<br>&emsp;+ Cấu hình Inbound rule (port 22) trong Security Group và kết nối SSH từ máy cá nhân | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html> |
| Day 3 | - Tìm hiểu các thành phần trong VPC mặc định (Subnet, Route Table, Internet Gateway, Public IP) để nắm cơ chế kết nối Internet của EC2. | 21/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/default-vpc.html> |
| Day 4 | - Đọc tổng quan khái niệm và trường hợp sử dụng của VPC Peering. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html> |
| Day 5 | - Thực hành:<br>&emsp;+ Tạo và gắn EBS volume vào EC2 instance<br>&emsp;+ Tháo EBS volume, xóa volume thử nghiệm và Terminate EC2 instance<br>- Kiểm tra lại Billing Console để đảm bảo không phát sinh chi phí ngoài dự kiến. | 24/10/2026 | 24/10/2026 | 1. <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-attaching-volume.html><br>2. <https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html> |

### Kết quả đạt được tuần 3

* Khởi tạo và kết nối thành công tới EC2 instance thông qua SSH và Security Group.
* Hiểu được cơ chế định tuyến cơ bản của VPC và thực hành dọn dẹp tài nguyên EC2/EBS sau khi kiểm thử.
