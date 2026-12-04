<!--
N-Lite/exception. Declared: public class MissingFontException : Exception.
Target: IronWord.Rendering.MissingFontException
-->

## Injected overview (Markdown)

`MissingFontException` signals that a document references a font that cannot be located when strict font handling is enabled. Check `RequestedFont` to see which font name triggered the exception and `SubstituteFont` to see what replacement was considered. To resolve it, install the missing font, embed it in the document, or relax the font-handling option. The class inherits from `Exception` in `IronWord.Rendering`, assembly `IronWord.dll`.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `MissingFontException - IronWord C# API Reference`
- v2 (human): `MissingFontException: Missing Font Error in C#`
- v3 (balanced): `MissingFontException | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `MissingFontException is thrown by IronWord in C# when a document font is missing under strict font handling. Check RequestedFont and SubstituteFont.`
- v2 (human): `Handle missing font errors in IronWord C# with MissingFontException. Inspect RequestedFont and SubstituteFont to diagnose and fix the issue.`
- v3 (balanced): `Reference for MissingFontException in IronWord C#: raised when a required font is absent. Use RequestedFont and SubstituteFont to diagnose.`

---

## Structured data

**TechArticle abstract**

> MissingFontException is thrown by IronWord when a document references a font that cannot be found and the rendering options require strict font handling. Inspect RequestedFont to identify the missing font name and SubstituteFont to see the fallback that was considered. Resolve the error by installing the font, embedding it in the document, or adjusting the font-handling settings. The type inherits from Exception and lives in the IronWord.Rendering namespace, assembly IronWord.dll.