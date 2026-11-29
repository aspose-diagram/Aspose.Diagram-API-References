---
title: "Line"
second_title: "Aspose.Diagram voor Java API-referentie"
description: "Bevat elementen die algemene positioneringsinformatie over een vorm specificeren."
type: docs
weight: 231
url: /nl/java/com.aspose.diagram/line/
---

**Inheritance:**
java.lang.Object
```
public class Line
```

Bevat elementen die algemene positioneringsinformatie over een vorm specificeren.
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [deepClone()](#deepClone--) | Maakt een diepe kopie van deze instantie. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBeginArrow()](#getBeginArrow--) | Geeft aan of een lijn een pijlpunt of een ander eindformaat heeft bij zijn eerste uiteinde. |
| [getBeginArrowSize()](#getBeginArrowSize--) | Bepaalt de grootte van de pijlpunt aan het begin van de lijn. |
| [getClass()](#getClass--) |  |
| [getCompoundType()](#getCompoundType--) | Specificeert het CompoundType van de lijn van de vorm. |
| [getDel()](#getDel--) | Een vlag die aangeeft of het element lokaal is verwijderd. |
| [getEndArrow()](#getEndArrow--) | Geeft aan of een lijn een pijlpunt of een ander eindformaat heeft bij het laatste uiteinde. |
| [getEndArrowSize()](#getEndArrowSize--) | Specificeert de grootte van de pijlpunt aan het einde van de lijn. |
| [getGradientLine()](#getGradientLine--) | Bevat de huidige opmaakwaarden voor de verlooplijn van de vorm |
| [getLineCap()](#getLineCap--) | Specificeert of een lijn afgeronde of vierkante uiteinden heeft. |
| [getLineColor()](#getLineColor--) | Specificeert de lijnkleur van de vorm. |
| [getLineColorTrans()](#getLineColorTrans--) | Specificeert het transparantieniveau van de lijnkleur van een vorm, van 0 (ondoorzichtig) tot 1 (volledig transparant). |
| [getLinePattern()](#getLinePattern--) | Specificeert het lijnpatroon van de vorm |
| [getLineWeight()](#getLineWeight--) | Specificeert de lijndikte van een vorm. |
| [getRounding()](#getRounding--) | Specificeert de straal van de afrondingsboog die wordt toegepast waar twee aaneengesloten segmenten van een pad elkaar ontmoeten. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBeginArrow(IntValue value)](#setBeginArrow-com.aspose.diagram.IntValue-) | Voor de beschrijving van deze eigenschap, zie [getBeginArrow()](../../com.aspose.diagram/line\#getBeginArrow--) |
| [setBeginArrowSize(ArrowSize value)](#setBeginArrowSize-com.aspose.diagram.ArrowSize-) | Voor de beschrijving van deze eigenschap, zie [getBeginArrowSize()](../../com.aspose.diagram/line\#getBeginArrowSize--) |
| [setCompoundType(CompoundType value)](#setCompoundType-com.aspose.diagram.CompoundType-) | Voor de beschrijving van deze eigenschap, zie [getCompoundType()](../../com.aspose.diagram/line\#getCompoundType--) |
| [setDel(int value)](#setDel-int-) | Voor de beschrijving van deze eigenschap, zie [getDel()](../../com.aspose.diagram/line\#getDel--) |
| [setEndArrow(IntValue value)](#setEndArrow-com.aspose.diagram.IntValue-) | Voor de beschrijving van deze eigenschap, zie [getEndArrow()](../../com.aspose.diagram/line\#getEndArrow--) |
| [setEndArrowSize(ArrowSize value)](#setEndArrowSize-com.aspose.diagram.ArrowSize-) | Voor de beschrijving van deze eigenschap, zie [getEndArrowSize()](../../com.aspose.diagram/line\#getEndArrowSize--) |
| [setLineCap(BoolValue value)](#setLineCap-com.aspose.diagram.BoolValue-) | Voor de beschrijving van deze eigenschap, zie [getLineCap()](../../com.aspose.diagram/line\#getLineCap--) |
| [setLineColor(ColorValue value)](#setLineColor-com.aspose.diagram.ColorValue-) | Voor de beschrijving van deze eigenschap, zie [getLineColor()](../../com.aspose.diagram/line\#getLineColor--) |
| [setLineColorTrans(DoubleValue value)](#setLineColorTrans-com.aspose.diagram.DoubleValue-) | Voor de beschrijving van deze eigenschap, zie [getLineColorTrans()](../../com.aspose.diagram/line\#getLineColorTrans--) |
| [setLinePattern(LinePattern value)](#setLinePattern-com.aspose.diagram.LinePattern-) | Voor de beschrijving van deze eigenschap, zie [getLinePattern()](../../com.aspose.diagram/line\#getLinePattern--) |
| [setLineWeight(DoubleValue value)](#setLineWeight-com.aspose.diagram.DoubleValue-) | Voor de beschrijving van deze eigenschap, zie [getLineWeight()](../../com.aspose.diagram/line\#getLineWeight--) |
| [setRounding(DoubleValue value)](#setRounding-com.aspose.diagram.DoubleValue-) | Voor de beschrijving van deze eigenschap, zie [getRounding()](../../com.aspose.diagram/line\#getRounding--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Maakt een diepe kopie van deze instantie.

**Returns:**
java.lang.Object -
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
### getBeginArrow() {#getBeginArrow--}
```
public IntValue getBeginArrow()
```


Geeft aan of een lijn een pijlpunt of een ander lijn-eindformaat heeft bij zijn eerste vertex. Voer een getal in van 0 tot 45 of de USE-functie met de naam van een aangepast lijn-einde.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getBeginArrowSize() {#getBeginArrowSize--}
```
public ArrowSize getBeginArrowSize()
```


Bepaalt de grootte van de pijlpunt aan het begin van de lijn. Voer een getal in van 0 tot 6.

**Returns:**
[ArrowSize](../../com.aspose.diagram/arrowsize)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCompoundType() {#getCompoundType--}
```
public CompoundType getCompoundType()
```


Specificeert het CompoundType van de lijn van de vorm.

**Returns:**
[CompoundType](../../com.aspose.diagram/compoundtype)
### getDel() {#getDel--}
```
public int getDel()
```


Een vlag die aangeeft of het element lokaal is verwijderd. Een waarde van 1 geeft aan dat het element lokaal is verwijderd.

**Returns:**
int
### getEndArrow() {#getEndArrow--}
```
public IntValue getEndArrow()
```


Geeft aan of een lijn een pijlpunt of een ander eindformaat heeft bij het laatste uiteinde.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getEndArrowSize() {#getEndArrowSize--}
```
public ArrowSize getEndArrowSize()
```


Specificeert de grootte van de pijlpunt aan het einde van de lijn.

**Returns:**
[ArrowSize](../../com.aspose.diagram/arrowsize)
### getGradientLine() {#getGradientLine--}
```
public GradientFill getGradientLine()
```


Bevat de huidige opmaakwaarden voor de verlooplijn van de vorm

**Returns:**
[GradientFill](../../com.aspose.diagram/gradientfill)
### getLineCap() {#getLineCap--}
```
public BoolValue getLineCap()
```


Specificeert of een lijn afgeronde of vierkante uiteinden heeft.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLineColor() {#getLineColor--}
```
public ColorValue getLineColor()
```


Specificeert de lijnkleur van de vorm.

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getLineColorTrans() {#getLineColorTrans--}
```
public DoubleValue getLineColorTrans()
```


Specificeert het transparantieniveau van de lijnkleur van een vorm, van 0 (ondoorzichtig) tot 1 (volledig transparant). De standaardwaarde is 0.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLinePattern() {#getLinePattern--}
```
public LinePattern getLinePattern()
```


Specificeert het lijnpatroon van de vorm

**Returns:**
[LinePattern](../../com.aspose.diagram/linepattern)
### getLineWeight() {#getLineWeight--}
```
public DoubleValue getLineWeight()
```


Specificeert de lijndikte van een vorm. De lijndikte is onafhankelijk van de schaal van de tekening. Als de tekening wordt geschaald, blijft de lijndikte gelijk.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getRounding() {#getRounding--}
```
public DoubleValue getRounding()
```


Specificeert de straal van de afrondingsboog die wordt toegepast waar twee aaneengesloten segmenten van een pad elkaar ontmoeten. Bijvoorbeeld, afronding kan worden gebruikt om een rechthoek afgeronde hoeken te geven.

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




### setBeginArrow(IntValue value) {#setBeginArrow-com.aspose.diagram.IntValue-}
```
public void setBeginArrow(IntValue value)
```


Voor de beschrijving van deze eigenschap, zie [getBeginArrow()](../../com.aspose.diagram/line\#getBeginArrow--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setBeginArrowSize(ArrowSize value) {#setBeginArrowSize-com.aspose.diagram.ArrowSize-}
```
public void setBeginArrowSize(ArrowSize value)
```


Voor de beschrijving van deze eigenschap, zie [getBeginArrowSize()](../../com.aspose.diagram/line\#getBeginArrowSize--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [ArrowSize](../../com.aspose.diagram/arrowsize) |  |

### setCompoundType(CompoundType value) {#setCompoundType-com.aspose.diagram.CompoundType-}
```
public void setCompoundType(CompoundType value)
```


Voor de beschrijving van deze eigenschap, zie [getCompoundType()](../../com.aspose.diagram/line\#getCompoundType--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [CompoundType](../../com.aspose.diagram/compoundtype) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Voor de beschrijving van deze eigenschap, zie [getDel()](../../com.aspose.diagram/line\#getDel--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### setEndArrow(IntValue value) {#setEndArrow-com.aspose.diagram.IntValue-}
```
public void setEndArrow(IntValue value)
```


Voor de beschrijving van deze eigenschap, zie [getEndArrow()](../../com.aspose.diagram/line\#getEndArrow--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setEndArrowSize(ArrowSize value) {#setEndArrowSize-com.aspose.diagram.ArrowSize-}
```
public void setEndArrowSize(ArrowSize value)
```


Voor de beschrijving van deze eigenschap, zie [getEndArrowSize()](../../com.aspose.diagram/line\#getEndArrowSize--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [ArrowSize](../../com.aspose.diagram/arrowsize) |  |

### setLineCap(BoolValue value) {#setLineCap-com.aspose.diagram.BoolValue-}
```
public void setLineCap(BoolValue value)
```


Voor de beschrijving van deze eigenschap, zie [getLineCap()](../../com.aspose.diagram/line\#getLineCap--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setLineColor(ColorValue value) {#setLineColor-com.aspose.diagram.ColorValue-}
```
public void setLineColor(ColorValue value)
```


Voor de beschrijving van deze eigenschap, zie [getLineColor()](../../com.aspose.diagram/line\#getLineColor--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [ColorValue](../../com.aspose.diagram/colorvalue) |  |

### setLineColorTrans(DoubleValue value) {#setLineColorTrans-com.aspose.diagram.DoubleValue-}
```
public void setLineColorTrans(DoubleValue value)
```


Voor de beschrijving van deze eigenschap, zie [getLineColorTrans()](../../com.aspose.diagram/line\#getLineColorTrans--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setLinePattern(LinePattern value) {#setLinePattern-com.aspose.diagram.LinePattern-}
```
public void setLinePattern(LinePattern value)
```


Voor de beschrijving van deze eigenschap, zie [getLinePattern()](../../com.aspose.diagram/line\#getLinePattern--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [LinePattern](../../com.aspose.diagram/linepattern) |  |

### setLineWeight(DoubleValue value) {#setLineWeight-com.aspose.diagram.DoubleValue-}
```
public void setLineWeight(DoubleValue value)
```


Voor de beschrijving van deze eigenschap, zie [getLineWeight()](../../com.aspose.diagram/line\#getLineWeight--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setRounding(DoubleValue value) {#setRounding-com.aspose.diagram.DoubleValue-}
```
public void setRounding(DoubleValue value)
```


Voor de beschrijving van deze eigenschap, zie [getRounding()](../../com.aspose.diagram/line\#getRounding--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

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

