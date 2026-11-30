<!--
N-Lite/enum. Members verified: SubstituteAndWarn, Throw, value__.
Target: IronPdf.DocxMissingFontBehavior
-->

## Injected overview (Markdown)

`DocxMissingFontBehavior` controls what `DocxRenderer` does when a font referenced in a Word document cannot be located during conversion. `SubstituteAndWarn` is the default and recommended choice: rendering continues with a fallback font and a warning is logged. `Throw` halts conversion immediately by raising an exception, useful when font fidelity is critical. Set this value through the DOCX rendering options before calling conversion. See [DOCX to PDF conversion](https://ironpdf.com/how-to/docx-to-pdf/) for full setup details.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocxMissingFontBehavior Enum - IronPDF C# API`
- v2 (human): `DocxMissingFontBehavior: Handle Missing Fonts in C#`
- v3 (balanced): `DocxMissingFontBehavior Enum | IronPDF C# Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control missing-font handling in IronPDF C# DOCX conversion with DocxMissingFontBehavior: SubstituteAndWarn to continue or Throw to raise an exception.`
- v2 (human): `Choose how IronPDF handles missing fonts in Word-to-PDF conversion using DocxMissingFontBehavior: substitute with a warning or throw an exception.`
- v3 (balanced): `Reference for IronPDF's DocxMissingFontBehavior enum in C#: SubstituteAndWarn keeps conversion running; Throw stops it on a missing font.`

---

## Structured data

**TechArticle abstract**

> Configure missing-font handling during DOCX-to-PDF conversion in IronPDF using DocxMissingFontBehavior. SubstituteAndWarn allows rendering to continue with a fallback font while logging a warning, making it the safe default. Throw raises an exception immediately, stopping conversion when exact font fidelity is required.