---
title: "AI-generated content provenance"
weight: 18
---

Llamatik produces AI-generated text, images and video. This guide describes how that content is identified as AI-generated, in the Llamatik app and in your own app when you use the library. It describes what is implemented. It is not a statement of legal compliance.

## What the Llamatik app does

| Surface | Behaviour |
|---|---|
| Chat (assistant text, images, video) | Assistant messages show a small **AI generated** label with an info dialog. User messages never show it. |
| Onboarding | The "Run models on your device" page states that generated content is AI-generated and may be inaccurate. |
| Copied text | **Copy** on an assistant message appends a short disclosure line (for example `— AI generated`, localized) to prose. Code, commands, JSON/XML, bare URLs and short one-line values are copied unchanged so they paste intact. Copying your own messages is unchanged. |
| Saved images | **Save image** writes a PNG with embedded provenance metadata to the gallery (Android, iOS) or `~/Pictures/Llamatik` (Desktop). On Web the PNG is downloaded through the browser, byte for byte. |
| Saved videos | Saved MP4 files carry the same provenance on Android, iOS and Desktop. On Web, MP4 (Chrome, Safari) carries XMP and WebM (Firefox) carries the same packet in a Matroska tag. |

By default no visible watermark is burned into images or video. **Settings → Visible AI label** (off by default) adds one: see [Visible label](#visible-label).

## How it works: XMP metadata

Provenance is written locally, at the export boundary, as an XMP packet. It does not depend on stable-diffusion.cpp. The code is in the `:core` module, package `com.llamatik.core.provenance`.

| Type | Role |
|---|---|
| `GeneratedContentProvenance` | The statement: content type, generator, engine, model name, timestamp, format version |
| `GeneratedContentExporter` | Library entry point: `encodePng`, `apply`, `markText`, `markTextForSharing` |
| `VisibleLabel` | Draws a visible "AI GENERATED" badge onto raw RGBA pixels |
| `TextProvenance` | Appends a disclosure line to AI-generated text |
| `ContentProvenanceWriter` | Interface for writers. `DefaultContentProvenanceWriter` is the built-in XMP writer |
| `ContentProvenanceReader` | Reads the metadata back: `extractXmp`, `isAiGenerated` |

The metadata is machine-readable: `Iptc4xmpExt:DigitalSourceType = trainedAlgorithmicMedia` and `llamatik:AIGenerated = True`.

### What is included

Content type, `AI generated = true`, generator (`Llamatik`), engine (for example `stable-diffusion.cpp`), model display name when known, generation timestamp (UTC) and format version.

It deliberately contains **no** prompt, negative prompt, seed or generation settings, file paths, device or user identifiers, or location. Nothing is uploaded and no service is contacted.

### Supported formats

| Format | Provenance | Notes |
|---|---|---|
| PNG | Yes | `iTXt` chunk `XML:com.adobe.xmp`, plus a `tEXt` chunk `llamatik:ai-generated` |
| JPEG | Writer supported | XMP in an APP1 segment. The app does not export JPEG |
| MP4 | Yes | Adobe XMP `uuid` box appended after muxing |
| WebP | No | The writer reports a failure |
| WebM | Yes | Web fallback when the browser cannot record MP4. A Matroska `Tags` element at the end of the file holds a `llamatik:ai-generated` tag and the XMP packet as an `XMP` tag. Other tools may not display it like XMP |

If embedding fails, the content is still saved unchanged.

### Text

Plain text cannot carry XMP, so copied text gets a visible disclosure line instead. `GeneratedContentExporter.markText(text, label)` (or `TextProvenance.withDisclosure`) appends it once and leaves blank text unchanged. For text that goes to a clipboard or share sheet, use `markTextForSharing` (`TextProvenance.forSharing`): it only marks prose, and leaves code, commands, JSON/XML, bare URLs and short one-line values unchanged, so they still paste intact. `TextProvenance.looksLikeMachineText` is the heuristic it uses: when unsure it treats text as prose. The line is easy to delete, like all provenance here.

### Visible label

XMP is invisible and platforms often strip it. A visible badge survives re-encoding. `VisibleLabel.apply(rgba, width, height)` returns a copy of the pixels with a small "AI GENERATED" badge in the bottom-right corner, drawn with a built-in pixel font (A–Z, so the text is always English). It returns the image unchanged if it is too small to hold the badge.

```kotlin
val encoded = GeneratedContentExporter.encodePng(
    rgba, width = 512, height = 512,
    provenance = provenance,
    visibleLabel = VisibleLabel.DEFAULT_TEXT,   // null (default) = no visible label
)
```

In the Llamatik app this is **Settings → Visible AI label**. It is off by default and applies to saved images and to every frame of saved videos. For video, call `VisibleLabel.apply` on each frame before `VideoSaver.saveVideo`.

## Limits

- The metadata is **not cryptographically signed and not tamper-evident**. Anyone can remove or edit it, and many platforms strip metadata when re-encoding or uploading.
- It is **not a C2PA Content Credential**. The `ContentProvenanceWriter` interface lets you plug in a signed writer without changing callers.

## Your own obligations

Llamatik marks what it exports. If you publish AI-generated content from your app, you may have duties of your own, for example under EU AI Act Article 50(4): deployers must disclose deepfakes, and AI-generated text published to inform the public on matters of public interest. Keep the marking in place, do not strip it, and add the disclosure your use case requires. This guide is not legal advice.

## Use it in your app

`StableDiffusionBridge` still returns raw RGBA. The library never applies provenance automatically, so call `GeneratedContentExporter` when you export.

```kotlin
import com.llamatik.core.provenance.*

val rgba = StableDiffusionBridge.txt2img(prompt = "a lighthouse at dusk")

val encoded = GeneratedContentExporter.encodePng(
    rgba, width = 512, height = 512,
    provenance = GeneratedContentProvenance(
        contentType = GeneratedContentType.IMAGE,
        engine = "stable-diffusion.cpp",
        modelName = "my-model",
    ),
)

saveToFile(encoded.bytes)   // PNG with embedded provenance
if (!encoded.provenanceApplied) {
    // encoded.provenanceError explains why; encoded.bytes is the plain PNG
}
```

`encodePng` uses a dependency-free encoder (PNG row filtering plus a built-in DEFLATE), so output is the same on every platform. Compression is modest compared with zlib at its highest level.

To add provenance to content you have already encoded (PNG, JPEG, MP4 or WebM):

```kotlin
val result = GeneratedContentExporter.apply(
    encoded = mp4Bytes,
    mimeType = ContentMimeType.MP4,
    provenance = GeneratedContentProvenance(contentType = GeneratedContentType.VIDEO),
)
```

A failed embed never fails the export: you get the original bytes back with `provenanceApplied = false`.

### From Llamatik Server

`txt2img` and `img2img` return a PNG that already carries the metadata by default, with `mimeType` and `provenanceApplied` in the response. Send `"format": "rgba"` to opt out and get raw pixels with no metadata, for example when you mark the image yourself. See [Stable Diffusion API](../../llamatik-server/api/stablediffusion/). Video responses are always raw frames.

**Upgrading:** earlier versions returned raw RGBA by default. If your client decodes `imageBase64` as RGBA, send `"format": "rgba"` explicitly or switch to decoding the PNG. The bundled `LlamatikServerClient` request types send their `format` explicitly.

### With the SDK `Assistant`

Images generated by `Assistant` (`generateImage`, `imageToImage`, `generateImageWithControl`) are stored in `ConversationMessage.imagePng` as a PNG that **already carries the AI-generated metadata**. `imageRgba` is `null` for these messages. Decode the PNG for display, and pass it as the encoded input when chaining into `imageToImage` or ControlNet.

{{< hint warning >}}
**Upgrading:** earlier versions stored raw RGBA in `imageRgba`. Read `imagePng` instead.
{{< /hint >}}

```kotlin
assistant.visibleAiLabel = true   // optional, off by default: draws the visible badge on new images

val copied = message.textForExport()   // assistant text + disclosure; your own text unchanged
val png = message.imageForExport()?.bytes   // the marked PNG, ready to save or share; null if no image
```

The visible label is applied when the image is generated, so set `visibleAiLabel` before generating: it cannot be added to a PNG afterwards. `imageForExport` returns an already-marked PNG as it is and never marks it twice.

### Agent tools

The agent's `clipboard.copy` tool copies the text **verbatim**: it is used for commands and snippets that must paste intact. The `share.content` tool marks prose with the disclosure line, because that text goes to other people. Code, commands, JSON/XML and bare URLs are left unchanged.

### Save to the gallery

The `shared` module provides `ImageSaver` and `VideoSaver`. `ImageSaver` stores the bytes unmodified, so the embedded metadata is preserved.

```kotlin
import com.llamatik.app.platform.ImageSaver

val saved = ImageSaver.saveImage(encoded.bytes, ContentMimeType.PNG)
```

`ImageSaver.saveImage` is a `suspend` function. On Web it downloads the bytes through the browser. For video, pass a `provenance` to `VideoSaver.saveVideo`, as shown in the [Video generation guide]({{< relref "video-generation" >}}).

### Check a file

```kotlin
val isAi = ContentProvenanceReader.isAiGenerated(bytes, ContentMimeType.PNG)
val xmp  = ContentProvenanceReader.extractXmp(bytes, ContentMimeType.PNG)
```

Or from a terminal:

```
exiftool -XMP:all image.png   # shows DigitalSourceType and llamatik:* tags
```
