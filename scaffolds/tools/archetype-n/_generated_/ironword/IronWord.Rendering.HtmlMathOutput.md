<!--
N-Lite/enum. Members verified: MathML, MathMLWithSvgFallback, Svg, value__.
Target: IronWord.Rendering.HtmlMathOutput
-->

## Injected overview (Markdown)

`HtmlMathOutput` controls how IronWord renders OMML equations when exporting a Word document to flow HTML. `MathML` emits native MathML markup for browsers with built-in equation support, `MathMLWithSvgFallback` pairs MathML with an SVG image for broader compatibility, and `Svg` outputs equations purely as scalable vector graphics. See the [IronWord HTML export guide](https://ironsoftware.com/csharp/word/how-to/export-html/) for rendering options.

```csharp
doc.HtmlSaveOptions.MathOutput = HtmlMathOutput.MathMLWithSvgFallback;
```

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `HtmlMathOutput Enum - IronWord C# API Reference`
- v2 (human): `HtmlMathOutput: Control Equation Rendering in C#`
- v3 (balanced): `HtmlMathOutput Enum | IronWord C# API Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Choose how IronWord renders OMML equations in HTML with HtmlMathOutput: MathML, MathMLWithSvgFallback, or Svg, in IronWord.Rendering C#.`
- v2 (human): `Pick an equation output format for HTML export in C# with IronWord's HtmlMathOutput enum: MathML, SVG fallback, or pure SVG.`
- v3 (balanced): `Reference for IronWord's HtmlMathOutput enum in C#: MathML, MathMLWithSvgFallback, and Svg for OMML equation HTML export.`

---

## Structured data

**TechArticle abstract**

> Use HtmlMathOutput in IronWord.Rendering to select how OMML equations are rendered during HTML export. MathML emits native markup, MathMLWithSvgFallback adds an SVG image for broader browser support, and Svg outputs equations as scalable vector graphics only.