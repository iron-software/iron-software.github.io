<!--
N-Full (class, 7 members). Frame B (identity-by-role). IronWord.
PageRange.All, PageRange.Of, PageRange.Parse, PageRange.Contains, PageRange.IsAll, PageRange.ToString verified from PAGE FACTS 2026-06-22.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.PageRange.html
-->

## Injected overview (Markdown)

Controlling which pages get rendered or exported in a Word document is the job of `PageRange`, a lightweight record in the `IronWord.Rendering` namespace that describes a set of 1-based, inclusive page numbers. Rather than passing raw integers through a rendering pipeline, you hand a `PageRange` to the relevant rendering call and let it handle the selection logic cleanly.

Three factory paths cover the common cases. `PageRange.All` returns the sentinel value that means every page in the document; check `IsAll` on any instance to detect this state without string comparison. `PageRange.Of(int first, int last)` builds a contiguous range from two integers, useful when the page boundaries are already known at compile time or come from user input as numbers. `PageRange.Parse(string ranges)` accepts a human-readable string such as `"1-3, 5, 9-"` where a trailing hyphen means "to the end of the document", making it straightforward to wire up a UI text field directly to the API. The default constructor `new PageRange()` is also available for scenarios that build a range programmatically.

Once you have an instance, `Contains(int pageNumber)` answers whether a specific 1-based page falls inside the set, which is handy for filtering a page-by-page loop without re-parsing the range on each iteration. `ToString()` round-trips the range back to a canonical string, useful for logging, serialization, or displaying the active selection back to the user.

The three factory members cover distinct intent: `All` signals "no restriction", `Of` is precise and type-safe, and `Parse` bridges user-facing strings to the typed API. Picking the right factory keeps calling code readable and avoids off-by-one errors that arise from manual integer arithmetic on page indices.

```csharp
using IronWord;
using IronWord.Rendering;

// Parse a user-supplied range string, then render only those pages.
PageRange range = PageRange.Parse("1-3, 5, 9-");

var doc = new WordDocument("report.docx");
foreach (int page in Enumerable.Range(1, doc.PageCount))
{
    if (range.Contains(page))
        doc.RenderPage(page, "output/page_" + page + ".png");
}

Console.WriteLine("Active range: " + range.ToString());
```

For a broader look at rendering options, see the [IronWord rendering how-to](https://ironsoftware.com/csharp/word/how-to/render-word-document/), the [export pages example](https://ironsoftware.com/csharp/word/examples/export-pages/), and the [getting started guide](https://ironsoftware.com/csharp/word/get-started/). Full API documentation lives under the [IronWord docs hub](https://ironsoftware.com/csharp/word/docs/).

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PageRange Class - IronWord C# API Reference`
- v2 (human): `PageRange: Select Pages to Render in C#`
- v3 (balanced): `PageRange Class | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Use IronWord PageRange in C# to select pages for rendering. Parse range strings, build typed ranges with Of, or use All to target every page in a document.`
- v2 (human): `Define which Word document pages to render in C# with IronWord's PageRange: parse strings like "1-3, 5, 9-", use Of for typed ranges, or select All.`
- v3 (balanced): `Reference for IronWord.Rendering.PageRange in C#: parse page-range strings, build ranges with Of or All, and check membership with Contains.`

---

## Structured data

**TechArticle abstract**

> Controlling which pages get rendered or exported in a Word document is the job of PageRange, a class in the IronWord.Rendering namespace (IronWord.dll) that describes a 1-based, inclusive set of page numbers. Three factory paths cover common cases: PageRange.All for every page, PageRange.Of(first, last) for a typed contiguous range, and PageRange.Parse(string) for human-readable strings such as "1-3, 5, 9-". Use Contains(int) to test membership and ToString() to serialize the range back to a string.

**FAQPage entries**

```json
[
  {
    "question": "Where does PageRange live in the IronWord API?",
    "answer": "PageRange is a class in the IronWord.Rendering namespace, shipped in IronWord.dll. It derives from System.Object and is obtained through its static factories PageRange.All, PageRange.Of, and PageRange.Parse, or via the default constructor new PageRange()."
  },
  {
    "question": "How do you target specific pages for rendering in IronWord?",
    "answer": "Create a PageRange with PageRange.Parse for a string like \"1-3, 5, 9-\", or use PageRange.Of(first, last) when the boundaries are known as integers. Pass the instance to the rendering call, or use Contains(int pageNumber) to filter a page loop manually."
  },
  {
    "question": "What does the trailing hyphen mean in a PageRange string?",
    "answer": "A trailing hyphen in a range string passed to PageRange.Parse means \"from this page to the end of the document\". For example, \"9-\" selects page 9 through the last page, without needing to know the total page count in advance."
  },
  {
    "question": "How do you check whether a PageRange covers every page?",
    "answer": "Read the IsAll property. It returns true when the instance was obtained from PageRange.All or otherwise represents the full document, letting you short-circuit per-page checks without inspecting the string representation."
  }
]
```