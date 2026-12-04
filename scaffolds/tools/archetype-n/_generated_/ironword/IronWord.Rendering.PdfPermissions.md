<!--
N-Lite/enum. Members verified: All, None, Print, PrintHighQuality, Copy, Modify, Annotate, FillForms, Assemble, ExtractForAccessibility.
Target: IronWord.Rendering.PdfPermissions
-->

## Injected overview (Markdown)

Control what password-protected PDF recipients can do by combining `PdfPermissions` flags when exporting a Word document. `All` grants every capability and is the permissive default; `None` locks the document completely. The most commonly scoped values are `Print`, `PrintHighQuality`, `Copy`, `Modify`, `Annotate`, and `FillForms`. Because the members are combinable flags, pass multiple values together to grant a precise subset of rights. See the [PDF export how-to](https://ironsoftware.com/csharp/word/how-to/export-pdf/) for full configuration details.

```csharp
wordDoc.SaveAsPdf("secure.pdf", userPassword: "open123", permissions: PdfPermissions.Print | PdfPermissions.FillForms);
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfPermissions Enum - IronWord C# API Reference`
- v2 (human): `PdfPermissions: Control PDF Rights in C#`
- v3 (balanced): `PdfPermissions Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Set PDF user permissions in C# with the IronWord PdfPermissions enum: All, None, Print, Copy, Modify, Annotate, FillForms, and more.`
- v2 (human): `Restrict or allow PDF actions in C# using IronWord's PdfPermissions enum: combine Print, Copy, Modify, FillForms, and other flags precisely.`
- v3 (balanced): `Reference for IronWord PdfPermissions in C#: combinable flags including All, None, Print, Copy, Modify, and FillForms for PDF export control.`

---

## Structured data

**TechArticle abstract**

> Combine PdfPermissions flags in IronWord to define what recipients of a password-protected PDF export are allowed to do. All grants every right and None revokes all access. Commonly used members include Print, PrintHighQuality, Copy, Modify, Annotate, and FillForms, and multiple values can be combined to grant a precise permission subset.