<!--
N-Lite/enum. Members verified: PadesBaselineB, PadesBaselineT, value__.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.PdfSignatureLevel.html
-->

## Injected overview (Markdown)

`PdfSignatureLevel` controls the PAdES (ETSI EN 319 142-1) baseline conformance level applied to a PDF digital signature in IronWord. `PadesBaselineB` is the foundational level, embedding the signature and signer certificate with no timestamp. `PadesBaselineT` extends that with a trusted timestamp token, proving the signature existed at a specific point in time. See [PDF signing in IronWord](https://ironsoftware.com/csharp/word/how-to/pdf-digital-signature/) for a complete walkthrough.

```csharp
doc.SaveAsPdf("signed.pdf", new PdfSignatureOptions { Level = PdfSignatureLevel.PadesBaselineT });
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfSignatureLevel Enum - IronWord C# API`
- v2 (human): `PdfSignatureLevel: PAdES Signing Levels in C#`
- v3 (balanced): `PdfSignatureLevel Enum | IronWord C# Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Set PAdES digital signature levels in C# with IronWord's PdfSignatureLevel enum: PadesBaselineB for basic signing, PadesBaselineT for timestamped signatures.`
- v2 (human): `Choose a PAdES baseline level for PDF signing in C# with IronWord: PadesBaselineB embeds the cert, PadesBaselineT adds a trusted timestamp.`
- v3 (balanced): `Reference for IronWord's PdfSignatureLevel enum in C#: PadesBaselineB and PadesBaselineT for PAdES-compliant PDF digital signatures.`

---

## Structured data

**TechArticle abstract**

> Use PdfSignatureLevel in IronWord to select the PAdES baseline conformance level for PDF digital signatures. PadesBaselineB embeds the signature and signer certificate, while PadesBaselineT extends that with a trusted timestamp token to prove the signature existed at a specific point in time.