<!--
N-Mid (6 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.PdfSecurityOptions.html
-->

## Injected overview (Markdown)

Locking a PDF export against unauthorized printing, copying, or editing starts with configuring a `PdfSecurityOptions` object and passing it to the export call. This record-like class collects every protection setting in one place: passwords, an encryption algorithm, metadata visibility, and a fine-grained permissions set.

`UserPassword` gates document opening, while `OwnerPassword` controls permission overrides for privileged readers. `Algorithm` selects the `PdfEncryptionAlgorithm` applied to the file bytes, letting you choose between compatibility and stronger encryption depending on the target reader. `EncryptMetadata` determines whether document metadata (title, author, keywords) is included in the encrypted payload or left readable by search tools. `Permissions` accepts a `PdfPermissions` value that specifies exactly which operations a user-password holder may perform, such as printing at full resolution, filling forms, or extracting content. All six members are settable after construction, so a base configuration can be cloned and adjusted per export without rebuilding from scratch.

```csharp
using IronWord;
using IronWord.Rendering;

var security = new PdfSecurityOptions
{
    UserPassword    = "open123",
    OwnerPassword   = "admin456",
    Algorithm       = PdfEncryptionAlgorithm.AES256,
    EncryptMetadata = true,
    Permissions     = PdfPermissions.PrintHighResolution
};

new WordDocument("report.docx").SaveAsPdf("report.pdf", pdfSecurityOptions: security);
```

The [PDF export how-to](https://ironsoftware.com/csharp/word/how-to/export-pdf/) covers the full export pipeline, and the [getting-started guide](https://ironsoftware.com/csharp/word/get-started/) walks through setting up IronWord in a .NET project.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfSecurityOptions Class - IronWord C# API`
- v2 (human): `PdfSecurityOptions: Password-Protect PDFs in C#`
- v3 (balanced): `PdfSecurityOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure PDF password protection in C# with IronWord's PdfSecurityOptions: set UserPassword, OwnerPassword, Algorithm, Permissions, and EncryptMetadata.`
- v2 (human): `Lock PDF exports in C# using IronWord's PdfSecurityOptions: add open and owner passwords, choose an encryption algorithm, and restrict user permissions.`
- v3 (balanced): `Reference for IronWord's PdfSecurityOptions in C#: set user and owner passwords, pick an encryption algorithm, and control PDF permissions per export.`

---

## Structured data

**TechArticle abstract**

> Configuring password protection and permissions for a PDF export in C# is handled through PdfSecurityOptions in the IronWord.Rendering namespace. Set UserPassword and OwnerPassword to control access levels, choose a PdfEncryptionAlgorithm via Algorithm, toggle metadata encryption with EncryptMetadata, and restrict operations using the PdfPermissions value in Permissions.

**FAQPage entries**

```json
[
  {
    "question": "Where does PdfSecurityOptions live in the IronWord API?",
    "answer": "PdfSecurityOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is passed to the PDF export method to apply password protection and permission restrictions."
  },
  {
    "question": "How do you restrict what a PDF reader can do after export in C#?",
    "answer": "Assign a PdfPermissions value to the Permissions property of a PdfSecurityOptions instance before passing it to the export call. Combine this with UserPassword to ensure restrictions are enforced on users who open the file with the user password."
  }
]
```