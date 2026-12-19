---
title: "Event 1"
date: 2026-11-14
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event 1: Cloud Mastery – Xây dựng và vận hành AI Agent

| Thông tin | Chi tiết |
| --- | --- |
| Tên sự kiện | Cloud Mastery – Xây dựng và vận hành AI Agent |
| Diễn giả | Thành viên cộng đồng First Cloud Journey (FCJ) |
| Ngày tổ chức | Thứ Bảy, 14/11/2026 |
| Thời gian | 09:00 – 12:00 (UTC+7) |
| Địa điểm | Tầng 26, tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh |
| Hình thức | Chia sẻ kỹ thuật trực tiếp |
| Vai trò tham gia | Người tham dự |

### Tổng quan sự kiện

Nội dung buổi trao đổi tập trung vào những yêu cầu kỹ thuật khi đưa hệ thống AI Agent từ bản thử nghiệm sang vận hành thực tế, xoay quanh bốn bài toán cốt lõi (bảo mật, mở rộng, độ tin cậy, chi phí), năm thành phần nền tảng của Amazon Bedrock AgentCore, phân quyền tại tầng Gateway/backend, quản lý bộ nhớ ngữ cảnh và theo dõi chất lượng qua trace.

### Nội dung chính tiếp thu

1. Phiên 1: Chuyển AI Agent từ Prototype sang Production

Phần mở đầu thông qua các ví dụ ứng dụng thực tế để làm rõ khoảng cách giữa một bản demo chạy được và hệ thống phục vụ người dùng thật. Khi đưa vào vận hành, hệ thống backend bao quanh AI Agent cần tính đến bốn yếu tố: bảo mật, khả năng mở rộng, độ tin cậy và chi phí. Các cơ chế như giới hạn số bước xử lý, đặt timeout, giới hạn tải và kiểm soát quyền gọi công cụ là bắt buộc để tránh hệ thống chạy mất kiểm soát.

2. Phiên 2: Các thành phần cốt lõi trong Amazon Bedrock AgentCore

Phần này phân tích cách một AI Agent chọn công cụ, gọi API lấy dữ liệu và tổng hợp câu trả lời, đồng thời giới thiệu năm thành phần hạ tầng của Amazon Bedrock AgentCore:

* AgentCore Runtime: Môi trường chạy Serverless có cơ chế cô lập theo từng phiên trên microVM, hỗ trợ các tác vụ chạy dài và tự động mở rộng.
* AgentCore Identity: Quản lý danh tính, xác thực JWT/OAuth và ủy quyền theo nguyên tắc quyền tối thiểu khi agent gọi các dịch vụ đích.
* AgentCore Gateway: Kết nối các API sẵn có, AWS Lambda, đặc tả OpenAPI/Smithy hoặc MCP server thành công cụ chuẩn cho agent với kiểm soát truy cập tập trung.
* AgentCore Memory: Tách riêng bộ nhớ ngắn hạn trong phiên hội thoại và bộ nhớ dài hạn (thông tin, bản tóm tắt qua nhiều phiên) giúp không phải tự dựng và vận hành database nhớ riêng.
* AgentCore Observability: Thu thập trace, log và metric theo từng bước thực thi (thời gian gọi model, truy vấn dữ liệu, gọi tool, lượng token và lỗi), tích hợp với OpenTelemetry, Amazon CloudWatch và AWS X-Ray.

3. Phiên 3: Phân quyền, Quản lý ngữ cảnh và Trace / Đánh giá

Phần cuối đi sâu vào ba vấn đề kỹ thuật khi vận hành thực tế:

* Phân quyền tại Gateway và Backend: Tầng Gateway (JWT/OAuth) kết hợp AgentCore Identity giúp kiểm soát công cụ mà agent được phép gọi, nhưng quyền truy cập dữ liệu nghiệp vụ vẫn phải được kiểm tra lại ở backend để đảm bảo người dùng chỉ đọc được dữ liệu thuộc phạm vi của mình. Guardrails kiểm soát nội dung và phân quyền dữ liệu là hai lớp độc lập, không thay thế cho nhau.
* Tách biệt ngữ cảnh và dữ liệu thời gian thực: Bộ nhớ hội thoại giúp agent hiểu các câu hỏi nối tiếp trong phiên, còn các trạng thái dữ liệu hiện hành (như số lượng, trạng thái mới nhất) bắt buộc phải truy vấn trực tiếp từ nguồn dữ liệu gốc. Đồng thời cần cắt gọn thông tin dư thừa để giảm nhiễu, độ trễ và chi phí token.
* Theo dõi Trace và Đánh giá hệ thống: Dữ liệu trace giúp tách rõ thời gian gọi mô hình, thời gian truy vấn database và thời gian gọi API ngoài để khoanh vùng điểm nghẽn. Việc đánh giá độ chính xác, độ trễ và mức tiêu thụ token cần thực hiện trên một bộ kịch bản kiểm thử cố định.

### Bài học rút ra và định hướng áp dụng

* Tách bạch lớp hạ tầng vận hành (runtime, gateway, identity, memory, observability) khỏi logic nghiệp vụ thay vì gom toàn bộ vào một khối xử lý duy nhất.
* Thiết lập phân quyền chặt chẽ tại tầng IAM, Gateway và backend thay vì trông chờ vào prompt hoặc bộ lọc đầu ra.
* Phân tách dữ liệu ngữ cảnh với dữ liệu nguồn thời gian thực, đồng thời giới hạn kích thước dữ liệu truyền vào để tối ưu thời gian phản hồi và chi phí.
* Tận dụng log, metric và trace phân tán (CloudWatch, OpenTelemetry, X-Ray) để phát hiện nhanh lỗi timeout, lỗi gọi API ngoài hoặc nghẽn truy vấn.
* Định hướng áp dụng vào công việc thực tế: Dựa vào các kiến thức đã được nghe ở buổi chia sẻ, có thể áp dụng sử dụng Amazon Bedrock để bổ sung chức năng cho đề tài nhằm hỗ trợ được người dùng trong việc giải đáp thắc mắc thông tin nếu còn thời gian.

### Hình ảnh Check-in

![Ảnh Check-in Event 1](/images/events/event-1.jpg)

### Tài liệu tham khảo

1. Amazon Bedrock AgentCore Overview: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html>
2. Amazon Bedrock AgentCore Runtime: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html>
3. Amazon Bedrock AgentCore Identity: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity.html>
4. Amazon Bedrock AgentCore Gateway: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html>
5. Amazon Bedrock AgentCore Memory: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html>
6. Amazon Bedrock AgentCore Observability: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html>
