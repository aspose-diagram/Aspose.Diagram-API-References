---
title: "ComboBoxActiveXControl"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir ComboBox ActiveX denetimini temsil eder"
type: docs
weight: 57
url: /tr/java/com.aspose.diagram/comboboxactivexcontrol/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.ActiveXControlBase](../../com.aspose.diagram/activexcontrolbase), [com.aspose.diagram.ActiveXControl](../../com.aspose.diagram/activexcontrol)
```
public class ComboBoxActiveXControl extends ActiveXControl
```

Bir ComboBox ActiveX denetimini temsil eder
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
| [getDropButtonStyle()](#getDropButtonStyle--) | Açılır düğmede görüntülenen sembolü belirtir. |
| [getEnterFieldBehavior()](#getEnterFieldBehavior--) | Denetime girildiğinde seçim davranışını belirtir. |
| [getForeOleColor()](#getForeOleColor--) | ön planın ole rengi. |
| [getHeight()](#getHeight--) | denetimin yüksekliği puan biriminde. |
| [getHideSelection()](#getHideSelection--) | Denetimin odaklanmadığında seçili metnin vurgulanıp vurgulanmadığını gösterir. |
| [getIMEMode()](#getIMEMode--) | Denetim odaklandığında Input Method Editor'ün varsayılan çalışma zamanı modunu. |
| [getListRows()](#getListRows--) | Listede görüntülenecek maksimum satır sayısını temsil eder. |
| [getListStyle()](#getListStyle--) | görsel görünüm. |
| [getListWidth()](#getListWidth--) | puan biriminde genişlik. |
| [getMatchEntry()](#getMatchEntry--) | Kullanıcı yazarken bir ListBox veya ComboBox'un listesini nasıl aradığını gösterir. |
| [getMaxLength()](#getMaxLength--) | maksimum karakter sayısı |
| [getMouseIcon()](#getMouseIcon--) | denetim için fare imlecinde görüntülenecek özel simge. |
| [getMousePointer()](#getMousePointer--) | denetim için fare imlecinde görüntülenen simge türü. |
| [getSelectionMargin()](#getSelectionMargin--) | Kullanıcının metnin solundaki bölgeye tıklayarak bir metin satırı seçip seçemeyeceğini gösterir. |
| [getShowColumnHeads()](#getShowColumnHeads--) | Sütun başlıklarının görüntülenip görüntülenmediğini gösterir. |
| [getShowDropButtonTypeWhen()](#getShowDropButtonTypeWhen--) | Açılır düğmede görüntülenen sembolü belirtir. |
| [getSpecialEffect()](#getSpecialEffect--) | denetimin özel etkisi. |
| [getTextColumn()](#getTextColumn--) | Kullanıcıya görüntülenmek üzere bir ComboBox veya ListBox içindeki sütunu temsil eder. |
| [getType()](#getType--) | ActiveX denetiminin türünü alır. |
| [getValue()](#getValue--) | denetimin değeri. |
| [getWidth()](#getWidth--) | denetimin genişliği nokta biriminde. |
| [hashCode()](#hashCode--) |  |
| [isAutoSize()](#isAutoSize--) | Denetimin tüm içeriğini gösterecek şekilde otomatik olarak yeniden boyutlandırılıp boyutlandırılmayacağını gösterir. |
| [isAutoWordSelected()](#isAutoWordSelected--) | Seçimi genişletmek için kullanılan temel birimi belirtir. |
| [isDragBehaviorEnabled()](#isDragBehaviorEnabled--) | Denetim için sürükle ve bırakın etkin olup olmadığını gösterir. |
| [isEditable()](#isEditable--) | Kullanıcının denetime yazıp yazamayacağını gösterir. |
| [isEnabled()](#isEnabled--) | Denetimin odak alıp kullanıcı tarafından oluşturulan olaylara yanıt verip veremeyeceğini gösterir. |
| [isLocked()](#isLocked--) | Denetimdeki verilerin düzenleme için kilitli olup olmadığını gösterir. |
| [isTransparent()](#isTransparent--) | Denetimin şeffaf olup olmadığını gösterir. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAutoSize(boolean value)](#setAutoSize-boolean-) | Bu özelliğin açıklaması için lütfen bakınız [isAutoSize()](../../com.aspose.diagram/activexcontrol\#isAutoSize--) |
| [setAutoWordSelected(boolean value)](#setAutoWordSelected-boolean-) | Bu özelliğin açıklaması için lütfen bakınız [isAutoWordSelected()](../../com.aspose.diagram/comboboxactivexcontrol\#isAutoWordSelected--) |
| [setBackOleColor(int value)](#setBackOleColor-int-) | Bu özelliğin açıklaması için lütfen bakınız [getBackOleColor()](../../com.aspose.diagram/activexcontrolbase\#getBackOleColor--) |
| [setBorderOleColor(int value)](#setBorderOleColor-int-) | Bu özelliğin açıklaması için lütfen bakınız [getBorderOleColor()](../../com.aspose.diagram/comboboxactivexcontrol\#getBorderOleColor--) |
| [setBorderStyle(int value)](#setBorderStyle-int-) | Bu özelliğin açıklaması için lütfen bakınız [getBorderStyle()](../../com.aspose.diagram/comboboxactivexcontrol\#getBorderStyle--) |
| [setBoundColumn(int value)](#setBoundColumn-int-) | Bu özelliğin açıklaması için lütfen bakınız [getBoundColumn()](../../com.aspose.diagram/comboboxactivexcontrol\#getBoundColumn--) |
| [setColumnCount(int value)](#setColumnCount-int-) | Bu özelliğin açıklaması için lütfen bakınız [getColumnCount()](../../com.aspose.diagram/comboboxactivexcontrol\#getColumnCount--) |
| [setColumnWidths(double value)](#setColumnWidths-double-) | Bu özelliğin açıklaması için lütfen bakınız [getColumnWidths()](../../com.aspose.diagram/comboboxactivexcontrol\#getColumnWidths--) |
| [setDragBehaviorEnabled(boolean value)](#setDragBehaviorEnabled-boolean-) | Bu özelliğin açıklaması için lütfen bakınız [isDragBehaviorEnabled()](../../com.aspose.diagram/comboboxactivexcontrol\#isDragBehaviorEnabled--) |
| [setDropButtonStyle(int value)](#setDropButtonStyle-int-) | Bu özelliğin açıklaması için lütfen bakınız [getDropButtonStyle()](../../com.aspose.diagram/comboboxactivexcontrol\#getDropButtonStyle--) |
| [setEditable(boolean value)](#setEditable-boolean-) | Bu özelliğin açıklaması için lütfen bakınız [isEditable()](../../com.aspose.diagram/comboboxactivexcontrol\#isEditable--) |
| [setEnabled(boolean value)](#setEnabled-boolean-) | Bu özelliğin açıklaması için lütfen bakınız [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--) |
| [setEnterFieldBehavior(boolean value)](#setEnterFieldBehavior-boolean-) | Bu özelliğin açıklaması için, lütfen [getEnterFieldBehavior()](../../com.aspose.diagram/comboboxactivexcontrol\#getEnterFieldBehavior--) adresine bakın. |
| [setForeOleColor(int value)](#setForeOleColor-int-) | Bu özelliğin açıklaması için, lütfen [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--) adresine bakın. |
| [setHeight(double value)](#setHeight-double-) | Bu özelliğin açıklaması için, lütfen [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--) adresine bakın. |
| [setHideSelection(boolean value)](#setHideSelection-boolean-) | Bu özelliğin açıklaması için, lütfen [getHideSelection()](../../com.aspose.diagram/comboboxactivexcontrol\#getHideSelection--) adresine bakın. |
| [setIMEMode(int value)](#setIMEMode-int-) | Bu özelliğin açıklaması için, lütfen [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--) adresine bakın. |
| [setListRows(int value)](#setListRows-int-) | Bu özelliğin açıklaması için, lütfen [getListRows()](../../com.aspose.diagram/comboboxactivexcontrol\#getListRows--) adresine bakın. |
| [setListStyle(int value)](#setListStyle-int-) | Bu özelliğin açıklaması için, lütfen [getListStyle()](../../com.aspose.diagram/comboboxactivexcontrol\#getListStyle--) adresine bakın. |
| [setListWidth(double value)](#setListWidth-double-) | Bu özelliğin açıklaması için, lütfen [getListWidth()](../../com.aspose.diagram/comboboxactivexcontrol\#getListWidth--) adresine bakın. |
| [setLocked(boolean value)](#setLocked-boolean-) | Bu özelliğin açıklaması için, lütfen [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--) adresine bakın. |
| [setMatchEntry(int value)](#setMatchEntry-int-) | Bu özelliğin açıklaması için, lütfen [getMatchEntry()](../../com.aspose.diagram/comboboxactivexcontrol\#getMatchEntry--) adresine bakın. |
| [setMaxLength(int value)](#setMaxLength-int-) | Bu özelliğin açıklaması için, lütfen [getMaxLength()](../../com.aspose.diagram/comboboxactivexcontrol\#getMaxLength--) adresine bakın. |
| [setMouseIcon(byte[] value)](#setMouseIcon-byte---) | Bu özelliğin açıklaması için, lütfen [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--) adresine bakın. |
| [setMousePointer(int value)](#setMousePointer-int-) | Bu özelliğin açıklaması için, lütfen [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--) adresine bakın. |
| [setSelectionMargin(boolean value)](#setSelectionMargin-boolean-) | Bu özelliğin açıklaması için, lütfen [getSelectionMargin()](../../com.aspose.diagram/comboboxactivexcontrol\#getSelectionMargin--) adresine bakın. |
| [setShowColumnHeads(boolean value)](#setShowColumnHeads-boolean-) | Bu özelliğin açıklaması için, lütfen [getShowColumnHeads()](../../com.aspose.diagram/comboboxactivexcontrol\#getShowColumnHeads--) adresine bakın. |
| [setShowDropButtonTypeWhen(int value)](#setShowDropButtonTypeWhen-int-) | Bu özelliğin açıklaması için, lütfen [getShowDropButtonTypeWhen()](../../com.aspose.diagram/comboboxactivexcontrol\#getShowDropButtonTypeWhen--) adresine bakın. |
| [setSpecialEffect(int value)](#setSpecialEffect-int-) | Bu özelliğin açıklaması için, lütfen [getSpecialEffect()](../../com.aspose.diagram/comboboxactivexcontrol\#getSpecialEffect--) adresine bakın. |
| [setTextColumn(int value)](#setTextColumn-int-) | Bu özelliğin açıklaması için, lütfen [getTextColumn()](../../com.aspose.diagram/comboboxactivexcontrol\#getTextColumn--) adresine bakın. |
| [setTransparent(boolean value)](#setTransparent-boolean-) | Bu özelliğin açıklaması için, lütfen [isTransparent()](../../com.aspose.diagram/activexcontrol\#isTransparent--) adresine bakın. |
| [setValue(String value)](#setValue-java.lang.String-) | Bu özelliğin açıklaması için, lütfen [getValue()](../../com.aspose.diagram/comboboxactivexcontrol\#getValue--) adresine bakın. |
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
### getDropButtonStyle() {#getDropButtonStyle--}
```
public int getDropButtonStyle()
```


Açılır düğmede görüntülenen sembolü belirtir.

**Returns:**
int
### getEnterFieldBehavior() {#getEnterFieldBehavior--}
```
public boolean getEnterFieldBehavior()
```


Kontrole girildiğinde seçim davranışını belirtir. True, seçimin kontrolün son etkin olduğu zamandan beri değişmediğini belirtir. False, kontrol içine girildiğinde tüm metnin seçileceğini belirtir.

**Returns:**
boolean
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
### getHideSelection() {#getHideSelection--}
```
public boolean getHideSelection()
```


Denetimin odaklanmadığında seçili metnin vurgulanıp vurgulanmadığını gösterir.

**Returns:**
boolean
### getIMEMode() {#getIMEMode--}
```
public int getIMEMode()
```


Denetim odaklandığında Input Method Editor'ün varsayılan çalışma zamanı modunu.

**Returns:**
int
### getListRows() {#getListRows--}
```
public int getListRows()
```


Listede görüntülenecek maksimum satır sayısını temsil eder.

**Returns:**
int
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
### getMaxLength() {#getMaxLength--}
```
public int getMaxLength()
```


maksimum karakter sayısı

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
### getSelectionMargin() {#getSelectionMargin--}
```
public boolean getSelectionMargin()
```


Kullanıcının metnin solundaki bölgeye tıklayarak bir metin satırı seçip seçemeyeceğini gösterir.

**Returns:**
boolean
### getShowColumnHeads() {#getShowColumnHeads--}
```
public boolean getShowColumnHeads()
```


Sütun başlıklarının görüntülenip görüntülenmediğini gösterir.

**Returns:**
boolean
### getShowDropButtonTypeWhen() {#getShowDropButtonTypeWhen--}
```
public int getShowDropButtonTypeWhen()
```


Açılır düğmede görüntülenen sembolü belirtir.

**Returns:**
int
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
### isAutoWordSelected() {#isAutoWordSelected--}
```
public boolean isAutoWordSelected()
```


Bir seçimi genişletmek için kullanılan temel birimi belirtir. True, temel birimin tek bir karakter olduğunu belirtir. false, temel birimin bir bütün kelime olduğunu belirtir.

**Returns:**
boolean
### isDragBehaviorEnabled() {#isDragBehaviorEnabled--}
```
public boolean isDragBehaviorEnabled()
```


Denetim için sürükle ve bırakın etkin olup olmadığını gösterir.

**Returns:**
boolean
### isEditable() {#isEditable--}
```
public boolean isEditable()
```


Kullanıcının denetime yazıp yazamayacağını gösterir.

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

### setAutoWordSelected(boolean value) {#setAutoWordSelected-boolean-}
```
public void setAutoWordSelected(boolean value)
```


Bu özelliğin açıklaması için lütfen bakınız [isAutoWordSelected()](../../com.aspose.diagram/comboboxactivexcontrol\#isAutoWordSelected--)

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


Bu özelliğin açıklaması için lütfen bakınız [getBorderOleColor()](../../com.aspose.diagram/comboboxactivexcontrol\#getBorderOleColor--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setBorderStyle(int value) {#setBorderStyle-int-}
```
public void setBorderStyle(int value)
```


Bu özelliğin açıklaması için lütfen bakınız [getBorderStyle()](../../com.aspose.diagram/comboboxactivexcontrol\#getBorderStyle--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setBoundColumn(int value) {#setBoundColumn-int-}
```
public void setBoundColumn(int value)
```


Bu özelliğin açıklaması için lütfen bakınız [getBoundColumn()](../../com.aspose.diagram/comboboxactivexcontrol\#getBoundColumn--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setColumnCount(int value) {#setColumnCount-int-}
```
public void setColumnCount(int value)
```


Bu özelliğin açıklaması için lütfen bakınız [getColumnCount()](../../com.aspose.diagram/comboboxactivexcontrol\#getColumnCount--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setColumnWidths(double value) {#setColumnWidths-double-}
```
public void setColumnWidths(double value)
```


Bu özelliğin açıklaması için lütfen bakınız [getColumnWidths()](../../com.aspose.diagram/comboboxactivexcontrol\#getColumnWidths--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setDragBehaviorEnabled(boolean value) {#setDragBehaviorEnabled-boolean-}
```
public void setDragBehaviorEnabled(boolean value)
```


Bu özelliğin açıklaması için lütfen bakınız [isDragBehaviorEnabled()](../../com.aspose.diagram/comboboxactivexcontrol\#isDragBehaviorEnabled--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setDropButtonStyle(int value) {#setDropButtonStyle-int-}
```
public void setDropButtonStyle(int value)
```


Bu özelliğin açıklaması için lütfen bakınız [getDropButtonStyle()](../../com.aspose.diagram/comboboxactivexcontrol\#getDropButtonStyle--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setEditable(boolean value) {#setEditable-boolean-}
```
public void setEditable(boolean value)
```


Bu özelliğin açıklaması için lütfen bakınız [isEditable()](../../com.aspose.diagram/comboboxactivexcontrol\#isEditable--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setEnabled(boolean value) {#setEnabled-boolean-}
```
public void setEnabled(boolean value)
```


Bu özelliğin açıklaması için lütfen bakınız [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setEnterFieldBehavior(boolean value) {#setEnterFieldBehavior-boolean-}
```
public void setEnterFieldBehavior(boolean value)
```


Bu özelliğin açıklaması için, lütfen [getEnterFieldBehavior()](../../com.aspose.diagram/comboboxactivexcontrol\#getEnterFieldBehavior--) adresine bakın.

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

### setHideSelection(boolean value) {#setHideSelection-boolean-}
```
public void setHideSelection(boolean value)
```


Bu özelliğin açıklaması için, lütfen [getHideSelection()](../../com.aspose.diagram/comboboxactivexcontrol\#getHideSelection--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setIMEMode(int value) {#setIMEMode-int-}
```
public void setIMEMode(int value)
```


Bu özelliğin açıklaması için, lütfen [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setListRows(int value) {#setListRows-int-}
```
public void setListRows(int value)
```


Bu özelliğin açıklaması için, lütfen [getListRows()](../../com.aspose.diagram/comboboxactivexcontrol\#getListRows--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setListStyle(int value) {#setListStyle-int-}
```
public void setListStyle(int value)
```


Bu özelliğin açıklaması için, lütfen [getListStyle()](../../com.aspose.diagram/comboboxactivexcontrol\#getListStyle--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setListWidth(double value) {#setListWidth-double-}
```
public void setListWidth(double value)
```


Bu özelliğin açıklaması için, lütfen [getListWidth()](../../com.aspose.diagram/comboboxactivexcontrol\#getListWidth--) adresine bakın.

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


Bu özelliğin açıklaması için, lütfen [getMatchEntry()](../../com.aspose.diagram/comboboxactivexcontrol\#getMatchEntry--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setMaxLength(int value) {#setMaxLength-int-}
```
public void setMaxLength(int value)
```


Bu özelliğin açıklaması için, lütfen [getMaxLength()](../../com.aspose.diagram/comboboxactivexcontrol\#getMaxLength--) adresine bakın.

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

### setSelectionMargin(boolean value) {#setSelectionMargin-boolean-}
```
public void setSelectionMargin(boolean value)
```


Bu özelliğin açıklaması için, lütfen [getSelectionMargin()](../../com.aspose.diagram/comboboxactivexcontrol\#getSelectionMargin--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setShowColumnHeads(boolean value) {#setShowColumnHeads-boolean-}
```
public void setShowColumnHeads(boolean value)
```


Bu özelliğin açıklaması için, lütfen [getShowColumnHeads()](../../com.aspose.diagram/comboboxactivexcontrol\#getShowColumnHeads--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setShowDropButtonTypeWhen(int value) {#setShowDropButtonTypeWhen-int-}
```
public void setShowDropButtonTypeWhen(int value)
```


Bu özelliğin açıklaması için, lütfen [getShowDropButtonTypeWhen()](../../com.aspose.diagram/comboboxactivexcontrol\#getShowDropButtonTypeWhen--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setSpecialEffect(int value) {#setSpecialEffect-int-}
```
public void setSpecialEffect(int value)
```


Bu özelliğin açıklaması için, lütfen [getSpecialEffect()](../../com.aspose.diagram/comboboxactivexcontrol\#getSpecialEffect--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setTextColumn(int value) {#setTextColumn-int-}
```
public void setTextColumn(int value)
```


Bu özelliğin açıklaması için, lütfen [getTextColumn()](../../com.aspose.diagram/comboboxactivexcontrol\#getTextColumn--) adresine bakın.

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


Bu özelliğin açıklaması için, lütfen [getValue()](../../com.aspose.diagram/comboboxactivexcontrol\#getValue--) adresine bakın.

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

