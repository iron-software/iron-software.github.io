<!--
N-Lite/enum. Members verified: All, None, PageDependent, value__.
Target: IronPdf.DocxFieldUpdateMode
-->

## Injected overview (Markdown)

`DocxFieldUpdateMode` controls which fields `DocxRenderer` recalculates when converting a Word document to PDF. `All` refreshes every field in the document and is the safest default for dynamic content. `PageDependent` limits recalculation to fields whose values change with pagination, such as page numbers and page counts. `None` skips recalculation entirely, preserving whatever values are already stored in the source file. Set this value on the relevant `DocxRenderer` rendering option before conversion. See the [DOCX to PDF how-to guide](https://ironpdf.com/how-to/docx-to-pdf/) for full usage context.

```csharp
renderer.RenderingOptions.DocxFieldUpdateMode = DocxFieldUpdateMode.All;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocxFieldUpdateMode Enum - IronPDF C# API Reference`
- v2 (human): `DocxFieldUpdateMode: Control Field Updates in C#`
- v3 (balanced): `DocxFieldUpdateMode Enum | IronPDF C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control DOCX field recalculation in C# with IronPDF's DocxFieldUpdateMode enum: All, PageDependent, or None, set on DocxRenderer rendering options.`
- v2 (human): `Choose which Word document fields IronPDF recalculates on PDF conversion using DocxFieldUpdateMode: All, PageDependent, or None.`
- v3 (balanced): `Reference for IronPDF's DocxFieldUpdateMode enum in C#: All, PageDependent, and None control field recalculation in DocxRenderer conversions.`

---

## Structured data

**TechArticle abstract**

> Use DocxFieldUpdateMode in IronPDF to specify which fields DocxRenderer recalculates during DOCX-to-PDF conversion. All refreshes every field, PageDependent limits updates to pagination-sensitive fields such as page numbers, and None preserves the values already stored in the source document.