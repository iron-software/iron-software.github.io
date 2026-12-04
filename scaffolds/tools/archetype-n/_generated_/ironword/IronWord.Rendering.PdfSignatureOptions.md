<!--
N-Full (class, 17 members). Frame B (identity-by-role). IronWord.
PdfSignatureOptions members verified from PAGE FACTS 2026-06-22.
Target: IronWord.Rendering.PdfSignatureOptions API reference page.
-->

## Injected overview (Markdown)

Embedding a cryptographic signature in a PDF export is the job of `PdfSignatureOptions`, a configuration record attached to `PdfExportOptions.Signature` before calling `WordRenderer.ToPdf`. The signature produced is a PAdES baseline signature with SubFilter `/ETSI.CAdES.detached`, placed in a named signature field and covering the entire file. It is compatible with PDF/A-1 through PDF/A-4, PDF/UA, encrypted documents, and linearized output.

Construct the object with `new PdfSignatureOptions(certificate)`, supplying an `X509Certificate2` loaded from a PFX file or the system certificate store. The parameterless constructor `new PdfSignatureOptions()` is available when the certificate is assigned later through the `Certificate` property. Chain any of the 17 configurable properties to describe the signature fully before passing the options object to the renderer.

**Identity and appearance properties**

- `Certificate` / `AdditionalCertificates`: the signing certificate and any intermediate certificates needed to build the chain.
- `SignerName`, `Reason`, `Location`, `ContactInfo`: metadata embedded in the signature dictionary and visible in PDF readers.
- `Visible`, `PageNumber`, `Rectangle`: control whether a visual signature widget appears, which page hosts it, and its bounding box as a `PdfSignatureRectangle`.
- `FieldName`: the name of the AcroForm signature field written into the document.

**Algorithm and timestamp properties**

- `HashAlgorithm`: a `HashAlgorithmName` value (for example `SHA256`) used when computing the message digest.
- `Level`: a `PdfSignatureLevel` that selects the PAdES conformance tier, from baseline B through LTA.
- `TimestampUrl`, `TimestampTimeout`: the RFC 3161 timestamp authority endpoint and the maximum wait before the request is abandoned.
- `SigningTime`: a nullable `DateTimeOffset` stamped into the signature. When combined with `Deterministic` mode on the export options, fixing this value makes everything except the signature bytes and timestamp byte-identical across runs, which is useful for regression testing.

```csharp
using System.Security.Cryptography.X509Certificates;
using IronWord;
using IronWord.Rendering;

var cert = new X509Certificate2("signer.pfx", "p@ssw0rd");

var sigOptions = new PdfSignatureOptions(cert)
{
    Reason       = "Approved",
    Location     = "London",
    ContactInfo  = "legal@example.com",
    Visible      = true,
    PageNumber   = 1,
    TimestampUrl = "https://freetsa.org/tsr"
};

var exportOptions = new PdfExportOptions { Signature = sigOptions };
new WordRenderer().ToPdf("contract.docx", "contract-signed.pdf", exportOptions);
```

The [PDF export how-to](https://ironsoftware.com/csharp/word/how-to/export-pdf/) covers the full export pipeline. The [digital signature example](https://ironsoftware.com/csharp/word/examples/pdf-digital-signature/) walks through certificate loading and visible signature placement. The [PDF/A compliance how-to](https://ironsoftware.com/csharp/word/how-to/pdf-a-compliance/) explains how signatures interact with archival conformance levels. The [IronWord get-started guide](https://ironsoftware.com/csharp/word/get-started/) covers installation and licensing prerequisites.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfSignatureOptions Class - IronWord C# API`
- v2 (human): `PdfSignatureOptions: Sign PDFs in C# with IronWord`
- v3 (balanced): `PdfSignatureOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure PAdES digital signatures in C# with IronWord PdfSignatureOptions: set certificate, reason, timestamp URL, and visible widget before exporting to PDF.`
- v2 (human): `Add cryptographic PDF signatures in C# with IronWord. PdfSignatureOptions controls the certificate, appearance, hash algorithm, and RFC 3161 timestamp.`
- v3 (balanced): `Reference for IronWord PdfSignatureOptions in C#: configure PAdES signatures with certificate, reason, location, timestamp, and visible widget properties.`

---

## Structured data

**TechArticle abstract**

> Embedding a cryptographic signature in a PDF export is handled by the IronWord PdfSignatureOptions class in the IronWord.Rendering namespace. Attach an instance to PdfExportOptions.Signature and pass it to WordRenderer.ToPdf to produce a PAdES baseline signature covering the whole file. Properties group into identity and appearance (Certificate, SignerName, Reason, Location, Visible, Rectangle) and algorithm and timestamp (HashAlgorithm, Level, TimestampUrl, SigningTime). The class is compatible with PDF/A-1 through PDF/A-4, PDF/UA, encryption, and linearized output.

**FAQPage entries**

```json
[
  {
    "question": "Where does PdfSignatureOptions live in the IronWord API?",
    "answer": "PdfSignatureOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is consumed by assigning it to PdfExportOptions.Signature before calling WordRenderer.ToPdf."
  },
  {
    "question": "How do you add a visible digital signature to a PDF in C#?",
    "answer": "Construct a PdfSignatureOptions with an X509Certificate2, set Visible to true, choose a PageNumber, and optionally set a Rectangle to position the widget. Assign the instance to PdfExportOptions.Signature and pass those options to WordRenderer.ToPdf."
  },
  {
    "question": "How do you add an RFC 3161 timestamp to the PDF signature?",
    "answer": "Set the TimestampUrl property to the URL of a trusted timestamp authority and, if needed, adjust TimestampTimeout. IronWord contacts the authority during export and embeds the timestamp token in the PAdES signature."
  },
  {
    "question": "Does PdfSignatureOptions work with PDF/A and encrypted documents?",
    "answer": "Yes. PdfSignatureOptions is compatible with PDF/A-1, PDF/A-2, PDF/A-3, PDF/A-4, PDF/UA, encrypted documents, and linearized output. Set the Level property to the required PdfSignatureLevel conformance tier when targeting archival formats."
  }
]
```