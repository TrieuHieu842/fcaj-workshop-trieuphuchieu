---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event 2: Cloud Mastery x FCAJ - CloudOps Thực Chiến

| Thông tin | Chi tiết |
| --- | --- |
| Tên sự kiện | Cloud Mastery x FCAJ - CloudOps Thực Chiến |
| Đơn vị tổ chức | Đại học FPT và First Cloud AI Journey (FCAJ) |
| Diễn giả | Duy Khánh, Phúc Khang, Lê Tấn Lực, Nguyễn Văn Duy Khiêm, Đỗ Hoàng Hiếu |
| Ngày tổ chức | Thứ Bảy, 12/12/2026 |
| Thời gian | 9:00 - 12:00 |
| Địa điểm | Tầng 26, tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh |
| Hình thức | Workshop kỹ thuật trực tiếp |
| Vai trò tham gia | Người tham dự |

### Tổng quan sự kiện

Buổi workshop CloudOps thuộc chuỗi sự kiện Cloud Mastery do Đại học FPT phối hợp cùng First Cloud AI Journey (FCAJ) tổ chức tại tòa nhà Bitexco. Chương trình có gần 200 sinh viên tham dự, gồm bốn phiên chia sẻ thực tế về vận hành hệ thống trên AWS và phần thi tương tác củng cố kiến thức ở cuối buổi.

### Nội dung chính tiếp thu

1. Phiên 1: From Secure Code to Safe Release - Duy Khánh 
Phiên mở đầu hệ thống hóa quy trình đưa mã nguồn ra môi trường vận hành an toàn tại doanh nghiệp qua các lớp kiểm soát liên tiếp:

* Secure Code (Shift-Left Security): Tích hợp công cụ quét lỗ hổng bảo mật (như Snyk) ngay từ bước viết code để phát hiện sớm rủi ro trước khi hợp nhất mã nguồn.
* Build Safety, Deploy Safety và Release Safety: Tách rõ các chốt an toàn qua từng bước từ kiểm tra đóng gói bản build, triển khai không gián đoạn (Rolling, Blue/Green, Canary) đến kiểm soát phạm vi phát hành bằng Feature Flag để có thể rollback nhanh khi phát sinh sự cố.

![Phiên 1 - From Secure Code to Safe Release](/images/events/event-2-ss1.jpg "Phiên 1: From Secure Code to Safe Release")

2. Phiên 2: Beyond Traditional CloudOps on AWS (Build - Break - Heal) - Phúc Khang

Giải quyết bài toán quá tải khi đội ngũ CloudOps truyền thống phải xử lý yêu cầu thủ công, diễn giả trình bày hướng chuyển dịch sang vận hành tự động qua ba chặng:

* Build: Chuẩn hóa nền tảng tự phục vụ (Internal Developer Platform như Backstage) và dựng môi trường tạm tự động theo từng Pull Request.
* Break: Chủ động kiểm thử khả năng chịu lỗi có kiểm soát bằng Chaos Engineering với AWS Fault Injection Service (AWS FIS).
* Heal: Xây dựng vòng lặp tự phục hồi khép kín hướng tới Agentic Ops để giảm phụ thuộc vào thao tác xử lý thủ công.

3. Phiên 3: VPC Peering & Transit Gateway: Connecting the Sky - Lê Tấn Lực & Nguyễn Văn Duy Khiêm

Từ bài toán tách biệt đa tài khoản trong môi trường ngân hàng, hai diễn giả đi từ thiết kế VPC đơn lẻ đến kết nối mạng mở rộng:

* Triển khai VPC, giao tiếp giữa các VPC và VPC Peering (Lê Tấn Lực): Cách thiết kế VPC riêng cho từng hệ thống/môi trường, cơ chế cho phép các VPC giao tiếp với nhau và áp dụng VPC Peering cho kết nối trực tiếp điểm-điểm khi số lượng VPC còn ít.
* AWS Transit Gateway và kết nối tập trung (Nguyễn Văn Duy Khiêm): Giải quyết nhược điểm chồng chéo của Peering khi số lượng tài khoản tăng lên bằng mô hình hub-and-spoke với AWS Transit Gateway, kết hợp Inspection VPC và Hybrid Cloud (VPN / Direct Connect) để tối ưu cả bảo mật lẫn chi phí vận hành.

