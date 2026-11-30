---
title: "Tự đánh giá"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

### Thông tin thực tập

| Hạng mục | Chi tiết |
| :--- | :--- |
| **Sinh viên thực hiện** | `[Nguyễn Thanh Phúc]` (`[23521211]` — `[Trường Đại học Công nghệ Thông tin (UIT)]`) |
| **Đơn vị tiếp nhận** | Công ty TNHH Amazon Web Services Việt Nam |
| **Chương trình** | First Cloud AI Journey (FCAJ) |
| **Thời gian thực tập** | 26/08/2026 – 30/11/2026 |
| **Dự án thực hiện** | **EduMedia AI** — Nền tảng lưu trữ bài giảng thông minh và tìm kiếm ngữ nghĩa trên AWS |
| **Ngày nộp báo cáo** | 30/11/2026 |
| **Người hướng dẫn (Mentor)** | `[Lữ Hoàn Thiện]` — `[Chức vụ Mentor]` |

---

## 1. Bảng tự đánh giá chi tiết (12 tiêu chí)

Trong suốt thời gian thực tập từ **26/08/2026** đến **30/11/2026** tại **Amazon Web Services Việt Nam**, tôi đã có cơ hội vận dụng kiến thức nền tảng vào việc xây dựng một hệ thống đám mây hướng sự kiện (event-driven) hoàn chỉnh. Áp dụng phương pháp tiếp cận **IaC-first và phát triển từ lõi (bottom-up)**, tôi đã trực tiếp thiết kế kiến trúc, viết kiểm thử tự động và triển khai **EduMedia AI** trên hệ sinh thái AWS Serverless, NoSQL và Generative AI.

Dưới đây là phần tự đánh giá khách quan của tôi dựa trên 12 tiêu chí của chương trình:

| STT | Tiêu chí | Minh chứng thực tế & Tự nhận xét | Tốt | Khá | Trung bình |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 1 | **Kiến thức & kỹ năng chuyên môn** | Làm chủ trọn bộ kiến trúc serverless gồm AWS SAM (`infra/template.yaml`), S3 (SSE-S3 & Presigned URL), SQS + DLQ, Lambda, EventBridge, Rekognition, Transcribe (`vi-VN`), DynamoDB (GSI + Streams), Bedrock (Nova & Titan V2), CloudFront và CloudWatch. | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Nhanh chóng nắm bắt các mẫu thiết kế bất đồng bộ, thiết kế Single-Table DynamoDB, phân tích truy vấn tiếng Việt với Amazon Nova và giả lập AWS cục bộ bằng Moto. | ✅ | ☐ | ☐ |
| 3 | **Tính chủ động** | Chủ động xây dựng bộ 143 bài kiểm thử tự động Pytest (độ phủ >80%) chạy offline qua Moto, viết script tự động hóa deploy (`scripts/deploy_stack.py`) và dọn dẹp tài nguyên (`scripts/cleanup.sh`). | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Duy trì ghi chép nhật ký công việc đều đặn xuyên suốt 12 tuần kỹ thuật chuyên sâu (26/08 – 17/11) và bàn giao đầy đủ backend, giao diện React 18 SPA, bộ kiểm thử cùng báo cáo đúng hạn. | ✅ | ☐ | ☐ |
| 5 | **Tính kỷ luật** | Tuân thủ nghiêm túc nội quy chương trình FCAJ, quy chuẩn quản lý mã nguồn Git, nguyên tắc phân quyền tối thiểu IAM và kỷ luật kiểm soát chi phí cloud. | ✅ | ☐ | ☐ |
| 6 | **Tinh thần cầu tiến** | Tiếp thu và cải tiến hệ thống liên tục sau các buổi rà soát với mentor: bổ sung xử lý lỗi từng phần trong batch SQS, bộ lọc sự kiện DynamoDB Streams và cảnh báo CloudWatch. | ✅ | ☐ | ☐ |
| 7 | **Kỹ năng giao tiếp** | Trình bày rõ ràng tài liệu kiến trúc, đặc tả API (Swagger `/docs`) và nhật ký song ngữ Anh – Việt; đang tiếp tục rèn luyện khả năng trình bày demo trực tiếp súc tích hơn trong thời gian giới hạn. | ☐ | ✅ | ☐ |
| 8 | **Làm việc nhóm** | Tích cực trao đổi kỹ thuật cùng các thành viên FCAJ, chia sẻ kinh nghiệm đóng gói AWS SAM, cấu hình quyền Bedrock và tiếp nhận góp ý mang tính xây dựng. | ✅ | ☐ | ☐ |
| 9 | **Thái độ & tác phong** | Giữ thái độ chuyên nghiệp, đúng giờ, tôn trọng mentor, ban điều phối chương trình và các bạn thực tập sinh khác. | ✅ | ☐ | ☐ |
| 10 | **Kỹ năng giải quyết vấn đề** | Xử lý bài toán timeout khi phiên âm file dài bằng EventBridge callback, ngăn chặn vòng lặp vô hạn trên DynamoDB Streams bằng bộ lọc sự kiện và kết hợp điểm vector + từ khóa để tối ưu tìm kiếm tiếng Việt. | ✅ | ☐ | ☐ |
| 11 | **Đóng góp cho dự án** | Hoàn thiện toàn bộ các phân hệ chính (`apps/`, `pipeline/`, `gallery_web/`, `infra/`, `scripts/`, `tests/`), đạt tốc độ truy vấn GSI dưới 10ms, tự động tóm tắt phân đoạn bài giảng và thu hồi tài nguyên sạch sẽ. | ✅ | ☐ | ☐ |
| 12 | **Đánh giá chung** | Hoàn thành trọn vẹn các mục tiêu kỹ thuật, vận hành và báo cáo của chương trình thực tập FCAJ với sản phẩm hoạt động thực tế trên AWS. | ✅ | ☐ | ☐ |

