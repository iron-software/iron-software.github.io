<!--
N-Lite/enum. Members verified: AsDocument, Landscape, Portrait, value__.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.PageOrientation.html
-->

## Injected overview (Markdown)

`PageOrientation` controls the physical page rotation applied through `PageSetupOptions` in an IronWord document. `Portrait` is the default upright layout and the most common choice; `Landscape` rotates the page 90 degrees for wide content such as tables or charts. `AsDocument` inherits the orientation already set on the document rather than overriding it. See the [page setup how-to](https://ironsoftware.com/csharp/word/how-to/page-setup/) for full configuration options.

```csharp
pageSetup.Orientation = PageOrientation.Landscape;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PageOrientation Enum - IronWord C# API Reference`
- v2 (human): `PageOrientation: Set Page Rotation in C# IronWord`
- v3 (balanced): `PageOrientation Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control page rotation in C# with the IronWord PageOrientation enum: Portrait, Landscape, or AsDocument, set via PageSetupOptions.`
- v2 (human): `Set Word document page orientation in C# using IronWord's PageOrientation enum: choose Portrait, Landscape, or inherit with AsDocument.`
- v3 (balanced): `Reference for the IronWord PageOrientation enum in C#: Portrait, Landscape, and AsDocument values applied through PageSetupOptions.`

---

## Structured data

**TechArticle abstract**

> Use PageOrientation in IronWord to set the page rotation on a document section via PageSetupOptions. Portrait is the default upright layout, Landscape rotates the page for wide content, and AsDocument inherits the orientation already defined on the document.