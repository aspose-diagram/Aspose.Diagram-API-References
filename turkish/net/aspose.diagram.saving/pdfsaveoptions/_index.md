---
title: "Sınıf PdfSaveOptions"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Saving.PdfSaveOptions sınıfı. Diyagram sayfalarını PDF'ye render ederken ek seçenekler belirtmeye olanak tanır."
type: docs
url: /tr/net/aspose.diagram.saving/pdfsaveoptions/
---
## PdfSaveOptions class

Diyagram sayfalarını PDF'ye render ederken ek seçenekleri belirtmeye izin verir.

```csharp
public class PdfSaveOptions : RenderingSaveOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/)() | Bu sınıfın yeni bir örneğini başlatır; bu örnek belgeyi [`Pdf`](../../aspose.diagram/savefileformat/) formatında kaydetmek için kullanılabilir. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Şekillerin kaydedileceği alanı alır veya ayarlar. |
| [Bookmark](../../aspose.diagram.saving/pdfsaveoptions/bookmark/) { get; set; } | [`PdfBookmarkEntry`](../pdfbookmarkentry/) nesnesini alır ve ayarlar. |
| [Compliance](../../aspose.diagram.saving/pdfsaveoptions/compliance/) { get; set; } | Oluşturulan PDF belgesi için istenen uyumluluk seviyesi. Varsayılan değer Pdf15'tir. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, PDF, resim veya XPS'de blok olarak görünebilir. Bu karakterleri göstermek için MingLiu veya MS Gothic gibi DefaultFont'u ayarlayın. |
| [DigitalSignatureDetails](../../aspose.diagram.saving/pdfsaveoptions/digitalsignaturedetails/) { get; set; } | Bir dijital imza ayrıntısını alır veya ayarlar. Ayarlanmamışsa, imzalama yapılmaz. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf metafilesi oluşturma ayarı. |
| [EncryptionDetails](../../aspose.diagram.saving/pdfsaveoptions/encryptiondetails/) { get; set; } | Bir şifreleme ayrıntısını alır veya ayarlar. Ayarlanmamışsa, şifreleme yapılmaz. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Sayfanın büyütülüp büyütülmeyeceğini belirtir. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Kılavuz şekillerinin dışa aktarılıp aktarılmayacağını tanımlar. |
| [ExportHiddenPage](../../aspose.diagram.saving/pdfsaveoptions/exporthiddenpage/) { get; set; } | Gizli sayfanın dışa aktarılıp aktarılmayacağını tanımlar. |
| [HorizontalResolution](../../aspose.diagram.saving/pdfsaveoptions/horizontalresolution/) { get; set; } | Oluşturulan görüntüler için yatay çözünürlüğü inç başına nokta (dpi) cinsinden alır ve ayarlar. Emf formatındaki görüntüler hariç, görüntü oluşturma yöntemine uygulanır. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Yorumların dışa aktarılıp aktarılmayacağını tanımlar. |
| [JpegQuality](../../aspose.diagram.saving/pdfsaveoptions/jpegquality/) { get; set; } | Görüntüler için JPEG sıkıştırma kalitesini belirtir (JPEG sıkıştırma kullanılıyorsa). Varsayılan değer 95'tir. |
| [PageCount](../../aspose.diagram.saving/pdfsaveoptions/pagecount/) { get; set; } | PDF'de render edilecek sayfa sayısını alır veya ayarlar. Varsayılan değer MaxValue'dir; bu, diyagramın tüm sayfalarının render edileceği anlamına gelir. |
| [PageIndex](../../aspose.diagram.saving/pdfsaveoptions/pageindex/) { get; set; } | Render edilecek ilk sayfanın 0 tabanlı indeksini alır veya ayarlar. Varsayılan değer 0'dır. |
| [PageSavingCallback](../../aspose.diagram.saving/pdfsaveoptions/pagesavingcallback/) { get; set; } | Sayfa kaydetme sürecinin ilerlemesini kontrol/ gösterir. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Oluşturulan görüntüler için sayfa boyutunu alır veya ayarlar. [`PageSize`](../pagesize/) veya null olabilir. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/pdfsaveoptions/saveforegroundpagesonly/) { get; set; } | Tüm sayfaların görüntü olarak mı yoksa yalnızca ön plan olarak mı kaydedileceğini belirtir. |
| override [SaveFormat](../../aspose.diagram.saving/pdfsaveoptions/saveformat/) { get; set; } | Bu kaydetme seçenekleri nesnesi kullanılırsa, oluşturulan diyagram sayfalarının kaydedileceği biçimi belirtir. Sadece [`PDF`](../../aspose.diagram/savefileformat/) olabilir. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Render edilecek şekilleri alır veya ayarlar. Varsayılan sayı 0'dır. |
| [SplitMultiPages](../../aspose.diagram.saving/pdfsaveoptions/splitmultipages/) { get; set; } | Sayfa ayarına göre diyagramın çok sayfaya bölünüp bölünmeyeceğini tanımlar. |
| [TextCompression](../../aspose.diagram.saving/pdfsaveoptions/textcompression/) { get; set; } | Görüntüler dışındaki tüm içerik akışları için kullanılacak sıkıştırma türünü belirtir. Varsayılan Flate'tir. |
| [VerticalResolution](../../aspose.diagram.saving/pdfsaveoptions/verticalresolution/) { get; set; } | Oluşturulan görüntüler için dikey çözünürlüğü, inç başına nokta (dpi) cinsinden alır veya ayarlar. Emf formatı dışındaki görüntü oluşturma yöntemlerine uygulanır. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Uyarı geri çağrısını alır veya ayarlar. |

### Ayrıca Bakınız

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


