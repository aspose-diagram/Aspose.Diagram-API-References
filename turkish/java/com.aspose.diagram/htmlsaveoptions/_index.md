---
title: "HTMLSaveOptions"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Diyagram sayfalarını HTML'e render ederken ek seçenekler belirtmeye izin verir."
type: docs
weight: 197
url: /tr/java/com.aspose.diagram/htmlsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.SaveOptions](../../com.aspose.diagram/saveoptions), [com.aspose.diagram.RenderingSaveOptions](../../com.aspose.diagram/renderingsaveoptions)
```
public class HTMLSaveOptions extends RenderingSaveOptions
```

Diyagram sayfalarını HTML'e render ederken ek seçenekler belirtmeye izin verir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [HTMLSaveOptions()](#HTMLSaveOptions--) | Bu sınıfın yeni bir örneğini başlatır; bu örnek bir belgeyi Aspose.Diagram.SaveFileFormat formatında kaydetmek için kullanılabilir. |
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
| [getExportHiddenPage()](#getExportHiddenPage--) | Gizli sayfanın dışa aktarılıp aktarılmayacağını tanımlar. |
| [getPageCount()](#getPageCount--) | HTML'de oluşturulacak sayfa sayısı. |
| [getPageIndex()](#getPageIndex--) | Oluşturulacak ilk sayfanın 0 tabanlı indeksi. |
| [getPageSize()](#getPageSize--) | Oluşturulan görüntüler için sayfa boyutu. |
| [getResolution()](#getResolution--) | Oluşturulan html'nin çözünürlüğü, inç başına nokta (dpi) cinsinden. |
| [getSaveAsSingleFile()](#getSaveAsSingleFile--) | HTML'nin tek dosya olarak kaydedilip kaydedilmeyeceğini gösterir. |
| [getSaveForegroundPagesOnly()](#getSaveForegroundPagesOnly--) | Tüm sayfaların görüntü olarak mı yoksa yalnızca ön planın mı kaydedileceğini belirtir. |
| [getSaveFormat()](#getSaveFormat--) | Bu kaydetme seçenekleri nesnesi kullanılırsa, oluşturulan diyagram sayfalarının hangi formatta kaydedileceğini belirtir. |
| [getSaveTitle()](#getSaveTitle--) | Başlığın dışa aktarılıp aktarılmayacağını tanımlar. |
| [getSaveToolBar()](#getSaveToolBar--) | Araç çubuğunun kaydedilip kaydedilmeyeceğini belirtir. Varsayılan değer doğrudur. |
| [getShapes()](#getShapes--) | oluşturulacak şekiller. |
| [getStreamProvider()](#getStreamProvider--) | nesneleri dışa aktarmak için IStreamProvider. |
| [getTitle()](#getTitle--) | HTML'de oluşturulacak diyagramın başlığı. |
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
| [setExportHiddenPage(boolean value)](#setExportHiddenPage-boolean-) | Bu özelliğin açıklaması için lütfen [getExportHiddenPage()](../../com.aspose.diagram/htmlsaveoptions\#getExportHiddenPage--) adresine bakın. |
| [setPageCount(int value)](#setPageCount-int-) | Bu özelliğin açıklaması için lütfen [getPageCount()](../../com.aspose.diagram/htmlsaveoptions\#getPageCount--) adresine bakın. |
| [setPageIndex(int value)](#setPageIndex-int-) | Bu özelliğin açıklaması için lütfen [getPageIndex()](../../com.aspose.diagram/htmlsaveoptions\#getPageIndex--) adresine bakın. |
| [setPageSize(PageSize value)](#setPageSize-com.aspose.diagram.PageSize-) | Bu özelliğin açıklaması için lütfen [getPageSize()](../../com.aspose.diagram/renderingsaveoptions\#getPageSize--) adresine bakın. |
| [setResolution(int value)](#setResolution-int-) | Bu özelliğin açıklaması için lütfen [getResolution()](../../com.aspose.diagram/htmlsaveoptions\#getResolution--) adresine bakın. |
| [setSaveAsSingleFile(boolean value)](#setSaveAsSingleFile-boolean-) | Bu özelliğin açıklaması için lütfen [getSaveAsSingleFile()](../../com.aspose.diagram/htmlsaveoptions\#getSaveAsSingleFile--) adresine bakın. |
| [setSaveForegroundPagesOnly(boolean value)](#setSaveForegroundPagesOnly-boolean-) | Bu özelliğin açıklaması için lütfen [getSaveForegroundPagesOnly()](../../com.aspose.diagram/htmlsaveoptions\#getSaveForegroundPagesOnly--) adresine bakın. |
| [setSaveFormat(int value)](#setSaveFormat-int-) | Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/htmlsaveoptions\#getSaveFormat--) adresine bakın. |
| [setSaveTitle(boolean value)](#setSaveTitle-boolean-) | Bu özelliğin açıklaması için lütfen [getSaveTitle()](../../com.aspose.diagram/htmlsaveoptions\#getSaveTitle--) adresine bakın. |
| [setSaveToolBar(boolean value)](#setSaveToolBar-boolean-) | Bu özelliğin açıklaması için lütfen [getSaveToolBar()](../../com.aspose.diagram/htmlsaveoptions\#getSaveToolBar--) adresine bakın. |
| [setShapes(ShapeCollection value)](#setShapes-com.aspose.diagram.ShapeCollection-) | Bu özelliğin açıklaması için lütfen [getShapes()](../../com.aspose.diagram/renderingsaveoptions\#getShapes--) adresine bakın. |
| [setStreamProvider(IStreamProvider value)](#setStreamProvider-com.aspose.diagram.IStreamProvider-) | Bu özelliğin açıklaması için lütfen [getStreamProvider()](../../com.aspose.diagram/htmlsaveoptions\#getStreamProvider--) adresine bakın. |
| [setTitle(String value)](#setTitle-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getTitle()](../../com.aspose.diagram/htmlsaveoptions\#getTitle--) adresine bakın. |
| [setWarningCallback(IWarningCallback value)](#setWarningCallback-com.aspose.diagram.IWarningCallback-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### HTMLSaveOptions() {#HTMLSaveOptions--}
```
public HTMLSaveOptions()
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


HTML'de işlenecek sayfa sayısı. Varsayılan değer MaxValue'dir ve bu, diyagramın tüm sayfalarının işleneceği anlamına gelir.

**Returns:**
int
### getPageIndex() {#getPageIndex--}
```
public int getPageIndex()
```


İşlenecek ilk sayfanın 0 tabanlı indeksi. Varsayılan değer 0'dır.

**Returns:**
int
### getPageSize() {#getPageSize--}
```
public PageSize getPageSize()
```


Oluşturulan görüntüler için sayfa boyutu. [PageSize](../../com.aspose.diagram/pagesize) veya null olabilir. Varsayılan değer null'dır. PageSize null ise, oluşturulan görüntünün sayfa boyutu kaynak diyagramdan alınır.

**Returns:**
[PageSize](../../com.aspose.diagram/pagesize)
### getResolution() {#getResolution--}
```
public int getResolution()
```


Oluşturulan HTML için çözünürlük, inç başına nokta (dpi) cinsinden. Bu özellik yalnızca HTML'ye kaydederken etkilidir. Varsayılan değer 96'dır.

**Returns:**
int
### getSaveAsSingleFile() {#getSaveAsSingleFile--}
```
public boolean getSaveAsSingleFile()
```


HTML'nin tek dosya olarak kaydedilip kaydedilmeyeceğini gösterir. Varsayılan değer false'tur. Birden fazla sayfa varsa, bu sayfalar ve diğer kaynaklar ayrı dosyalara kaydedilmelidir. Bazı senaryolarda, kullanıcı taşıma kolaylığı için yalnızca bir sonuç dosyası almak isteyebilir. Bu durumda, kullanıcı bu özelliği true olarak ayarlayabilir.

**Returns:**
boolean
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
### getSaveTitle() {#getSaveTitle--}
```
public boolean getSaveTitle()
```


Başlığın dışa aktarılması gerekip gerekmediğini tanımlar. Varsayılan değer true'dur.

**Returns:**
boolean
### getSaveToolBar() {#getSaveToolBar--}
```
public boolean getSaveToolBar()
```


Araç çubuğunun kaydedilip kaydedilmeyeceğini belirtir. Varsayılan değer doğrudur.

**Returns:**
boolean
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


İşlenecek şekiller. Varsayılan sayı 0'dır.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getStreamProvider() {#getStreamProvider--}
```
public IStreamProvider getStreamProvider()
```


nesneleri dışa aktarmak için IStreamProvider.

**Returns:**
[IStreamProvider](../../com.aspose.diagram/istreamprovider)
### getTitle() {#getTitle--}
```
public String getTitle()
```


HTML'de işlenecek diyagramın başlığı. Title null ise Diagram.DocumentProperties.Title [DocumentProperties](../../com.aspose.diagram/documentproperties) başlık olarak kullanılacaktır. Diagram.DocumentProperties.Title null veya boş ise, Diagram'ın dosya adı başlık olarak kullanılacaktır.

**Returns:**
java.lang.String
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

### setExportHiddenPage(boolean value) {#setExportHiddenPage-boolean-}
```
public void setExportHiddenPage(boolean value)
```


Bu özelliğin açıklaması için lütfen [getExportHiddenPage()](../../com.aspose.diagram/htmlsaveoptions\#getExportHiddenPage--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setPageCount(int value) {#setPageCount-int-}
```
public void setPageCount(int value)
```


Bu özelliğin açıklaması için lütfen [getPageCount()](../../com.aspose.diagram/htmlsaveoptions\#getPageCount--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPageIndex(int value) {#setPageIndex-int-}
```
public void setPageIndex(int value)
```


Bu özelliğin açıklaması için lütfen [getPageIndex()](../../com.aspose.diagram/htmlsaveoptions\#getPageIndex--) adresine bakın.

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

### setResolution(int value) {#setResolution-int-}
```
public void setResolution(int value)
```


Bu özelliğin açıklaması için lütfen [getResolution()](../../com.aspose.diagram/htmlsaveoptions\#getResolution--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setSaveAsSingleFile(boolean value) {#setSaveAsSingleFile-boolean-}
```
public void setSaveAsSingleFile(boolean value)
```


Bu özelliğin açıklaması için lütfen [getSaveAsSingleFile()](../../com.aspose.diagram/htmlsaveoptions\#getSaveAsSingleFile--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSaveForegroundPagesOnly(boolean value) {#setSaveForegroundPagesOnly-boolean-}
```
public void setSaveForegroundPagesOnly(boolean value)
```


Bu özelliğin açıklaması için lütfen [getSaveForegroundPagesOnly()](../../com.aspose.diagram/htmlsaveoptions\#getSaveForegroundPagesOnly--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSaveFormat(int value) {#setSaveFormat-int-}
```
public void setSaveFormat(int value)
```


Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/htmlsaveoptions\#getSaveFormat--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setSaveTitle(boolean value) {#setSaveTitle-boolean-}
```
public void setSaveTitle(boolean value)
```


Bu özelliğin açıklaması için lütfen [getSaveTitle()](../../com.aspose.diagram/htmlsaveoptions\#getSaveTitle--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSaveToolBar(boolean value) {#setSaveToolBar-boolean-}
```
public void setSaveToolBar(boolean value)
```


Bu özelliğin açıklaması için lütfen [getSaveToolBar()](../../com.aspose.diagram/htmlsaveoptions\#getSaveToolBar--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setShapes(ShapeCollection value) {#setShapes-com.aspose.diagram.ShapeCollection-}
```
public void setShapes(ShapeCollection value)
```


Bu özelliğin açıklaması için lütfen [getShapes()](../../com.aspose.diagram/renderingsaveoptions\#getShapes--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ShapeCollection](../../com.aspose.diagram/shapecollection) |  |

### setStreamProvider(IStreamProvider value) {#setStreamProvider-com.aspose.diagram.IStreamProvider-}
```
public void setStreamProvider(IStreamProvider value)
```


Bu özelliğin açıklaması için lütfen [getStreamProvider()](../../com.aspose.diagram/htmlsaveoptions\#getStreamProvider--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IStreamProvider](../../com.aspose.diagram/istreamprovider) |  |

### setTitle(String value) {#setTitle-java.lang.String-}
```
public void setTitle(String value)
```


Bu özelliğin açıklaması için lütfen [getTitle()](../../com.aspose.diagram/htmlsaveoptions\#getTitle--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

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

