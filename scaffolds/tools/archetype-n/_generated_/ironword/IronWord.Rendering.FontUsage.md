<!--
N-Full (class, 10 members). Frame B (identity-by-role). IronWord.
FontUsage members verified from PAGE FACTS 2026-06-22.
Target: IronWord.Rendering.FontUsage API reference page.
-->

## Injected overview (Markdown)

Each font encountered during a Word-to-PDF or Word-to-image conversion is captured as a `FontUsage` record, giving developers a precise audit trail of which typefaces were requested, which were actually used, and why any substitution occurred. Inspecting these records after a render lets a build pipeline catch missing fonts before documents reach end users, rather than discovering degraded output after the fact.

`FontUsage` is a read-only diagnostic object. IronWord populates and returns instances through the font report produced at conversion time; you do not construct them directly. Each instance describes one logical font slot encountered in the document. The properties divide naturally into three functional groups.

**Identity and resolution:** `RequestedFamily` holds the typeface name the document asked for. `ResolvedFamily` holds the name that was actually applied. `Source` describes where the resolved font was located, such as a system font directory or an embedded resource. When the two family names differ, `IsSubstituted` is `true` and `SubstitutionReason` explains why, for example because the requested family was not installed on the rendering host.

**Style flags:** `Bold` and `Italic` reflect the style attributes the document specified for this font slot. These are the requested attributes, not a guarantee that the resolved font natively supports them.

**Synthetic rendering:** `SyntheticBold` and `SyntheticItalic` indicate that IronWord applied algorithmic weight or slant because the resolved font lacked a true bold or italic variant. Synthetic rendering is a reliable signal that a font substitution has degraded typographic fidelity, even when `IsSubstituted` is `false`. Calling `ToString()` on a `FontUsage` instance returns a human-readable summary of all fields, useful for logging.

A typical quality-gate pattern filters the font report for any entry where `IsSubstituted` is `true` or `SyntheticBold`/`SyntheticItalic` is `true`, then logs or fails the build accordingly:

```csharp
using IronWord;
using IronWord.Rendering;

using var doc = new WordDocument("report.docx");
var result = doc.ToPdf("report.pdf");

foreach (FontUsage font in result.FontReport)
{
    if (font.IsSubstituted || font.SyntheticBold || font.SyntheticItalic)
        Console.WriteLine($"Font issue: {font.ToString()}");
}
```

The [IronWord get-started guide](https://ironsoftware.com/csharp/word/get-started/) covers initial setup, the [Word-to-PDF how-to](https://ironsoftware.com/csharp/word/how-to/convert-word-to-pdf/) explains conversion options, the [font handling how-to](https://ironsoftware.com/csharp/word/how-to/font-substitution/) details substitution control, and the [IronWord docs hub](https://ironsoftware.com/csharp/word/docs/) links to the full API reference.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `FontUsage Class - IronWord C# API Reference`
- v2 (human): `FontUsage: Audit Fonts in C# Word Conversion`
- v3 (balanced): `FontUsage Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Inspect font substitution in C# with IronWord FontUsage. Check RequestedFamily, ResolvedFamily, IsSubstituted, and SyntheticBold after Word conversion.`
- v2 (human): `Use IronWord FontUsage in C# to audit which fonts were used, substituted, or synthetically rendered during Word-to-PDF conversion.`
- v3 (balanced): `Reference for IronWord FontUsage in C#: track requested and resolved font families, substitution reasons, and synthetic bold or italic flags per render.`

---

## Structured data

**TechArticle abstract**

> Auditing fonts used during a Word document conversion in C# is handled through the IronWord FontUsage class in the IronWord.Rendering namespace. Each instance is a read-only record exposing RequestedFamily, ResolvedFamily, Source, IsSubstituted, SubstitutionReason, Bold, Italic, SyntheticBold, SyntheticItalic, and a ToString summary. Filtering the font report for substituted or synthetically rendered entries lets a pipeline detect missing typefaces before degraded output reaches users.

**FAQPage entries**

```json
[
  {
    "question": "Where does FontUsage live in the IronWord API?",
    "answer": "FontUsage is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is returned as part of the font report produced during Word document conversion; you do not construct instances directly."
  },
  {
    "question": "How do you detect font substitution during Word-to-PDF conversion in C#?",
    "answer": "After calling the conversion method, iterate the font report it returns. For each FontUsage entry, check IsSubstituted to see whether the resolved font differs from the requested one, and read SubstitutionReason for the explanation. SyntheticBold and SyntheticItalic flag cases where algorithmic rendering was applied."
  },
  {
    "question": "What is the difference between Bold and SyntheticBold on FontUsage?",
    "answer": "Bold reflects the style attribute the document requested for that font slot. SyntheticBold is true when IronWord had to simulate bold algorithmically because the resolved font lacked a native bold variant, which can indicate reduced typographic fidelity."
  },
  {
    "question": "How do you get a readable summary of a FontUsage instance?",
    "answer": "Call ToString() on the FontUsage object. It returns a human-readable string summarising all fields, including the requested and resolved family names, source, substitution status, and synthetic rendering flags, suitable for logging or console output."
  }
]
```