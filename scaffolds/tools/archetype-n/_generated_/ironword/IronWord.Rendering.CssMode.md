<!--
N-Lite/enum. Members verified: Embedded, External, Inline, value__.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.CssMode.html
-->

## Injected overview (Markdown)

`CssMode` controls where IronWord places CSS when rendering a Word document to HTML, set during export configuration. `Embedded` writes a `<style>` block into the document head, the most portable choice for self-contained files. `External` links to a separate stylesheet, and `Inline` attaches styles directly to each element for environments that strip `<style>` tags. See the [HTML export guide](https://ironsoftware.com/csharp/word/how-to/export-html/) for full rendering options.

```csharp
docx.RenderingOptions.CssMode = CssMode.Embedded;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `CssMode Enum - IronWord C# API Reference`
- v2 (human): `CssMode: Control CSS Placement in C# HTML Export`
- v3 (balanced): `CssMode Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Choose where IronWord places CSS during HTML export with the C# CssMode enum: Embedded, External, or Inline, in IronWord.Rendering.`
- v2 (human): `Use the IronWord CssMode enum in C# to put CSS in a style block, an external file, or inline on each element when exporting to HTML.`
- v3 (balanced): `Reference for the IronWord CssMode enum in C#: Embedded, External, and Inline options for CSS placement in HTML rendering.`

---

## Structured data

**TechArticle abstract**

> Use CssMode in IronWord.Rendering to control where CSS is placed when exporting a Word document to HTML. Embedded writes a style block into the document head for self-contained output, External links a separate stylesheet, and Inline attaches styles directly to each HTML element.