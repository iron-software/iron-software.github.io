<!--
N-Mid (4 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.DocumentLayout.html
-->

## Injected overview (Markdown)

Inspect the fully laid-out pages of a Word document before committing to PDF export using `DocumentLayout`, a read-only snapshot that IronWord produces during its rendering pass. The object captures page geometry, paragraph placement, and any rendering warnings in a single, coherent record so downstream code can make decisions based on actual layout rather than raw document structure.

`PageCount` gives the total number of pages without iterating the full collection. `Pages` exposes an `IReadOnlyList<LayoutPage>` where each `LayoutPage` describes the dimensions and content regions of one rendered page. `Warnings` surfaces an `IReadOnlyList<RenderWarning>` that lists any conditions IronWord encountered during layout, such as unsupported formatting or font substitutions, letting you log or surface issues before the PDF is written. `GetPageIndexOfParagraph` accepts a zero-based `bodyParagraphIndex` and returns the page index on which that paragraph lands, which is useful for building a table of contents, inserting page-number annotations, or splitting a document at a logical boundary.

Because `DocumentLayout` is read-only, it represents a point-in-time view of the document. Modifying the underlying `WordDocument` after obtaining a layout does not update the snapshot; call the layout method again to refresh it.

```csharp
using IronWord;
using IronWord.Rendering;

WordDocument doc = WordDocument.Load("report.docx");
DocumentLayout layout = doc.GetDocumentLayout();

Console.WriteLine($"Pages: {layout.PageCount}");
foreach (RenderWarning w in layout.Warnings)
    Console.WriteLine($"Warning: {w}");

int page = layout.GetPageIndexOfParagraph(5);
Console.WriteLine($"Paragraph 5 is on page {page}.");
```

The [IronWord PDF export how-to](https://ironsoftware.com/csharp/word/how-to/export-to-pdf/) explains how layout integrates with the PDF pipeline, and the [getting started guide](https://ironsoftware.com/csharp/word/get-started/) covers loading and saving documents.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocumentLayout Class - IronWord C# API Reference`
- v2 (human): `DocumentLayout: Inspect Word Page Layout in C#`
- v3 (balanced): `DocumentLayout Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Inspect laid-out Word document pages in C# with IronWord's DocumentLayout: PageCount, Pages, Warnings, and GetPageIndexOfParagraph before PDF export.`
- v2 (human): `Use IronWord's DocumentLayout in C# to read page count, layout pages, render warnings, and locate paragraphs by page before exporting to PDF.`
- v3 (balanced): `Reference for IronWord's DocumentLayout class in C#: read PageCount, Pages, Warnings, and find which page a paragraph lands on before PDF export.`

---

## Structured data

**TechArticle abstract**

> Inspect the fully rendered pages of a Word document in C# with IronWord's DocumentLayout record. PageCount reports the total pages, Pages provides a read-only list of LayoutPage objects, Warnings lists any RenderWarning conditions encountered during layout, and GetPageIndexOfParagraph returns the page on which a given body paragraph is placed.

**FAQPage entries**

```json
[
  {
    "question": "Where does DocumentLayout live in the IronWord API?",
    "answer": "DocumentLayout is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is returned by IronWord's document layout method as a read-only snapshot of the rendered page structure."
  },
  {
    "question": "How do you find which page a paragraph appears on using DocumentLayout?",
    "answer": "Call GetPageIndexOfParagraph with the zero-based index of the paragraph in the document body. It returns the page index where that paragraph is placed in the rendered layout, which you can use for table-of-contents generation or document splitting."
  }
]
```