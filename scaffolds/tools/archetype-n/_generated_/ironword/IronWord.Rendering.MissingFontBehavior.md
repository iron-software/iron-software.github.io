<!--
N-Lite/enum. Members verified: SubstituteAndWarn, Throw, value__.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.MissingFontBehavior.html
-->

## Injected overview (Markdown)

`MissingFontBehavior` controls what IronWord does when a document references a font that is not installed or available at render time, set on the rendering configuration before export. `SubstituteAndWarn` is the default choice: processing continues with a fallback font and a warning is raised so the substitution is visible in logs. `Throw` stops execution immediately by raising an exception, useful when font fidelity is a hard requirement. See the [IronWord rendering docs](https://ironsoftware.com/csharp/word/docs/) for configuration details.

```csharp
config.MissingFontBehavior = MissingFontBehavior.Throw;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `MissingFontBehavior Enum - IronWord C# API`
- v2 (human): `MissingFontBehavior: Handle Missing Fonts in C#`
- v3 (balanced): `MissingFontBehavior Enum | IronWord C# Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control missing font handling in C# with IronWord's MissingFontBehavior enum: SubstituteAndWarn continues with a fallback, Throw raises an exception.`
- v2 (human): `Use IronWord's MissingFontBehavior enum in C# to substitute missing fonts with a warning or throw an exception when font fidelity is required.`
- v3 (balanced): `Reference for IronWord MissingFontBehavior in C#: SubstituteAndWarn for fallback rendering or Throw to enforce strict font availability.`

---

## Structured data

**TechArticle abstract**

> Use MissingFontBehavior in the IronWord.Rendering namespace (IronWord.dll) to specify what happens when a document references an unavailable font. SubstituteAndWarn continues rendering with a fallback font and emits a warning; Throw halts processing with an exception for strict font-fidelity scenarios.