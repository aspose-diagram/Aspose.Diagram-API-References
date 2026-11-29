---
title: "Vorm"
second_title: "Aspose.Diagram voor Java API-referentie"
description: "Bevat elementen die een vorm definiëren in een Masterpagina of groepvormelement."
type: docs
weight: 378
url: /nl/java/com.aspose.diagram/shape/
---

**Inheritance:**
java.lang.Object
```
public class Shape
```

Bevat elementen die een vorm definiëren in een Master-, Pagina- of groepsvormelement.
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [Shape()](#Shape--) | Constructor. |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [bringForward()](#bringForward--) | Verplaatst de vorm één positie naar voren in de z-volgorde. |
| [bringToFront()](#bringToFront--) | Brengt de vorm naar de voorgrond van de z-volgorde. |
| [centerDrawing()](#centerDrawing--) | Centreer de vorm ten opzichte van de omvang van de pagina |
| [connectedShapes(int flag, String categoryFilter)](#connectedShapes-int-java.lang.String-) | Retourneert een array die de identifiers (ID's) van de vormen bevat die met de vorm zijn verbonden. |
| [convertToGroup()](#convertToGroup--) | Converteert een selectie of een object uit een andere toepassing (een gekoppeld of ingebed object) naar een groep. |
| [copy(Shape source)](#copy-com.aspose.diagram.Shape-) |  |
| [dependsOnShapes()](#dependsOnShapes--) | Retourneert een array die de identifiers van de vormen bevat die afhankelijk zijn van een vorm. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActiveXControl()](#getActiveXControl--) | Haalt de ActiveX-besturingselement op. |
| [getActs()](#getActs--) | Bevat een verzameling van Act-elementen. |
| [getAlign()](#getAlign--) | Geeft de uitlijning van een vorm ten opzichte van de gids of gidspunt waaraan de vorm is geplakt. |
| [getChars()](#getChars--) | Bevat een verzameling van Char-elementen. |
| [getClass()](#getClass--) |  |
| [getClippingPath()](#getClippingPath--) | Bevat de tekenreekswaarde van Clipping Path. |
| [getConnectionABCDs()](#getConnectionABCDs--) | Bevat een verzameling van ConnectionABCD-elementen. |
| [getConnections()](#getConnections--) | Bevat een verzameling van Connection-elementen. |
| [getConnectorRule()](#getConnectorRule--) | Retourneert een connectorRule die de vorm-id en verbinding bevat die met de vorm zijn verbonden. |
| [getConnectorsType()](#getConnectorsType--) | Haal het type Connectors op |
| [getContainerProperties()](#getContainerProperties--) | Bevat de ContainerProperties van de vorm. |
| [getControlData()](#getControlData--) | Haalt de gegevens van de besturingselement op. |
| [getControls()](#getControls--) | Bevat een verzameling Control-elementen. |
| [getData1()](#getData1--) | Bevat een willekeurige tekenreekswaarde die wordt gebruikt om aanvullende informatie over een vorm te leveren. |
| [getData2()](#getData2--) | Bevat een willekeurige tekenreekswaarde die wordt gebruikt om aanvullende informatie over een vorm te leveren. |
| [getData3()](#getData3--) | Bevat een willekeurige tekenreekswaarde die wordt gebruikt om aanvullende informatie over een vorm te leveren. |
| [getDel()](#getDel--) | Een vlag die aangeeft of het element lokaal is verwijderd. |
| [getDiagram()](#getDiagram--) | Hoofdelement van de Visio-objecthiërarchie. |
| [getDisplayText()](#getDisplayText--) | Haal de tekst op die op de interface wordt weergegeven |
| [getEvent()](#getEvent--) | Bevat elementen die formules specificeren die vormgebeurtenissen regelen. |
| [getFields()](#getFields--) | Bevat een verzameling Field-elementen. |
| [getFill()](#getFill--) | Bevat de huidige opvulopmaakwaarden voor de vorm en de slagschaduw van de vorm, inclusief patroon, voorgrondkleur en achtergrondkleur. |
| [getFillStyle()](#getFillStyle--) | StyleSheet waaruit deze vorm de opvulopmaak erft. |
| [getForeign()](#getForeign--) | Bevat elementen die de breedte en hoogte specificeren van een object uit een ander programma dat in een Microsoft Visio-document wordt gebruikt. |
| [getForeignData()](#getForeignData--) | Bevat een MIME (Multipurpose Internet Mail Extensions) gecodeerde BLOB met afbeeldingsgegevens, zoals Windows-metabestand, bitmap of OLE-gegevens. |
| [getGeoms()](#getGeoms--) | Bevat een verzameling Geom-elementen. |
| [getGroup()](#getGroup--) | Bevat elementen die regelen hoe je vormen aan een groep toevoegt, leden van een groep verplaatst en groepen selecteert. |
| [getHelp()](#getHelp--) | Bevat elementen die het Help-bestandonderwerp en de copyrightinformatie van het Shape‑element specificeren. |
| [getHyperlinks()](#getHyperlinks--) | Bevat een verzameling Hyperlink-elementen. |
| [getID()](#getID--) | De unieke ID van het element binnen het bovenliggende element. |
| [getImage()](#getImage--) | Bevat de gamma-, helderheids-, contrast-, vervagings-, verscherpings-, ruisonderdrukkings- en transparantiewaarden voor een bitmap. |
| [getInheritActs()](#getInheritActs--) | Bevat de acties voor de vorm die worden geërfd door de mastervorm. |
| [getInheritChars()](#getInheritChars--) | Bevat de tekenwaarden voor de vorm die worden geërfd door de mastervorm. |
| [getInheritConnections()](#getInheritConnections--) | Bevat de verbindingen voor de vorm die worden geërfd door de mastervorm. |
| [getInheritControls()](#getInheritControls--) | Bevat de besturingselementen voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritEvent()](#getInheritEvent--) | Bevat het evenement voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritFields()](#getInheritFields--) | Bevat de velden voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritFill()](#getInheritFill--) | Bevat de opvulopmaakwaarden voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm. |
| [getInheritGeoms()](#getInheritGeoms--) | Bevat de Geoms-waarden voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritGroup()](#getInheritGroup--) |  |
| [getInheritHelp()](#getInheritHelp--) | Bevat de help voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritHyperlinks()](#getInheritHyperlinks--) | Bevat de hyperlinks voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritLayerMem()](#getInheritLayerMem--) | Bevat de LayerMem voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritLayout()](#getInheritLayout--) | Bevat de lay-out voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritLine()](#getInheritLine--) | Bevat de lijnopmaakwaarden voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm. |
| [getInheritMisc()](#getInheritMisc--) | Bevat de diversen voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritParas()](#getInheritParas--) | Bevat de paragrafen voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm. |
| [getInheritProps()](#getInheritProps--) | Bevat de eigenschappen voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritProtection()](#getInheritProtection--) | Bevat de bescherming voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritScratchs()](#getInheritScratchs--) | Bevat de scratchs voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritTabs()](#getInheritTabs--) | Bevat de tabbladen voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm. |
| [getInheritTextBlock()](#getInheritTextBlock--) | Bevat de tekstblokwaarden voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm. |
| [getInheritTextXForm()](#getInheritTextXForm--) | Bevat de textxform-waarden voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm. |
| [getInheritUsers()](#getInheritUsers--) | Bevat de gebruikers voor de vorm die wordt geërfd door de mastervorm. |
| [getInheritXForm()](#getInheritXForm--) |  |
| [getInheritXForm1D()](#getInheritXForm1D--) |  |
| [getLayerMem()](#getLayerMem--) | Bevat het LayerMember-element, dat elke laag specificeert waaraan de vorm is toegewezen. |
| [getLayout()](#getLayout--) | Bevat elementen die de plaatsing van vormen en de routeringsinstellingen van connectoren regelen. |
| [getLine()](#getLine--) | Bevat elementen die lijneigenschappen voor een vorm regelen, zoals patroon, dikte en kleur. |
| [getLineStyle()](#getLineStyle--) | Stijlblad waarvan deze vorm de lijnopmaak erft |
| [getMaster()](#getMaster--) | De master waarvan de vorm zijn gegevens erft. |
| [getMasterShape()](#getMasterShape--) | Dit attribuut mag alleen aanwezig zijn in vormen die lid zijn van een groepsvorm, en de groep is een instantie van een master. |
| [getMisc()](#getMisc--) | Bevat elementen die het Help-bestandonderwerp en de copyrightinformatie van het Shape‑element specificeren. |
| [getName()](#getName--) | De naam van het element. |
| [getNameU()](#getNameU--) | De universele naam van het element. |
| [getOneD()](#getOneD--) | Bepaalt of de vorm zich gedraagt als een één-dimensionaal (1-D) object. |
| [getPage()](#getPage--) | Hoofdelement van de Visio-objecthiërarchie. |
| [getParas()](#getParas--) | Bevat een verzameling van Para-elementen. |
| [getParentShape()](#getParentShape--) | Ouder van de vorm. |
| [getProps()](#getProps--) | Bevat een verzameling Prop-elementen. |
| [getProtection()](#getProtection--) | Vergrendeling helpt onbedoelde wijzigingen aan de vorm te voorkomen, maar voorkomt niet dat Microsoft Visio waarden reset in andere omstandigheden. |
| [getPureText()](#getPureText--) | Haal de tekstreeks op |
| [getRelationFlag(Shape shape)](#getRelationFlag-com.aspose.diagram.Shape-) | Retourneert RelationFlag die de relatie van één vorm tot een andere vorm vertegenwoordigt. |
| [getRelationShapeCollection()](#getRelationShapeCollection--) | Retourneert RelationShapeCollection die de relatievormen van één vorm vertegenwoordigt. |
| [getRootShape()](#getRootShape--) | Retourneert de bovenliggende vorm van een instantie als deze vorm deel uitmaakt van een master-instantie. |
| [getScratchs()](#getScratchs--) | Bevat een verzameling Scratch-elementen. |
| [getShapes()](#getShapes--) | Bevat een collectie van Shape-elementen. |
| [getSmartTagDefs()](#getSmartTagDefs--) | Bevat een verzameling van SmartTagDef-elementen. |
| [getTabsCollection()](#getTabsCollection--) | Bevat een collectie van Tab-elementen. |
| [getText()](#getText--) | Bevat de tekst van een vorm. |
| [getTextBlock()](#getTextBlock--) | Bevat elementen die de uitlijning, marges en standaard tabstopposities van tekst in een tekstblok van een vorm specificeren. |
| [getTextStyle()](#getTextStyle--) | StyleSheet waaruit deze vorm tekstopmaak erft. |
| [getTextXForm()](#getTextXForm--) | Bevat elementen die positioneringsinformatie over een tekstblok van een vorm specificeren. |
| [getThreeDFormat()](#getThreeDFormat--) | Haalt de ThreeDFormat op. |
| [getTwoD()](#getTwoD--) | Bepaalt of de vorm zich gedraagt als een tweedimensionaal (2-D) object. |
| [getType()](#getType--) | Het type van een vorm. |
| [getUniqueID()](#getUniqueID--) | Een GUID (globaal unieke identifier) toegewezen aan de vorm. |
| [getUsers()](#getUsers--) | Bevat een verzameling User-elementen. |
| [getXForm()](#getXForm--) | Bevat elementen die algemene positioneringsinformatie over een vorm specificeren. |
| [getXForm1D()](#getXForm1D--) | Bevat x- en y-coördinaten van het beginpunt en eindpunt van een 1-D-vorm. |
| [getZOrderIndex()](#getZOrderIndex--) | Retourneert de index van een vorm in de z-volgorde, behalve de gidsvorm. |
| [gluedShapes(int flag, String categoryFilter, Shape otherShape)](#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-) | Retourneert een array die de identifiers bevat van de vormen die aan een vorm zijn geplakt. |
| [hasThemeColor()](#hasThemeColor--) | Haalt op of de vorm themakleur heeft. |
| [hashCode()](#hashCode--) |  |
| [isConnected(Shape shape)](#isConnected-com.aspose.diagram.Shape-) | Geeft aan of deze twee vormen met elkaar verbonden zijn. |
| [isContain(Shape shape)](#isContain-com.aspose.diagram.Shape-) | Geeft aan of deze vorm een andere vorm bevat. |
| [isGlued(Shape shape)](#isGlued-com.aspose.diagram.Shape-) | Geeft aan of deze twee vormen aan elkaar geplakt zijn. |
| [isInGroup()](#isInGroup--) | Geeft aan of deze vorm zich in een groepsvorm bevindt. |
| [isIntersect(Shape shape)](#isIntersect-com.aspose.diagram.Shape-) | Geeft aan of deze vorm een andere vorm kruist. |
| [move(double dX, double dY)](#move-double-double-) | Verplaatst de vorm met dX en dY inches vanaf de huidige positie. |
| [moveTo(double newPinX, double newPinY)](#moveTo-double-double-) | Verplaatst de vorm naar een nieuwe absolute positie op de pagina. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshData()](#refreshData--) |  |
| [refreshData(CalculateOptions options)](#refreshData-com.aspose.diagram.CalculateOptions-) | Vernieuwt de positie van de vorm, inclusief xform, connection en geom, bij het wijzigen van de tekst van de vorm of van anderen. |
| [replaceText(String text, String replaceText)](#replaceText-java.lang.String-java.lang.String-) | Vervang de tekstreeks van een vorm. |
| [sendBackward()](#sendBackward--) | Verplaatst de vorm één positie terug in de z-volgorde. |
| [sendToBack()](#sendToBack--) | Verplaatst de vorm naar de achterkant van de z-volgorde. |
| [setAngle(double angle)](#setAngle-double-) | Stelt een nieuwe hoek van de vorm in. |
| [setClippingPath(String value)](#setClippingPath-java.lang.String-) | Voor de beschrijving van deze eigenschap, zie [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--) |
| [setConnectorJumpValue(int code, int style)](#setConnectorJumpValue-int-int-) | Stel de Jump-codewaarde en Jump-stijlwaarde in voor Connector |
| [setConnectorsType(int type)](#setConnectorsType-int-) | Stel Connectors type in |
| [setContainerProperties(ContainerProperties value)](#setContainerProperties-com.aspose.diagram.ContainerProperties-) | Voor de beschrijving van deze eigenschap, zie [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--) |
| [setData1(String value)](#setData1-java.lang.String-) | Voor de beschrijving van deze eigenschap, zie [getData1()](../../com.aspose.diagram/shape\#getData1--) |
| [setData2(String value)](#setData2-java.lang.String-) | Voor de beschrijving van deze eigenschap, zie [getData2()](../../com.aspose.diagram/shape\#getData2--) |
| [setData3(String value)](#setData3-java.lang.String-) | Voor de beschrijving van deze eigenschap, zie [getData3()](../../com.aspose.diagram/shape\#getData3--) |
| [setDel(int value)](#setDel-int-) | Voor de beschrijving van deze eigenschap, zie [getDel()](../../com.aspose.diagram/shape\#getDel--) |
| [setDiagram(Diagram value)](#setDiagram-com.aspose.diagram.Diagram-) | Voor de beschrijving van deze eigenschap, zie [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--) |
| [setEvent(Event value)](#setEvent-com.aspose.diagram.Event-) | Voor de beschrijving van deze eigenschap, zie [getEvent()](../../com.aspose.diagram/shape\#getEvent--) |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | Voor de beschrijving van deze eigenschap, zie [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--) |
| [setHeight(double height)](#setHeight-double-) | Stelt de nieuwe hoogte van de vorm in. |
| [setID(long value)](#setID-long-) | Voor de beschrijving van deze eigenschap, zie [getID()](../../com.aspose.diagram/shape\#getID--) |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | Voor de beschrijving van deze eigenschap, zie [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--) |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | Voor de beschrijving van deze eigenschap, zie [getMaster()](../../com.aspose.diagram/shape\#getMaster--) |
| [setMasterShape(Shape value)](#setMasterShape-com.aspose.diagram.Shape-) | Voor de beschrijving van deze eigenschap, zie [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--) |
| [setName(String value)](#setName-java.lang.String-) | Voor de beschrijving van deze eigenschap, zie [getName()](../../com.aspose.diagram/shape\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | Voor de beschrijving van deze eigenschap, zie [getNameU()](../../com.aspose.diagram/shape\#getNameU--) |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | Voor de beschrijving van deze eigenschap, zie [getPage()](../../com.aspose.diagram/shape\#getPage--) |
| [setParentShape(Shape value)](#setParentShape-com.aspose.diagram.Shape-) | Voor de beschrijving van deze eigenschap, zie [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--) |
| [setPresetTheme(int value)](#setPresetTheme-int-) | Pas een vooraf ingestelde thema toe op deze vorm |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | Pas een vooraf ingestelde thema-variant quickstyle toe op deze vorm |
| [setPresetThemeStyleMatrics(int styleIndex, int colorIndex)](#setPresetThemeStyleMatrics-int-int-) | pply een vooraf ingestelde thema-variant quickstyle naar deze vorm, zoals thema‑stijlenopties in de vervolgkeuzelijst van vormstijlen |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | Pas een vooraf ingestelde thema-variant toe op deze vorm |
| [setProps(PropCollection value)](#setProps-com.aspose.diagram.PropCollection-) | Voor de beschrijving van deze eigenschap, zie [getProps()](../../com.aspose.diagram/shape\#getProps--) |
| [setText(Text value)](#setText-com.aspose.diagram.Text-) | Voor de beschrijving van deze eigenschap, zie [getText()](../../com.aspose.diagram/shape\#getText--) |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | Voor de beschrijving van deze eigenschap, zie [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--) |
| [setTwoD(boolean value)](#setTwoD-boolean-) | Voor de beschrijving van deze eigenschap, zie [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--) |
| [setType(int value)](#setType-int-) | Voor de beschrijving van deze eigenschap, zie [getType()](../../com.aspose.diagram/shape\#getType--) |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | Voor de beschrijving van deze eigenschap, zie [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--) |
| [setWidth(double width)](#setWidth-double-) | Stelt de nieuwe breedte van de vorm in. |
| [setXForm(XForm value)](#setXForm-com.aspose.diagram.XForm-) | Voor de beschrijving van deze eigenschap, zie [getXForm()](../../com.aspose.diagram/shape\#getXForm--) |
| [setXForm1D(XForm1D value)](#setXForm1D-com.aspose.diagram.XForm1D-) | Voor de beschrijving van deze eigenschap, zie [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--) |
| [toHTML(InputStream stream, HTMLSaveOptions options)](#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-) | Maakt de shape-html en slaat deze op in een stream in het opgegeven formaat. |
| [toHTML(OutputStream stream, HTMLSaveOptions options)](#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-) | Maakt de shape-html en slaat deze op in een stream in het opgegeven formaat. |
| [toHTML(String fileName, HTMLSaveOptions options)](#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-) | Maakt de html en slaat deze op in een bestand. |
| [toImage(InputStream stream, ImageSaveOptions options)](#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-) | Maakt de shape-afbeelding en slaat deze op in een stream in het opgegeven formaat. |
| [toImage(OutputStream stream, ImageSaveOptions options)](#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-) | Maakt de shape-afbeelding en slaat deze op in een stream in het opgegeven formaat. |
| [toImage(String imageFile, ImageSaveOptions options)](#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-) | Maakt de shape-afbeelding en slaat deze op in een bestand. |
| [toPdf(InputStream stream)](#toPdf-java.io.InputStream-) | Maakt de shape-pdf en slaat deze op in een stream. |
| [toPdf(OutputStream stream)](#toPdf-java.io.OutputStream-) | Maakt de shape-pdf en slaat deze op in een stream. |
| [toPdf(String fileName)](#toPdf-java.lang.String-) | Slaat de shape op in een pdf-bestand. |
| [toString()](#toString--) |  |
| [toSvg(String fileName, SVGSaveOptions options)](#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-) | Slaat de shape op in een svg-bestand. |
| [ungroup()](#ungroup--) | Groep opheffen |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Shape() {#Shape--}
```
public Shape()
```


Constructor.

### bringForward() {#bringForward--}
```
public void bringForward()
```


Verplaatst de vorm één positie naar voren in de z-volgorde.

### bringToFront() {#bringToFront--}
```
public void bringToFront()
```


Brengt de vorm naar de voorgrond van de z-volgorde.

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


Centreer de vorm ten opzichte van de omvang van de pagina

### connectedShapes(int flag, String categoryFilter) {#connectedShapes-int-java.lang.String-}
```
public long[] connectedShapes(int flag, String categoryFilter)
```


Retourneert een array die de identifiers (ID's) van de vormen bevat die met de vorm zijn verbonden.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| vlag | int | Filtert de array van geretourneerde shape-ID's op basis van de richting van de connectoren. Zie Opmerkingen voor mogelijke waarden Aspose.Diagram.ConnectedShapesFlags. |
| categoryFilter | java.lang.String | Filtert de array van geretourneerde shape-ID's door deze te beperken tot de ID's van shapes die overeenkomen met de opgegeven categoryString. |

**Returns:**
long[] - ID's arraylong.
### convertToGroup() {#convertToGroup--}
```
public void convertToGroup()
```


Converteert een selectie of een object uit een andere toepassing (een gekoppeld of ingebed object) naar een groep.

### copy(Shape source) {#copy-com.aspose.diagram.Shape-}
```
public void copy(Shape source)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| source | [Shape](../../com.aspose.diagram/shape) | Bronvorm |

### dependsOnShapes() {#dependsOnShapes--}
```
public long[] dependsOnShapes()
```


Retourneert een array die de identifiers van de vormen bevat die afhankelijk zijn van een vorm.

**Returns:**
long[] - ID's arraylong.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getActiveXControl() {#getActiveXControl--}
```
public ActiveXControl getActiveXControl()
```


Haalt de ActiveX-besturingselement op.

**Returns:**
[ActiveXControl](../../com.aspose.diagram/activexcontrol)
### getActs() {#getActs--}
```
public ActCollection getActs()
```


Bevat een verzameling van Act-elementen.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getAlign() {#getAlign--}
```
public Align getAlign()
```


Geeft de uitlijning van een vorm aan ten opzichte van de gids of gids-punt waaraan de vorm is vastgeplakt. Het Align-element verschijnt alleen voor vormen die aan gidsen of gids-punten zijn vastgeplakt.

**Returns:**
[Align](../../com.aspose.diagram/align)
### getChars() {#getChars--}
```
public CharCollection getChars()
```


Bevat een verzameling van Char-elementen.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClippingPath() {#getClippingPath--}
```
public String getClippingPath()
```


Bevat de tekenreekswaarde van Clipping Path.

**Returns:**
java.lang.String
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


Bevat een verzameling van ConnectionABCD-elementen.

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


Bevat een verzameling van Connection-elementen.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getConnectorRule() {#getConnectorRule--}
```
public ConnectorRule getConnectorRule()
```


Retourneert een connectorRule die de vorm-id en verbinding bevat die met de vorm zijn verbonden.

**Returns:**
[ConnectorRule](../../com.aspose.diagram/connectorrule) - ConnectorRule.
### getConnectorsType() {#getConnectorsType--}
```
public int getConnectorsType()
```


Haal het type Connectors op

**Returns:**
int
### getContainerProperties() {#getContainerProperties--}
```
public ContainerProperties getContainerProperties()
```


Bevat de ContainerProperties van de vorm.

**Returns:**
[ContainerProperties](../../com.aspose.diagram/containerproperties)
### getControlData() {#getControlData--}
```
public byte[] getControlData()
```


Haalt de gegevens van de besturingselement op.

**Returns:**
byte[]
### getControls() {#getControls--}
```
public ControlCollection getControls()
```


Bevat een verzameling Control-elementen.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getData1() {#getData1--}
```
public String getData1()
```


Bevat een willekeurige tekenreekswaarde die wordt gebruikt om aanvullende informatie over een vorm te leveren.

**Returns:**
java.lang.String
### getData2() {#getData2--}
```
public String getData2()
```


Bevat een willekeurige tekenreekswaarde die wordt gebruikt om aanvullende informatie over een vorm te leveren.

**Returns:**
java.lang.String
### getData3() {#getData3--}
```
public String getData3()
```


Bevat een willekeurige tekenreekswaarde die wordt gebruikt om aanvullende informatie over een vorm te leveren.

**Returns:**
java.lang.String
### getDel() {#getDel--}
```
public int getDel()
```


Een vlag die aangeeft of het element lokaal is verwijderd. Een waarde van 1 geeft aan dat het element lokaal is verwijderd.

**Returns:**
int
### getDiagram() {#getDiagram--}
```
public Diagram getDiagram()
```


Hoofdelement van de Visio-objecthiërarchie.

**Returns:**
[Diagram](../../com.aspose.diagram/diagram)
### getDisplayText() {#getDisplayText--}
```
public String getDisplayText()
```


Haal de tekst op die op de interface wordt weergegeven

**Returns:**
java.lang.String
### getEvent() {#getEvent--}
```
public Event getEvent()
```


Bevat elementen die formules specificeren die vormgebeurtenissen regelen.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFields() {#getFields--}
```
public FieldCollection getFields()
```


Bevat een verzameling Field-elementen.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getFill() {#getFill--}
```
public Fill getFill()
```


Bevat de huidige opvulopmaakwaarden voor de vorm en de slagschaduw van de vorm, inclusief patroon, voorgrondkleur en achtergrondkleur.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


StyleSheet waaruit deze vorm de opvulopmaak erft.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


Bevat elementen die de breedte en hoogte van een object uit een ander programma specificeren dat in een Microsoft Visio‑document wordt gebruikt. Bevat ook elementen die de afstand specificeren waarmee de afbeelding van het object binnen zijn randen wordt verschoven.

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


Bevat een MIME (Multipurpose Internet Mail Extensions) gecodeerde BLOB met afbeeldingsgegevens, zoals Windows-metabestand, bitmap of OLE-gegevens.

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getGeoms() {#getGeoms--}
```
public GeomCollection getGeoms()
```


Bevat een verzameling Geom-elementen.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getGroup() {#getGroup--}
```
public Group getGroup()
```


Bevat elementen die regelen hoe je vormen aan een groep toevoegt, leden van een groep verplaatst en groepen selecteert.

**Returns:**
[Group](../../com.aspose.diagram/group)
### getHelp() {#getHelp--}
```
public Help getHelp()
```


Bevat elementen die het Help-bestandonderwerp en de copyrightinformatie van het Shape‑element specificeren.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getHyperlinks() {#getHyperlinks--}
```
public HyperlinkCollection getHyperlinks()
```


Bevat een verzameling Hyperlink-elementen.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getID() {#getID--}
```
public long getID()
```


De unieke ID van het element binnen het bovenliggende element.

**Returns:**
long
### getImage() {#getImage--}
```
public Image getImage()
```


Bevat de gamma-, helderheids-, contrast-, vervagings-, verscherpings-, ruisonderdrukkings- en transparantiewaarden voor een bitmap.

**Returns:**
[Image](../../com.aspose.diagram/image)
### getInheritActs() {#getInheritActs--}
```
public ActCollection getInheritActs()
```


Bevat de acties voor de vorm die worden geërfd door de mastervorm.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getInheritChars() {#getInheritChars--}
```
public CharCollection getInheritChars()
```


Bevat de tekenwaarden voor de vorm die worden geërfd door de mastervorm.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getInheritConnections() {#getInheritConnections--}
```
public ConnectionCollection getInheritConnections()
```


Bevat de verbindingen voor de vorm die worden geërfd door de mastervorm.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getInheritControls() {#getInheritControls--}
```
public ControlCollection getInheritControls()
```


Bevat de besturingselementen voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getInheritEvent() {#getInheritEvent--}
```
public Event getInheritEvent()
```


Bevat het evenement voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getInheritFields() {#getInheritFields--}
```
public FieldCollection getInheritFields()
```


Bevat de velden voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getInheritFill() {#getInheritFill--}
```
public Fill getInheritFill()
```


Bevat de opvulopmaakwaarden voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getInheritGeoms() {#getInheritGeoms--}
```
public GeomCollection getInheritGeoms()
```


Bevat de Geoms-waarden voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getInheritGroup() {#getInheritGroup--}
```
public Group getInheritGroup()
```




**Returns:**
[Group](../../com.aspose.diagram/group)
### getInheritHelp() {#getInheritHelp--}
```
public Help getInheritHelp()
```


Bevat de help voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getInheritHyperlinks() {#getInheritHyperlinks--}
```
public HyperlinkCollection getInheritHyperlinks()
```


Bevat de hyperlinks voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getInheritLayerMem() {#getInheritLayerMem--}
```
public LayerMem getInheritLayerMem()
```


Bevat de LayerMem voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getInheritLayout() {#getInheritLayout--}
```
public Layout getInheritLayout()
```


Bevat de lay-out voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getInheritLine() {#getInheritLine--}
```
public Line getInheritLine()
```


Bevat de lijnopmaakwaarden voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm.

**Returns:**
[Line](../../com.aspose.diagram/line)
### getInheritMisc() {#getInheritMisc--}
```
public Misc getInheritMisc()
```


Bevat de diversen voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getInheritParas() {#getInheritParas--}
```
public ParaCollection getInheritParas()
```


Bevat de paragrafen voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getInheritProps() {#getInheritProps--}
```
public PropCollection getInheritProps()
```


Bevat de eigenschappen voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getInheritProtection() {#getInheritProtection--}
```
public Protection getInheritProtection()
```


Bevat de bescherming voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getInheritScratchs() {#getInheritScratchs--}
```
public ScratchCollection getInheritScratchs()
```


Bevat de scratchs voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getInheritTabs() {#getInheritTabs--}
```
public TabsCollection getInheritTabs()
```


Bevat de tabbladen voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getInheritTextBlock() {#getInheritTextBlock--}
```
public TextBlock getInheritTextBlock()
```


Bevat de tekstblokwaarden voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getInheritTextXForm() {#getInheritTextXForm--}
```
public TextXForm getInheritTextXForm()
```


Bevat de textxform-waarden voor de vorm die wordt geërfd door de bovenliggende stijl en de mastervorm.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getInheritUsers() {#getInheritUsers--}
```
public UserCollection getInheritUsers()
```


Bevat de gebruikers voor de vorm die wordt geërfd door de mastervorm.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getInheritXForm() {#getInheritXForm--}
```
public XForm getInheritXForm()
```




**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getInheritXForm1D() {#getInheritXForm1D--}
```
public XForm1D getInheritXForm1D()
```




**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getLayerMem() {#getLayerMem--}
```
public LayerMem getLayerMem()
```


Bevat het LayerMember-element, dat elke laag specificeert waaraan de vorm is toegewezen.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getLayout() {#getLayout--}
```
public Layout getLayout()
```


Bevat elementen die de plaatsing van vormen en de routeringsinstellingen van connectoren regelen.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getLine() {#getLine--}
```
public Line getLine()
```


Bevat elementen die lijnattributen voor een vorm regelen, zoals patroon, gewicht en kleur. Deze elementen bepalen of de lijneinden worden opgemaakt (bijvoorbeeld met een pijlpunt), de grootte van de lijneinde‑opmaak, de straal van de afrondingscirkel die op de lijn wordt toegepast, en de lijneindstijl (rond of vierkant).

**Returns:**
[Line](../../com.aspose.diagram/line)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


Stijlblad waarvan deze vorm de lijnopmaak erft

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMaster() {#getMaster--}
```
public Master getMaster()
```


De master waarvan de vorm zijn gegevens erft.

**Returns:**
[Master](../../com.aspose.diagram/master)
### getMasterShape() {#getMasterShape--}
```
public Shape getMasterShape()
```


Dit attribuut kan alleen aanwezig zijn in shapes die leden zijn van een groepsshape, en de groep is een instantie van een master. Het attribuut bevat een ID die verwijst naar de overeenkomstige sub-shape in de master.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getMisc() {#getMisc--}
```
public Misc getMisc()
```


Bevat elementen die het Help-bestandonderwerp en de copyrightinformatie van het Shape‑element specificeren.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getName() {#getName--}
```
public String getName()
```


De naam van het element.

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


De universele naam van het element.

**Returns:**
java.lang.String
### getOneD() {#getOneD--}
```
public boolean getOneD()
```


Bepaalt of de shape zich gedraagt als een één-dimensionaal (1-D) object. Alleen-lezen.

**Returns:**
boolean
### getPage() {#getPage--}
```
public Page getPage()
```


Hoofdelement van de Visio-objecthiërarchie.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


Bevat een verzameling van Para-elementen.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getParentShape() {#getParentShape--}
```
public Shape getParentShape()
```


Ouder van de vorm.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getProps() {#getProps--}
```
public PropCollection getProps()
```


Bevat een verzameling Prop-elementen.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


Vergrendelen helpt onbedoelde wijzigingen aan de vorm te voorkomen, maar voorkomt niet dat Microsoft Visio waarden onder andere omstandigheden reset. Het beschermt ook niet tegen wijzigingen die in het ShapeSheet‑venster worden aangebracht.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getPureText() {#getPureText--}
```
public String getPureText()
```


Haal de tekstreeks op

**Returns:**
java.lang.String
### getRelationFlag(Shape shape) {#getRelationFlag-com.aspose.diagram.Shape-}
```
public int getRelationFlag(Shape shape)
```


Retourneert RelationFlag die de relatie van één vorm tot een andere vorm vertegenwoordigt.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | Vorm |

**Returns:**
int
### getRelationShapeCollection() {#getRelationShapeCollection--}
```
public RelationShapeCollection getRelationShapeCollection()
```


Retourneert RelationShapeCollection die de relatievormen van één vorm vertegenwoordigt.

**Returns:**
[RelationShapeCollection](../../com.aspose.diagram/relationshapecollection)
### getRootShape() {#getRootShape--}
```
public Shape getRootShape()
```


Retourneert de top-level shape van een instantie als deze shape deel uitmaakt van een master-instatie. Alleen-lezen.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getScratchs() {#getScratchs--}
```
public ScratchCollection getScratchs()
```


Bevat een verzameling Scratch-elementen.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Bevat een collectie van Shape-elementen.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmartTagDefs() {#getSmartTagDefs--}
```
public SmartTagDefCollection getSmartTagDefs()
```


Bevat een verzameling van SmartTagDef-elementen.

**Returns:**
[SmartTagDefCollection](../../com.aspose.diagram/smarttagdefcollection)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


Bevat een collectie van Tab-elementen.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getText() {#getText--}
```
public Text getText()
```


Bevat de tekst van een vorm.

**Returns:**
[Text](../../com.aspose.diagram/text)
### getTextBlock() {#getTextBlock--}
```
public TextBlock getTextBlock()
```


Bevat elementen die de uitlijning, marges en standaard tabstopposities van tekst in een tekstblok van een vorm specificeren.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


StyleSheet waaruit deze vorm tekstopmaak erft.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getTextXForm() {#getTextXForm--}
```
public TextXForm getTextXForm()
```


Bevat elementen die positioneringsinformatie over een tekstblok van een vorm specificeren.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getThreeDFormat() {#getThreeDFormat--}
```
public ThreeDFormat getThreeDFormat()
```


Haalt de ThreeDFormat op.

**Returns:**
[ThreeDFormat](../../com.aspose.diagram/threedformat)
### getTwoD() {#getTwoD--}
```
public boolean getTwoD()
```


Bepaalt of de vorm zich gedraagt als een tweedimensionaal (2-D) object.

**Returns:**
boolean
### getType() {#getType--}
```
public int getType()
```


Het type van een shape. Het kan een van de volgende waarden zijn: Group, Shape, Guide, of Foreign.

**Returns:**
int
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


Een GUID (globaal unieke identifier) toegewezen aan de vorm.

**Returns:**
java.util.UUID
### getUsers() {#getUsers--}
```
public UserCollection getUsers()
```


Bevat een verzameling User-elementen.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getXForm() {#getXForm--}
```
public XForm getXForm()
```


Bevat elementen die algemene positioneringsinformatie over een vorm specificeren.

**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getXForm1D() {#getXForm1D--}
```
public XForm1D getXForm1D()
```


Bevat x- en y-coördinaten van het beginpunt en eindpunt van een 1-D-vorm. Dit element verschijnt alleen voor 1-D-vormen.

**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getZOrderIndex() {#getZOrderIndex--}
```
public int getZOrderIndex()
```


Retourneert de index van een vorm in de z-volgorde, behalve de gidsvorm.

**Returns:**
int
### gluedShapes(int flag, String categoryFilter, Shape otherShape) {#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-}
```
public long[] gluedShapes(int flag, String categoryFilter, Shape otherShape)
```


Retourneert een array die de identifiers bevat van de vormen die aan een vorm zijn geplakt.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| vlag | int | De dimensionaliteit en directionele aard van de verbindingspunten van de vormen die moeten worden geretourneerd. Zie Opmerkingen voor mogelijke waarden Aspose.Diagram.GluedShapesFlags. |
| categoryFilter | java.lang.String | Filtert de array van geretourneerde shape-ID's door deze te beperken tot de ID's van shapes die overeenkomen met de opgegeven categoryString. |
| otherShape | [Shape](../../com.aspose.diagram/shape) | Optioneel: extra vorm waaraan geretourneerde vormen ook moeten worden vastgelijmd, kan [Shape](../../com.aspose.diagram/shape) of null zijn. |

**Returns:**
long[] - ID's arraylong.
### hasThemeColor() {#hasThemeColor--}
```
public boolean hasThemeColor()
```


Haalt op of de vorm themakleur heeft.

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isConnected(Shape shape) {#isConnected-com.aspose.diagram.Shape-}
```
public boolean isConnected(Shape shape)
```


Geeft aan of deze twee vormen met elkaar verbonden zijn.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | vorm |

**Returns:**
boolean
### isContain(Shape shape) {#isContain-com.aspose.diagram.Shape-}
```
public boolean isContain(Shape shape)
```


Geeft aan of deze vorm een andere vorm bevat.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### isGlued(Shape shape) {#isGlued-com.aspose.diagram.Shape-}
```
public boolean isGlued(Shape shape)
```


Geeft aan of deze twee vormen aan elkaar geplakt zijn.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | vorm |

**Returns:**
boolean
### isInGroup() {#isInGroup--}
```
public boolean isInGroup()
```


Geeft aan of deze vorm zich in een groepsvorm bevindt.

**Returns:**
boolean
### isIntersect(Shape shape) {#isIntersect-com.aspose.diagram.Shape-}
```
public boolean isIntersect(Shape shape)
```


Geeft aan of deze vorm een andere vorm kruist.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### move(double dX, double dY) {#move-double-double-}
```
public void move(double dX, double dY)
```


Verplaatst de vorm met dX en dY inches vanaf de huidige positie.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| dX | double | X offset double. |
| dY | double | Y offset double. |

### moveTo(double newPinX, double newPinY) {#moveTo-double-double-}
```
public void moveTo(double newPinX, double newPinY)
```


Verplaatst de vorm naar een nieuwe absolute positie op de pagina.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| newPinX | double | Nieuwe x-coördinaat van de pin van de vorm (centrum van rotatie) in relatie tot de oorsprong van de bovenliggende vorm. double. |
| newPinY | double | Nieuwe y-coördinaat van de pin van de vorm (centrum van rotatie) in relatie tot de oorsprong van de bovenliggende vorm. double. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### refreshData() {#refreshData--}
```
public void refreshData()
```




### refreshData(CalculateOptions options) {#refreshData-com.aspose.diagram.CalculateOptions-}
```
public void refreshData(CalculateOptions options)
```


Vernieuwt de positie van de vorm inclusief xform, verbinding en geom bij het wijzigen van de tekst van de vorm of van anderen. We verzamelen de gegevens van de vorm, zoals de tekst van de vorm, en berekenen vervolgens de positie van de vorm. Deze methode wordt alleen gebruikt om de gegevens van de vorm te vernieuwen.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| options | [CalculateOptions](../../com.aspose.diagram/calculateoptions) |  |

### replaceText(String text, String replaceText) {#replaceText-java.lang.String-java.lang.String-}
```
public void replaceText(String text, String replaceText)
```


Vervang de tekstreeks van een vorm.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tekst | java.lang.String |  |
| replaceText | java.lang.String |  |

### sendBackward() {#sendBackward--}
```
public void sendBackward()
```


Verplaatst de vorm één positie terug in de z-volgorde.

### sendToBack() {#sendToBack--}
```
public void sendToBack()
```


Verplaatst de vorm naar de achterkant van de z-volgorde.

### setAngle(double angle) {#setAngle-double-}
```
public void setAngle(double angle)
```


Stelt een nieuwe hoek van de vorm in. De eenheid van de hoek is radiaal.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| hoek | double | Nieuwe hoek waarvan de eenheid radiaal is, niet graad. double. |

### setClippingPath(String value) {#setClippingPath-java.lang.String-}
```
public void setClippingPath(String value)
```


Voor de beschrijving van deze eigenschap, zie [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### setConnectorJumpValue(int code, int style) {#setConnectorJumpValue-int-int-}
```
public void setConnectorJumpValue(int code, int style)
```


Stel de Jump-codewaarde en Jump-stijlwaarde in voor Connector

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| code | int | Jump Code-waarde |
| stijl | int | Jump Code-stijl |

### setConnectorsType(int type) {#setConnectorsType-int-}
```
public void setConnectorsType(int type)
```


Stel Connectors type in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| type | int | Connectors type waarde |

### setContainerProperties(ContainerProperties value) {#setContainerProperties-com.aspose.diagram.ContainerProperties-}
```
public void setContainerProperties(ContainerProperties value)
```


Voor de beschrijving van deze eigenschap, zie [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [ContainerProperties](../../com.aspose.diagram/containerproperties) |  |

### setData1(String value) {#setData1-java.lang.String-}
```
public void setData1(String value)
```


Voor de beschrijving van deze eigenschap, zie [getData1()](../../com.aspose.diagram/shape\#getData1--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### setData2(String value) {#setData2-java.lang.String-}
```
public void setData2(String value)
```


Voor de beschrijving van deze eigenschap, zie [getData2()](../../com.aspose.diagram/shape\#getData2--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### setData3(String value) {#setData3-java.lang.String-}
```
public void setData3(String value)
```


Voor de beschrijving van deze eigenschap, zie [getData3()](../../com.aspose.diagram/shape\#getData3--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Voor de beschrijving van deze eigenschap, zie [getDel()](../../com.aspose.diagram/shape\#getDel--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### setDiagram(Diagram value) {#setDiagram-com.aspose.diagram.Diagram-}
```
public void setDiagram(Diagram value)
```


Voor de beschrijving van deze eigenschap, zie [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [Diagram](../../com.aspose.diagram/diagram) |  |

### setEvent(Event value) {#setEvent-com.aspose.diagram.Event-}
```
public void setEvent(Event value)
```


Voor de beschrijving van deze eigenschap, zie [getEvent()](../../com.aspose.diagram/shape\#getEvent--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [Event](../../com.aspose.diagram/event) |  |

### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


Voor de beschrijving van deze eigenschap, zie [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setHeight(double height) {#setHeight-double-}
```
public void setHeight(double height)
```


Stelt de nieuwe hoogte van de vorm in.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| hoogte | double | Nieuwe hoogte double. |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


Voor de beschrijving van deze eigenschap, zie [getID()](../../com.aspose.diagram/shape\#getID--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | long |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


Voor de beschrijving van deze eigenschap, zie [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


Voor de beschrijving van deze eigenschap, zie [getMaster()](../../com.aspose.diagram/shape\#getMaster--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setMasterShape(Shape value) {#setMasterShape-com.aspose.diagram.Shape-}
```
public void setMasterShape(Shape value)
```


Voor de beschrijving van deze eigenschap, zie [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Voor de beschrijving van deze eigenschap, zie [getName()](../../com.aspose.diagram/shape\#getName--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Voor de beschrijving van deze eigenschap, zie [getNameU()](../../com.aspose.diagram/shape\#getNameU--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


Voor de beschrijving van deze eigenschap, zie [getPage()](../../com.aspose.diagram/shape\#getPage--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentShape(Shape value) {#setParentShape-com.aspose.diagram.Shape-}
```
public void setParentShape(Shape value)
```


Voor de beschrijving van deze eigenschap, zie [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


Pas een vooraf ingestelde thema toe op deze vorm

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


Pas een vooraf ingestelde thema-variant quickstyle toe op deze vorm

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### setPresetThemeStyleMatrics(int styleIndex, int colorIndex) {#setPresetThemeStyleMatrics-int-int-}
```
public void setPresetThemeStyleMatrics(int styleIndex, int colorIndex)
```


pply een vooraf ingestelde thema-variant quickstyle naar deze vorm, zoals thema‑stijlenopties in de vervolgkeuzelijst van vormstijlen

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| styleIndex | int | de rij van stijlmatrices |
| colorIndex | int | de kolom van stijlmatrices |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


Pas een vooraf ingestelde thema-variant toe op deze vorm

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### setProps(PropCollection value) {#setProps-com.aspose.diagram.PropCollection-}
```
public void setProps(PropCollection value)
```


Voor de beschrijving van deze eigenschap, zie [getProps()](../../com.aspose.diagram/shape\#getProps--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [PropCollection](../../com.aspose.diagram/propcollection) |  |

### setText(Text value) {#setText-com.aspose.diagram.Text-}
```
public void setText(Text value)
```


Voor de beschrijving van deze eigenschap, zie [getText()](../../com.aspose.diagram/shape\#getText--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [Text](../../com.aspose.diagram/text) |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


Voor de beschrijving van deze eigenschap, zie [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setTwoD(boolean value) {#setTwoD-boolean-}
```
public void setTwoD(boolean value)
```


Voor de beschrijving van deze eigenschap, zie [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | boolean |  |

### setType(int value) {#setType-int-}
```
public void setType(int value)
```


Voor de beschrijving van deze eigenschap, zie [getType()](../../com.aspose.diagram/shape\#getType--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


Voor de beschrijving van deze eigenschap, zie [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.util.UUID |  |

### setWidth(double width) {#setWidth-double-}
```
public void setWidth(double width)
```


Stelt de nieuwe breedte van de vorm in.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| breedte | double | Nieuwe widthdouble. |

### setXForm(XForm value) {#setXForm-com.aspose.diagram.XForm-}
```
public void setXForm(XForm value)
```


Voor de beschrijving van deze eigenschap, zie [getXForm()](../../com.aspose.diagram/shape\#getXForm--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [XForm](../../com.aspose.diagram/xform) |  |

### setXForm1D(XForm1D value) {#setXForm1D-com.aspose.diagram.XForm1D-}
```
public void setXForm1D(XForm1D value)
```


Voor de beschrijving van deze eigenschap, zie [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [XForm1D](../../com.aspose.diagram/xform1d) |  |

### toHTML(InputStream stream, HTMLSaveOptions options) {#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(InputStream stream, HTMLSaveOptions options)
```


Maakt de shape-html en slaat deze op in een stream in het opgegeven formaat.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | java.io.InputStream | De uitvoerstroom. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Aanvullende HTML-creatieopties |

### toHTML(OutputStream stream, HTMLSaveOptions options) {#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(OutputStream stream, HTMLSaveOptions options)
```


Maakt de shape-html en slaat deze op in een stream in het opgegeven formaat.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | java.io.OutputStream | De uitvoerstroom. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Aanvullende HTML-creatieopties |

### toHTML(String fileName, HTMLSaveOptions options) {#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(String fileName, HTMLSaveOptions options)
```


Maakt de html en slaat deze op in een bestand.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| fileName | java.lang.String | De bestandsnaam met volledig pad. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | HTML-opslagopties |

### toImage(InputStream stream, ImageSaveOptions options) {#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(InputStream stream, ImageSaveOptions options)
```


Maakt de shape-afbeelding en slaat deze op in een stream in het opgegeven formaat.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | java.io.InputStream | De uitvoerstroom. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Aanvullende afbeeldingscreatieopties |

### toImage(OutputStream stream, ImageSaveOptions options) {#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(OutputStream stream, ImageSaveOptions options)
```


Maakt de shape-afbeelding en slaat deze op in een stream in het opgegeven formaat.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | java.io.OutputStream | De uitvoerstroom. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Aanvullende afbeeldingscreatieopties |

### toImage(String imageFile, ImageSaveOptions options) {#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(String imageFile, ImageSaveOptions options)
```


Maakt de vormafbeelding en slaat deze op in een bestand. De extensie van de bestandsnaam bepaalt het formaat van de afbeelding.

Het formaat van de afbeelding wordt gespecificeerd door de extensie van de bestandsnaam te gebruiken. Bijvoorbeeld, als u "myfile.png" opgeeft, wordt de afbeelding opgeslagen in het PNG-formaat. De volgende bestandsextensies worden herkend: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| imageFile | java.lang.String | De afbeeldingsbestandsnaam met volledig pad. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Aanvullende afbeeldingscreatieopties |

### toPdf(InputStream stream) {#toPdf-java.io.InputStream-}
```
public void toPdf(InputStream stream)
```


Maakt de shape-pdf en slaat deze op in een stream.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | java.io.InputStream | De uitvoerstroom. |

### toPdf(OutputStream stream) {#toPdf-java.io.OutputStream-}
```
public void toPdf(OutputStream stream)
```


Maakt de shape-pdf en slaat deze op in een stream.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | java.io.OutputStream | De uitvoerstroom. |

### toPdf(String fileName) {#toPdf-java.lang.String-}
```
public void toPdf(String fileName)
```


Slaat de shape op in een pdf-bestand.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| fileName | java.lang.String | de pdf-bestandsnaam met volledig pad |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toSvg(String fileName, SVGSaveOptions options) {#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-}
```
public void toSvg(String fileName, SVGSaveOptions options)
```


Slaat de shape op in een svg-bestand.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| fileName | java.lang.String | de svg-bestandsnaam met volledig pad |
| options | [SVGSaveOptions](../../com.aspose.diagram/svgsaveoptions) | Svg-opslagopties |

### ungroup() {#ungroup--}
```
public void ungroup()
```


Groep opheffen

### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

