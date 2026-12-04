<!--
N-Full (class, 8 members). Frame B (identity-by-role). IronWord.
LayoutPage members verified from PAGE FACTS 2026-06-22.
Target: IronWord.Rendering.LayoutPage
-->

## Injected overview (Markdown)

After IronWord renders a document, each physical page is represented as a `LayoutPage` record that exposes its dimensions, position in the document, and every line of laid-out text. Inspecting these objects lets you measure page geometry, extract text page-by-page, detect blank pages, and map content to its location in the section structure, all without round-tripping through the raw XML of the underlying DOCX format.

`LayoutPage` lives in the rendering pipeline. When IronWord lays out a `WordDocument`, it produces a collection of `LayoutPage` instances, one per physical page. Each object is read-only: its eight properties reflect the result of layout and cannot be written back. The key properties fall into three functional groups.

**Geometry:** `Width` and `Height` give the page dimensions as `double` values, typically in points, matching the page size defined in the document's section properties.

**Position and identity:** `Index` is the zero-based position of the page in the full page sequence, while `PageNumber` is the one-based number as it would appear in a printed footer. `SectionIndex` identifies which document section the page belongs to, which matters when a document uses multiple sections with different headers, footers, or column layouts.

**Content:** `Text` returns the full plain text of the page as a single `string`. `Lines` gives an `IReadOnlyList<LayoutLine>` of every laid-out line, letting you iterate individual lines and inspect their content or position. `IsBlank` is `true` when the page carries no visible content, which is useful for filtering cover pages, intentional blank pages, or padding pages at section breaks.

```csharp
using IronWord;
using IronWord.Rendering;

using var doc = new WordDocument("report.docx");
IReadOnlyList<LayoutPage> pages = doc.ToLayoutPages();

foreach (LayoutPage page in pages)
{
    if (page.IsBlank) continue;

    Console.WriteLine($"Page {page.PageNumber} (section {page.SectionIndex}): "
                    + $"{page.Width:F1} x {page.Height:F1} pt, "
                    + $"{page.Lines.Count} lines");
    Console.WriteLine(page.Text);
}
```

The [IronWord documentation hub](https://ironsoftware.com/csharp/word/docs/) covers the full rendering pipeline. For extracting text from Word documents see the [extract text how-to](https://ironsoftware.com/csharp/word/how-to/extract-text-from-word/). Page layout and section handling are discussed in the [page layout examples](https://ironsoftware.com/csharp/word/examples/page-layout/). Getting started with the library is covered at the [IronWord get-started guide](https://ironsoftware.com/csharp/word/get-started/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `LayoutPage Class - IronWord C# API Reference`
- v2 (human): `LayoutPage: Inspect Rendered Pages in C#`
- v3 (balanced): `LayoutPage Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Use the IronWord LayoutPage class in C# to read page dimensions, page number, section index, plain text, and laid-out lines from a rendered Word document.`
- v2 (human): `Inspect rendered Word pages in C# with IronWord LayoutPage: access width, height, page number, section, text, lines, and blank-page detection.`
- v3 (balanced): `Reference for IronWord LayoutPage in C#: read Width, Height, PageNumber, SectionIndex, Text, Lines, and IsBlank from each rendered document page.`

---

## Structured data

**TechArticle abstract**

> After IronWord renders a Word document, each physical page is captured as a LayoutPage object in the IronWord.Rendering namespace. Its eight read-only properties cover page geometry (Width, Height), position in the document (Index, PageNumber, SectionIndex), and content (Text, Lines, IsBlank). Iterating the collection returned by the rendering pipeline lets you extract text per page, detect blank pages, and map content to document sections.

**FAQPage entries**

```json
[
  {
    "question": "Where does LayoutPage live in the IronWord API?",
    "answer": "LayoutPage is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is produced by the IronWord rendering pipeline, which returns a collection of LayoutPage instances when a WordDocument is laid out."
  },
  {
    "question": "How do you get the text from a specific page of a Word document in C#?",
    "answer": "Render the WordDocument to obtain a collection of LayoutPage objects, then read the Text property on the page you need. For line-by-line access, iterate the Lines property, which is an IReadOnlyList<LayoutLine>."
  },
  {
    "question": "How do you detect blank pages in an IronWord document?",
    "answer": "Check the IsBlank property on each LayoutPage. It returns true when the page contains no visible content, making it straightforward to skip cover pages, intentional blank pages, or section-break padding pages during text extraction or analysis."
  },
  {
    "question": "What is the difference between Index and PageNumber on LayoutPage?",
    "answer": "Index is the zero-based position of the page in the full rendered page sequence. PageNumber is the one-based number as it would appear in a printed document footer. Use Index for list access and PageNumber when displaying or logging human-readable page references."
  }
]
```