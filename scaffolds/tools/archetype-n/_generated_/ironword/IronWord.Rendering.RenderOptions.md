<!--
N-Full (class, 9 members). Frame B (identity-by-role). IronWord.
RenderOptions members verified from PAGE FACTS 2026-06-22.
Target: IronWord.Rendering.RenderOptions
-->

## Injected overview (Markdown)

The shared configuration record for every IronWord output format, `RenderOptions` collects the settings that govern how a Word document is converted to PDF, image, or any other rendered target. Subclasses for each specific format extend it with format-only knobs, but the nine members declared here apply universally, so learning them once covers all rendering paths.

Because the constructor is `protected`, you never instantiate `RenderOptions` directly. Instead, you create a concrete options object for the format you need (such as a PDF or image options class), configure the properties below, and pass that object to the relevant render method on your document. The base properties are accessible through the concrete type without casting.

The nine members fall into four functional groups:

**Page and numbering control:** `FirstPageNumber` sets the integer from which page numbering starts, useful when a rendered document is one chapter inside a larger publication. `NumPagesIncludesPrecedingPages` controls whether the total-page-count field counts pages that precede the current section, matching the behavior expected by legal and academic templates.

**Content, fonts, and layout:** `Content` exposes a `ContentOptions` object that governs which document content is included in the output. `Fonts` provides a `FontOptions` object for font substitution and embedding rules. `PageSetup` returns a `PageSetupOptions` object for paper size, orientation, and margin overrides that take effect at render time without mutating the source document.

**Limits:** `Limits` returns a `LimitOptions` object that caps resource use, such as the maximum number of pages rendered, protecting long-running batch jobs from runaway documents.

**Progress and diagnostics:** `Progress` accepts any `IProgress<RenderProgress>` implementation, enabling real-time progress reporting on the UI thread or a logging sink. `WarningCallback` accepts an `Action<RenderWarning>` delegate that fires whenever the renderer encounters a recoverable issue, such as a missing font or an unsupported field code, so the caller can log or surface those conditions without aborting the render.

```csharp
using IronWord;
using IronWord.Rendering;

var doc = WordDocument.FromFile("report.docx");

// Concrete options type inherits RenderOptions members
var pdfOptions = new PdfRenderOptions
{
    FirstPageNumber      = 5,
    NumPagesIncludesPrecedingPages = true,
    Progress             = new Progress<RenderProgress>(p => Console.WriteLine(p.PageNumber)),
    WarningCallback      = w => Console.WriteLine($"Warning: {w.Message}")
};

pdfOptions.Fonts.EmbedAllFonts = true;
pdfOptions.Limits.MaxPages     = 200;

doc.SaveAsPdf("output.pdf", pdfOptions);
```

For a broader introduction to rendering, see the [IronWord documentation hub](https://ironsoftware.com/csharp/word/docs/), the [getting started guide](https://ironsoftware.com/csharp/word/get-started/), the [export to PDF how-to](https://ironsoftware.com/csharp/word/how-to/export-pdf/), and the [font handling how-to](https://ironsoftware.com/csharp/word/how-to/font-options/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `RenderOptions Class - IronWord C# API Reference`
- v2 (human): `RenderOptions: Word Render Settings in C#`
- v3 (balanced): `RenderOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure IronWord rendering in C# with RenderOptions. Set page numbers, fonts, limits, progress, and warnings for every output format in IronWord.dll.`
- v2 (human): `IronWord RenderOptions is the shared base for all render settings in C#: control fonts, page numbering, limits, progress, and warning callbacks.`
- v3 (balanced): `Reference for IronWord RenderOptions in C#: shared render configuration covering fonts, page setup, limits, progress reporting, and warning callbacks.`

---

## Structured data

**TechArticle abstract**

> Configuring how a Word document is converted to any output format in IronWord starts with RenderOptions, the shared base record in the IronWord.Rendering namespace. Its nine members cover page numbering via FirstPageNumber and NumPagesIncludesPrecedingPages, content and layout via Content, Fonts, and PageSetup, resource capping via Limits, and runtime feedback via Progress and WarningCallback. The constructor is protected, so concrete format-specific subclasses are instantiated instead, inheriting all base properties.

**FAQPage entries**

```json
[
  {
    "question": "Where does RenderOptions live in the IronWord API?",
    "answer": "RenderOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from System.Object. Its constructor is protected, so you work with a concrete format-specific subclass that inherits all nine base properties."
  },
  {
    "question": "How do you report rendering progress with RenderOptions?",
    "answer": "Assign any IProgress<RenderProgress> implementation to the Progress property on your concrete options object before passing it to the render method. The runtime calls Report on that implementation for each page processed, keeping progress notifications on the correct thread."
  },
  {
    "question": "How do you handle font and layout settings through RenderOptions?",
    "answer": "Access the Fonts property to get a FontOptions object for embedding and substitution rules, and the PageSetup property to get a PageSetupOptions object for paper size, orientation, and margins. Both are read-only properties that return mutable sub-option objects, so configure them in place before rendering."
  },
  {
    "question": "How do you cap the number of pages rendered with RenderOptions?",
    "answer": "Read the Limits property to obtain a LimitOptions object, then set its MaxPages (or equivalent) member to the ceiling you need. This protects batch jobs from unexpectedly large documents without aborting the render entirely."
  }
]
```