<!--
N-Lite/enum. Members verified: Final, Markup, MarkupWithBalloons, Original, value__.
Target: IronPdf.DocxRevisionView
-->

## Injected overview (Markdown)

`DocxRevisionView` controls which version of a tracked-changes Word document `DocxRenderer` renders to PDF. `Final` shows the accepted document without any markup, making it the default choice for clean output. `Original` shows the document before any revisions. `Markup` displays inline tracked changes, and `MarkupWithBalloons` adds margin balloons for comments and formatting changes. See [DOCX to PDF conversion](https://ironpdf.com/how-to/docx-to-pdf/) for renderer configuration details.

```csharp
renderer.RenderingOptions.DocxRevisionView = DocxRevisionView.MarkupWithBalloons;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocxRevisionView Enum - IronPDF C# API Reference`
- v2 (human): `DocxRevisionView: Control Tracked Changes in C#`
- v3 (balanced): `DocxRevisionView Enum | IronPDF C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control tracked-changes rendering in C# with IronPDF DocxRevisionView: Final, Original, Markup, or MarkupWithBalloons for DOCX to PDF output.`
- v2 (human): `Choose how IronPDF renders Word tracked changes to PDF in C# with DocxRevisionView: clean Final, Original, Markup, or MarkupWithBalloons.`
- v3 (balanced): `Reference for the IronPDF DocxRevisionView enum in C#: select Final, Original, Markup, or MarkupWithBalloons when converting DOCX to PDF.`

---

## Structured data

**TechArticle abstract**

> Select which revision state of a tracked-changes Word document DocxRenderer renders to PDF using DocxRevisionView in IronPDF. Final produces clean accepted output, Original shows the document before edits, Markup displays inline changes, and MarkupWithBalloons adds margin annotations for comments and formatting revisions.