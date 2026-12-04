<!--
N-Full (class, 7 members). Frame B (identity-by-role). IronWord.
LayoutLine members verified: Baseline, BodyParagraphIndex, Height, Text, Width, X, Y.
Target: IronWord.Rendering.LayoutLine
-->

## Injected overview (Markdown)

A precise, read-only record of a single rendered text line, `LayoutLine` gives you every geometric and textual detail needed to map document content onto a canvas, a PDF overlay, or a custom annotation layer. After IronWord lays out a document, each line of body text is represented as a `LayoutLine` carrying its decoded string, its position, its dimensions, and its baseline offset, so you can work with rendered output at line-level granularity rather than at the raw paragraph level.

**Geometry and content at a glance**

The seven properties divide naturally into three groups:

- Position: `X` and `Y` give the top-left origin of the line in document units, locating it precisely within the page coordinate system.
- Size: `Width` and `Height` describe the bounding rectangle of the line, which you use to draw highlight boxes, detect overlaps, or compute line spacing.
- Typography: `Baseline` is the vertical offset from `Y` to the text baseline, essential for aligning custom glyphs or underlines with the rendered characters.
- Content and source: `Text` is the decoded string for the line, and `BodyParagraphIndex` identifies which body paragraph in the document the line belongs to, letting you correlate layout output back to the source structure.

Because all properties are read-only, `LayoutLine` is a pure observation record. You consume it from the layout engine's output; you do not construct one directly.

**Working with layout lines**

A common task is scanning every rendered line to find those that belong to a specific paragraph, then computing a highlight rectangle from `X`, `Y`, `Width`, and `Height`. The `Baseline` property is equally useful when you want to draw a custom underline that sits exactly where the font renderer places it, rather than at an arbitrary offset below `Y`.

```csharp
using IronWord;
using IronWord.Rendering;

using var doc = new WordDocument("report.docx");
foreach (LayoutLine line in doc.GetLayoutLines())
{
    if (line.BodyParagraphIndex == 2)
        Console.WriteLine(
            $"Para 2 | '{line.Text}' at ({line.X:F1}, {line.Y:F1}) " +
            $"size {line.Width:F1}x{line.Height:F1} baseline+{line.Baseline:F1}");
}
```

`BodyParagraphIndex` makes it straightforward to group lines by paragraph, and the geometry properties give you everything required to build a bounding box per paragraph in a single pass.

Explore related capabilities through the [IronWord documentation hub](https://ironsoftware.com/csharp/word/docs/), the [rendering how-to guide](https://ironsoftware.com/csharp/word/how-to/render-word-document/), the [text extraction examples](https://ironsoftware.com/csharp/word/examples/extract-text/), and the [get-started guide](https://ironsoftware.com/csharp/word/get-started/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `LayoutLine Class - IronWord C# API Reference`
- v2 (human): `LayoutLine: Rendered Line Data in C# IronWord`
- v3 (balanced): `LayoutLine Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Use the IronWord LayoutLine class in C# to read rendered text line geometry: X, Y, Width, Height, Baseline, Text, and BodyParagraphIndex per line.`
- v2 (human): `Inspect every rendered text line in C# with IronWord LayoutLine: position, size, baseline, decoded text, and source paragraph index, all in one record.`
- v3 (balanced): `Reference for IronWord LayoutLine in C#: access X, Y, Width, Height, Baseline, Text, and BodyParagraphIndex for each laid-out text line.`

---

## Structured data

**TechArticle abstract**

> Precise line-level rendering data for a Word document is available through the IronWord LayoutLine class in the IronWord.Rendering namespace, shipped in IronWord.dll. Each instance exposes the line's position (X, Y), bounding size (Width, Height), typographic Baseline offset, decoded Text content, and the BodyParagraphIndex that links the line back to its source paragraph. All properties are read-only; LayoutLine is a pure observation record produced by the layout engine, not constructed directly by application code.

**FAQPage entries**

```json
[
  {
    "question": "Where does LayoutLine live in the IronWord API?",
    "answer": "LayoutLine is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from System.Object and is a read-only record produced by IronWord's layout engine; you do not construct it directly."
  },
  {
    "question": "What does BodyParagraphIndex tell you on a LayoutLine?",
    "answer": "BodyParagraphIndex is a zero-based integer that identifies which body paragraph in the document the rendered line belongs to. Use it to group LayoutLine instances by paragraph or to correlate layout output back to the source document structure."
  },
  {
    "question": "How do you use LayoutLine geometry to draw a highlight rectangle in C#?",
    "answer": "Read the X and Y properties for the top-left origin, then Width and Height for the bounding rectangle. Combine those four values to define the highlight box. Use Baseline when you need to align a custom underline or annotation with the actual text baseline rather than the top of the line."
  },
  {
    "question": "How does LayoutLine differ from a paragraph or run in IronWord?",
    "answer": "A paragraph or run represents the logical document structure before layout. LayoutLine is a post-layout record that reflects how the text was actually broken into lines and positioned on the page, including pixel-level geometry. One paragraph can produce multiple LayoutLine instances depending on line wrapping."
  }
]
```