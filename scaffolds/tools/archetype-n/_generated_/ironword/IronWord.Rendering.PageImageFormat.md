<!--
N-Lite/enum. Members verified: Bmp, Gif, Jpeg, Png, Svg, Tiff, WebP, value__.
Target: IronWord.Rendering.PageImageFormat
-->

## Injected overview (Markdown)

`PageImageFormat` specifies the raster (or vector) format when exporting a Word document page as an image in IronWord. `Png` is the most common choice for lossless output, `Jpeg` suits photographs and smaller file sizes, and `WebP` offers modern compression. `Svg` produces scalable vector output. `Bmp`, `Gif`, and `Tiff` cover legacy and print workflows. See the [IronWord docs](https://ironsoftware.com/csharp/word/docs/) for page-rendering guidance.

```csharp
var images = doc.ToImages(PageImageFormat.Png);
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `PageImageFormat Enum - IronWord C# API Reference`
- v2 (human): `PageImageFormat: Choose a Page Image Format in C#`
- v3 (balanced): `PageImageFormat Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Select the output image format in C# with the IronWord PageImageFormat enum: Png, Jpeg, WebP, Svg, Bmp, Gif, and Tiff for page rendering.`
- v2 (human): `Pick how IronWord exports Word pages as images in C# using PageImageFormat: Png, Jpeg, WebP, Svg, and more raster or vector options.`
- v3 (balanced): `Reference for the IronWord PageImageFormat enum in C#: Png, Jpeg, WebP, Svg, Bmp, Gif, and Tiff for document page image export.`

---

## Structured data

**TechArticle abstract**

> Use PageImageFormat in IronWord to select the image format for exported document pages. Png is the standard lossless choice, Jpeg suits compressed photographic output, WebP provides modern compression, and Svg produces scalable vector results. Bmp, Gif, and Tiff support legacy and print workflows. The enum lives in the IronWord.Rendering namespace in IronWord.dll.