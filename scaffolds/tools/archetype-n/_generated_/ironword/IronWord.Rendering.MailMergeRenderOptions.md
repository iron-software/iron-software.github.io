<!--
N-Mid (6 members). Frame C. IronWord. Members verified 2026-06-22.
Target: IronWord.Rendering.MailMergeRenderOptions
-->

## Injected overview (Markdown)

Configure every aspect of a mail-merge run by populating a `MailMergeRenderOptions` object and passing it to `MailMergeToPdf` or the other mail-merge methods on IronWord's document API. The record bundles PDF rendering settings, merge field behavior, locale, per-recipient bookmarks, and a timeout into one cohesive parameter so callers keep their merge invocations concise.

Six properties cover the full configuration surface. `Pdf` accepts a `PdfExportOptions` value that governs how each merged copy is rendered to PDF: page size, image quality, compliance level, and related output settings. `MailMerge` takes a `MailMergeOptions` value that controls how template fields are matched and filled for each recipient. `Culture` sets the `CultureInfo` used when formatting dates, numbers, and currency inside merge fields, so a single template can produce locale-correct output for different recipient lists without modifying the document. `RecipientBookmark` is a `Func<object, int, string>` delegate that receives the recipient data object and its zero-based index, returning a bookmark name to insert at the start of each merged section, which makes navigating a combined PDF straightforward. `Timeout` is a nullable `TimeSpan` that caps the total merge operation; leaving it `null` applies no limit, while setting it protects long-running batch jobs from hanging indefinitely.

```csharp
using IronWord.Rendering;
using System.Globalization;

var options = new MailMergeRenderOptions
{
    Culture = new CultureInfo("en-GB"),
    RecipientBookmark = (data, index) => $"recipient_{index}",
    Timeout = TimeSpan.FromMinutes(2)
};
```

The [mail-merge how-to](https://ironsoftware.com/csharp/word/how-to/mail-merge/) walks through template preparation and recipient data, and the [PDF export guide](https://ironsoftware.com/csharp/word/how-to/export-pdf/) details the `PdfExportOptions` settings available through the `Pdf` property.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `MailMergeRenderOptions Class - IronWord C# API`
- v2 (human): `MailMergeRenderOptions: Configure Mail Merge in C#`
- v3 (balanced): `MailMergeRenderOptions Class | IronWord C# API`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure IronWord mail-merge PDF output in C# with MailMergeRenderOptions: set PdfExportOptions, Culture, RecipientBookmark, and Timeout per run.`
- v2 (human): `Control every mail-merge run in C# with IronWord's MailMergeRenderOptions: PDF settings, locale, per-recipient bookmarks, and operation timeout.`
- v3 (balanced): `Reference for IronWord's MailMergeRenderOptions in C#: configure PDF export, merge field culture, recipient bookmarks, and timeout for batch merges.`

---

## Structured data

**TechArticle abstract**

> Passing a populated MailMergeRenderOptions to IronWord's mail-merge methods controls how each recipient copy is rendered and assembled. The Pdf property supplies PdfExportOptions for output fidelity, MailMerge supplies MailMergeOptions for field matching, Culture sets the locale for date and number formatting, RecipientBookmark provides a delegate that names each merged section, and Timeout caps the total operation duration.

**FAQPage entries**

```json
[
  {
    "question": "Where does MailMergeRenderOptions live in the IronWord API?",
    "answer": "MailMergeRenderOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is passed directly to mail-merge methods such as MailMergeToPdf to configure PDF output, culture, bookmarks, and timeout for each run."
  },
  {
    "question": "How do you assign a unique bookmark to each merged recipient in C#?",
    "answer": "Set the RecipientBookmark property on MailMergeRenderOptions to a Func<object, int, string> delegate. The delegate receives the recipient data object and its zero-based index and returns the bookmark name to insert at the start of that recipient's section in the output PDF."
  }
]
```