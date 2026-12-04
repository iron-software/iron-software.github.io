<!--
N-Full (class, 29 members). Frame: task-gerund lead / feature-fronted abstract.
DocxRenderOptions members verified from PAGE FACTS 2026-06-22.
Target: IronPdf.DocxRenderOptions API reference page.
-->

## Injected overview (Markdown)

Controlling how a Word document becomes a PDF starts with `DocxRenderOptions`. Construct one, set the properties that matter for the job, and pass it to `DocxRenderer.RenderDocxAsPdf`. Every property is optional: leaving a property at its default lets each section of the source document keep the page size, orientation, and margins it already has in Word, which is the right behavior for mixed-format reports.

With 29 members, the options divide into clear functional groups:

**Page geometry:** `PaperSize`, `PaperOrientation`, `MarginTop`, `MarginBottom`, `MarginLeft`, and `MarginRight` (all nullable, in millimetres) override the document's own layout. When a standard size is not enough, `SetCustomPaperSizeInMillimeters`, `SetCustomPaperSizeInCentimeters`, `SetCustomPaperSizeInInches`, and `SetCustomPaperSizeInPoints` accept exact dimensions.

**Content and fields:** `UpdateFields` controls how Word field codes (dates, page counts, cross-references) are evaluated before rendering. `CreatePdfFormsFromContentControls` promotes Word content controls to interactive PDF form fields. `Comments` and `Revisions` determine whether tracked changes and annotations appear in the output. `ShowHiddenText` surfaces text marked hidden in the source.

**Navigation and accessibility:** `BookmarkHeadingLevels` sets how many heading levels become PDF bookmarks. `IncludeWordBookmarks` carries named Word bookmarks into the PDF. `Hyperlinks` preserves clickable links. `TaggedPdf` emits a tagged PDF structure for screen-reader accessibility.

**Rendering quality and output:** `GrayScale` converts the output to monochrome. `RenderPageBackground` controls whether page background colors and watermarks are painted. `FirstPageNumber` sets the starting page number for fields. `MaxPages` caps the output length. `Timeout` limits the render duration in seconds.

**Fonts and culture:** The `Fonts` property returns a `DocxFontOptions` object; call `Fonts.FontFolders.Add(path)` to register directories containing custom or corporate typefaces. `Culture` supplies a `CultureInfo` that governs locale-sensitive field formatting such as dates and number separators.

**Diagnostics:** Assign a callback to `WarningCallback` to receive `DocxRenderWarning` objects at render time, useful for detecting missing fonts or unsupported features without aborting the conversion. `Clone` produces a deep copy of the options object, handy when generating several PDFs from the same base configuration with small per-document variations.

```csharp
using IronPdf;
using System.Globalization;

var options = new DocxRenderOptions
{
    PaperSize       = PdfPaperSize.A4,
    MarginTop       = 20,
    MarginBottom    = 20,
    BookmarkHeadingLevels = 2,
    Hyperlinks      = true,
    TaggedPdf       = true,
    Culture         = new CultureInfo("en-GB"),
    WarningCallback = w => Console.WriteLine($"Render warning: {w}"),
};
options.Fonts.FontFolders.Add("/app/fonts");

using var pdf = new DocxRenderer().RenderDocxAsPdf("report.docx", options);
pdf.SaveAs("report.pdf");
```

For a quick start, see the [IronPDF get-started guide](https://ironpdf.com/get-started/). The [DOCX to PDF how-to](https://ironpdf.com/how-to/docx-to-pdf/) covers the full rendering pipeline, and the [PDF forms example](https://ironpdf.com/examples/pdf-form-creation/) shows how content controls become interactive fields. Accessibility tagging is covered in the [tagged PDF how-to](https://ironpdf.com/how-to/tagged-pdf/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocxRenderOptions Class - IronPDF C# API Reference`
- v2 (human): `DocxRenderOptions: DOCX to PDF Options in C#`
- v3 (balanced): `DocxRenderOptions Class | IronPDF C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure DOCX to PDF rendering in C# with IronPDF DocxRenderOptions: set paper size, margins, bookmarks, fonts, forms, and accessibility options.`
- v2 (human): `Fine-tune Word-to-PDF conversion in C# with DocxRenderOptions: control page layout, bookmarks, fonts, fields, and tagged PDF output in IronPDF.`
- v3 (balanced): `Reference for IronPDF DocxRenderOptions in C#: configure paper size, margins, fonts, bookmarks, and PDF forms when rendering DOCX files to PDF.`

---

## Structured data

**TechArticle abstract**

> Fine-tuning a Word-to-PDF conversion in C# is handled through the IronPDF DocxRenderOptions class. Construct one, configure page geometry with PaperSize, PaperOrientation, and the four margin properties, then control content with UpdateFields, Comments, Revisions, and CreatePdfFormsFromContentControls. Navigation and accessibility are governed by BookmarkHeadingLevels, IncludeWordBookmarks, Hyperlinks, and TaggedPdf. Register custom typeface directories through the Fonts property and assign a WarningCallback to capture render-time diagnostics. Pass the configured object to DocxRenderer.RenderDocxAsPdf to produce the final PDF.

**FAQPage entries**

```json
[
  {
    "question": "Where does DocxRenderOptions live in the IronPDF API?",
    "answer": "DocxRenderOptions is a class in the IronPdf namespace, shipped in IronPdf.dll. It derives from Object and is passed directly to DocxRenderer.RenderDocxAsPdf to control every aspect of the Word-to-PDF conversion."
  },
  {
    "question": "How do you set a custom page size when converting DOCX to PDF in C#?",
    "answer": "Assign a standard size to the PaperSize property, or call one of the SetCustomPaperSizeInMillimeters, SetCustomPaperSizeInCentimeters, SetCustomPaperSizeInInches, or SetCustomPaperSizeInPoints methods with explicit width and height values. Leaving PaperSize null preserves each section's own size from the Word document."
  },
  {
    "question": "How do you add custom fonts when rendering a DOCX file with IronPDF?",
    "answer": "Access the Fonts property on DocxRenderOptions, which returns a DocxFontOptions object, and call Fonts.FontFolders.Add with the path to the directory containing the font files. IronPDF will search those folders during rendering."
  },
  {
    "question": "How do you capture render warnings during DOCX to PDF conversion?",
    "answer": "Assign an Action<DocxRenderWarning> delegate to the WarningCallback property of DocxRenderOptions before calling RenderDocxAsPdf. The callback is invoked for each warning, such as a missing font or an unsupported Word feature, without interrupting the conversion."
  }
]
```