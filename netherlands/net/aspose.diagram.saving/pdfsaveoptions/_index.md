---
title: "Klasse PdfSaveOptions"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Saving.PdfSaveOptions class. Stelt toe extra opties op te geven bij het renderen van diagrampagina's naar PDF."
type: docs
url: /nl/net/aspose.diagram.saving/pdfsaveoptions/
---
## PdfSaveOptions class

Staat toe om extra opties te specificeren bij het renderen van diagrampagina's naar PDF.

```csharp
public class PdfSaveOptions : RenderingSaveOptions
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/)() | Initialiseert een nieuw exemplaar van deze klasse dat kan worden gebruikt om een document op te slaan in het [`Pdf`](../../aspose.diagram/savefileformat/) formaat. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Haalt het gebied van de vormen op of stelt dit in dat zal worden opgeslagen. |
| [Bookmark](../../aspose.diagram.saving/pdfsaveoptions/bookmark/) { get; set; } | Haalt op en stelt het [`PdfBookmarkEntry`](../pdfbookmarkentry/) object in. |
| [Compliance](../../aspose.diagram.saving/pdfsaveoptions/compliance/) { get; set; } | Gewenst conformatieniveau voor gegenereerd PDF-document. Standaard is Pdf15. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wanneer tekens in het diagram Unicode zijn en niet met de juiste lettertypewaarde zijn ingesteld of het lettertype niet lokaal is geïnstalleerd, kunnen ze als blok verschijnen in pdf, afbeelding of XPS. Stel het DefaultFont in, zoals MingLiu of MS Gothic, om deze tekens weer te geven. |
| [DigitalSignatureDetails](../../aspose.diagram.saving/pdfsaveoptions/digitalsignaturedetails/) { get; set; } | Haalt op of stelt digitale handtekeningdetails in. Indien niet ingesteld, wordt er geen ondertekening uitgevoerd. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Instelling voor het renderen van Emf-metabestand. |
| [EncryptionDetails](../../aspose.diagram.saving/pdfsaveoptions/encryptiondetails/) { get; set; } | Haalt op of stelt encryptiedetails in. Indien niet ingesteld, wordt er geen encryptie uitgevoerd. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Specificeert of de pagina moet worden vergroot. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definieert of de gidsvormen geëxporteerd moeten worden of niet. |
| [ExportHiddenPage](../../aspose.diagram.saving/pdfsaveoptions/exporthiddenpage/) { get; set; } | Definieert of de verborgen pagina geëxporteerd moet worden of niet. |
| [HorizontalResolution](../../aspose.diagram.saving/pdfsaveoptions/horizontalresolution/) { get; set; } | Haalt op of stelt de horizontale resolutie in voor gegenereerde afbeeldingen, in dots per inch. Geldt voor de afbeeldinggeneratiemethode, behalve voor Emf-formaat afbeeldingen. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definieert of de opmerkingen geëxporteerd moeten worden. |
| [JpegQuality](../../aspose.diagram.saving/pdfsaveoptions/jpegquality/) { get; set; } | Specificeert de kwaliteit van JPEG-compressie voor afbeeldingen (als JPEG-compressie wordt gebruikt). Standaard is 95. |
| [PageCount](../../aspose.diagram.saving/pdfsaveoptions/pagecount/) { get; set; } | Haalt op of stelt het aantal pagina's in dat moet worden gerenderd in PDF. Standaard is MaxValue, wat betekent dat alle pagina's van het diagram worden gerenderd. |
| [PageIndex](../../aspose.diagram.saving/pdfsaveoptions/pageindex/) { get; set; } | Haalt de 0-gebaseerde index van de eerste te renderen pagina op of stelt deze in. Standaard is 0. |
| [PageSavingCallback](../../aspose.diagram.saving/pdfsaveoptions/pagesavingcallback/) { get; set; } | Beheer/Geef voortgang aan van het pagina-opslagproces. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Haalt de paginagrootte voor de gegenereerde afbeeldingen op of stelt deze in. Kan [`PageSize`](../pagesize/) zijn of null. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/pdfsaveoptions/saveforegroundpagesonly/) { get; set; } | Specificeert of alle pagina's worden opgeslagen als afbeelding of alleen de voorgrond. |
| override [SaveFormat](../../aspose.diagram.saving/pdfsaveoptions/saveformat/) { get; set; } | Specificeert het formaat waarin de gerenderde diagrampagina's worden opgeslagen als dit opslaanopties‑object wordt gebruikt. Kan alleen [`PDF`](../../aspose.diagram/savefileformat/) zijn. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Haalt op of stelt vormen in die moeten worden gerenderd. Standaard aantal is 0. |
| [SplitMultiPages](../../aspose.diagram.saving/pdfsaveoptions/splitmultipages/) { get; set; } | Definieert of het diagram wordt opgesplitst in meerdere pagina's volgens de paginainstelling. |
| [TextCompression](../../aspose.diagram.saving/pdfsaveoptions/textcompression/) { get; set; } | Specificeert het compressietype dat wordt gebruikt voor alle content‑streams behalve afbeeldingen. Standaard is Flate. |
| [VerticalResolution](../../aspose.diagram.saving/pdfsaveoptions/verticalresolution/) { get; set; } | Haalt op of stelt de verticale resolutie voor gegenereerde afbeeldingen in, in dots per inch. Geldt voor de methode voor het genereren van afbeeldingen, behalve voor Emf‑formaat afbeeldingen. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Haalt op of stelt de waarschuwingscallback in. |

### Zie ook

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


