<!--
N-Full (class, 17 members). Frame: task-gerund lead / when-fronted abstract.
DeferredPdfSignature members verified from PAGE FACTS 2026-06-22.
Target: IronPdf.Signing.DeferredPdfSignature
-->

## Injected overview (Markdown)

Splitting PDF signing into two phases, so that the private key never has to leave a smart card, HSM, or remote signing service, is exactly what `DeferredPdfSignature` makes possible. The object holds everything produced during the first phase: the reserved signature slot in the PDF, the certificate chain, the hash (or raw data) that the external signer must process, and the timestamp configuration. Once an external party returns the computed signature bytes, calling `Complete` on this object closes the loop and produces the final, signed PDF.

Obtain a `DeferredPdfSignature` by calling `PdfDocument.PrepareForDeferredSigning` with a signature object created through `ForDeferredSigning(X509Certificate2, IEnumerable<X509Certificate2>)`. The resulting instance exposes two properties for the external signer: `HashToSign`, a pre-hashed byte array suitable for signers that accept a digest, and `DataToSign`, the raw bytes for signers that perform their own hashing. `HashAlgorithm` and `TimestampHashAlgorithm` identify which algorithms were used, so the remote service can select the correct signing operation. `SigningCertificate` and `CertificateChain` carry the leaf certificate and its chain, and `SigningTimeUtc` records the moment the placeholder was created.

Because the signing workflow often crosses process or machine boundaries, the object can be serialised with `ToBytes()` and reconstructed later with `FromBytes(byte[])`. Both methods have overloads that accept an `authenticationKey` byte array, which encrypts the serialised state so that the intermediate payload cannot be tampered with in transit. This makes it straightforward to pass the pending signature through a message queue, a browser extension, or a desktop helper that communicates with a smart card reader, then deserialise it on the other side before calling `Complete`.

`Complete` has two overloads: one accepts a raw `byte[]` signature value returned by the external signer, and one accepts an `IExternalSignatureProvider` for a more structured integration. Both return the finished PDF as a `byte[]` ready to save or stream. Timestamp support is built in: set `TimeStampUrl`, `TimeStampUsername`, and `TimeStampPassword` before calling `Complete` to embed an RFC 3161 timestamp alongside the signature.

```csharp
using IronPdf;
using IronPdf.Signing;
using System.Security.Cryptography.X509Certificates;

// Phase 1: prepare the PDF and obtain the deferred signature object.
using var pdf = PdfDocument.FromFile("contract.pdf");
var cert = new X509Certificate2("signer.pfx", "password");
var sig = PdfSignature.ForDeferredSigning(cert, cert.GetCertificateChain());
DeferredPdfSignature deferred = pdf.PrepareForDeferredSigning(sig);

// Serialise for transport to the signing service.
byte[] payload = deferred.ToBytes(authenticationKey: mySecretKey);

// ... send payload to the external signer, receive signatureBytes back ...

// Phase 2: reconstruct and complete.
DeferredPdfSignature restored = DeferredPdfSignature.FromBytes(payload, mySecretKey);
byte[] signedPdf = restored.Complete(signatureBytes);
File.WriteAllBytes("contract_signed.pdf", signedPdf);
```

For background on the full deferred-signing workflow, see the [digital signatures how-to](https://ironpdf.com/how-to/signing/), the [deferred signing guide](https://ironpdf.com/how-to/deferred-signing/), and the [PDF signing examples](https://ironpdf.com/examples/digitally-sign-a-pdf/). The [IronPDF get-started page](https://ironpdf.com/get-started/) covers licensing and installation.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DeferredPdfSignature Class - IronPDF C# API`
- v2 (human): `DeferredPdfSignature: Two-Phase PDF Signing in C#`
- v3 (balanced): `DeferredPdfSignature Class | IronPDF C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Use DeferredPdfSignature in IronPDF to split PDF signing across two phases: send HashToSign to an external signer, then call Complete to finish the PDF.`
- v2 (human): `Implement two-phase PDF signing in C# with DeferredPdfSignature: serialise the pending signature, send the hash to a smart card or service, then complete it.`
- v3 (balanced): `Reference for IronPDF DeferredPdfSignature in C#: prepare a PDF for deferred signing, transport the hash securely, and call Complete to produce the signed file.`

---

## Structured data

**TechArticle abstract**

> Splitting PDF signing into two phases so that a private key stays on a smart card, HSM, or remote service is the purpose of the DeferredPdfSignature class in the IronPdf.Signing namespace. Obtain one from PdfDocument.PrepareForDeferredSigning, send HashToSign or DataToSign to the external signer, then call Complete with the returned signature bytes to produce the finished PDF. ToBytes and FromBytes, with optional authenticationKey encryption, allow the pending state to cross process or network boundaries safely.

**FAQPage entries**

```json
[
  {
    "question": "Where does DeferredPdfSignature live in the IronPDF API?",
    "answer": "DeferredPdfSignature is a class in the IronPdf.Signing namespace, shipped in IronPdf.dll. It derives from Object and is obtained by calling PdfDocument.PrepareForDeferredSigning rather than constructed directly."
  },
  {
    "question": "How do you send the hash to an external signing service and complete the PDF?",
    "answer": "Read the HashToSign property (or DataToSign for signers that hash themselves) from the DeferredPdfSignature, transmit those bytes to the signing service, then pass the returned signature bytes to Complete(byte[]) or Complete(IExternalSignatureProvider) to get the finished PDF as a byte array."
  },
  {
    "question": "How do you safely transport a DeferredPdfSignature across a process or network boundary?",
    "answer": "Call ToBytes(authenticationKey) to serialise and encrypt the object, then reconstruct it on the other side with DeferredPdfSignature.FromBytes(state, authenticationKey). The authenticationKey protects the payload from tampering in transit."
  },
  {
    "question": "How do you add an RFC 3161 timestamp to a deferred signature?",
    "answer": "Set the TimeStampUrl, TimeStampUsername, and TimeStampPassword properties on the DeferredPdfSignature before calling Complete. IronPDF will contact the timestamp authority and embed the token in the finished signature."
  }
]
```