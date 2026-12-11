---
title: "Sınıf ImageSaveOptions"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Saving.ImageSaveOptions sınıfı. Diyagram sayfalarını görüntülere render ederken ek seçenekler belirtmeye olanak tanır"
type: docs
url: /tr/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

Diyagram sayfalarını görüntülere render ederken ek seçenekleri belirtmeye izin verir.

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | Bu sınıfın yeni bir örneğini başlatır; bu örnek, render edilen görüntüleri [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) veya [`Jpeg`](../../aspose.diagram/savefileformat/) biçiminde kaydetmek için kullanılabilir. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Şekillerin kaydedileceği alanı alır veya ayarlar. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | Kompozisyon sırasında kullanılacak kalite seviyesini belirtir. |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | Bu parametre ölçekle benzer, ancak oluşturulan görüntü boyutunu etkilemez. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, PDF, resim veya XPS'de blok olarak görünebilir. Bu karakterleri göstermek için MingLiu veya MS Gothic gibi DefaultFont'u ayarlayın. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf metafilesi oluşturma ayarı. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Sayfanın büyütülüp büyütülmeyeceğini belirtir. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Kılavuz şekillerinin dışa aktarılıp aktarılmayacağını tanımlar. |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | Gizli sayfanın dışa aktarılıp aktarılmayacağını tanımlar. |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | Oluşturulan görüntüler için parlaklığı alır veya ayarlar. |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | Oluşturulan görüntüler için renk modunu alır veya ayarlar. |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | Oluşturulan görüntüler için kontrastı alır veya ayarlar. |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | Görüntüler ölçeklendirildiğinde veya döndürüldüğünde kullanılan algoritmayı belirtir. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Yorumların dışa aktarılıp aktarılmayacağını tanımlar. |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | Oluşturulan JPEG görüntülerinin kalitesini belirleyen bir değeri alır veya ayarlar. |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | Çok sayfalı TIFF dosyasına kaydederken render edilecek sayfa sayısını alır veya ayarlar. Varsayılan MaxValue'dir; bu, diyagramın tüm sayfalarının render edileceği anlamına gelir. |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | Render edilecek ilk sayfanın 0 tabanlı indeksini alır veya ayarlar. Varsayılan değer 0'dır. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Oluşturulan görüntüler için sayfa boyutunu alır veya ayarlar. [`PageSize`](../pagesize/) veya null olabilir. |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | Render sırasında piksellerin nasıl kaydırılacağını belirten bir değeri alır veya ayarlar. |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | Oluşturulan görüntüler için çözünürlüğü, inç başına nokta (dpi) cinsinden alır veya ayarlar. |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | Kaydetme alanının pdf ile aynı olup olmadığını belirtir. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | Tüm sayfaların görüntü olarak mı yoksa yalnızca ön plan olarak mı kaydedileceğini belirtir. |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | Bu kaydetme seçenekleri nesnesi kullanılırsa, render edilen diyagram sayfalarının kaydedileceği biçimi belirtir. [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) veya [`Jpeg`](../../aspose.diagram/savefileformat/) olabilir. |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | Oluşturulan görüntüler için yakınlaştırma faktörünü alır veya ayarlar. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Render edilecek şekilleri alır veya ayarlar. Varsayılan sayı 0'dır. |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | Çizgilere, eğrilere ve doldurulmuş alanların kenarlarına yumuşatma (antialiasing) uygulanıp uygulanmayacağını belirtir. |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | Oluşturulan görüntüleri TIFF formatına kaydederken uygulanacak sıkıştırma türünü alır veya ayarlar. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Uyarı geri çağrısını alır veya ayarlar. |

### Ayrıca Bakınız

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


