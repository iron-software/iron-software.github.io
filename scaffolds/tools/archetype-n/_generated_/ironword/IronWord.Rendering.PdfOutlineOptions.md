<!--
N-Mid (4 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.PdfOutlineOptions.html
-->

## Injected overview (Markdown)

Configure the bookmarks panel of a PDF export with `PdfOutlineOptions`, a settings record that controls which headings appear as outline entries and how deeply they expand when the document first opens. Passing a configured instance to the PDF rendering pipeline lets readers navigate long documents without scrolling, and gives technical writers precise control over the exported navigation tree.

Three properties drive the behavior. `HeadingLevels` sets how many heading levels (H1, H2, H3, and so on) are promoted into the PDF outline; set it to `3`, for example, to include the top three tiers and ignore deeper subheadings. `ExpandedLevels` controls how many of those levels appear pre-expanded in the bookmarks panel when the PDF opens, so readers see the top-level chapters immediately without clicking to expand. `IncludeWordBookmarks` extends the outline to cover named bookmarks already present in the Word document, which is useful when a DOCX contains cross-reference targets or hyperlink anchors that should also appear as navigable entries in the exported PDF.

```csharp
using IronWord.Rendering;

var outlineOptions = new PdfOutlineOptions
{
    HeadingLevels = 3,
    ExpandedLevels = 1,
    IncludeWordBookmarks = true
};
```

Combine `PdfOutlineOptions` with the rest of the PDF export pipeline documented in the [IronWord docs](https://ironsoftware.com/csharp/word/docs/) and the [DOCX to PDF how-to](https://ironsoftware.com/csharp/word/how-to/convert-docx-to-pdf/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfOutlineOptions Class - IronWord C# API`
- v2 (human): `PdfOutlineOptions: PDF Bookmarks in C#`
- v3 (balanced): `PdfOutlineOptions Class | IronWord C# API`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control PDF outline bookmarks in C# with IronWord's PdfOutlineOptions: set HeadingLevels, ExpandedLevels, and IncludeWordBookmarks for PDF export.`
- v2 (human): `Shape the PDF bookmarks panel in C# using IronWord's PdfOutlineOptions: choose heading depth, expansion level, and whether to include Word bookmarks.`
- v3 (balanced): `Reference for IronWord's PdfOutlineOptions in C#: configure heading levels, expanded levels, and Word bookmarks for a PDF outline on export.`

---

## Structured data

**TechArticle abstract**

> Configure the PDF bookmarks panel when exporting Word documents with IronWord's PdfOutlineOptions in C#. HeadingLevels selects how many heading tiers appear in the outline, ExpandedLevels controls how many are pre-expanded on open, and IncludeWordBookmarks adds named DOCX bookmarks to the navigation tree.

**FAQPage entries**

```json
[
  {
    "question": "Where does PdfOutlineOptions live in the IronWord API?",
    "answer": "PdfOutlineOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is instantiated directly with new PdfOutlineOptions() before being passed to the PDF export pipeline."
  },
  {
    "question": "How do you limit which headings appear in the exported PDF outline?",
    "answer": "Set the HeadingLevels property on a PdfOutlineOptions instance to the number of heading tiers you want included, for example 3 to cover H1 through H3. Use ExpandedLevels to control how many of those tiers are pre-expanded when the PDF opens, and set IncludeWordBookmarks to true to also surface named bookmarks from the source DOCX."
  }
]
```