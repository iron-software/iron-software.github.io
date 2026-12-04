<!--
N-Mid (6 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.FontPack.html
-->

## Injected overview (Markdown)

Extend IronWord's font resolution pipeline by bundling a directory or assembly of typefaces into a `FontPack` and registering it with the renderer. Packs slot into a defined priority order: explicitly supplied fonts rank first, then fonts installed on the host system, then registered packs, and finally IronWord's built-in fallbacks. This layering means a `FontPack` improves fidelity for documents that reference fonts absent from the environment without overriding anything the caller has already provided.

Two static factory methods create a pack. `FromAssembly` loads fonts embedded in any `System.Reflection.Assembly`, and `FromFolder` loads fonts from a directory path on disk. Once you have a pack, pass it to `Register` to make it available globally. Packs whose assembly names match the pattern `IronSoftware.Fonts.*` and carry the Iron Software public-key token are discovered and registered automatically, so the [IronSoftware.Fonts.Metric NuGet package](https://ironsoftware.com/csharp/word/docs/) (which supplies metric-compatible replacements for Cambria, Georgia, and Segoe UI) requires no manual call. For any other source, an explicit `Register` call is needed.

`Installed` returns an `IReadOnlyList<FontPack>` of every pack currently active, useful for diagnostics. `Name` identifies the pack, and `FontCount` reports how many typefaces it contains.

```csharp
using IronWord.Rendering;

FontPack customPack = FontPack.FromFolder("/app/fonts/corporate");
FontPack.Register(customPack);

Console.WriteLine($"{customPack.Name}: {customPack.FontCount} fonts registered");
```

See the [rendering and fonts how-to](https://ironsoftware.com/csharp/word/how-to/fonts/) and the [get-started guide](https://ironsoftware.com/csharp/word/get-started/) for broader setup context.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `FontPack Class - IronWord C# API Reference`
- v2 (human): `FontPack: Register Custom Fonts in C# IronWord`
- v3 (balanced): `FontPack Class | IronWord C# Rendering API`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Register a set of fonts in C# with IronWord's FontPack class: FromFolder, FromAssembly, Register, and Installed for custom font resolution.`
- v2 (human): `Add custom or packaged fonts to IronWord's rendering pipeline in C# using FontPack.FromFolder, FromAssembly, and Register.`
- v3 (balanced): `Reference for IronWord's FontPack class in C#: load fonts from a folder or assembly, register them, and inspect active packs via Installed.`

---

## Structured data

**TechArticle abstract**

> Registering a FontPack in IronWord's C# rendering pipeline extends font resolution beyond installed system fonts. FromFolder and FromAssembly create a pack from a directory or a System.Reflection.Assembly; Register makes it globally active. Packs named IronSoftware.Fonts.* with the Iron Software public-key token are discovered automatically. Installed lists every active pack, Name identifies it, and FontCount reports the number of typefaces it contains.

**FAQPage entries**

```json
[
  {
    "question": "Where does FontPack live in the IronWord API?",
    "answer": "FontPack is a class in the IronWord.Rendering namespace, shipped in IronWord.dll, and derives from System.Object. It is created via the static factory methods FromFolder or FromAssembly and registered with the static Register method."
  },
  {
    "question": "How do you add fonts from a folder to IronWord's rendering pipeline in C#?",
    "answer": "Call FontPack.FromFolder with the directory path to create a FontPack, then pass it to FontPack.Register. After registration the fonts become available during document rendering, ranked after explicitly supplied and system-installed fonts but before IronWord's built-in fallbacks."
  }
]
```