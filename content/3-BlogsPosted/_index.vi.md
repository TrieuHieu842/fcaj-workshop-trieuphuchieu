---
title: "Các bài blogs đã đăng"
date: 2026-10-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

### Tổng hợp các bài Blog đã xuất bản

Mục này tổng hợp 2 bài blog kỹ thuật đã nghiên cứu và đăng tải lên nhóm cộng đồng [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

1. [Blog 1 - Thiết kế Serverless Batch Pipeline với EventBridge Scheduler và DynamoDB GSI](3.1-blog1/)
   - Phân tích các quyết định kiến trúc (EventBridge Scheduler, DLQ & idempotency, sparse GSI và gom nhóm subscriber theo khu vực) khi xây dựng hệ thống thông báo thời tiết định kỳ. [Xem bài đăng](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351171968981095&locale=vi_VN)
2. [Blog 2 - Khi Serverless không báo lỗi nhưng công việc vẫn thất bại: Retry, DLQ, Idempotency và CloudWatch](3.2-blog2/)
   - Phân tích cách tách hai tầng Retry/DLQ giữa EventBridge Scheduler và AWS Lambda, kiểm soát gửi trùng bằng DynamoDB Conditional Write kết hợp TTL, và giám sát hoàn thành tác vụ định kỳ qua CloudWatch. [Xem bài đăng](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2374940433270915&locale=vi_VN)