---

## 2. Các thách thức kỹ thuật đã giải quyết

1. **Xử lý bất đồng bộ tệp bài giảng dung lượng lớn mà không gặp lỗi Timeout trên Lambda:**
   * *Thách thức:* Các tệp ghi âm/video bài giảng (MP3/MP4) mất nhiều phút để nhận diện giọng nói tiếng Việt (`vi-VN`), không thể xử lý đồng bộ trực tiếp trong vòng đời của một hàm Lambda.
   * *Giải pháp:* Thiết kế pipeline hướng sự kiện (`S3 ObjectCreated` → `SQS agentsys-ingest-queue` → `StartTranscriptionJob`) kết hợp quy tắc **Amazon EventBridge** bắt sự kiện `COMPLETED` để bóc tách bản ghi kèm mốc thời gian, đồng thời hỗ trợ `ReportBatchItemFailures` và hàng đợi lỗi Dead-Letter Queue (DLQ).

2. **Ngăn chặn vòng lặp đệ quy vô hạn khi tổng hợp dữ liệu qua DynamoDB Streams:**
   * *Thách thức:* Bộ tổng hợp luồng (`pipeline/`) lắng nghe DynamoDB Streams để chia nhỏ và tóm tắt bài giảng dài thành từng phân đoạn chủ đề, sau đó ghi ngược các phân đoạn này vào chính bảng DynamoDB đó — dễ gây kích hoạt Lambda liên tục.
   * *Giải pháp:* Cấu hình điều kiện lọc sự kiện trên Lambda Event Source Mapping để chỉ kích hoạt khi có bản ghi tài liệu gốc mới (`INSERT`/`MODIFY`) và bỏ qua các bản ghi phân đoạn đã được tạo ra.

