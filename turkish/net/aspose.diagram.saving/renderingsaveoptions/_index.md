---
title: "Sınıf RenderingSaveOptions"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Saving.RenderingSaveOptions sınıfı. Bu, bir diyagramı belirli bir biçimde kaydederken kullanıcının ek seçenekler belirtmesine izin veren sınıflar için soyut bir temel sınıftır."
type: docs
url: /tr/net/aspose.diagram.saving/renderingsaveoptions/
---
## RenderingSaveOptions class

Bu, bir diyagramı belirli bir formata kaydederken kullanıcıya ek seçenekleri belirtme imkanı sağlayan sınıflar için soyut bir temel sınıftır.

```csharp
public abstract class RenderingSaveOptions : SaveOptions
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Şekillerin kaydedileceği alanı alır veya ayarlar. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, PDF, resim veya XPS'de blok olarak görünebilir. Bu karakterleri göstermek için MingLiu veya MS Gothic gibi DefaultFont'u ayarlayın. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf metafilesi oluşturma ayarı. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Sayfanın büyütülüp büyütülmeyeceğini belirtir. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Kılavuz şekillerinin dışa aktarılıp aktarılmayacağını tanımlar. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Yorumların dışa aktarılıp aktarılmayacağını tanımlar. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Oluşturulan görüntüler için sayfa boyutunu alır veya ayarlar. [`PageSize`](../pagesize/) veya null olabilir. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Bu kaydetme seçenekleri nesnesi kullanıldığında belgenin kaydedileceği formatı belirtir. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Render edilecek şekilleri alır veya ayarlar. Varsayılan sayı 0'dır. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Uyarı geri çağrısını alır veya ayarlar. |

### Ayrıca Bakınız

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


