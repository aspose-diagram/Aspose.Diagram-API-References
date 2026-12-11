---
title: "Forma"
second_title: "Aspose.Diagram per Java Riferimento API"
description: "Contiene gli elementi che definiscono una forma in una Pagina Master o in un elemento di forma di gruppo."
type: docs
weight: 378
url: /it/java/com.aspose.diagram/shape/
---

**Inheritance:**
java.lang.Object
```
public class Shape
```

Contiene elementi che definiscono una forma in un elemento Master, Pagina o forma di gruppo.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [Shape()](#Shape--) | Costruttore. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [bringForward()](#bringForward--) | Sposta la forma in avanti di una posizione nell'ordine Z. |
| [bringToFront()](#bringToFront--) | Porta la forma in primo piano nell'ordine Z. |
| [centerDrawing()](#centerDrawing--) | Centra la forma rispetto all'estensione della pagina |
| [connectedShapes(int flag, String categoryFilter)](#connectedShapes-int-java.lang.String-) | Restituisce un array che contiene gli identificatori (ID) delle forme collegate alla forma. |
| [convertToGroup()](#convertToGroup--) | Converte una selezione o un oggetto da un'altra applicazione (un oggetto collegato o incorporato) in un gruppo. |
| [copy(Shape source)](#copy-com.aspose.diagram.Shape-) |  |
| [dependsOnShapes()](#dependsOnShapes--) | Restituisce un array che contiene gli identificatori delle forme che dipendono da una forma. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActiveXControl()](#getActiveXControl--) | Ottiene il controllo ActiveX. |
| [getActs()](#getActs--) | Contiene una raccolta di elementi Act. |
| [getAlign()](#getAlign--) | Indica l'allineamento di una forma rispetto alla guida o al punto guida a cui la forma è incollata. |
| [getChars()](#getChars--) | Contiene una raccolta di elementi Char. |
| [getClass()](#getClass--) |  |
| [getClippingPath()](#getClippingPath--) | Contiene il valore stringa del percorso di ritaglio. |
| [getConnectionABCDs()](#getConnectionABCDs--) | Contiene una raccolta di elementi ConnectionABCD. |
| [getConnections()](#getConnections--) | Contiene una raccolta di elementi Connection. |
| [getConnectorRule()](#getConnectorRule--) | Restituisce una regola di connettore che contiene l'ID della forma e la connessione collegata alla forma. |
| [getConnectorsType()](#getConnectorsType--) | Ottieni il tipo di connettori |
| [getContainerProperties()](#getContainerProperties--) | Contiene le proprietà del contenitore della forma. |
| [getControlData()](#getControlData--) | Ottiene i dati del controllo. |
| [getControls()](#getControls--) | Contiene una raccolta di elementi Control. |
| [getData1()](#getData1--) | Contiene un valore stringa arbitrario utilizzato per fornire informazioni aggiuntive su una forma. |
| [getData2()](#getData2--) | Contiene un valore stringa arbitrario utilizzato per fornire informazioni aggiuntive su una forma. |
| [getData3()](#getData3--) | Contiene un valore stringa arbitrario utilizzato per fornire informazioni aggiuntive su una forma. |
| [getDel()](#getDel--) | Un flag che indica se l'elemento è stato eliminato localmente. |
| [getDiagram()](#getDiagram--) | Elemento radice della gerarchia degli oggetti Visio. |
| [getDisplayText()](#getDisplayText--) | Ottieni il testo visualizzato sull'interfaccia |
| [getEvent()](#getEvent--) | Contiene elementi che specificano formule che controllano gli eventi della forma. |
| [getFields()](#getFields--) | Contiene una raccolta di elementi Field. |
| [getFill()](#getFill--) | Contiene i valori di formattazione di riempimento attuali per la forma e l'ombra della forma, inclusi modello, colore di primo piano e colore di sfondo. |
| [getFillStyle()](#getFillStyle--) | Foglio di stile da cui questa forma eredita la formattazione di riempimento. |
| [getForeign()](#getForeign--) | Contiene elementi che specificano la larghezza e l'altezza di un oggetto proveniente da un altro programma utilizzato in un documento Microsoft Visio. |
| [getForeignData()](#getForeignData--) | Contiene un BLOB di dati immagine codificato MIME (Multipurpose Internet Mail Extensions), come metafile Windows, bitmap o dati OLE. |
| [getGeoms()](#getGeoms--) | Contiene una raccolta di elementi Geom. |
| [getGroup()](#getGroup--) | Contiene elementi che controllano come aggiungere forme a un gruppo, spostare i membri di un gruppo e selezionare i gruppi. |
| [getHelp()](#getHelp--) | Contiene elementi che specificano l'argomento del file di aiuto dell'elemento Shape e le informazioni sul copyright. |
| [getHyperlinks()](#getHyperlinks--) | Contiene una raccolta di elementi Hyperlink. |
| [getID()](#getID--) | L'ID univoco dell'elemento all'interno del suo elemento genitore. |
| [getImage()](#getImage--) | Contiene i valori di gamma, luminosità, contrasto, sfocatura, nitidezza, riduzione del rumore e trasparenza per una bitmap. |
| [getInheritActs()](#getInheritActs--) | Contiene le azioni per la forma ereditate dalla forma master. |
| [getInheritChars()](#getInheritChars--) | Contiene i valori dei caratteri per la forma ereditati dalla forma master. |
| [getInheritConnections()](#getInheritConnections--) | Contiene le connessioni per la forma ereditate dalla forma master. |
| [getInheritControls()](#getInheritControls--) | Contiene i controlli per la forma ereditata dal master shape. |
| [getInheritEvent()](#getInheritEvent--) | Contiene l'evento per la forma ereditata dal master shape. |
| [getInheritFields()](#getInheritFields--) | Contiene i campi per la forma ereditata dal master shape. |
| [getInheritFill()](#getInheritFill--) | Contiene i valori di formattazione di riempimento per la forma ereditata dallo stile genitore e dal master shape. |
| [getInheritGeoms()](#getInheritGeoms--) | Contiene i valori Geoms per la forma ereditata dal master shape. |
| [getInheritGroup()](#getInheritGroup--) |  |
| [getInheritHelp()](#getInheritHelp--) | Contiene l'aiuto per la forma ereditata dal master shape. |
| [getInheritHyperlinks()](#getInheritHyperlinks--) | Contiene i collegamenti ipertestuali per la forma ereditata dal master shape. |
| [getInheritLayerMem()](#getInheritLayerMem--) | Contiene il LayerMem per la forma ereditata dal master shape. |
| [getInheritLayout()](#getInheritLayout--) | Contiene il layout per la forma ereditata dal master shape. |
| [getInheritLine()](#getInheritLine--) | Contiene i valori di formattazione della linea per la forma ereditata dallo stile genitore e dal master shape. |
| [getInheritMisc()](#getInheritMisc--) | Contiene il Misc per la forma ereditata dal master shape. |
| [getInheritParas()](#getInheritParas--) | Contiene i paragrafi per la forma ereditata dallo stile genitore e dal master shape. |
| [getInheritProps()](#getInheritProps--) | Contiene le proprietà per la forma ereditata dal master shape. |
| [getInheritProtection()](#getInheritProtection--) | Contiene la protezione per la forma ereditata dal master shape. |
| [getInheritScratchs()](#getInheritScratchs--) | Contiene gli scratch per la forma ereditata dal master shape. |
| [getInheritTabs()](#getInheritTabs--) | Contiene le schede per la forma ereditata dallo stile genitore e dal master shape. |
| [getInheritTextBlock()](#getInheritTextBlock--) | Contiene i valori del blocco di testo per la forma ereditata dallo stile genitore e dal master shape. |
| [getInheritTextXForm()](#getInheritTextXForm--) | Contiene i valori textxform per la forma ereditata dallo stile genitore e dal master shape. |
| [getInheritUsers()](#getInheritUsers--) | Contiene gli utenti per la forma ereditata dal master shape. |
| [getInheritXForm()](#getInheritXForm--) |  |
| [getInheritXForm1D()](#getInheritXForm1D--) |  |
| [getLayerMem()](#getLayerMem--) | Contiene l'elemento LayerMember, che specifica ogni livello a cui la forma è assegnata. |
| [getLayout()](#getLayout--) | Contiene elementi che controllano le impostazioni di posizionamento delle forme e di instradamento dei connettori. |
| [getLine()](#getLine--) | Contiene elementi che controllano gli attributi della linea per una forma, come modello, spessore e colore. |
| [getLineStyle()](#getLineStyle--) | Foglio di stile da cui questa forma eredita la formattazione della linea |
| [getMaster()](#getMaster--) | Il master da cui la forma eredita i suoi dati. |
| [getMasterShape()](#getMasterShape--) | Questo attributo può essere presente solo nelle forme che sono membri di una forma di gruppo, e il gruppo è un'istanza di un master. |
| [getMisc()](#getMisc--) | Contiene elementi che specificano l'argomento del file di aiuto dell'elemento Shape e le informazioni sul copyright. |
| [getName()](#getName--) | Il nome dell'elemento. |
| [getNameU()](#getNameU--) | Il nome universale dell'elemento. |
| [getOneD()](#getOneD--) | Determina se la forma si comporta come un oggetto unidimensionale (1-D). |
| [getPage()](#getPage--) | Elemento radice della gerarchia degli oggetti Visio. |
| [getParas()](#getParas--) | Contiene una raccolta di elementi Para. |
| [getParentShape()](#getParentShape--) | Genitore della forma. |
| [getProps()](#getProps--) | Contiene una raccolta di elementi Prop. |
| [getProtection()](#getProtection--) | Il blocco aiuta a prevenire modifiche involontarie alla forma ma non impedisce a Microsoft Visio di ripristinare i valori in altre circostanze. |
| [getPureText()](#getPureText--) | Ottieni la stringa di testo |
| [getRelationFlag(Shape shape)](#getRelationFlag-com.aspose.diagram.Shape-) | Restituisce RelationFlag che rappresenta la relazione di una forma con un'altra forma. |
| [getRelationShapeCollection()](#getRelationShapeCollection--) | Restituisce RelationShapeCollection che rappresenta le relationshapes di una forma. |
| [getRootShape()](#getRootShape--) | Restituisce la forma di livello superiore di un'istanza se questa forma fa parte di un'istanza master. |
| [getScratchs()](#getScratchs--) | Contiene una raccolta di elementi Scratch. |
| [getShapes()](#getShapes--) | Contiene una raccolta di elementi Shape. |
| [getSmartTagDefs()](#getSmartTagDefs--) | Contiene una raccolta di elementi SmartTagDef. |
| [getTabsCollection()](#getTabsCollection--) | Contiene una raccolta di elementi Tab. |
| [getText()](#getText--) | Contiene il testo di una forma. |
| [getTextBlock()](#getTextBlock--) | Contiene elementi che specificano l'allineamento, i margini e le posizioni predefinite delle tabulazioni del testo nel blocco di testo di una forma. |
| [getTextStyle()](#getTextStyle--) | StyleSheet da cui questa forma eredita la formattazione del testo. |
| [getTextXForm()](#getTextXForm--) | Contiene elementi che specificano le informazioni di posizionamento del blocco di testo di una forma. |
| [getThreeDFormat()](#getThreeDFormat--) | Ottiene il ThreeDFormat. |
| [getTwoD()](#getTwoD--) | Determina se la forma si comporta come un oggetto bidimensionale (2-D). |
| [getType()](#getType--) | Il tipo di una forma. |
| [getUniqueID()](#getUniqueID--) | Un GUID (identificatore univoco globale) assegnato alla forma. |
| [getUsers()](#getUsers--) | Contiene una raccolta di elementi User. |
| [getXForm()](#getXForm--) | Contiene elementi che specificano informazioni di posizionamento generali su una forma. |
| [getXForm1D()](#getXForm1D--) | Contiene le coordinate x e y del punto iniziale e del punto finale di una forma 1-D. |
| [getZOrderIndex()](#getZOrderIndex--) | Restituisce l'indice di una forma nell'ordine Z, esclusa la forma guida. |
| [gluedShapes(int flag, String categoryFilter, Shape otherShape)](#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-) | Restituisce un array che contiene gli identificatori delle forme incollate a una forma. |
| [hasThemeColor()](#hasThemeColor--) | Ottiene se la forma ha un colore tema. |
| [hashCode()](#hashCode--) |  |
| [isConnected(Shape shape)](#isConnected-com.aspose.diagram.Shape-) | Indica se queste due forme sono connesse. |
| [isContain(Shape shape)](#isContain-com.aspose.diagram.Shape-) | Indica se questa forma contiene un'altra forma. |
| [isGlued(Shape shape)](#isGlued-com.aspose.diagram.Shape-) | Indica se queste due forme sono incollate. |
| [isInGroup()](#isInGroup--) | Indica se questa forma è in un gruppo di forme. |
| [isIntersect(Shape shape)](#isIntersect-com.aspose.diagram.Shape-) | Indica se questa forma interseca un'altra forma. |
| [move(double dX, double dY)](#move-double-double-) | Sposta la forma di dX e dY pollici dalla posizione corrente. |
| [moveTo(double newPinX, double newPinY)](#moveTo-double-double-) | Sposta la forma in una nuova posizione assoluta sulla pagina. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshData()](#refreshData--) |  |
| [refreshData(CalculateOptions options)](#refreshData-com.aspose.diagram.CalculateOptions-) | Aggiorna la posizione della forma includendo xform, connection e geom quando si modifica il testo della forma o di altre. |
| [replaceText(String text, String replaceText)](#replaceText-java.lang.String-java.lang.String-) | Sostituisce la stringa di testo di una forma. |
| [sendBackward()](#sendBackward--) | Sposta la forma indietro di una posizione nell'ordine Z. |
| [sendToBack()](#sendToBack--) | Sposta la forma in fondo all'ordine Z. |
| [setAngle(double angle)](#setAngle-double-) | Imposta il nuovo angolo della forma. |
| [setClippingPath(String value)](#setClippingPath-java.lang.String-) | Per la descrizione di questa proprietà, vedere [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--) |
| [setConnectorJumpValue(int code, int style)](#setConnectorJumpValue-int-int-) | Imposta il valore del codice Jump e il valore dello stile Jump per il Connector |
| [setConnectorsType(int type)](#setConnectorsType-int-) | Imposta il tipo dei Connectors |
| [setContainerProperties(ContainerProperties value)](#setContainerProperties-com.aspose.diagram.ContainerProperties-) | Per la descrizione di questa proprietà, consultare [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--) |
| [setData1(String value)](#setData1-java.lang.String-) | Per la descrizione di questa proprietà, consultare [getData1()](../../com.aspose.diagram/shape\#getData1--) |
| [setData2(String value)](#setData2-java.lang.String-) | Per la descrizione di questa proprietà, consultare [getData2()](../../com.aspose.diagram/shape\#getData2--) |
| [setData3(String value)](#setData3-java.lang.String-) | Per la descrizione di questa proprietà, consultare [getData3()](../../com.aspose.diagram/shape\#getData3--) |
| [setDel(int value)](#setDel-int-) | Per la descrizione di questa proprietà, consultare [getDel()](../../com.aspose.diagram/shape\#getDel--) |
| [setDiagram(Diagram value)](#setDiagram-com.aspose.diagram.Diagram-) | Per la descrizione di questa proprietà, consultare [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--) |
| [setEvent(Event value)](#setEvent-com.aspose.diagram.Event-) | Per la descrizione di questa proprietà, consultare [getEvent()](../../com.aspose.diagram/shape\#getEvent--) |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | Per la descrizione di questa proprietà, consultare [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--) |
| [setHeight(double height)](#setHeight-double-) | Imposta la nuova altezza della shape. |
| [setID(long value)](#setID-long-) | Per la descrizione di questa proprietà, consultare [getID()](../../com.aspose.diagram/shape\#getID--) |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | Per la descrizione di questa proprietà, consultare [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--) |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | Per la descrizione di questa proprietà, consultare [getMaster()](../../com.aspose.diagram/shape\#getMaster--) |
| [setMasterShape(Shape value)](#setMasterShape-com.aspose.diagram.Shape-) | Per la descrizione di questa proprietà, consultare [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--) |
| [setName(String value)](#setName-java.lang.String-) | Per la descrizione di questa proprietà, consultare [getName()](../../com.aspose.diagram/shape\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | Per la descrizione di questa proprietà, consultare [getNameU()](../../com.aspose.diagram/shape\#getNameU--) |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | Per la descrizione di questa proprietà, consultare [getPage()](../../com.aspose.diagram/shape\#getPage--) |
| [setParentShape(Shape value)](#setParentShape-com.aspose.diagram.Shape-) | Per la descrizione di questa proprietà, consultare [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--) |
| [setPresetTheme(int value)](#setPresetTheme-int-) | Applica un tema predefinito a questa shape |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | Applica una variante di tema predefinita quickstyle a questa shape |
| [setPresetThemeStyleMatrics(int styleIndex, int colorIndex)](#setPresetThemeStyleMatrics-int-int-) | Applica una variante di tema predefinita quickstyle a questa shape, come le opzioni di stili tema nell'elenco a discesa degli stili della shape |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | Applica una variante di tema predefinita a questa shape |
| [setProps(PropCollection value)](#setProps-com.aspose.diagram.PropCollection-) | Per la descrizione di questa proprietà, consultare [getProps()](../../com.aspose.diagram/shape\#getProps--) |
| [setText(Text value)](#setText-com.aspose.diagram.Text-) | Per la descrizione di questa proprietà, consultare [getText()](../../com.aspose.diagram/shape\#getText--) |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | Per la descrizione di questa proprietà, vedere [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--) |
| [setTwoD(boolean value)](#setTwoD-boolean-) | Per la descrizione di questa proprietà, vedere [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--) |
| [setType(int value)](#setType-int-) | Per la descrizione di questa proprietà, vedere [getType()](../../com.aspose.diagram/shape\#getType--) |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | Per la descrizione di questa proprietà, vedere [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--) |
| [setWidth(double width)](#setWidth-double-) | Imposta la nuova larghezza della forma. |
| [setXForm(XForm value)](#setXForm-com.aspose.diagram.XForm-) | Per la descrizione di questa proprietà, vedere [getXForm()](../../com.aspose.diagram/shape\#getXForm--) |
| [setXForm1D(XForm1D value)](#setXForm1D-com.aspose.diagram.XForm1D-) | Per la descrizione di questa proprietà, vedere [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--) |
| [toHTML(InputStream stream, HTMLSaveOptions options)](#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-) | Crea l'html della forma e lo salva in uno stream nel formato specificato. |
| [toHTML(OutputStream stream, HTMLSaveOptions options)](#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-) | Crea l'html della forma e lo salva in uno stream nel formato specificato. |
| [toHTML(String fileName, HTMLSaveOptions options)](#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-) | Crea l'html e lo salva in un file. |
| [toImage(InputStream stream, ImageSaveOptions options)](#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-) | Crea l'immagine della forma e la salva in uno stream nel formato specificato. |
| [toImage(OutputStream stream, ImageSaveOptions options)](#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-) | Crea l'immagine della forma e la salva in uno stream nel formato specificato. |
| [toImage(String imageFile, ImageSaveOptions options)](#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-) | Crea l'immagine della forma e la salva in un file. |
| [toPdf(InputStream stream)](#toPdf-java.io.InputStream-) | Crea il pdf della forma e lo salva in uno stream. |
| [toPdf(OutputStream stream)](#toPdf-java.io.OutputStream-) | Crea il pdf della forma e lo salva in uno stream. |
| [toPdf(String fileName)](#toPdf-java.lang.String-) | Salva la forma in un file pdf. |
| [toString()](#toString--) |  |
| [toSvg(String fileName, SVGSaveOptions options)](#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-) | Salva la forma in un file svg. |
| [ungroup()](#ungroup--) | Separa forma |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Shape() {#Shape--}
```
public Shape()
```


Costruttore.

### bringForward() {#bringForward--}
```
public void bringForward()
```


Sposta la forma in avanti di una posizione nell'ordine Z.

### bringToFront() {#bringToFront--}
```
public void bringToFront()
```


Porta la forma in primo piano nell'ordine Z.

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


Centra la forma rispetto all'estensione della pagina

### connectedShapes(int flag, String categoryFilter) {#connectedShapes-int-java.lang.String-}
```
public long[] connectedShapes(int flag, String categoryFilter)
```


Restituisce un array che contiene gli identificatori (ID) delle forme collegate alla forma.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| flag | int | Filtra l'array di ID di forma restituiti in base alla direzionalità dei connettori. Vedere le Note per i possibili valori Aspose.Diagram.ConnectedShapesFlags. |
| categoryFilter | java.lang.String | Filtra l'array di ID di forma restituiti limitandolo agli ID delle forme che corrispondono alla categoryString specificata. |

**Returns:**
long[] - array di ID long.
### convertToGroup() {#convertToGroup--}
```
public void convertToGroup()
```


Converte una selezione o un oggetto da un'altra applicazione (un oggetto collegato o incorporato) in un gruppo.

### copy(Shape source) {#copy-com.aspose.diagram.Shape-}
```
public void copy(Shape source)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| source | [Shape](../../com.aspose.diagram/shape) | Forma sorgente |

### dependsOnShapes() {#dependsOnShapes--}
```
public long[] dependsOnShapes()
```


Restituisce un array che contiene gli identificatori delle forme che dipendono da una forma.

**Returns:**
long[] - array di ID long.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getActiveXControl() {#getActiveXControl--}
```
public ActiveXControl getActiveXControl()
```


Ottiene il controllo ActiveX.

**Returns:**
[ActiveXControl](../../com.aspose.diagram/activexcontrol)
### getActs() {#getActs--}
```
public ActCollection getActs()
```


Contiene una raccolta di elementi Act.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getAlign() {#getAlign--}
```
public Align getAlign()
```


Indica l'allineamento di una forma rispetto alla guida o al punto guida a cui la forma è fissata. L'elemento Align appare solo per le forme che sono fissate a guide o punti guida.

**Returns:**
[Align](../../com.aspose.diagram/align)
### getChars() {#getChars--}
```
public CharCollection getChars()
```


Contiene una raccolta di elementi Char.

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


Contiene il valore stringa del percorso di ritaglio.

**Returns:**
java.lang.String
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


Contiene una raccolta di elementi ConnectionABCD.

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


Contiene una raccolta di elementi Connection.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getConnectorRule() {#getConnectorRule--}
```
public ConnectorRule getConnectorRule()
```


Restituisce una regola di connettore che contiene l'ID della forma e la connessione collegata alla forma.

**Returns:**
[ConnectorRule](../../com.aspose.diagram/connectorrule) - ConnectorRule.
### getConnectorsType() {#getConnectorsType--}
```
public int getConnectorsType()
```


Ottieni il tipo di connettori

**Returns:**
int
### getContainerProperties() {#getContainerProperties--}
```
public ContainerProperties getContainerProperties()
```


Contiene le proprietà del contenitore della forma.

**Returns:**
[ContainerProperties](../../com.aspose.diagram/containerproperties)
### getControlData() {#getControlData--}
```
public byte[] getControlData()
```


Ottiene i dati del controllo.

**Returns:**
byte[]
### getControls() {#getControls--}
```
public ControlCollection getControls()
```


Contiene una raccolta di elementi Control.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getData1() {#getData1--}
```
public String getData1()
```


Contiene un valore stringa arbitrario utilizzato per fornire informazioni aggiuntive su una forma.

**Returns:**
java.lang.String
### getData2() {#getData2--}
```
public String getData2()
```


Contiene un valore stringa arbitrario utilizzato per fornire informazioni aggiuntive su una forma.

**Returns:**
java.lang.String
### getData3() {#getData3--}
```
public String getData3()
```


Contiene un valore stringa arbitrario utilizzato per fornire informazioni aggiuntive su una forma.

**Returns:**
java.lang.String
### getDel() {#getDel--}
```
public int getDel()
```


Un flag che indica se l'elemento è eliminato localmente. Un valore di 1 indica che l'elemento è eliminato localmente.

**Returns:**
int
### getDiagram() {#getDiagram--}
```
public Diagram getDiagram()
```


Elemento radice della gerarchia degli oggetti Visio.

**Returns:**
[Diagram](../../com.aspose.diagram/diagram)
### getDisplayText() {#getDisplayText--}
```
public String getDisplayText()
```


Ottieni il testo visualizzato sull'interfaccia

**Returns:**
java.lang.String
### getEvent() {#getEvent--}
```
public Event getEvent()
```


Contiene elementi che specificano formule che controllano gli eventi della forma.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFields() {#getFields--}
```
public FieldCollection getFields()
```


Contiene una raccolta di elementi Field.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getFill() {#getFill--}
```
public Fill getFill()
```


Contiene i valori di formattazione di riempimento attuali per la forma e l'ombra della forma, inclusi modello, colore di primo piano e colore di sfondo.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


Foglio di stile da cui questa forma eredita la formattazione di riempimento.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


Contiene elementi che specificano la larghezza e l'altezza di un oggetto proveniente da un altro programma utilizzato in un documento Microsoft Visio. Include anche elementi che specificano la distanza di offset dell'immagine dell'oggetto all'interno dei suoi bordi.

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


Contiene un BLOB di dati immagine codificato MIME (Multipurpose Internet Mail Extensions), come metafile Windows, bitmap o dati OLE.

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getGeoms() {#getGeoms--}
```
public GeomCollection getGeoms()
```


Contiene una raccolta di elementi Geom.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getGroup() {#getGroup--}
```
public Group getGroup()
```


Contiene elementi che controllano come aggiungere forme a un gruppo, spostare i membri di un gruppo e selezionare i gruppi.

**Returns:**
[Group](../../com.aspose.diagram/group)
### getHelp() {#getHelp--}
```
public Help getHelp()
```


Contiene elementi che specificano l'argomento del file di aiuto dell'elemento Shape e le informazioni sul copyright.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getHyperlinks() {#getHyperlinks--}
```
public HyperlinkCollection getHyperlinks()
```


Contiene una raccolta di elementi Hyperlink.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getID() {#getID--}
```
public long getID()
```


L'ID univoco dell'elemento all'interno del suo elemento genitore.

**Returns:**
long
### getImage() {#getImage--}
```
public Image getImage()
```


Contiene i valori di gamma, luminosità, contrasto, sfocatura, nitidezza, riduzione del rumore e trasparenza per una bitmap.

**Returns:**
[Image](../../com.aspose.diagram/image)
### getInheritActs() {#getInheritActs--}
```
public ActCollection getInheritActs()
```


Contiene le azioni per la forma ereditate dalla forma master.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getInheritChars() {#getInheritChars--}
```
public CharCollection getInheritChars()
```


Contiene i valori dei caratteri per la forma ereditati dalla forma master.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getInheritConnections() {#getInheritConnections--}
```
public ConnectionCollection getInheritConnections()
```


Contiene le connessioni per la forma ereditate dalla forma master.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getInheritControls() {#getInheritControls--}
```
public ControlCollection getInheritControls()
```


Contiene i controlli per la forma ereditata dal master shape.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getInheritEvent() {#getInheritEvent--}
```
public Event getInheritEvent()
```


Contiene l'evento per la forma ereditata dal master shape.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getInheritFields() {#getInheritFields--}
```
public FieldCollection getInheritFields()
```


Contiene i campi per la forma ereditata dal master shape.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getInheritFill() {#getInheritFill--}
```
public Fill getInheritFill()
```


Contiene i valori di formattazione di riempimento per la forma ereditata dallo stile genitore e dal master shape.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getInheritGeoms() {#getInheritGeoms--}
```
public GeomCollection getInheritGeoms()
```


Contiene i valori Geoms per la forma ereditata dal master shape.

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


Contiene l'aiuto per la forma ereditata dal master shape.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getInheritHyperlinks() {#getInheritHyperlinks--}
```
public HyperlinkCollection getInheritHyperlinks()
```


Contiene i collegamenti ipertestuali per la forma ereditata dal master shape.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getInheritLayerMem() {#getInheritLayerMem--}
```
public LayerMem getInheritLayerMem()
```


Contiene il LayerMem per la forma ereditata dal master shape.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getInheritLayout() {#getInheritLayout--}
```
public Layout getInheritLayout()
```


Contiene il layout per la forma ereditata dal master shape.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getInheritLine() {#getInheritLine--}
```
public Line getInheritLine()
```


Contiene i valori di formattazione della linea per la forma ereditata dallo stile genitore e dal master shape.

**Returns:**
[Line](../../com.aspose.diagram/line)
### getInheritMisc() {#getInheritMisc--}
```
public Misc getInheritMisc()
```


Contiene il Misc per la forma ereditata dal master shape.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getInheritParas() {#getInheritParas--}
```
public ParaCollection getInheritParas()
```


Contiene i paragrafi per la forma ereditata dallo stile genitore e dal master shape.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getInheritProps() {#getInheritProps--}
```
public PropCollection getInheritProps()
```


Contiene le proprietà per la forma ereditata dal master shape.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getInheritProtection() {#getInheritProtection--}
```
public Protection getInheritProtection()
```


Contiene la protezione per la forma ereditata dal master shape.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getInheritScratchs() {#getInheritScratchs--}
```
public ScratchCollection getInheritScratchs()
```


Contiene gli scratch per la forma ereditata dal master shape.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getInheritTabs() {#getInheritTabs--}
```
public TabsCollection getInheritTabs()
```


Contiene le schede per la forma ereditata dallo stile genitore e dal master shape.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getInheritTextBlock() {#getInheritTextBlock--}
```
public TextBlock getInheritTextBlock()
```


Contiene i valori del blocco di testo per la forma ereditata dallo stile genitore e dal master shape.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getInheritTextXForm() {#getInheritTextXForm--}
```
public TextXForm getInheritTextXForm()
```


Contiene i valori textxform per la forma ereditata dallo stile genitore e dal master shape.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getInheritUsers() {#getInheritUsers--}
```
public UserCollection getInheritUsers()
```


Contiene gli utenti per la forma ereditata dal master shape.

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


Contiene l'elemento LayerMember, che specifica ogni livello a cui la forma è assegnata.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getLayout() {#getLayout--}
```
public Layout getLayout()
```


Contiene elementi che controllano le impostazioni di posizionamento delle forme e di instradamento dei connettori.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getLine() {#getLine--}
```
public Line getLine()
```


Contiene elementi che controllano gli attributi della linea per una forma, come modello, spessore e colore. Questi elementi determinano se le estremità della linea sono formattate (ad esempio, con una punta di freccia), la dimensione dei formati delle estremità della linea, il raggio del cerchio di arrotondamento applicato alla linea e lo stile di fine linea (rotondo o quadrato).

**Returns:**
[Line](../../com.aspose.diagram/line)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


Foglio di stile da cui questa forma eredita la formattazione della linea

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMaster() {#getMaster--}
```
public Master getMaster()
```


Il master da cui la forma eredita i suoi dati.

**Returns:**
[Master](../../com.aspose.diagram/master)
### getMasterShape() {#getMasterShape--}
```
public Shape getMasterShape()
```


Questo attributo può essere presente solo nelle forme che sono membri di una forma di gruppo, e il gruppo è un'istanza di un master. L'attributo contiene un ID che fa riferimento alla sottoforma corrispondente nel master.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getMisc() {#getMisc--}
```
public Misc getMisc()
```


Contiene elementi che specificano l'argomento del file di aiuto dell'elemento Shape e le informazioni sul copyright.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getName() {#getName--}
```
public String getName()
```


Il nome dell'elemento.

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


Il nome universale dell'elemento.

**Returns:**
java.lang.String
### getOneD() {#getOneD--}
```
public boolean getOneD()
```


Determina se la forma si comporta come un oggetto unidimensionale (1-D). Sola lettura.

**Returns:**
boolean
### getPage() {#getPage--}
```
public Page getPage()
```


Elemento radice della gerarchia degli oggetti Visio.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


Contiene una raccolta di elementi Para.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getParentShape() {#getParentShape--}
```
public Shape getParentShape()
```


Genitore della forma.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getProps() {#getProps--}
```
public PropCollection getProps()
```


Contiene una raccolta di elementi Prop.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


Il blocco aiuta a prevenire modifiche involontarie alla forma, ma non impedisce a Microsoft Visio di ripristinare i valori in altre circostanze. Inoltre non protegge dalle modifiche apportate nella finestra ShapeSheet.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getPureText() {#getPureText--}
```
public String getPureText()
```


Ottieni la stringa di testo

**Returns:**
java.lang.String
### getRelationFlag(Shape shape) {#getRelationFlag-com.aspose.diagram.Shape-}
```
public int getRelationFlag(Shape shape)
```


Restituisce RelationFlag che rappresenta la relazione di una forma con un'altra forma.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | Forma |

**Returns:**
int
### getRelationShapeCollection() {#getRelationShapeCollection--}
```
public RelationShapeCollection getRelationShapeCollection()
```


Restituisce RelationShapeCollection che rappresenta le relationshapes di una forma.

**Returns:**
[RelationShapeCollection](../../com.aspose.diagram/relationshapecollection)
### getRootShape() {#getRootShape--}
```
public Shape getRootShape()
```


Restituisce la forma di livello superiore di un'istanza se questa forma fa parte di un'istanza master. Sola lettura.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getScratchs() {#getScratchs--}
```
public ScratchCollection getScratchs()
```


Contiene una raccolta di elementi Scratch.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Contiene una raccolta di elementi Shape.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmartTagDefs() {#getSmartTagDefs--}
```
public SmartTagDefCollection getSmartTagDefs()
```


Contiene una raccolta di elementi SmartTagDef.

**Returns:**
[SmartTagDefCollection](../../com.aspose.diagram/smarttagdefcollection)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


Contiene una raccolta di elementi Tab.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getText() {#getText--}
```
public Text getText()
```


Contiene il testo di una forma.

**Returns:**
[Text](../../com.aspose.diagram/text)
### getTextBlock() {#getTextBlock--}
```
public TextBlock getTextBlock()
```


Contiene elementi che specificano l'allineamento, i margini e le posizioni predefinite delle tabulazioni del testo nel blocco di testo di una forma.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


StyleSheet da cui questa forma eredita la formattazione del testo.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getTextXForm() {#getTextXForm--}
```
public TextXForm getTextXForm()
```


Contiene elementi che specificano le informazioni di posizionamento del blocco di testo di una forma.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getThreeDFormat() {#getThreeDFormat--}
```
public ThreeDFormat getThreeDFormat()
```


Ottiene il ThreeDFormat.

**Returns:**
[ThreeDFormat](../../com.aspose.diagram/threedformat)
### getTwoD() {#getTwoD--}
```
public boolean getTwoD()
```


Determina se la forma si comporta come un oggetto bidimensionale (2-D).

**Returns:**
boolean
### getType() {#getType--}
```
public int getType()
```


Il tipo di una forma. Può essere uno dei seguenti valori: Group, Shape, Guide o Foreign.

**Returns:**
int
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


Un GUID (identificatore univoco globale) assegnato alla forma.

**Returns:**
java.util.UUID
### getUsers() {#getUsers--}
```
public UserCollection getUsers()
```


Contiene una raccolta di elementi User.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getXForm() {#getXForm--}
```
public XForm getXForm()
```


Contiene elementi che specificano informazioni di posizionamento generali su una forma.

**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getXForm1D() {#getXForm1D--}
```
public XForm1D getXForm1D()
```


Contiene le coordinate x e y del punto iniziale e del punto finale di una forma 1-D. Questo elemento appare solo per forme 1-D.

**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getZOrderIndex() {#getZOrderIndex--}
```
public int getZOrderIndex()
```


Restituisce l'indice di una forma nell'ordine Z, esclusa la forma guida.

**Returns:**
int
### gluedShapes(int flag, String categoryFilter, Shape otherShape) {#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-}
```
public long[] gluedShapes(int flag, String categoryFilter, Shape otherShape)
```


Restituisce un array che contiene gli identificatori delle forme incollate a una forma.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| flag | int | La dimensionalità e la direzionalità dei punti di connessione delle forme da restituire. Vedi Note per i valori possibili Aspose.Diagram.GluedShapesFlags. |
| categoryFilter | java.lang.String | Filtra l'array di ID di forma restituiti limitandolo agli ID delle forme che corrispondono alla categoryString specificata. |
| otherShape | [Shape](../../com.aspose.diagram/shape) | Opzionale: forma aggiuntiva a cui le forme restituite devono anche essere incollate, può essere [Shape](../../com.aspose.diagram/shape) o null. |

**Returns:**
long[] - array di ID long.
### hasThemeColor() {#hasThemeColor--}
```
public boolean hasThemeColor()
```


Ottiene se la forma ha un colore tema.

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


Indica se queste due forme sono connesse.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | forma |

**Returns:**
boolean
### isContain(Shape shape) {#isContain-com.aspose.diagram.Shape-}
```
public boolean isContain(Shape shape)
```


Indica se questa forma contiene un'altra forma.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### isGlued(Shape shape) {#isGlued-com.aspose.diagram.Shape-}
```
public boolean isGlued(Shape shape)
```


Indica se queste due forme sono incollate.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | forma |

**Returns:**
boolean
### isInGroup() {#isInGroup--}
```
public boolean isInGroup()
```


Indica se questa forma è in un gruppo di forme.

**Returns:**
boolean
### isIntersect(Shape shape) {#isIntersect-com.aspose.diagram.Shape-}
```
public boolean isIntersect(Shape shape)
```


Indica se questa forma interseca un'altra forma.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### move(double dX, double dY) {#move-double-double-}
```
public void move(double dX, double dY)
```


Sposta la forma di dX e dY pollici dalla posizione corrente.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| dX | double | Offset X double. |
| dY | double | Offset Y double. |

### moveTo(double newPinX, double newPinY) {#moveTo-double-double-}
```
public void moveTo(double newPinX, double newPinY)
```


Sposta la forma in una nuova posizione assoluta sulla pagina.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| newPinX | double | Nuova coordinata x del perno della forma (centro di rotazione) in relazione all'origine del suo genitore. double. |
| newPinY | double | Nuova coordinata y del perno della forma (centro di rotazione) in relazione all'origine del suo genitore. double. |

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


Aggiorna la posizione della forma includendo xform, connessione e geom quando si modifica il testo della forma o di altri. Raccoglieremo i dati della forma come il testo della forma quindi calcoleremo la posizione della forma. Questo metodo è usato solo per aggiornare i dati della forma.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| options | [CalculateOptions](../../com.aspose.diagram/calculateoptions) |  |

### replaceText(String text, String replaceText) {#replaceText-java.lang.String-java.lang.String-}
```
public void replaceText(String text, String replaceText)
```


Sostituisce la stringa di testo di una forma.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | java.lang.String |  |
| replaceText | java.lang.String |  |

### sendBackward() {#sendBackward--}
```
public void sendBackward()
```


Sposta la forma indietro di una posizione nell'ordine Z.

### sendToBack() {#sendToBack--}
```
public void sendToBack()
```


Sposta la forma in fondo all'ordine Z.

### setAngle(double angle) {#setAngle-double-}
```
public void setAngle(double angle)
```


Imposta il nuovo angolo della forma. L'unità dell'angolo è radiante.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| angolo | double | Nuovo angolo la cui unità è radiante, non grado double. |

### setClippingPath(String value) {#setClippingPath-java.lang.String-}
```
public void setClippingPath(String value)
```


Per la descrizione di questa proprietà, vedere [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setConnectorJumpValue(int code, int style) {#setConnectorJumpValue-int-int-}
```
public void setConnectorJumpValue(int code, int style)
```


Imposta il valore del codice Jump e il valore dello stile Jump per il Connector

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| codice | int | Valore Codice Salto |
| stile | int | Stile Codice Salto |

### setConnectorsType(int type) {#setConnectorsType-int-}
```
public void setConnectorsType(int type)
```


Imposta il tipo dei Connectors

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tipo | int | Valore tipo connettori |

### setContainerProperties(ContainerProperties value) {#setContainerProperties-com.aspose.diagram.ContainerProperties-}
```
public void setContainerProperties(ContainerProperties value)
```


Per la descrizione di questa proprietà, consultare [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [ContainerProperties](../../com.aspose.diagram/containerproperties) |  |

### setData1(String value) {#setData1-java.lang.String-}
```
public void setData1(String value)
```


Per la descrizione di questa proprietà, consultare [getData1()](../../com.aspose.diagram/shape\#getData1--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setData2(String value) {#setData2-java.lang.String-}
```
public void setData2(String value)
```


Per la descrizione di questa proprietà, consultare [getData2()](../../com.aspose.diagram/shape\#getData2--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setData3(String value) {#setData3-java.lang.String-}
```
public void setData3(String value)
```


Per la descrizione di questa proprietà, consultare [getData3()](../../com.aspose.diagram/shape\#getData3--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Per la descrizione di questa proprietà, consultare [getDel()](../../com.aspose.diagram/shape\#getDel--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setDiagram(Diagram value) {#setDiagram-com.aspose.diagram.Diagram-}
```
public void setDiagram(Diagram value)
```


Per la descrizione di questa proprietà, consultare [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Diagram](../../com.aspose.diagram/diagram) |  |

### setEvent(Event value) {#setEvent-com.aspose.diagram.Event-}
```
public void setEvent(Event value)
```


Per la descrizione di questa proprietà, consultare [getEvent()](../../com.aspose.diagram/shape\#getEvent--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Event](../../com.aspose.diagram/event) |  |

### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


Per la descrizione di questa proprietà, consultare [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setHeight(double height) {#setHeight-double-}
```
public void setHeight(double height)
```


Imposta la nuova altezza della shape.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altezza | double | Nuova altezza double. |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


Per la descrizione di questa proprietà, consultare [getID()](../../com.aspose.diagram/shape\#getID--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | long |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


Per la descrizione di questa proprietà, consultare [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


Per la descrizione di questa proprietà, consultare [getMaster()](../../com.aspose.diagram/shape\#getMaster--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setMasterShape(Shape value) {#setMasterShape-com.aspose.diagram.Shape-}
```
public void setMasterShape(Shape value)
```


Per la descrizione di questa proprietà, consultare [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Per la descrizione di questa proprietà, consultare [getName()](../../com.aspose.diagram/shape\#getName--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Per la descrizione di questa proprietà, consultare [getNameU()](../../com.aspose.diagram/shape\#getNameU--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


Per la descrizione di questa proprietà, consultare [getPage()](../../com.aspose.diagram/shape\#getPage--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentShape(Shape value) {#setParentShape-com.aspose.diagram.Shape-}
```
public void setParentShape(Shape value)
```


Per la descrizione di questa proprietà, consultare [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


Applica un tema predefinito a questa shape

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


Applica una variante di tema predefinita quickstyle a questa shape

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setPresetThemeStyleMatrics(int styleIndex, int colorIndex) {#setPresetThemeStyleMatrics-int-int-}
```
public void setPresetThemeStyleMatrics(int styleIndex, int colorIndex)
```


Applica una variante di tema predefinita quickstyle a questa shape, come le opzioni di stili tema nell'elenco a discesa degli stili della shape

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| styleIndex | int | la riga della matrice di stile |
| colorIndex | int | la colonna della matrice di stile |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


Applica una variante di tema predefinita a questa shape

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setProps(PropCollection value) {#setProps-com.aspose.diagram.PropCollection-}
```
public void setProps(PropCollection value)
```


Per la descrizione di questa proprietà, consultare [getProps()](../../com.aspose.diagram/shape\#getProps--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [PropCollection](../../com.aspose.diagram/propcollection) |  |

### setText(Text value) {#setText-com.aspose.diagram.Text-}
```
public void setText(Text value)
```


Per la descrizione di questa proprietà, consultare [getText()](../../com.aspose.diagram/shape\#getText--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Text](../../com.aspose.diagram/text) |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


Per la descrizione di questa proprietà, vedere [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setTwoD(boolean value) {#setTwoD-boolean-}
```
public void setTwoD(boolean value)
```


Per la descrizione di questa proprietà, vedere [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### setType(int value) {#setType-int-}
```
public void setType(int value)
```


Per la descrizione di questa proprietà, vedere [getType()](../../com.aspose.diagram/shape\#getType--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


Per la descrizione di questa proprietà, vedere [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.util.UUID |  |

### setWidth(double width) {#setWidth-double-}
```
public void setWidth(double width)
```


Imposta la nuova larghezza della forma.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| larghezza | double | Nuovo widthdouble. |

### setXForm(XForm value) {#setXForm-com.aspose.diagram.XForm-}
```
public void setXForm(XForm value)
```


Per la descrizione di questa proprietà, vedere [getXForm()](../../com.aspose.diagram/shape\#getXForm--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [XForm](../../com.aspose.diagram/xform) |  |

### setXForm1D(XForm1D value) {#setXForm1D-com.aspose.diagram.XForm1D-}
```
public void setXForm1D(XForm1D value)
```


Per la descrizione di questa proprietà, vedere [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [XForm1D](../../com.aspose.diagram/xform1d) |  |

### toHTML(InputStream stream, HTMLSaveOptions options) {#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(InputStream stream, HTMLSaveOptions options)
```


Crea l'html della forma e lo salva in uno stream nel formato specificato.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | java.io.InputStream | Il flusso di output. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Opzioni aggiuntive per la creazione di html |

### toHTML(OutputStream stream, HTMLSaveOptions options) {#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(OutputStream stream, HTMLSaveOptions options)
```


Crea l'html della forma e lo salva in uno stream nel formato specificato.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | java.io.OutputStream | Il flusso di output. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Opzioni aggiuntive per la creazione di html |

### toHTML(String fileName, HTMLSaveOptions options) {#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(String fileName, HTMLSaveOptions options)
```


Crea l'html e lo salva in un file.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fileName | java.lang.String | Il nome file con percorso completo. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | opzioni di salvataggio html |

### toImage(InputStream stream, ImageSaveOptions options) {#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(InputStream stream, ImageSaveOptions options)
```


Crea l'immagine della forma e la salva in uno stream nel formato specificato.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | java.io.InputStream | Il flusso di output. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Opzioni aggiuntive per la creazione di immagine |

### toImage(OutputStream stream, ImageSaveOptions options) {#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(OutputStream stream, ImageSaveOptions options)
```


Crea l'immagine della forma e la salva in uno stream nel formato specificato.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | java.io.OutputStream | Il flusso di output. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Opzioni aggiuntive per la creazione di immagine |

### toImage(String imageFile, ImageSaveOptions options) {#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(String imageFile, ImageSaveOptions options)
```


Crea l'immagine della forma e la salva in un file. L'estensione del nome file determina il formato dell'immagine.

Il formato dell'immagine è specificato utilizzando l'estensione del nome file. Ad esempio, se specifichi "myfile.png", l'immagine verrà salvata nel formato PNG. Sono riconosciute le seguenti estensioni di file: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| imageFile | java.lang.String | Il nome file dell'immagine con percorso completo. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Opzioni aggiuntive per la creazione di immagine |

### toPdf(InputStream stream) {#toPdf-java.io.InputStream-}
```
public void toPdf(InputStream stream)
```


Crea il pdf della forma e lo salva in uno stream.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | java.io.InputStream | Il flusso di output. |

### toPdf(OutputStream stream) {#toPdf-java.io.OutputStream-}
```
public void toPdf(OutputStream stream)
```


Crea il pdf della forma e lo salva in uno stream.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | java.io.OutputStream | Il flusso di output. |

### toPdf(String fileName) {#toPdf-java.lang.String-}
```
public void toPdf(String fileName)
```


Salva la forma in un file pdf.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fileName | java.lang.String | il nome file pdf con percorso completo |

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


Salva la forma in un file svg.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fileName | java.lang.String | il nome file svg con percorso completo |
| options | [SVGSaveOptions](../../com.aspose.diagram/svgsaveoptions) | Opzioni di salvataggio Svg |

### ungroup() {#ungroup--}
```
public void ungroup()
```


Separa forma

### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

