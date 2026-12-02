---
title: "Klasse XPSSaveOptions"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Saving.XPSSaveOptions klasse. Stelt u in staat extra opties op te geven bij het renderen van diagrampagina's naar XPS"
type: docs
url: /nl/net/aspose.diagram.saving/xpssaveoptions/
---
## XPSSaveOptions class

Staat toe extra opties op te geven bij het renderen van diagrampagina's naar XPS.

```csharp
public class XPSSaveOptions : SaveOptions
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [XPSSaveOptions](xpssaveoptions/)() | Initialiseert een nieuw exemplaar van deze klasse dat kan worden gebruikt om een document op te slaan in het [`XPS`](../../aspose.diagram/savefileformat/) formaat. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wanneer tekens in het diagram Unicode zijn en niet met de juiste lettertypewaarde zijn ingesteld of het lettertype niet lokaal is geïnstalleerd, kunnen ze als blok verschijnen in pdf, afbeelding of XPS. Stel het DefaultFont in, zoals MingLiu of MS Gothic, om deze tekens weer te geven. |
| [ExportHiddenPage](../../aspose.diagram.saving/xpssaveoptions/exporthiddenpage/) { get; set; } | Definieert of de verborgen pagina geëxporteerd moet worden of niet. |
| [PageCount](../../aspose.diagram.saving/xpssaveoptions/pagecount/) { get; set; } | Haalt het aantal pagina's op of stelt het in dat moet worden gerenderd in XPS. Standaard is MaxValue, wat betekent dat alle pagina's van het diagram worden gerenderd. |
| [PageIndex](../../aspose.diagram.saving/xpssaveoptions/pageindex/) { get; set; } | Haalt de 0-gebaseerde index van de eerste te renderen pagina op of stelt deze in. Standaard is 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xpssaveoptions/saveforegroundpagesonly/) { get; set; } | Specificeert of alle pagina's worden opgeslagen als afbeelding of alleen de voorgrond. |
| override [SaveFormat](../../aspose.diagram.saving/xpssaveoptions/saveformat/) { get; set; } | Specificeert het formaat waarin de gerenderde diagrampagina's worden opgeslagen als dit opslaanopties‑object wordt gebruikt. Kan alleen [`XPS`](../../aspose.diagram/savefileformat/) zijn. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Haalt op of stelt de waarschuwingscallback in. |

### Zie ook

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


