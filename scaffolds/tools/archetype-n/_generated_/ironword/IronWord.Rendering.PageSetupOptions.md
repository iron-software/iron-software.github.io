<!--
N-Full (class, 20 members). Frame: task-gerund lead / feature-fronted abstract. IronWord.
PageSetupOptions members verified from PAGE FACTS 2026-06-22.
Target: IronWord.Rendering.PageSetupOptions
-->

## Injected overview (Markdown)

Overriding the page dimensions, margins, and orientation of every section in a Word document is the job of `PageSetupOptions`. Pass a configured instance to IronWord's rendering pipeline and the document re-lays itself out on the new page: text reflows naturally, custom column widths scale with the new text width, and content is never shrunk or stretched to fit. Only the properties you set take effect; anything left at its default null keeps the document's own stored value, so a single-property change (say, switching orientation) leaves all other settings untouched.

`PageSetupOptions` is constructed with `new PageSetupOptions()` and then configured through a fluent chain of builder methods or by setting individual properties directly.

**Size and paper presets:** The quickest path to a standard page is one of the named presets: `A4()`, `Letter()`, or `Legal()`. For any other standard size, `Paper(PaperKind kind)` accepts any value from the `PaperKind` enumeration, and the static helper `PaperSizeInMillimeters(PaperKind kind)` returns the width and height tuple for inspection or calculation. Custom sizes are set through `SizeInPoints`, `SizeInInches`, `SizeInCentimeters`, or `SizeInMillimeters`, all of which return the same instance for chaining.

**Margins:** `Margins(double points)` applies one value to all four sides at once. For independent control, `MarginsInMillimeters(double top, double right, double bottom, double left)` accepts each edge separately. The four nullable properties `MarginTop`, `MarginRight`, `MarginBottom`, and `MarginLeft` expose the same values in points for direct read or write. The constant `PointsPerMillimeter` (approximately 2.8346) converts millimeter measurements to the points unit used internally.

**Orientation:** The `Orientation` property accepts a `PageOrientation` value to switch between portrait and landscape.

A common scenario is rendering a Letter-format document for an A4 printer, or producing a landscape report from a portrait source:

```csharp
using IronWord;
using IronWord.Rendering;

var doc = new WordDocument("report.docx");

var setup = new PageSetupOptions()
    .A4()
    .MarginsInMillimeters(top: 20, right: 15, bottom: 20, left: 15);

setup.Orientation = PageOrientation.Landscape;

doc.Render(setup);
doc.SaveAs("report-a4-landscape.docx");
```

All lengths stored in `PageSetupOptions` are in points (1/72 inch). The unit-specific helper methods handle conversion, so mixing millimeter margins with an inch-based custom size is straightforward without manual arithmetic.

Explore the [IronWord documentation hub](https://ironsoftware.com/csharp/word/docs/), the [page setup how-to](https://ironsoftware.com/csharp/word/how-to/page-setup/), and the [rendering examples](https://ironsoftware.com/csharp/word/examples/render-word-document/) for end-to-end walkthroughs.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PageSetupOptions Class - IronWord C# API Reference`
- v2 (human): `PageSetupOptions: Set Page Size & Margins in C#`
- v3 (balanced): `PageSetupOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure page size, margins, and orientation in C# with the IronWord PageSetupOptions class. Use fluent helpers for A4, Letter, or custom paper sizes.`
- v2 (human): `Set Word document page size, margins, and orientation in C# using IronWord PageSetupOptions, with built-in presets for A4, Letter, and Legal paper.`
- v3 (balanced): `Reference for IronWord PageSetupOptions in C#: configure page size, margins, and orientation with fluent helpers and standard paper presets.`

---

## Structured data

**TechArticle abstract**

> Overriding page dimensions, margins, and orientation for every section in a Word document is handled by the IronWord PageSetupOptions class in the IronWord.Rendering namespace. Construct it with new PageSetupOptions(), then chain size presets such as A4(), Letter(), or Legal(), or supply custom dimensions through SizeInMillimeters or SizeInInches. Margins are set uniformly with Margins(double points) or per-edge with MarginsInMillimeters. The Orientation property switches between portrait and landscape. Only properties that are explicitly set override the document's own values; null properties are left as-is. All internal lengths are in points; the constant PointsPerMillimeter and the unit-specific helper methods handle conversion.

**FAQPage entries**

```json
[
  {
    "question": "Where does PageSetupOptions live in the IronWord API?",
    "answer": "PageSetupOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is constructed with new PageSetupOptions()."
  },
  {
    "question": "How do you change a Word document to A4 page size in C#?",
    "answer": "Create a PageSetupOptions instance and call its A4() method, which sets PageWidth and PageHeight to A4 dimensions in points. Pass the configured instance to the document's rendering method. For other standard sizes, use Letter(), Legal(), or Paper(PaperKind kind)."
  },
  {
    "question": "What unit does PageSetupOptions use for lengths, and how do you convert from millimeters?",
    "answer": "All lengths in PageSetupOptions are stored in points (1/72 inch). Use the MarginsInMillimeters or SizeInMillimeters helper methods to supply values in millimeters directly, or multiply by the PointsPerMillimeter constant (approximately 2.8346) to convert manually."
  },
  {
    "question": "Does setting PageSetupOptions affect every section in the document?",
    "answer": "Yes. PageSetupOptions overrides the page setup of every section. Text reflows on the new page size and custom column widths scale with the new text width. Only properties you explicitly set are applied; null properties keep the document's own stored values."
  }
]
```