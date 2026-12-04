<!--
N-Mid (5 members). Frame C. IronPDF. Members verified 2026-06-22. DocxRenderWarning cross-ref verified.
Target: https://ironpdf.com/object-reference/api/IronPdf.DocxRenderWarning.html
-->

## Injected overview (Markdown)

Diagnosing conversion problems from a DOCX-to-PDF render becomes straightforward when `DocxRenderWarning` records are available after the operation completes. Each record captures one issue that `DocxRenderer` encountered, giving the diagnostic detail needed to decide whether to retry, adjust the source document, or log the result for review.

Four read-only properties describe the issue. `Code` identifies the warning type with a short machine-readable string, useful for filtering or switching on specific conditions. `Message` provides a human-readable explanation of what went wrong. `Severity` indicates how serious the issue is, letting code distinguish a minor formatting deviation from a more significant rendering failure. `Location` points to the part of the document where the issue occurred, such as a section, table, or embedded object, so the source file can be corrected precisely. `ToString()` combines these fields into a single formatted string, convenient for writing to a log or displaying in a diagnostic report.

Warnings are collected during rendering rather than thrown as exceptions, so a conversion can complete and still surface a list of `DocxRenderWarning` objects for inspection. Iterating that list after a render and checking `Severity` or `Code` is the recommended pattern for building resilient document pipelines.

```csharp
using IronPdf;

var renderer = new DocxRenderer();
var result = renderer.RenderDocxAsPdf("report.docx");

foreach (DocxRenderWarning warning in result.RenderWarnings)
    Console.WriteLine(warning.ToString());
```

The [DOCX to PDF how-to](https://ironpdf.com/how-to/docx-to-pdf/) covers the full rendering workflow, and the [IronPDF examples](https://ironpdf.com/examples/docx-to-pdf/) show common conversion scenarios.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocxRenderWarning Class - IronPDF C# API Reference`
- v2 (human): `DocxRenderWarning: Inspect DOCX Render Issues in C#`
- v3 (balanced): `DocxRenderWarning Class | IronPDF C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Inspect DOCX-to-PDF render issues in C# with IronPDF's DocxRenderWarning: Code, Message, Severity, Location, and ToString for diagnostic logging.`
- v2 (human): `Use DocxRenderWarning in C# to capture and review issues from IronPDF's DocxRenderer: check severity, location, and message after each conversion.`
- v3 (balanced): `Reference for IronPDF's DocxRenderWarning class in C#: read Code, Message, Severity, and Location to diagnose DOCX-to-PDF rendering problems.`

---

## Structured data

**TechArticle abstract**

> Capturing and reviewing issues from a DOCX-to-PDF conversion in C# is the primary use of DocxRenderWarning in IronPDF. Each record exposes Code for machine-readable identification, Message for a human-readable explanation, Severity to rank the issue, and Location to pinpoint where in the document it occurred. ToString combines all fields into a single diagnostic string.

**FAQPage entries**

```json
[
  {
    "question": "Where does DocxRenderWarning live in the IronPDF API?",
    "answer": "DocxRenderWarning is a class in the IronPdf namespace, shipped in IronPdf.dll. It derives from Object and is produced by DocxRenderer during a DOCX-to-PDF conversion, collected as a list of warnings on the render result."
  },
  {
    "question": "How do you inspect rendering warnings after a DOCX conversion in C#?",
    "answer": "After calling DocxRenderer to convert a DOCX file, iterate the returned warnings collection. Each DocxRenderWarning exposes Code, Message, Severity, and Location. Call ToString() on any entry to get a combined diagnostic string suitable for logging."
  }
]
```