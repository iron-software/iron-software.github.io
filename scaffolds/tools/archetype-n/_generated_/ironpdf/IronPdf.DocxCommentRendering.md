<!--
N-Lite/enum. Members verified: Annotations, Balloons, EndNotes, None, value__.
Target: IronPdf.DocxCommentRendering
-->

## Injected overview (Markdown)

`DocxCommentRendering` controls how Word comments appear when `DocxRenderer` converts a `.docx` file to PDF. `Balloons` renders comments as margin callouts matching the Word on-screen view, `Annotations` embeds them as PDF annotation objects, `EndNotes` collects them at the end of the document, and `None` suppresses comments entirely. Set this value on the renderer options before conversion. See the [DOCX to PDF how-to](https://ironpdf.com/how-to/docx-to-pdf/) for full configuration details.

```csharp
var options = new DocxRenderOptions { CommentRendering = DocxCommentRendering.Balloons };
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocxCommentRendering Enum - IronPDF C# API`
- v2 (human): `DocxCommentRendering: Control Word Comments in C#`
- v3 (balanced): `DocxCommentRendering Enum | IronPDF C# Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure Word comment output in C# with the IronPDF DocxCommentRendering enum: Balloons, Annotations, EndNotes, or None for DOCX to PDF conversion.`
- v2 (human): `Choose how Word comments appear in your PDF with IronPDF's DocxCommentRendering enum: margin balloons, PDF annotations, end notes, or hidden.`
- v3 (balanced): `Reference for IronPDF DocxCommentRendering in C#: set Balloons, Annotations, EndNotes, or None when converting DOCX files to PDF.`

---

## Structured data

**TechArticle abstract**

> DocxCommentRendering controls how Word comments are rendered during DOCX to PDF conversion in IronPDF. Balloons places comments as margin callouts, Annotations embeds them as PDF annotation objects, EndNotes collects them at the document end, and None suppresses all comments.