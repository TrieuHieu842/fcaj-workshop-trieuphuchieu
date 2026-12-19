---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Tìm hiểu các khái niệm bảo mật cơ bản trên AWS (Shared Responsibility Model, KMS, Secrets Manager).
* Tìm hiểu dịch vụ hàng đợi/thông báo (Amazon SQS, Amazon SNS) và tham gia sự kiện ngày 14/11/2026.

### Các công việc triển khai trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Day 1 | - Tìm hiểu Mô hình trách nhiệm chia sẻ (Shared Responsibility Model) giữa AWS và người dùng. | 09/11/2026 | 09/11/2026 | <https://aws.amazon.com/compliance/shared-responsibility-model/> |
| Day 2 | - Đọc tổng quan về AWS Secrets Manager, Parameter Store, AWS KMS và Security Hub để nắm cách quản lý API key và mã hóa dữ liệu. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html> |
| Day 3 | - Tìm hiểu khái niệm hàng đợi với Amazon SQS (visibility timeout, polling và Dead-Letter Queue). | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> |
| Day 4 | - Tìm hiểu cơ chế pub/sub với Amazon SNS.<br>- Thực hành:<br>&emsp;+ Tạo SNS Topic thử nghiệm và đăng ký email cá nhân nhận thông báo<br>&emsp;+ Xác nhận subscription, gửi thử thông báo kiểm tra và xóa topic sau khi hoàn tất | 12/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| Day 5 | - Tham gia sự kiện Cloud Mastery – Xây dựng và vận hành AI Agent ngày 14/11/2026, ghi chép nội dung chính và chụp ảnh check-in làm minh chứng. | 14/11/2026 | 14/11/2026 | — |

### Kết quả đạt được tuần 6

* Phân biệt được vai trò của SQS (xử lý bất đồng bộ, Dead-Letter Queue) và SNS (gửi thông báo/cảnh báo).
* Nắm được nguyên tắc bảo mật cơ bản theo Shared Responsibility Model và cách lưu trữ thông tin nhạy cảm an toàn.
