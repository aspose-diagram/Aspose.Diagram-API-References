---
title: "XPSSaveOptions"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Diagram sayfalarını XPS'ye render ederken ek seçenekler belirtmeye izin verir."
type: docs
weight: 478
url: /tr/java/com.aspose.diagram/xpssaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.SaveOptions](../../com.aspose.diagram/saveoptions)
```
public class XPSSaveOptions extends SaveOptions
```

Diagram sayfalarını XPS'ye render ederken ek seçenekler belirtmeye izin verir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [XPSSaveOptions()](#XPSSaveOptions--) | Bu sınıfın yeni bir örneğini başlatır; bu örnek bir belgeyi Aspose.Diagram.SaveFileFormat formatında kaydetmek için kullanılabilir. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [createSaveOptions(int saveFormat)](#createSaveOptions-int-) | Belirtilen kaydetme formatına uygun bir sınıfın kaydetme seçenekleri nesnesini oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefaultFont()](#getDefaultFont--) | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, pdf, görüntü veya XPS'de blok olarak görünebilir. |
| [getExportHiddenPage()](#getExportHiddenPage--) | Gizli sayfanın dışa aktarılıp aktarılmayacağını tanımlar. |
| [getPageCount()](#getPageCount--) | XPS'de işlenecek sayfa sayısı. |
| [getPageIndex()](#getPageIndex--) | Oluşturulacak ilk sayfanın 0 tabanlı indeksi. |
| [getSaveForegroundPagesOnly()](#getSaveForegroundPagesOnly--) | Tüm sayfaların görüntü olarak mı yoksa yalnızca ön planın mı kaydedileceğini belirtir. |
| [getSaveFormat()](#getSaveFormat--) | Bu kaydetme seçenekleri nesnesi kullanılırsa, oluşturulan diyagram sayfalarının hangi formatta kaydedileceğini belirtir. |
| [getWarningCallback()](#getWarningCallback--) | uyarı geri çağrısı. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDefaultFont(String value)](#setDefaultFont-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--) adresine bakın. |
| [setExportHiddenPage(boolean value)](#setExportHiddenPage-boolean-) | Bu özelliğin açıklaması için lütfen [getExportHiddenPage()](../../com.aspose.diagram/xpssaveoptions\#getExportHiddenPage--) adresine bakın. |
| [setPageCount(int value)](#setPageCount-int-) | Bu özelliğin açıklaması için lütfen [getPageCount()](../../com.aspose.diagram/xpssaveoptions\#getPageCount--) adresine bakın. |
| [setPageIndex(int value)](#setPageIndex-int-) | Bu özelliğin açıklaması için lütfen [getPageIndex()](../../com.aspose.diagram/xpssaveoptions\#getPageIndex--) adresine bakın. |
| [setSaveForegroundPagesOnly(boolean value)](#setSaveForegroundPagesOnly-boolean-) | Bu özelliğin açıklaması için lütfen [getSaveForegroundPagesOnly()](../../com.aspose.diagram/xpssaveoptions\#getSaveForegroundPagesOnly--) adresine bakın. |
| [setSaveFormat(int value)](#setSaveFormat-int-) | Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/xpssaveoptions\#getSaveFormat--) adresine bakın. |
| [setWarningCallback(IWarningCallback value)](#setWarningCallback-com.aspose.diagram.IWarningCallback-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### XPSSaveOptions() {#XPSSaveOptions--}
```
public XPSSaveOptions()
```


Bu sınıfın yeni bir örneğini başlatır; bu örnek bir belgeyi Aspose.Diagram.SaveFileFormat formatında kaydetmek için kullanılabilir.

### createSaveOptions(int saveFormat) {#createSaveOptions-int-}
```
public static SaveOptions createSaveOptions(int saveFormat)
```


Belirtilen kaydetme formatına uygun bir sınıfın kaydetme seçenekleri nesnesini oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| saveFormat | int | Kaydetme seçenekleri nesnesi oluşturulacak Aspose.Diagram.SaveFileFormat. |

**Returns:**
[SaveOptions](../../com.aspose.diagram/saveoptions) - An object of a class that derives from [SaveOptions](../../com.aspose.diagram/saveoptions).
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
### getDefaultFont() {#getDefaultFont--}
```
public String getDefaultFont()
```


Diyagramdaki karakterler Unicode ise ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, pdf, görüntü veya XPS'te blok olarak görünebilir. MingLiu veya MS Gothic gibi bir DefaultFont ayarlayarak bu karakterlerin gösterilmesini sağlayın.

**Returns:**
java.lang.String
### getExportHiddenPage() {#getExportHiddenPage--}
```
public boolean getExportHiddenPage()
```


Gizli sayfanın dışa aktarılması gerekip gerekmediğini tanımlar. Varsayılan değer true'dur.

**Returns:**
boolean
### getPageCount() {#getPageCount--}
```
public int getPageCount()
```


XPS'de işlenecek sayfa sayısı. Varsayılan değer MaxValue'dir ve bu, diyagramın tüm sayfalarının işleneceği anlamına gelir.

**Returns:**
int
### getPageIndex() {#getPageIndex--}
```
public int getPageIndex()
```


İşlenecek ilk sayfanın 0 tabanlı indeksi. Varsayılan değer 0'dır.

**Returns:**
int
### getSaveForegroundPagesOnly() {#getSaveForegroundPagesOnly--}
```
public boolean getSaveForegroundPagesOnly()
```


Tüm sayfaların görüntüye kaydedilip kaydedilmeyeceğini yoksa yalnızca ön planın kaydedileceğini belirtir. true ise yalnızca ön plan sayfaları (varsa arka planla birlikte) işlenir. false ise ön plan sayfaları (varsa arka planla birlikte) işlendiğinden sonra boş arka plan sayfaları işlenir. Yalnızca PageCount > 1 olduğunda true dönebilir. Varsayılan değer false'tur.

**Returns:**
boolean
### getSaveFormat() {#getSaveFormat--}
```
public int getSaveFormat()
```


Bu kaydetme seçenekleri nesnesi kullanıldığında işlenen diyagram sayfalarının kaydedileceği formatı belirtir. Yalnızca Aspose.Diagram.SaveFileFormat olabilir.

**Returns:**
int
### getWarningCallback() {#getWarningCallback--}
```
public IWarningCallback getWarningCallback()
```


uyarı geri çağrısı.

**Returns:**
[IWarningCallback](../../com.aspose.diagram/iwarningcallback)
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




### setDefaultFont(String value) {#setDefaultFont-java.lang.String-}
```
public void setDefaultFont(String value)
```


Bu özelliğin açıklaması için lütfen [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setExportHiddenPage(boolean value) {#setExportHiddenPage-boolean-}
```
public void setExportHiddenPage(boolean value)
```


Bu özelliğin açıklaması için lütfen [getExportHiddenPage()](../../com.aspose.diagram/xpssaveoptions\#getExportHiddenPage--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setPageCount(int value) {#setPageCount-int-}
```
public void setPageCount(int value)
```


Bu özelliğin açıklaması için lütfen [getPageCount()](../../com.aspose.diagram/xpssaveoptions\#getPageCount--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPageIndex(int value) {#setPageIndex-int-}
```
public void setPageIndex(int value)
```


Bu özelliğin açıklaması için lütfen [getPageIndex()](../../com.aspose.diagram/xpssaveoptions\#getPageIndex--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setSaveForegroundPagesOnly(boolean value) {#setSaveForegroundPagesOnly-boolean-}
```
public void setSaveForegroundPagesOnly(boolean value)
```


Bu özelliğin açıklaması için lütfen [getSaveForegroundPagesOnly()](../../com.aspose.diagram/xpssaveoptions\#getSaveForegroundPagesOnly--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSaveFormat(int value) {#setSaveFormat-int-}
```
public void setSaveFormat(int value)
```


Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/xpssaveoptions\#getSaveFormat--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setWarningCallback(IWarningCallback value) {#setWarningCallback-com.aspose.diagram.IWarningCallback-}
```
public void setWarningCallback(IWarningCallback value)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IWarningCallback](../../com.aspose.diagram/iwarningcallback) |  |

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

