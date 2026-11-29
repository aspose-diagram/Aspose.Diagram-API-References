---
title: "SVGSaveOptions"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Diyagram sayfalarını SVG'ye render ederken ek seçenekler belirtmeye izin verir."
type: docs
weight: 370
url: /tr/java/com.aspose.diagram/svgsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.SaveOptions](../../com.aspose.diagram/saveoptions), [com.aspose.diagram.RenderingSaveOptions](../../com.aspose.diagram/renderingsaveoptions)
```
public class SVGSaveOptions extends RenderingSaveOptions
```

Diyagram sayfalarını SVG'ye render ederken ek seçenekler belirtmeye izin verir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [SVGSaveOptions()](#SVGSaveOptions--) | Bu sınıfın yeni bir örneğini başlatır; bu örnek bir belgeyi Aspose.Diagram.SaveFileFormat formatında kaydetmek için kullanılabilir. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [createSaveOptions(int saveFormat)](#createSaveOptions-int-) | Belirtilen kaydetme formatına uygun bir sınıfın kaydetme seçenekleri nesnesini oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBookmark()](#getBookmark--) |  |
| [getClass()](#getClass--) |  |
| [getCustomImagePath()](#getCustomImagePath--) | Görüntü için oluşturulan SVG dosyasında kaydedilen kullanıcı özel yolu (URL). |
| [getDefaultFont()](#getDefaultFont--) | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, pdf, görüntü veya XPS'de blok olarak görünebilir. |
| [getEmfRenderSetting()](#getEmfRenderSetting--) | Emf metafilesi oluşturma ayarı. |
| [getEnlargePage()](#getEnlargePage--) | Sayfanın büyütülüp büyütülmeyeceğini belirtir. |
| [getExportElementAsRectTag()](#getExportElementAsRectTag--) | Dikdörtgen öğelerinin rect etiketi olarak dışa aktarılması gerekip gerekmediğini tanımlar. |
| [getExportGuideShapes()](#getExportGuideShapes--) | Kılavuz şekillerinin dışa aktarılıp aktarılmayacağını tanımlar. |
| [getExportHiddenPage()](#getExportHiddenPage--) | Gizli sayfanın dışa aktarılıp aktarılmayacağını tanımlar. |
| [getPageIndex()](#getPageIndex--) | Oluşturulacak sayfanın 0 tabanlı indeksi. |
| [getPageSize()](#getPageSize--) | Oluşturulan görüntüler için sayfa boyutu. |
| [getQuality()](#getQuality--) | Sayfaları JPEG formatında kaydederken uygulanacak, oluşturulan görüntülerin kalitesini belirleyen bir değer. |
| [getSVGFitToViewPort()](#getSVGFitToViewPort--) | Bu özellik doğru ise, oluşturulan SVG görüntüleme alanına sığacak şekilde ayarlanır. |
| [getSaveFormat()](#getSaveFormat--) | Bu kaydetme seçenekleri nesnesi kullanıldığında belgenin kaydedileceği formatı belirtir. |
| [getShapes()](#getShapes--) | oluşturulacak şekiller. |
| [getWarningCallback()](#getWarningCallback--) | uyarı geri çağrısı. |
| [hashCode()](#hashCode--) |  |
| [isExportComments()](#isExportComments--) | Yorumların dışa aktarılıp aktarılmayacağını tanımlar. |
| [isExportScaleInMatrix()](#isExportScaleInMatrix--) | Ölçeğin matris içinde dışa aktarılması gerekip gerekmediğini tanımlar. |
| [isSavingCustomLinePattern()](#isSavingCustomLinePattern--) | Özel çizgi deseninin kaydedilip kaydedilmeyeceğini tanımlar. |
| [isSavingImageSeparately()](#isSavingImageSeparately--) | Görüntünün ayrı kaydedilip kaydedilmeyeceğini tanımlar. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBookmark(PdfBookmarkEntry value)](#setBookmark-com.aspose.diagram.PdfBookmarkEntry-) | Bu özelliğin açıklaması için lütfen [getBookmark()](../../com.aspose.diagram/renderingsaveoptions\#getBookmark--) adresine bakın. |
| [setCustomImagePath(String value)](#setCustomImagePath-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getCustomImagePath()](../../com.aspose.diagram/svgsaveoptions\#getCustomImagePath--) |
| [setDefaultFont(String value)](#setDefaultFont-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--) adresine bakın. |
| [setEmfRenderSetting(int value)](#setEmfRenderSetting-int-) | Bu özelliğin açıklaması için lütfen [getEmfRenderSetting()](../../com.aspose.diagram/renderingsaveoptions\#getEmfRenderSetting--) adresine bakın. |
| [setEnlargePage(boolean value)](#setEnlargePage-boolean-) | Bu özelliğin açıklaması için lütfen [getEnlargePage()](../../com.aspose.diagram/renderingsaveoptions\#getEnlargePage--) adresine bakın. |
| [setExportComments(boolean value)](#setExportComments-boolean-) | Bu özelliğin açıklaması için lütfen [isExportComments()](../../com.aspose.diagram/renderingsaveoptions\#isExportComments--) adresine bakın. |
| [setExportElementAsRectTag(boolean value)](#setExportElementAsRectTag-boolean-) | Bu özelliğin açıklaması için lütfen [getExportElementAsRectTag()](../../com.aspose.diagram/svgsaveoptions\#getExportElementAsRectTag--) |
| [setExportGuideShapes(boolean value)](#setExportGuideShapes-boolean-) | Bu özelliğin açıklaması için lütfen [getExportGuideShapes()](../../com.aspose.diagram/renderingsaveoptions\#getExportGuideShapes--) adresine bakın. |
| [setExportHiddenPage(boolean value)](#setExportHiddenPage-boolean-) | Bu özelliğin açıklaması için lütfen [getExportHiddenPage()](../../com.aspose.diagram/svgsaveoptions\#getExportHiddenPage--) |
| [setExportScaleInMatrix(boolean value)](#setExportScaleInMatrix-boolean-) | Bu özelliğin açıklaması için lütfen [isExportScaleInMatrix()](../../com.aspose.diagram/svgsaveoptions\#isExportScaleInMatrix--) |
| [setPageIndex(int value)](#setPageIndex-int-) | Bu özelliğin açıklaması için lütfen [getPageIndex()](../../com.aspose.diagram/svgsaveoptions\#getPageIndex--) |
| [setPageSize(PageSize value)](#setPageSize-com.aspose.diagram.PageSize-) | Bu özelliğin açıklaması için lütfen [getPageSize()](../../com.aspose.diagram/renderingsaveoptions\#getPageSize--) adresine bakın. |
| [setQuality(int value)](#setQuality-int-) | Bu özelliğin açıklaması için lütfen [getQuality()](../../com.aspose.diagram/svgsaveoptions\#getQuality--) |
| [setSVGFitToViewPort(boolean value)](#setSVGFitToViewPort-boolean-) | Bu özelliğin açıklaması için lütfen [getSVGFitToViewPort()](../../com.aspose.diagram/svgsaveoptions\#getSVGFitToViewPort--) |
| [setSaveFormat(int value)](#setSaveFormat-int-) | Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/saveoptions\#getSaveFormat--) adresine bakın. |
| [setSavingCustomLinePattern(boolean value)](#setSavingCustomLinePattern-boolean-) | Bu özelliğin açıklaması için lütfen [isSavingCustomLinePattern()](../../com.aspose.diagram/svgsaveoptions\#isSavingCustomLinePattern--) |
| [setSavingImageSeparately(boolean value)](#setSavingImageSeparately-boolean-) | Bu özelliğin açıklaması için lütfen [isSavingImageSeparately()](../../com.aspose.diagram/svgsaveoptions\#isSavingImageSeparately--) |
| [setShapes(ShapeCollection value)](#setShapes-com.aspose.diagram.ShapeCollection-) | Bu özelliğin açıklaması için lütfen [getShapes()](../../com.aspose.diagram/renderingsaveoptions\#getShapes--) adresine bakın. |
| [setWarningCallback(IWarningCallback value)](#setWarningCallback-com.aspose.diagram.IWarningCallback-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SVGSaveOptions() {#SVGSaveOptions--}
```
public SVGSaveOptions()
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
### getCustomImagePath() {#getCustomImagePath--}
```
public String getCustomImagePath()
```


Kullanıcının özel yolu (URL) oluşturulan svg dosyasında resim için kaydedilir. Kullanıcı tarafından tanımlanmazsa, geçerli dizin kullanılacaktır.

**Returns:**
java.lang.String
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
### getExportElementAsRectTag() {#getExportElementAsRectTag--}
```
public boolean getExportElementAsRectTag()
```


Dikdörtgen öğelerinin rect etiketi olarak dışa aktarılması gerekip gerekmediğini tanımlar. Varsayılan değer false'tur.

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
### getPageIndex() {#getPageIndex--}
```
public int getPageIndex()
```


Renderlanacak sayfanın 0 tabanlı indeksi. Varsayılan 0'dır.

**Returns:**
int
### getPageSize() {#getPageSize--}
```
public PageSize getPageSize()
```


Oluşturulan görüntüler için sayfa boyutu. [PageSize](../../com.aspose.diagram/pagesize) veya null olabilir. Varsayılan değer null'dır. PageSize null ise, oluşturulan görüntünün sayfa boyutu kaynak diyagramdan alınır.

**Returns:**
[PageSize](../../com.aspose.diagram/pagesize)
### getQuality() {#getQuality--}
```
public int getQuality()
```


Jpeg formatında sayfalar kaydedilirken uygulanacak oluşturulan görüntülerin kalitesini belirleyen değer. Varsayılan değer 100'dür. Yalnızca JPEG olarak kaydederken etkilidir. Değer 0 ile 100 arasında olmalıdır. Varsayılan değer 100'dür.

**Returns:**
int
### getSVGFitToViewPort() {#getSVGFitToViewPort--}
```
public boolean getSVGFitToViewPort()
```


Bu özellik doğru ise, oluşturulan SVG görüntüleme alanına sığacak şekilde ayarlanır.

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
### isExportScaleInMatrix() {#isExportScaleInMatrix--}
```
public boolean isExportScaleInMatrix()
```


Ölçeğin matris içinde dışa aktarılması gerekip gerekmediğini tanımlar. Varsayılan değer true'tur.

**Returns:**
boolean
### isSavingCustomLinePattern() {#isSavingCustomLinePattern--}
```
public boolean isSavingCustomLinePattern()
```


Özel çizgi deseninin kaydedilip kaydedilmeyeceğini tanımlar.

**Returns:**
boolean
### isSavingImageSeparately() {#isSavingImageSeparately--}
```
public boolean isSavingImageSeparately()
```


Görüntünün ayrı kaydedilip kaydedilmeyeceğini tanımlar.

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

### setCustomImagePath(String value) {#setCustomImagePath-java.lang.String-}
```
public void setCustomImagePath(String value)
```


Bu özelliğin açıklaması için lütfen [getCustomImagePath()](../../com.aspose.diagram/svgsaveoptions\#getCustomImagePath--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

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

### setExportElementAsRectTag(boolean value) {#setExportElementAsRectTag-boolean-}
```
public void setExportElementAsRectTag(boolean value)
```


Bu özelliğin açıklaması için lütfen [getExportElementAsRectTag()](../../com.aspose.diagram/svgsaveoptions\#getExportElementAsRectTag--)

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


Bu özelliğin açıklaması için lütfen [getExportHiddenPage()](../../com.aspose.diagram/svgsaveoptions\#getExportHiddenPage--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setExportScaleInMatrix(boolean value) {#setExportScaleInMatrix-boolean-}
```
public void setExportScaleInMatrix(boolean value)
```


Bu özelliğin açıklaması için lütfen [isExportScaleInMatrix()](../../com.aspose.diagram/svgsaveoptions\#isExportScaleInMatrix--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setPageIndex(int value) {#setPageIndex-int-}
```
public void setPageIndex(int value)
```


Bu özelliğin açıklaması için lütfen [getPageIndex()](../../com.aspose.diagram/svgsaveoptions\#getPageIndex--)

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

### setQuality(int value) {#setQuality-int-}
```
public void setQuality(int value)
```


Bu özelliğin açıklaması için lütfen [getQuality()](../../com.aspose.diagram/svgsaveoptions\#getQuality--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setSVGFitToViewPort(boolean value) {#setSVGFitToViewPort-boolean-}
```
public void setSVGFitToViewPort(boolean value)
```


Bu özelliğin açıklaması için lütfen [getSVGFitToViewPort()](../../com.aspose.diagram/svgsaveoptions\#getSVGFitToViewPort--)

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

### setSavingCustomLinePattern(boolean value) {#setSavingCustomLinePattern-boolean-}
```
public void setSavingCustomLinePattern(boolean value)
```


Bu özelliğin açıklaması için lütfen [isSavingCustomLinePattern()](../../com.aspose.diagram/svgsaveoptions\#isSavingCustomLinePattern--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSavingImageSeparately(boolean value) {#setSavingImageSeparately-boolean-}
```
public void setSavingImageSeparately(boolean value)
```


Bu özelliğin açıklaması için lütfen [isSavingImageSeparately()](../../com.aspose.diagram/svgsaveoptions\#isSavingImageSeparately--)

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

