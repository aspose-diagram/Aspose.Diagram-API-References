---
title: "ScrollBarActiveXControl"
second_title: "Aspose.Diagram for Java API Referansı"
description: "ScrollBar kontrolünü temsil eder."
type: docs
weight: 375
url: /tr/java/com.aspose.diagram/scrollbaractivexcontrol/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.ActiveXControlBase](../../com.aspose.diagram/activexcontrolbase), [com.aspose.diagram.ActiveXControl](../../com.aspose.diagram/activexcontrol), [com.aspose.diagram.SpinButtonActiveXControl](../../com.aspose.diagram/spinbuttonactivexcontrol)
```
public class ScrollBarActiveXControl extends SpinButtonActiveXControl
```

ScrollBar kontrolünü temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBackOleColor()](#getBackOleColor--) | arkaplanın ole rengi. |
| [getClass()](#getClass--) |  |
| [getData()](#getData--) | denetimin ikili verileri. |
| [getForeOleColor()](#getForeOleColor--) | ön planın ole rengi. |
| [getHeight()](#getHeight--) | denetimin yüksekliği puan biriminde. |
| [getIMEMode()](#getIMEMode--) | Denetim odaklandığında Input Method Editor'ün varsayılan çalışma zamanı modunu. |
| [getLargeChange()](#getLargeChange--) | Position özelliğinin değiştiği miktar |
| [getMax()](#getMax--) | kabul edilebilir en büyük değer. |
| [getMin()](#getMin--) | kabul edilebilir en küçük değer. |
| [getMouseIcon()](#getMouseIcon--) | denetim için fare imlecinde görüntülenecek özel simge. |
| [getMousePointer()](#getMousePointer--) | denetim için fare imlecinde görüntülenen simge türü. |
| [getOrientation()](#getOrientation--) | SpinButton veya ScrollBar'ın dikey mi yoksa yatay mı yönlendirildiği. |
| [getPosition()](#getPosition--) | değer. |
| [getSmallChange()](#getSmallChange--) | Position özelliğinin değiştiği miktar |
| [getType()](#getType--) | ActiveX denetiminin türünü alır. |
| [getWidth()](#getWidth--) | denetimin genişliği nokta biriminde. |
| [hashCode()](#hashCode--) |  |
| [isAutoSize()](#isAutoSize--) | Denetimin tüm içeriğini gösterecek şekilde otomatik olarak yeniden boyutlandırılıp boyutlandırılmayacağını gösterir. |
| [isEnabled()](#isEnabled--) | Denetimin odak alıp kullanıcı tarafından oluşturulan olaylara yanıt verip veremeyeceğini gösterir. |
| [isLocked()](#isLocked--) | Denetimdeki verilerin düzenleme için kilitli olup olmadığını gösterir. |
| [isTransparent()](#isTransparent--) | Denetimin şeffaf olup olmadığını gösterir. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAutoSize(boolean value)](#setAutoSize-boolean-) | Bu özelliğin açıklaması için lütfen bakınız [isAutoSize()](../../com.aspose.diagram/activexcontrol\#isAutoSize--) |
| [setBackOleColor(int value)](#setBackOleColor-int-) | Bu özelliğin açıklaması için lütfen bakınız [getBackOleColor()](../../com.aspose.diagram/activexcontrolbase\#getBackOleColor--) |
| [setEnabled(boolean value)](#setEnabled-boolean-) | Bu özelliğin açıklaması için lütfen bakınız [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--) |
| [setForeOleColor(int value)](#setForeOleColor-int-) | Bu özelliğin açıklaması için, lütfen [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--) adresine bakın. |
| [setHeight(double value)](#setHeight-double-) | Bu özelliğin açıklaması için, lütfen [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--) adresine bakın. |
| [setIMEMode(int value)](#setIMEMode-int-) | Bu özelliğin açıklaması için, lütfen [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--) adresine bakın. |
| [setLargeChange(int value)](#setLargeChange-int-) | Bu özelliğin açıklaması için lütfen [getLargeChange()](../../com.aspose.diagram/scrollbaractivexcontrol\#getLargeChange--) adresine bakın. |
| [setLocked(boolean value)](#setLocked-boolean-) | Bu özelliğin açıklaması için, lütfen [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--) adresine bakın. |
| [setMax(int value)](#setMax-int-) | Bu özelliğin açıklaması için lütfen [getMax()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getMax--) adresine bakın. |
| [setMin(int value)](#setMin-int-) | Bu özelliğin açıklaması için lütfen [getMin()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getMin--) adresine bakın. |
| [setMouseIcon(byte[] value)](#setMouseIcon-byte---) | Bu özelliğin açıklaması için, lütfen [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--) adresine bakın. |
| [setMousePointer(int value)](#setMousePointer-int-) | Bu özelliğin açıklaması için, lütfen [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--) adresine bakın. |
| [setOrientation(int value)](#setOrientation-int-) | Bu özelliğin açıklaması için lütfen [getOrientation()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getOrientation--) adresine bakın. |
| [setPosition(int value)](#setPosition-int-) | Bu özelliğin açıklaması için lütfen [getPosition()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getPosition--) adresine bakın. |
| [setSmallChange(int value)](#setSmallChange-int-) | Bu özelliğin açıklaması için lütfen [getSmallChange()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getSmallChange--) adresine bakın. |
| [setTransparent(boolean value)](#setTransparent-boolean-) | Bu özelliğin açıklaması için, lütfen [isTransparent()](../../com.aspose.diagram/activexcontrol\#isTransparent--) adresine bakın. |
| [setWidth(double value)](#setWidth-double-) | Bu özelliğin açıklaması için, lütfen [getWidth()](../../com.aspose.diagram/activexcontrolbase\#getWidth--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getBackOleColor() {#getBackOleColor--}
```
public int getBackOleColor()
```


arkaplanın ole rengi.

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getData() {#getData--}
```
public byte[] getData()
```


denetimin ikili verileri.

**Returns:**
byte[]
### getForeOleColor() {#getForeOleColor--}
```
public int getForeOleColor()
```


Ön planın ole rengi. Görüntü kontrolüne uygulanmaz.

**Returns:**
int
### getHeight() {#getHeight--}
```
public double getHeight()
```


denetimin yüksekliği puan biriminde.

**Returns:**
double
### getIMEMode() {#getIMEMode--}
```
public int getIMEMode()
```


Denetim odaklandığında Input Method Editor'ün varsayılan çalışma zamanı modunu.

**Returns:**
int
### getLargeChange() {#getLargeChange--}
```
public int getLargeChange()
```


Position özelliğinin değiştiği miktar

**Returns:**
int
### getMax() {#getMax--}
```
public int getMax()
```


kabul edilebilir en büyük değer.

**Returns:**
int
### getMin() {#getMin--}
```
public int getMin()
```


kabul edilebilir en küçük değer.

**Returns:**
int
### getMouseIcon() {#getMouseIcon--}
```
public byte[] getMouseIcon()
```


denetim için fare imlecinde görüntülenecek özel simge.

**Returns:**
byte[]
### getMousePointer() {#getMousePointer--}
```
public int getMousePointer()
```


denetim için fare imlecinde görüntülenen simge türü.

**Returns:**
int
### getOrientation() {#getOrientation--}
```
public int getOrientation()
```


SpinButton veya ScrollBar'ın dikey mi yoksa yatay mı yönlendirildiği.

**Returns:**
int
### getPosition() {#getPosition--}
```
public int getPosition()
```


değer.

**Returns:**
int
### getSmallChange() {#getSmallChange--}
```
public int getSmallChange()
```


Position özelliğinin değiştiği miktar

**Returns:**
int
### getType() {#getType--}
```
public int getType()
```


ActiveX denetiminin türünü alır.

**Returns:**
int
### getWidth() {#getWidth--}
```
public double getWidth()
```


denetimin genişliği nokta biriminde.

**Returns:**
double
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isAutoSize() {#isAutoSize--}
```
public boolean isAutoSize()
```


Denetimin tüm içeriğini gösterecek şekilde otomatik olarak yeniden boyutlandırılıp boyutlandırılmayacağını gösterir.

**Returns:**
boolean
### isEnabled() {#isEnabled--}
```
public boolean isEnabled()
```


Denetimin odak alıp kullanıcı tarafından oluşturulan olaylara yanıt verip veremeyeceğini gösterir.

**Returns:**
boolean
### isLocked() {#isLocked--}
```
public boolean isLocked()
```


Denetimdeki verilerin düzenleme için kilitli olup olmadığını gösterir.

**Returns:**
boolean
### isTransparent() {#isTransparent--}
```
public boolean isTransparent()
```


Denetimin şeffaf olup olmadığını gösterir.

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAutoSize(boolean value) {#setAutoSize-boolean-}
```
public void setAutoSize(boolean value)
```


Bu özelliğin açıklaması için lütfen bakınız [isAutoSize()](../../com.aspose.diagram/activexcontrol\#isAutoSize--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setBackOleColor(int value) {#setBackOleColor-int-}
```
public void setBackOleColor(int value)
```


Bu özelliğin açıklaması için lütfen bakınız [getBackOleColor()](../../com.aspose.diagram/activexcontrolbase\#getBackOleColor--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setEnabled(boolean value) {#setEnabled-boolean-}
```
public void setEnabled(boolean value)
```


Bu özelliğin açıklaması için lütfen bakınız [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setForeOleColor(int value) {#setForeOleColor-int-}
```
public void setForeOleColor(int value)
```


Bu özelliğin açıklaması için, lütfen [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setHeight(double value) {#setHeight-double-}
```
public void setHeight(double value)
```


Bu özelliğin açıklaması için, lütfen [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setIMEMode(int value) {#setIMEMode-int-}
```
public void setIMEMode(int value)
```


Bu özelliğin açıklaması için, lütfen [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setLargeChange(int value) {#setLargeChange-int-}
```
public void setLargeChange(int value)
```


Bu özelliğin açıklaması için lütfen [getLargeChange()](../../com.aspose.diagram/scrollbaractivexcontrol\#getLargeChange--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setLocked(boolean value) {#setLocked-boolean-}
```
public void setLocked(boolean value)
```


Bu özelliğin açıklaması için, lütfen [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setMax(int value) {#setMax-int-}
```
public void setMax(int value)
```


Bu özelliğin açıklaması için lütfen [getMax()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getMax--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setMin(int value) {#setMin-int-}
```
public void setMin(int value)
```


Bu özelliğin açıklaması için lütfen [getMin()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getMin--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setMouseIcon(byte[] value) {#setMouseIcon-byte---}
```
public void setMouseIcon(byte[] value)
```


Bu özelliğin açıklaması için, lütfen [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | byte[] |  |

### setMousePointer(int value) {#setMousePointer-int-}
```
public void setMousePointer(int value)
```


Bu özelliğin açıklaması için, lütfen [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setOrientation(int value) {#setOrientation-int-}
```
public void setOrientation(int value)
```


Bu özelliğin açıklaması için lütfen [getOrientation()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getOrientation--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPosition(int value) {#setPosition-int-}
```
public void setPosition(int value)
```


Bu özelliğin açıklaması için lütfen [getPosition()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getPosition--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setSmallChange(int value) {#setSmallChange-int-}
```
public void setSmallChange(int value)
```


Bu özelliğin açıklaması için lütfen [getSmallChange()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getSmallChange--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setTransparent(boolean value) {#setTransparent-boolean-}
```
public void setTransparent(boolean value)
```


Bu özelliğin açıklaması için, lütfen [isTransparent()](../../com.aspose.diagram/activexcontrol\#isTransparent--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setWidth(double value) {#setWidth-double-}
```
public void setWidth(double value)
```


Bu özelliğin açıklaması için, lütfen [getWidth()](../../com.aspose.diagram/activexcontrolbase\#getWidth--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

