<!--
N-Mid (5 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.PdfSignatureRectangle.html
-->

## Injected overview (Markdown)

Precise placement of a visible signature on a PDF export starts with `PdfSignatureRectangle`, a record that pins the signature box to an exact position and size on the page. All four dimensions are expressed in points (1/72 inch), measured from the top-left corner, so coordinates map directly to standard PDF coordinate conventions.

Construct the rectangle with the four-argument constructor: `new PdfSignatureRectangle(x, y, width, height)`. `X` and `Y` set the horizontal and vertical offset from the top-left corner of the page, while `Width` and `Height` define the bounding box of the visible signature field. All four properties carry public getters and setters, so you can adjust any dimension after construction without rebuilding the object. A typical signature box for a letter-sized page might sit near the bottom-right quadrant, for example at roughly 400 pt across and 680 pt down, with a box 150 pt wide and 50 pt tall.

```csharp
using IronWord.Rendering;

var signatureRect = new PdfSignatureRectangle(x: 400, y: 680, width: 150, height: 50);
signatureRect.Width = 180; // widen after construction if needed
```

The [PDF export how-to](https://ironsoftware.com/csharp/word/how-to/export-pdf/) covers rendering Word documents to PDF, and the [digital signatures example](https://ironsoftware.com/csharp/word/examples/digital-signature/) shows how a `PdfSignatureRectangle` fits into a complete signing workflow.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfSignatureRectangle Class - IronWord C# API`
- v2 (human): `PdfSignatureRectangle: Place PDF Signatures in C#`
- v3 (balanced): `PdfSignatureRectangle Class | IronWord C# API`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Define a visible PDF signature box in C# with IronWord's PdfSignatureRectangle: set X, Y, Width, and Height in points from the page's top-left corner.`
- v2 (human): `Position and size a visible signature field on a PDF in C# using IronWord's PdfSignatureRectangle, with coordinates in points from the top-left corner.`
- v3 (balanced): `Reference for IronWord's PdfSignatureRectangle in C#: specify X, Y, Width, and Height in points to place a visible signature box on a PDF export.`

---

## Structured data

**TechArticle abstract**

> Precise placement of a visible PDF signature field is handled through PdfSignatureRectangle in IronWord's Rendering namespace. Pass x, y, width, and height in points to the constructor, or set the X, Y, Width, and Height properties individually after construction, to define exactly where and how large the signature box appears on the exported page.

**FAQPage entries**

```json
[
  {
    "question": "Where does PdfSignatureRectangle live in the IronWord API?",
    "answer": "PdfSignatureRectangle is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from ValueType and holds the four point-unit dimensions that position a visible signature box on a PDF page."
  },
  {
    "question": "How do you set the position and size of a PDF signature box in C#?",
    "answer": "Construct a PdfSignatureRectangle with PdfSignatureRectangle(x, y, width, height), where all values are in points (1/72 inch) measured from the top-left corner of the page. The X, Y, Width, and Height properties can also be adjusted individually after construction."
  }
]
```