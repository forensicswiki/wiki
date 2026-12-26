---
tags:
  - Vendor
  - Commercial Software
  - Windows
---
Tracewind is a software vendor focused on offline investigation tools for recorded video from CCTV,
DVR, NVR, dashcam, and mobile sources. Its tools are designed to run on hardware controlled by the
user so that source footage, indexes, and outputs remain local.

## Products

### Tracewind Player

Tracewind Player (also distributed as Multi-Format Security Video Player) is a Windows 10/11
64-bit desktop application for opening, reviewing, and transcoding proprietary surveillance video
exports that standard media players cannot decode directly.

#### Supported Brands, Extensions, and Codecs

Documented compatibility covers 62+ proprietary security and standard video formats, including
exports from the following recording systems:

* Hikvision (PlayCtrl/IMKH PS and Hikvision MPEG-4 streams)
* Dahua (`.dav` and SVAC containers, multi-channel exports)
* Axis (AXIS Camera Station ASF, MKV, and MP4 exports)
* Uniview / UNV (`.ts`, `.mp4`, and recorder exports)
* Bosch (BVMS / DIVAR ASF and MP4 exports)
* Tiandy, Kedacom, Huawei iVS, GeoVision, TVT, Xiongmai, Jooan, and OEM DVR/NVR exports (such as
  Lorex, Swann, and Amcrest `.dav` and `.264` files)

Typical registered extensions include `.dav`, `.264`, `.h264`, `.265`, `.h265`, `.hevc`, `.dat`,
`.dvr`, `.ivs`, `.mbf`, `.h3crd`, `.bsr`, `.cf4`, `.dvf`, `.gmf`, `.ifv`, `.jav`, `.ked`, `.lvf`,
`.rec`, `.smf`, `.avx`, `.svac`, `.ps`, `.ts`, `.m2ts`, `.asf`, `.mkv`, `.avi`, `.mp4`, and
`.mov`. Supported codecs include H.264/AVC, H.265/HEVC, SVAC 1, unencrypted 8-bit SVAC 2
(GB/T 25724), MPEG-4 (including Hikvision MPEG-4), MJPEG, MPEG-2, VP8/VP9, and AV1.

#### Playback and Analysis Capabilities

* Opens proprietary containers, raw elementary streams, mislabelled `.mp4` files, and damaged or
  truncated exports in read-only mode without modifying original files
* Separates multi-channel multiplexed single-file dumps (2, 4, 9, or 16 interleaved camera streams)
  into a synchronized split grid with solo-channel viewing and per-channel MP4 export
* Skips damaged segments and marks them on the timeline, and explains why encrypted or unreadable
  files cannot be decoded instead of displaying garbled frames
* Provides 1 to 8x zoom and pan, hover timeline thumbnails, frame stepping, and A-B clip marking

#### Transcoding and Enhancement Caveats

Optional features include standard H.264 MP4 transcoding (full file or A-B segment), batch export
queues, nine classic enhancement filters, Adaptive Smart Enhance, and offline GPU DirectML AI
enhancement (deinterlace, stabilization, low-light denoise, deblur, 2x/4x super-resolution, and
still-frame enhancement).

Enhanced, denoised, or upscaled frames are generated or modified visual outputs intended solely for
human review. They must not replace original evidence files or be treated as unaltered source
captures.

#### Limitations

* Does not decrypt encrypted SVAC or encrypted vendor video streams
* SVAC 10-bit and certain SVAC 2 variants are not yet supported
* No hardware video decoding and no subtitle support
* Some proprietary formats convert slowly on first open before local caching

#### Licensing

Multi-format playback is free and runs offline on Windows 10/11 x64. Optional MP4 transcoding,
classic enhancement, and offline GPU AI enhancement offer a one-month trial (online activation and
startup checks) and paid options (monthly subscription with online startup checks, or a one-time
99-year single-PC offline license).

### Other Published Tools

* **Tracewind Search** (Windows, NVIDIA GPU): Offline indexing and natural-language or photo-based
  search for people, faces, vehicles, and scenes in recorded video.
* **Tracewind Vehicle** (Windows, NVIDIA GPU): Offline vehicle and license-plate search across
  recordings and image batches (plate recognition is tuned for mainland-China formats today).
* **Tracewind Enhance** (Windows, CPU): Offline dehazing, wide-angle and fisheye correction,
  four-view synchronized playback, and image-based height estimation (estimate only, not a legal
  measurement).
* **Tracewind Redact** (Windows): Manual region mosaicking and blackout with standard MP4 export.
* **Tracewind Face** (Windows, CPU or NVIDIA GPU): Frontalization and sharpening of low-quality
  face images for human review only; outputs must not be used to confirm identity or for automated
  face matching.

### Open-Source Utility

Tracewind maintains `multicam-dump-player`, an Apache-2.0 Python command-line utility for reading
interleaved multi-camera `luo` `.dat` DVR dumps and playing or exporting synchronized grids.

## External Links

* [Tracewind Official Website](https://tracewind.world/)
* [Tracewind Player Product Page](https://tracewind.world/products/player/)
* [Tracewind Video Format Guides](https://tracewind.world/formats/)
* [multicam-dump-player on GitHub](https://github.com/tracewind-world/multicam-dump-player)
