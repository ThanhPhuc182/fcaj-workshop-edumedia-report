---
title: "Chia sẻ và Góp ý"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### Đánh giá tổng quan

Quãng thời gian thực tập tại chương trình **First Cloud AI Journey (FCAJ) — AWS Vietnam** từ ngày 26/08/2026 đến 30/11/2026 là một cột mốc đáng nhớ giúp em bước ra khỏi khuôn khổ lý thuyết trên giảng đường để tiếp cận quy trình kỹ thuật điện toán đám mây thực tế. Ngay từ những tuần đầu tiên, em đã ấn tượng với môi trường làm việc cởi mở và tinh thần "builder" rất rõ nét tại FCAJ. Không gian làm việc yên tĩnh, luôn duy trì được nhịp độ tập trung cao nhưng vẫn thoải mái; mỗi khi gặp vướng mắc về phân quyền IAM, đóng gói AWS SAM hay giới hạn API của Bedrock, em đều nhận được sự chia sẻ kinh nghiệm gỡ lỗi rất nhiệt tình từ các thành viên khác. Bên cạnh đó, chương trình cũng rất thấu hiểu lịch học của sinh viên khi có thể linh hoạt chọn ngày lên văn phòng , đồng thời cung cấp đầy đủ tài nguyên và tài liệu chuẩn từ AWS Study Group để em yên tâm phát triển sản phẩm.

Sự đồng hành của anh/chị mentor và đội ngũ admin đóng vai trò quyết định giúp em trưởng thành qua từng tuần. Thay vì đưa sẵn lời giải, anh/chị mentor luôn đặt câu hỏi gợi mở để em tự cân nhắc các bài toán đánh đổi về kiến trúc — từ cách xử lý luồng bất đồng bộ, tối ưu truy vấn DynamoDB, lựa chọn số chiều vector cho đến giới hạn quyền truy cập tối thiểu. Nhờ vậy, em đã vận dụng trọn vẹn kiến thức chuyên ngành  vào dự án **EduMedia AI**, làm chủ được **AWS SAM**, các luồng Serverless hướng sự kiện (S3, SQS, Lambda, EventBridge, DynamoDB Streams), các dịch vụ AI/GenAI (Rekognition, Transcribe `vi-VN`, Amazon Bedrock Nova & Titan V2) cũng như kiểm thử tự động offline bằng **Pytest và Moto**.

### Câu hỏi bổ sung

Nhìn lại chặng đường ba tháng qua, khoảnh khắc khiến em hài lòng và tự hào nhất là khi nhìn thấy toàn bộ hệ thống **EduMedia AI** vận hành trơn tru từ đầu đến cuối: một tệp ghi âm bài giảng tiếng Việt được tải lên qua S3 Presigned URL, tự động đi qua hàng đợi SQS, nhận diện giọng nói bằng Transcribe, tóm tắt theo chủ đề qua DynamoDB Streams và cho phép tìm kiếm chính xác tới từng giây trên giao diện web CloudFront — được bảo chứng bởi 143 bài kiểm thử tự động đều vượt qua.

Để các khóa thực tập sinh tiếp theo có trải nghiệm thuận lợi hơn nữa ngay từ tuần đầu, em nghĩ chương trình có thể bổ sung một bộ **FinOps & Sandbox Cost Guardrail Starter Kit** (gồm template AWS Budgets dựng sẵn và công cụ ước tính chi phí cho các dịch vụ AI như Bedrock, Transcribe) giúp các bạn mới tự tin thử nghiệm mà không lo phát sinh chi phí ngoài ý muốn. Nếu có bạn bè hỏi lời khuyên về việc ứng tuyển vào FCAJ, em chắc chắn sẽ giới thiệu không chút do dự, bởi đây là môi trường hiếm hoi trao cho sinh viên quyền tự tay kiến trúc, lập trình, kiểm thử và hoàn thiện một sản phẩm cloud thực thụ thay vì chỉ làm các tác vụ phụ.

### Đề xuất & Kỳ vọng

Trong thời gian tới, nếu chương trình có thể tổ chức thêm một buổi **Architecture & Code Clinic** vào khoảng Tuần 5 hoặc Tuần 6 để các nhóm review chéo file SAM template và thiết kế DynamoDB, chia sẻ kho mẫu giả lập Moto/Pytest dùng chung cho các dịch vụ AWS AI, cùng một vài buổi giao lưu cà phê nhẹ nhàng giữa các nhóm thì cả chất lượng kỹ thuật lẫn sự gắn kết cộng đồng sẽ càng được nâng cao.

Sau khi kết thúc kỳ thực tập này, em rất mong muốn tiếp tục gắn bó với hệ sinh thái FCAJ — dù ở vai trò nghiên cứu các chủ đề kiến trúc đám mây chuyên sâu hơn, đóng góp tài liệu tham khảo cho AWS Study Group hay quay lại hỗ trợ các khóa thực tập sinh tiếp theo. Em xin gửi lời cảm ơn chân thành nhất tới anh/chị mentor, ban điều phối FCAJ và toàn thể các bạn đồng hành đã tạo nên một hành trình 3 tháng thật sự ý nghĩa và trọn vẹn.