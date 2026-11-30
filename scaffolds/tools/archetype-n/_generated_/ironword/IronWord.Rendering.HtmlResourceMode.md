<!--
N-Lite/enum. Members verified: Callback, Embed, ExternalFiles, value__.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.HtmlResourceMode.html
-->

## Injected overview (Markdown)

`HtmlResourceMode` controls how images and other resources are stored when exporting a Word document to HTML. `Embed` encodes resources as Base64 data URIs directly in the HTML output, keeping everything self-contained in a single file. `ExternalFiles` writes resources as separate files alongside the HTML. `Callback` routes resource handling through a custom delegate, giving full control over storage and naming. See the [HTML export guide](https://ironsoftware.com/csharp/word/how-to/export-html/) for usage details.

```csharp
var options = new HtmlSaveOptions { ResourceMode = HtmlResourceMode.Embed };
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `HtmlResourceMode Enum - IronWord C# API Reference`
- v2 (human): `HtmlResourceMode: Control HTML Resource Storage in C#`
- v3 (balanced): `HtmlResourceMode Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure HTML resource storage in C# with IronWord's HtmlResourceMode enum: Embed, ExternalFiles, or Callback for custom handling.`
- v2 (human): `Choose how IronWord stores images in HTML export with HtmlResourceMode: embed as Base64, write external files, or use a custom callback.`
- v3 (balanced): `Reference for IronWord's HtmlResourceMode enum in C#: Embed, ExternalFiles, and Callback modes for HTML export resource handling.`

---

## Structured data

**TechArticle abstract**

> Use HtmlResourceMode in IronWord.Rendering to control how images and other resources are stored during HTML export. Embed encodes resources as Base64 data URIs in the HTML file, ExternalFiles writes them as separate files, and Callback routes resource handling through a custom delegate for full programmatic control.