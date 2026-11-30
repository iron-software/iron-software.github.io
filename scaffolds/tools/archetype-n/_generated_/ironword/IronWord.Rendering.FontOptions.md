<!--
N-Full (class, 10 members). Frame B (identity-by-role). IronWord.
FontOptions members verified from PAGE FACTS 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.FontOptions.html
-->

## Injected overview (Markdown)

Precise control over font resolution during Word document rendering belongs to `FontOptions`, the configuration record that tells IronWord where to find typefaces, how to substitute missing ones, and which font sources to activate. Construct one with `new FontOptions()`, populate its source lists and flags, then pass the object to the rendering call so every export or conversion uses a consistent, predictable set of fonts.

`FontOptions` organises its ten members into four functional areas:

**Source toggles:** `UseSystemFonts`, `UseDocumentEmbeddedFonts`, and `UseBundledFonts` are boolean switches. Enable `UseSystemFonts` to draw from the OS font store, `UseDocumentEmbeddedFonts` to honour fonts embedded in the `.docx` itself, and `UseBundledFonts` to fall back to the fonts IronWord ships with the library.

**Custom font inputs:** `Files` accepts a list of individual font file paths, `Folders` accepts directories that IronWord scans for font files, and `FontData` accepts raw font bytes already loaded into memory. These three lists let you supply fonts in server or container environments where no system font store exists.

**Font packs:** `Packs` holds a list of `FontPack` objects, which bundle a family of related font files into a single reusable unit. Adding a `FontPack` is the recommended approach when deploying a complete typeface family across multiple rendering configurations.

**Substitution and fallback:** `Substitutions` is a `Dictionary<string, string>` that maps a requested font name to a replacement name, so a document that references a proprietary typeface renders with an approved substitute. `MissingFont` is a `MissingFontBehavior` value that governs what happens when a font cannot be resolved through any source or substitution rule.

Together these members cover the full spectrum from a developer running locally with system fonts to a CI pipeline that must embed every typeface explicitly. A typical server-side setup disables system fonts, loads one or two font files from a known path, and maps any legacy font names through `Substitutions`.

```csharp
using IronWord.Rendering;

var fonts = new FontOptions
{
    UseSystemFonts = false,
    UseDocumentEmbeddedFonts = true,
    UseBundledFonts = true,
    MissingFont = MissingFontBehavior.Substitute
};

fonts.Files.Add("/app/fonts/OpenSans-Regular.ttf");
fonts.Substitutions["Arial"] = "Open Sans";
```

For a broader introduction to rendering configuration, see the [IronWord getting-started guide](https://ironsoftware.com/csharp/word/get-started/), the [render Word documents how-to](https://ironsoftware.com/csharp/word/how-to/render-word-documents/), and the [font handling how-to](https://ironsoftware.com/csharp/word/how-to/font-options/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `FontOptions Class - IronWord C# API Reference`
- v2 (human): `FontOptions: Configure Fonts for Word Rendering in C#`
- v3 (balanced): `FontOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure font sources and substitution in C# with IronWord FontOptions. Set Files, Folders, FontData, Substitutions, and MissingFont for reliable rendering.`
- v2 (human): `Control which fonts IronWord uses when rendering Word documents in C#: load files, folders, or raw bytes, and map missing fonts with Substitutions.`
- v3 (balanced): `Reference for IronWord FontOptions in C#: configure font files, folders, packs, substitutions, and fallback behavior for consistent document rendering.`

---

## Structured data

**TechArticle abstract**

> Precise control over font resolution during Word document rendering belongs to FontOptions, the configuration record in IronWord.Rendering that specifies font sources, substitution rules, and fallback behavior. Construct one with new FontOptions(), set the UseSystemFonts, UseDocumentEmbeddedFonts, and UseBundledFonts toggles, supply paths through Files and Folders or raw bytes through FontData, map legacy names with the Substitutions dictionary, and choose a MissingFontBehavior for unresolvable typefaces. FontPack objects in the Packs list bundle complete typeface families for reuse across configurations.

**FAQPage entries**

```json
[
  {
    "question": "Where does FontOptions live in the IronWord API?",
    "answer": "FontOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is constructed with new FontOptions() before being passed to a rendering call."
  },
  {
    "question": "How do you supply custom fonts to IronWord when rendering on a server?",
    "answer": "Add font file paths to FontOptions.Files, directory paths to FontOptions.Folders, or preloaded byte arrays to FontOptions.FontData. Set UseSystemFonts to false so the renderer relies only on the fonts you provide, and set UseBundledFonts to true as a safety fallback."
  },
  {
    "question": "How do you handle missing fonts during Word document rendering in C#?",
    "answer": "Set FontOptions.MissingFont to a MissingFontBehavior value to control what happens when a typeface cannot be resolved. Use FontOptions.Substitutions to map a missing font name to an available replacement before the MissingFont rule is applied."
  },
  {
    "question": "What is the difference between FontOptions.Files, Folders, and FontData?",
    "answer": "Files accepts individual font file paths, Folders accepts directories that IronWord scans for font files automatically, and FontData accepts font content already loaded into memory as byte arrays. All three lists can be populated together and IronWord merges the results into a single font source."
  }
]
```