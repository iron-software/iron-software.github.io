<!--
N-Lite/enum. Members verified: Fragment, Html5, value__.
Target: IronWord.Rendering.HtmlDocumentType
-->

## Injected overview (Markdown)

`HtmlDocumentType` controls the kind of HTML output IronWord produces when exporting a Word document to HTML. `Html5` emits a complete, standards-compliant HTML5 page with a full `<html>` structure, making it suitable for standalone files and web delivery. `Fragment` emits only the inner markup without a wrapping document shell, ideal for embedding content into an existing page. Pass the value when configuring HTML export options. See the [IronWord docs](https://ironsoftware.com/csharp/word/docs/) for export guidance.

```csharp
docxConfig.HtmlDocumentType = HtmlDocumentType.Html5;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `HtmlDocumentType Enum - IronWord C# API Reference`
- v2 (human): `HtmlDocumentType: Choose HTML Output Type in C#`
- v3 (balanced): `HtmlDocumentType Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control HTML export output with the IronWord HtmlDocumentType enum in C#: Html5 for a full page or Fragment for embeddable inner markup.`
- v2 (human): `Pick between a full Html5 document or an embeddable Fragment when exporting Word files to HTML in C# with IronWord's HtmlDocumentType enum.`
- v3 (balanced): `Reference for IronWord's HtmlDocumentType enum in C#: Html5 produces a complete HTML5 page; Fragment produces embeddable inner markup.`

---

## Structured data

**TechArticle abstract**

> Use HtmlDocumentType in IronWord.Rendering to select the kind of HTML produced during Word-to-HTML export. Html5 emits a complete, standards-compliant HTML5 document, while Fragment emits only the inner markup for embedding into an existing page.