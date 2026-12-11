---
title: "PageProps"
second_title: "Aspose.Diagram för Java API-referens"
description: "Innehåller celler som styr sidattribut såsom sidans bredd, höjd och skala."
type: docs
weight: 286
url: /sv/java/com.aspose.diagram/pageprops/
---

**Inheritance:**
java.lang.Object
```
public class PageProps
```

Innehåller celler som styr sidattribut, såsom sidbredd, höjd och skala.
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [deepClone()](#deepClone--) | Skapar en djup kopia av denna instans. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | En flagga som indikerar om elementet har raderats lokalt. |
| [getDrawingResizeType()](#getDrawingResizeType--) | Avgör om ritningssidan automatiskt ändrar storlek för att passa diagrammet. |
| [getDrawingScale()](#getDrawingScale--) | Representerar värdet för ritningsenheten i den aktuella ritningsskalan. |
| [getDrawingScaleType()](#getDrawingScaleType--) | Specificerar vilken typ av ritningsskala som ska användas för en sida. |
| [getDrawingSizeType()](#getDrawingSizeType--) | Specificerar ritningsstorleken för en sida. |
| [getInhibitSnap()](#getInhibitSnap--) | Specificerar om formerna på en förgrundssida fäster till andra objekt på sidan och former på bakgrundssidan. |
| [getPageHeight()](#getPageHeight--) | Specificerar sidans höjd i ritningsenheter. |
| [getPageScale()](#getPageScale--) | Specificerar värdet för standardsidans enhet i den aktuella ritningsskalan. |
| [getPageWidth()](#getPageWidth--) | Specificerar sidans bredd i ritningsenheter. |
| [getShdwObliqueAngle()](#getShdwObliqueAngle--) | Innehåller ett tal som anger vinkeln för sned riktning när standardsidans skuggtyp tillämpas. |
| [getShdwOffsetX()](#getShdwOffsetX--) | Specificerar avståndet i sidunits som en forms kastskugga förskjuts horisontellt från formen. |
| [getShdwOffsetY()](#getShdwOffsetY--) | Specificerar avståndet i sidunits som en forms kastskugga förskjuts vertikalt från formen. |
| [getShdwScaleFactor()](#getShdwScaleFactor--) | Specificerar procentsatsen för att förstora eller minska en forms skugga. |
| [getShdwType()](#getShdwType--) | Indikerar standardskuggtypen för en sida. |
| [getUIVisibility()](#getUIVisibility--) | Avgör om sidnamnet visas i användargränssnittet (UI). |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | För beskrivningen av denna egenskap, se gärna [getDel()](../../com.aspose.diagram/pageprops\#getDel--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Skapar en djup kopia av denna instans.

**Returns:**
java.lang.Object -
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDel() {#getDel--}
```
public int getDel()
```


En flagga som indikerar om elementet har raderats lokalt. Ett värde på 1 indikerar att elementet raderades lokalt.

**Returns:**
int
### getDrawingResizeType() {#getDrawingResizeType--}
```
public DrawingResizeType getDrawingResizeType()
```


Avgör om ritningssidan automatiskt ändrar storlek för att passa diagrammet.

**Returns:**
[DrawingResizeType](../../com.aspose.diagram/drawingresizetype)
### getDrawingScale() {#getDrawingScale--}
```
public DoubleValue getDrawingScale()
```


Representerar värdet för ritningsenheten i den aktuella ritningsskalan. Ritningsskalan för sidan är förhållandet mellan sidans enhet som finns i PageScale‑elementet och ritningsenheten. Enheterna i detta element bestämmer standardlängden (DL) för sidan.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDrawingScaleType() {#getDrawingScaleType--}
```
public DrawingScaleType getDrawingScaleType()
```


Specificerar vilken typ av ritningsskala som ska användas för en sida.

**Returns:**
[DrawingScaleType](../../com.aspose.diagram/drawingscaletype)
### getDrawingSizeType() {#getDrawingSizeType--}
```
public DrawingSizeType getDrawingSizeType()
```


Specificerar ritningsstorleken för en sida.

**Returns:**
[DrawingSizeType](../../com.aspose.diagram/drawingsizetype)
### getInhibitSnap() {#getInhibitSnap--}
```
public BoolValue getInhibitSnap()
```


Specificerar om formerna på en förgrundssida fäster till andra objekt på sidan och former på bakgrundssidan.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPageHeight() {#getPageHeight--}
```
public DoubleValue getPageHeight()
```


Specificerar sidans höjd i ritningsenheter.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageScale() {#getPageScale--}
```
public DoubleValue getPageScale()
```


Specificerar värdet för standardsidans enhet i den aktuella ritningsskalan. Ritningsskalan för sidan är förhållandet mellan sidans enhet i PageScale‑elementet och ritningsenheten som visas i DrawingScale‑elementet.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageWidth() {#getPageWidth--}
```
public DoubleValue getPageWidth()
```


Specificerar sidans bredd i ritningsenheter.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwObliqueAngle() {#getShdwObliqueAngle--}
```
public DoubleValue getShdwObliqueAngle()
```


Innehåller ett tal som anger vinkeln för sned riktning när standardsidans skuggtyp tillämpas.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwOffsetX() {#getShdwOffsetX--}
```
public DoubleValue getShdwOffsetX()
```


Specificerar avståndet i sidunits som en forms kastskugga förskjuts horisontellt från formen.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwOffsetY() {#getShdwOffsetY--}
```
public DoubleValue getShdwOffsetY()
```


Specificerar avståndet i sidunits som en forms kastskugga förskjuts vertikalt från formen.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwScaleFactor() {#getShdwScaleFactor--}
```
public DoubleValue getShdwScaleFactor()
```


Specificerar procentsatsen för att förstora eller minska en forms skugga.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwType() {#getShdwType--}
```
public ShdwType getShdwType()
```


Indikerar standardskuggtypen för en sida.

**Returns:**
[ShdwType](../../com.aspose.diagram/shdwtype)
### getUIVisibility() {#getUIVisibility--}
```
public UIVisibility getUIVisibility()
```


Bestämmer om sidnamnet visas i användargränssnittet (UI). Ett värde på ett anger att sidan inte är synlig; ett värde på noll anger att sidan är synlig

**Returns:**
[UIVisibility](../../com.aspose.diagram/uivisibility)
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


För beskrivningen av denna egenskap, se gärna [getDel()](../../com.aspose.diagram/pageprops\#getDel--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

