<!--
N-Mid (3 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.RenderProgress.html
-->

## Injected overview (Markdown)

Track how far a document conversion has advanced by reading the three properties on a `RenderProgress` record: `PagesDone`, `TotalPages`, and `Stage`. During a long conversion, IronWord surfaces one of these objects at regular intervals so a progress bar, log entry, or cancellation check can react to real-time state rather than waiting for the operation to finish.

`PagesDone` gives the count of pages that have completed rendering so far, while `TotalPages` holds the total page count for the document. Dividing the two produces a straightforward completion ratio suitable for any percentage display. `Stage` carries a human-readable label describing the current phase of the pipeline, such as layout or export, which is useful when logging detailed diagnostics or surfacing status text in a UI.

Because `RenderProgress` is a read-only snapshot, each callback invocation delivers a fresh object reflecting the state at that moment. There is no need to copy or lock properties before reading them. The pattern fits naturally with a lambda passed to a conversion method, keeping progress-handling code close to the call site.

```csharp
using IronWord;

var doc = new WordDocument("report.docx");
doc.ConvertToPdf("report.pdf", progress =>
{
    Console.WriteLine($"{progress.Stage}: {progress.PagesDone}/{progress.TotalPages}");
});
```

For a broader look at conversion options, see the [IronWord docs](https://ironsoftware.com/csharp/word/docs/) and the [convert Word to PDF how-to](https://ironsoftware.com/csharp/word/how-to/convert-word-to-pdf/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `RenderProgress Class - IronWord C# API Reference`
- v2 (human): `RenderProgress: Track Conversion Progress in C#`
- v3 (balanced): `RenderProgress Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Track Word document conversion progress in C# with IronWord's RenderProgress class: read PagesDone, TotalPages, and Stage during rendering.`
- v2 (human): `Monitor live conversion progress in C# with IronWord's RenderProgress: check pages done, total pages, and the current pipeline stage.`
- v3 (balanced): `Reference for IronWord's RenderProgress class in C#: read PagesDone, TotalPages, and Stage to track document conversion in real time.`

---

## Structured data

**TechArticle abstract**

> Monitor document conversion progress in C# with IronWord's RenderProgress class in the IronWord.Rendering namespace. Each callback delivers a snapshot with PagesDone (pages completed so far), TotalPages (full document page count), and Stage (a label for the current pipeline phase), enabling progress bars, logs, and cancellation checks during long conversions.

**FAQPage entries**

```json
[
  {
    "question": "Where does RenderProgress live in the IronWord API?",
    "answer": "RenderProgress is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is delivered as a callback argument during document conversion operations."
  },
  {
    "question": "How do you calculate a completion percentage from RenderProgress?",
    "answer": "Divide PagesDone by TotalPages on the RenderProgress object received in the progress callback. Both are int properties, so cast one to double or decimal before dividing to get a fractional result suitable for a percentage display."
  }
]
```