3. **Cân bằng độ chính xác ngữ nghĩa tiếng Việt với độ trễ truy vấn thấp:**
   * *Thách thức:* Tìm kiếm thuần vector dễ bỏ sót các thuật ngữ chuyên ngành tiếng Việt chính xác (ví dụ: *"công thức đạo hàm"*), trong khi quét toàn bộ bảng dữ liệu lại chậm và tốn chi phí.
   * *Giải pháp:* Xây dựng quy trình **Hybrid Search** hai bước (`apps/agent/` + `apps/search/`): **Amazon Nova** bóc tách bộ lọc môn học để khoanh vùng ứng viên qua chỉ mục `category-index` GSI trên DynamoDB (<10ms), sau đó tính điểm kết hợp giữa độ tương đồng cosine của vector **Titan Embeddings V2 (256 chiều)** và độ trùng khớp từ khóa tiếng Việt.

4. **Xử lý nhiễu OCR từ ảnh chụp bảng và chuẩn hóa dấu tiếng Việt:**
   * *Thách thức:* Ảnh chụp bảng trên giảng đường thường dính chi tiết thừa xung quanh, góc chụp nghiêng và các dòng chữ rời rạc làm giảm chất lượng biểu diễn vector ngữ nghĩa.
   * *Giải pháp:* Lọc bỏ các vùng nhận diện có độ tin cậy thấp từ Rekognition `DetectText`, tái cấu trúc đoạn văn bản theo vị trí không gian kết hợp `DetectLabels` và bộ phân loại danh mục (`apps/classify/`), đồng thời chuẩn hóa bảng mã dấu tiếng Việt UTF-8 trước khi tạo vector 256 chiều.

5. **Bảo mật luồng tải tệp dung lượng lớn vượt giới hạn payload của API Gateway:**
   * *Thách thức:* Đẩy trực tiếp video bài giảng và ảnh độ phân giải cao qua FastAPI trên AWS Lambda sẽ chạm giới hạn kích thước payload của API Gateway và làm tăng vọt mức tiêu thụ RAM.
   * *Giải pháp:* Triển khai cơ chế **S3 Presigned PUT/GET URL** có giới hạn thời gian (`apps/aws/`) kèm kiểm tra chặt chẽ định dạng MIME/dung lượng và rate limiting (`apps/api/`), áp dụng mã hóa SSE-S3 và **CloudFront Origin Access Control (OAC)** để bảo vệ nội dung tĩnh.

6. **Kiểm thử tự động toàn diện các luồng AI & Streaming mà không phụ thuộc môi trường cloud thật:**
   * *Thách thức:* Chạy kiểm thử tích hợp liên tục trực tiếp trên các dịch vụ AI thật (Bedrock, Rekognition, Transcribe) làm chậm vòng lặp phát triển và phát sinh chi phí không cần thiết.
   * *Giải pháp:* Xây dựng bộ **143 bài kiểm thử Pytest** (`tests/`) kết hợp **Moto** (giả lập S3, SQS, DynamoDB) với các bộ dữ liệu giả lập `unittest.mock` cho Bedrock, Rekognition và Transcribe — đạt độ phủ mã nguồn >80% hoàn toàn offline.

---

## 3. Điểm cần cải thiện

