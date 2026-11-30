---
title: "Nhật ký Tuần 6"
date: 2026-10-05
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**05/10/2026 – 12/10/2026**

### Mục tiêu Tuần 6:

- Tích hợp **Amazon Rekognition** để nhận diện nhãn hình ảnh và trích xuất chữ viết (OCR) từ ảnh chụp bảng/giáo trình.
- Tích hợp **Amazon Transcribe** (`vi-VN`) chuyển đổi giọng nói tiếng Việt thành văn bản kèm mốc thời gian bất đồng bộ, điều phối qua **Amazon EventBridge**.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Viết module gọi Rekognition trong `apps/aws/` sử dụng `DetectLabels` và `DetectText` <br> - Lọc các kết quả OCR có độ tin cậy thấp và ghép nối thành các đoạn văn bản hoàn chỉnh từ ảnh chụp bảng | 05/10/2026 | 05/10/2026 | [Amazon Rekognition DetectText](https://docs.aws.amazon.com/rekognition/latest/dg/text-detection.html) |
| Ngày 2 | - Viết module gọi Transcribe trong `apps/aws/` kích hoạt tác vụ bất đồng bộ `StartTranscriptionJob` cho tệp MP3/MP4 với `LanguageCode='vi-VN'` | 06/10/2026 | 06/10/2026 | [Amazon Transcribe Batch Jobs](https://docs.aws.amazon.com/transcribe/latest/dg/getting-started.html) |
| Ngày 3 | - Cấu hình quy tắc EventBridge bắt sự kiện `Transcribe Job State Change` (`COMPLETED` / `FAILED`) <br> - Xây dựng callback Lambda handler để tải file JSON kết quả phiên âm từ S3 | 08/10/2026 | 08/10/2026 | [EventBridge with Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/event-bridge.html) |
| Ngày 4 | - Phân tích dữ liệu chi tiết từng từ từ Transcribe thành các đoạn phụ đề tiếng Việt gắn mốc thời gian (timestamp) <br> - Xử lý chuẩn hóa bảng mã dấu tiếng Việt UTF-8 | 09/10/2026 | 09/10/2026 | [Amazon Transcribe Output Format](https://docs.aws.amazon.com/transcribe/latest/dg/how-output.html) |
| Ngày 5 | - Kiểm thử trích xuất đầu cuối trên bộ dữ liệu mẫu gồm ảnh chụp bài giảng, tệp ghi âm và video <br> - Ghi nhận các chỉ số về độ trễ xử lý và độ chính xác nhận diện | 12/10/2026 | 12/10/2026 | [Amazon Rekognition Best Practices](https://docs.aws.amazon.com/rekognition/latest/dg/best-practices.html) |

### Kết quả đạt được Tuần 6:

- Tự động hóa quá trình nhận diện đối tượng và trích xuất chữ viết OCR cho ảnh chụp bảng và sách giáo trình qua Rekognition.
- Xây dựng hoàn chỉnh luồng chuyển đổi giọng nói tiếng Việt bất đồng bộ (Transcribe + EventBridge) tạo bản ghi văn bản kèm mốc thời gian chính xác cho bài giảng audio/video.

### Tài liệu tham khảo:

- Amazon Rekognition Developer Guide: <https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html>
- Amazon Transcribe Developer Guide: <https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html>
- Amazon EventBridge User Guide: <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html>