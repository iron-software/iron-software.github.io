<!--
N-Full (class, 8 members). Frame B (identity-by-role). IronWord.
ImageExportOptions members verified: AntiAlias, Dpi, Format, MaxPixelsPerPage, Pages, Quality, TransparentBackground, ctor.
Base type: RenderOptions. Namespace: IronWord.Rendering. Assembly: IronWord.dll.
Target: IronWord.Rendering.ImageExportOptions
-->

## Injected overview (Markdown)

Fine-grained control over how a Word document's pages are rasterized belongs to `ImageExportOptions`, the configuration record you pass when exporting a `WordDocument` to image files. Every tunable aspect of the render pipeline, from resolution and compression quality to page selection and background transparency, lives on a single object so the export call stays clean.

Construct one with `new ImageExportOptions()` and set the properties that matter for the target use case. `Dpi` sets the output resolution; 150 is adequate for screen display, while 300 or higher suits print-quality archiving. `Format` accepts a `PageImageFormat` value such as `Png`, `Jpeg`, or `Tiff`. For JPEG and similar lossy formats, `Quality` (0–100) balances file size against visual fidelity. `MaxPixelsPerPage` caps the total pixel count per page, which prevents runaway memory use when rendering large A0 or banner-sized pages at high DPI. `AntiAlias` smooths diagonal edges and text curves; it is on by default and should only be disabled when raw pixel accuracy matters more than visual quality. `TransparentBackground` replaces the default white page background with an alpha channel, which is useful when compositing the exported image into another document or UI layer. Finally, `Pages` accepts a `PageRange` to export a subset of pages rather than the entire document, avoiding unnecessary processing when only a cover page or a specific section is needed.

```csharp
using IronWord;
using IronWord.Rendering;

using var doc = new WordDocument("report.docx");

var options = new ImageExportOptions
{
    Dpi = 300,
    Format = PageImageFormat.Png,
    AntiAlias = true,
    TransparentBackground = false,
    Quality = 90,
    Pages = new PageRange(1, 3)
};

doc.ExportToImages("output/page", options);
```

The [export Word to image how-to](https://ironsoftware.com/csharp/word/how-to/export-word-to-image/) walks through the full pipeline, the [rendering options guide](https://ironsoftware.com/csharp/word/docs/) covers `RenderOptions` and its subclasses, and the [IronWord examples gallery](https://ironsoftware.com/csharp/word/examples/) shows additional export scenarios.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `ImageExportOptions Class - IronWord C# API`
- v2 (human): `ImageExportOptions: Export Word Pages to Images in C#`
- v3 (balanced): `ImageExportOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure Word-to-image rendering in C# with IronWord ImageExportOptions: set DPI, format, quality, page range, and transparency for each export.`
- v2 (human): `Control DPI, format, quality, and page range when exporting Word documents to images in C# using IronWord's ImageExportOptions class.`
- v3 (balanced): `Reference for IronWord ImageExportOptions in C#: configure Dpi, Format, Quality, Pages, and TransparentBackground for Word-to-image export.`

---

## Structured data

**TechArticle abstract**

> Precise control over Word-to-image rendering in C# comes from configuring an ImageExportOptions object before calling the export method on a WordDocument. Set Dpi for resolution, Format to choose a PageImageFormat such as Png or Jpeg, Quality for lossy compression, MaxPixelsPerPage to cap memory use on large pages, AntiAlias to smooth edges, TransparentBackground to emit an alpha channel, and Pages to target a PageRange subset. ImageExportOptions inherits from RenderOptions and lives in the IronWord.Rendering namespace in IronWord.dll.

**FAQPage entries**

```json
[
  {
    "question": "Where does ImageExportOptions live in the IronWord API?",
    "answer": "ImageExportOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It inherits from RenderOptions and is constructed with new ImageExportOptions() before being passed to a WordDocument export method."
  },
  {
    "question": "How do you set the output resolution when exporting a Word document to an image in C#?",
    "answer": "Set the Dpi property on an ImageExportOptions instance. Use 150 for screen display or 300 and above for print-quality output. Pass the configured object to the export method on WordDocument."
  },
  {
    "question": "How do you export only specific pages of a Word document to images?",
    "answer": "Assign a PageRange value to the Pages property of ImageExportOptions. Only the pages within that range are rendered, which avoids processing the entire document when just a cover page or a section is needed."
  },
  {
    "question": "How do you export a Word page with a transparent background in C#?",
    "answer": "Set TransparentBackground to true on ImageExportOptions and choose a format that supports alpha channels, such as PageImageFormat.Png. The default white background is replaced with transparency in the exported image."
  }
]
```