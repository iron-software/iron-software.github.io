<!--
N-Mid (3 members). Frame C. IronPDF. Members verified 2026-06-22.
Target: IronPdf.ImageSaveOptions class reference page.
-->

## Injected overview (Markdown)

Fine-grained control over JPEG output size and quality is what `ImageSaveOptions` delivers when passed to `PdfDocument.ToJpegImages` or `PdfDocument.RasterizeToImageFiles`. Constructing one and setting its two properties lets you balance visual fidelity against file size without touching any other part of the rendering pipeline.

`JpegQuality` accepts an integer from 0 to 100 and maps directly to the JPEG encoder's quality setting. Lower values produce smaller files at the cost of visible compression artifacts; a value around 75 is a practical starting point for web delivery or email attachments. `HighQualityImageSubsampling` controls chroma subsampling: set it to `true` to retain finer color detail in gradients and photographs, or `false` to let the encoder apply standard 4:2:0 subsampling and shave additional bytes from each page image. Both properties default to the same values used by the overloads that accept no options, so adding an `ImageSaveOptions` with no changes is a safe, non-breaking addition to existing code.

```csharp
using IronPdf;

var pdf = PdfDocument.FromFile("report.pdf");
var opts = new ImageSaveOptions { JpegQuality = 72, HighQualityImageSubsampling = false };
pdf.ToJpegImages(opts, "page_*.jpg", DPI: 150);
```

The [rasterize PDF to images how-to](https://ironpdf.com/how-to/rasterize-pdf-to-images/) covers DPI selection and naming patterns, and the [PDF to image examples](https://ironpdf.com/examples/pdf-to-image/) show common export scenarios.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `ImageSaveOptions Class - IronPDF C# API Reference`
- v2 (human): `ImageSaveOptions: Control JPEG Quality in C#`
- v3 (balanced): `ImageSaveOptions Class | IronPDF C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure JPEG quality and chroma subsampling in C# with IronPDF's ImageSaveOptions: set JpegQuality and HighQualityImageSubsampling for ToJpegImages.`
- v2 (human): `Tune JPEG file size and quality when exporting PDFs to images in C# with IronPDF's ImageSaveOptions class: control quality and subsampling per export.`
- v3 (balanced): `Reference for IronPDF's ImageSaveOptions in C#: set JpegQuality and HighQualityImageSubsampling for ToJpegImages and RasterizeToImageFiles.`

---

## Structured data

**TechArticle abstract**

> Passing an ImageSaveOptions to PdfDocument.ToJpegImages or PdfDocument.RasterizeToImageFiles in IronPDF gives per-export control over JPEG encoder settings. JpegQuality sets the compression level from 0 to 100, and HighQualityImageSubsampling toggles chroma subsampling to balance color fidelity against output file size. Defaults match the overloads that take no options.

**FAQPage entries**

```json
[
  {
    "question": "Where does ImageSaveOptions live in the IronPDF API?",
    "answer": "ImageSaveOptions is a class in the IronPdf namespace, shipped in IronPdf.dll. It derives from Object and is consumed by the PdfDocument.ToJpegImages and PdfDocument.RasterizeToImageFiles overloads that accept an ImageSaveOptions argument."
  },
  {
    "question": "How do you reduce JPEG file size when exporting a PDF to images in C#?",
    "answer": "Create an ImageSaveOptions, lower JpegQuality below the default (for example to 72 or 75), and set HighQualityImageSubsampling to false. Pass the instance to PdfDocument.ToJpegImages or PdfDocument.RasterizeToImageFiles alongside your DPI and file-name pattern."
  }
]
```