<!--
N-Lite/enum. Members verified: None, PdfUA1, PdfUA2, value__.
Target: IronWord.Rendering.PdfUAConformance
-->

## Injected overview (Markdown)

`PdfUAConformance` controls the ISO 14289 (PDF/UA) accessibility standard applied when exporting a Word document to PDF. `None` skips accessibility tagging entirely, `PdfUA1` targets the widely adopted PDF/UA-1 standard, and `PdfUA2` targets the newer PDF/UA-2 revision. Assign the value through your PDF export options before rendering. See the [IronWord PDF export docs](https://ironsoftware.com/csharp/word/docs/) for conformance requirements.

```csharp
pdfOptions.PdfUAConformance = PdfUAConformance.PdfUA1;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfUAConformance Enum - IronWord C# API Reference`
- v2 (human): `PdfUAConformance: Set PDF/UA Accessibility in C#`
- v3 (balanced): `PdfUAConformance Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Set PDF/UA accessibility conformance in C# with the IronWord PdfUAConformance enum: None, PdfUA1 (ISO 14289-1), or PdfUA2 (ISO 14289-2).`
- v2 (human): `Control accessible PDF output in IronWord with PdfUAConformance: choose None, PdfUA1, or PdfUA2 to meet ISO 14289 accessibility standards.`
- v3 (balanced): `Reference for the IronWord PdfUAConformance enum in C#: None, PdfUA1, and PdfUA2 for ISO 14289 PDF accessibility compliance.`

---

## Structured data

**TechArticle abstract**

> Use PdfUAConformance in IronWord.Rendering to set the ISO 14289 PDF/UA accessibility level when exporting to PDF. None disables accessibility tagging, PdfUA1 applies the PDF/UA-1 standard, and PdfUA2 applies the newer PDF/UA-2 revision.