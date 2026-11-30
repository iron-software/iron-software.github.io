<!--
N-Full (class, 30 members). Frame: task-gerund lead. IronWord.
ToPdf/ToPdfAsync/ToPdfBytes, ToHtml/ToHtmlAsync/ToHtmlString, ToImages, ToEpub, ToMhtml,
MailMerge/MailMergeToPdf/MailMergeToPdfAsync/MailMergeToPdfBytes/MailMergeToPdfDocuments verified.
GetLayout, GetPageCount, RenderOptions, PdfExportOptions, HtmlExportOptions, ImageExportOptions,
MailMergeOptions, MailMergeRenderOptions, PdfExportResult, HtmlExportResult, ImageExportResult verified.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.WordRenderer.html
-->

## Injected overview (Markdown)

Converting DOCX documents to PDF, HTML, images, EPUB, and MHTML in C# centers on `WordRenderer`. Construct one with `new WordRenderer()`, pass a DOCX as a byte array, stream, or file path, and receive a fully rendered output with no dependency on Microsoft Office, a browser, or any external runtime. IronWord's own Word-compatible layout engine handles fonts, tables, headers, footers, and field codes internally.

Instances are thread-safe and inexpensive to create. The process-wide font cache is shared across all instances, so creating many renderers or reusing a single long-lived one carries the same font-loading cost. Both patterns are valid in ASP.NET Core services, background workers, and desktop applications.

The 30 members group into four functional areas:

**Layout inspection:** `GetLayout` returns a `DocumentLayout` describing page geometry and content positions; `GetPageCount` returns a plain integer page count. Both accept an optional `RenderOptions` for resolution and font-substitution hints.

**PDF export:** `ToPdf` writes to a `Stream` or file path and returns a `PdfExportResult`. `ToPdfAsync` is the awaitable form. `ToPdfBytes` returns the PDF as a `byte[]` directly, which suits in-memory pipelines. All overloads accept a `PdfExportOptions` for compliance level, compression, and metadata.

**HTML, MHTML, and EPUB export:** `ToHtml`, `ToMhtml`, and `ToEpub` each write to a stream or file path and return an `HtmlExportResult`. `ToHtmlAsync` is the async variant. `ToHtmlString` returns the markup as a plain `string` for embedding in a response body. Pass `HtmlExportOptions` to control image embedding, CSS scoping, and encoding.

**Mail merge:** `MailMerge` fills a single template and returns the merged DOCX bytes. The `MailMergeToPdf` family merges a collection of recipients and writes one combined PDF or one PDF per recipient. `MailMergeToPdfDocuments` accepts an `Action<int, byte[]>` callback to stream individual documents without buffering the full list. Async variants (`MailMergeToPdfAsync`, `MailMergeToPdfDocumentsAsync`) keep long merge jobs off the calling thread. Supply a `MailMergeRenderOptions` to control page breaks between recipients and PDF output settings.

```csharp
using IronWord.Rendering;
using IronWord.Rendering.Options;

var renderer = new WordRenderer();

byte[] docx = File.ReadAllBytes("template.docx");

// Export to PDF in one call; no Office installation needed.
PdfExportResult pdf = renderer.ToPdf(
    docx,
    File.OpenWrite("output.pdf"),
    new PdfExportOptions { Compliance = PdfCompliance.PdfA2A });

Console.WriteLine($"Pages rendered: {pdf.PageCount}");

// Merge a typed list and produce one PDF per recipient.
var recipients = new List<CustomerRecord> { /* ... */ };
IReadOnlyList<byte[]> docs = renderer.MailMergeToPdfDocuments(docx, recipients);
```

The [IronWord documentation](https://ironsoftware.com/csharp/word/docs/) covers installation and licensing. The [convert Word to PDF how-to](https://ironsoftware.com/csharp/word/how-to/convert-word-to-pdf/) walks through PDF export options, and the [mail merge how-to](https://ironsoftware.com/csharp/word/how-to/mail-merge/) explains recipient data sources and per-document callbacks. The [convert Word to HTML example](https://ironsoftware.com/csharp/word/examples/convert-word-to-html/) demonstrates `ToHtml` and `ToHtmlString` in a web context.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `WordRenderer Class - IronWord C# API Reference`
- v2 (human): `WordRenderer: Convert DOCX to PDF and HTML in C#`
- v3 (balanced): `WordRenderer Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Use IronWord WordRenderer in C# to convert DOCX to PDF, HTML, images, EPUB, and MHTML. No Office required. Supports mail merge, async, and thread-safe reuse.`
- v2 (human): `Convert Word documents to PDF, HTML, and images in C# with IronWord's WordRenderer. Office-free, thread-safe, with mail merge and async support.`
- v3 (balanced): `Reference for IronWord WordRenderer in C#: export DOCX to PDF, HTML, images, EPUB, and MHTML, with mail merge overloads and async variants.`

---

## Structured data

**TechArticle abstract**

> Converting DOCX documents to PDF, HTML, images, EPUB, and MHTML in C# runs through the IronWord WordRenderer class. Construct one with new WordRenderer(), pass a DOCX as bytes, a stream, or a file path, and receive rendered output with no dependency on Microsoft Office. The 30 members cover PDF export via ToPdf, ToPdfAsync, and ToPdfBytes; HTML and EPUB export via ToHtml, ToMhtml, ToEpub, and ToHtmlString; layout inspection via GetLayout and GetPageCount; and a full mail-merge surface via MailMerge, MailMergeToPdf, MailMergeToPdfDocuments, and their async variants. Instances are thread-safe and share a process-wide font cache.

**FAQPage entries**

```json
[
  {
    "question": "Where does WordRenderer live in the IronWord API?",
    "answer": "WordRenderer is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is constructed with new WordRenderer(). No base interface is required; the class is self-contained and thread-safe."
  },
  {
    "question": "How do you convert a DOCX file to PDF in C# without Microsoft Office?",
    "answer": "Create a WordRenderer, read the DOCX into a byte array or open it as a stream, then call ToPdf with an output stream or file path. An optional PdfExportOptions controls compliance level and metadata. ToPdfBytes returns the PDF as a byte array directly, and ToPdfAsync is the awaitable form."
  },
  {
    "question": "How do you run a mail merge and produce one PDF per recipient with WordRenderer?",
    "answer": "Call MailMergeToPdfDocuments with the template bytes and an IEnumerable<T> of typed recipient objects. It returns an IReadOnlyList<byte[]>, one entry per recipient. For large lists, pass an Action<int, byte[]> callback overload to process each document as it is produced without buffering all results. MailMergeToPdfDocumentsAsync is the async variant."
  },
  {
    "question": "Is it safe to share one WordRenderer instance across multiple threads?",
    "answer": "Yes. WordRenderer instances are thread-safe. All instances in the process share the same font cache, so creating many instances or reusing a single one carries the same font-loading overhead. Both patterns suit concurrent workloads such as ASP.NET Core request handlers."
  }
]
```