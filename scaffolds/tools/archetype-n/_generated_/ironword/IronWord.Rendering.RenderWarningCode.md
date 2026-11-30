<!--
N-Lite/enum. Members verified: AltTextMissing, ComplianceIssue, ExternalResourceBlocked, FeatureNotSupported, FieldNotUpdated, FontNotEmbeddable, FontSubstituted, HtmlApproximation, ImageDecodeFailed, LayoutNotConverged, LimitReached, MalformedContent, UnsafeContentRemoved, value__.
Target: IronWord.Rendering.RenderWarningCode
-->

## Injected overview (Markdown)

Inspect `RenderWarningCode` values to understand what went wrong when IronWord renders a document to PDF or image. The most actionable members are `FontSubstituted` (a requested font was replaced), `FontNotEmbeddable` (licensing blocked embedding), `ImageDecodeFailed` (a picture could not be decoded), `FeatureNotSupported` (a Word feature has no render equivalent), and `ExternalResourceBlocked` (a linked asset was denied). `MalformedContent` and `UnsafeContentRemoved` flag structural problems, while `LayoutNotConverged` indicates a pagination pass that did not stabilise. Check the [IronWord rendering docs](https://ironsoftware.com/csharp/word/docs/) for guidance on handling warnings in a render pipeline.

```csharp
foreach (var warning in result.Warnings)
    if (warning.Code == RenderWarningCode.FontSubstituted)
        Console.WriteLine($"Font substituted: {warning.Message}");
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `RenderWarningCode Enum - IronWord C# API Reference`
- v2 (human): `RenderWarningCode: Handle Render Warnings in C#`
- v3 (balanced): `RenderWarningCode Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Reference for the IronWord RenderWarningCode enum in C#: FontSubstituted, ImageDecodeFailed, FeatureNotSupported, and more render warning codes.`
- v2 (human): `Identify IronWord rendering issues in C# with RenderWarningCode: font substitution, image decode failures, unsupported features, and layout errors.`
- v3 (balanced): `Use the IronWord RenderWarningCode enum in C# to detect font, image, layout, and compliance issues reported during document rendering.`

---

## Structured data

**TechArticle abstract**

> Inspect RenderWarningCode values in IronWord to classify issues reported during document rendering. Key members include FontSubstituted and FontNotEmbeddable for font problems, ImageDecodeFailed for picture decode errors, FeatureNotSupported for unsupported Word features, and LayoutNotConverged for unstable pagination. MalformedContent and UnsafeContentRemoved flag structural and safety issues in the source document.