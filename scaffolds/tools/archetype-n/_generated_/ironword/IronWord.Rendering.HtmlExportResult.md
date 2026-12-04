<!--
N-Mid (3 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.HtmlExportResult.html
-->

## Injected overview (Markdown)

Capturing a Word document as HTML is straightforward with `HtmlExportResult`, the record returned by IronWord's export pipeline that bundles every piece of the rendered output in one place. It extends `RenderResult` and exposes three focused properties: `Html` carries the complete HTML markup as a string, `Resources` lists every `HtmlResource` (images, stylesheets, and other assets) that the markup references, and `Files` provides the on-disk paths written during export for scenarios where IronWord saves assets to a folder.

Working with the result follows a clear pattern. Read `Html` to inject the document content into a web page or store it in a database. Iterate `Resources` to serve each asset from a custom endpoint or embed them inline. Use `Files` when the export target is a directory and you need to enumerate what was written, for example to upload the output to cloud storage or pass the paths to a post-processing step. Because all three properties are populated from the same export operation, there is no need to re-export the document to access different parts of the output.

```csharp
using IronWord;
using IronWord.Rendering;

HtmlExportResult result = new WordDocument("report.docx").ExportToHtml();
string markup = result.Html;
foreach (HtmlResource asset in result.Resources)
    Console.WriteLine(asset.FileName);
```

The [HTML export how-to](https://ironsoftware.com/csharp/word/how-to/export-word-to-html/) walks through a complete export scenario, and the [getting started guide](https://ironsoftware.com/csharp/word/get-started/) covers licensing and first-run setup.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `HtmlExportResult Class - IronWord C# API`
- v2 (human): `HtmlExportResult: Word-to-HTML Output in C#`
- v3 (balanced): `HtmlExportResult Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Access HTML markup, resources, and file paths from a Word export in C# with the IronWord HtmlExportResult class: Html, Resources, and Files properties.`
- v2 (human): `Use HtmlExportResult in C# to read exported HTML markup, retrieve linked assets, and enumerate written files from an IronWord document export.`
- v3 (balanced): `Reference for IronWord's HtmlExportResult class in C#: read Html markup, iterate HtmlResource assets, and list exported file paths after a Word-to-HTML export.`

---

## Structured data

**TechArticle abstract**

> HtmlExportResult bundles the output of an IronWord HTML export in C#, extending RenderResult with three properties: Html holds the rendered markup string, Resources lists each HtmlResource asset the markup depends on, and Files enumerates the on-disk paths written during export. All three are populated from a single export call, so markup, assets, and file paths are available together without re-exporting the document.

**FAQPage entries**

```json
[
  {
    "question": "Where does HtmlExportResult live in the IronWord API?",
    "answer": "HtmlExportResult is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It extends RenderResult and is returned by IronWord's HTML export method, giving access to the Html string, the Resources list of HtmlResource objects, and the Files list of written paths."
  },
  {
    "question": "How do you access the HTML markup and assets from a Word document export in C#?",
    "answer": "Read the Html property on the returned HtmlExportResult for the complete markup string. Iterate Resources to work with each HtmlResource asset such as images or stylesheets. Use Files to get the on-disk paths if the export wrote assets to a folder."
  }
]
```