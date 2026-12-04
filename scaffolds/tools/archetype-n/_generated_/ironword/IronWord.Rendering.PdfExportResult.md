<!--
N-Mid (2 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.PdfExportResult.html
-->

## Injected overview (Markdown)

After exporting a Word document to PDF with IronWord, `PdfExportResult` gives you the diagnostic detail needed to confirm the operation succeeded and to log or validate the output. The record surfaces two properties: `ByteCount`, which reports the total size of the written PDF in bytes, and `PagesWritten`, which tells you exactly how many pages were committed to the file.

Both properties are read-only and populated as soon as the export completes, so no additional calls are required to retrieve them. `ByteCount` is typed as `long`, accommodating large documents without overflow, while `PagesWritten` is an `int` that maps directly to the page count visible in the finished PDF. Together they let you enforce size budgets, build audit logs, or surface a quick summary to end users without opening the file again.

`PdfExportResult` extends `RenderResult`, the shared base for IronWord rendering outcomes, so it fits naturally into any helper that already handles the base type.

```csharp
using IronWord;
using IronWord.Rendering;

WordDocument doc = WordDocument.FromFile("report.docx");
PdfExportResult result = doc.ExportToPdf("report.pdf");
Console.WriteLine($"Pages: {result.PagesWritten}, Size: {result.ByteCount} bytes");
```

See the [IronWord getting-started guide](https://ironsoftware.com/csharp/word/get-started/) for setup, and the [export to PDF how-to](https://ironsoftware.com/csharp/word/how-to/export-to-pdf/) for the full export workflow.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfExportResult Class - IronWord C# API`
- v2 (human): `PdfExportResult: PDF Export Stats in C#`
- v3 (balanced): `PdfExportResult Class | IronWord C# API`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Inspect PDF export results in C# with IronWord's PdfExportResult class: read ByteCount and PagesWritten after exporting a Word document to PDF.`
- v2 (human): `Check page count and file size after a Word-to-PDF export in C# using IronWord's PdfExportResult class with ByteCount and PagesWritten properties.`
- v3 (balanced): `Reference for IronWord's PdfExportResult in C#: read ByteCount and PagesWritten to validate and log a Word-to-PDF export operation.`

---

## Structured data

**TechArticle abstract**

> Validate and log a Word-to-PDF export in C# by reading the two properties on PdfExportResult: ByteCount reports the total size of the written file in bytes, and PagesWritten gives the number of pages committed to the PDF. Both are populated immediately after the export completes, requiring no additional calls. PdfExportResult is in the IronWord.Rendering namespace, ships in IronWord.dll, and derives from RenderResult.

**FAQPage entries**

```json
[
  {
    "question": "Where does PdfExportResult live in the IronWord API?",
    "answer": "PdfExportResult is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from RenderResult and is returned by the PDF export method on WordDocument."
  },
  {
    "question": "How do you check how many pages were written during a PDF export in C#?",
    "answer": "Read the PagesWritten property on the PdfExportResult returned after calling the PDF export method. Use ByteCount alongside it to verify the file size in bytes."
  }
]
```