![Phiên 3 - VPC Peering & Transit Gateway](/images/events/event-2-ss3.jpg "Phiên 3: VPC Peering & Transit Gateway: Connecting the Sky")

4. Phiên 4: Collapse or Survive: Khi một Availability Zone (AZ) sập - Đỗ Hoàng Hiếu

Phiên cuối phân tích lý do nhiều kiến trúc Multi-AZ đúng trên thiết kế nhưng vẫn gặp sự cố ngoài thực tế:

* Gray Failure và mục tiêu phục hồi: Nhận diện dạng lỗi xám (hệ thống suy giảm từng phần thay vì ngắt hoàn toàn) và xác định rõ các chỉ số RTO, RPO, SLO khi thiết kế hệ thống.
* Static Stability và cô lập AZ sự cố: Duy trì sẵn năng lực dự phòng tĩnh thay vì phụ thuộc vào auto-scaling trong lúc xảy ra sự cố, đồng thời sử dụng Amazon Application Recovery Controller (ARC) Zonal Shift để chuyển hướng lưu lượng khỏi AZ đang gặp lỗi.

5. Hoạt động tổng kết cuối buổi

Cuối chương trình, tham gia phần game tương tác "Đồng lòng diệt Boss" trên nền tảng do đội ngũ FCAJ tự phát triển để ôn tập các kiến thức vừa tiếp thu.

### Bài học rút ra và định hướng áp dụng

* An toàn vận hành không chỉ nằm ở bước deploy mà phải kiểm soát xuyên suốt từ Secure Code đến Build Safety, Deploy Safety và Release Safety.
* Vận hành CloudOps hiện đại theo hướng Build - Break - Heal giúp chủ động phát hiện điểm yếu trước khi sự cố thật xảy ra thay vì xử lý bị động.
* Việc chọn VPC Peering hay AWS Transit Gateway phụ thuộc vào số lượng VPC/tài khoản, yêu cầu kiểm tra lưu lượng qua Inspection VPC và chi phí duy trì.
* Thiết kế Multi-AZ thực chất đòi hỏi tính đến Gray Failure, nguyên tắc Static Stability và cơ chế chuyển vùng nhanh như ARC Zonal Shift.
* Định hướng áp dụng vào công việc thực tế: Các nguyên tắc này được áp dụng vào việc rà soát chặt quyền IAM và dữ liệu đầu vào trước khi deploy, tách riêng stack DEV dùng fixture với môi trường INT, chủ động kiểm thử kịch bản lỗi (API timeout, retry, DLQ, dữ liệu cũ) và gắn cảnh báo CloudWatch theo các ngưỡng tin cậy rõ ràng.

### Hình ảnh Check-in và Kỷ niệm

Ảnh check-in tại hội trường sự kiện tầng 26 Bitexco (12/12/2026):

![Ảnh Check-in Event 2](/images/events/event-2.jpg#checkin "Ảnh Check-in tại sự kiện Cloud Mastery x FCAJ")

Ảnh kỷ niệm toàn thể diễn giả, ban tổ chức và sinh viên tham dự cuối buổi:

![Ảnh kỷ niệm toàn thể sự kiện](/images/events/event-2-review.jpg "Ảnh kỷ niệm tổng kết chương trình Cloud Mastery x FCAJ")

### Tài liệu tham khảo

1. AWS Fault Injection Service User Guide: <https://docs.aws.amazon.com/fis/latest/userguide/what-is.html>
2. Amazon VPC Peering Guide: <https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html>
3. AWS Transit Gateway Guide: <https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html>
4. Amazon ARC Zonal Shift Documentation: <https://docs.aws.amazon.com/r53recovery/latest/dg/arc-zonal-shift.html>
