<!--
N-Lite/enum. Members verified: Aes128, Aes256, value__.
Target: IronWord.Rendering.PdfEncryptionAlgorithm
-->

## Injected overview (Markdown)

`PdfEncryptionAlgorithm` controls the cipher strength applied when exporting a protected PDF from IronWord, set alongside a password in the PDF rendering options. `Aes128` uses 128-bit AES encryption, suitable for broad compatibility, while `Aes256` applies 256-bit AES for stronger protection on modern readers. See the [IronWord PDF export documentation](https://ironsoftware.com/csharp/word/how-to/export-pdf/) for full usage.

```csharp
pdfSaveOptions.EncryptionAlgorithm = PdfEncryptionAlgorithm.Aes256;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfEncryptionAlgorithm Enum - IronWord C# API`
- v2 (human): `PdfEncryptionAlgorithm: PDF Cipher Choice in C#`
- v3 (balanced): `PdfEncryptionAlgorithm Enum | IronWord C# API`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Choose PDF encryption strength in C# with IronWord's PdfEncryptionAlgorithm enum: Aes128 for compatibility or Aes256 for stronger protection.`
- v2 (human): `Set AES-128 or AES-256 encryption on exported PDFs in C# using IronWord's PdfEncryptionAlgorithm enum in the IronWord.Rendering namespace.`
- v3 (balanced): `Reference for IronWord's PdfEncryptionAlgorithm enum in C#: select Aes128 or Aes256 cipher strength for password-protected PDF exports.`

---

## Structured data

**TechArticle abstract**

> Select the AES cipher strength for password-protected PDF exports in IronWord using PdfEncryptionAlgorithm, found in the IronWord.Rendering namespace in IronWord.dll. Aes128 offers broad reader compatibility, while Aes256 provides stronger encryption for modern PDF viewers.