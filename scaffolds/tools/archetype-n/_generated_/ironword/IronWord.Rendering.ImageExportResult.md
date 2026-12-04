<!--
N-Mid (2 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.ImageExportResult.html
-->

## Injected overview (Markdown)

After exporting a Word document to images, `ImageExportResult` delivers everything produced by that operation in one convenient record. It extends `RenderResult` and surfaces two read-only collections: `Files`, which holds the file paths written to disk, and `Images`, which holds the raw pixel data as `byte[]` arrays, one entry per exported page.

The two properties serve distinct workflows. `Files` is the right choice when the output needs to be referenced by path, passed to another process, or stored as file-system artifacts. `Images` is better suited to in-memory pipelines: uploading bytes to cloud storage, embedding pages in a web response, or feeding them into a further processing step, all without touching the file system a second time. Both collections are `IReadOnlyList<T>`, so they preserve page order and prevent accidental mutation after the export completes.

Because `ImageExportResult` inherits from `RenderResult`, it fits naturally into code that handles multiple export types through a shared base reference, while still giving typed access to the image-specific output when needed.

```csharp
using IronWord;
using IronWord.Rendering;

ImageExportResult result = new WordDocument("report.docx").ExportToImages("output/");
foreach (string path in result.Files)
    Console.WriteLine(path);

byte[] firstPage = result.Images[0]; // use in-memory for upload or display
```

The [export Word to image how-to](https://ironsoftware.com/csharp/word/how-to/export-word-to-image/) walks through a complete export scenario, and the [getting started guide](https://ironsoftware.com/csharp/word/get-started/) covers initial setup for IronWord.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `ImageExportResult Class - IronWord C# API`
- v2 (human): `ImageExportResult: Access Exported Images in C#`
- v3 (balanced): `ImageExportResult Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Access exported image files and raw byte arrays in C# with IronWord's ImageExportResult class: Files for paths, Images for in-memory byte arrays.`
- v2 (human): `Use IronWord's ImageExportResult in C# to retrieve exported document pages as file paths via Files or raw bytes via Images after a Word-to-image export.`
- v3 (balanced): `Reference for IronWord's ImageExportResult class in C#: retrieve exported Word pages as file paths with Files or in-memory byte arrays with Images.`

---

## Structured data

**TechArticle abstract**

> Capturing the output of a Word-to-image export in C# is handled by ImageExportResult in IronWord. The Files property provides the file paths written to disk as an IReadOnlyList of strings, and the Images property provides the raw page data as an IReadOnlyList of byte arrays. The class extends RenderResult and is found in the IronWord.Rendering namespace, shipped in IronWord.dll.

**FAQPage entries**

```json
[
  {
    "question": "Where does ImageExportResult live in the IronWord API?",
    "answer": "ImageExportResult is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It extends RenderResult and is returned when you export a Word document to images."
  },
  {
    "question": "How do you access exported image data from an ImageExportResult in C#?",
    "answer": "Use the Files property to get an IReadOnlyList of file paths written to disk, or use the Images property to get an IReadOnlyList of byte arrays holding the raw pixel data for each exported page."
  }
]
```