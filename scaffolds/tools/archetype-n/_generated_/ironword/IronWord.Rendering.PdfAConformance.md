<!--
N-Lite/enum. Members verified 2026-06-22: None, PdfA1a, PdfA1b, PdfA2a, PdfA2b, PdfA2u, PdfA3a, PdfA3b, PdfA3u, PdfA4, PdfA4e, PdfA4f, value__.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.PdfAConformance.html
-->

## Injected overview (Markdown)

`PdfAConformance` controls which ISO 19005 archival standard IronWord targets when saving a document as PDF/A. `None` disables archival conformance. `PdfA1b` and `PdfA2b` cover visual fidelity; the `a`-suffix variants add accessibility tagging. `PdfA3b` and `PdfA3f` allow embedded files. `PdfA4` and its `e`/`f` variants follow the latest revision. See the [IronWord docs](https://ironsoftware.com/csharp/word/docs/) for export options.

```csharp
doc.SaveAs("archive.pdf", new PdfSaveOptions { PdfAConformance = PdfAConformance.PdfA2b });
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfAConformance Enum - IronWord C# API Reference`
- v2 (human): `PdfAConformance: Set PDF/A Archival Level in C#`
- v3 (balanced): `PdfAConformance Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Choose a PDF/A archival conformance level in C# with IronWord's PdfAConformance enum: None, PdfA1b, PdfA2b, PdfA3b, PdfA4, and more.`
- v2 (human): `Set the ISO 19005 archival standard for exported PDFs in C# using IronWord's PdfAConformance enum, from PdfA1b through PdfA4f.`
- v3 (balanced): `Reference for IronWord's PdfAConformance enum in C#: select None, PdfA1b, PdfA2b, PdfA3b, PdfA4, or related PDF/A levels.`

---

## Structured data

**TechArticle abstract**

> Target a specific ISO 19005 archival conformance level when exporting PDFs with IronWord using PdfAConformance in the IronWord.Rendering namespace. None disables archival output. PdfA1b and PdfA2b enforce visual fidelity, the a-suffix variants add accessibility, PdfA3b and PdfA3f permit embedded files, and PdfA4 through PdfA4f follow the latest revision.