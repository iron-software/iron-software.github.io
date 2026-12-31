<!--
N-Lite/exception. Declared: public class DocumentPasswordException : DocumentLoadException.
Target: https://ironsoftware.com/csharp/word/object-reference/api/IronWord.Models.Exceptions.DocumentPasswordException.html
-->

## Injected overview (Markdown)

`DocumentPasswordException` signals that a Word document could not be opened because it is encrypted and the password supplied was missing or incorrect. It derives from `DocumentLoadException`, which itself sits higher in the IronWord exception hierarchy. When caught, check that the password string is non-null, matches the document's actual protection password, and that the file is not corrupted. See [IronWord documentation](https://ironsoftware.com/csharp/word/docs/) for guidance on loading protected documents.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocumentPasswordException - IronWord C# API`
- v2 (human): `DocumentPasswordException: Wrong Password Error in C#`
- v3 (balanced): `DocumentPasswordException | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `DocumentPasswordException is thrown in C# by IronWord when a document password is missing or wrong. Derives from DocumentLoadException.`
- v2 (human): `Catch DocumentPasswordException in C# when IronWord cannot open an encrypted Word file due to a missing or incorrect password.`
- v3 (balanced): `Reference for DocumentPasswordException in IronWord C#: raised when an encrypted document's password is absent or incorrect.`

---

## Structured data

**TechArticle abstract**

> DocumentPasswordException is thrown by IronWord in C# when a Word document is encrypted and the password provided is either missing or incorrect. It derives from DocumentLoadException in the IronWord.Models.Exceptions namespace, assembly IronWord.dll. To resolve it, verify that the password argument is non-null and matches the document's protection password exactly before retrying the load operation.