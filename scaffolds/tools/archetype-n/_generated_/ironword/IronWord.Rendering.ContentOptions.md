<!--
N-Full (class, 8 members). Frame B (identity-by-role). IronWord.
ContentOptions members verified from PAGE FACTS 2026-06-22.
Target: IronWord.Rendering.ContentOptions
-->

## Injected overview (Markdown)

Fine-grained control over which parts of a Word document appear in rendered output belongs to `ContentOptions`, a configuration record passed to IronWord's rendering pipeline. Before a document is exported to PDF, image, or another format, a `ContentOptions` instance tells the engine which comments to include, how to display tracked revisions, whether hidden text surfaces, how dynamic fields are evaluated, and what locale and timestamp to use during that evaluation.

Construct one with `new ContentOptions()` and set only the properties that differ from the defaults. The eight properties divide into two functional areas:

**Content visibility:** `ShowHiddenText` surfaces text marked hidden in the source document. `Comments` accepts a `CommentRendering` value that controls whether comments appear as margin annotations, inline, or not at all. `Revisions` accepts a `RevisionView` value that selects which tracked-change state is rendered, such as the accepted, rejected, or original view.

**Field and locale behavior:** `UpdateFields` accepts a `FieldUpdateMode` value that determines whether dynamic fields like `DATE`, `PAGE`, or mail-merge references are recalculated before rendering. `Now` supplies a `Nullable<DateTime>` that pins the timestamp used when date fields are updated, which is essential for deterministic output in tests or scheduled jobs. `Culture` supplies a `CultureInfo` that governs number formatting, date patterns, and other locale-sensitive field results. `FileName` provides the file name string that `FILENAME` fields resolve to when the document has not been saved to disk.

Together these properties let a rendering call produce output that matches a specific review state, locale, and point in time, without modifying the underlying document object model.

```csharp
using IronWord;
using IronWord.Rendering;
using System;
using System.Globalization;

using var doc = new WordDocument("report.docx");

var options = new ContentOptions
{
    ShowHiddenText   = false,
    Comments         = CommentRendering.Hidden,
    Revisions        = RevisionView.Final,
    UpdateFields     = FieldUpdateMode.Update,
    Now              = new DateTime(2025, 1, 1, 0, 0, 0, DateTimeKind.Utc),
    Culture          = new CultureInfo("en-US"),
    FileName         = "report.docx"
};

doc.RenderToPdf("report-final.pdf", options);
```

Explore related guidance in the [IronWord documentation](https://ironsoftware.com/csharp/word/docs/), the [rendering how-to](https://ironsoftware.com/csharp/word/how-to/render-word-document/), the [tracked changes example](https://ironsoftware.com/csharp/word/examples/track-changes/), and the [field update example](https://ironsoftware.com/csharp/word/examples/update-fields/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `ContentOptions Class - IronWord C# API Reference`
- v2 (human): `ContentOptions: Control Word Rendering in C#`
- v3 (balanced): `ContentOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure Word document rendering in C# with IronWord ContentOptions: control comments, revisions, hidden text, fields, locale, and timestamp per export.`
- v2 (human): `Use IronWord ContentOptions in C# to choose which comments, revisions, and fields appear when rendering a Word document to PDF or image.`
- v3 (balanced): `Reference for IronWord ContentOptions in C#: set Comments, Revisions, UpdateFields, Culture, and Now to control each Word document rendering call.`

---

## Structured data

**TechArticle abstract**

> Fine-grained control over which parts of a Word document appear in rendered output belongs to the IronWord ContentOptions class in the IronWord.Rendering namespace. Construct one with new ContentOptions(), then set Comments (CommentRendering), Revisions (RevisionView), ShowHiddenText, UpdateFields (FieldUpdateMode), Now (Nullable DateTime), Culture (CultureInfo), and FileName to govern exactly what the rendering engine produces. Pinning Now and Culture makes output deterministic across environments and scheduled jobs.

**FAQPage entries**

```json
[
  {
    "question": "Where does ContentOptions live in the IronWord API?",
    "answer": "ContentOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is constructed with new ContentOptions() before being passed to a rendering call."
  },
  {
    "question": "How do you pin the date used in Word field rendering with IronWord?",
    "answer": "Set the Now property on a ContentOptions instance to a Nullable<DateTime> value before passing the options to the rendering method. The engine uses that timestamp when evaluating DATE and similar fields, producing consistent output regardless of when the call runs."
  },
  {
    "question": "How do you control whether tracked revisions appear in rendered output?",
    "answer": "Assign a RevisionView value to the Revisions property of ContentOptions. This selects which revision state, such as the final accepted view or the original pre-edit view, the rendering engine uses when producing the output document or image."
  },
  {
    "question": "How do you hide comments when exporting a Word document to PDF in C#?",
    "answer": "Set the Comments property on a ContentOptions instance to CommentRendering.Hidden and pass that instance to the rendering call. The exported PDF will omit all comment annotations from the source document."
  }
]
```