---
description: >-
  Browser-based metadata inspector and lossless remover for images, MP4/MOV
  videos, PDFs, Office documents, and MP3 files, with C2PA Content Credentials
  and ComfyUI/A1111 prompt inspection.
---

# MetaOut

| **MetaOut**      | **Quick Overview**                                                                                 |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| URL              | [https://metaout.com/](https://metaout.com/)                                                       |
| What it does     | Inspects and strips EXIF, GPS, XMP/IPTC, C2PA Content Credentials, and AI prompts locally.         |
| How to use it    | Drop files in the web viewer or strip mode, review detected tags, and export clean copies.         |
| Cost             | Free                                                                                               |
| Account required | No                                                                                                 |
| Cookies          | No ad or tracking cookies on page load; cookieless Cloudflare Web Analytics plus GA4/GTM scripts. |
| Ownership        | Maintained by Conan ([https://metaout.com/about/](https://metaout.com/about/)).                    |
| Use in Reporting | Useful for checking GPS coordinates, camera/software provenance, C2PA manifests, and AI prompts.   |

### What does MetaOut do?

MetaOut is a client-side metadata inspector and remover built for investigators, journalists, photographers, and creators. All file parsing and stripping run in the browser without uploading files to a server.

In read-only viewer mode (`https://metaout.com/metadata-viewer/`), analysts can inspect EXIF camera/device tags, GPS coordinates (with direct OpenStreetMap lookup links), XMP/IPTC fields, PDF `/Info` + XMP blocks, OOXML `docProps`, MP3 ID3 tags, embedded C2PA/JUMBF Content Credentials, and Stable Diffusion / ComfyUI workflow prompts.

In strip mode (`https://metaout.com/`), JPEG, PNG, WebP, MP4/MOV, PDF, DOCX/XLSX/PPTX, and MP3 files are cleaned losslessly without re-encoding pixels or streams, verified via SHA-256 checksum comparison on pixel scans or video/audio bitstreams. HEIC, HEIF, AVIF, and GIF files use an explicit local browser canvas re-encode fallback.

### Cost

* [x] Free
* [ ] Partially Free
* [ ] Paid

## Data Processing

### Account Required:

* [ ] Yes
* [x] No

### Cookies:

No advertising cookies or login sessions. See [https://metaout.com/privacy/](https://metaout.com/privacy/) for full telemetry details.

### Use in Reporting

MetaOut can be used to:

* Check whether an image or video contains embedded GPS coordinates, timestamps, or camera serial/model identifiers before reporting or publishing.
* Inspect C2PA/JUMBF manifests and AI generator metadata (`ComfyUI`, `AUTOMATIC1111`, `DALL-E`, IPTC `digitalSourceType`) on suspected synthetic media.
* Document detected fields using the plain-text metadata audit copy button before sanitizing files for source protection.
* Batch-strip metadata from images, PDFs, Office documents, MP4/MOV, and MP3 files before publication or FOIA/evidence sharing.

| **Capabilities**                                                                            | **Limitations**                                                                                      |
| ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Reads and strips EXIF, GPS, XMP, IPTC, C2PA/JUMBF, and AI workflow prompts client-side.     | Does not cryptographically verify C2PA trust chains or signer certificates against a root CA list.   |
| Lossless binary/container stripping for JPEG, PNG, WebP, MP4/MOV, PDF, DOCX/XLSX/PPTX, MP3. | Metadata stripping does not remove invisible pixel-level watermarks such as SynthID.                 |
| Explicit local canvas re-encode path for HEIC, HEIF, AVIF, and animated/raster GIF inputs.  | Absence of metadata never proves authenticity or human origin (headers can be wiped or forged).      |
| Open-source core parser (`metaout-core`, MIT) and Chrome/Firefox MV3 companion extension.   | Corrupt or non-standard proprietary RAW maker notes may not expose every vendor-specific tag.        |

### Summary

MetaOut is a free, zero-upload browser utility and open-source parser for inspecting and cleaning file metadata across images, video, documents, and audio. Results should be corroborated with standard source verification and geolocation/chronolocation checks.

### Ownership

Maintained by Conan (`contact@metaout.com`), with the core metadata engine published under the MIT License (`https://github.com/whhxf/metaout-core`).

### Ethical Considerations

* Preserve original unstripped evidence files before sanitizing working copies for publication.
* Do not treat missing metadata or stripped C2PA tags as proof of authenticity or human capture.
* Verify GPS coordinates and timestamps independently before citing location claims.

### Related Tools:

* [Jimpl](jimpl.md)
* [Metadata Remover](metadata-remover.md)
* [C2PA Checker](c2pa-checker.md)

#### Sources

[https://metaout.com/](https://metaout.com/)

[https://metaout.com/metadata-viewer/](https://metaout.com/metadata-viewer/)

[https://metaout.com/c2pa-viewer/](https://metaout.com/c2pa-viewer/)

[https://metaout.com/privacy/](https://metaout.com/privacy/)

[https://github.com/whhxf/metaout-core](https://github.com/whhxf/metaout-core)
