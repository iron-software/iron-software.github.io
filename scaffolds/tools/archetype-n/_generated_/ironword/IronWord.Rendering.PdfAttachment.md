<!--
N-Mid (6 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.PdfAttachment.html
-->

## Injected overview (Markdown)

Embed a file inside a PDF export by constructing a `PdfAttachment` and passing it to IronWord's PDF rendering pipeline. The record carries the binary payload, the file name, the MIME type, and the attachment relationship that PDF readers and e-invoice validators use to classify the embedded content.

The constructor `PdfAttachment(string fileName, byte[] data, string mimeType)` accepts the file name, raw bytes, and an optional MIME type that defaults to `"application/octet-stream"`. Once constructed, `FileName` and `Data` expose those values as read-only properties. `MimeType` and `Description` are settable after construction, so you can adjust them before passing the object downstream without rebuilding it. `Relationship` is the property that matters most for structured e-invoicing formats: setting it to `"Alternative"` or `"Data"` satisfies the PDF/A-3 conformance requirements used by ZUGFeRD and Factur-X workflows, where the XML invoice file must be declared with the correct relationship string for validators to accept the document.

```csharp
var xmlBytes = File.ReadAllBytes("invoice.xml");
var attachment = new PdfAttachment("invoice.xml", xmlBytes, "application/xml")
{
    Relationship = "Alternative",
    Description  = "ZUGFeRD invoice data"
};
```

The [PDF export how-to](https://ironsoftware.com/csharp/word/how-to/export-pdf/) covers rendering options, and the [getting started guide](https://ironsoftware.com/csharp/word/get-started/) walks through the initial IronWord setup.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfAttachment Class - IronWord C# API Reference`
- v2 (human): `PdfAttachment: Embed Files in PDF Exports in C#`
- v3 (balanced): `PdfAttachment Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Embed files in PDF exports with the IronWord PdfAttachment class in C#: set FileName, Data, MimeType, Relationship, and Description for PDF/A-3 e-invoices.`
- v2 (human): `Use PdfAttachment in IronWord to embed XML or other files in a PDF export, with full control over MIME type, relationship, and description in C#.`
- v3 (balanced): `Reference for IronWord PdfAttachment in C#: embed files in PDF exports, set Relationship for ZUGFeRD or Factur-X, and configure MimeType and Description.`

---

## Structured data

**TechArticle abstract**

> Embedding a file in a PDF export in C# with IronWord starts with constructing a PdfAttachment, supplying the file name, binary data, and MIME type. The Relationship property controls how PDF/A-3 readers classify the attachment, with values such as "Alternative" or "Data" required for ZUGFeRD and Factur-X e-invoice conformance. MimeType and Description are mutable after construction, while FileName and Data are read-only.

**FAQPage entries**

```json
[
  {
    "question": "Where does PdfAttachment live in the IronWord API?",
    "answer": "PdfAttachment is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and represents a single file embedded in a PDF export, identified by its FileName, Data, MimeType, Relationship, and Description properties."
  },
  {
    "question": "How do you configure a PdfAttachment for a ZUGFeRD or Factur-X e-invoice in C#?",
    "answer": "Construct a PdfAttachment with the XML invoice bytes and set Relationship to \"Alternative\" or \"Data\" to satisfy PDF/A-3 conformance requirements. Set MimeType to \"application/xml\" and provide a human-readable Description to help PDF readers identify the embedded file."
  }
]
```