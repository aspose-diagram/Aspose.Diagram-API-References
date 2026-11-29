---
title: "LoadOptions"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir diyagramı Diagram nesnesine yüklerken ek seçenekleri belirtmeye izin verir."
type: docs
weight: 250
url: /tr/java/com.aspose.diagram/loadoptions/
---

**Inheritance:**
java.lang.Object
```
public class LoadOptions
```

Bir diyagramı Diagram nesnesine yüklerken ek seçenekleri belirtmeye izin verir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [LoadOptions()](#LoadOptions--) | Bu sınıfın yeni bir örneğini varsayılan değerlerle başlatır. |
| [LoadOptions(int format)](#LoadOptions-int-) | Bu sınıfın yeni bir örneğini belirtilen formatla başlatır. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontConfigs()](#getFontConfigs--) | bireysel yazı tipi yapılandırmaları. |
| [getInterruptMonitor()](#getInterruptMonitor--) | kesinti izleyicisi. |
| [getLoadFilter()](#getLoadFilter--) | Verilerin nasıl yükleneceğini belirten filtre. |
| [getLoadFormat()](#getLoadFormat--) | Yüklenecek diyagramın formatını belirtir. |
| [getLocale()](#getLocale--) | Dosya yüklendiği anda diyagram için kullanılan Locale. |
| [getPages()](#getPages--) | Yüklenecek sayfaların dizinini belirtir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFontConfigs(IndividualFontConfigs value)](#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-) | Bu özelliğin açıklaması için lütfen bakınız [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--) |
| [setInterruptMonitor(AbstractInterruptMonitor value)](#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-) | Bu özelliğin açıklaması için lütfen bakınız [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--) |
| [setLoadFilter(LoadFilter value)](#setLoadFilter-com.aspose.diagram.LoadFilter-) | Bu özelliğin açıklaması için lütfen bakınız [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--) |
| [setLoadFormat(int value)](#setLoadFormat-int-) | Bu özelliğin açıklaması için lütfen bakınız [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--) |
| [setLocale(Locale value)](#setLocale-java.util.Locale-) | Bu özelliğin açıklaması için lütfen bakınız [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--) |
| [setPages(ArrayList value)](#setPages-java.util.ArrayList-) | Bu özelliğin açıklaması için lütfen bakınız [getPages()](../../com.aspose.diagram/loadoptions\#getPages--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LoadOptions() {#LoadOptions--}
```
public LoadOptions()
```


Bu sınıfın yeni bir örneğini varsayılan değerlerle başlatır. Varsayılan dosya formatı Aspose.Diagram.LoadFileFormat olarak ayarlanmıştır.

### LoadOptions(int format) {#LoadOptions-int-}
```
public LoadOptions(int format)
```


Bu sınıfın yeni bir örneğini belirtilen formatla başlatır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| format | int | Aspose.Diagram.LoadFileFormat dosya yükleme formatı. |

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFontConfigs() {#getFontConfigs--}
```
public IndividualFontConfigs getFontConfigs()
```


bireysel yazı tipi yapılandırmaları. Yalnızca bu [Diagram](../../com.aspose.diagram/diagram) için çalışır; bu [LoadOptions](../../com.aspose.diagram/loadoptions) ile yükleme yapar.

**Returns:**
[IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs)
### getInterruptMonitor() {#getInterruptMonitor--}
```
public AbstractInterruptMonitor getInterruptMonitor()
```


kesinti izleyicisi.

**Returns:**
[AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor)
### getLoadFilter() {#getLoadFilter--}
```
public LoadFilter getLoadFilter()
```


Verilerin nasıl yükleneceğini belirten filtre.

**Returns:**
[LoadFilter](../../com.aspose.diagram/loadfilter)
### getLoadFormat() {#getLoadFormat--}
```
public int getLoadFormat()
```


Yüklenecek diyagramın formatını belirtir. Varsayılan değer Aspose.Diagram.LoadFileFormat'tir. Aspose.Diagram.LoadFileFormat okunur/yazılır.

**Returns:**
int
### getLocale() {#getLocale--}
```
public Locale getLocale()
```


Dosya yüklendiği anda diyagram için kullanılan Locale.

**Returns:**
java.util.Locale
### getPages() {#getPages--}
```
public ArrayList getPages()
```


Yüklenecek sayfaların dizinini belirtir.

**Returns:**
java.util.ArrayList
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




### setFontConfigs(IndividualFontConfigs value) {#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-}
```
public void setFontConfigs(IndividualFontConfigs value)
```


Bu özelliğin açıklaması için lütfen bakınız [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs) |  |

### setInterruptMonitor(AbstractInterruptMonitor value) {#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-}
```
public void setInterruptMonitor(AbstractInterruptMonitor value)
```


Bu özelliğin açıklaması için lütfen bakınız [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor) |  |

### setLoadFilter(LoadFilter value) {#setLoadFilter-com.aspose.diagram.LoadFilter-}
```
public void setLoadFilter(LoadFilter value)
```


Bu özelliğin açıklaması için lütfen bakınız [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [LoadFilter](../../com.aspose.diagram/loadfilter) |  |

### setLoadFormat(int value) {#setLoadFormat-int-}
```
public void setLoadFormat(int value)
```


Bu özelliğin açıklaması için lütfen bakınız [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setLocale(Locale value) {#setLocale-java.util.Locale-}
```
public void setLocale(Locale value)
```


Bu özelliğin açıklaması için lütfen bakınız [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.util.Locale |  |

### setPages(ArrayList value) {#setPages-java.util.ArrayList-}
```
public void setPages(ArrayList value)
```


Bu özelliğin açıklaması için lütfen bakınız [getPages()](../../com.aspose.diagram/loadoptions\#getPages--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.util.ArrayList |  |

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

