<!--
N-Mid (5 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.HtmlCssOptions.html
-->

## Injected overview (Markdown)

Fine-grained control over CSS output when exporting a Word document to HTML starts with `HtmlCssOptions`. Pass a configured instance to the HTML export pipeline to decide how stylesheets are delivered, named, and filtered, without touching the document content itself.

Four properties cover the common export scenarios. `Mode` accepts a `CssMode` value that switches between inline styles, an embedded `<style>` block, and a linked external stylesheet, so the same document can target a self-contained email template or a full web page with a shared stylesheet. `ExternalPath` sets the file path or URL written into the `<link>` element when `Mode` points to an external file. `ClassPrefix` prepends a custom string to every generated CSS class name, which prevents collisions when multiple exported documents share a page. `PrintCss` toggles whether print-media rules are included in the output, useful for documents intended for browser printing.

```csharp
using IronWord.Rendering;

var cssOptions = new HtmlCssOptions
{
    Mode        = CssMode.External,
    ExternalPath = "styles/document.css",
    ClassPrefix  = "doc-",
    PrintCss     = true
};
```

The [HTML export how-to](https://ironsoftware.com/csharp/word/how-to/export-word-to-html/) walks through a full export scenario, and the [getting started guide](https://ironsoftware.com/csharp/word/get-started/) covers installation and licensing.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `HtmlCssOptions Class - IronWord C# API Reference`
- v2 (human): `HtmlCssOptions: Control CSS in Word-to-HTML Export`
- v3 (balanced): `HtmlCssOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure CSS output for Word-to-HTML export in C# with IronWord HtmlCssOptions: set CssMode, ExternalPath, ClassPrefix, and PrintCss.`
- v2 (human): `Control how CSS is generated when exporting Word docs to HTML in C#: choose inline, embedded, or external mode and prefix class names.`
- v3 (balanced): `Reference for IronWord HtmlCssOptions in C#: configure CssMode, ExternalPath, ClassPrefix, and PrintCss for Word-to-HTML export.`

---

## Structured data

**TechArticle abstract**

> Configuring CSS delivery for Word-to-HTML export in C# is handled through HtmlCssOptions in IronWord. Mode selects inline, embedded, or external stylesheet output via CssMode; ExternalPath sets the linked file location; ClassPrefix namespaces generated class names; and PrintCss controls whether print-media rules are emitted.

**FAQPage entries**

```json
[
  {
    "question": "Where does HtmlCssOptions live in the IronWord API?",
    "answer": "HtmlCssOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is passed to the HTML export pipeline to control stylesheet delivery, class naming, and print rules."
  },
  {
    "question": "How do you link an external stylesheet when exporting a Word document to HTML in C#?",
    "answer": "Set Mode to the appropriate CssMode value for external output, then assign ExternalPath to the file path or URL you want written into the generated link element. Use ClassPrefix to avoid CSS class name collisions if multiple documents share the same page."
  }
]
```