---
title: "Form"
second_title: "Aspose.Diagram for Java API-Referenz"
description: "Enthält Elemente, die eine Form in einer Masterseite oder einem Gruppenformen-Element definieren."
type: docs
weight: 378
url: /de/java/com.aspose.diagram/shape/
---

**Inheritance:**
java.lang.Object
```
public class Shape
```

Enthält Elemente, die eine Form in einem Master-, Seiten- oder Gruppenelement definieren.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [Shape()](#Shape--) | Konstruktor. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [bringForward()](#bringForward--) | Verschiebt die Form um eine Position nach vorne in der Z-Reihenfolge. |
| [bringToFront()](#bringToFront--) | Verschiebt die Form an die Vorderseite der Z-Reihenfolge. |
| [centerDrawing()](#centerDrawing--) | Zentriert die Form relativ zur Ausdehnung der Seite |
| [connectedShapes(int flag, String categoryFilter)](#connectedShapes-int-java.lang.String-) | Gibt ein Array zurück, das die Kennungen (IDs) der Formen enthält, die mit der Form verbunden sind. |
| [convertToGroup()](#convertToGroup--) | Konvertiert eine Auswahl oder ein Objekt aus einer anderen Anwendung (ein verknüpftes oder eingebettetes Objekt) in eine Gruppe. |
| [copy(Shape source)](#copy-com.aspose.diagram.Shape-) |  |
| [dependsOnShapes()](#dependsOnShapes--) | Gibt ein Array zurück, das die Kennungen der Formen enthält, die von einer Form abhängen. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActiveXControl()](#getActiveXControl--) | Ruft das ActiveX-Steuerelement ab. |
| [getActs()](#getActs--) | Enthält eine Sammlung von Act-Elementen. |
| [getAlign()](#getAlign--) | Gibt die Ausrichtung einer Form relativ zu der Führungslinie oder dem Führungspunkt an, an dem die Form befestigt ist. |
| [getChars()](#getChars--) | Enthält eine Sammlung von Char-Elementen. |
| [getClass()](#getClass--) |  |
| [getClippingPath()](#getClippingPath--) | Enthält den Zeichenkettenwert des Beschneidungspfads. |
| [getConnectionABCDs()](#getConnectionABCDs--) | Enthält eine Sammlung von ConnectionABCD-Elementen. |
| [getConnections()](#getConnections--) | Enthält eine Sammlung von Connection-Elementen. |
| [getConnectorRule()](#getConnectorRule--) | Gibt ein connectorRule zurück, das die Form-ID und die Verbindung enthält, die mit der Form verbunden sind. |
| [getConnectorsType()](#getConnectorsType--) | Connector-Typ abrufen |
| [getContainerProperties()](#getContainerProperties--) | Enthält die ContainerProperties der Form. |
| [getControlData()](#getControlData--) | Ruft die Daten des Steuerelements ab. |
| [getControls()](#getControls--) | Enthält eine Sammlung von Control-Elementen. |
| [getData1()](#getData1--) | Enthält einen beliebigen Zeichenkettenwert, der verwendet wird, um zusätzliche Informationen über eine Form bereitzustellen. |
| [getData2()](#getData2--) | Enthält einen beliebigen Zeichenkettenwert, der verwendet wird, um zusätzliche Informationen über eine Form bereitzustellen. |
| [getData3()](#getData3--) | Enthält einen beliebigen Zeichenkettenwert, der verwendet wird, um zusätzliche Informationen über eine Form bereitzustellen. |
| [getDel()](#getDel--) | Ein Flag, das angibt, ob das Element lokal gelöscht wurde. |
| [getDiagram()](#getDiagram--) | Root-Element der Visio-Objekt-Hierarchie. |
| [getDisplayText()](#getDisplayText--) | Den Text abrufen, der in der Benutzeroberfläche angezeigt wird |
| [getEvent()](#getEvent--) | Enthält Elemente, die Formeln angeben, die Formereignisse steuern. |
| [getFields()](#getFields--) | Enthält eine Sammlung von Feld-Elementen. |
| [getFill()](#getFill--) | Enthält die aktuellen Füllformatierungswerte für die Form und den Formschatten, einschließlich Muster, Vordergrundfarbe und Hintergrundfarbe. |
| [getFillStyle()](#getFillStyle--) | StyleSheet, von dem diese Form die Füllformatierung erbt. |
| [getForeign()](#getForeign--) | Enthält Elemente, die die Breite und Höhe eines Objekts aus einem anderen Programm angeben, das in einem Microsoft Visio-Dokument verwendet wird. |
| [getForeignData()](#getForeignData--) | Enthält einen MIME (Multipurpose Internet Mail Extensions) codierten BLOB von Bilddaten, wie Windows-Metadatei, Bitmap oder OLE-Daten. |
| [getGeoms()](#getGeoms--) | Enthält eine Sammlung von Geom-Elementen. |
| [getGroup()](#getGroup--) | Enthält Elemente, die steuern, wie Sie Formen zu einer Gruppe hinzufügen, Gruppenmitglieder verschieben und Gruppen auswählen. |
| [getHelp()](#getHelp--) | Enthält Elemente, die das Hilfedatei‑Thema und die Urheber‑Informationen des Shape‑Elements angeben. |
| [getHyperlinks()](#getHyperlinks--) | Enthält eine Sammlung von Hyperlink-Elementen. |
| [getID()](#getID--) | Die eindeutige ID des Elements innerhalb seines übergeordneten Elements. |
| [getImage()](#getImage--) | Enthält die Gamma-, Helligkeits-, Kontrast-, Unschärfe-, Schärfungs-, Rauschunterdrückungs- und Transparenzwerte für ein Bitmap. |
| [getInheritActs()](#getInheritActs--) | Enthält die Aktionen für die Form, die von der Master-Form geerbt werden. |
| [getInheritChars()](#getInheritChars--) | Enthält die Zeichenwerte für die Form, die von der Master-Form geerbt werden. |
| [getInheritConnections()](#getInheritConnections--) | Enthält die Verbindungen für die Form, die von der Master-Form geerbt werden. |
| [getInheritControls()](#getInheritControls--) | Enthält die Steuerelemente für die Form, die von der Master-Form geerbt werden. |
| [getInheritEvent()](#getInheritEvent--) | Enthält das Ereignis für die Form, die von der Master-Form geerbt wird. |
| [getInheritFields()](#getInheritFields--) | Enthält die Felder für die Form, die von der Master-Form geerbt werden. |
| [getInheritFill()](#getInheritFill--) | Enthält die Füllformatierungswerte für die Form, die vom übergeordneten Stil und der Master-Form geerbt werden. |
| [getInheritGeoms()](#getInheritGeoms--) | Enthält die Geoms-Werte für die Form, die von der Master-Form geerbt werden. |
| [getInheritGroup()](#getInheritGroup--) |  |
| [getInheritHelp()](#getInheritHelp--) | Enthält die Hilfe für die Form, die von der Master-Form geerbt wird. |
| [getInheritHyperlinks()](#getInheritHyperlinks--) | Enthält die Hyperlinks für die Form, die von der Master-Form geerbt werden. |
| [getInheritLayerMem()](#getInheritLayerMem--) | Enthält das LayerMem für die Form, die von der Master-Form geerbt wird. |
| [getInheritLayout()](#getInheritLayout--) | Enthält das Layout für die Form, die von der Master-Form geerbt wird. |
| [getInheritLine()](#getInheritLine--) | Enthält die Linienformatierungswerte für die Form, die vom übergeordneten Stil und der Master-Form geerbt werden. |
| [getInheritMisc()](#getInheritMisc--) | Enthält das Misc für die Form, die von der Master-Form geerbt wird. |
| [getInheritParas()](#getInheritParas--) | Enthält die Absätze für die Form, die vom übergeordneten Stil und der Master-Form geerbt werden. |
| [getInheritProps()](#getInheritProps--) | Enthält die Eigenschaften für die Form, die von der Master-Form geerbt werden. |
| [getInheritProtection()](#getInheritProtection--) | Enthält den Schutz für die Form, die von der Master-Form geerbt wird. |
| [getInheritScratchs()](#getInheritScratchs--) | Enthält die Scratchs für die Form, die von der Master-Form geerbt werden. |
| [getInheritTabs()](#getInheritTabs--) | Enthält die Registerkarten für die Form, die vom übergeordneten Stil und der Master-Form geerbt werden. |
| [getInheritTextBlock()](#getInheritTextBlock--) | Enthält die textblock-Werte für die Form, die vom übergeordneten Stil und der Master-Form ererbt werden. |
| [getInheritTextXForm()](#getInheritTextXForm--) | Enthält die textxform-Werte für die Form, die vom übergeordneten Stil und der Master-Form ererbt werden. |
| [getInheritUsers()](#getInheritUsers--) | Enthält die Benutzer für die Form, die von der Master-Form ererbt werden. |
| [getInheritXForm()](#getInheritXForm--) |  |
| [getInheritXForm1D()](#getInheritXForm1D--) |  |
| [getLayerMem()](#getLayerMem--) | Enthält das LayerMember-Element, das jede Ebene angibt, der die Form zugewiesen ist. |
| [getLayout()](#getLayout--) | Enthält Elemente, die die Platzierung von Formen und die Routing-Einstellungen von Verbindern steuern. |
| [getLine()](#getLine--) | Enthält Elemente, die Linieneigenschaften für eine Form steuern, wie Muster, Stärke und Farbe. |
| [getLineStyle()](#getLineStyle--) | StyleSheet, von dem diese Form die Linienformatierung erbt |
| [getMaster()](#getMaster--) | Der Master, von dem die Form ihre Daten erbt. |
| [getMasterShape()](#getMasterShape--) | Dieses Attribut kann nur in Formen vorhanden sein, die Mitglieder einer Gruppierungsform sind, und die Gruppe ist eine Instanz eines Masters. |
| [getMisc()](#getMisc--) | Enthält Elemente, die das Hilfedatei‑Thema und die Urheber‑Informationen des Shape‑Elements angeben. |
| [getName()](#getName--) | Der Name des Elements. |
| [getNameU()](#getNameU--) | Der universelle Name des Elements. |
| [getOneD()](#getOneD--) | Bestimmt, ob sich die Form wie ein eindimensionales (1‑D) Objekt verhält. |
| [getPage()](#getPage--) | Root-Element der Visio-Objekt-Hierarchie. |
| [getParas()](#getParas--) | Enthält eine Sammlung von Para-Elementen. |
| [getParentShape()](#getParentShape--) | Elternteil der Form. |
| [getProps()](#getProps--) | Enthält eine Sammlung von Prop-Elementen. |
| [getProtection()](#getProtection--) | Das Sperren hilft, unbeabsichtigte Änderungen an der Form zu verhindern, verhindert jedoch nicht, dass Microsoft Visio Werte unter anderen Umständen zurücksetzt. |
| [getPureText()](#getPureText--) | Hole die Textzeichenfolge |
| [getRelationFlag(Shape shape)](#getRelationFlag-com.aspose.diagram.Shape-) | Gibt RelationFlag zurück, das die Beziehung einer Form zu einer anderen Form darstellt. |
| [getRelationShapeCollection()](#getRelationShapeCollection--) | Gibt RelationShapeCollection zurück, das die Relationsformen einer Form darstellt. |
| [getRootShape()](#getRootShape--) | Gibt die übergeordnete Form einer Instanz zurück, wenn diese Form Teil einer Master-Instanz ist. |
| [getScratchs()](#getScratchs--) | Enthält eine Sammlung von Scratch-Elementen. |
| [getShapes()](#getShapes--) | Enthält eine Sammlung von Shape-Elementen. |
| [getSmartTagDefs()](#getSmartTagDefs--) | Enthält eine Sammlung von SmartTagDef-Elementen. |
| [getTabsCollection()](#getTabsCollection--) | Enthält eine Sammlung von Tab-Elementen. |
| [getText()](#getText--) | Enthält den Text einer Form. |
| [getTextBlock()](#getTextBlock--) | Enthält Elemente, die die Ausrichtung, Ränder und Standard-Tabstopp-Positionen des Textes in einem Textblock einer Form festlegen. |
| [getTextStyle()](#getTextStyle--) | StyleSheet, von dem diese Form die Textformatierung erbt. |
| [getTextXForm()](#getTextXForm--) | Enthält Elemente, die Positionsinformationen über den Textblock einer Form angeben. |
| [getThreeDFormat()](#getThreeDFormat--) | Liest das ThreeDFormat. |
| [getTwoD()](#getTwoD--) | Bestimmt, ob sich die Form wie ein zweidimensionales (2‑D) Objekt verhält. |
| [getType()](#getType--) | Der Typ einer Form. |
| [getUniqueID()](#getUniqueID--) | Eine GUID (global eindeutiger Bezeichner), die der Form zugewiesen ist. |
| [getUsers()](#getUsers--) | Enthält eine Sammlung von User-Elementen. |
| [getXForm()](#getXForm--) | Enthält Elemente, die allgemeine Positionsinformationen zu einer Form angeben. |
| [getXForm1D()](#getXForm1D--) | Enthält x‑ und y‑Koordinaten des Anfangs‑ und Endpunkts einer 1‑D‑Form. |
| [getZOrderIndex()](#getZOrderIndex--) | Gibt den Index einer Form in der Z-Reihenfolge zurück, ausgenommen die Leitform. |
| [gluedShapes(int flag, String categoryFilter, Shape otherShape)](#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-) | Gibt ein Array zurück, das die Bezeichner der Formen enthält, die an einer Form geklebt sind. |
| [hasThemeColor()](#hasThemeColor--) | Ermittelt, ob die Form eine Themenfarbe hat. |
| [hashCode()](#hashCode--) |  |
| [isConnected(Shape shape)](#isConnected-com.aspose.diagram.Shape-) | Zeigt an, ob diese beiden Formen verbunden sind. |
| [isContain(Shape shape)](#isContain-com.aspose.diagram.Shape-) | Zeigt an, ob diese Form eine andere Form enthält. |
| [isGlued(Shape shape)](#isGlued-com.aspose.diagram.Shape-) | Zeigt an, ob diese beiden Formen geklebt sind. |
| [isInGroup()](#isInGroup--) | Zeigt an, ob diese Form in einer Gruppierungsform ist. |
| [isIntersect(Shape shape)](#isIntersect-com.aspose.diagram.Shape-) | Gibt an, ob diese Form eine andere Form schneidet. |
| [move(double dX, double dY)](#move-double-double-) | Verschiebt die Form um dX und dY Zoll von der aktuellen Position. |
| [moveTo(double newPinX, double newPinY)](#moveTo-double-double-) | Verschiebt die Form an eine neue absolute Position auf der Seite. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshData()](#refreshData--) |  |
| [refreshData(CalculateOptions options)](#refreshData-com.aspose.diagram.CalculateOptions-) | Aktualisiert die Position der Form einschließlich xform, connection und geom, wenn der Text der Form oder anderer geändert wird. |
| [replaceText(String text, String replaceText)](#replaceText-java.lang.String-java.lang.String-) | Ersetzt die Textzeichenfolge einer Form. |
| [sendBackward()](#sendBackward--) | Verschiebt die Form um eine Position nach hinten in der Z‑Reihenfolge. |
| [sendToBack()](#sendToBack--) | Verschiebt die Form an das Ende der Z‑Reihenfolge. |
| [setAngle(double angle)](#setAngle-double-) | Setzt den neuen Winkel der Form. |
| [setClippingPath(String value)](#setClippingPath-java.lang.String-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--) |
| [setConnectorJumpValue(int code, int style)](#setConnectorJumpValue-int-int-) | Setzt den Jump‑Code‑Wert und den Jump‑Style‑Wert für den Connector. |
| [setConnectorsType(int type)](#setConnectorsType-int-) | Setzt den Typ der Connectoren. |
| [setContainerProperties(ContainerProperties value)](#setContainerProperties-com.aspose.diagram.ContainerProperties-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--) |
| [setData1(String value)](#setData1-java.lang.String-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getData1()](../../com.aspose.diagram/shape\#getData1--) |
| [setData2(String value)](#setData2-java.lang.String-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getData2()](../../com.aspose.diagram/shape\#getData2--) |
| [setData3(String value)](#setData3-java.lang.String-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getData3()](../../com.aspose.diagram/shape\#getData3--) |
| [setDel(int value)](#setDel-int-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getDel()](../../com.aspose.diagram/shape\#getDel--) |
| [setDiagram(Diagram value)](#setDiagram-com.aspose.diagram.Diagram-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--) |
| [setEvent(Event value)](#setEvent-com.aspose.diagram.Event-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getEvent()](../../com.aspose.diagram/shape\#getEvent--) |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--) |
| [setHeight(double height)](#setHeight-double-) | Setzt die neue Höhe der Form. |
| [setID(long value)](#setID-long-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getID()](../../com.aspose.diagram/shape\#getID--) |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--) |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getMaster()](../../com.aspose.diagram/shape\#getMaster--) |
| [setMasterShape(Shape value)](#setMasterShape-com.aspose.diagram.Shape-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--) |
| [setName(String value)](#setName-java.lang.String-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getName()](../../com.aspose.diagram/shape\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getNameU()](../../com.aspose.diagram/shape\#getNameU--) |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getPage()](../../com.aspose.diagram/shape\#getPage--) |
| [setParentShape(Shape value)](#setParentShape-com.aspose.diagram.Shape-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--) |
| [setPresetTheme(int value)](#setPresetTheme-int-) | Wenden Sie ein vordefiniertes Thema auf diese Form an. |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | Wenden Sie einen vordefinierten Themenvarianten-Quickstyle auf diese Form an. |
| [setPresetThemeStyleMatrics(int styleIndex, int colorIndex)](#setPresetThemeStyleMatrics-int-int-) | Wenden Sie einen vordefinierten Themenvarianten-Quickstyle auf diese Form an, wie die Themenstil-Optionen in der Dropdown-Liste der Formstile. |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | Wenden Sie eine vordefinierte Themenvariante auf diese Form an. |
| [setProps(PropCollection value)](#setProps-com.aspose.diagram.PropCollection-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getProps()](../../com.aspose.diagram/shape\#getProps--) |
| [setText(Text value)](#setText-com.aspose.diagram.Text-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getText()](../../com.aspose.diagram/shape\#getText--) |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--) |
| [setTwoD(boolean value)](#setTwoD-boolean-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--) |
| [setType(int value)](#setType-int-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getType()](../../com.aspose.diagram/shape\#getType--) |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--) |
| [setWidth(double width)](#setWidth-double-) | Setzt die neue Breite der Form. |
| [setXForm(XForm value)](#setXForm-com.aspose.diagram.XForm-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getXForm()](../../com.aspose.diagram/shape\#getXForm--) |
| [setXForm1D(XForm1D value)](#setXForm1D-com.aspose.diagram.XForm1D-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--) |
| [toHTML(InputStream stream, HTMLSaveOptions options)](#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-) | Erstellt das HTML der Form und speichert es in einem Stream im angegebenen Format. |
| [toHTML(OutputStream stream, HTMLSaveOptions options)](#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-) | Erstellt das HTML der Form und speichert es in einem Stream im angegebenen Format. |
| [toHTML(String fileName, HTMLSaveOptions options)](#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-) | Erstellt das HTML und speichert es in einer Datei. |
| [toImage(InputStream stream, ImageSaveOptions options)](#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-) | Erstellt das Bild der Form und speichert es in einem Stream im angegebenen Format. |
| [toImage(OutputStream stream, ImageSaveOptions options)](#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-) | Erstellt das Bild der Form und speichert es in einem Stream im angegebenen Format. |
| [toImage(String imageFile, ImageSaveOptions options)](#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-) | Erstellt das Bild der Form und speichert es in einer Datei. |
| [toPdf(InputStream stream)](#toPdf-java.io.InputStream-) | Erstellt das PDF der Form und speichert es in einem Stream. |
| [toPdf(OutputStream stream)](#toPdf-java.io.OutputStream-) | Erstellt das PDF der Form und speichert es in einem Stream. |
| [toPdf(String fileName)](#toPdf-java.lang.String-) | Speichert die Form in einer PDF-Datei. |
| [toString()](#toString--) |  |
| [toSvg(String fileName, SVGSaveOptions options)](#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-) | Speichert die Form in einer SVG-Datei. |
| [ungroup()](#ungroup--) | Form entgruppieren |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Shape() {#Shape--}
```
public Shape()
```


Konstruktor.

### bringForward() {#bringForward--}
```
public void bringForward()
```


Verschiebt die Form um eine Position nach vorne in der Z-Reihenfolge.

### bringToFront() {#bringToFront--}
```
public void bringToFront()
```


Verschiebt die Form an die Vorderseite der Z-Reihenfolge.

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


Zentriert die Form relativ zur Ausdehnung der Seite

### connectedShapes(int flag, String categoryFilter) {#connectedShapes-int-java.lang.String-}
```
public long[] connectedShapes(int flag, String categoryFilter)
```


Gibt ein Array zurück, das die Kennungen (IDs) der Formen enthält, die mit der Form verbunden sind.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Flag | int | Filtert das Array der zurückgegebenen Form-IDs nach der Richtung der Verbinder. Siehe Anmerkungen für mögliche Werte Aspose.Diagram.ConnectedShapesFlags. |
| categoryFilter | java.lang.String | Filtert das Array der zurückgegebenen Shape-IDs, indem es auf die IDs von Shapes beschränkt wird, die dem angegebenen categoryString entsprechen. |

**Returns:**
long[] - IDs-Array long.
### convertToGroup() {#convertToGroup--}
```
public void convertToGroup()
```


Konvertiert eine Auswahl oder ein Objekt aus einer anderen Anwendung (ein verknüpftes oder eingebettetes Objekt) in eine Gruppe.

### copy(Shape source) {#copy-com.aspose.diagram.Shape-}
```
public void copy(Shape source)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| source | [Shape](../../com.aspose.diagram/shape) | Quell-Shape |

### dependsOnShapes() {#dependsOnShapes--}
```
public long[] dependsOnShapes()
```


Gibt ein Array zurück, das die Kennungen der Formen enthält, die von einer Form abhängen.

**Returns:**
long[] - IDs-Array long.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getActiveXControl() {#getActiveXControl--}
```
public ActiveXControl getActiveXControl()
```


Ruft das ActiveX-Steuerelement ab.

**Returns:**
[ActiveXControl](../../com.aspose.diagram/activexcontrol)
### getActs() {#getActs--}
```
public ActCollection getActs()
```


Enthält eine Sammlung von Act-Elementen.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getAlign() {#getAlign--}
```
public Align getAlign()
```


Gibt die Ausrichtung einer Form in Bezug auf die Führungslinie oder den Führungspunkt an, an dem die Form befestigt ist. Das Align-Element erscheint nur für Formen, die an Führungslinien oder Führungspunkten befestigt sind.

**Returns:**
[Align](../../com.aspose.diagram/align)
### getChars() {#getChars--}
```
public CharCollection getChars()
```


Enthält eine Sammlung von Char-Elementen.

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


Enthält den Zeichenkettenwert des Beschneidungspfads.

**Returns:**
java.lang.String
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


Enthält eine Sammlung von ConnectionABCD-Elementen.

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


Enthält eine Sammlung von Connection-Elementen.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getConnectorRule() {#getConnectorRule--}
```
public ConnectorRule getConnectorRule()
```


Gibt ein connectorRule zurück, das die Form-ID und die Verbindung enthält, die mit der Form verbunden sind.

**Returns:**
[ConnectorRule](../../com.aspose.diagram/connectorrule) - ConnectorRule.
### getConnectorsType() {#getConnectorsType--}
```
public int getConnectorsType()
```


Connector-Typ abrufen

**Returns:**
int
### getContainerProperties() {#getContainerProperties--}
```
public ContainerProperties getContainerProperties()
```


Enthält die ContainerProperties der Form.

**Returns:**
[ContainerProperties](../../com.aspose.diagram/containerproperties)
### getControlData() {#getControlData--}
```
public byte[] getControlData()
```


Ruft die Daten des Steuerelements ab.

**Returns:**
byte[]
### getControls() {#getControls--}
```
public ControlCollection getControls()
```


Enthält eine Sammlung von Control-Elementen.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getData1() {#getData1--}
```
public String getData1()
```


Enthält einen beliebigen Zeichenkettenwert, der verwendet wird, um zusätzliche Informationen über eine Form bereitzustellen.

**Returns:**
java.lang.String
### getData2() {#getData2--}
```
public String getData2()
```


Enthält einen beliebigen Zeichenkettenwert, der verwendet wird, um zusätzliche Informationen über eine Form bereitzustellen.

**Returns:**
java.lang.String
### getData3() {#getData3--}
```
public String getData3()
```


Enthält einen beliebigen Zeichenkettenwert, der verwendet wird, um zusätzliche Informationen über eine Form bereitzustellen.

**Returns:**
java.lang.String
### getDel() {#getDel--}
```
public int getDel()
```


Ein Flag, das angibt, ob das Element lokal gelöscht wurde. Ein Wert von 1 bedeutet, dass das Element lokal gelöscht wurde.

**Returns:**
int
### getDiagram() {#getDiagram--}
```
public Diagram getDiagram()
```


Root-Element der Visio-Objekt-Hierarchie.

**Returns:**
[Diagram](../../com.aspose.diagram/diagram)
### getDisplayText() {#getDisplayText--}
```
public String getDisplayText()
```


Den Text abrufen, der in der Benutzeroberfläche angezeigt wird

**Returns:**
java.lang.String
### getEvent() {#getEvent--}
```
public Event getEvent()
```


Enthält Elemente, die Formeln angeben, die Formereignisse steuern.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFields() {#getFields--}
```
public FieldCollection getFields()
```


Enthält eine Sammlung von Feld-Elementen.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getFill() {#getFill--}
```
public Fill getFill()
```


Enthält die aktuellen Füllformatierungswerte für die Form und den Formschatten, einschließlich Muster, Vordergrundfarbe und Hintergrundfarbe.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


StyleSheet, von dem diese Form die Füllformatierung erbt.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


Enthält Elemente, die die Breite und Höhe eines aus einem anderen Programm stammenden Objekts in einem Microsoft Visio-Dokument angeben. Enthält außerdem Elemente, die den Abstand angeben, um den das Bild des Objekts innerhalb seiner Ränder verschoben ist.

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


Enthält einen MIME (Multipurpose Internet Mail Extensions) codierten BLOB von Bilddaten, wie Windows-Metadatei, Bitmap oder OLE-Daten.

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getGeoms() {#getGeoms--}
```
public GeomCollection getGeoms()
```


Enthält eine Sammlung von Geom-Elementen.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getGroup() {#getGroup--}
```
public Group getGroup()
```


Enthält Elemente, die steuern, wie Sie Formen zu einer Gruppe hinzufügen, Gruppenmitglieder verschieben und Gruppen auswählen.

**Returns:**
[Group](../../com.aspose.diagram/group)
### getHelp() {#getHelp--}
```
public Help getHelp()
```


Enthält Elemente, die das Hilfedatei‑Thema und die Urheber‑Informationen des Shape‑Elements angeben.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getHyperlinks() {#getHyperlinks--}
```
public HyperlinkCollection getHyperlinks()
```


Enthält eine Sammlung von Hyperlink-Elementen.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getID() {#getID--}
```
public long getID()
```


Die eindeutige ID des Elements innerhalb seines übergeordneten Elements.

**Returns:**
long
### getImage() {#getImage--}
```
public Image getImage()
```


Enthält die Gamma-, Helligkeits-, Kontrast-, Unschärfe-, Schärfungs-, Rauschunterdrückungs- und Transparenzwerte für ein Bitmap.

**Returns:**
[Image](../../com.aspose.diagram/image)
### getInheritActs() {#getInheritActs--}
```
public ActCollection getInheritActs()
```


Enthält die Aktionen für die Form, die von der Master-Form geerbt werden.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getInheritChars() {#getInheritChars--}
```
public CharCollection getInheritChars()
```


Enthält die Zeichenwerte für die Form, die von der Master-Form geerbt werden.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getInheritConnections() {#getInheritConnections--}
```
public ConnectionCollection getInheritConnections()
```


Enthält die Verbindungen für die Form, die von der Master-Form geerbt werden.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getInheritControls() {#getInheritControls--}
```
public ControlCollection getInheritControls()
```


Enthält die Steuerelemente für die Form, die von der Master-Form geerbt werden.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getInheritEvent() {#getInheritEvent--}
```
public Event getInheritEvent()
```


Enthält das Ereignis für die Form, die von der Master-Form geerbt wird.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getInheritFields() {#getInheritFields--}
```
public FieldCollection getInheritFields()
```


Enthält die Felder für die Form, die von der Master-Form geerbt werden.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getInheritFill() {#getInheritFill--}
```
public Fill getInheritFill()
```


Enthält die Füllformatierungswerte für die Form, die vom übergeordneten Stil und der Master-Form geerbt werden.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getInheritGeoms() {#getInheritGeoms--}
```
public GeomCollection getInheritGeoms()
```


Enthält die Geoms-Werte für die Form, die von der Master-Form geerbt werden.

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


Enthält die Hilfe für die Form, die von der Master-Form geerbt wird.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getInheritHyperlinks() {#getInheritHyperlinks--}
```
public HyperlinkCollection getInheritHyperlinks()
```


Enthält die Hyperlinks für die Form, die von der Master-Form geerbt werden.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getInheritLayerMem() {#getInheritLayerMem--}
```
public LayerMem getInheritLayerMem()
```


Enthält das LayerMem für die Form, die von der Master-Form geerbt wird.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getInheritLayout() {#getInheritLayout--}
```
public Layout getInheritLayout()
```


Enthält das Layout für die Form, die von der Master-Form geerbt wird.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getInheritLine() {#getInheritLine--}
```
public Line getInheritLine()
```


Enthält die Linienformatierungswerte für die Form, die vom übergeordneten Stil und der Master-Form geerbt werden.

**Returns:**
[Line](../../com.aspose.diagram/line)
### getInheritMisc() {#getInheritMisc--}
```
public Misc getInheritMisc()
```


Enthält das Misc für die Form, die von der Master-Form geerbt wird.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getInheritParas() {#getInheritParas--}
```
public ParaCollection getInheritParas()
```


Enthält die Absätze für die Form, die vom übergeordneten Stil und der Master-Form geerbt werden.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getInheritProps() {#getInheritProps--}
```
public PropCollection getInheritProps()
```


Enthält die Eigenschaften für die Form, die von der Master-Form geerbt werden.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getInheritProtection() {#getInheritProtection--}
```
public Protection getInheritProtection()
```


Enthält den Schutz für die Form, die von der Master-Form geerbt wird.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getInheritScratchs() {#getInheritScratchs--}
```
public ScratchCollection getInheritScratchs()
```


Enthält die Scratchs für die Form, die von der Master-Form geerbt werden.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getInheritTabs() {#getInheritTabs--}
```
public TabsCollection getInheritTabs()
```


Enthält die Registerkarten für die Form, die vom übergeordneten Stil und der Master-Form geerbt werden.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getInheritTextBlock() {#getInheritTextBlock--}
```
public TextBlock getInheritTextBlock()
```


Enthält die textblock-Werte für die Form, die vom übergeordneten Stil und der Master-Form ererbt werden.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getInheritTextXForm() {#getInheritTextXForm--}
```
public TextXForm getInheritTextXForm()
```


Enthält die textxform-Werte für die Form, die vom übergeordneten Stil und der Master-Form ererbt werden.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getInheritUsers() {#getInheritUsers--}
```
public UserCollection getInheritUsers()
```


Enthält die Benutzer für die Form, die von der Master-Form ererbt werden.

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


Enthält das LayerMember-Element, das jede Ebene angibt, der die Form zugewiesen ist.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getLayout() {#getLayout--}
```
public Layout getLayout()
```


Enthält Elemente, die die Platzierung von Formen und die Routing-Einstellungen von Verbindern steuern.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getLine() {#getLine--}
```
public Line getLine()
```


Enthält Elemente, die Linienattribute für eine Form steuern, wie Muster, Stärke und Farbe. Diese Elemente bestimmen, ob die Linienenden formatiert sind (z. B. mit einem Pfeilkopf), die Größe der Linienendformate, den Radius des Rundungskreises, der auf die Linie angewendet wird, und den Linienabschlussstil (rund oder quadratisch).

**Returns:**
[Line](../../com.aspose.diagram/line)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


StyleSheet, von dem diese Form die Linienformatierung erbt

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMaster() {#getMaster--}
```
public Master getMaster()
```


Der Master, von dem die Form ihre Daten erbt.

**Returns:**
[Master](../../com.aspose.diagram/master)
### getMasterShape() {#getMasterShape--}
```
public Shape getMasterShape()
```


Dieses Attribut kann nur in Shapes vorhanden sein, die Mitglieder eines Gruppen‑Shapes sind, und die Gruppe ist eine Instanz eines Masters. Das Attribut enthält eine ID, die auf das entsprechende Unter‑Shape im Master verweist.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getMisc() {#getMisc--}
```
public Misc getMisc()
```


Enthält Elemente, die das Hilfedatei‑Thema und die Urheber‑Informationen des Shape‑Elements angeben.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getName() {#getName--}
```
public String getName()
```


Der Name des Elements.

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


Der universelle Name des Elements.

**Returns:**
java.lang.String
### getOneD() {#getOneD--}
```
public boolean getOneD()
```


Bestimmt, ob das Shape sich wie ein eindimensionales (1‑D) Objekt verhält. Nur lesbar.

**Returns:**
boolean
### getPage() {#getPage--}
```
public Page getPage()
```


Root-Element der Visio-Objekt-Hierarchie.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


Enthält eine Sammlung von Para-Elementen.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getParentShape() {#getParentShape--}
```
public Shape getParentShape()
```


Elternteil der Form.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getProps() {#getProps--}
```
public PropCollection getProps()
```


Enthält eine Sammlung von Prop-Elementen.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


Das Sperren hilft, unbeabsichtigte Änderungen an der Form zu verhindern, verhindert jedoch nicht, dass Microsoft Visio Werte unter anderen Umständen zurücksetzt. Es schützt auch nicht vor Änderungen, die im ShapeSheet‑Fenster vorgenommen werden.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getPureText() {#getPureText--}
```
public String getPureText()
```


Hole die Textzeichenfolge

**Returns:**
java.lang.String
### getRelationFlag(Shape shape) {#getRelationFlag-com.aspose.diagram.Shape-}
```
public int getRelationFlag(Shape shape)
```


Gibt RelationFlag zurück, das die Beziehung einer Form zu einer anderen Form darstellt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | Form |

**Returns:**
int
### getRelationShapeCollection() {#getRelationShapeCollection--}
```
public RelationShapeCollection getRelationShapeCollection()
```


Gibt RelationShapeCollection zurück, das die Relationsformen einer Form darstellt.

**Returns:**
[RelationShapeCollection](../../com.aspose.diagram/relationshapecollection)
### getRootShape() {#getRootShape--}
```
public Shape getRootShape()
```


Gibt das übergeordnete Shape einer Instanz zurück, wenn dieses Shape Teil einer Master‑Instanz ist. Nur lesbar.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getScratchs() {#getScratchs--}
```
public ScratchCollection getScratchs()
```


Enthält eine Sammlung von Scratch-Elementen.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Enthält eine Sammlung von Shape-Elementen.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmartTagDefs() {#getSmartTagDefs--}
```
public SmartTagDefCollection getSmartTagDefs()
```


Enthält eine Sammlung von SmartTagDef-Elementen.

**Returns:**
[SmartTagDefCollection](../../com.aspose.diagram/smarttagdefcollection)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


Enthält eine Sammlung von Tab-Elementen.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getText() {#getText--}
```
public Text getText()
```


Enthält den Text einer Form.

**Returns:**
[Text](../../com.aspose.diagram/text)
### getTextBlock() {#getTextBlock--}
```
public TextBlock getTextBlock()
```


Enthält Elemente, die die Ausrichtung, Ränder und Standard-Tabstopp-Positionen des Textes in einem Textblock einer Form festlegen.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


StyleSheet, von dem diese Form die Textformatierung erbt.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getTextXForm() {#getTextXForm--}
```
public TextXForm getTextXForm()
```


Enthält Elemente, die Positionsinformationen über den Textblock einer Form angeben.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getThreeDFormat() {#getThreeDFormat--}
```
public ThreeDFormat getThreeDFormat()
```


Liest das ThreeDFormat.

**Returns:**
[ThreeDFormat](../../com.aspose.diagram/threedformat)
### getTwoD() {#getTwoD--}
```
public boolean getTwoD()
```


Bestimmt, ob sich die Form wie ein zweidimensionales (2‑D) Objekt verhält.

**Returns:**
boolean
### getType() {#getType--}
```
public int getType()
```


Der Typ eines Shapes. Er kann einer der folgenden Werte sein: Group, Shape, Guide oder Foreign.

**Returns:**
int
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


Eine GUID (global eindeutiger Bezeichner), die der Form zugewiesen ist.

**Returns:**
java.util.UUID
### getUsers() {#getUsers--}
```
public UserCollection getUsers()
```


Enthält eine Sammlung von User-Elementen.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getXForm() {#getXForm--}
```
public XForm getXForm()
```


Enthält Elemente, die allgemeine Positionsinformationen zu einer Form angeben.

**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getXForm1D() {#getXForm1D--}
```
public XForm1D getXForm1D()
```


Enthält x‑ und y‑Koordinaten des Anfangs‑ und Endpunkts einer 1‑D‑Form. Dieses Element erscheint nur bei 1‑D‑Formen.

**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getZOrderIndex() {#getZOrderIndex--}
```
public int getZOrderIndex()
```


Gibt den Index einer Form in der Z-Reihenfolge zurück, ausgenommen die Leitform.

**Returns:**
int
### gluedShapes(int flag, String categoryFilter, Shape otherShape) {#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-}
```
public long[] gluedShapes(int flag, String categoryFilter, Shape otherShape)
```


Gibt ein Array zurück, das die Bezeichner der Formen enthält, die an einer Form geklebt sind.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Flag | int | Die Dimensionalität und Richtungsangabe der Verbindungspunkte der zurückzugebenden Shapes. Siehe Anmerkungen für mögliche Werte von Aspose.Diagram.GluedShapesFlags. |
| categoryFilter | java.lang.String | Filtert das Array der zurückgegebenen Shape-IDs, indem es auf die IDs von Shapes beschränkt wird, die dem angegebenen categoryString entsprechen. |
| otherShape | [Shape](../../com.aspose.diagram/shape) | Optional: zusätzliches Shape, an das die zurückgegebenen Shapes ebenfalls angeheftet werden müssen, kann [Shape](../../com.aspose.diagram/shape) oder null sein. |

**Returns:**
long[] - IDs-Array long.
### hasThemeColor() {#hasThemeColor--}
```
public boolean hasThemeColor()
```


Ermittelt, ob die Form eine Themenfarbe hat.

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


Zeigt an, ob diese beiden Formen verbunden sind.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | shape |

**Returns:**
boolean
### isContain(Shape shape) {#isContain-com.aspose.diagram.Shape-}
```
public boolean isContain(Shape shape)
```


Zeigt an, ob diese Form eine andere Form enthält.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### isGlued(Shape shape) {#isGlued-com.aspose.diagram.Shape-}
```
public boolean isGlued(Shape shape)
```


Zeigt an, ob diese beiden Formen geklebt sind.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | shape |

**Returns:**
boolean
### isInGroup() {#isInGroup--}
```
public boolean isInGroup()
```


Zeigt an, ob diese Form in einer Gruppierungsform ist.

**Returns:**
boolean
### isIntersect(Shape shape) {#isIntersect-com.aspose.diagram.Shape-}
```
public boolean isIntersect(Shape shape)
```


Gibt an, ob diese Form eine andere Form schneidet.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### move(double dX, double dY) {#move-double-double-}
```
public void move(double dX, double dY)
```


Verschiebt die Form um dX und dY Zoll von der aktuellen Position.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| dX | double | X-Versatz double. |
| dY | double | Y-Versatz double. |

### moveTo(double newPinX, double newPinY) {#moveTo-double-double-}
```
public void moveTo(double newPinX, double newPinY)
```


Verschiebt die Form an eine neue absolute Position auf der Seite.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| newPinX | double | Neue X‑Koordinate des Pins des Shapes (Rotationszentrum) relativ zum Ursprung seines Eltern‑Shapes. double. |
| newPinY | double | Neue Y‑Koordinate des Pins des Shapes (Rotationszentrum) relativ zum Ursprung seines Eltern‑Shapes. double. |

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


Aktualisiert die Position des Shapes einschließlich xform, Verbindung und Geometrie, wenn der Text des Shapes oder anderer geändert wird. Wir sammeln die Shape‑Daten wie den Shape‑Text und berechnen dann die Position des Shapes. Diese Methode wird ausschließlich zum Aktualisieren der Shape‑Daten verwendet.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| options | [CalculateOptions](../../com.aspose.diagram/calculateoptions) |  |

### replaceText(String text, String replaceText) {#replaceText-java.lang.String-java.lang.String-}
```
public void replaceText(String text, String replaceText)
```


Ersetzt die Textzeichenfolge einer Form.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| text | java.lang.String |  |
| replaceText | java.lang.String |  |

### sendBackward() {#sendBackward--}
```
public void sendBackward()
```


Verschiebt die Form um eine Position nach hinten in der Z‑Reihenfolge.

### sendToBack() {#sendToBack--}
```
public void sendToBack()
```


Verschiebt die Form an das Ende der Z‑Reihenfolge.

### setAngle(double angle) {#setAngle-double-}
```
public void setAngle(double angle)
```


Setzt den neuen Winkel des Shapes. Die Einheit des Winkels ist Radiant.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| angle | double | Neuer Winkel, dessen Einheit Radiant und nicht Grad ist double. |

### setClippingPath(String value) {#setClippingPath-java.lang.String-}
```
public void setClippingPath(String value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### setConnectorJumpValue(int code, int style) {#setConnectorJumpValue-int-int-}
```
public void setConnectorJumpValue(int code, int style)
```


Setzt den Jump‑Code‑Wert und den Jump‑Style‑Wert für den Connector.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Code | int | Sprungcode-Wert |
| Stil | int | Sprungcode-Stil |

### setConnectorsType(int type) {#setConnectorsType-int-}
```
public void setConnectorsType(int type)
```


Setzt den Typ der Connectoren.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Typ | int | Verbindertyp-Wert |

### setContainerProperties(ContainerProperties value) {#setContainerProperties-com.aspose.diagram.ContainerProperties-}
```
public void setContainerProperties(ContainerProperties value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [ContainerProperties](../../com.aspose.diagram/containerproperties) |  |

### setData1(String value) {#setData1-java.lang.String-}
```
public void setData1(String value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getData1()](../../com.aspose.diagram/shape\#getData1--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### setData2(String value) {#setData2-java.lang.String-}
```
public void setData2(String value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getData2()](../../com.aspose.diagram/shape\#getData2--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### setData3(String value) {#setData3-java.lang.String-}
```
public void setData3(String value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getData3()](../../com.aspose.diagram/shape\#getData3--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getDel()](../../com.aspose.diagram/shape\#getDel--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### setDiagram(Diagram value) {#setDiagram-com.aspose.diagram.Diagram-}
```
public void setDiagram(Diagram value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Diagram](../../com.aspose.diagram/diagram) |  |

### setEvent(Event value) {#setEvent-com.aspose.diagram.Event-}
```
public void setEvent(Event value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getEvent()](../../com.aspose.diagram/shape\#getEvent--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Event](../../com.aspose.diagram/event) |  |

### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setHeight(double height) {#setHeight-double-}
```
public void setHeight(double height)
```


Setzt die neue Höhe der Form.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Höhe | double | Neue Höhe double. |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getID()](../../com.aspose.diagram/shape\#getID--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | long |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getMaster()](../../com.aspose.diagram/shape\#getMaster--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setMasterShape(Shape value) {#setMasterShape-com.aspose.diagram.Shape-}
```
public void setMasterShape(Shape value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getName()](../../com.aspose.diagram/shape\#getName--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getNameU()](../../com.aspose.diagram/shape\#getNameU--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getPage()](../../com.aspose.diagram/shape\#getPage--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentShape(Shape value) {#setParentShape-com.aspose.diagram.Shape-}
```
public void setParentShape(Shape value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


Wenden Sie ein vordefiniertes Thema auf diese Form an.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


Wenden Sie einen vordefinierten Themenvarianten-Quickstyle auf diese Form an.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### setPresetThemeStyleMatrics(int styleIndex, int colorIndex) {#setPresetThemeStyleMatrics-int-int-}
```
public void setPresetThemeStyleMatrics(int styleIndex, int colorIndex)
```


Wenden Sie einen vordefinierten Themenvarianten-Quickstyle auf diese Form an, wie die Themenstil-Optionen in der Dropdown-Liste der Formstile.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| styleIndex | int | die Zeile der Stilmatrix |
| colorIndex | int | die Spalte der Stilmatrix |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


Wenden Sie eine vordefinierte Themenvariante auf diese Form an.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### setProps(PropCollection value) {#setProps-com.aspose.diagram.PropCollection-}
```
public void setProps(PropCollection value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getProps()](../../com.aspose.diagram/shape\#getProps--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [PropCollection](../../com.aspose.diagram/propcollection) |  |

### setText(Text value) {#setText-com.aspose.diagram.Text-}
```
public void setText(Text value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getText()](../../com.aspose.diagram/shape\#getText--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Text](../../com.aspose.diagram/text) |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setTwoD(boolean value) {#setTwoD-boolean-}
```
public void setTwoD(boolean value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | boolean |  |

### setType(int value) {#setType-int-}
```
public void setType(int value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getType()](../../com.aspose.diagram/shape\#getType--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.util.UUID |  |

### setWidth(double width) {#setWidth-double-}
```
public void setWidth(double width)
```


Setzt die neue Breite der Form.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Breite | double | Neue Breite double. |

### setXForm(XForm value) {#setXForm-com.aspose.diagram.XForm-}
```
public void setXForm(XForm value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getXForm()](../../com.aspose.diagram/shape\#getXForm--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [XForm](../../com.aspose.diagram/xform) |  |

### setXForm1D(XForm1D value) {#setXForm1D-com.aspose.diagram.XForm1D-}
```
public void setXForm1D(XForm1D value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [XForm1D](../../com.aspose.diagram/xform1d) |  |

### toHTML(InputStream stream, HTMLSaveOptions options) {#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(InputStream stream, HTMLSaveOptions options)
```


Erstellt das HTML der Form und speichert es in einem Stream im angegebenen Format.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | java.io.InputStream | Der Ausgabestream. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Zusätzliche HTML-Erstellungsoptionen |

### toHTML(OutputStream stream, HTMLSaveOptions options) {#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(OutputStream stream, HTMLSaveOptions options)
```


Erstellt das HTML der Form und speichert es in einem Stream im angegebenen Format.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | java.io.OutputStream | Der Ausgabestream. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Zusätzliche HTML-Erstellungsoptionen |

### toHTML(String fileName, HTMLSaveOptions options) {#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(String fileName, HTMLSaveOptions options)
```


Erstellt das HTML und speichert es in einer Datei.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fileName | java.lang.String | Der Dateiname mit vollständigem Pfad. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | HTML-Speicheroptionen |

### toImage(InputStream stream, ImageSaveOptions options) {#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(InputStream stream, ImageSaveOptions options)
```


Erstellt das Bild der Form und speichert es in einem Stream im angegebenen Format.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | java.io.InputStream | Der Ausgabestream. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Zusätzliche Bild-Erstellungsoptionen |

### toImage(OutputStream stream, ImageSaveOptions options) {#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(OutputStream stream, ImageSaveOptions options)
```


Erstellt das Bild der Form und speichert es in einem Stream im angegebenen Format.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | java.io.OutputStream | Der Ausgabestream. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Zusätzliche Bild-Erstellungsoptionen |

### toImage(String imageFile, ImageSaveOptions options) {#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(String imageFile, ImageSaveOptions options)
```


Erstellt das Formbild und speichert es in einer Datei. Die Dateierweiterung bestimmt das Bildformat.

Das Format des Bildes wird durch die Dateierweiterung angegeben. Zum Beispiel, wenn Sie "myfile.png" angeben, wird das Bild im PNG-Format gespeichert. Die folgenden Dateierweiterungen werden erkannt: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| imageFile | java.lang.String | Der Bilddateiname mit vollständigem Pfad. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Zusätzliche Bild-Erstellungsoptionen |

### toPdf(InputStream stream) {#toPdf-java.io.InputStream-}
```
public void toPdf(InputStream stream)
```


Erstellt das PDF der Form und speichert es in einem Stream.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | java.io.InputStream | Der Ausgabestream. |

### toPdf(OutputStream stream) {#toPdf-java.io.OutputStream-}
```
public void toPdf(OutputStream stream)
```


Erstellt das PDF der Form und speichert es in einem Stream.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | java.io.OutputStream | Der Ausgabestream. |

### toPdf(String fileName) {#toPdf-java.lang.String-}
```
public void toPdf(String fileName)
```


Speichert die Form in einer PDF-Datei.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fileName | java.lang.String | der PDF-Dateiname mit vollständigem Pfad |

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


Speichert die Form in einer SVG-Datei.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fileName | java.lang.String | der svg-Dateiname mit vollständigem Pfad |
| options | [SVGSaveOptions](../../com.aspose.diagram/svgsaveoptions) | Svg Speicheroptionen |

### ungroup() {#ungroup--}
```
public void ungroup()
```


Form entgruppieren

### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

