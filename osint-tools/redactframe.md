---
description: >-
  Browser-local video privacy redaction & lossless MP4 GPS metadata stripper for
  OSINT investigators and journalists (0 bytes uploaded, works offline).
---

# RedactFrame

Tool Description: Browser-local video redaction and MP4 GPS metadata removal workbench that lets OSINT researchers, journalists, and investigators blur bystander faces, moving license plates, and sensitive screen regions — plus inspect and losslessly strip hidden GPS/device tags from MP4/MOV clips — completely offline with zero uploads.

| **Tool Name**    | **Quick Overview** |
| ---------------- | ------------------ |
| URL              | [https://redactframe.com/](https://redactframe.com/) |
| What it does     | Local browser video face/plate/text redaction & lossless MP4 GPS metadata inspection/removal |
| How to use it    | Open in Chrome/Edge (works offline after load), drop MP4/MOV, blur faces/plates or inspect/strip GPS tags |
| Cost             | Partially Free (GPS metadata checker/stripper 100% free & unlimited; video blur exports free up to 30s with zero watermarks) |
| Account required | No |
| Cookies          | Minimal functional cookies; zero video bytes or files uploaded |
| Ownership        | Independent developer (Conan / RedactFrame) |
| Use in Reporting | Safe for redacting bystanders/plates/sensitive screens and stripping source GPS metadata before publishing OSINT evidence |

### What does the Tool Do?

RedactFrame runs visual redaction and container metadata stripping strictly inside the local browser tab so sensitive raw footage never touches a third-party server. Researchers can verify 0 bytes uploaded by turning off Wi-Fi or opening DevTools Network after page load (`/no-upload-proof`). Key tools include:

- **Face Blur & Keep Host Clear** (`/blur-faces-in-video`): Auto-detects faces, keeps selected subjects crisp, pads masks 3 frames before/after entry and exit to avoid frame flashes, and flags low-confidence side turns for a 15-second review.
- **License Plate Blur** (`/blur-license-plate-in-video`): Tracks moving vehicle plates across dashcam or street footage.
- **Free MP4 GPS Metadata Checker & Stripper** (`/video-metadata-checker`): Inspects and losslessly clears 13+ hidden GPS and device tags in ~1 second without re-encoding video quality.

### How to Use:

1. Open [https://redactframe.com/blur-faces-in-video](https://redactframe.com/blur-faces-in-video) (or `/video-metadata-checker` for GPS stripping).
2. Optionally disconnect Wi-Fi to confirm 100% offline local processing.
3. Drop your MP4/MOV clip, pick who stays clear (or choose Soft Blur / Mosaic / Solid Blackout), and save the clean file locally.

### Cost

* [ ] Free
* [x] Partially Free
* [ ] Paid

## Data Processing

### Account Required:

* [ ] Yes
* [x] No
