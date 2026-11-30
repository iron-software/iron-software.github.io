<!--
N-Lite/enum. Members verified: Annotations, Balloons, EndNotes, None, value__.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.CommentRendering.html
-->

## Injected overview (Markdown)

`CommentRendering` controls how document comments appear when a Word file is rendered, set as part of IronWord's rendering configuration. `Balloons` is the typical choice for print-style output, displaying comments in margin callouts. `Annotations` keeps comments inline with the text, `EndNotes` collects them at the end of the document, and `None` suppresses comment display entirely. See the [IronWord rendering guide](https://ironsoftware.com/csharp/word/docs/) for full rendering options.

```csharp
renderOptions.CommentRendering = CommentRendering.Balloons;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `CommentRendering Enum - IronWord C# API Reference`
- v2 (human): `CommentRendering: Control Comment Display in C#`
- v3 (balanced): `CommentRendering Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control how comments render in C# with the IronWord CommentRendering enum: Balloons, Annotations, EndNotes, or None, in IronWord.Rendering.`
- v2 (human): `Choose how Word document comments appear in C# using IronWord's CommentRendering enum: margin balloons, inline annotations, endnotes, or hidden.`
- v3 (balanced): `Reference for the IronWord CommentRendering enum in C#: Balloons, Annotations, EndNotes, and None for flexible comment display control.`

---

## Structured data

**TechArticle abstract**

> Use CommentRendering in IronWord.Rendering to control how comments appear during Word document rendering. Balloons displays comments in margin callouts, Annotations keeps them inline, EndNotes collects them at the document end, and None suppresses all comment output.