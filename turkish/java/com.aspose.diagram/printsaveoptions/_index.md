---
title: "PrintSaveOptions"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Diyagram yazdırılırken ek seçenekler belirtmeye izin verir."
type: docs
weight: 328
url: /tr/java/com.aspose.diagram/printsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.SaveOptions](../../com.aspose.diagram/saveoptions), [com.aspose.diagram.RenderingSaveOptions](../../com.aspose.diagram/renderingsaveoptions)
```
public class PrintSaveOptions extends RenderingSaveOptions
```

Diyagram yazdırılırken ek seçenekler belirtmeye izin verir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [PrintSaveOptions()](#PrintSaveOptions--) | Bu sınıfın yeni bir örneğini başlatır. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [createSaveOptions(int saveFormat)](#createSaveOptions-int-) | Belirtilen kaydetme formatına uygun bir sınıfın kaydetme seçenekleri nesnesini oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBookmark()](#getBookmark--) |  |
| [getClass()](#getClass--) |  |
| [getDefaultFont()](#getDefaultFont--) | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, pdf, görüntü veya XPS'de blok olarak görünebilir. |
| [getEmfRenderSetting()](#getEmfRenderSetting--) | Emf metafilesi oluşturma ayarı. |
| [getEnlargePage()](#getEnlargePage--) | Sayfanın büyütülüp büyütülmeyeceğini belirtir. |
| [getExportGuideShapes()](#getExportGuideShapes--) | Kılavuz şekillerinin dışa aktarılıp aktarılmayacağını tanımlar. |
| [getPageCount()](#getPageCount--) | Çok sayfalı bir dosyaya kaydederken işlenecek sayfa sayısı. |
| [getPageSize()](#getPageSize--) | Oluşturulan görüntüler için sayfa boyutu. |
| [getSaveForegroundPagesOnly()](#getSaveForegroundPagesOnly--) | Tüm sayfaların mı yoksa yalnızca ön planın mı yazdırılacağını belirtir. |
| [getSaveFormat()](#getSaveFormat--) | Bu kaydetme seçenekleri nesnesi kullanıldığında belgenin kaydedileceği formatı belirtir. |
| [getShapes()](#getShapes--) | oluşturulacak şekiller. |
| [getWarningCallback()](#getWarningCallback--) | uyarı geri çağrısı. |
| [hashCode()](#hashCode--) |  |
| [isExportComments()](#isExportComments--) | Yorumların dışa aktarılıp aktarılmayacağını tanımlar. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBookmark(PdfBookmarkEntry value)](#setBookmark-com.aspose.diagram.PdfBookmarkEntry-) | Bu özelliğin açıklaması için lütfen [getBookmark()](../../com.aspose.diagram/renderingsaveoptions\#getBookmark--) adresine bakın. |
| [setDefaultFont(String value)](#setDefaultFont-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--) adresine bakın. |
| [setEmfRenderSetting(int value)](#setEmfRenderSetting-int-) | Bu özelliğin açıklaması için lütfen [getEmfRenderSetting()](../../com.aspose.diagram/renderingsaveoptions\#getEmfRenderSetting--) adresine bakın. |
| [setEnlargePage(boolean value)](#setEnlargePage-boolean-) | Bu özelliğin açıklaması için lütfen [getEnlargePage()](../../com.aspose.diagram/renderingsaveoptions\#getEnlargePage--) adresine bakın. |
| [setExportComments(boolean value)](#setExportComments-boolean-) | Bu özelliğin açıklaması için lütfen [isExportComments()](../../com.aspose.diagram/renderingsaveoptions\#isExportComments--) adresine bakın. |
| [setExportGuideShapes(boolean value)](#setExportGuideShapes-boolean-) | Bu özelliğin açıklaması için lütfen [getExportGuideShapes()](../../com.aspose.diagram/renderingsaveoptions\#getExportGuideShapes--) adresine bakın. |
| [setPageCount(int value)](#setPageCount-int-) | Bu özelliğin açıklaması için lütfen [getPageCount()](../../com.aspose.diagram/printsaveoptions\#getPageCount--) adresine bakın |
| [setPageSize(PageSize value)](#setPageSize-com.aspose.diagram.PageSize-) | Bu özelliğin açıklaması için lütfen [getPageSize()](../../com.aspose.diagram/renderingsaveoptions\#getPageSize--) adresine bakın. |
| [setSaveForegroundPagesOnly(boolean value)](#setSaveForegroundPagesOnly-boolean-) | Bu özelliğin açıklaması için lütfen [getSaveForegroundPagesOnly()](../../com.aspose.diagram/printsaveoptions\#getSaveForegroundPagesOnly--) |
| [setSaveFormat(int value)](#setSaveFormat-int-) | Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/saveoptions\#getSaveFormat--) adresine bakın. |
| [setShapes(ShapeCollection value)](#setShapes-com.aspose.diagram.ShapeCollection-) | Bu özelliğin açıklaması için lütfen [getShapes()](../../com.aspose.diagram/renderingsaveoptions\#getShapes--) adresine bakın. |
| [setWarningCallback(IWarningCallback value)](#setWarningCallback-com.aspose.diagram.IWarningCallback-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PrintSaveOptions() {#PrintSaveOptions--}
```
public PrintSaveOptions()
```


Bu sınıfın yeni bir örneğini başlatır.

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
### getBookmark() {#getBookmark--}
```
public PdfBookmarkEntry getBookmark()
```




**Returns:**
[PdfBookmarkEntry](../../com.aspose.diagram/pdfbookmarkentry)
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
### getEmfRenderSetting() {#getEmfRenderSetting--}
```
public int getEmfRenderSetting()
```


Emf metafilesinin işlenmesi için ayar. EMF metafilesi "EMF+ Dual" olarak tanımlandığında hem EMF+ kayıtları hem de EMF kayıtları içerebilir. Görüntüyü işlemek için her iki kayıt türü de, yalnızca EMF+ kayıtları veya yalnızca EMF kayıtları kullanılabilir. EmfPlusPrefer ayarlandığında EMF+ kayıtları ayrıştırılır, aksi takdirde yalnızca EMF kayıtları ayrıştırılır. Varsayılan değer EmfOnly"/>.

**Returns:**
int
### getEnlargePage() {#getEnlargePage--}
```
public boolean getEnlargePage()
```


Sayfanın büyütülüp büyütülmeyeceğini belirtir. Doğru ise - sayfa büyütülür. Yanlış ise - sayfa büyütülmez. Varsayılan değer doğrudur.

**Returns:**
boolean
### getExportGuideShapes() {#getExportGuideShapes--}
```
public boolean getExportGuideShapes()
```


Kılavuz şekillerinin dışa aktarılıp aktarılmayacağını tanımlar. Varsayılan değer doğrudur.

**Returns:**
boolean
### getPageCount() {#getPageCount--}
```
public int getPageCount()
```


Çok sayfalı bir dosyaya kaydederken işlenecek sayfa sayısı. Varsayılan değer MaxValue'dir ve bu, diyagramın tüm sayfalarının yazdırılacağı anlamına gelir.

**Returns:**
int
### getPageSize() {#getPageSize--}
```
public PageSize getPageSize()
```


Oluşturulan görüntüler için sayfa boyutu. [PageSize](../../com.aspose.diagram/pagesize) veya null olabilir. Varsayılan değer null'dır. PageSize null ise, oluşturulan görüntünün sayfa boyutu kaynak diyagramdan alınır.

**Returns:**
[PageSize](../../com.aspose.diagram/pagesize)
### getSaveForegroundPagesOnly() {#getSaveForegroundPagesOnly--}
```
public boolean getSaveForegroundPagesOnly()
```


Tüm sayfaların mı yoksa yalnızca ön sayfaların mı yazdırılacağını belirtir. true ise yalnızca ön sayfalar (varsa arka planla birlikte) yazdırılır. false ise ön sayfalar (varsa arka planla birlikte) yazdırıldıktan sonra boş arka plan sayfaları eklenir. Yalnızca PageCount > 1 olduğunda true döndürülebilir. Varsayılan değer false'tur.

**Returns:**
boolean
### getSaveFormat() {#getSaveFormat--}
```
public int getSaveFormat()
```


Bu kaydetme seçenekleri nesnesi kullanıldığında belgenin kaydedileceği formatı belirtir.

**Returns:**
int
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


İşlenecek şekiller. Varsayılan sayı 0'dır.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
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
### isExportComments() {#isExportComments--}
```
public boolean isExportComments()
```


Yorumların dışa aktarılması gerekip gerekmediğini tanımlar. Varsayılan değer false'tur.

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




### setBookmark(PdfBookmarkEntry value) {#setBookmark-com.aspose.diagram.PdfBookmarkEntry-}
```
public void setBookmark(PdfBookmarkEntry value)
```


Bu özelliğin açıklaması için lütfen [getBookmark()](../../com.aspose.diagram/renderingsaveoptions\#getBookmark--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [PdfBookmarkEntry](../../com.aspose.diagram/pdfbookmarkentry) |  |

### setDefaultFont(String value) {#setDefaultFont-java.lang.String-}
```
public void setDefaultFont(String value)
```


Bu özelliğin açıklaması için lütfen [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setEmfRenderSetting(int value) {#setEmfRenderSetting-int-}
```
public void setEmfRenderSetting(int value)
```


Bu özelliğin açıklaması için lütfen [getEmfRenderSetting()](../../com.aspose.diagram/renderingsaveoptions\#getEmfRenderSetting--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setEnlargePage(boolean value) {#setEnlargePage-boolean-}
```
public void setEnlargePage(boolean value)
```


Bu özelliğin açıklaması için lütfen [getEnlargePage()](../../com.aspose.diagram/renderingsaveoptions\#getEnlargePage--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setExportComments(boolean value) {#setExportComments-boolean-}
```
public void setExportComments(boolean value)
```


Bu özelliğin açıklaması için lütfen [isExportComments()](../../com.aspose.diagram/renderingsaveoptions\#isExportComments--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setExportGuideShapes(boolean value) {#setExportGuideShapes-boolean-}
```
public void setExportGuideShapes(boolean value)
```


Bu özelliğin açıklaması için lütfen [getExportGuideShapes()](../../com.aspose.diagram/renderingsaveoptions\#getExportGuideShapes--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setPageCount(int value) {#setPageCount-int-}
```
public void setPageCount(int value)
```


Bu özelliğin açıklaması için lütfen [getPageCount()](../../com.aspose.diagram/printsaveoptions\#getPageCount--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPageSize(PageSize value) {#setPageSize-com.aspose.diagram.PageSize-}
```
public void setPageSize(PageSize value)
```


Bu özelliğin açıklaması için lütfen [getPageSize()](../../com.aspose.diagram/renderingsaveoptions\#getPageSize--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [PageSize](../../com.aspose.diagram/pagesize) |  |

### setSaveForegroundPagesOnly(boolean value) {#setSaveForegroundPagesOnly-boolean-}
```
public void setSaveForegroundPagesOnly(boolean value)
```


Bu özelliğin açıklaması için lütfen [getSaveForegroundPagesOnly()](../../com.aspose.diagram/printsaveoptions\#getSaveForegroundPagesOnly--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSaveFormat(int value) {#setSaveFormat-int-}
```
public void setSaveFormat(int value)
```


Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/saveoptions\#getSaveFormat--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setShapes(ShapeCollection value) {#setShapes-com.aspose.diagram.ShapeCollection-}
```
public void setShapes(ShapeCollection value)
```


Bu özelliğin açıklaması için lütfen [getShapes()](../../com.aspose.diagram/renderingsaveoptions\#getShapes--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ShapeCollection](../../com.aspose.diagram/shapecollection) |  |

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

