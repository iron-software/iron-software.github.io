<!--
N-Full (class, 8 members). Frame: feature-fronted prose lead, when-fronted abstract. IronPdf.
DocxFontOptions members verified from PAGE FACTS 2026-06-22.
Target: IronPdf.DocxFontOptions API reference page.
-->

## Injected overview (Markdown)

Fine-grained control over which fonts a DOCX-to-PDF conversion uses belongs to `DocxFontOptions`. Assign a configured instance to the font options of a `DocxRenderer` render job, and IronPDF resolves every typeface the document requests, falling back gracefully when a font is absent rather than producing garbled or blank text.

`DocxFontOptions` exposes three complementary ways to supply additional typefaces. `FontFolders` accepts a list of directory paths that IronPDF scans for font files at render time. `FontFiles` takes explicit file paths when only specific fonts need to be added. `FontData` accepts raw font bytes already loaded into memory, which is convenient in cloud or containerized environments where writing to disk is restricted. All three lists can be populated simultaneously; IronPDF searches them in addition to any other configured sources.

Two boolean flags govern the broader font search. `UseSystemFonts` allows the renderer to draw from the operating system font catalog, which is typically the right default on a developer workstation but may be disabled for hermetic builds. `UseDocumentEmbeddedFonts` controls whether fonts already embedded inside the DOCX file itself are honored; keeping this `true` preserves the author's intended appearance.

When a requested font still cannot be located after all sources are checked, `MissingFont` (a `DocxMissingFontBehavior` value) determines the outcome: the renderer can substitute a metric-compatible alternative, throw an exception, or apply another configured policy. For targeted substitution, `Substitutions` maps font family names to replacement names, giving precise control over which typeface stands in for which.

```csharp
using IronPdf;
using System.Collections.Generic;

var fontOptions = new DocxFontOptions
{
    UseSystemFonts = true,
    UseDocumentEmbeddedFonts = true,
    MissingFont = DocxMissingFontBehavior.Substitute
};

fontOptions.FontFolders.Add("/usr/share/fonts/custom");
fontOptions.FontFiles.Add("/opt/assets/BrandFont-Regular.ttf");
fontOptions.Substitutions["ArialMT"] = "Liberation Sans";

var renderer = new DocxToPdfRenderer();
// Pass fontOptions to the renderer's conversion configuration before rendering.
```

Explore related resources at the [IronPDF DOCX to PDF how-to](https://ironpdf.com/how-to/docx-to-pdf/), the [font handling examples](https://ironpdf.com/examples/docx-to-pdf/), the [IronPDF get-started guide](https://ironpdf.com/get-started/), and the [full API documentation](https://ironpdf.com/docs/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocxFontOptions Class - IronPDF C# API Reference`
- v2 (human): `DocxFontOptions: Control DOCX Fonts in C#`
- v3 (balanced): `DocxFontOptions Class | IronPDF C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure fonts for DOCX-to-PDF rendering in C# with IronPDF DocxFontOptions: add font files, folders, raw bytes, and control missing-font behavior.`
- v2 (human): `Control which fonts IronPDF uses when converting DOCX to PDF: supply font files, folders, or bytes, and set substitution rules with DocxFontOptions.`
- v3 (balanced): `Reference for IronPDF DocxFontOptions in C#: configure font sources, substitutions, and missing-font policy for DOCX-to-PDF rendering.`

---

## Structured data

**TechArticle abstract**

> When converting DOCX files to PDF in C#, DocxFontOptions in the IronPdf namespace (IronPdf.dll) controls every aspect of font resolution for the DocxRenderer. Supply additional typefaces through FontFolders, FontFiles, or FontData; toggle UseSystemFonts and UseDocumentEmbeddedFonts to broaden or restrict the search; map specific family names via Substitutions; and set MissingFont to a DocxMissingFontBehavior value to govern what happens when a typeface cannot be found.

**FAQPage entries**

```json
[
  {
    "question": "Where does DocxFontOptions live in the IronPDF API?",
    "answer": "DocxFontOptions is a class in the IronPdf namespace, shipped in IronPdf.dll. It derives from Object and is constructed with new DocxFontOptions(). A configured instance is passed to the font options of a DocxRenderer conversion job."
  },
  {
    "question": "How do you add a custom font for DOCX-to-PDF conversion in C#?",
    "answer": "Populate one or more of the three collection properties on DocxFontOptions: add a directory path to FontFolders, a file path to FontFiles, or raw font bytes to FontData. IronPDF searches all three sources during rendering."
  },
  {
    "question": "What happens when a font is missing during DOCX rendering?",
    "answer": "The MissingFont property, typed as DocxMissingFontBehavior, controls the outcome. IronPDF can substitute a metric-compatible font automatically, or apply another policy defined by the enum value you set. The Substitutions dictionary lets you map specific family names to known replacements."
  },
  {
    "question": "How do you prevent IronPDF from using system fonts during DOCX conversion?",
    "answer": "Set UseSystemFonts to false on your DocxFontOptions instance. This restricts the renderer to only the fonts supplied through FontFolders, FontFiles, FontData, and any embedded fonts in the document (controlled by UseDocumentEmbeddedFonts), which is useful for reproducible builds."
  }
]
```