<!--
N-Lite/enum. Members verified: All, None, PageDependent, value__.
Target: IronWord.Rendering.FieldUpdateMode
-->

## Injected overview (Markdown)

`FieldUpdateMode` controls which document fields are recalculated when IronWord converts a Word file, set during rendering configuration. `All` recalculates every field and is the safest choice for accurate output. `None` skips recalculation entirely, preserving whatever values are already stored in the document. `PageDependent` limits updates to fields whose values depend on pagination, such as page numbers and page counts.

```csharp
docxConfig.FieldUpdateMode = FieldUpdateMode.All;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `FieldUpdateMode Enum - IronWord C# API Reference`
- v2 (human): `FieldUpdateMode: Control Field Recalc in C#`
- v3 (balanced): `FieldUpdateMode Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control which Word document fields are recalculated on conversion with the IronWord FieldUpdateMode enum: All, None, or PageDependent in C#.`
- v2 (human): `Use IronWord's FieldUpdateMode enum in C# to choose whether all fields, no fields, or only page-dependent fields are updated during conversion.`
- v3 (balanced): `Reference for the IronWord FieldUpdateMode enum in C#: All, None, and PageDependent values for field recalculation during Word file conversion.`

---

## Structured data

**TechArticle abstract**

> Use FieldUpdateMode in IronWord.Rendering to control which document fields are recalculated during Word file conversion. All recalculates every field for the most accurate output, None preserves existing stored values, and PageDependent updates only fields that depend on pagination such as page numbers.