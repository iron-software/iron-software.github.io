<!--
N-Lite/enum. Members verified: All, NoCloudMetadata, None, PublicOnly, value__.
Target: IronPdf.Engines.Chrome.ChromeNetworkAccess
-->

## Injected overview (Markdown)

Control SSRF exposure during PDF rendering by assigning a `ChromeNetworkAccess` value to `IronPdf.Installation.NetworkAccess`. `All` permits every outbound request, `NoCloudMetadata` blocks cloud-provider metadata endpoints while allowing public traffic, `PublicOnly` restricts requests to publicly routable addresses only, and `None` cuts all network access. The renderer applies the chosen policy to every HTTP, HTTPS, WebSocket, and redirected sub-resource request a page makes.

```csharp
IronPdf.Installation.NetworkAccess = ChromeNetworkAccess.NoCloudMetadata;
```

See the [IronPDF security guide](https://ironpdf.com/how-to/network-security/) for SSRF hardening recommendations.

---

## Recommended metadata

**Meta-title (≤ 60 chars)**
- v1 (algorithm): `ChromeNetworkAccess Enum - IronPDF C# API`
- v2 (human): `ChromeNetworkAccess: Control PDF Network Access in C#`
- v3 (balanced): `ChromeNetworkAccess Enum | IronPDF C# Reference`

**Meta-description (120–160 chars)**
- v1 (algorithm): `Configure SSRF protection in IronPDF with the ChromeNetworkAccess enum: All, NoCloudMetadata, PublicOnly, or None, set via IronPdf.Installation.NetworkAccess.`
- v2 (human): `Restrict outbound network calls during PDF rendering in C# using IronPDF's ChromeNetworkAccess enum: block metadata endpoints, public-only, or all traffic.`
- v3 (balanced): `Reference for IronPDF's ChromeNetworkAccess enum in C#: control renderer network access with All, NoCloudMetadata, PublicOnly, or None.`

---

## Structured data

**TechArticle abstract**

> Assign ChromeNetworkAccess to IronPdf.Installation.NetworkAccess to govern which network addresses the Chrome renderer may contact while generating a PDF. All permits every request, NoCloudMetadata blocks cloud metadata endpoints, PublicOnly limits requests to publicly routable addresses, and None disables all outbound network access, guarding against server-side request forgery.