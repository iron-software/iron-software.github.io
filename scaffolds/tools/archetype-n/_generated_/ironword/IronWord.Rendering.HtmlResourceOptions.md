<!--
N-Mid (6 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.HtmlResourceOptions.html
-->

## Injected overview (Markdown)

Configure how IronWord handles images and fonts when exporting a Word document to HTML by setting properties on `HtmlResourceOptions` before passing it to the export call. This configuration object controls whether resources are embedded inline, written to a folder, or resolved through a custom callback, giving precise control over the shape of the generated HTML output.

`Mode` is the central property: it accepts an `HtmlResourceMode` value that determines the overall strategy, such as embedding resources as Base64 data URIs or saving them as external files. When external files are chosen, `Folder` sets the directory path where those files are written, and `UrlPrefix` prepends a string to every resource URL in the markup, which is useful when assets are served from a CDN or a path that differs from the output directory. `EmbedFonts` independently controls whether font files follow the same embedding strategy as images or are always inlined, letting you keep fonts self-contained even when images are external. For advanced scenarios, `Callback` accepts a `Func<HtmlResource, string>` delegate that receives each resource as it is processed and returns the final URL or data string, enabling custom upload logic or content-addressable naming.

```csharp
using IronWord;
using IronWord.Rendering;

var options = new HtmlResourceOptions
{
    Mode       = HtmlResourceMode.ExternalFiles,
    Folder     = "output/assets",
    UrlPrefix  = "https://cdn.example.com/assets/",
    EmbedFonts = true
};
WordDocument doc = WordDocument.FromFile("report.docx");
doc.SaveAs("report.html", options);
```

See the [HTML export how-to](https://ironsoftware.com/csharp/word/how-to/export-word-to-html/) for end-to-end guidance, and the [getting started page](https://ironsoftware.com/csharp/word/get-started/) for installation steps.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `HtmlResourceOptions Class - IronWord C# API`
- v2 (human): `HtmlResourceOptions: Control HTML Export Assets in C#`
- v3 (balanced): `HtmlResourceOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure image and font resources for HTML export in C# with IronWord HtmlResourceOptions: set Mode, Folder, UrlPrefix, EmbedFonts, and Callback.`
- v2 (human): `Control how IronWord exports images and fonts to HTML in C#: embed as Base64, write to a folder, set a URL prefix, or supply a custom resource callback.`
- v3 (balanced): `Reference for IronWord HtmlResourceOptions in C#: configure HTML export resources with Mode, Folder, UrlPrefix, EmbedFonts, and a custom Callback.`

---

## Structured data

**TechArticle abstract**

> Configure image and font handling during Word-to-HTML export in C# by setting properties on HtmlResourceOptions. Mode selects the resource strategy via HtmlResourceMode, Folder and UrlPrefix control external file output, EmbedFonts keeps fonts inline independently of other resources, and Callback supplies a Func<HtmlResource, string> delegate for custom per-resource URL resolution.

**FAQPage entries**

```json
[
  {
    "question": "Where does HtmlResourceOptions live in the IronWord API?",
    "answer": "HtmlResourceOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is passed to the HTML export method on WordDocument to control how images and fonts are resolved."
  },
  {
    "question": "How do you serve exported HTML assets from a CDN using HtmlResourceOptions?",
    "answer": "Set Mode to an external-file HtmlResourceMode value, set Folder to the local output directory, and set UrlPrefix to the CDN base URL. IronWord will write asset files to the folder and prefix every resource reference in the HTML with the given URL string."
  }
]
```