---
title: "ListBoxActiveXControl"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir ListBox ActiveX denetimini temsil eder."
type: docs
weight: 246
url: /tr/java/com.aspose.diagram/listboxactivexcontrol/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.ActiveXControlBase](../../com.aspose.diagram/activexcontrolbase), [com.aspose.diagram.ActiveXControl](../../com.aspose.diagram/activexcontrol)
```
public class ListBoxActiveXControl extends ActiveXControl
```

Bir ListBox ActiveX denetimini temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBackOleColor()](#getBackOleColor--) | arkaplanın ole rengi. |
| [getBorderOleColor()](#getBorderOleColor--) | arkaplanın ole rengi. |
| [getBorderStyle()](#getBorderStyle--) | denetim tarafından kullanılan kenarlık türü. |
| [getBoundColumn()](#getBoundColumn--) | ComboBox veya ListBox için MultiSelect özelliğinin değeri (fmMultiSelectSingle) olduğunda Value özelliğinin nasıl belirlendiğini temsil eder. |
| [getClass()](#getClass--) |  |
| [getColumnCount()](#getColumnCount--) | ComboBox veya ListBox'ta görüntülenecek sütun sayısını temsil eder. |
| [getColumnWidths()](#getColumnWidths--) | sütunun genişliği. |
| [getData()](#getData--) | denetimin ikili verileri. |
| [getForeOleColor()](#getForeOleColor--) | ön planın ole rengi. |
| [getHeight()](#getHeight--) | denetimin yüksekliği puan biriminde. |
| [getIMEMode()](#getIMEMode--) | Denetim odaklandığında Input Method Editor'ün varsayılan çalışma zamanı modunu. |
| [getIntegralHeight()](#getIntegralHeight--) | Denetimin yalnızca tam metin satırlarını gösterip kısmi satırları göstermeyeceğini gösterir. |
| [getListStyle()](#getListStyle--) | görsel görünüm. |
| [getListWidth()](#getListWidth--) | puan biriminde genişlik. |
| [getMatchEntry()](#getMatchEntry--) | Kullanıcı yazarken bir ListBox veya ComboBox'un listesini nasıl aradığını gösterir. |
| [getMouseIcon()](#getMouseIcon--) | denetim için fare imlecinde görüntülenecek özel simge. |
| [getMousePointer()](#getMousePointer--) | denetim için fare imlecinde görüntülenen simge türü. |
| [getScrollBars()](#getScrollBars--) | Denetimin dikey kaydırma çubukları, yatay kaydırma çubukları, her ikisi ya da hiçbiri olup olmadığını belirtir. |
| [getShowColumnHeads()](#getShowColumnHeads--) | Sütun başlıklarının görüntülenip görüntülenmediğini gösterir. |
| [getSpecialEffect()](#getSpecialEffect--) | denetimin özel etkisi. |
| [getTextColumn()](#getTextColumn--) | Kullanıcıya görüntülenmek üzere bir ComboBox veya ListBox içindeki sütunu temsil eder. |
| [getType()](#getType--) | ActiveX denetiminin türünü alır. |
| [getValue()](#getValue--) | denetimin değeri. |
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
| [setBorderOleColor(int value)](#setBorderOleColor-int-) | Bu özelliğin açıklaması için lütfen [getBorderOleColor()](../../com.aspose.diagram/listboxactivexcontrol\#getBorderOleColor--) |
| [setBorderStyle(int value)](#setBorderStyle-int-) | Bu özelliğin açıklaması için lütfen [getBorderStyle()](../../com.aspose.diagram/listboxactivexcontrol\#getBorderStyle--) |
| [setBoundColumn(int value)](#setBoundColumn-int-) | Bu özelliğin açıklaması için lütfen [getBoundColumn()](../../com.aspose.diagram/listboxactivexcontrol\#getBoundColumn--) |
| [setColumnCount(int value)](#setColumnCount-int-) | Bu özelliğin açıklaması için lütfen [getColumnCount()](../../com.aspose.diagram/listboxactivexcontrol\#getColumnCount--) |
| [setColumnWidths(double value)](#setColumnWidths-double-) | Bu özelliğin açıklaması için lütfen [getColumnWidths()](../../com.aspose.diagram/listboxactivexcontrol\#getColumnWidths--) |
| [setEnabled(boolean value)](#setEnabled-boolean-) | Bu özelliğin açıklaması için lütfen bakınız [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--) |
| [setForeOleColor(int value)](#setForeOleColor-int-) | Bu özelliğin açıklaması için, lütfen [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--) adresine bakın. |
| [setHeight(double value)](#setHeight-double-) | Bu özelliğin açıklaması için, lütfen [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--) adresine bakın. |
| [setIMEMode(int value)](#setIMEMode-int-) | Bu özelliğin açıklaması için, lütfen [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--) adresine bakın. |
| [setIntegralHeight(boolean value)](#setIntegralHeight-boolean-) | Bu özelliğin açıklaması için lütfen [getIntegralHeight()](../../com.aspose.diagram/listboxactivexcontrol\#getIntegralHeight--) |
| [setListStyle(int value)](#setListStyle-int-) | Bu özelliğin açıklaması için lütfen [getListStyle()](../../com.aspose.diagram/listboxactivexcontrol\#getListStyle--) |
| [setListWidth(double value)](#setListWidth-double-) | Bu özelliğin açıklaması için lütfen [getListWidth()](../../com.aspose.diagram/listboxactivexcontrol\#getListWidth--) |
| [setLocked(boolean value)](#setLocked-boolean-) | Bu özelliğin açıklaması için, lütfen [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--) adresine bakın. |
| [setMatchEntry(int value)](#setMatchEntry-int-) | Bu özelliğin açıklaması için lütfen [getMatchEntry()](../../com.aspose.diagram/listboxactivexcontrol\#getMatchEntry--) |
| [setMouseIcon(byte[] value)](#setMouseIcon-byte---) | Bu özelliğin açıklaması için, lütfen [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--) adresine bakın. |
| [setMousePointer(int value)](#setMousePointer-int-) | Bu özelliğin açıklaması için, lütfen [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--) adresine bakın. |
| [setScrollBars(int value)](#setScrollBars-int-) | Bu özelliğin açıklaması için lütfen [getScrollBars()](../../com.aspose.diagram/listboxactivexcontrol\#getScrollBars--) |
| [setShowColumnHeads(boolean value)](#setShowColumnHeads-boolean-) | Bu özelliğin açıklaması için lütfen [getShowColumnHeads()](../../com.aspose.diagram/listboxactivexcontrol\#getShowColumnHeads--) |
| [setSpecialEffect(int value)](#setSpecialEffect-int-) | Bu özelliğin açıklaması için lütfen [getSpecialEffect()](../../com.aspose.diagram/listboxactivexcontrol\#getSpecialEffect--) |
| [setTextColumn(int value)](#setTextColumn-int-) | Bu özelliğin açıklaması için lütfen [getTextColumn()](../../com.aspose.diagram/listboxactivexcontrol\#getTextColumn--) |
| [setTransparent(boolean value)](#setTransparent-boolean-) | Bu özelliğin açıklaması için, lütfen [isTransparent()](../../com.aspose.diagram/activexcontrol\#isTransparent--) adresine bakın. |
| [setValue(String value)](#setValue-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getValue()](../../com.aspose.diagram/listboxactivexcontrol\#getValue--) |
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
### getBoundColumn() {#getBoundColumn--}
```
public int getBoundColumn()
```


ComboBox veya ListBox için MultiSelect özelliğinin değeri (fmMultiSelectSingle) olduğunda Value özelliğinin nasıl belirlendiğini temsil eder.

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColumnCount() {#getColumnCount--}
```
public int getColumnCount()
```


ComboBox veya ListBox'ta görüntülenecek sütun sayısını temsil eder.

**Returns:**
int
### getColumnWidths() {#getColumnWidths--}
```
public double getColumnWidths()
```


sütunun genişliği.

**Returns:**
double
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
### getIntegralHeight() {#getIntegralHeight--}
```
public boolean getIntegralHeight()
```


Denetimin yalnızca tam metin satırlarını gösterip kısmi satırları göstermeyeceğini gösterir.

**Returns:**
boolean
### getListStyle() {#getListStyle--}
```
public int getListStyle()
```


görsel görünüm.

**Returns:**
int
### getListWidth() {#getListWidth--}
```
public double getListWidth()
```


puan biriminde genişlik.

**Returns:**
double
### getMatchEntry() {#getMatchEntry--}
```
public int getMatchEntry()
```


Kullanıcı yazarken bir ListBox veya ComboBox'un listesini nasıl aradığını gösterir.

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
### getScrollBars() {#getScrollBars--}
```
public int getScrollBars()
```


Denetimin dikey kaydırma çubukları, yatay kaydırma çubukları, her ikisi ya da hiçbiri olup olmadığını belirtir.

**Returns:**
int
### getShowColumnHeads() {#getShowColumnHeads--}
```
public boolean getShowColumnHeads()
```


Sütun başlıklarının görüntülenip görüntülenmediğini gösterir.

**Returns:**
boolean
### getSpecialEffect() {#getSpecialEffect--}
```
public int getSpecialEffect()
```


denetimin özel etkisi.

**Returns:**
int
### getTextColumn() {#getTextColumn--}
```
public int getTextColumn()
```


Kullanıcıya görüntülenmek üzere bir ComboBox veya ListBox içindeki sütunu temsil eder.

**Returns:**
int
### getType() {#getType--}
```
public int getType()
```


ActiveX denetiminin türünü alır.

**Returns:**
int
### getValue() {#getValue--}
```
public String getValue()
```


denetimin değeri.

**Returns:**
java.lang.String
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

### setBorderOleColor(int value) {#setBorderOleColor-int-}
```
public void setBorderOleColor(int value)
```


Bu özelliğin açıklaması için lütfen [getBorderOleColor()](../../com.aspose.diagram/listboxactivexcontrol\#getBorderOleColor--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setBorderStyle(int value) {#setBorderStyle-int-}
```
public void setBorderStyle(int value)
```


Bu özelliğin açıklaması için lütfen [getBorderStyle()](../../com.aspose.diagram/listboxactivexcontrol\#getBorderStyle--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setBoundColumn(int value) {#setBoundColumn-int-}
```
public void setBoundColumn(int value)
```


Bu özelliğin açıklaması için lütfen [getBoundColumn()](../../com.aspose.diagram/listboxactivexcontrol\#getBoundColumn--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setColumnCount(int value) {#setColumnCount-int-}
```
public void setColumnCount(int value)
```


Bu özelliğin açıklaması için lütfen [getColumnCount()](../../com.aspose.diagram/listboxactivexcontrol\#getColumnCount--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setColumnWidths(double value) {#setColumnWidths-double-}
```
public void setColumnWidths(double value)
```


Bu özelliğin açıklaması için lütfen [getColumnWidths()](../../com.aspose.diagram/listboxactivexcontrol\#getColumnWidths--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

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

### setIntegralHeight(boolean value) {#setIntegralHeight-boolean-}
```
public void setIntegralHeight(boolean value)
```


Bu özelliğin açıklaması için lütfen [getIntegralHeight()](../../com.aspose.diagram/listboxactivexcontrol\#getIntegralHeight--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setListStyle(int value) {#setListStyle-int-}
```
public void setListStyle(int value)
```


Bu özelliğin açıklaması için lütfen [getListStyle()](../../com.aspose.diagram/listboxactivexcontrol\#getListStyle--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setListWidth(double value) {#setListWidth-double-}
```
public void setListWidth(double value)
```


Bu özelliğin açıklaması için lütfen [getListWidth()](../../com.aspose.diagram/listboxactivexcontrol\#getListWidth--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setLocked(boolean value) {#setLocked-boolean-}
```
public void setLocked(boolean value)
```


Bu özelliğin açıklaması için, lütfen [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setMatchEntry(int value) {#setMatchEntry-int-}
```
public void setMatchEntry(int value)
```


Bu özelliğin açıklaması için lütfen [getMatchEntry()](../../com.aspose.diagram/listboxactivexcontrol\#getMatchEntry--)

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

### setScrollBars(int value) {#setScrollBars-int-}
```
public void setScrollBars(int value)
```


Bu özelliğin açıklaması için lütfen [getScrollBars()](../../com.aspose.diagram/listboxactivexcontrol\#getScrollBars--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setShowColumnHeads(boolean value) {#setShowColumnHeads-boolean-}
```
public void setShowColumnHeads(boolean value)
```


Bu özelliğin açıklaması için lütfen [getShowColumnHeads()](../../com.aspose.diagram/listboxactivexcontrol\#getShowColumnHeads--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSpecialEffect(int value) {#setSpecialEffect-int-}
```
public void setSpecialEffect(int value)
```


Bu özelliğin açıklaması için lütfen [getSpecialEffect()](../../com.aspose.diagram/listboxactivexcontrol\#getSpecialEffect--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setTextColumn(int value) {#setTextColumn-int-}
```
public void setTextColumn(int value)
```


Bu özelliğin açıklaması için lütfen [getTextColumn()](../../com.aspose.diagram/listboxactivexcontrol\#getTextColumn--)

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

### setValue(String value) {#setValue-java.lang.String-}
```
public void setValue(String value)
```


Bu özelliğin açıklaması için lütfen [getValue()](../../com.aspose.diagram/listboxactivexcontrol\#getValue--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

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

