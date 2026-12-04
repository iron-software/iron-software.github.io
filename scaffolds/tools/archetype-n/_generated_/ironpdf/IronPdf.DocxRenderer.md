<!--
N-Full (class, 21 members). Frame: task-gerund lead / feature-fronted abstract. IronPdf.
RenderDocxAsPdf(string), RenderDocxAsPdfAsync, RenderDocxMailMergeAsPdf<TRecord>, RenderDocxMailMergeAsPdfDocuments verified from PAGE FACTS.
Target: IronPdf.DocxRenderer class reference page.
-->

## Injected overview (Markdown)

Converting a Word document to PDF in C# without installing Microsoft Office or LibreOffice is the central job of `DocxRenderer`. Construct one with `new DocxRenderer()` or `new DocxRenderer(DocxRenderOptions)`, call `RenderDocxAsPdf`, and receive a fully formed `PdfDocument` that reflects the document exactly as the built-in Word layout engine resolves it: per-section page sizes, orientations, and margins; headers and footers with live page-number fields; tables, text boxes, shapes, charts, lists, footnotes, and right-to-left text. No browser, no Office automation, no external process.

The class lives in the `IronPdf` namespace, ships in `IronPdf.dll`, and derives from `Object`. Its 21 members divide cleanly into three functional areas.

**Rendering a single document:** `RenderDocxAsPdf` accepts a file path, a `Stream`, or a `byte[]`, so the source can be a file on disk, a network stream, or an in-memory buffer. `RenderDocxAsPdfAsync` mirrors every overload for use in ASP.NET Core controllers or any async pipeline where blocking the thread is undesirable.

**Mail merge to a single PDF:** `RenderDocxMailMergeAsPdf` takes a DOCX template and a `DataTable` or any `IEnumerable<TRecord>`, fills each merge field, and concatenates the results into one `PdfDocument`. The generic overload accepts strongly typed record collections, eliminating the need to build a `DataTable` by hand. `RenderDocxMailMergeAsPdfAsync` is the awaitable counterpart.

**Mail merge to separate PDFs:** `RenderDocxMailMergeAsPdfDocuments` (and its async form `RenderDocxMailMergeAsPdfDocumentsAsync`) returns an `IReadOnlyList<PdfDocument>`, one document per record, which is the right choice when each recipient needs an individually saved or emailed file rather than a combined printout.

Fine-grained layout control is available through the `RenderingOptions` property, which exposes a `DocxRenderOptions` object. Per-call overrides are also accepted directly on every render method via the optional `Options` parameter, so a single renderer instance can produce documents with different settings in the same session.

```csharp
using IronPdf;
using System.Collections.Generic;

var renderer = new DocxRenderer();

// Convert a DOCX file to PDF
using PdfDocument single = renderer.RenderDocxAsPdf("contract.docx");
single.SaveAs("contract.pdf");

// Mail merge: one PDF per record
var records = new List<InvoiceRecord> { new("Alice", 1200m), new("Bob", 950m) };
IReadOnlyList<PdfDocument> invoices =
    renderer.RenderDocxMailMergeAsPdfDocuments("invoice-template.docx", records);
foreach (var (doc, i) in invoices.Select((d, i) => (d, i)))
    doc.SaveAs($"invoice-{i}.pdf");
```

The returned `PdfDocument` is a standard IronPDF document: apply stamps, merge pages, add digital signatures, or set security permissions before saving. For background on the rendering pipeline see the [IronPDF documentation hub](https://ironpdf.com/docs/), the [DOCX to PDF how-to](https://ironpdf.com/how-to/docx-to-pdf/), the [mail merge how-to](https://ironpdf.com/how-to/docx-mail-merge/), and the [DOCX rendering examples](https://ironpdf.com/examples/docx-to-pdf/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocxRenderer Class - IronPDF C# API Reference`
- v2 (human): `DocxRenderer: Convert DOCX to PDF in C#`
- v3 (balanced): `DocxRenderer Class | IronPDF C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Convert Word DOCX files to PDF in C# with IronPDF DocxRenderer. Render from path, stream, or bytes, sync or async, with full mail merge support.`
- v2 (human): `Turn Word documents into PDFs in C# without Office. DocxRenderer handles layout, headers, tables, and mail merge, returning a PdfDocument ready to save.`
- v3 (balanced): `Reference for IronPDF DocxRenderer in C#: render DOCX to PDF from file, stream, or bytes, and run mail merge to one PDF or separate documents per record.`

---

## Structured data

**TechArticle abstract**

> Converting Word documents to PDF in C# without Office or LibreOffice is the primary role of the IronPDF DocxRenderer class. Construct it with new DocxRenderer() or new DocxRenderer(DocxRenderOptions), then call RenderDocxAsPdf (accepting a file path, Stream, or byte array) to receive a PdfDocument that preserves section layout, headers, footers, tables, shapes, and right-to-left text. Async overloads are available for every render method. Mail merge is supported through RenderDocxMailMergeAsPdf, which merges a DataTable or IEnumerable of typed records into a single PDF, and RenderDocxMailMergeAsPdfDocuments, which returns an IReadOnlyList of PdfDocument, one per record.

**FAQPage entries**

```json
[
  {
    "question": "Where does DocxRenderer live in the IronPDF API?",
    "answer": "DocxRenderer is a class in the IronPdf namespace, shipped in IronPdf.dll. It derives from Object. Construct it with new DocxRenderer() or new DocxRenderer(DocxRenderOptions) and call RenderDocxAsPdf or one of its mail-merge counterparts."
  },
  {
    "question": "Does DocxRenderer require Microsoft Office or LibreOffice to be installed?",
    "answer": "No. DocxRenderer uses IronPDF's built-in Word layout engine, so no external Office installation is needed. It resolves page sizes, orientations, margins, headers, footers, tables, shapes, charts, footnotes, and right-to-left text entirely within the library."
  },
  {
    "question": "How do you perform a mail merge with DocxRenderer and get one PDF per record?",
    "answer": "Call RenderDocxMailMergeAsPdfDocuments with a template path or byte array and a DataTable or IEnumerable<TRecord>. It returns an IReadOnlyList<PdfDocument> with one document per record. Use RenderDocxMailMergeAsPdf instead when a single combined PDF is preferred."
  },
  {
    "question": "How do you convert a DOCX file to PDF asynchronously with DocxRenderer?",
    "answer": "Use RenderDocxAsPdfAsync, which accepts the same overloads as RenderDocxAsPdf (file path, Stream, or byte array) and returns a Task<PdfDocument>. Pass a CancellationToken to support request cancellation in ASP.NET Core or similar hosts."
  }
]
```