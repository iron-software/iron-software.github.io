<!--
N-Full (class, 8 members). Frame B (identity-by-role / feature-fronted contrast).
PdfMetadataOptions members verified: Author, CreationDate, Creator, Keywords, Language, Subject, Title, ctor.
Namespace: IronWord.Rendering | Assembly: IronWord.dll
Target: IronWord.Rendering.PdfMetadataOptions
-->

## Injected overview (Markdown)

Precise control over the PDF document information dictionary is what `PdfMetadataOptions` delivers. When IronWord exports a Word document to PDF, the output file carries metadata fields such as title, author, and subject that PDF viewers, search indexers, and document management systems read. By default those fields are populated from the DOCX core properties, but constructing a `PdfMetadataOptions` object and assigning its properties lets you override every field independently before the export call.

The class lives in `IronWord.Rendering` and extends `Object` directly. All eight members are straightforward: a default constructor `PdfMetadataOptions()` and seven string or nullable properties. `Title` and `Subject` describe the document content; `Author` and `Creator` record who wrote it and which application produced it; `Keywords` supplies a comma-separated tag list for search; `Language` accepts a BCP 47 language tag such as `"en-US"`; and `CreationDate`, typed `Nullable<DateTime>`, stamps the document with an explicit creation timestamp rather than the export moment.

A typical workflow constructs the object, sets whichever fields matter for the target system, and passes it to the PDF export method on the `WordDocument`. Fields left at their default `null` value fall back to whatever the DOCX core properties contain, so you can override selectively without clearing the rest.

```csharp
using IronWord;
using IronWord.Rendering;

var doc = WordDocument.FromFile("report.docx");

var meta = new PdfMetadataOptions
{
    Title    = "Q2 Financial Report",
    Author   = "Finance Team",
    Subject  = "Quarterly earnings summary",
    Keywords = "finance, earnings, Q2",
    Language = "en-US",
    CreationDate = new DateTime(2024, 7, 1)
};

doc.ExportToPdf("report.pdf", new PdfSaveOptions { MetadataOptions = meta });
```

Keeping metadata accurate matters beyond cosmetics: PDF/A archival standards require a populated title and language tag, and enterprise content management platforms index documents by author and keyword. Setting `CreationDate` explicitly is useful when the export pipeline runs on a build server whose clock differs from the document's authoring date, or when regenerating a PDF that must match a previously issued version.

Explore related topics in the [IronWord PDF export how-to](https://ironsoftware.com/csharp/word/how-to/export-pdf/), the [Word to PDF examples](https://ironsoftware.com/csharp/word/examples/export-to-pdf/), the [document properties guide](https://ironsoftware.com/csharp/word/how-to/document-properties/), and the [getting started page](https://ironsoftware.com/csharp/word/get-started/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PdfMetadataOptions Class - IronWord C# API`
- v2 (human): `PdfMetadataOptions: Set PDF Metadata in C#`
- v3 (balanced): `PdfMetadataOptions Class | IronWord C# API`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Use PdfMetadataOptions in IronWord C# to set PDF title, author, subject, keywords, language, and creation date when exporting Word documents to PDF.`
- v2 (human): `Control PDF document metadata in C# with IronWord's PdfMetadataOptions: set title, author, keywords, language, and creation date before export.`
- v3 (balanced): `Reference for IronWord PdfMetadataOptions in C#: override PDF title, author, subject, keywords, language, and CreationDate on Word-to-PDF export.`

---

## Structured data

**TechArticle abstract**

> Precise control over the PDF document information dictionary is what PdfMetadataOptions in IronWord.Rendering provides. Construct one with the default constructor, assign any combination of Title, Author, Subject, Keywords, Language, Creator, and the nullable CreationDate, then pass the object to the PDF export method. Fields left null fall back to the DOCX core properties, so overrides can be selective. The class is shipped in IronWord.dll and extends Object.

**FAQPage entries**

```json
[
  {
    "question": "Where does PdfMetadataOptions live in the IronWord API?",
    "answer": "PdfMetadataOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It extends Object directly and is constructed with new PdfMetadataOptions() before being passed to the PDF export method on WordDocument."
  },
  {
    "question": "How do you override PDF metadata when exporting a Word document with IronWord?",
    "answer": "Construct a PdfMetadataOptions object, set whichever string properties you need (Title, Author, Subject, Keywords, Language, Creator) and optionally assign CreationDate as a DateTime, then supply the object to the PDF export call via PdfSaveOptions.MetadataOptions."
  },
  {
    "question": "What happens to metadata fields left null on PdfMetadataOptions?",
    "answer": "Any property left at its default null value is not overridden; IronWord falls back to the corresponding core property already stored in the DOCX file. This allows selective overrides without clearing all existing document information."
  },
  {
    "question": "Why would you set CreationDate explicitly on PdfMetadataOptions?",
    "answer": "Setting CreationDate is useful when the export runs on a build server whose system clock differs from the document's authoring date, or when regenerating a PDF that must carry the same creation timestamp as a previously issued version for archival or compliance purposes."
  }
]
```