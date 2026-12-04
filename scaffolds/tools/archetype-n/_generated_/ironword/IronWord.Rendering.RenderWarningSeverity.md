<!--
N-Lite/enum. Members verified: Error, Info, Warning, value__.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.RenderWarningSeverity.html
-->

## Injected overview (Markdown)

`RenderWarningSeverity` classifies the urgency of a `RenderWarning` produced during Word document rendering in IronWord. `Error` marks a critical problem that may corrupt output, `Warning` indicates a recoverable issue worth inspecting, and `Info` conveys a low-priority diagnostic note. Filter or switch on this value when processing a warnings collection to decide how your application responds. See the [IronWord docs](https://ironsoftware.com/csharp/word/docs/) for rendering guidance.

```csharp
foreach (var w in result.Warnings)
    if (w.Severity == RenderWarningSeverity.Error) throw new Exception(w.Message);
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `RenderWarningSeverity Enum - IronWord C# API`
- v2 (human): `RenderWarningSeverity: Render Warning Levels in C#`
- v3 (balanced): `RenderWarningSeverity Enum | IronWord C# Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Classify IronWord render warnings in C# with RenderWarningSeverity: Error, Warning, and Info severity levels for document rendering diagnostics.`
- v2 (human): `Use RenderWarningSeverity in IronWord to filter render warnings by severity: Error for critical issues, Warning for recoverable ones, Info for notes.`
- v3 (balanced): `Reference for the IronWord RenderWarningSeverity enum in C#: Error, Warning, and Info levels for handling RenderWarning diagnostics.`

---

## Structured data

**TechArticle abstract**

> Use RenderWarningSeverity in IronWord to classify the urgency of a RenderWarning raised during document rendering. Error marks a critical problem, Warning indicates a recoverable issue, and Info conveys a low-priority diagnostic note. Switch or filter on this enum to control how rendering warnings are handled in C# applications.