<!--
N-Mid (6 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.RenderWarning.html
-->

## Injected overview (Markdown)

Capture and inspect conversion diagnostics with `RenderWarning`, a record produced by IronWord whenever a document feature cannot be fully represented during rendering. Each instance describes exactly what happened, where it happened, and how serious it is, giving conversion pipelines the detail needed to decide whether to proceed, log, or abort.

Four properties cover the diagnostic payload. `Code` carries a `RenderWarningCode` enum value that identifies the category of the problem in a machine-readable way, suitable for switch-based handling. `Severity` pairs with it as a `RenderWarningSeverity` value that signals urgency, letting code filter out informational notices and act only on critical failures. `Feature` names the document feature involved, such as a font, table style, or embedded object, while `Location` pinpoints where in the document the issue was detected. `Message` provides a human-readable explanation that combines all of that context into a single string. `ToString()` returns the same formatted string, convenient for logging frameworks that call it implicitly.

In practice, a rendering call returns a collection of `RenderWarning` objects alongside the output file. Iterating that collection and grouping by `Severity` or `Code` lets a pipeline surface only the warnings that matter for a given use case, rather than treating every notice as a blocker.

```csharp
foreach (RenderWarning warning in conversionResult.Warnings)
{
    if (warning.Severity == RenderWarningSeverity.Critical)
        Console.WriteLine($"[{warning.Code}] {warning.Feature} at {warning.Location}: {warning.Message}");
}
```

The [IronWord documentation](https://ironsoftware.com/csharp/word/docs/) and the [Word-to-PDF conversion how-to](https://ironsoftware.com/csharp/word/how-to/convert-word-to-pdf/) explain how warnings surface during export.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `RenderWarning Class - IronWord C# API Reference`
- v2 (human): `RenderWarning: Inspect Conversion Warnings in C#`
- v3 (balanced): `RenderWarning Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Inspect IronWord conversion warnings in C# with RenderWarning: read Code, Severity, Feature, Location, and Message to handle rendering diagnostics.`
- v2 (human): `Use IronWord's RenderWarning class in C# to capture and filter document conversion warnings by severity, feature, location, and diagnostic code.`
- v3 (balanced): `Reference for IronWord's RenderWarning class in C#: read Code, Severity, Feature, Location, and Message to handle document conversion diagnostics.`

---

## Structured data

**TechArticle abstract**

> Capture document conversion diagnostics in C# with RenderWarning from IronWord. Each instance exposes a RenderWarningCode via Code, a RenderWarningSeverity via Severity, the affected Feature and Location, and a human-readable Message. ToString returns the same formatted text for logging. Iterating the warnings collection returned by a rendering call and filtering by Severity or Code lets pipelines act on critical issues without treating every notice as a blocker.

**FAQPage entries**

```json
[
  {
    "question": "Where does RenderWarning live in the IronWord API?",
    "answer": "RenderWarning is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is produced by IronWord's rendering pipeline to describe a diagnostic that occurred during document conversion."
  },
  {
    "question": "How do you filter RenderWarning objects by severity in C#?",
    "answer": "Read the Severity property on each RenderWarning in the warnings collection returned by a conversion call. It holds a RenderWarningSeverity value you can compare in a conditional or switch statement to separate critical failures from informational notices. Use Code to further categorize by warning type, and Message or ToString() to log the full diagnostic text."
  }
]
```