<!--
N-Full (class, 15 members). Frame: task-gerund lead / when-fronted abstract. IronPDF.
InkAnnotation constructor, Strokes, Color, StrokeWidth, Hidden, PageIndex, Contents, Title verified from PAGE FACTS 2026-06-22.
Target: IronPdf.Annotations.InkAnnotation
-->

## Injected overview (Markdown)

Capturing a freehand signature or hand-drawn mark on a PDF page is what `InkAnnotation` is built for. Construct one with a list of strokes, each stroke being a sequence of `PointF` points, and IronPDF renders the connected path directly onto the target page. The result participates in the same annotation layer as [`TextAnnotation`](https://ironpdf.com/how-to/pdf-annotations/) and `LinkAnnotation`, so it can be enumerated, modified, or removed through the document's `Annotations` collection.

The constructor signature is:

```
InkAnnotation(int pageIndex, IReadOnlyList<IReadOnlyList<PointF>> strokes, Color color = null, float strokeWidth = 1F, bool hidden = false)
```

`strokes` is the core data: a read-only list of paths, where each path is itself a read-only list of `PointF` values in page-space coordinates. After construction the `Strokes` property exposes the same data for inspection. `Color` and `StrokeWidth` control the visual appearance and can be reassigned after construction. Setting `Hidden` to `true` embeds the annotation in the file without displaying it, which is useful for programmatic workflows that mark a document internally before a later processing step reveals it.

The remaining properties mirror the common annotation contract. `PageIndex` identifies the zero-based page. `Rectangle`, `X`, `Y`, `Width`, and `Height` describe the bounding box that PDF viewers use for hit-testing and display. `Contents` stores a plain-text note attached to the annotation, and `Title` holds the author label shown in annotation panels. `AnnotationIndex` reflects the position of this annotation within the page's annotation array once it has been added to the document. `ToString()` returns a human-readable summary useful for logging and debugging.

A typical signature-capture workflow builds one or more strokes from pointer or touch input, constructs an `InkAnnotation`, and appends it to the rendered PDF:

```csharp
using IronPdf;
using IronPdf.Annotations;
using System.Collections.Generic;
using System.Drawing;

using var pdf = PdfDocument.FromFile("contract.pdf");

var strokes = new List<List<PointF>>
{
    new() { new PointF(80, 120), new PointF(110, 160), new PointF(140, 120) },
    new() { new PointF(150, 130), new PointF(170, 155) }
};

var ink = new InkAnnotation(
    pageIndex: 0,
    strokes: strokes,
    color: Color.DarkBlue,
    strokeWidth: 2.5f);

ink.Title    = "Signer";
ink.Contents = "Approved 2024-07-01";

pdf.Annotations.Add(ink);
pdf.SaveAs("contract-signed.pdf");
```

Multiple strokes let a single `InkAnnotation` represent a complete cursive signature drawn in separate pen lifts, rather than requiring one annotation per stroke. For guidance on listing, editing, and removing annotations see the [PDF annotations how-to](https://ironpdf.com/how-to/pdf-annotations/), and for broader rendering options visit the [IronPDF documentation hub](https://ironpdf.com/docs/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `InkAnnotation Class - IronPDF C# API Reference`
- v2 (human): `InkAnnotation: Freehand Ink Annotations in C#`
- v3 (balanced): `InkAnnotation Class | IronPDF C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Add freehand ink annotations to PDFs in C# with IronPDF InkAnnotation. Define strokes as PointF lists, set color and width, then add to Annotations.`
- v2 (human): `Draw signatures and freehand marks on PDF pages in C# using IronPDF's InkAnnotation class, with multi-stroke support, color, and stroke-width control.`
- v3 (balanced): `Reference for IronPDF InkAnnotation in C#: create freehand ink annotations from PointF strokes, control color and width, and add them to any PDF page.`

---

## Structured data

**TechArticle abstract**

> When a C# application needs to embed a freehand signature or hand-drawn mark in a PDF, InkAnnotation in the IronPdf.Annotations namespace provides the right handle. Construct it with a page index, a list of PointF stroke paths, an optional Color, and an optional strokeWidth, then add it to the document's Annotations collection. Properties such as Color, StrokeWidth, Hidden, Contents, and Title can be adjusted after construction. The read-only Strokes property preserves the original path data, and ToString returns a diagnostic summary.

**FAQPage entries**

```json
[
  {
    "question": "Where does InkAnnotation live in the IronPDF API?",
    "answer": "InkAnnotation is a class in the IronPdf.Annotations namespace, shipped in IronPdf.dll. It derives from PdfClientAccessor and sits alongside TextAnnotation and LinkAnnotation in the annotation layer."
  },
  {
    "question": "How do you add a freehand ink annotation to a PDF page in C#?",
    "answer": "Construct an InkAnnotation with a zero-based pageIndex and a list of PointF stroke lists, optionally supplying a Color and strokeWidth. Then call pdf.Annotations.Add(ink) and save the document. The Strokes property holds the path data for later inspection."
  },
  {
    "question": "Can one InkAnnotation represent a multi-stroke signature?",
    "answer": "Yes. The strokes parameter accepts an IReadOnlyList<IReadOnlyList<PointF>>, so each inner list is one pen-down-to-pen-up path. Passing multiple inner lists lets a single InkAnnotation capture a complete cursive signature drawn in separate strokes."
  },
  {
    "question": "How do you hide an ink annotation without removing it from the PDF?",
    "answer": "Set the Hidden property to true, either in the constructor or after construction. The annotation is stored in the PDF's annotation array but is not rendered visibly, making it available for programmatic processing without appearing to end users."
  }
]
```