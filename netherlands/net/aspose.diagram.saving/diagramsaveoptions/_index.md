---
title: "Klasse DiagramSaveOptions"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Saving.DiagramSaveOptions class. Kan worden gebruikt om extra opties op te geven bij het opslaan van een diagram in Visio VDXVSX-formaat"
type: docs
url: /nl/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

Kan worden gebruikt om extra opties op te geven bij het opslaan van een diagram in Visio (VDX\\VSX)-formaat.

```csharp
public class DiagramSaveOptions : SaveOptions
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | Initialiseert een nieuw exemplaar van deze klasse die kan worden gebruikt om een diagram op te slaan in het VDX-formaat. |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | Initialiseert een nieuw exemplaar van deze klasse die kan worden gebruikt om een diagram op te slaan in het VDX- of VSX-formaat. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | Definieert of de pagina moet worden vergroot om de tekeninginhoud te passen of niet. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wanneer tekens in het diagram Unicode zijn en niet met de juiste lettertypewaarde zijn ingesteld of het lettertype niet lokaal is geïnstalleerd, kunnen ze als blok verschijnen in pdf, afbeelding of XPS. Stel het DefaultFont in, zoals MingLiu of MS Gothic, om deze tekens weer te geven. |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | Specificeert het formaat waarin het gerenderde diagram wordt opgeslagen als dit opslaanopties‑object wordt gebruikt. Kan [`VDX`](../../aspose.diagram/savefileformat/) of [`VSX`](../../aspose.diagram/savefileformat/) zijn. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Haalt op of stelt de waarschuwingscallback in. |

## Opmerkingen

Op dit moment biedt alleen de SaveFormat‑eigenschap, maar in de toekomst zullen andere opties worden toegevoegd.

### Zie ook

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


