<!--
N-Lite/enum. Members verified: Auto, Pdf17, Pdf20, value__.
Target: IronWord.Rendering.PdfVersion
-->

## Injected overview (Markdown)

`PdfVersion` controls the PDF specification version written to the file header when exporting a Word document with IronWord. `Auto` is the default and lets IronWord choose the most appropriate version for the content. `Pdf17` targets PDF 1.7, the widely supported ISO 32000-1 baseline, while `Pdf20` targets PDF 2.0 (ISO 32000-2), which adds improved transparency and encryption features. See the [export to PDF how-to](https://ironsoftware.com/csharp/word/how-to/export-pdf/) for full rendering options.

```csharp
docx.SaveAsPdf("output.pdf", new PdfSaveOptions { PdfVersion = PdfVersion.Pdf20 });
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfVersion Enum - IronWord C# API Reference`
- v2 (human): `PdfVersion: Set PDF Output Version in C#`
- v3 (balanced): `PdfVersion Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control the PDF version header in C# with the IronWord PdfVersion enum: Auto, Pdf17 (ISO 32000-1), or Pdf20 (ISO 32000-2) for Word-to-PDF export.`
- v2 (human): `Choose which PDF specification IronWord targets when exporting Word documents in C#: Auto, PDF 1.7, or PDF 2.0 via the PdfVersion enum.`
- v3 (balanced): `Reference for the IronWord PdfVersion enum in C#: Auto, Pdf17, and Pdf20 values for controlling PDF output version on export.`

---

## Structured data

**TechArticle abstract**

> Use PdfVersion in IronWord.Rendering to set the PDF specification version written to the file header during Word-to-PDF export. Auto lets IronWord select the version automatically, Pdf17 targets the widely supported PDF 1.7 standard, and Pdf20 targets the newer PDF 2.0 specification.