---
title: "Klassdiagram"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Diagram-klass. Rotelement i Visio-objekthierarkin"
type: docs
url: /sv/net/aspose.diagram/diagram/
---
## Diagram class

Rot‑element i Visio‑objekthierarkin.

```csharp
public class Diagram : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Diagram](diagram/#constructor)() | Standardkonstruktören. |
| [Diagram](diagram/#constructor_1)(Stream) | Publik klasskonstruktor, laddar diagrammet från strömmen. |
| [Diagram](diagram/#constructor_4)(string) | Publik klasskonstruktor, laddar diagrammet från filen. |
| [Diagram](diagram/#constructor_2)(Stream, LoadFileFormat) | Publik klasskonstruktor, laddar diagrammet från strömmen med fördefinierat format. |
| [Diagram](diagram/#constructor_3)(Stream, LoadOptions) | Publik klasskonstruktor, laddar diagrammet från strömmen med fördefinierade alternativ för filinläsning. |
| [Diagram](diagram/#constructor_5)(string, LoadFileFormat) | Publik klasskonstruktor, laddar diagrammet från filen med fördefinierat format. |
| [Diagram](diagram/#constructor_6)(string, LoadOptions) | Publik klasskonstruktor, laddar diagrammet från filen med fördefinierade alternativ för filinläsning. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [ActivePage](../../aspose.diagram/diagram/activepage/) { get; } | Anger den aktiva sidan |
| [Buildnum](../../aspose.diagram/diagram/buildnum/) { get; set; } | Byggnumret för Visio-instansen som användes för att skapa dokumentet. |
| [Colors](../../aspose.diagram/diagram/colors/) { get; } | Innehåller dokumentets färgtabell. Varje dokument innehåller en enda färgtabell som listar de 24 standardfärgerna som är tillgängliga för tillämpning på objekt såsom former, text och lager i dokumentet. |
| [DataConnections](../../aspose.diagram/diagram/dataconnections/) { get; } | Innehåller DataConnection-elementen för dokumentet. |
| [DataRecordSets](../../aspose.diagram/diagram/datarecordsets/) { get; } | Samlingen av DataRecordset-objekt som är associerade med ett Document-objekt. |
| [DocLangID](../../aspose.diagram/diagram/doclangid/) { get; set; } | Det unika ID:t för det användargränssnittsspråk som användaren har angett i Microsoft Office 2010 Språkinställningar. |
| [DocumentProps](../../aspose.diagram/diagram/documentprops/) { get; } | Innehåller dokumentegenskapselement såsom dokumentets titel, författare och så vidare. |
| [DocumentSettings](../../aspose.diagram/diagram/documentsettings/) { get; } | Innehåller element som specificerar dokumentinställningar. |
| [DocumentSheet](../../aspose.diagram/diagram/documentsheet/) { get; } | Specificerar ett dokuments ShapeSheet‑struktur. |
| [EmailRoutingData](../../aspose.diagram/diagram/emailroutingdata/) { get; set; } | Innehåller ett MIME (Multipurpose Internet Mail Extensions) kodad MAPI-e-postrouting‑slip för dokumentet. |
| [EventItems](../../aspose.diagram/diagram/eventitems/) { get; } | Innehåller ett EventItem-element för varje händelse som ett objekt ska svara på. |
| [FontDirs](../../aspose.diagram/diagram/fontdirs/) { set; } | Anger sökvägen till mappen Fonts |
| [Fonts](../../aspose.diagram/diagram/fonts/) { get; } | Innehåller en samling av Font-element |
| [HeaderFooter](../../aspose.diagram/diagram/headerfooter/) { get; } | Innehåller element för ett dokuments sidhuvud och sidfot. |
| [InterruptMonitor](../../aspose.diagram/diagram/interruptmonitor/) { get; set; } | Hämtar och anger avbrottsövervakaren. |
| [Key](../../aspose.diagram/diagram/key/) { get; set; } | Anger om dokumentet har ändrats utanför Visio. Om närvarande kommer Visio att fullständigt testa filens innehåll. Utelämna för filer du skapar utanför Visio. |
| [Masters](../../aspose.diagram/diagram/masters/) { get; } | Samling av Master-objekt. |
| [Metric](../../aspose.diagram/diagram/metric/) { get; set; } | Om metriska enheter ska användas i ritningen. Sätt detta attribut till True (1) för att använda metriska enheter; sätt det till False (0) för att använda engelska enheter. |
| [Pages](../../aspose.diagram/diagram/pages/) { get; } | Samling av Page-objekt. |
| [RibbonX](../../aspose.diagram/diagram/ribbonx/) { get; set; } | Ribbon XML-strängen som skickas till dokumentet för att anpassa ribbon-användargränssnittet. |
| [SolutionXMLs](../../aspose.diagram/diagram/solutionxmls/) { get; } | XML‑värde. |
| [Start](../../aspose.diagram/diagram/start/) { get; set; } | Anger om dokumentet har ändrats utanför Visio. Om närvarande kommer Visio att fullständigt testa filens innehåll. Utelämna för filer du skapar utanför Visio. |
| [StyleSheets](../../aspose.diagram/diagram/stylesheets/) { get; } | Samling av StyleSheet-objekt. |
| [UserCustomUI](../../aspose.diagram/diagram/usercustomui/) { get; set; } | Den Ribbon XML-strängen som skickas till dokumentet för att anpassa Snabbåtkomst-verktygsfältet eller ribbon. |
| [Validation](../../aspose.diagram/diagram/validation/) { get; } | Lagrar information om diagramvalidering för dokumentet. |
| [VbaProject](../../aspose.diagram/diagram/vbaproject/) { get; } | Hämtar VbaProject[`VbaProject`](./vbaproject/). |
| [VbProjectData](../../aspose.diagram/diagram/vbprojectdata/) { get; set; } | Innehåller Microsoft Visual Basic for Applications-projektdatan i MIME (Multipurpose Internet Mail Extensions)-kodad format. |
| [Version](../../aspose.diagram/diagram/version/) { get; set; } | Versionsnumret för Visio-instansen. Microsoft Visio 2010 = 14. |
| [Windows](../../aspose.diagram/diagram/windows/) { get; } | Innehåller fönsterelementen för ett dokument. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster)(Diagram, string) | Lägger till master i diagrammet från källdiagrammet med masterens Name eller NameU. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_1)(Stream, int) | Lägger till master i diagrammet från mallströmmen med masterens ID. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_2)(Stream, string) | Lägger till master i diagrammet från mallströmmen med masterens Name eller NameU. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_3)(string, int) | Lägger till master i diagrammet från mallfilen med masterens ID. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_4)(string, string) | Lägger till master i diagrammet från mallfilen med masterens Name eller NameU. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape)(Shape, string, int) | Lägger till en form skapad av master till en specifik sida. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_2)(double, double, string, int) | Lägger till en form skapad av master på sidan med definierade PinX och PinY. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_1)(double, double, double, double, string, int) | Lägger till en form skapad av master på sidan med definierade PinX, PinY, bredd och höjd. |
| [Combine](../../aspose.diagram/diagram/combine/)(Diagram) | Kombinerar ett annat Diagram-objekt. |
| [CopyTheme](../../aspose.diagram/diagram/copytheme/)(Diagram) | Kopierar Tema från ett källdiagram. |
| [Dispose](../../aspose.diagram/diagram/dispose/)() | Utför applikationsdefinierade uppgifter som är relaterade till att frigöra, släppa eller återställa ohanterade resurser. |
| [GetDefaultFontDir](../../aspose.diagram/diagram/getdefaultfontdir/)() | Hämta sökvägen till standardteckensnittsmappen |
| [GetUnusedStyles](../../aspose.diagram/diagram/getunusedstyles/)() | Hämta oanvända stilar |
| [HasHiddenInfo](../../aspose.diagram/diagram/hashiddeninfo/)() | Anger om detta diagram har dold information. |
| [Layout](../../aspose.diagram/diagram/layout/)(LayoutOptions) | Lägger ut formerna och/eller omdirigerar anslutningarna för alla diagramssidor. |
| [Print](../../aspose.diagram/diagram/print/#print)() | Skriver ut hela dokumentet till standardskrivaren. |
| [Print](../../aspose.diagram/diagram/print/#print_2)(PrinterSettings) |  |
| [Print](../../aspose.diagram/diagram/print/#print_1)(PrintSaveOptions) | Skriver ut hela dokumentet till standardskrivaren. |
| [Print](../../aspose.diagram/diagram/print/#print_6)(string) | Skriv ut hela dokumentet till den angivna skrivaren, med den standard (utan användargränssnitt) utskriftskontrollen. |
| [Print](../../aspose.diagram/diagram/print/#print_3)(PrinterSettings, PrintSaveOptions) |  |
| [Print](../../aspose.diagram/diagram/print/#print_4)(PrinterSettings, string) | Skriver ut dokumentet enligt de angivna skrivarinställningarna, med den standard (utan användargränssnitt) utskriftskontrollen och ett dokumentnamn. |
| [Print](../../aspose.diagram/diagram/print/#print_7)(string, PrintSaveOptions) | Skriv ut hela dokumentet till den angivna skrivaren, med den standard (utan användargränssnitt) utskriftskontrollen. |
| [Print](../../aspose.diagram/diagram/print/#print_8)(string, string) | Skriver ut dokumentet, med den standard (utan användargränssnitt) utskriftskontrollen och ett dokumentnamn. |
| [Print](../../aspose.diagram/diagram/print/#print_5)(PrinterSettings, string, PrintSaveOptions) | Skriver ut dokumentet enligt de angivna skrivarinställningarna, med den standard (utan användargränssnitt) utskriftskontrollen och ett dokumentnamn. |
| [Print](../../aspose.diagram/diagram/print/#print_9)(string, string, PrintSaveOptions) | Skriver ut dokumentet, med den standard (utan användargränssnitt) utskriftskontrollen och ett dokumentnamn. |
| [Refresh](../../aspose.diagram/diagram/refresh/)() | Anropar Refresh-metoden för alla DataRecordSet i Diagrammet. |
| [RemoveHiddenInformation](../../aspose.diagram/diagram/removehiddeninformation/)(int) | Ta bort oanvänd information |
| [RemoveMacro](../../aspose.diagram/diagram/removemacro/)() | Tar bort VBA/makro från detta diagram. |
| [Save](../../aspose.diagram/diagram/save/#save)(Stream, SaveFileFormat) | Sparar diagramdata till strömmen. |
| [Save](../../aspose.diagram/diagram/save/#save_1)(Stream, SaveOptions) | Sparar diagrammet till en ström med de angivna sparalternativen. |
| [Save](../../aspose.diagram/diagram/save/#save_2)(string, SaveFileFormat) | Sparar diagramdata till filen. |
| [Save](../../aspose.diagram/diagram/save/#save_3)(string, SaveOptions) | Sparar dokumentet till en fil med de angivna sparalternativen. |
| static [Export](../../aspose.diagram/diagram/export/#export)(Stream, Stream) | Exporterar diagrammet från vsd-ström till vdw-strömformat. Ej implementerat ännu. |
| static [Export](../../aspose.diagram/diagram/export/#export_1)(Stream, string) | Exporterar diagrammet från vsd-ström till *.vdw-filformat. Ej implementerat ännu. |
| static [Export](../../aspose.diagram/diagram/export/#export_2)(string, Stream) | Exporterar diagrammet från vsd-fil till vdw-strömformat. Ej implementerat ännu. |
| static [Export](../../aspose.diagram/diagram/export/#export_3)(string, string) | Exporterar diagrammet från vsd till vdw-format. Ej implementerat ännu. |

### Se även

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


