<!--
N-Lite/exception. Declared: public class DocumentLoadException : Exception.
Target: IronWord.Models.Exceptions.DocumentLoadException
-->

## Injected overview (Markdown)

`DocumentLoadException` signals that IronWord could not read a Word document's package or content. It is thrown when the file contains a damaged package, malformed XML, a value the parser cannot interpret, or a picture it cannot load. To diagnose the failure, inspect the `Message` and `InnerException` properties, then verify the file is a valid, uncorrupted Word document. The class inherits directly from `Exception`. See the [IronWord documentation](https://ironsoftware.com/csharp/word/docs/) for supported formats and troubleshooting guidance.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `DocumentLoadException - IronWord C# API Reference`
- v2 (human): `DocumentLoadException: Word Load Error in C#`
- v3 (balanced): `DocumentLoadException | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `DocumentLoadException is thrown by IronWord in C# when a Word document cannot be loaded due to a damaged package, bad XML, or unreadable content.`
- v2 (human): `Catch DocumentLoadException in C# to handle IronWord failures caused by corrupt files, malformed XML, or unloadable pictures in Word documents.`
- v3 (balanced): `Reference for DocumentLoadException in IronWord C#: raised when a Word document's package or content cannot be read. Inspect InnerException to diagnose.`

---

## Structured data

**TechArticle abstract**

> DocumentLoadException is thrown by IronWord in C# when a Word document cannot be loaded, covering conditions such as a damaged package, malformed XML, an unrecognised parser value, or a picture that cannot be read. It derives from Exception. Inspect the message and inner exception to identify the root cause, and confirm the source file is a valid, uncorrupted Word document before retrying.