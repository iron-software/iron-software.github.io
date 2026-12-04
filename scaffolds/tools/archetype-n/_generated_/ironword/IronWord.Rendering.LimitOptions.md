<!--
N-Mid (6 members). Frame C. IronWord. Members verified 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.LimitOptions.html
-->

## Injected overview (Markdown)

Protect a server or desktop application from runaway processing by configuring a `LimitOptions` object and passing it to the rendering pipeline. When documents arrive from untrusted sources, setting hard ceilings on file size, expanded content, page count, and processing time prevents a single malformed or oversized file from exhausting memory or blocking a thread indefinitely.

Four properties cover the practical risk surface. `MaxPackageBytes` caps the raw compressed size of the DOCX package before it is opened, stopping obviously oversized uploads at the earliest possible point. `MaxExpandedBytes` limits how large the decompressed content may grow, guarding against zip-bomb-style documents that are small on disk but enormous in memory. `MaxPages` restricts how many pages the renderer will process, useful for enforcing document-length policies in document-generation workflows. `Timeout`, a nullable `TimeSpan`, cancels rendering if it runs longer than the specified duration; when left `null`, no time limit is applied. The static field `DefaultTimeout` exposes the built-in fallback value so code can read or reference it without hard-coding a magic number.

```csharp
using IronWord.Rendering;

var limits = new LimitOptions
{
    MaxPackageBytes  = 10 * 1024 * 1024,   // 10 MB compressed
    MaxExpandedBytes = 50 * 1024 * 1024,   // 50 MB expanded
    MaxPages         = 200,
    Timeout          = TimeSpan.FromSeconds(30)
};
```

The [IronWord documentation hub](https://ironsoftware.com/csharp/word/docs/) covers rendering configuration in depth, and the [getting-started guide](https://ironsoftware.com/csharp/word/get-started/) shows how to integrate these limits into a typical document-processing setup.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `LimitOptions Class - IronWord C# API Reference`
- v2 (human): `LimitOptions: Safe Document Rendering Limits in C#`
- v3 (balanced): `LimitOptions Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Set size, page, and timeout limits for Word document rendering in C# with IronWord's LimitOptions: MaxPackageBytes, MaxExpandedBytes, MaxPages, Timeout.`
- v2 (human): `Guard servers from oversized or malicious Word documents in C# using IronWord LimitOptions to cap file size, expanded bytes, page count, and render time.`
- v3 (balanced): `Reference for IronWord LimitOptions in C#: cap package size, expanded bytes, page count, and rendering timeout to protect against problematic documents.`

---

## Structured data

**TechArticle abstract**

> Configure rendering safety limits for IronWord document processing in C# using LimitOptions. MaxPackageBytes and MaxExpandedBytes cap compressed and decompressed file sizes, MaxPages restricts page count, and Timeout cancels long-running renders. DefaultTimeout exposes the built-in fallback value.

**FAQPage entries**

```json
[
  {
    "question": "Where does LimitOptions live in the IronWord API?",
    "answer": "LimitOptions is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from Object and is constructed directly with new LimitOptions() before being passed to the rendering pipeline."
  },
  {
    "question": "How do you prevent a large or malicious document from consuming too many resources during rendering?",
    "answer": "Create a LimitOptions instance and set MaxPackageBytes to cap the compressed file size, MaxExpandedBytes to limit decompressed content, MaxPages to restrict page count, and Timeout to a TimeSpan to cancel rendering that runs too long. DefaultTimeout holds the built-in fallback duration if you need a reference value."
  }
]
```