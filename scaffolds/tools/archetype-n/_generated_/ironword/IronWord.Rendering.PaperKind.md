<!--
N-Lite/enum. Members verified: A0, A1, A2, A3, A4, A5, A6, B4, B4Jis, B5, B5Jis, Envelope10, EnvelopeC5, EnvelopeDL, Executive, Folio, Ledger, Legal, Letter, Statement, Tabloid, value__.
Target: IronWord.Rendering.PaperKind
-->

## Injected overview (Markdown)

Pass `PaperKind` to `Paper(PaperKind)` to set the page size of a Word document. `Letter` and `A4` cover the most common office scenarios; `Legal`, `Ledger`, and `Tabloid` serve larger formats; `A0` through `A6` and `B4`/`B5` (plus their JIS variants `B4Jis` and `B5Jis`) address international publishing; and `Envelope10`, `EnvelopeC5`, and `EnvelopeDL` target mailing layouts. `Executive`, `Folio`, and `Statement` round out North American specialty sizes. See the [IronWord docs](https://ironsoftware.com/csharp/word/docs/) for page-layout guidance.

```csharp
var paper = new Paper(PaperKind.A4);
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PaperKind Enum - IronWord C# API Reference`
- v2 (human): `PaperKind: Set Word Page Size in C#`
- v3 (balanced): `PaperKind Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Select standard paper sizes in C# with the IronWord PaperKind enum: Letter, A4, Legal, Ledger, envelope formats, and more via Paper(PaperKind).`
- v2 (human): `Choose page size for Word documents in C# using IronWord's PaperKind enum: A4, Letter, Legal, Tabloid, envelope types, and international formats.`
- v3 (balanced): `Reference for the IronWord PaperKind enum in C#: A4, Letter, Legal, Ledger, envelope sizes, and JIS variants passed to Paper(PaperKind).`

---

## Structured data

**TechArticle abstract**

> Use PaperKind in IronWord.Rendering to specify the page size passed to Paper(PaperKind). Letter and A4 are the everyday choices; Legal, Ledger, and Tabloid serve larger layouts; A0 through A6 and B4/B5 with JIS variants cover international publishing; and Envelope10, EnvelopeC5, and EnvelopeDL support mailing formats.