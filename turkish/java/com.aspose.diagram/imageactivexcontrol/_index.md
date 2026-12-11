---
title: "ImageActiveXControl"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Görüntü denetimini temsil eder."
type: docs
weight: 207
url: /tr/java/com.aspose.diagram/imageactivexcontrol/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.ActiveXControlBase](../../com.aspose.diagram/activexcontrolbase), [com.aspose.diagram.ActiveXControl](../../com.aspose.diagram/activexcontrol)
```
public class ImageActiveXControl extends ActiveXControl
```

Görüntü denetimini temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBackOleColor()](#getBackOleColor--) | arkaplanın ole rengi. |
| [getBorderOleColor()](#getBorderOleColor--) | arkaplanın ole rengi. |
| [getBorderStyle()](#getBorderStyle--) | denetim tarafından kullanılan kenarlık türü. |
| [getClass()](#getClass--) |  |
| [getData()](#getData--) | denetimin ikili verileri. |
| [getForeOleColor()](#getForeOleColor--) | ön planın ole rengi. |
| [getHeight()](#getHeight--) | denetimin yüksekliği puan biriminde. |
| [getIMEMode()](#getIMEMode--) | Denetim odaklandığında Input Method Editor'ün varsayılan çalışma zamanı modunu. |
| [getMouseIcon()](#getMouseIcon--) | denetim için fare imlecinde görüntülenecek özel simge. |
| [getMousePointer()](#getMousePointer--) | denetim için fare imlecinde görüntülenen simge türü. |
| [getPicture()](#getPicture--) | resmin verisi. |
| [getPictureAlignment()](#getPictureAlignment--) | Form veya Görüntü içindeki resmin hizalaması. |
| [getPictureSizeMode()](#getPictureSizeMode--) | resmin nasıl görüntüleneceği. |
| [getSpecialEffect()](#getSpecialEffect--) | denetimin özel etkisi. |
| [getType()](#getType--) | ActiveX denetiminin türünü alır. |
| [getWidth()](#getWidth--) | denetimin genişliği nokta biriminde. |
| [hashCode()](#hashCode--) |  |
| [isAutoSize()](#isAutoSize--) | Denetimin tüm içeriğini gösterecek şekilde otomatik olarak yeniden boyutlandırılıp boyutlandırılmayacağını gösterir. |
| [isEnabled()](#isEnabled--) | Denetimin odak alıp kullanıcı tarafından oluşturulan olaylara yanıt verip veremeyeceğini gösterir. |
| [isLocked()](#isLocked--) | Denetimdeki verilerin düzenleme için kilitli olup olmadığını gösterir. |
| [isTiled()](#isTiled--) | Resmin arka plan boyunca döşenip döşenmediğini gösterir. |
| [isTransparent()](#isTransparent--) | Denetimin şeffaf olup olmadığını gösterir. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAutoSize(boolean value)](#setAutoSize-boolean-) | Bu özelliğin açıklaması için lütfen [isAutoSize()](../../com.aspose.diagram/imageactivexcontrol\#isAutoSize--) |
| [setBackOleColor(int value)](#setBackOleColor-int-) | Bu özelliğin açıklaması için lütfen bakınız [getBackOleColor()](../../com.aspose.diagram/activexcontrolbase\#getBackOleColor--) |
| [setBorderOleColor(int value)](#setBorderOleColor-int-) | Bu özelliğin açıklaması için lütfen [getBorderOleColor()](../../com.aspose.diagram/imageactivexcontrol\#getBorderOleColor--) |
| [setBorderStyle(int value)](#setBorderStyle-int-) | Bu özelliğin açıklaması için lütfen [getBorderStyle()](../../com.aspose.diagram/imageactivexcontrol\#getBorderStyle--) |
| [setEnabled(boolean value)](#setEnabled-boolean-) | Bu özelliğin açıklaması için lütfen bakınız [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--) |
| [setForeOleColor(int value)](#setForeOleColor-int-) | Bu özelliğin açıklaması için, lütfen [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--) adresine bakın. |
| [setHeight(double value)](#setHeight-double-) | Bu özelliğin açıklaması için, lütfen [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--) adresine bakın. |
| [setIMEMode(int value)](#setIMEMode-int-) | Bu özelliğin açıklaması için, lütfen [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--) adresine bakın. |
| [setLocked(boolean value)](#setLocked-boolean-) | Bu özelliğin açıklaması için, lütfen [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--) adresine bakın. |
| [setMouseIcon(byte[] value)](#setMouseIcon-byte---) | Bu özelliğin açıklaması için, lütfen [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--) adresine bakın. |
| [setMousePointer(int value)](#setMousePointer-int-) | Bu özelliğin açıklaması için, lütfen [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--) adresine bakın. |
| [setPicture(byte[] value)](#setPicture-byte---) | Bu özelliğin açıklaması için lütfen [getPicture()](../../com.aspose.diagram/imageactivexcontrol\#getPicture--) |
| [setPictureAlignment(int value)](#setPictureAlignment-int-) | Bu özelliğin açıklaması için lütfen [getPictureAlignment()](../../com.aspose.diagram/imageactivexcontrol\#getPictureAlignment--) |
| [setPictureSizeMode(int value)](#setPictureSizeMode-int-) | Bu özelliğin açıklaması için lütfen [getPictureSizeMode()](../../com.aspose.diagram/imageactivexcontrol\#getPictureSizeMode--) |
| [setSpecialEffect(int value)](#setSpecialEffect-int-) | Bu özelliğin açıklaması için lütfen [getSpecialEffect()](../../com.aspose.diagram/imageactivexcontrol\#getSpecialEffect--) |
| [setTiled(boolean value)](#setTiled-boolean-) | Bu özelliğin açıklaması için lütfen [isTiled()](../../com.aspose.diagram/imageactivexcontrol\#isTiled--) |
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
### getBorderOleColor() {#getBorderOleColor--}
```
public int getBorderOleColor()
```


arkaplanın ole rengi.

**Returns:**
int
### getBorderStyle() {#getBorderStyle--}
```
public int getBorderStyle()
```


denetim tarafından kullanılan kenarlık türü.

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
### getPicture() {#getPicture--}
```
public byte[] getPicture()
```


resmin verisi.

**Returns:**
byte[]
### getPictureAlignment() {#getPictureAlignment--}
```
public int getPictureAlignment()
```


Form veya Görüntü içindeki resmin hizalaması.

**Returns:**
int
### getPictureSizeMode() {#getPictureSizeMode--}
```
public int getPictureSizeMode()
```


resmin nasıl görüntüleneceği.

**Returns:**
int
### getSpecialEffect() {#getSpecialEffect--}
```
public int getSpecialEffect()
```


denetimin özel etkisi.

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
### isTiled() {#isTiled--}
```
public boolean isTiled()
```


Resmin arka plan boyunca döşenip döşenmediğini gösterir.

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


Bu özelliğin açıklaması için lütfen [isAutoSize()](../../com.aspose.diagram/imageactivexcontrol\#isAutoSize--)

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

### setBorderOleColor(int value) {#setBorderOleColor-int-}
```
public void setBorderOleColor(int value)
```


Bu özelliğin açıklaması için lütfen [getBorderOleColor()](../../com.aspose.diagram/imageactivexcontrol\#getBorderOleColor--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setBorderStyle(int value) {#setBorderStyle-int-}
```
public void setBorderStyle(int value)
```


Bu özelliğin açıklaması için lütfen [getBorderStyle()](../../com.aspose.diagram/imageactivexcontrol\#getBorderStyle--)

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

### setLocked(boolean value) {#setLocked-boolean-}
```
public void setLocked(boolean value)
```


Bu özelliğin açıklaması için, lütfen [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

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

### setPicture(byte[] value) {#setPicture-byte---}
```
public void setPicture(byte[] value)
```


Bu özelliğin açıklaması için lütfen [getPicture()](../../com.aspose.diagram/imageactivexcontrol\#getPicture--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | byte[] |  |

### setPictureAlignment(int value) {#setPictureAlignment-int-}
```
public void setPictureAlignment(int value)
```


Bu özelliğin açıklaması için lütfen [getPictureAlignment()](../../com.aspose.diagram/imageactivexcontrol\#getPictureAlignment--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPictureSizeMode(int value) {#setPictureSizeMode-int-}
```
public void setPictureSizeMode(int value)
```


Bu özelliğin açıklaması için lütfen [getPictureSizeMode()](../../com.aspose.diagram/imageactivexcontrol\#getPictureSizeMode--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setSpecialEffect(int value) {#setSpecialEffect-int-}
```
public void setSpecialEffect(int value)
```


Bu özelliğin açıklaması için lütfen [getSpecialEffect()](../../com.aspose.diagram/imageactivexcontrol\#getSpecialEffect--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setTiled(boolean value) {#setTiled-boolean-}
```
public void setTiled(boolean value)
```


Bu özelliğin açıklaması için lütfen [isTiled()](../../com.aspose.diagram/imageactivexcontrol\#isTiled--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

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

