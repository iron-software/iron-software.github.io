<!--
N-Full (class, 16 members). Frame B (identity-by-role). IronWord.
HtmlExportOptions, base RenderOptions, namespace IronWord.Rendering, assembly IronWord.dll.
Members verified from PAGE FACTS 2026-06-22.
Target: IronWord.Rendering.HtmlExportOptions
-->

## Injected overview (Markdown)

Fine-grained control over every aspect of a DOCX-to-HTML conversion is the job of `HtmlExportOptions`. Construct one with `new HtmlExportOptions()`, configure its properties, and pass it to the export call to produce HTML that matches the structure, styling, and resource-handling requirements of the target environment. The object extends `RenderOptions` and lives in the `IronWord.Rendering` namespace inside `IronWord.dll`.

The sixteen properties divide naturally into four functional areas:

**Document structure and identity:** `DocumentType` selects the HTML variant (full document, fragment, and so on). `Title` sets the `<title>` element. `Language` writes the `lang` attribute on the root element. `Toc` controls whether a table of contents is injected via `HtmlTocMode`. `Pages` accepts a `PageRange` to export only a subset of the document.

**Presentation and formatting:** `Css` exposes an `HtmlCssOptions` handle for controlling how stylesheets are embedded or linked. `PrettyPrint` enables human-readable indented output. `Mode` selects the overall rendering strategy through `HtmlMode`. `HeadersFooters` determines how page headers and footers are handled via `HtmlHeaderFooterMode`.

**Math and interactivity:** `MathML` toggles MathML output for equations. `MathOutput` refines the math rendering strategy through `HtmlMathOutput`. `InteractiveForms` preserves form fields as interactive HTML input elements rather than flattening them.

**Resources and links:** `Resources` returns an `HtmlResourceOptions` handle that governs how images and other embedded assets are written out. `AllowedUrlSchemes` is a `List<string>` that whitelists the URL schemes permitted in the output. `LinkTarget` sets the `target` attribute applied to hyperlinks.

Because `HtmlExportOptions` inherits from `RenderOptions`, any base-class settings you configure are respected alongside the HTML-specific ones, so the two layers compose cleanly.

```csharp
using IronWord;
using IronWord.Rendering;

using var doc = new WordDocument("report.docx");

var options = new HtmlExportOptions
{
    DocumentType   = HtmlDocumentType.Html5,
    Title          = "Quarterly Report",
    Language       = "en",
    PrettyPrint    = true,
    InteractiveForms = false,
    HeadersFooters = HtmlHeaderFooterMode.Default,
    MathML         = true,
    LinkTarget     = "_blank"
};
options.AllowedUrlSchemes.Add("https");

doc.ExportToHtml("report.html", options);
```

The [get started guide](https://ironsoftware.com/csharp/word/get-started/) covers installation and licensing. The [export Word to HTML how-to](https://ironsoftware.com/csharp/word/how-to/export-word-to-html/) walks through a full conversion workflow. The [HTML export options example](https://ironsoftware.com/csharp/word/examples/html-export-options/) demonstrates resource embedding and CSS control. The [IronWord docs index](https://ironsoftware.com/csharp/word/docs/) lists all rendering topics.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `HtmlExportOptions Class - IronWord C# API Reference`
- v2 (human): `HtmlExportOptions: DOCX to HTML in C#`
- v3 (balanced): `HtmlExportOptions Class | IronWord C# API`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure DOCX-to-HTML export in C# with IronWord HtmlExportOptions. Control CSS, resources, math, forms, page range, and link targets in one object.`
- v2 (human): `Control every detail of Word-to-HTML conversion in C# with IronWord HtmlExportOptions: CSS, math, forms, resources, page range, and more.`
- v3 (balanced): `Reference for IronWord HtmlExportOptions in C#: set DocumentType, Css, Resources, MathML, InteractiveForms, and PageRange for DOCX-to-HTML export.`

---

## Structured data

**TechArticle abstract**

> Fine-grained control over DOCX-to-HTML conversion in C# is handled by the IronWord HtmlExportOptions record. Construct one with new HtmlExportOptions(), set properties such as DocumentType, Title, Language, PrettyPrint, InteractiveForms, MathML, HeadersFooters, and LinkTarget, whitelist schemes via AllowedUrlSchemes, and pass the object to the export call. The Css and Resources properties return dedicated option handles for stylesheet and asset control. HtmlExportOptions extends RenderOptions and lives in the IronWord.Rendering namespace in IronWord.dll.

**FAQPage entries**

```json
[
  {
    "question": "Where does HtmlExportOptions live in the IronWord API?",
    "answer": "HtmlExportOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It extends the RenderOptions base class. Construct it with new HtmlExportOptions() and pass it to the HTML export method on your WordDocument."
  },
  {
    "question": "How do you export only certain pages to HTML with IronWord?",
    "answer": "Set the Pages property on HtmlExportOptions to a PageRange value that specifies the desired page subset. The export call will then render only those pages into the HTML output."
  },
  {
    "question": "How do you control CSS and resource embedding during DOCX-to-HTML export?",
    "answer": "HtmlExportOptions exposes a Css property of type HtmlCssOptions and a Resources property of type HtmlResourceOptions. Configure those handles to choose between embedded and linked stylesheets and to control how images and other assets are written out."
  },
  {
    "question": "How do you restrict which URL schemes appear in the exported HTML?",
    "answer": "Add permitted scheme strings such as 'https' to the AllowedUrlSchemes list on HtmlExportOptions before calling the export method. Any URL in the source document whose scheme is not in the list will be excluded from the output."
  }
]
```