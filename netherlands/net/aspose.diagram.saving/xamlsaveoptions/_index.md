---
title: "Klasse XAMLSaveOptions"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Saving.XAMLSaveOptions klasse. Stelt u in staat extra opties op te geven bij het renderen van diagrampagina's naar XAML"
type: docs
url: /nl/net/aspose.diagram.saving/xamlsaveoptions/
---
## XAMLSaveOptions class

Staat toe extra opties op te geven bij het renderen van diagrampagina's naar XAML.

```csharp
public class XAMLSaveOptions : SaveOptions
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [XAMLSaveOptions](xamlsaveoptions/)() | Initialiseert een nieuw exemplaar van deze klasse dat kan worden gebruikt om een document op te slaan in het [`XAML`](../../aspose.diagram/savefileformat/) formaat. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wanneer tekens in het diagram Unicode zijn en niet met de juiste lettertypewaarde zijn ingesteld of het lettertype niet lokaal is geïnstalleerd, kunnen ze als blok verschijnen in pdf, afbeelding of XPS. Stel het DefaultFont in, zoals MingLiu of MS Gothic, om deze tekens weer te geven. |
| [PageCount](../../aspose.diagram.saving/xamlsaveoptions/pagecount/) { get; set; } | Haalt op of stelt het aantal pagina's in dat moet worden gerenderd in XAML. Standaard is MaxValue, wat betekent dat alle pagina's van het diagram worden gerenderd. |
| [PageIndex](../../aspose.diagram.saving/xamlsaveoptions/pageindex/) { get; set; } | Haalt de 0-gebaseerde index van de eerste te renderen pagina op of stelt deze in. Standaard is 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xamlsaveoptions/saveforegroundpagesonly/) { get; set; } | Specificeert of alle pagina's worden opgeslagen als afbeelding of alleen de voorgrond. |
| override [SaveFormat](../../aspose.diagram.saving/xamlsaveoptions/saveformat/) { get; set; } | Specificeert het formaat waarin de gerenderde diagrampagina's worden opgeslagen als dit opslagopties-object wordt gebruikt. Kan alleen [`XAML`](../../aspose.diagram/savefileformat/) zijn. |
| [StreamProvider](../../aspose.diagram.saving/xamlsaveoptions/streamprovider/) { get; set; } | Haalt op of stelt de IStreamProvider in voor het exporteren van objecten. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Haalt op of stelt de waarschuwingscallback in. |

### Zie ook

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


