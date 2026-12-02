---
title: "Enum PdfPermissions"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Saving.PdfPermissions enum. Specificeert gebruikersrechten voor PDF-document"
type: docs
url: /nl/net/aspose.diagram.saving/pdfpermissions/
---
## PdfPermissions enumeration

Specificeert gebruikersrechten voor PDF-document.

```csharp
[Flags]
public enum PdfPermissions
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| DisallowAll | `0` | Verbiedt alle bewerkingen op het PDF-document. Dit is de standaardwaarde. |
| Printing | `4` | Staat afdrukken van het document toe. |
| ModifyContents | `8` | Staat toe de inhoud van het document te wijzigen. |
| ContentCopy | `10` | Staat toe tekst en afbeeldingen uit het document te kopiëren of anderszins te extraheren, inclusief extractie voor toegankelijkheidsdoeleinden. |
| ModifyAnnotations | `20` | Staat toe tekstannotaties toe te voegen of te wijzigen. Bij gebruik van RC4 40-bit encryptie staat deze optie ook toe formulieren in te vullen. |
| FillIn | `100` | Staat toe formulieren in te vullen en het document te ondertekenen. Bij gebruik van RC4 40-bit encryptie wordt deze optie genegeerd en wordt het invullen van formulieren toegestaan wanneer ModifyAnnotations is ingesteld. |
| ContentCopyForAccessibility | `200` | Staat toe tekst en afbeeldingen te extraheren ter ondersteuning van toegankelijkheid voor gehandicapte gebruikers of voor andere doeleinden. Bij gebruik van RC4 40-bit encryptie wordt deze optie genegeerd en is toegankelijkheid toegestaan wanneer ContentCopy is ingesteld. |
| DocumentAssembly | `400` | Staat toe het document samen te stellen: pagina's in te voegen, te roteren of te verwijderen en navigatie‑elementen zoals bladwijzers of miniatuurafbeeldingen te maken. Bij gebruik van RC4 40-bit encryptie wordt deze optie genegeerd en is samenstellen van het document toegestaan wanneer ModifyContents is ingesteld. |
| HighResolutionPrinting | `804` | Staat toe het document af te drukken op de hoogst mogelijke resolutie. Bij gebruik van RC4 40-bit encryptie wordt deze optie genegeerd en is afdrukken in hoge resolutie toegestaan wanneer Printing is ingesteld. |
| AllowAll | `FFFF` | Staat alle bewerkingen op het PDF-document toe. |

### Zie ook

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


