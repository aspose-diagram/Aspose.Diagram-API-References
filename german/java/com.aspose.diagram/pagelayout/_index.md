---
title: "PageLayout"
second_title: "Aspose.Diagram for Java API-Referenz"
description: "Enthält Zellen, die die Seitengestaltungseinstellungen für Formen und Verbinder steuern, wie z. B. den Abstand zwischen allen Formen auf der Seite, den Abstand zwischen allen Verbindern auf der Seite und den Routing‑Stil für alle Verbinder auf der Seite."
type: docs
weight: 281
url: /de/java/com.aspose.diagram/pagelayout/
---

**Inheritance:**
java.lang.Object
```
public class PageLayout
```

Enthält Zellen, die die Seitengestaltungseinstellungen für Formen und Verbinder steuern, wie den Abstand zwischen allen Formen auf der Seite, den Abstand zwischen allen Verbindern auf der Seite und den Routing-Stil für alle Verbinder auf der Seite.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAvenueSizeX()](#getAvenueSizeX--) | Bestimmt die Menge des vertikalen Abstands zwischen Formen auf der Zeichenfläche, wenn Sie Microsoft Visio zum Anordnen von Formen auf der Zeichenfläche verwenden. |
| [getAvenueSizeY()](#getAvenueSizeY--) | Bestimmt die Menge des vertikalen Abstands zwischen Formen auf der Zeichenfläche, wenn Sie Microsoft Visio zum Anordnen von Formen auf der Zeichenfläche verwenden. |
| [getAvoidPageBreaks()](#getAvoidPageBreaks--) | Gibt an, wie Formen auf der Seite platziert werden, wenn Formen angeordnet werden, nachdem ein Benutzer „Formen anordnen“ (Formen‑Menü) auswählt. |
| [getBlockSizeX()](#getBlockSizeX--) | Bestimmt die vertikale Blockgröße, den Bereich, in dem jede Ihrer Formen auf der Zeichenfläche passen muss, wenn Sie Microsoft Visio zum Anordnen von Formen auf der Zeichenfläche verwenden. |
| [getBlockSizeY()](#getBlockSizeY--) | Bestimmt die Menge des horizontalen Abstands zwischen Formen auf der Zeichenfläche, wenn Sie Microsoft Visio zum Anordnen von Formen auf der Zeichenfläche verwenden. |
| [getClass()](#getClass--) |  |
| [getCtrlAsInput()](#getCtrlAsInput--) | Bestimmt, welche Form das übergeordnete Element ist, wenn Formen über Steuerungsgriffe verwendet werden. |
| [getDel()](#getDel--) | Ein Flag, das angibt, ob das Element lokal gelöscht wurde. |
| [getDynamicsOff()](#getDynamicsOff--) | Legt fest, ob platzierbare Formen sich bewegen und Verbindungen um andere Formen und Verbindungen auf der Zeichenfläche herum umgeleitet werden. |
| [getEnableGrid()](#getEnableGrid--) | Legt fest, ob Microsoft Visio Formen basierend auf einem internen Seitenraster anordnet, wenn der Benutzer „Formen anordnen“ (Formmenü) auswählt. |
| [getLineAdjustFrom()](#getLineAdjustFrom--) | Gibt an, welche dynamischen Verbinder auseinander platziert werden sollen, wenn sie übereinander verlaufen. |
| [getLineAdjustTo()](#getLineAdjustTo--) | Gibt an, welche dynamischen Verbinder übereinander ausgerichtet werden sollen, wenn sie übereinander verlaufen. |
| [getLineJumpCode()](#getLineJumpCode--) | Gibt den Zeilensprungstil für alle Verbinder auf der Zeichenfläche an, die keinen lokalen Zeilensprungstil besitzen. |
| [getLineJumpFactorX()](#getLineJumpFactorX--) | Gibt die Größe der Liniensprünge auf horizontalen Segmenten dynamischer Verbindungen auf der Seite an, als Prozentsatz des Werts des Elements LineToLineX (das den horizontalen Abstand zwischen allen Verbindungen auf der Zeichenfläche festlegt). |
| [getLineJumpFactorY()](#getLineJumpFactorY--) | Gibt die Größe der Liniensprünge auf vertikalen Segmenten dynamischer Verbindungen auf der Seite an, als Prozentsatz des Werts des Elements LineToLineY (das den vertikalen Abstand zwischen allen Verbindungen auf der Zeichenfläche festlegt). |
| [getLineJumpStyle()](#getLineJumpStyle--) | Gibt die Richtung von Liniensprüngen auf horizontalen Segmenten dynamischer Verbinder auf der Zeichenfläche an, für die Sie keine lokale Sprungrichtung festgelegt haben. |
| [getLineRouteExt()](#getLineRouteExt--) | Gibt das Standardaussehen für alle Verbinder auf einer Seite an. |
| [getLineToLineX()](#getLineToLineX--) | Legt den minimalen horizontalen Abstand zwischen dynamischen Verbindungen auf der Zeichenfläche fest. |
| [getLineToLineY()](#getLineToLineY--) | Legt den minimalen vertikalen Abstand zwischen dynamischen Verbindungen auf der Zeichenfläche fest. |
| [getLineToNodeX()](#getLineToNodeX--) | Legt den minimalen vertikalen Abstand zwischen dynamischen Verbindungen und Formen auf der Zeichenfläche fest. |
| [getLineToNodeY()](#getLineToNodeY--) | Bestimmt die horizontale Blockgröße, den Bereich, in dem jede Ihrer Formen auf der Zeichenfläche passen muss, wenn Sie Microsoft Visio zum Anordnen von Formen auf der Zeichenfläche verwenden. |
| [getPageLineJumpDirX()](#getPageLineJumpDirX--) | Gibt die Richtung von Liniensprüngen auf vertikalen dynamischen Verbindern auf der Zeichenfläche an, für die Sie keine lokale Sprungrichtung festgelegt haben. |
| [getPageLineJumpDirY()](#getPageLineJumpDirY--) | Legt den minimalen horizontalen Abstand zwischen dynamischen Verbindungen und Formen auf der Zeichenfläche fest. |
| [getPageShapeSplit()](#getPageShapeSplit--) | Gibt an, ob Formen auf der Seite automatisch geteilt werden können. |
| [getPlaceDepth()](#getPlaceDepth--) | Legt fest, ob platzierbare Formen sich entfernen, wenn der Benutzer eine platzierbare Form in die Nähe einer anderen platzierbaren Form auf der Zeichenfläche zieht. |
| [getPlaceFlip()](#getPlaceFlip--) | Gibt an, wie platzierbare Formen auf einer Seite gedreht und/oder gespiegelt werden, wenn Formen mit dem Befehl „Formen anordnen“ in Microsoft Visio angeordnet werden. |
| [getPlaceStyle()](#getPlaceStyle--) | Gibt den Routing-Stil und die Richtung für alle dynamischen Verbinder auf der Zeichenfläche an, die keinen lokalen Routing-Stil besitzen. |
| [getPlowCode()](#getPlowCode--) | Bestimmt die dynamischen Verbinder, zu denen Sie Sprünge hinzufügen möchten. |
| [getResizePage()](#getResizePage--) | Legt fest, ob die Seite vergrößert wird, um die Zeichnung zu umschließen, nachdem ein Benutzer „Formen anordnen“ (Formenmenü) auswählt. |
| [getRouteStyle()](#getRouteStyle--) | Für eine automatisch angeordnete Zeichnung gibt sie die Methode an, mit der die Zeichnung vor der Erstellung des Layouts analysiert wird, und bestimmt den Layouttyp. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getDel()](../../com.aspose.diagram/pagelayout\#getDel--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getAvenueSizeX() {#getAvenueSizeX--}
```
public DoubleValue getAvenueSizeX()
```


Bestimmt die Menge des vertikalen Abstands zwischen Formen auf der Zeichenfläche, wenn Sie Microsoft Visio zum Anordnen von Formen auf der Zeichenfläche verwenden.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getAvenueSizeY() {#getAvenueSizeY--}
```
public DoubleValue getAvenueSizeY()
```


Bestimmt die Menge des vertikalen Abstands zwischen Formen auf der Zeichenfläche, wenn Sie Microsoft Visio zum Anordnen von Formen auf der Zeichenfläche verwenden.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getAvoidPageBreaks() {#getAvoidPageBreaks--}
```
public BoolValue getAvoidPageBreaks()
```


Gibt an, wie Formen auf der Seite platziert werden, wenn Formen angeordnet werden, nachdem ein Benutzer „Formen anordnen“ (Formen‑Menü) auswählt.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getBlockSizeX() {#getBlockSizeX--}
```
public DoubleValue getBlockSizeX()
```


Bestimmt die vertikale Blockgröße, den Bereich, in dem jede Ihrer Formen auf der Zeichenfläche passen muss, wenn Sie Microsoft Visio zum Anordnen von Formen auf der Zeichenfläche verwenden.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getBlockSizeY() {#getBlockSizeY--}
```
public DoubleValue getBlockSizeY()
```


Bestimmt die Menge des horizontalen Abstands zwischen Formen auf der Zeichenfläche, wenn Sie Microsoft Visio zum Anordnen von Formen auf der Zeichenfläche verwenden.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCtrlAsInput() {#getCtrlAsInput--}
```
public BoolValue getCtrlAsInput()
```


Bestimmt, welche Form das übergeordnete Element ist, wenn Formen über Steuerungsgriffe verwendet werden. Dieses Element legt das Verhalten für alle Formen auf der Zeichenfläche fest.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getDel() {#getDel--}
```
public int getDel()
```


Ein Flag, das angibt, ob das Element lokal gelöscht wurde. Ein Wert von 1 bedeutet, dass das Element lokal gelöscht wurde.

**Returns:**
int
### getDynamicsOff() {#getDynamicsOff--}
```
public BoolValue getDynamicsOff()
```


Legt fest, ob platzierbare Formen sich bewegen und Verbindungen um andere Formen und Verbindungen auf der Zeichenfläche herum umgeleitet werden.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getEnableGrid() {#getEnableGrid--}
```
public BoolValue getEnableGrid()
```


Legt fest, ob Microsoft Visio Formen basierend auf einem internen Seitenraster anordnet, wenn der Benutzer „Formen anordnen“ (Formmenü) auswählt.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLineAdjustFrom() {#getLineAdjustFrom--}
```
public LineAdjustFrom getLineAdjustFrom()
```


Gibt an, welche dynamischen Verbinder auseinander platziert werden sollen, wenn sie übereinander verlaufen.

**Returns:**
[LineAdjustFrom](../../com.aspose.diagram/lineadjustfrom)
### getLineAdjustTo() {#getLineAdjustTo--}
```
public LineAdjustTo getLineAdjustTo()
```


Gibt an, welche dynamischen Verbinder übereinander ausgerichtet werden sollen, wenn sie übereinander verlaufen.

**Returns:**
[LineAdjustTo](../../com.aspose.diagram/lineadjustto)
### getLineJumpCode() {#getLineJumpCode--}
```
public LineJumpCode getLineJumpCode()
```


Gibt den Zeilensprungstil für alle Verbinder auf der Zeichenfläche an, die keinen lokalen Zeilensprungstil besitzen.

**Returns:**
[LineJumpCode](../../com.aspose.diagram/linejumpcode)
### getLineJumpFactorX() {#getLineJumpFactorX--}
```
public DoubleValue getLineJumpFactorX()
```


Gibt die Größe der Liniensprünge auf horizontalen Segmenten dynamischer Verbindungen auf der Seite an, als Prozentsatz des Werts des Elements LineToLineX (das den horizontalen Abstand zwischen allen Verbindungen auf der Zeichenfläche festlegt). Der Wert dieses Elements liegt zwischen 0 und 10.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineJumpFactorY() {#getLineJumpFactorY--}
```
public DoubleValue getLineJumpFactorY()
```


Gibt die Größe der Liniensprünge auf vertikalen Segmenten dynamischer Verbindungen auf der Seite an, als Prozentsatz des Werts des Elements LineToLineY (das den vertikalen Abstand zwischen allen Verbindungen auf der Zeichenfläche festlegt). Dieses Element kann einen Wert von 0 bis 10 enthalten.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineJumpStyle() {#getLineJumpStyle--}
```
public LineJumpStyle getLineJumpStyle()
```


Gibt die Richtung von Liniensprüngen auf horizontalen Segmenten dynamischer Verbinder auf der Zeichenfläche an, für die Sie keine lokale Sprungrichtung festgelegt haben.

**Returns:**
[LineJumpStyle](../../com.aspose.diagram/linejumpstyle)
### getLineRouteExt() {#getLineRouteExt--}
```
public LineRouteExt getLineRouteExt()
```


Gibt das Standardaussehen für alle Verbinder auf einer Seite an.

**Returns:**
[LineRouteExt](../../com.aspose.diagram/linerouteext)
### getLineToLineX() {#getLineToLineX--}
```
public DoubleValue getLineToLineX()
```


Legt den minimalen horizontalen Abstand zwischen dynamischen Verbindungen auf der Zeichenfläche fest.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToLineY() {#getLineToLineY--}
```
public DoubleValue getLineToLineY()
```


Legt den minimalen vertikalen Abstand zwischen dynamischen Verbindungen auf der Zeichenfläche fest.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToNodeX() {#getLineToNodeX--}
```
public DoubleValue getLineToNodeX()
```


Legt den minimalen vertikalen Abstand zwischen dynamischen Verbindungen und Formen auf der Zeichenfläche fest.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToNodeY() {#getLineToNodeY--}
```
public DoubleValue getLineToNodeY()
```


Bestimmt die horizontale Blockgröße, den Bereich, in dem jede Ihrer Formen auf der Zeichenfläche passen muss, wenn Sie Microsoft Visio zum Anordnen von Formen auf der Zeichenfläche verwenden.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageLineJumpDirX() {#getPageLineJumpDirX--}
```
public PageLineJumpDirX getPageLineJumpDirX()
```


Gibt die Richtung von Liniensprüngen auf vertikalen dynamischen Verbindern auf der Zeichenfläche an, für die Sie keine lokale Sprungrichtung festgelegt haben.

**Returns:**
[PageLineJumpDirX](../../com.aspose.diagram/pagelinejumpdirx)
### getPageLineJumpDirY() {#getPageLineJumpDirY--}
```
public PageLineJumpDirY getPageLineJumpDirY()
```


Legt den minimalen horizontalen Abstand zwischen dynamischen Verbindungen und Formen auf der Zeichenfläche fest.

**Returns:**
[PageLineJumpDirY](../../com.aspose.diagram/pagelinejumpdiry)
### getPageShapeSplit() {#getPageShapeSplit--}
```
public BoolValue getPageShapeSplit()
```


Gibt an, ob Formen auf der Seite automatisch geteilt werden können.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPlaceDepth() {#getPlaceDepth--}
```
public PlaceDepth getPlaceDepth()
```


Legt fest, ob platzierbare Formen sich entfernen, wenn der Benutzer eine platzierbare Form in die Nähe einer anderen platzierbaren Form auf der Zeichenfläche zieht.

**Returns:**
[PlaceDepth](../../com.aspose.diagram/placedepth)
### getPlaceFlip() {#getPlaceFlip--}
```
public PlaceFlip getPlaceFlip()
```


Gibt an, wie platzierbare Formen auf einer Seite gedreht und/oder gespiegelt werden, wenn Formen mit dem Befehl „Formen anordnen“ in Microsoft Visio angeordnet werden. Die folgenden hexadezimalen Werte sind zulässig.

**Returns:**
[PlaceFlip](../../com.aspose.diagram/placeflip)
### getPlaceStyle() {#getPlaceStyle--}
```
public PlaceStyle getPlaceStyle()
```


Gibt den Routing-Stil und die Richtung für alle dynamischen Verbinder auf der Zeichenfläche an, die keinen lokalen Routing-Stil besitzen.

**Returns:**
[PlaceStyle](../../com.aspose.diagram/placestyle)
### getPlowCode() {#getPlowCode--}
```
public BoolValue getPlowCode()
```


Bestimmt die dynamischen Verbinder, zu denen Sie Sprünge hinzufügen möchten.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getResizePage() {#getResizePage--}
```
public BoolValue getResizePage()
```


Legt fest, ob die Seite vergrößert wird, um die Zeichnung zu umschließen, nachdem ein Benutzer „Formen anordnen“ (Formenmenü) auswählt.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getRouteStyle() {#getRouteStyle--}
```
public RouteStyle getRouteStyle()
```


Für eine automatisch angeordnete Zeichnung gibt sie die Methode an, mit der die Zeichnung vor der Erstellung des Layouts analysiert wird, und bestimmt den Layouttyp.

**Returns:**
[RouteStyle](../../com.aspose.diagram/routestyle)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getDel()](../../com.aspose.diagram/pagelayout\#getDel--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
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

