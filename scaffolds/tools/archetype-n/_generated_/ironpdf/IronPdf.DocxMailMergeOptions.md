<!--
N-Full (class, 9 members). Frame B (identity-by-role). IronPdf.
DocxMailMergeOptions members verified from PAGE FACTS 2026-06-22.
Target: IronPdf.DocxMailMergeOptions API reference page.
-->

## Injected overview (Markdown)

Fine-grained control over how Word template fields are resolved lives in `DocxMailMergeOptions`, the configuration record passed to `DocxRenderer` when merging data into a `.docx` template. Supply one instance to tune field matching, culture-aware formatting, null handling, region repetition, and rendering timeout before a single byte of output is produced.

`DocxMailMergeOptions` covers the full Word mail-merge contract: `MERGEFIELD` tokens (including their format switches) in the body, headers, and footers are filled exactly as Word itself would fill them. Table regions delimited by `TableStart`/`TableEnd` markers (or the alternative `RangeStart`/`RangeEnd` syntax) repeat once per list item, `DataSet` child row, or `DataTable` row, so a single template can expand into an arbitrarily long document without manual looping.

**Key properties at a glance**

Field matching and cleanup:
- `CaseInsensitiveFieldNames` makes the merge-field lookup ignore letter case, which is useful when template authors and data sources use inconsistent casing.
- `RemoveUnusedFields` strips any `MERGEFIELD` token that received no data value, keeping the rendered output clean.
- `RemoveUnusedRegions` collapses table regions for which no data rows were supplied, preventing blank repeated sections.

Value formatting:
- `Culture` sets the `CultureInfo` used when converting numeric and date values to text, so decimal separators and date formats match the target locale.
- `NullValueReplacement` specifies the literal string written in place of a `null` data value; an empty string is the default.
- `LegacyTextReplacement` switches to a simpler, pre-switch-aware substitution algorithm for templates that predate Word's field-switch syntax.

Output control:
- `RecordBookmark` is a `Func<object, int, string>` delegate that names the bookmark inserted at the start of each merged record, enabling deep-linking or post-processing by record index.
- `Timeout` caps the rendering duration in seconds, preventing runaway merges on unexpectedly large data sets.

```csharp
using IronPdf;
using System.Globalization;

var options = new DocxMailMergeOptions
{
    CaseInsensitiveFieldNames = true,
    Culture                   = new CultureInfo("en-GB"),
    NullValueReplacement      = "(n/a)",
    RemoveUnusedFields        = true,
    RemoveUnusedRegions       = true,
    Timeout                   = 60
};

var renderer = new DocxRenderer();
using PdfDocument pdf = renderer.RenderDocxMailMergeAsPdf(
    "invoice-template.docx",
    records,
    options);

pdf.SaveAs("invoices.pdf");
```

The [get started guide](https://ironpdf.com/get-started/) covers installation and licensing. The [DOCX to PDF how-to](https://ironpdf.com/how-to/docx-to-pdf/) explains template preparation, and the [mail merge example](https://ironpdf.com/examples/docx-mail-merge/) shows end-to-end data binding with table regions.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocxMailMergeOptions Class - IronPDF C# API`
- v2 (human): `DocxMailMergeOptions: Configure Mail Merge in C#`
- v3 (balanced): `DocxMailMergeOptions Class | IronPDF C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure Word mail merge in C# with IronPDF DocxMailMergeOptions: control field matching, culture, null values, region repetition, and render timeout.`
- v2 (human): `Tune every aspect of DOCX mail merge in C# with DocxMailMergeOptions: case-insensitive fields, locale formatting, null replacement, and table regions.`
- v3 (balanced): `Reference for IronPDF DocxMailMergeOptions in C#: set culture, null replacement, unused-field cleanup, and region handling before rendering to PDF.`

---

## Structured data

**TechArticle abstract**

> Fine-grained control over Word template field resolution in C# runs through DocxMailMergeOptions, the configuration record supplied to DocxRenderer for DOCX mail merge. Properties cover field-name case sensitivity, CultureInfo for value formatting, a NullValueReplacement string, cleanup of unused fields and regions, a RecordBookmark delegate for per-record naming, and a Timeout cap. Construct one with new DocxMailMergeOptions(), set the relevant properties, and pass it to the render call before any output is produced.

**FAQPage entries**

```json
[
  {
    "question": "Where does DocxMailMergeOptions live in the IronPDF API?",
    "answer": "DocxMailMergeOptions is a class in the IronPdf namespace, shipped in IronPdf.dll. It derives from Object and is constructed with new DocxMailMergeOptions() before being passed to DocxRenderer."
  },
  {
    "question": "How do you prevent blank sections when some data rows are missing?",
    "answer": "Set RemoveUnusedRegions to true on the DocxMailMergeOptions instance. This collapses any TableStart/TableEnd or RangeStart/RangeEnd region for which no data rows were supplied, so the rendered PDF contains no empty repeated blocks."
  },
  {
    "question": "How do you control the locale used when formatting dates and numbers in a merge?",
    "answer": "Assign a CultureInfo value to the Culture property of DocxMailMergeOptions. DocxRenderer uses that culture when converting numeric and date data values to their text representation inside MERGEFIELD tokens."
  },
  {
    "question": "What happens to merge fields that receive no data value?",
    "answer": "By default the field token remains in the output. Set RemoveUnusedFields to true to strip those tokens entirely, or set NullValueReplacement to a fallback string such as '(n/a)' to substitute a literal value instead."
  }
]
```