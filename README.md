<div align="center">
  <img src="assets/readme/hero-banner.png" alt="PostForge — Create, Schedule, Publish" width="100%" />

  **Your content. Your schedule. Your infrastructure.**

  A local-first social publishing workspace for video creators.

  ![Windows](https://img.shields.io/badge/Windows-native-23324D?style=flat-square) ![Self-hosted](https://img.shields.io/badge/self--hosted-local--first-4F8D9A?style=flat-square) ![Release](https://img.shields.io/badge/app-v8.0-C9C5E8?style=flat-square) ![Platforms](https://img.shields.io/badge/platforms-4-FFD966?style=flat-square)

  [Overview](#overview) · [Features](#features) · [Platforms](#supported-platforms) · [Getting started](#getting-started) · [Design](#design-system) · [Legal](#legal--contact)
</div>

---

## Overview

PostForge brings video preparation, drafts, scheduling and publishing into one locally managed workspace. Import finished clips from OpenShorts or your own files, prepare platform-specific metadata, and queue them for authorized social accounts. The application runs on your Windows computer; media and queue data remain under your local control until you choose to send content to a platform.

PostForge does not require a paid publishing gateway such as Upload-Post or Zernio. Internet access and official platform authorization are still required for actual uploads, and platform limits and approval requirements still apply.

## Features

<div align="center">
  <img src="assets/readme/features.png" alt="Brand illustration: multi-platform publishing, scheduling, content library, analytics concept and self-hosting" width="100%" />
</div>

| Capability | What PostForge provides |
| :--- | :--- |
| Publishing | One workflow for selecting one or more of the four supported destinations. |
| Scheduling | Persistent local queue, calendar, rescheduling, pause and resume. |
| Content library | Local video import, OpenShorts discovery, preview and duplicate detection. |
| Drafts | Prepare, edit and review titles, captions and publishing options. |
| Local API | Authenticated endpoints for import, queue creation and status checks. |
| Self-hosting | Python and SQLite on your own machine, no Docker or WSL required. |
| Status reporting | Local queue counts and supported remote publication status. |

> The feature artwork is a branding illustration, not a literal product screenshot. X is not a supported destination; live engagement analytics are not implemented in this release.

## Supported platforms

<div align="center">
  <img src="assets/readme/platforms.png" alt="Publish everywhere: YouTube, TikTok, Instagram and Facebook" width="100%" />
</div>

| Platform | Publishing method | Requirements |
| :--- | :--- | :--- |
| YouTube Shorts | Direct upload | Authorized Google OAuth desktop client and YouTube Data API. |
| TikTok | Direct Post or Draft Upload | Authorized access token and applicable scopes; public Direct Post requires eligibility and audit. Draft delivery requires finishing in TikTok. |
| Instagram Reels | Direct publishing | Authorized professional account, linked Facebook Page and appropriate Meta permissions. |
| Facebook Reels | Direct publishing to a Page | Page access token and appropriate Meta permissions. |

**Integration status:** YouTube account connection has been reported working by the operator. Real uploads across all four platforms have not been independently verified. TikTok and Meta tokens currently require manual setup and renewal. API availability, visibility and publishing outcomes depend on each platform.

## How it works

```text
OpenShorts / local video files
            |
            v
     PostForge library
            |
            v
    Draft / review / queue
            |
            v
      Local scheduler
            |
            v
 YouTube | TikTok | Instagram | Facebook
```

The scheduler must be running to process queued jobs. Video content and required metadata are sent to the selected providers only when publishing is requested. TikTok inbox delivery is not the same as a published video.

## Getting started

The desktop application uses Python 3.11+ and a Windows launcher. Extract the application package into `D:\AI-CLIPPER\`, keep existing `PostForge\data` private and backed up, and run `START-POSTFORGE.bat`. Follow the private launch URL shown in the terminal. Configure each destination from Settings before sending content.

This repository hosts the **public website and documentation assets**, not the running publisher. The desktop application is distributed separately. GitHub Pages cannot run the Python backend or scheduler.

[Website deployment](DEPLOY.md) · [Terms of Service](terms.html) · [Privacy Policy](privacy.html)

## Design system

<div align="center">
  <img src="assets/readme/design-system.png" alt="PostForge brand identity, typography, component and palette design reference" width="100%" />
</div>

PostForge combines deep navy, warm cream, mint, lavender and gold with a shooting-star motif. The design artwork represents the brand direction; it is not a guarantee that every pictured component or font is implemented in the desktop UI.

## Local data & privacy

- The publisher binds to the local loopback interface by default.
- The application uses SQLite for local state and Windows DPAPI for stored credentials.
- Do not expose the private launch URL, database, tokens or OAuth credentials to the public internet.
- A local installation is not an offline upload service: publishing requires a network connection to the destination.

## Legal & contact

- [Official website](index.html)
- [Terms of Service](terms.html)
- [Privacy Policy](privacy.html)
- [Contact & support](contact.html)

PostForge is an independent project and is not affiliated with YouTube, TikTok, Instagram or Facebook. Platform names identify the respective supported integrations.

---

<div align="center">
  <strong>PostForge</strong><br />
  Create · Schedule · Publish
</div>
