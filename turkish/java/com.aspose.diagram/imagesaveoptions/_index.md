---
title: "ImageSaveOptions"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Diyagram sayfalarını görüntülere render ederken ek seçenekler belirtmeye izin verir."
type: docs
weight: 210
url: /tr/java/com.aspose.diagram/imagesaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.SaveOptions](../../com.aspose.diagram/saveoptions), [com.aspose.diagram.RenderingSaveOptions](../../com.aspose.diagram/renderingsaveoptions)
```
public class ImageSaveOptions extends RenderingSaveOptions
```

Diyagram sayfalarını görüntülere render ederken ek seçenekler belirtmeye izin verir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [ImageSaveOptions(int saveFormat)](#ImageSaveOptions-int-) | Bu sınıfın yeni bir örneğini başlatır; bu örnek, render edilmiş görüntüleri Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat veya Aspose.Diagram.SaveFileFormat formatında kaydetmek için kullanılabilir. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [createSaveOptions(int saveFormat)](#createSaveOptions-int-) | Belirtilen kaydetme formatına uygun bir sınıfın kaydetme seçenekleri nesnesini oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBookmark()](#getBookmark--) |  |
| [getClass()](#getClass--) |  |
| [getCompositingQuality()](#getCompositingQuality--) | Bileşim sırasında kullanılacak kalite seviyesini belirtir. |
| [getContentZoom()](#getContentZoom--) | Bu parametre ölçekle benzer, ancak oluşturulan görüntünün boyutunu etkilemez. |
| [getDefaultFont()](#getDefaultFont--) | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, pdf, görüntü veya XPS'de blok olarak görünebilir. |
| [getEmfRenderSetting()](#getEmfRenderSetting--) | Emf metafilesi oluşturma ayarı. |
| [getEnlargePage()](#getEnlargePage--) | Sayfanın büyütülüp büyütülmeyeceğini belirtir. |
| [getExportGuideShapes()](#getExportGuideShapes--) | Kılavuz şekillerinin dışa aktarılıp aktarılmayacağını tanımlar. |
| [getExportHiddenPage()](#getExportHiddenPage--) | Gizli sayfanın dışa aktarılıp aktarılmayacağını tanımlar. |
| [getImageBrightness()](#getImageBrightness--) | oluşturulan görüntüler için parlaklık. |
| [getImageColorMode()](#getImageColorMode--) | oluşturulan görüntüler için renk modu. |
| [getImageContrast()](#getImageContrast--) | oluşturulan görüntüler için kontrast. |
| [getInterpolationMode()](#getInterpolationMode--) | Görüntüler ölçeklendirildiğinde veya döndürüldüğünde kullanılan algoritmayı belirtir. |
| [getJpegQuality()](#getJpegQuality--) | oluşturulan JPEG görüntülerinin kalitesini belirleyen bir değer. |
| [getPageCount()](#getPageCount--) | çok sayfalı TIFF dosyasına kaydederken render edilecek sayfa sayısı. |
| [getPageIndex()](#getPageIndex--) | Oluşturulacak ilk sayfanın 0 tabanlı indeksi. |
| [getPageSize()](#getPageSize--) | Oluşturulan görüntüler için sayfa boyutu. |
| [getPixelOffsetMode()](#getPixelOffsetMode--) | renderleme sırasında piksellerin nasıl ofsetleneceğini belirten bir değer. |
| [getResolution()](#getResolution--) | oluşturulan görüntüler için çözünürlük, inç başına nokta (dpi) cinsinden. |
| [getSameAsPdfConversionArea()](#getSameAsPdfConversionArea--) | Kaydetme alanının PDF ile aynı olup olmadığını belirtir. |
| [getSaveForegroundPagesOnly()](#getSaveForegroundPagesOnly--) | Tüm sayfaların görüntü olarak mı yoksa yalnızca ön planın mı kaydedileceğini belirtir. |
| [getSaveFormat()](#getSaveFormat--) | Bu kaydetme seçenekleri nesnesi kullanılırsa, oluşturulan diyagram sayfalarının hangi formatta kaydedileceğini belirtir. |
| [getScale()](#getScale--) | oluşturulan görüntüler için yakınlaştırma faktörü. |
| [getShapes()](#getShapes--) | oluşturulacak şekiller. |
| [getSmoothingMode()](#getSmoothingMode--) | Çizgilere, eğrilere ve doldurulmuş alanların kenarlarına pürüzsüzleştirme (antialiasing) uygulanıp uygulanmayacağını belirtir. |
| [getTiffCompression()](#getTiffCompression--) | oluşturulan görüntüler TIFF formatında kaydedilirken uygulanacak sıkıştırma türü. |
| [getWarningCallback()](#getWarningCallback--) | uyarı geri çağrısı. |
| [hashCode()](#hashCode--) |  |
| [isExportComments()](#isExportComments--) | Yorumların dışa aktarılıp aktarılmayacağını tanımlar. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBookmark(PdfBookmarkEntry value)](#setBookmark-com.aspose.diagram.PdfBookmarkEntry-) | Bu özelliğin açıklaması için lütfen [getBookmark()](../../com.aspose.diagram/renderingsaveoptions\#getBookmark--) adresine bakın. |
| [setCompositingQuality(int value)](#setCompositingQuality-int-) | Bu özelliğin açıklaması için lütfen [getCompositingQuality()](../../com.aspose.diagram/imagesaveoptions\#getCompositingQuality--) adresine bakın. |
| [setContentZoom(float value)](#setContentZoom-float-) | Bu özelliğin açıklaması için lütfen [getContentZoom()](../../com.aspose.diagram/imagesaveoptions\#getContentZoom--) adresine bakın. |
| [setDefaultFont(String value)](#setDefaultFont-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--) adresine bakın. |
| [setEmfRenderSetting(int value)](#setEmfRenderSetting-int-) | Bu özelliğin açıklaması için lütfen [getEmfRenderSetting()](../../com.aspose.diagram/renderingsaveoptions\#getEmfRenderSetting--) adresine bakın. |
| [setEnlargePage(boolean value)](#setEnlargePage-boolean-) | Bu özelliğin açıklaması için lütfen [getEnlargePage()](../../com.aspose.diagram/renderingsaveoptions\#getEnlargePage--) adresine bakın. |
| [setExportComments(boolean value)](#setExportComments-boolean-) | Bu özelliğin açıklaması için lütfen [isExportComments()](../../com.aspose.diagram/renderingsaveoptions\#isExportComments--) adresine bakın. |
| [setExportGuideShapes(boolean value)](#setExportGuideShapes-boolean-) | Bu özelliğin açıklaması için lütfen [getExportGuideShapes()](../../com.aspose.diagram/renderingsaveoptions\#getExportGuideShapes--) adresine bakın. |
| [setExportHiddenPage(boolean value)](#setExportHiddenPage-boolean-) | Bu özelliğin açıklaması için lütfen [getExportHiddenPage()](../../com.aspose.diagram/imagesaveoptions\#getExportHiddenPage--) adresine bakın. |
| [setImageBrightness(float value)](#setImageBrightness-float-) | Bu özelliğin açıklaması için lütfen [getImageBrightness()](../../com.aspose.diagram/imagesaveoptions\#getImageBrightness--) adresine bakın. |
| [setImageColorMode(int value)](#setImageColorMode-int-) | Bu özelliğin açıklaması için lütfen [getImageColorMode()](../../com.aspose.diagram/imagesaveoptions\#getImageColorMode--) adresine bakın. |
| [setImageContrast(float value)](#setImageContrast-float-) | Bu özelliğin açıklaması için lütfen [getImageContrast()](../../com.aspose.diagram/imagesaveoptions\#getImageContrast--) adresine bakın. |
| [setInterpolationMode(int value)](#setInterpolationMode-int-) | Bu özelliğin açıklaması için lütfen [getInterpolationMode()](../../com.aspose.diagram/imagesaveoptions\#getInterpolationMode--) adresine bakın. |
| [setJpegQuality(int value)](#setJpegQuality-int-) | Bu özelliğin açıklaması için lütfen [getJpegQuality()](../../com.aspose.diagram/imagesaveoptions\#getJpegQuality--) adresine bakın. |
| [setPageCount(int value)](#setPageCount-int-) | Bu özelliğin açıklaması için lütfen [getPageCount()](../../com.aspose.diagram/imagesaveoptions\#getPageCount--) adresine bakın. |
| [setPageIndex(int value)](#setPageIndex-int-) | Bu özelliğin açıklaması için lütfen [getPageIndex()](../../com.aspose.diagram/imagesaveoptions\#getPageIndex--) adresine bakın. |
| [setPageSize(PageSize value)](#setPageSize-com.aspose.diagram.PageSize-) | Bu özelliğin açıklaması için lütfen [getPageSize()](../../com.aspose.diagram/renderingsaveoptions\#getPageSize--) adresine bakın. |
| [setPixelOffsetMode(int value)](#setPixelOffsetMode-int-) | Bu özelliğin açıklaması için lütfen [getPixelOffsetMode()](../../com.aspose.diagram/imagesaveoptions\#getPixelOffsetMode--) adresine bakın. |
| [setResolution(float value)](#setResolution-float-) | Bu özelliğin açıklaması için lütfen [getResolution()](../../com.aspose.diagram/imagesaveoptions\#getResolution--) adresine bakın. |
| [setSameAsPdfConversionArea(boolean value)](#setSameAsPdfConversionArea-boolean-) | Bu özelliğin açıklaması için lütfen [getSameAsPdfConversionArea()](../../com.aspose.diagram/imagesaveoptions\#getSameAsPdfConversionArea--) adresine bakın. |
| [setSaveForegroundPagesOnly(boolean value)](#setSaveForegroundPagesOnly-boolean-) | Bu özelliğin açıklaması için lütfen [getSaveForegroundPagesOnly()](../../com.aspose.diagram/imagesaveoptions\#getSaveForegroundPagesOnly--) adresine bakın. |
| [setSaveFormat(int value)](#setSaveFormat-int-) | Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/imagesaveoptions\#getSaveFormat--) adresine bakın. |
| [setScale(float value)](#setScale-float-) | Bu özelliğin açıklaması için lütfen [getScale()](../../com.aspose.diagram/imagesaveoptions\#getScale--) adresine bakın. |
| [setShapes(ShapeCollection value)](#setShapes-com.aspose.diagram.ShapeCollection-) | Bu özelliğin açıklaması için lütfen [getShapes()](../../com.aspose.diagram/renderingsaveoptions\#getShapes--) adresine bakın. |
| [setSmoothingMode(int value)](#setSmoothingMode-int-) | Bu özelliğin açıklaması için lütfen [getSmoothingMode()](../../com.aspose.diagram/imagesaveoptions\#getSmoothingMode--) adresine bakın. |
| [setTiffCompression(int value)](#setTiffCompression-int-) | Bu özelliğin açıklaması için lütfen [getTiffCompression()](../../com.aspose.diagram/imagesaveoptions\#getTiffCompression--) adresine bakın. |
| [setWarningCallback(IWarningCallback value)](#setWarningCallback-com.aspose.diagram.IWarningCallback-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ImageSaveOptions(int saveFormat) {#ImageSaveOptions-int-}
```
public ImageSaveOptions(int saveFormat)
```


Bu sınıfın yeni bir örneğini başlatır; bu örnek, render edilmiş görüntüleri Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat veya Aspose.Diagram.SaveFileFormat formatında kaydetmek için kullanılabilir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| saveFormat | int | Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat veya Aspose.Diagram.SaveFileFormat olabilir. |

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
### getCompositingQuality() {#getCompositingQuality--}
```
public int getCompositingQuality()
```


Bileşim sırasında kullanılacak kalite seviyesini belirtir. Bu özellik yalnızca raster görüntü formatlarına kaydedilirken etkili olur. Varsayılan değer Aspose.Diagram.Saving.CompositingQuality'dir.

**Returns:**
int
### getContentZoom() {#getContentZoom--}
```
public float getContentZoom()
```


Bu parametre ölçekle benzer, ancak oluşturulan görüntü boyutunu etkilemez. Varsayılan değer 1.0'dır. Değer 0'dan büyük olmalıdır.

**Returns:**
float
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
### getImageBrightness() {#getImageBrightness--}
```
public float getImageBrightness()
```


oluşturulan görüntüler için parlaklık. Bu özellik yalnızca raster görüntü formatlarına kaydedilirken etkili olur. Varsayılan değer 0.5'tir. Değer 0 ile 1 arasında olmalıdır.

**Returns:**
float
### getImageColorMode() {#getImageColorMode--}
```
public int getImageColorMode()
```


oluşturulan görüntüler için renk modu. Bu özellik yalnızca raster görüntü formatlarına kaydedilirken etkili olur. Varsayılan değer Aspose.Diagram.Saving.ImageColorMode'dir.

**Returns:**
int
### getImageContrast() {#getImageContrast--}
```
public float getImageContrast()
```


oluşturulan görüntüler için kontrast. Bu özellik yalnızca raster görüntü formatlarına kaydedilirken etkili olur. Varsayılan değer 0.5'tir. Değer 0 ile 1 arasında olmalıdır.

**Returns:**
float
### getInterpolationMode() {#getInterpolationMode--}
```
public int getInterpolationMode()
```


Görüntüler ölçeklendirildiğinde veya döndürüldüğünde kullanılan algoritmayı belirtir. Bu özellik yalnızca raster görüntü formatlarına kaydedilirken etkili olur. Varsayılan değer Aspose.Diagram.Saving.InterpolationMode'dir.

**Returns:**
int
### getJpegQuality() {#getJpegQuality--}
```
public int getJpegQuality()
```


oluşturulan JPEG görüntülerinin kalitesini belirleyen bir değer. Yalnızca JPEG olarak kaydederken etkili olur. Bu özelliği JPEG formatında kaydederken oluşturulan görüntülerin kalitesini almak veya ayarlamak için kullanın. Değer 0 ile 100 arasında değişebilir; 0 en düşük kaliteyi ama maksimum sıkıştırmayı, 100 ise en yüksek kaliteyi ama minimum sıkıştırmayı ifade eder. Varsayılan değer 95'tir.

**Returns:**
int
### getPageCount() {#getPageCount--}
```
public int getPageCount()
```


çok sayfalı TIFF dosyasına kaydederken işlenecek sayfa sayısı. Varsayılan değer MaxValue'dir ve bu, diyagramın tüm sayfalarının işleneceği anlamına gelir.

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
### getPixelOffsetMode() {#getPixelOffsetMode--}
```
public int getPixelOffsetMode()
```


işleme sırasında piksellerin nasıl kaydırılacağını belirten bir değer. Bu özellik yalnızca raster görüntü formatlarına kaydedilirken etkili olur. Varsayılan değer Aspose.Diagram.Saving.PixelOffsetMode'dir.

**Returns:**
int
### getResolution() {#getResolution--}
```
public float getResolution()
```


oluşturulan görüntüler için çözünürlük, inç başına nokta (dpi) cinsinden. Bu özellik yalnızca raster görüntü formatlarına kaydedilirken etkili olur. Varsayılan değer 96'dır.

**Returns:**
float
### getSameAsPdfConversionArea() {#getSameAsPdfConversionArea--}
```
public boolean getSameAsPdfConversionArea()
```


Kaydetme alanının pdf ile aynı olup olmadığını belirtir. Doğru ise işlenen alan pdf ile aynı olur. Yanlış ise işlenen alan varsayılan olur. Varsayılan değer false'tur.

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


Bu kaydetme seçenekleri nesnesi kullanıldığında işlenen diyagram sayfalarının kaydedileceği formatı belirtir. Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat, Aspose.Diagram.SaveFileFormat veya Aspose.Diagram.SaveFileFormat olabilir.

**Returns:**
int
### getScale() {#getScale--}
```
public float getScale()
```


oluşturulan görüntüler için yakınlaştırma faktörü. Varsayılan değer 1.0'dır. Değer 0'dan büyük olmalıdır.

**Returns:**
float
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


İşlenecek şekiller. Varsayılan sayı 0'dır.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmoothingMode() {#getSmoothingMode--}
```
public int getSmoothingMode()
```


Dolgu alanlarının kenarları, çizgiler ve eğriler üzerinde pürüzsüzleştirme (antialiasing) uygulanıp uygulanmayacağını belirtir. Bu özellik yalnızca raster görüntü formatlarına kaydedilirken etkilidir. Varsayılan değer Aspose.Diagram.Saving.SmoothingMode'dur.

**Returns:**
int
### getTiffCompression() {#getTiffCompression--}
```
public int getTiffCompression()
```


Oluşturulan görüntülerin TIFF formatına kaydedilirken uygulanacak sıkıştırma türü. Yalnızca TIFF olarak kaydedildiğinde etkilidir. Varsayılan değer Aspose.Diagram.Saving.TiffCompression'dur.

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


Bu özelliğin açıklaması için lütfen [getBookmark()](../../com.aspose.diagram/renderingsaveoptions\#getBookmark--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [PdfBookmarkEntry](../../com.aspose.diagram/pdfbookmarkentry) |  |

### setCompositingQuality(int value) {#setCompositingQuality-int-}
```
public void setCompositingQuality(int value)
```


Bu özelliğin açıklaması için lütfen [getCompositingQuality()](../../com.aspose.diagram/imagesaveoptions\#getCompositingQuality--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setContentZoom(float value) {#setContentZoom-float-}
```
public void setContentZoom(float value)
```


Bu özelliğin açıklaması için lütfen [getContentZoom()](../../com.aspose.diagram/imagesaveoptions\#getContentZoom--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | float |  |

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


Bu özelliğin açıklaması için lütfen [getExportHiddenPage()](../../com.aspose.diagram/imagesaveoptions\#getExportHiddenPage--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setImageBrightness(float value) {#setImageBrightness-float-}
```
public void setImageBrightness(float value)
```


Bu özelliğin açıklaması için lütfen [getImageBrightness()](../../com.aspose.diagram/imagesaveoptions\#getImageBrightness--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | float |  |

### setImageColorMode(int value) {#setImageColorMode-int-}
```
public void setImageColorMode(int value)
```


Bu özelliğin açıklaması için lütfen [getImageColorMode()](../../com.aspose.diagram/imagesaveoptions\#getImageColorMode--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setImageContrast(float value) {#setImageContrast-float-}
```
public void setImageContrast(float value)
```


Bu özelliğin açıklaması için lütfen [getImageContrast()](../../com.aspose.diagram/imagesaveoptions\#getImageContrast--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | float |  |

### setInterpolationMode(int value) {#setInterpolationMode-int-}
```
public void setInterpolationMode(int value)
```


Bu özelliğin açıklaması için lütfen [getInterpolationMode()](../../com.aspose.diagram/imagesaveoptions\#getInterpolationMode--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setJpegQuality(int value) {#setJpegQuality-int-}
```
public void setJpegQuality(int value)
```


Bu özelliğin açıklaması için lütfen [getJpegQuality()](../../com.aspose.diagram/imagesaveoptions\#getJpegQuality--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPageCount(int value) {#setPageCount-int-}
```
public void setPageCount(int value)
```


Bu özelliğin açıklaması için lütfen [getPageCount()](../../com.aspose.diagram/imagesaveoptions\#getPageCount--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPageIndex(int value) {#setPageIndex-int-}
```
public void setPageIndex(int value)
```


Bu özelliğin açıklaması için lütfen [getPageIndex()](../../com.aspose.diagram/imagesaveoptions\#getPageIndex--) adresine bakın.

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

### setPixelOffsetMode(int value) {#setPixelOffsetMode-int-}
```
public void setPixelOffsetMode(int value)
```


Bu özelliğin açıklaması için lütfen [getPixelOffsetMode()](../../com.aspose.diagram/imagesaveoptions\#getPixelOffsetMode--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setResolution(float value) {#setResolution-float-}
```
public void setResolution(float value)
```


Bu özelliğin açıklaması için lütfen [getResolution()](../../com.aspose.diagram/imagesaveoptions\#getResolution--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | float |  |

### setSameAsPdfConversionArea(boolean value) {#setSameAsPdfConversionArea-boolean-}
```
public void setSameAsPdfConversionArea(boolean value)
```


Bu özelliğin açıklaması için lütfen [getSameAsPdfConversionArea()](../../com.aspose.diagram/imagesaveoptions\#getSameAsPdfConversionArea--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSaveForegroundPagesOnly(boolean value) {#setSaveForegroundPagesOnly-boolean-}
```
public void setSaveForegroundPagesOnly(boolean value)
```


Bu özelliğin açıklaması için lütfen [getSaveForegroundPagesOnly()](../../com.aspose.diagram/imagesaveoptions\#getSaveForegroundPagesOnly--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSaveFormat(int value) {#setSaveFormat-int-}
```
public void setSaveFormat(int value)
```


Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/imagesaveoptions\#getSaveFormat--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setScale(float value) {#setScale-float-}
```
public void setScale(float value)
```


Bu özelliğin açıklaması için lütfen [getScale()](../../com.aspose.diagram/imagesaveoptions\#getScale--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | float |  |

### setShapes(ShapeCollection value) {#setShapes-com.aspose.diagram.ShapeCollection-}
```
public void setShapes(ShapeCollection value)
```


Bu özelliğin açıklaması için lütfen [getShapes()](../../com.aspose.diagram/renderingsaveoptions\#getShapes--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ShapeCollection](../../com.aspose.diagram/shapecollection) |  |

### setSmoothingMode(int value) {#setSmoothingMode-int-}
```
public void setSmoothingMode(int value)
```


Bu özelliğin açıklaması için lütfen [getSmoothingMode()](../../com.aspose.diagram/imagesaveoptions\#getSmoothingMode--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setTiffCompression(int value) {#setTiffCompression-int-}
```
public void setTiffCompression(int value)
```


Bu özelliğin açıklaması için lütfen [getTiffCompression()](../../com.aspose.diagram/imagesaveoptions\#getTiffCompression--) adresine bakın.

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

