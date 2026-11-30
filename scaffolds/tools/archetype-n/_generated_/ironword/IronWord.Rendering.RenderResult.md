<!--
N-Mid (5 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.RenderResult.html
-->

## Injected overview (Markdown)

Capture timing, font inventory, page count, and any conversion warnings in one place by inspecting the `RenderResult` returned after every IronWord export operation. This record surfaces everything a pipeline needs to log, audit, or gate on without re-opening the document.

Five read-only properties cover the full picture. `Elapsed` reports the `TimeSpan` the render took, useful for performance benchmarks and SLA checks. `PageCount` gives the total number of pages produced, letting callers validate that a document rendered completely before forwarding the output. `Fonts` exposes an `IReadOnlyList<FontUsage>` that enumerates every typeface referenced during rendering, which matters when deploying to servers where font availability varies. `FeatureCensus` provides an `IReadOnlyDictionary<string, int>` mapping document feature names to their occurrence counts, giving insight into which Word features were exercised and how often. `Warnings` returns an `IReadOnlyList<RenderWarning>` describing any conditions that were handled gracefully but may affect fidelity, such as unsupported formatting or substituted fonts.

A typical quality-gate pattern checks `Warnings` and `PageCount` immediately after export:

```csharp
using IronWord;
using IronWord.Rendering;

WordDocument doc = WordDocument.Load("report.docx");
RenderResult result = doc.SaveAsPdf("report.pdf");

if (result.Warnings.Count > 0)
    Console.WriteLine($"{result.Warnings.Count} warning(s) in {result.Elapsed.TotalSeconds:F2}s, {result.PageCount} page(s).");
```

For guidance on exporting documents and interpreting output, see the [IronWord documentation](https://ironsoftware.com/csharp/word/docs/) and the [export to PDF how-to](https://ironsoftware.com/csharp/word/how-to/export-word-to-pdf/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `RenderResult Class - IronWord C# API Reference`
- v2 (human): `RenderResult: Inspect Word Export Results in C#`
- v3 (balanced): `RenderResult Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Inspect IronWord export results in C# with RenderResult: PageCount, Elapsed, Fonts, FeatureCensus, and Warnings after every document render.`
- v2 (human): `Use RenderResult in C# to check page count, render time, font usage, and warnings after exporting a Word document with IronWord.`
- v3 (balanced): `Reference for IronWord's RenderResult class in C#: access PageCount, Elapsed, Fonts, FeatureCensus, and Warnings after each export.`

---

## Structured data

**TechArticle abstract**

> Inspect every IronWord export in C# through RenderResult, which surfaces PageCount, Elapsed, Fonts, FeatureCensus, and Warnings as read-only properties. Use these to log render performance, validate page output, audit font usage, and catch fidelity warnings before delivering a converted document.

**FAQPage entries**

```json
[
  {
    "question": "Where does RenderResult live in the IronWord API?",
    "answer": "RenderResult is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is returned by IronWord export operations, giving access to PageCount, Elapsed, Fonts, FeatureCensus, and Warnings."
  },
  {
    "question": "How do you check for rendering warnings after exporting a Word document in C#?",
    "answer": "Read the Warnings property on the RenderResult returned by the export call. It provides an IReadOnlyList of RenderWarning objects describing any conditions handled during rendering, such as unsupported features or substituted fonts. Pair it with PageCount and Elapsed for a complete quality check."
  }
]
```