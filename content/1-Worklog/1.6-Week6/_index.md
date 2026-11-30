---
title: "Week 6 Worklog"
date: 2026-10-05
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**05/10/2026 – 12/10/2026**

### Week 6 Objectives:

- Integrate **Amazon Rekognition** for image label detection and whiteboard/textbook OCR.
- Integrate **Amazon Transcribe** (`vi-VN`) for asynchronous Vietnamese speech-to-text with timestamps, coordinated via **Amazon EventBridge**.

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Implement Rekognition client in `apps/aws/` calling `DetectLabels` and `DetectText` <br> - Filter low-confidence OCR detections and reconstruct readable text blocks from whiteboard photos | 05/10/2026 | 05/10/2026 | [Amazon Rekognition DetectText](https://docs.aws.amazon.com/rekognition/latest/dg/text-detection.html) |
| Day 2 | - Implement Transcribe client in `apps/aws/` to start async `StartTranscriptionJob` for MP3/MP4 files with `LanguageCode='vi-VN'` | 06/10/2026 | 06/10/2026 | [Amazon Transcribe Batch Jobs](https://docs.aws.amazon.com/transcribe/latest/dg/getting-started.html) |
| Day 3 | - Configure EventBridge rule matching `Transcribe Job State Change` (`COMPLETED` / `FAILED`) <br> - Build callback Lambda handler to fetch transcript JSON from S3 | 08/10/2026 | 08/10/2026 | [EventBridge with Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/event-bridge.html) |
| Day 4 | - Parse Transcribe word-level items into timestamped Vietnamese transcript segments <br> - Handle UTF-8 Vietnamese diacritics normalization | 09/10/2026 | 09/10/2026 | [Amazon Transcribe Output Format](https://docs.aws.amazon.com/transcribe/latest/dg/how-output.html) |
| Day 5 | - Test end-to-end extraction on sample university lecture images, audio recordings, and video clips <br> - Log extraction latency and accuracy metrics | 12/10/2026 | 12/10/2026 | [Amazon Rekognition Best Practices](https://docs.aws.amazon.com/rekognition/latest/dg/best-practices.html) |

### Week 6 Achievements:

- Automated visual OCR and object classification for whiteboard and textbook images via Rekognition.
- Built a fully asynchronous Vietnamese speech-to-text pipeline (Transcribe + EventBridge) producing timestamped transcripts for audio and video lectures.

### References:

- Amazon Rekognition Developer Guide: <https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html>
- Amazon Transcribe Developer Guide: <https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html>
- Amazon EventBridge User Guide: <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html>