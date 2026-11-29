---
title: "Bild"
second_title: "Aspose.Diagram för Java API-referens"
description: "Innehåller gamma-, ljusstyrke-, kontrast-, oskärpa-, skärpnings-, brusreducerings- och transparensvärden för en bitmap."
type: docs
weight: 206
url: /sv/java/com.aspose.diagram/image/
---

**Inheritance:**
java.lang.Object
```
public class Image
```

Innehåller gamma-, ljusstyrke-, kontrast-, oskärpa-, skärpnings-, brusreducerings- och transparensvärden för en bitmap.
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBlur()](#getBlur--) | Suddar eller mjukar en bitmap-bild. |
| [getBrightness()](#getBrightness--) | Justerar ljusstyrkan på en bitmap-bild. |
| [getClass()](#getClass--) |  |
| [getContrast()](#getContrast--) | Anger kontrasten för en bitmap-bild. |
| [getDel()](#getDel--) | En flagga som indikerar om elementet har raderats lokalt. |
| [getDenoise()](#getDenoise--) | Tar bort brus (pixlar som har slumpmässigt fördelade färgnivåer) från en bitmap-bild. |
| [getGamma()](#getGamma--) | Justerar eller korrigerar intensiteten på en bild för en specifik utmatningsenhet, såsom en bildskärm eller skanner. |
| [getSharpen()](#getSharpen--) | Anger mängden för att skärpa en bitmap-bild. |
| [getTransparency()](#getTransparency--) | Anger transparensnivån för ett lagerfärg, från 0 (opak) till 1 (fullt transparent). |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | För beskrivningen av denna egenskap, se [getDel()](../../com.aspose.diagram/image\#getDel--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getBlur() {#getBlur--}
```
public DoubleValue getBlur()
```


Suddar eller mjukar en bitmap-bild. Blur-elementet innehåller ett värde mellan 0 och 1; standardvärdet är 0.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getBrightness() {#getBrightness--}
```
public DoubleValue getBrightness()
```


Justerar ljusstyrkan på en bitmap-bild. Brightness-elementet innehåller ett värde mellan 0 och 1; standardvärdet är 0.5.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getContrast() {#getContrast--}
```
public DoubleValue getContrast()
```


Anger kontrasten för en bitmap-bild. Contrast-elementet innehåller ett värde mellan 0 och 1.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDel() {#getDel--}
```
public int getDel()
```


En flagga som indikerar om elementet har raderats lokalt. Ett värde på 1 indikerar att elementet raderades lokalt.

**Returns:**
int
### getDenoise() {#getDenoise--}
```
public DoubleValue getDenoise()
```


Tar bort brus (pixlar som har slumpmässigt fördelade färgnivåer) från en bitmap-bild.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getGamma() {#getGamma--}
```
public DoubleValue getGamma()
```


Justera eller korrigera intensiteten i en bild för en specifik utmatningsenhet, såsom en bildskärm eller skanner. Standardvärdet är 1 (ingen korrigering.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getSharpen() {#getSharpen--}
```
public DoubleValue getSharpen()
```


Anger mängden för att skärpa en bitmap-bild. Att skärpa en bild fokuserar den genom att öka kontrasten mellan intilliggande pixlar.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getTransparency() {#getTransparency--}
```
public DoubleValue getTransparency()
```


Anger transparensnivån för ett lagerfärg, från 0 (opak) till 1 (fullt transparent).

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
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


För beskrivningen av denna egenskap, se [getDel()](../../com.aspose.diagram/image\#getDel--)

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

