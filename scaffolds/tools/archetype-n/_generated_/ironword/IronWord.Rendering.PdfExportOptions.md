<!--
N-Full (class, 20 members). Frame B (identity-by-role). IronWord.
PdfExportOptions members verified from PAGE FACTS 2026-06-22.
Target: IronWord.Rendering.PdfExportOptions
-->

## Injected overview (Markdown)

Fine-grained control over every aspect of a DOCX-to-PDF conversion is the job of `PdfExportOptions`, the configuration record passed to IronWord's export pipeline when the defaults are not enough. Construct one with `new PdfExportOptions()`, set the properties that matter for the output, and hand it to the export call. The class inherits from `RenderOptions` and lives in the `IronWord.Rendering` namespace.

The twenty members fall into five functional areas:

**Output fidelity:** `Grayscale` strips color for print-ready or archival output. `PageBackground` controls whether the document's background color is rendered. `Links` preserves hyperlinks as clickable annotations. `InteractiveForms` keeps form fields active rather than flattening them. `TaggedPdf` emits structural tags required for screen readers.

**Page selection and layout:** `Pages` accepts a `PageRange` to export a subset of pages rather than the whole document. `PageLabels` carries the document's custom page-numbering scheme into the PDF. `Linearize` produces a web-optimized, fast-loading file. `CompressObjects` reduces file size by compressing internal PDF objects.

**Standards conformance:** `PdfA` sets the `PdfAConformance` level (PDF/A-1b, PDF/A-2u, and so on) for long-term archival. `PdfUA` sets the `PdfUAConformance` level for accessibility compliance. `PdfVersion` pins the output to a specific `PdfVersion` value.

**Document identity and navigation:** `Metadata` returns a `PdfMetadataOptions` object for author, title, subject, and keyword fields. `Outline` returns a `PdfOutlineOptions` object that governs the bookmark tree. `DisplayDocTitle` controls whether the PDF viewer shows the document title rather than the filename in the title bar. `Deterministic` makes repeated exports byte-identical, which is useful for caching and diffing.

**Security and signing:** `Security` returns a `PdfSecurityOptions` object for owner and user passwords, encryption strength, and permission flags. `Signature` accepts a `PdfSignatureOptions` object for digital signing. `Attachments` holds a `List<PdfAttachment>` for files embedded in the PDF envelope.

```csharp
using IronWord;
using IronWord.Rendering;

var doc = new WordDocument("report.docx");

var options = new PdfExportOptions
{
    Grayscale      = false,
    Linearize      = true,
    TaggedPdf      = true,
    PdfA           = PdfAConformance.PdfA2u,
    Pages          = new PageRange(1, 10),
    DisplayDocTitle = true
};
options.Metadata.Title  = "Quarterly Report";
options.Security.UserPassword = "readonly";

doc.ExportToPdf("report.pdf", options);
```

The [export to PDF how-to](https://ironsoftware.com/csharp/word/how-to/export-to-pdf/) walks through the basic export flow. The [PDF/A compliance guide](https://ironsoftware.com/csharp/word/how-to/pdf-a-compliance/) covers archival conformance levels. The [PDF security example](https://ironsoftware.com/csharp/word/examples/pdf-security/) demonstrates passwords and permissions, and the [IronWord docs hub](https://ironsoftware.com/csharp/word/docs/) links all rendering topics.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfExportOptions Class - IronWord C# API Reference`
- v2 (human): `PdfExportOptions: Control PDF Export in C#`
- v3 (balanced): `PdfExportOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure DOCX-to-PDF export in C# with IronWord PdfExportOptions: set PDF/A conformance, security, metadata, page range, signatures, and more.`
- v2 (human): `Control every detail of IronWord's PDF export in C#: conformance levels, security, metadata, bookmarks, digital signatures, and page selection.`
- v3 (balanced): `Reference for IronWord PdfExportOptions in C#: configure PDF/A, PDF/UA, security, metadata, page range, and signatures for DOCX-to-PDF export.`

---

## Structured data

**TechArticle abstract**

> Fine-grained control over DOCX-to-PDF conversion in C# is the job of the IronWord PdfExportOptions class in the IronWord.Rendering namespace, shipped in IronWord.dll. Construct one with new PdfExportOptions(), configure properties across five areas (output fidelity, page selection, standards conformance, document identity, and security), then pass it to the export call. Key members include PdfA for PDF/A conformance, PdfUA for accessibility, Security for passwords and permissions, Signature for digital signing, Metadata and Outline for document identity and navigation, and Pages for exporting a page subset. The class inherits from RenderOptions.

**FAQPage entries**

```json
[
  {
    "question": "Where does PdfExportOptions live in the IronWord API?",
    "answer": "PdfExportOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It inherits from RenderOptions. Construct it with new PdfExportOptions() and pass it to IronWord's PDF export method."
  },
  {
    "question": "How do you export only certain pages to PDF with IronWord?",
    "answer": "Set the Pages property on PdfExportOptions to a PageRange value specifying the first and last page numbers. Only those pages are included in the exported PDF."
  },
  {
    "question": "How do you make a PDF/A-compliant file with IronWord?",
    "answer": "Set the PdfA property on PdfExportOptions to the desired PdfAConformance level, such as PdfAConformance.PdfA2u, before passing the options to the export call. Combine it with TaggedPdf = true for PDF/UA accessibility compliance."
  },
  {
    "question": "How do you add password protection to an exported PDF in IronWord?",
    "answer": "Access the Security property on PdfExportOptions, which returns a PdfSecurityOptions object, and set the user and owner passwords along with any permission flags before exporting."
  }
]
```