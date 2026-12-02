---
title: "Klasse HTMLSaveOptions"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Saving.HTMLSaveOptions klasse. Stelt extra opties beschikbaar bij het renderen van diagrampagina's naar HTML."
type: docs
url: /nl/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

Staat toe om extra opties te specificeren bij het renderen van diagrampagina's naar HTML.

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | Initialiseert een nieuw exemplaar van deze klasse dat kan worden gebruikt om een document op te slaan in het [`HTML`](../../aspose.diagram/savefileformat/) formaat. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Haalt het gebied van de vormen op of stelt dit in dat zal worden opgeslagen. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wanneer tekens in het diagram Unicode zijn en niet met de juiste lettertypewaarde zijn ingesteld of het lettertype niet lokaal is geïnstalleerd, kunnen ze als blok verschijnen in pdf, afbeelding of XPS. Stel het DefaultFont in, zoals MingLiu of MS Gothic, om deze tekens weer te geven. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Instelling voor het renderen van Emf-metabestand. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Specificeert of de pagina moet worden vergroot. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definieert of de gidsvormen geëxporteerd moeten worden of niet. |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | Definieert of de verborgen pagina geëxporteerd moet worden of niet. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definieert of de opmerkingen geëxporteerd moeten worden. |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | Haalt het aantal pagina's op dat in HTML moet worden gerenderd of stelt dit in. Standaard is MaxValue, wat betekent dat alle pagina's van het diagram worden gerenderd. |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | Haalt de 0-gebaseerde index van de eerste te renderen pagina op of stelt deze in. Standaard is 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Haalt de paginagrootte voor de gegenereerde afbeeldingen op of stelt deze in. Kan [`PageSize`](../pagesize/) zijn of null. |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | Haalt de resolutie voor de gegenereerde html op of stelt deze in, in dots per inch. |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | Geeft aan of de html als één bestand moet worden opgeslagen. De standaardwaarde is false. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | Specificeert of alle pagina's worden opgeslagen als afbeelding of alleen de voorgrond. |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | Specificeert het formaat waarin de gerenderde diagrampagina's worden opgeslagen als dit opslaanoptiesobject wordt gebruikt. Kan alleen [`HTML`](../../aspose.diagram/savefileformat/) zijn. |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | Definieert of het nodig is de titel te exporteren of niet. |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | Specificeert of de werkbalk wordt opgeslagen. Standaardwaarde is true. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Haalt op of stelt vormen in die moeten worden gerenderd. Standaard aantal is 0. |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | Haalt op of stelt de IStreamProvider in voor het exporteren van objecten. |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | Haalt op of stelt de titel van het diagram in dat in HTML moet worden gerenderd. Als Title null is, wordt Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/) gebruikt als titel. Als Diagram.DocumentProperties.Title null of leeg is, wordt de bestandsnaam van Diagram gebruikt als titel. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Haalt op of stelt de waarschuwingscallback in. |

### Zie ook

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


