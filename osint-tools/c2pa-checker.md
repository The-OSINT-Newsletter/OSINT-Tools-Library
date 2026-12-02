---
description: >-
  Tool Description : A free online image metadata inspection tool that checks
  whether an image contains C2PA Content Credentials or other metadata (EXIF,
  XMP, JUMBF).
---

# C2PA Checker

| **C2PA Checker** | **Quick Overview**                                                                                                                                             |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL              | [https://matchmaxing.com/c2pa-checker](https://matchmaxing.com/c2pa-checker)                                                                                   |
| What it does     | Reads an image locally in the browser and reports whether it contains C2PA Content Credentials, JUMBF containers, or EXIF/XMP metadata left by AI image tools. |
| How to use it    | Open the page, choose or drop a JPEG, PNG or WebP image, and review the findings.                                                                              |
| Cost             | Free.                                                                                                                                                          |
| Account required | No.                                                                                                                                                            |
| Cookies          | First-party authentication and security cookies associated with Auth.js (formerly NextAuth.js)                                                                 |
| Ownership        | MatchMaxing (matchmaxing.com), an AI dating-photo service.                                                                                                     |
| Use in Reporting | Supports image provenance research, metadata examination and the identification of embedded digital content credentials.                                       |

### What does C2PA Checker do?

C2PA Checker is a free browser-based tool that inspects an image for metadata that marks it as AI-generated. It detects C2PA Content Credentials (the provenance standard embedded by OpenAI, Adobe and Google image generators), JUMBF containers in JPEG APP11 segments, and EXIF/XMP metadata such as Software or Creator tags left by AI tools.&#x20;

The file is read locally in the browser with no upload, and findings are shown immediately.

**The lowdown:** It’s useful when you want to examine an image beyond its visible content.&#x20;

### How to Use:

**1. Open the checker in your browser then drop an image file onto the page.**

<img src="../.gitbook/assets/Pasted image 2026-12-02 11.26.25.png" alt="" height="332" width="602">

**2. Review the detected C2PA Content Credentials, JUMBF, EXIF and XMP markers in the results.**

<img src="../.gitbook/assets/Pasted image 2026-12-02 11.26.49.png" alt="" height="419" width="602">

### Cost

* [x] Free
* [ ] Partially Free
* [ ] Paid

## Data Processing

### Account Required:

* [ ] Yes
* [x] No

### Cookies:&#x20;

Two first-party authentication and security cookies associated with Auth.js (formerly NextAuth.js) were identified:

* \_\_Host-authjs.csrf-token: A security cookie used to support Cross-Site Request Forgery (CSRF) protection. It contains a security token and associated hash used by the authentication system to validate relevant requests.
* \_\_Secure-authjs.callback-url: Stores the destination URL to which a user should be redirected following successful authentication. The observed decoded value was https://matchmaxing.com.

### Use in Reporting

C2PA Checker can be used to:

* Examine digital images for embedded C2PA Content Credentials and associated provenance information.
* Identify metadata that may provide information about an image's creation, editing history and processing.
* Detect EXIF metadata containing camera information, capture details and associated software.
* Examine XMP metadata for information relating to image editing, authorship and processing.
* Identify JUMBF containers that may contain embedded C2PA manifests.
* Support assessments of whether an image contains digitally signed provenance information.
* Identify potential indicators of AI-assisted image generation or editing where these are explicitly recorded in the available metadata.
* Compare metadata findings against other images to identify similarities in software, camera information or processing history.
* Support investigations involving suspicious photographs, manipulated imagery, misinformation and digital media verification.

| **Capabilities**                                                      | **Limitations**                                                                                                                  |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Detects C2PA Content Credentials in images.                           | Absence of AI metadata does not prove an image was human-created; metadata can be removed or never embedded.                     |
| Detects JUMBF containers in JPEG APP11 segments.                      | Detects the presence of metadata; does not validate C2PA signatures or trust chains.                                             |
| Reads EXIF metadata (e.g. Software, Creator, Processing tags).        | Supports JPEG, PNG and WebP only.                                                                                                |
| Reads XMP metadata including editing history and AI tool identifiers. | It is not a comprehensive AI image detector and cannot independently establish whether an image is AI-generated or manipulated.  |
| Runs fully client-side; files never leave the browser.                | <p><br></p>                                                                                                                      |
| Free, no account, no upload.                                          | <p><br></p>                                                                                                                      |

### Summary

C2PA Checker is a useful supporting OSINT tool for examining digital images and identifying embedded provenance and metadata information. Its main investigative value is the ability to identify C2PA Content Credentials, EXIF, XMP and JUMBF data that may provide information about an image's origin, creation process and editing history.

It’s particularly relevant to investigations involving image verification, suspicious photographs, potential AI-generated content and digital media manipulation.

However, it should not be treated as a definitive AI image detection tool. The presence or absence of metadata alone cannot establish whether an image is authentic, manipulated or AI-generated.

### Ownership

Owned by MatchMaxing (matchmaxing.com), an AI dating-photo service. The checker is offered as a free standalone tool.

The website's [privacy policy](https://matchmaxing.com/privacy) and terms of service do not clearly identify the legal entity or individual operating MatchMaxing.

### Ethical Considerations

* Images may contain personal information, including GPS coordinates, capture dates, camera identifiers and potentially identifying details.
* Do not upload confidential, sensitive or evidential material to third-party services without considering data protection, security and retention arrangements.
* Do not interpret the presence of C2PA metadata as proof that an image is genuine or depicts an actual event.
* Similarly, the absence of C2PA metadata does not establish that an image has been manipulated or generated using AI.
* Consider the possibility that metadata may have been removed, altered or lost during image processing or online distribution.

### Related Tools:

* [C2PA Lab](c2pa-lab.md)
* C2PA Remover

#### Sources

[https://matchmaxing.com/c2pa-checker](https://matchmaxing.com/c2pa-checker)&#x20;

[https://matchmaxing.com/privacy](https://matchmaxing.com/privacy)&#x20;

[https://c2pa.org/](https://c2pa.org/)&#x20;