- **Tích hợp Frontend – Backend sớm hơn:** Việc phát triển giao diện `gallery_web/` ở Tuần 10 khiến một số điều chỉnh cấu trúc dữ liệu API diễn ra ở giai đoạn cuối; xây dựng bản giao diện mẫu song song với FastAPI ngay từ Tuần 4 sẽ giúp kiểm thử trải nghiệm người dùng sớm hơn.
- **Theo dõi phân tán chuyên sâu (Distributed Tracing):** Bên cạnh hệ thống cảnh báo CloudWatch Alarms giám sát tỷ lệ lỗi, tồn đọng DLQ và throttling, việc tích hợp thêm **AWS X-Ray** xuyên suốt các lời gọi SQS, Bedrock và DynamoDB sẽ giúp đo đạc độ trễ từng chặng trực quan hơn.
- **Kiểm thử chịu tải đồng thời (Load & Stress Testing) sớm hơn:** Ngoài các kịch bản đo độ trễ đơn lẻ (`scripts/`), việc chạy kiểm thử tải đồng thời (như Locust hoặc k6) từ sớm sẽ giúp đánh giá chính xác hơn hiện tượng cold-start của Lambda và giới hạn gọi API (throttling) của Bedrock vào mùa cao điểm ôn thi.
- **Tách mô-đun cho Infrastructure as Code:** Khi file `infra/template.yaml` mở rộng để quản lý đồng thời lưu trữ, hàng đợi, các worker AI, API, CloudFront và cảnh báo CloudWatch, việc chia nhỏ thành các nested SAM/CloudFormation stacks sẽ giúp bảo trì dễ dàng hơn khi làm việc nhóm quy mô lớn.
- **Đo lường chi phí chi tiết đến từng đơn vị sử dụng (FinOps Telemetry):** Bổ sung các custom CloudWatch metrics theo dõi lượng token Bedrock tiêu thụ và số phút xử lý Transcribe trên từng truy vấn sẽ giúp kiểm soát chi phí vận hành trên mỗi sinh viên chính xác hơn.
- **Tối ưu kỹ năng thuyết trình kỹ thuật súc tích:** Tiếp tục rèn luyện cách cô đọng các quyết định đánh đổi kiến trúc (trade-offs) phức tạp thành phần trình bày ngắn gọn, đi thẳng vào trọng tâm khi demo trực tiếp.

---

## 4. Định hướng phát triển tiếp theo

- **Tự động hóa CI/CD:** Tích hợp **GitHub Actions** với AWS OIDC để tự động chạy toàn bộ 143 bài kiểm thử Pytest (`--cov-fail-under=80`) và kích hoạt `scripts/deploy_stack.py` mỗi khi cập nhật nhánh `main`.
- **Triển khai Canary & Tự động hoàn tác (Auto-Rollback):** Cấu hình chuyển dịch lưu lượng từng phần (canary/linear) bằng AWS CodeDeploy cho các Lambda aliases trong `infra/template.yaml`, kết nối trực tiếp với CloudWatch Alarms để tự động khôi phục phiên bản cũ nếu tỷ lệ lỗi tăng cao.
- **Xác thực đa người dùng & Mở rộng lưu trữ Vector:** Tích hợp **Amazon Cognito** để quản lý thư viện bài giảng cá nhân hóa cho từng sinh viên, đồng thời đánh giá **Amazon OpenSearch Serverless** hoặc **Aurora pgvector (HNSW)** khi quy mô dữ liệu vượt mốc hàng chục nghìn phân đoạn bài giảng.
- **Trợ lý học tập RAG & Tự động tạo Flashcards:** Mở rộng tác nhân Amazon Nova (`apps/agent/`) từ tìm kiếm ngữ nghĩa sang trợ lý hỏi – đáp dựa trên chính nội dung bài giảng đã lưu (kèm trích dẫn mốc thời gian chính xác) và tự động tạo bộ thẻ ghi nhớ ôn tập.
- **Mở rộng định dạng tài liệu đầu vào (PDF & PPTX):** Nâng cấp worker tiếp nhận dữ liệu để hỗ trợ bóc tách trực tiếp giáo trình PDF và slide bài giảng PowerPoint bên cạnh ảnh chụp bảng, tệp ghi âm và video.
- **Ứng dụng web di động PWA hỗ trợ chụp ngoại tuyến:** Nâng cấp `gallery_web/` thành Progressive Web App (PWA) cho phép sinh viên chụp ảnh bảng trực tiếp trên giảng đường ngay cả khi mạng yếu và tự động đồng bộ lên S3 qua presigned URL khi có kết nối trở lại.