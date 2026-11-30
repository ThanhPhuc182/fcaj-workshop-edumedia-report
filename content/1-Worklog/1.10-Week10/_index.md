---
title: "Week 10 Worklog"
date: 2026-11-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**06/11/2026 – 13/11/2026**

### Week 10 Objectives:

- Develop the responsive **React 18 SPA** (`gallery_web/`) using Vite, Tailwind CSS, and Lucide icons.
- Integrate direct S3 upload, semantic search UI, timestamped media playback, and distribute via **Amazon CloudFront**.

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Scaffold React 18 project in `gallery_web/` with Vite, Tailwind CSS, and Lucide icons <br> - Build layout shell, subject filter sidebar, and API service client | 06/11/2026 | 06/11/2026 | [React 18 Documentation](https://react.dev/) <br> [Vite Guide](https://vite.dev/guide/) |
| Day 2 | - Implement drag-and-drop Upload Modal requesting presigned URLs from FastAPI and uploading directly to S3 with progress indicator | 09/11/2026 | 09/11/2026 | [Tailwind CSS Docs](https://tailwindcss.com/docs) |
| Day 3 | - Build natural Vietnamese Search Bar, result cards displaying OCR/transcript snippets, and relevance scores | 11/11/2026 | 11/11/2026 | [Lucide React Icons](https://lucide.dev/guide/packages/lucide-react) |
| Day 4 | - Implement Media Gallery previewer and Click-to-Seek Audio/Video Player jumping directly to matched lecture timestamps | 12/11/2026 | 12/11/2026 | [MDN HTMLMediaElement API](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement) |
| Day 5 | - Build production bundle (`npm run build`), deploy static assets to S3, and configure **Amazon CloudFront** distribution with Origin Access Control (OAC) and edge caching | 13/11/2026 | 13/11/2026 | [Amazon CloudFront with S3 OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |

### Week 10 Achievements:

- Completed the responsive React 18 SPA (`gallery_web/`) running locally on port `5174` and in production via CloudFront.
- Delivered seamless direct-to-S3 uploads and click-to-seek timestamp navigation for Vietnamese lecture recordings.

### References:

- React Official Documentation: <https://react.dev/>
- Amazon CloudFront Developer Guide: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html>