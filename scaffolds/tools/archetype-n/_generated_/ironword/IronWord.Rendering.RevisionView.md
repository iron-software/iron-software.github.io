<!--
N-Lite/enum. Members verified: Final, Markup, MarkupWithBalloons, Original, value__.
Target: IronWord.Rendering.RevisionView
-->

## Injected overview (Markdown)

`RevisionView` controls how tracked changes appear when rendering a Word document, set wherever IronWord accepts a revision display mode. `Final` shows the document as it would look with all changes accepted, making it the cleanest output for readers. `Markup` overlays inline revision marks, `MarkupWithBalloons` adds margin balloons for comments and formatting changes, and `Original` restores the pre-edit state. See the [IronWord docs](https://ironsoftware.com/csharp/word/docs/) for tracked-change rendering options.

```csharp
doc.RevisionView = RevisionView.Final;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `RevisionView Enum - IronWord C# API Reference`
- v2 (human): `RevisionView: Control Track-Changes Display in C#`
- v3 (balanced): `RevisionView Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Control tracked-change rendering in C# with the IronWord RevisionView enum: Final, Markup, MarkupWithBalloons, and Original display modes.`
- v2 (human): `Choose how IronWord shows tracked changes in C# using RevisionView: clean Final output, inline Markup, balloon annotations, or Original text.`
- v3 (balanced): `Reference for the IronWord RevisionView enum in C#: Final, Markup, MarkupWithBalloons, and Original modes for tracked-change rendering.`

---

## Structured data

**TechArticle abstract**

> Use RevisionView in IronWord to control how tracked changes are displayed when rendering a Word document. Final shows the document with all revisions accepted, Markup overlays inline revision marks, MarkupWithBalloons adds margin balloons, and Original restores the pre-edit state.