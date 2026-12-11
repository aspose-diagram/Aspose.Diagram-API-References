---
title: "Enum PdfPermissions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.PdfPermissions‑enum. Anger användarbehörigheter för PDF‑dokumentet"
type: docs
url: /sv/net/aspose.diagram.saving/pdfpermissions/
---
## PdfPermissions enumeration

Anger användarbehörigheter för PDF-dokument.

```csharp
[Flags]
public enum PdfPermissions
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| DisallowAll | `0` | Tillåter inte några operationer på PDF‑dokumentet. Detta är standardvärdet. |
| Printing | `4` | Tillåter utskrift av dokumentet. |
| ModifyContents | `8` | Tillåter ändring av dokumentets innehåll. |
| ContentCopy | `10` | Tillåter kopiering eller annan extrahering av text och grafik från dokumentet, inklusive extrahering för tillgänglighetsändamål. |
| ModifyAnnotations | `20` | Tillåter att lägga till eller ändra textanteckningar. Vid användning av RC4 40‑bit‑kryptering tillåter detta alternativ även ifyllning av formulärfält. |
| FillIn | `100` | Tillåter ifyllning av formulär och signering av dokumentet. Vid användning av RC4 40‑bit‑kryptering ignoreras detta alternativ och ifyllning av formulär tillåts när ModifyAnnotations är aktiverat. |
| ContentCopyForAccessibility | `200` | Tillåter extrahering av text och grafik för att stödja tillgänglighet för funktionshindrade användare eller för andra ändamål. Vid användning av RC4 40‑bit‑kryptering ignoreras detta alternativ och tillgänglighet tillåts när ContentCopy är aktiverat. |
| DocumentAssembly | `400` | Tillåter sammansättning av dokumentet: infoga, rotera eller ta bort sidor samt skapa navigeringselement som bokmärken eller miniatyrbilder. Vid användning av RC4 40‑bit‑kryptering ignoreras detta alternativ och dokumentets sammansättning tillåts när ModifyContents är aktiverat. |
| HighResolutionPrinting | `804` | Tillåter utskrift av dokumentet i högsta möjliga upplösning. Vid användning av RC4 40‑bit‑kryptering ignoreras detta alternativ och utskrift i hög upplösning tillåts när Printing är aktiverat. |
| AllowAll | `FFFF` | Tillåter alla operationer på PDF‑dokumentet. |

### Se även

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


