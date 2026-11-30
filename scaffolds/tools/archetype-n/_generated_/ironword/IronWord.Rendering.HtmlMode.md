<!--
N-Lite/enum. Members verified: Fixed, Flow.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.HtmlMode.html
-->

## Injected overview (Markdown)

`HtmlMode` controls the layout strategy when IronWord exports a document to HTML. `Fixed` preserves exact positioning and dimensions from the original document, making it the right choice when pixel-accurate fidelity matters. `Flow` produces a reflowable HTML structure that adapts to the container width, better suited for responsive or web-first output. Set this value when configuring HTML export options. See the [HTML export how-to](https://ironsoftware.com/csharp/word/how-to/export-html/) for a full walkthrough.

```csharp
doc.SaveAs("output.html", new HtmlSaveOptions { Mode = HtmlMode.Flow });
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `HtmlMode Enum - IronWord C# API Reference`
- v2 (human): `HtmlMode: Choose HTML Layout Style in C#`
- v3 (balanced): `HtmlMode Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control HTML export layout in C# with the IronWord HtmlMode enum: Fixed for pixel-accurate output or Flow for reflowable, responsive HTML.`
- v2 (human): `Pick Fixed for exact layout or Flow for responsive output when exporting Word documents to HTML in C# with IronWord's HtmlMode enum.`
- v3 (balanced): `Reference for the IronWord HtmlMode enum in C#: Fixed preserves exact positioning; Flow produces reflowable HTML for responsive layouts.`

---

## Structured data

**TechArticle abstract**

> Use HtmlMode in IronWord to select the HTML export layout strategy. Fixed preserves exact positioning and dimensions from the source document for pixel-accurate fidelity, while Flow produces a reflowable structure that adapts to the container width for responsive or web-first output.