<!--
N-Lite/exception. Declared: public class InvalidDocxException : DocumentLoadException.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Rendering.InvalidDocxException.html
-->

## Injected overview (Markdown)

`InvalidDocxException`, a subtype of `DocumentLoadException`, signals that the input is not a valid DOCX package or exceeds configured limits. Catching `DocumentLoadException` covers both this type and its base in one handler. When thrown, verify the file is a well-formed DOCX and that any size or format limits are within range. See the [IronWord documentation](https://ironsoftware.com/csharp/word/docs/) for configuration details.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `InvalidDocxException - IronWord C# API Reference`
- v2 (human): `InvalidDocxException: Invalid DOCX Error in C#`
- v3 (balanced): `InvalidDocxException | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `InvalidDocxException is thrown by IronWord in C# when a DOCX file is invalid or exceeds limits. It derives from DocumentLoadException.`
- v2 (human): `Catch InvalidDocxException in C# when IronWord rejects a malformed DOCX or a file that violates configured limits.`
- v3 (balanced): `Reference for InvalidDocxException in IronWord C#: raised for invalid DOCX packages or limit violations, subtype of DocumentLoadException.`

---

## Structured data

**TechArticle abstract**

> InvalidDocxException is raised by IronWord in C# when the input is not a valid DOCX package or violates configured limits. It derives from DocumentLoadException, so a single catch on that base type covers both this exception and its parent. Inspect the message and inner exception, then confirm the file is a well-formed DOCX and that all size or format constraints are satisfied.