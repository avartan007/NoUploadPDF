# NoUploadPDF — Local-First Browser PDF Studio

> **18 private PDF tools that run 100% inside your browser.** Zero file uploads, zero server storage, instant WebAssembly processing.

*(This is the public showcase repository for recruiters and reviewers. Production source code lives in the private `NoUploadPDF-SRC` repo deployed on Vercel.)*

## Why NoUploadPDF?

Most online PDF tools upload your contracts, resumes, and bank statements to remote servers. **NoUploadPDF** runs every operation locally in the browser so sensitive documents never leave your device.

## Highlights

- **18 Local PDF Tools** — merge, split, compress, rotate, reorder, watermark, sign, redact, convert, and inspect PDFs completely offline-capable.
- **Zero-Upload Privacy Architecture** — all parsing and rendering runs client-side with zero document payload sent to any backend.
- **Modern App Router Stack** — built with **Next.js (App Router)**, **TypeScript**, and **Tailwind CSS**, deployed on **Vercel**.
- **WebRTC QR Transfer** — peer-to-peer local transfer between phone and desktop without cloud middlemen.

## Architecture Overview

```text
User Browser (Next.js App Router + TypeScript)
 ├── Client PDF Engine (in-browser merge/split/edit/render)
 ├── WebRTC Peer Transfer (QR handoff, no cloud file storage)
 └── Zero-Upload Boundary (document bytes never leave local RAM)
```

## Part of the NoUpload Privacy Suite

| Product | Focus | Public Showcase |
| :--- | :--- | :--- |
| **NoUploadPDF** | 18 local browser PDF tools | `avartan007/NoUploadPDF` |
| **NoUploadAI** | Browser-native document RAG & PDF chat | `avartan007/NoUploadAI` |
| **NoUploadIMG** | 14 local browser image tools | `avartan007/NoUploadIMG` |

## Non-Commercial & Privacy Notice

This is a free, non-commercial educational/portfolio project provided **as-is** under the MIT License. No third-party analytics, ad pixels, or tracking SDKs are included. For privacy, data-erasure (India DPDP), or copyright/takedown requests, please open an issue on this repository or refer to `SECURITY.md`.
