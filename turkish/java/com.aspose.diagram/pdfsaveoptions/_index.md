---
title: "PdfSaveOptions"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Diyagram sayfalarını PDF'ye render ederken ek seçenekleri belirtmeye olanak tanır."
type: docs
weight: 301
url: /tr/java/com.aspose.diagram/pdfsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.SaveOptions](../../com.aspose.diagram/saveoptions), [com.aspose.diagram.RenderingSaveOptions](../../com.aspose.diagram/renderingsaveoptions)
```
public class PdfSaveOptions extends RenderingSaveOptions
```

Diyagram sayfalarını PDF'ye render ederken ek seçenekleri belirtmeye olanak tanır.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [PdfSaveOptions()](#PdfSaveOptions--) | Bu sınıfın yeni bir örneğini başlatır; bu örnek bir belgeyi Aspose.Diagram.SaveFileFormat formatında kaydetmek için kullanılabilir. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [createSaveOptions(int saveFormat)](#createSaveOptions-int-) | Belirtilen kaydetme formatına uygun bir sınıfın kaydetme seçenekleri nesnesini oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBookmark()](#getBookmark--) | [PdfBookmarkEntry](../../com.aspose.diagram/pdfbookmarkentry) nesnesi. |
| [getClass()](#getClass--) |  |
| [getCompliance()](#getCompliance--) | Oluşturulan PDF belgesi için istenen uyumluluk seviyesi. |
| [getDefaultFont()](#getDefaultFont--) | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, pdf, görüntü veya XPS'de blok olarak görünebilir. |
| [getEmfRenderSetting()](#getEmfRenderSetting--) | Emf metafilesi oluşturma ayarı. |
| [getEncryptionDetails()](#getEncryptionDetails--) | şifreleme ayrıntıları. |
| [getEnlargePage()](#getEnlargePage--) | Sayfanın büyütülüp büyütülmeyeceğini belirtir. |
| [getExportGuideShapes()](#getExportGuideShapes--) | Kılavuz şekillerinin dışa aktarılıp aktarılmayacağını tanımlar. |
| [getExportHiddenPage()](#getExportHiddenPage--) | Gizli sayfanın dışa aktarılıp aktarılmayacağını tanımlar. |
| [getHorizontalResolution()](#getHorizontalResolution--) | Oluşturulan görüntüler için yatay çözünürlük, inç başına nokta (dpi) cinsinden. |
| [getJpegQuality()](#getJpegQuality--) | Görüntüler için JPEG sıkıştırma kalitesini belirtir (JPEG sıkıştırması kullanılıyorsa). |
| [getPageCount()](#getPageCount--) | PDF'de işlenecek sayfa sayısı. |
| [getPageIndex()](#getPageIndex--) | Oluşturulacak ilk sayfanın 0 tabanlı indeksi. |
| [getPageSavingCallback()](#getPageSavingCallback--) | Sayfa kaydetme sürecinin ilerlemesini kontrol eder/gösterir. |
| [getPageSize()](#getPageSize--) | Oluşturulan görüntüler için sayfa boyutu. |
| [getSaveForegroundPagesOnly()](#getSaveForegroundPagesOnly--) | Tüm sayfaların görüntü olarak mı yoksa yalnızca ön planın mı kaydedileceğini belirtir. |
| [getSaveFormat()](#getSaveFormat--) | Bu kaydetme seçenekleri nesnesi kullanılırsa, oluşturulan diyagram sayfalarının hangi formatta kaydedileceğini belirtir. |
| [getShapes()](#getShapes--) | oluşturulacak şekiller. |
| [getSplitMultiPages()](#getSplitMultiPages--) | Sayfa ayarına göre diyagramın çok sayfaya bölünüp bölünmeyeceğini tanımlar. |
| [getTextCompression()](#getTextCompression--) | Görseller dışındaki tüm içerik akışları için kullanılacak sıkıştırma türünü belirtir. |
| [getVerticalResolution()](#getVerticalResolution--) | Oluşturulan görüntüler için düşey çözünürlük, inç başına nokta (dpi) cinsinden. |
| [getWarningCallback()](#getWarningCallback--) | uyarı geri çağrısı. |
| [hashCode()](#hashCode--) |  |
| [isExportComments()](#isExportComments--) | Yorumların dışa aktarılıp aktarılmayacağını tanımlar. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBookmark(PdfBookmarkEntry value)](#setBookmark-com.aspose.diagram.PdfBookmarkEntry-) | Bu özelliğin açıklaması için lütfen [getBookmark()](../../com.aspose.diagram/pdfsaveoptions\#getBookmark--) |
| [setCompliance(int value)](#setCompliance-int-) | Bu özelliğin açıklaması için lütfen [getCompliance()](../../com.aspose.diagram/pdfsaveoptions\#getCompliance--) |
| [setDefaultFont(String value)](#setDefaultFont-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--) adresine bakın. |
| [setEmfRenderSetting(int value)](#setEmfRenderSetting-int-) | Bu özelliğin açıklaması için lütfen [getEmfRenderSetting()](../../com.aspose.diagram/renderingsaveoptions\#getEmfRenderSetting--) adresine bakın. |
| [setEncryptionDetails(PdfEncryptionDetails value)](#setEncryptionDetails-com.aspose.diagram.PdfEncryptionDetails-) | Bu özelliğin açıklaması için lütfen [getEncryptionDetails()](../../com.aspose.diagram/pdfsaveoptions\#getEncryptionDetails--) |
| [setEnlargePage(boolean value)](#setEnlargePage-boolean-) | Bu özelliğin açıklaması için lütfen [getEnlargePage()](../../com.aspose.diagram/renderingsaveoptions\#getEnlargePage--) adresine bakın. |
| [setExportComments(boolean value)](#setExportComments-boolean-) | Bu özelliğin açıklaması için lütfen [isExportComments()](../../com.aspose.diagram/renderingsaveoptions\#isExportComments--) adresine bakın. |
| [setExportGuideShapes(boolean value)](#setExportGuideShapes-boolean-) | Bu özelliğin açıklaması için lütfen [getExportGuideShapes()](../../com.aspose.diagram/renderingsaveoptions\#getExportGuideShapes--) adresine bakın. |
| [setExportHiddenPage(boolean value)](#setExportHiddenPage-boolean-) | Bu özelliğin açıklaması için lütfen [getExportHiddenPage()](../../com.aspose.diagram/pdfsaveoptions\#getExportHiddenPage--) |
| [setHorizontalResolution(int value)](#setHorizontalResolution-int-) | Bu özelliğin açıklaması için lütfen [getHorizontalResolution()](../../com.aspose.diagram/pdfsaveoptions\#getHorizontalResolution--) |
| [setJpegQuality(int value)](#setJpegQuality-int-) | Bu özelliğin açıklaması için lütfen [getJpegQuality()](../../com.aspose.diagram/pdfsaveoptions\#getJpegQuality--) |
| [setPageCount(int value)](#setPageCount-int-) | Bu özelliğin açıklaması için lütfen [getPageCount()](../../com.aspose.diagram/pdfsaveoptions\#getPageCount--) |
| [setPageIndex(int value)](#setPageIndex-int-) | Bu özelliğin açıklaması için lütfen [getPageIndex()](../../com.aspose.diagram/pdfsaveoptions\#getPageIndex--) |
| [setPageSavingCallback(IPageSavingCallback value)](#setPageSavingCallback-com.aspose.diagram.IPageSavingCallback-) | Bu özelliğin açıklaması için lütfen [getPageSavingCallback()](../../com.aspose.diagram/pdfsaveoptions\#getPageSavingCallback--) |
| [setPageSize(PageSize value)](#setPageSize-com.aspose.diagram.PageSize-) | Bu özelliğin açıklaması için lütfen [getPageSize()](../../com.aspose.diagram/renderingsaveoptions\#getPageSize--) adresine bakın. |
| [setSaveForegroundPagesOnly(boolean value)](#setSaveForegroundPagesOnly-boolean-) | Bu özelliğin açıklaması için lütfen [getSaveForegroundPagesOnly()](../../com.aspose.diagram/pdfsaveoptions\#getSaveForegroundPagesOnly--) |
| [setSaveFormat(int value)](#setSaveFormat-int-) | Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/pdfsaveoptions\#getSaveFormat--) |
| [setShapes(ShapeCollection value)](#setShapes-com.aspose.diagram.ShapeCollection-) | Bu özelliğin açıklaması için lütfen [getShapes()](../../com.aspose.diagram/renderingsaveoptions\#getShapes--) adresine bakın. |
| [setSplitMultiPages(boolean value)](#setSplitMultiPages-boolean-) | Bu özelliğin açıklaması için lütfen [getSplitMultiPages()](../../com.aspose.diagram/pdfsaveoptions\#getSplitMultiPages--) |
| [setTextCompression(int value)](#setTextCompression-int-) | Bu özelliğin açıklaması için lütfen [getTextCompression()](../../com.aspose.diagram/pdfsaveoptions\#getTextCompression--) |
| [setVerticalResolution(int value)](#setVerticalResolution-int-) | Bu özelliğin açıklaması için lütfen [getVerticalResolution()](../../com.aspose.diagram/pdfsaveoptions\#getVerticalResolution--) |
| [setWarningCallback(IWarningCallback value)](#setWarningCallback-com.aspose.diagram.IWarningCallback-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PdfSaveOptions() {#PdfSaveOptions--}
```
public PdfSaveOptions()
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
### getBookmark() {#getBookmark--}
```
public PdfBookmarkEntry getBookmark()
```


[PdfBookmarkEntry](../../com.aspose.diagram/pdfbookmarkentry) nesnesi.

**Returns:**
[PdfBookmarkEntry](../../com.aspose.diagram/pdfbookmarkentry)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCompliance() {#getCompliance--}
```
public int getCompliance()
```


Oluşturulan PDF belgesi için istenen uyumluluk seviyesi. Varsayılan değer PdfCompliance.PDF\_15'tir.

**Returns:**
int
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
### getEncryptionDetails() {#getEncryptionDetails--}
```
public PdfEncryptionDetails getEncryptionDetails()
```


Şifreleme ayrıntıları. Ayarlanmazsa, şifreleme yapılmaz.

**Returns:**
[PdfEncryptionDetails](../../com.aspose.diagram/pdfencryptiondetails)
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
### getExportHiddenPage() {#getExportHiddenPage--}
```
public boolean getExportHiddenPage()
```


Gizli sayfanın dışa aktarılması gerekip gerekmediğini tanımlar. Varsayılan değer true'dur.

**Returns:**
boolean
### getHorizontalResolution() {#getHorizontalResolution--}
```
public int getHorizontalResolution()
```


Oluşturulan görüntüler için yatay çözünürlük, inç başına nokta (dpi) cinsinden. Emf formatındaki görüntüler hariç, görüntü oluşturma yöntemine uygulanır. Varsayılan değer 96'dır.

**Returns:**
int
### getJpegQuality() {#getJpegQuality--}
```
public int getJpegQuality()
```


Görseller için JPEG sıkıştırma kalitesini belirtir (JPEG sıkıştırması kullanılıyorsa). Varsayılan değer 95'tir.

**Returns:**
int
### getPageCount() {#getPageCount--}
```
public int getPageCount()
```


PDF'de işlenecek sayfa sayısı. Varsayılan değer MaxValue'dir; bu, diyagramın tüm sayfalarının işleneceği anlamına gelir.

**Returns:**
int
### getPageIndex() {#getPageIndex--}
```
public int getPageIndex()
```


İşlenecek ilk sayfanın 0 tabanlı indeksi. Varsayılan değer 0'dır.

**Returns:**
int
### getPageSavingCallback() {#getPageSavingCallback--}
```
public IPageSavingCallback getPageSavingCallback()
```


Sayfa kaydetme sürecinin ilerlemesini kontrol eder/gösterir.

**Returns:**
[IPageSavingCallback](../../com.aspose.diagram/ipagesavingcallback)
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
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


İşlenecek şekiller. Varsayılan sayı 0'dır.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSplitMultiPages() {#getSplitMultiPages--}
```
public boolean getSplitMultiPages()
```


Sayfa ayarına göre diyagramın çok sayfaya bölünüp bölünmeyeceğini tanımlar. Varsayılan değer false'tur.

**Returns:**
boolean
### getTextCompression() {#getTextCompression--}
```
public int getTextCompression()
```


Görseller dışındaki tüm içerik akışları için kullanılacak sıkıştırma türünü belirtir. Varsayılan değer PdfTextCompression.FLATE'tir.

**Returns:**
int
### getVerticalResolution() {#getVerticalResolution--}
```
public int getVerticalResolution()
```


oluşturulan görüntüler için dikey çözünürlük, inç başına nokta (dpi) cinsinden. Emf formatı dışındaki görüntü oluşturma yöntemine uygulanır. Varsayılan değer 96'dır.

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


Bu özelliğin açıklaması için lütfen [getBookmark()](../../com.aspose.diagram/pdfsaveoptions\#getBookmark--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [PdfBookmarkEntry](../../com.aspose.diagram/pdfbookmarkentry) |  |

### setCompliance(int value) {#setCompliance-int-}
```
public void setCompliance(int value)
```


Bu özelliğin açıklaması için lütfen [getCompliance()](../../com.aspose.diagram/pdfsaveoptions\#getCompliance--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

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

### setEncryptionDetails(PdfEncryptionDetails value) {#setEncryptionDetails-com.aspose.diagram.PdfEncryptionDetails-}
```
public void setEncryptionDetails(PdfEncryptionDetails value)
```


Bu özelliğin açıklaması için lütfen [getEncryptionDetails()](../../com.aspose.diagram/pdfsaveoptions\#getEncryptionDetails--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [PdfEncryptionDetails](../../com.aspose.diagram/pdfencryptiondetails) |  |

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

### setExportHiddenPage(boolean value) {#setExportHiddenPage-boolean-}
```
public void setExportHiddenPage(boolean value)
```


Bu özelliğin açıklaması için lütfen [getExportHiddenPage()](../../com.aspose.diagram/pdfsaveoptions\#getExportHiddenPage--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setHorizontalResolution(int value) {#setHorizontalResolution-int-}
```
public void setHorizontalResolution(int value)
```


Bu özelliğin açıklaması için lütfen [getHorizontalResolution()](../../com.aspose.diagram/pdfsaveoptions\#getHorizontalResolution--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setJpegQuality(int value) {#setJpegQuality-int-}
```
public void setJpegQuality(int value)
```


Bu özelliğin açıklaması için lütfen [getJpegQuality()](../../com.aspose.diagram/pdfsaveoptions\#getJpegQuality--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPageCount(int value) {#setPageCount-int-}
```
public void setPageCount(int value)
```


Bu özelliğin açıklaması için lütfen [getPageCount()](../../com.aspose.diagram/pdfsaveoptions\#getPageCount--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPageIndex(int value) {#setPageIndex-int-}
```
public void setPageIndex(int value)
```


Bu özelliğin açıklaması için lütfen [getPageIndex()](../../com.aspose.diagram/pdfsaveoptions\#getPageIndex--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPageSavingCallback(IPageSavingCallback value) {#setPageSavingCallback-com.aspose.diagram.IPageSavingCallback-}
```
public void setPageSavingCallback(IPageSavingCallback value)
```


Bu özelliğin açıklaması için lütfen [getPageSavingCallback()](../../com.aspose.diagram/pdfsaveoptions\#getPageSavingCallback--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IPageSavingCallback](../../com.aspose.diagram/ipagesavingcallback) |  |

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


Bu özelliğin açıklaması için lütfen [getSaveForegroundPagesOnly()](../../com.aspose.diagram/pdfsaveoptions\#getSaveForegroundPagesOnly--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSaveFormat(int value) {#setSaveFormat-int-}
```
public void setSaveFormat(int value)
```


Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/pdfsaveoptions\#getSaveFormat--)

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

### setSplitMultiPages(boolean value) {#setSplitMultiPages-boolean-}
```
public void setSplitMultiPages(boolean value)
```


Bu özelliğin açıklaması için lütfen [getSplitMultiPages()](../../com.aspose.diagram/pdfsaveoptions\#getSplitMultiPages--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setTextCompression(int value) {#setTextCompression-int-}
```
public void setTextCompression(int value)
```


Bu özelliğin açıklaması için lütfen [getTextCompression()](../../com.aspose.diagram/pdfsaveoptions\#getTextCompression--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setVerticalResolution(int value) {#setVerticalResolution-int-}
```
public void setVerticalResolution(int value)
```


Bu özelliğin açıklaması için lütfen [getVerticalResolution()](../../com.aspose.diagram/pdfsaveoptions\#getVerticalResolution--)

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

