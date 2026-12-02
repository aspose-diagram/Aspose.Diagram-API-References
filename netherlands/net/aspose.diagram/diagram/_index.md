---
title: "Klassendiagram"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Diagram‑klasse. Hoofdelement van de Visio‑objecthiërarchie"
type: docs
url: /nl/net/aspose.diagram/diagram/
---
## Diagram class

Hoofdelement van de Visio-objectenhiërarchie.

```csharp
public class Diagram : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Diagram](diagram/#constructor)() | De standaardconstructor. |
| [Diagram](diagram/#constructor_1)(Stream) | Publieke klasse‑constructor, laadt het diagram vanuit de stream. |
| [Diagram](diagram/#constructor_4)(string) | Publieke klasse‑constructor, laadt het diagram vanuit het bestand. |
| [Diagram](diagram/#constructor_2)(Stream, LoadFileFormat) | Publieke klasse‑constructor, laadt het diagram vanuit de stream met een vooraf gedefinieerd formaat. |
| [Diagram](diagram/#constructor_3)(Stream, LoadOptions) | Publieke klasse‑constructor, laadt het diagram vanuit de stream met vooraf gedefinieerde laad‑bestandopties. |
| [Diagram](diagram/#constructor_5)(string, LoadFileFormat) | Publieke klasse‑constructor, laadt het diagram vanuit het bestand met een vooraf gedefinieerd formaat. |
| [Diagram](diagram/#constructor_6)(string, LoadOptions) | Publieke klasse‑constructor, laadt het diagram vanuit het bestand met vooraf gedefinieerde laad‑bestandopties. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [ActivePage](../../aspose.diagram/diagram/activepage/) { get; } | Specificeert de actieve pagina |
| [Buildnum](../../aspose.diagram/diagram/buildnum/) { get; set; } | Het build‑nummer van de Visio‑instantie die is gebruikt om het document te maken. |
| [Colors](../../aspose.diagram/diagram/colors/) { get; } | Bevat de kleurtabel van het document. Elk document bevat één kleurtabel, die de 24 standaardkleuren opsomt die beschikbaar zijn voor toepassing op objecten zoals vormen, tekst en lagen in het document. |
| [DataConnections](../../aspose.diagram/diagram/dataconnections/) { get; } | Bevat de DataConnection‑elementen voor het document. |
| [DataRecordSets](../../aspose.diagram/diagram/datarecordsets/) { get; } | De collectie van DataRecordset‑objecten die zijn gekoppeld aan een Document‑object. |
| [DocLangID](../../aspose.diagram/diagram/doclangid/) { get; set; } | De unieke ID van de gebruikersinterface‑taal die de gebruiker heeft opgegeven in Microsoft Office 2010 Taalvoorkeuren. |
| [DocumentProps](../../aspose.diagram/diagram/documentprops/) { get; } | Bevat documenteigenschapselementen zoals de titel, auteur en dergelijke van het document. |
| [DocumentSettings](../../aspose.diagram/diagram/documentsettings/) { get; } | Bevat elementen die documentinstellingen specificeren. |
| [DocumentSheet](../../aspose.diagram/diagram/documentsheet/) { get; } | Specificeert de ShapeSheet-structuur van een document. |
| [EmailRoutingData](../../aspose.diagram/diagram/emailroutingdata/) { get; set; } | Bevat een MIME (Multipurpose Internet Mail Extensions) gecodeerde MAPI‑e‑mail‑routeringsstrook voor het document. |
| [EventItems](../../aspose.diagram/diagram/eventitems/) { get; } | Bevat een EventItem‑element voor elk evenement waarop een object moet reageren. |
| [FontDirs](../../aspose.diagram/diagram/fontdirs/) { set; } | Geeft het pad van de map Fonts aan |
| [Fonts](../../aspose.diagram/diagram/fonts/) { get; } | Bevat een collectie van Font‑elementen |
| [HeaderFooter](../../aspose.diagram/diagram/headerfooter/) { get; } | Bevat elementen voor de kop- en voettekst van een document. |
| [InterruptMonitor](../../aspose.diagram/diagram/interruptmonitor/) { get; set; } | Haalt en stelt de onderbrekingsmonitor in. |
| [Key](../../aspose.diagram/diagram/key/) { get; set; } | Geeft aan of het document buiten Visio is gewijzigd. Indien aanwezig zal Visio de inhoud van het bestand volledig testen. Laat weg voor bestanden die u buiten Visio maakt. |
| [Masters](../../aspose.diagram/diagram/masters/) { get; } | Collectie Master‑objecten. |
| [Metric](../../aspose.diagram/diagram/metric/) { get; set; } | Of metrische eenheden in de tekening moeten worden gebruikt. Stel dit attribuut in op True (1) om metrische eenheden te gebruiken; stel het in op False (0) om Engelse eenheden te gebruiken. |
| [Pages](../../aspose.diagram/diagram/pages/) { get; } | Collectie Page‑objecten. |
| [RibbonX](../../aspose.diagram/diagram/ribbonx/) { get; set; } | De Ribbon‑XML‑string die aan het document wordt doorgegeven om de ribbon‑gebruikersinterface aan te passen. |
| [SolutionXMLs](../../aspose.diagram/diagram/solutionxmls/) { get; } | XML‑waarde. |
| [Start](../../aspose.diagram/diagram/start/) { get; set; } | Geeft aan of het document buiten Visio is gewijzigd. Indien aanwezig zal Visio de inhoud van het bestand volledig testen. Laat weg voor bestanden die u buiten Visio maakt. |
| [StyleSheets](../../aspose.diagram/diagram/stylesheets/) { get; } | Collectie StyleSheet-objecten. |
| [UserCustomUI](../../aspose.diagram/diagram/usercustomui/) { get; set; } | De Ribbon XML-string die aan het document wordt doorgegeven om de Quick Access-werkbalk of het lint aan te passen. |
| [Validation](../../aspose.diagram/diagram/validation/) { get; } | Slaat informatie op over diagramvalidatie voor het document. |
| [VbaProject](../../aspose.diagram/diagram/vbaproject/) { get; } | Haalt de VbaProject[`VbaProject`](./vbaproject/). |
| [VbProjectData](../../aspose.diagram/diagram/vbprojectdata/) { get; set; } | Bevat de Microsoft Visual Basic for Applications-projectgegevens in MIME (Multipurpose Internet Mail Extensions)-gecodeerd formaat. |
| [Version](../../aspose.diagram/diagram/version/) { get; set; } | Het versienummer van de Visio-instantie. Microsoft Visio 2010 = 14. |
| [Windows](../../aspose.diagram/diagram/windows/) { get; } | Bevat de Window-elementen voor een document. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster)(Diagram, string) | Voegt master toe aan diagram vanuit bron-diagram op basis van de Name of NameU van de master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_1)(Stream, int) | Voegt master toe aan diagram vanuit sjabloon-stream op basis van de ID van de master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_2)(Stream, string) | Voegt master toe aan diagram vanuit sjabloon-stream op basis van de Name of NameU van de master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_3)(string, int) | Voegt master toe aan diagram vanuit sjabloon-bestand op basis van de ID van de master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_4)(string, string) | Voegt master toe aan diagram vanuit sjabloon-bestand op basis van de Name of NameU van de master. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape)(Shape, string, int) | Voegt een vorm, gemaakt door een master, toe aan een specifieke pagina. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_2)(double, double, string, int) | Voegt een vorm, gemaakt door een master, toe aan een pagina met gedefinieerde PinX en PinY. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_1)(double, double, double, double, string, int) | Voegt een vorm, gemaakt door een master, toe aan een pagina met gedefinieerde PinX, PinY, Breedte en Hoogte. |
| [Combine](../../aspose.diagram/diagram/combine/)(Diagram) | Combineert een ander Diagram-object. |
| [CopyTheme](../../aspose.diagram/diagram/copytheme/)(Diagram) | Kopieert Theme van een bron-Diagram. |
| [Dispose](../../aspose.diagram/diagram/dispose/)() | Voert door de applicatie gedefinieerde taken uit die verband houden met het vrijgeven, loslaten of resetten van niet-beheerde bronnen. |
| [GetDefaultFontDir](../../aspose.diagram/diagram/getdefaultfontdir/)() | Haal het pad van de map Default Fonts op |
| [GetUnusedStyles](../../aspose.diagram/diagram/getunusedstyles/)() | Haal ongebruikte Styles op |
| [HasHiddenInfo](../../aspose.diagram/diagram/hashiddeninfo/)() | Geeft aan of dit diagram verborgen informatie bevat. |
| [Layout](../../aspose.diagram/diagram/layout/)(LayoutOptions) | Rangschikt de vormen en/of leidt de connectoren opnieuw voor alle pagina's van het diagram. |
| [Print](../../aspose.diagram/diagram/print/#print)() | Print het volledige document naar de standaardprinter. |
| [Print](../../aspose.diagram/diagram/print/#print_2)(PrinterSettings) |  |
| [Print](../../aspose.diagram/diagram/print/#print_1)(PrintSaveOptions) | Print het volledige document naar de standaardprinter. |
| [Print](../../aspose.diagram/diagram/print/#print_6)(string) | Print het volledige document naar de opgegeven printer, met de standaard (geen gebruikersinterface) printcontroller. |
| [Print](../../aspose.diagram/diagram/print/#print_3)(PrinterSettings, PrintSaveOptions) |  |
| [Print](../../aspose.diagram/diagram/print/#print_4)(PrinterSettings, string) | Print het document volgens de opgegeven printerinstellingen, met de standaard (geen gebruikersinterface) printcontroller en een documentnaam. |
| [Print](../../aspose.diagram/diagram/print/#print_7)(string, PrintSaveOptions) | Print het volledige document naar de opgegeven printer, met de standaard (geen gebruikersinterface) printcontroller. |
| [Print](../../aspose.diagram/diagram/print/#print_8)(string, string) | Print het document, met de standaard (geen gebruikersinterface) printcontroller en een documentnaam. |
| [Print](../../aspose.diagram/diagram/print/#print_5)(PrinterSettings, string, PrintSaveOptions) | Print het document volgens de opgegeven printerinstellingen, met de standaard (geen gebruikersinterface) printcontroller en een documentnaam. |
| [Print](../../aspose.diagram/diagram/print/#print_9)(string, string, PrintSaveOptions) | Print het document, met de standaard (geen gebruikersinterface) printcontroller en een documentnaam. |
| [Refresh](../../aspose.diagram/diagram/refresh/)() | Roept de Refresh-methode aan voor alle DataRecordSet in het Diagram. |
| [RemoveHiddenInformation](../../aspose.diagram/diagram/removehiddeninformation/)(int) | Verwijder ongebruikte informatie |
| [RemoveMacro](../../aspose.diagram/diagram/removemacro/)() | Verwijdert VBA/macro uit dit diagram. |
| [Save](../../aspose.diagram/diagram/save/#save)(Stream, SaveFileFormat) | Slaat de diagramgegevens op in de stream. |
| [Save](../../aspose.diagram/diagram/save/#save_1)(Stream, SaveOptions) | Slaat het diagram op in een stream met de opgegeven opslagopties. |
| [Save](../../aspose.diagram/diagram/save/#save_2)(string, SaveFileFormat) | Slaat de diagramgegevens op in het bestand. |
| [Save](../../aspose.diagram/diagram/save/#save_3)(string, SaveOptions) | Slaat het document op in een bestand met de opgegeven opslagopties. |
| static [Export](../../aspose.diagram/diagram/export/#export)(Stream, Stream) | Exporteert het diagram van een vsd‑stream naar vdw‑streamformaat. Nog niet geïmplementeerd. |
| static [Export](../../aspose.diagram/diagram/export/#export_1)(Stream, string) | Exporteert het diagram van een vsd‑stream naar *.vdw‑bestandsformaat. Nog niet geïmplementeerd. |
| static [Export](../../aspose.diagram/diagram/export/#export_2)(string, Stream) | Exporteert het diagram van een vsd‑bestand naar vdw‑streamformaat. Nog niet geïmplementeerd. |
| static [Export](../../aspose.diagram/diagram/export/#export_3)(string, string) | Exporteert het diagram van vsd naar vdw‑formaat. Nog niet geïmplementeerd. |

### Zie ook

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


