---
title: "Sınıf HTMLSaveOptions"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Saving.HTMLSaveOptions sınıfı. Diyagram sayfalarını HTML'ye render ederken ek seçenekler belirtmeye olanak tanır"
type: docs
url: /tr/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

Diyagram sayfalarını HTML'ye render ederken ek seçenekleri belirtmeye izin verir.

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | Bu sınıfın yeni bir örneğini başlatır; bu örnek belgeyi [`HTML`](../../aspose.diagram/savefileformat/) formatında kaydetmek için kullanılabilir. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Şekillerin kaydedileceği alanı alır veya ayarlar. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, PDF, resim veya XPS'de blok olarak görünebilir. Bu karakterleri göstermek için MingLiu veya MS Gothic gibi DefaultFont'u ayarlayın. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf metafilesi oluşturma ayarı. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Sayfanın büyütülüp büyütülmeyeceğini belirtir. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Kılavuz şekillerinin dışa aktarılıp aktarılmayacağını tanımlar. |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | Gizli sayfanın dışa aktarılıp aktarılmayacağını tanımlar. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Yorumların dışa aktarılıp aktarılmayacağını tanımlar. |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | HTML'de render edilecek sayfa sayısını alır veya ayarlar. Varsayılan değer MaxValue'dir; bu, diyagramın tüm sayfalarının render edileceği anlamına gelir. |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | Render edilecek ilk sayfanın 0 tabanlı indeksini alır veya ayarlar. Varsayılan değer 0'dır. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Oluşturulan görüntüler için sayfa boyutunu alır veya ayarlar. [`PageSize`](../pagesize/) veya null olabilir. |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | Oluşturulan HTML için çözünürlüğü alır veya ayarlar, inç başına nokta (dpi) cinsinden. |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | HTML'nin tek dosya olarak kaydedilip kaydedilmeyeceğini gösterir. Varsayılan değer false'tur. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | Tüm sayfaların görüntü olarak mı yoksa yalnızca ön plan olarak mı kaydedileceğini belirtir. |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | Bu kaydetme seçenekleri nesnesi kullanılırsa, oluşturulan diyagram sayfalarının kaydedileceği biçimi belirtir. Yalnızca [`HTML`](../../aspose.diagram/savefileformat/) olabilir. |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | Başlığın dışa aktarılıp aktarılmayacağını tanımlar. |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | Kaydetme araç çubuğunun gösterilip gösterilmeyeceğini belirtir. Varsayılan değer true'tir. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Render edilecek şekilleri alır veya ayarlar. Varsayılan sayı 0'dır. |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | Nesneleri dışa aktarmak için IStreamProvider'ı alır veya ayarlar. |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | HTML'de render edilecek diyagramın başlığını alır veya ayarlar. Başlık null ise Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/) başlık olarak kullanılacaktır. Diagram.DocumentProperties.Title null veya boş ise Diagram dosya adı başlık olarak kullanılacaktır. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Uyarı geri çağrısını alır veya ayarlar. |

### Ayrıca Bakınız

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


