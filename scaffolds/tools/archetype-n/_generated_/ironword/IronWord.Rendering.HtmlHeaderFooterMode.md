<!--
N-Lite/enum. Members verified: None, Once, PerSection, value__.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.HtmlHeaderFooterMode.html
-->

## Injected overview (Markdown)

`HtmlHeaderFooterMode` controls how headers and footers are emitted when a Word document renders to flow HTML. `None` suppresses them entirely, `Once` writes them a single time for the whole document, and `PerSection` repeats them at each document section boundary, preserving per-section header and footer definitions. Set this value on the HTML rendering options before export. See the [HTML export how-to](https://ironsoftware.com/csharp/word/how-to/export-html/) for full context.

```csharp
renderOptions.HtmlHeaderFooterMode = HtmlHeaderFooterMode.PerSection;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `HtmlHeaderFooterMode Enum - IronWord C# API`
- v2 (human): `HtmlHeaderFooterMode: Control Headers in C#`
- v3 (balanced): `HtmlHeaderFooterMode Enum | IronWord C# API`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control header and footer output in HTML export with IronWord's HtmlHeaderFooterMode enum in C#: None, Once, or PerSection rendering modes.`
- v2 (human): `Choose how IronWord emits headers and footers in HTML with HtmlHeaderFooterMode: suppress them, write once, or repeat per document section.`
- v3 (balanced): `Reference for IronWord's HtmlHeaderFooterMode enum in C#: None, Once, and PerSection modes for HTML header and footer rendering.`

---

## Structured data

**TechArticle abstract**

> Use HtmlHeaderFooterMode in IronWord.Rendering to control how headers and footers appear when exporting a Word document to flow HTML. None suppresses them, Once emits them a single time for the whole document, and PerSection repeats them at each section boundary to preserve per-section definitions.