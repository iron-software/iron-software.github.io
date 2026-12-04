<!--
N-Lite/enum. Members verified: Links, LinksWithPageNumbers, value__.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.HtmlTocMode.html
-->

## Injected overview (Markdown)

`HtmlTocMode` controls how table-of-contents entries are written when exporting a Word document to HTML. `Links` emits each entry as a clickable anchor, making it the standard choice for web output. `LinksWithPageNumbers` adds the original page number alongside each anchor, useful when the exported HTML must reflect the printed layout. Set this value on the relevant HTML export options before calling the export method.

```csharp
var options = new HtmlSaveOptions { TocMode = HtmlTocMode.LinksWithPageNumbers };
```

See the [HTML export how-to](https://ironsoftware.com/csharp/word/how-to/export-html/) for a full walkthrough.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `HtmlTocMode Enum - IronWord C# API Reference`
- v2 (human): `HtmlTocMode: Control TOC Export to HTML in C#`
- v3 (balanced): `HtmlTocMode Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure table-of-contents export in C# with IronWord's HtmlTocMode enum: Links for anchors or LinksWithPageNumbers to include page numbers.`
- v2 (human): `Use IronWord's HtmlTocMode in C# to choose how TOC entries appear in HTML: as plain links or links with original page numbers.`
- v3 (balanced): `Reference for IronWord.Rendering.HtmlTocMode in C#: Links and LinksWithPageNumbers values for HTML table-of-contents export.`

---

## Structured data

**TechArticle abstract**

> Use HtmlTocMode in IronWord.Rendering to control how table-of-contents entries are exported to HTML. Links emits each entry as a clickable anchor and is the standard choice. LinksWithPageNumbers adds the original page number alongside each anchor for output that must reflect the printed layout.