---
title: "Sınıf SWFSaveOptions"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Saving.SWFSaveOptions sınıfı. Diyagram sayfalarını SWF'ye render ederken ek seçenekler belirtmeye olanak tanır."
type: docs
url: /tr/net/aspose.diagram.saving/swfsaveoptions/
---
## SWFSaveOptions class

Diyagram sayfalarını SWF'ye render ederken ek seçenekleri belirtmeye izin verir

```csharp
public class SWFSaveOptions : SaveOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [SWFSaveOptions](swfsaveoptions/)() | Bu sınıfın yeni bir örneğini başlatır; bu örnek bir belgeyi [`XPS`](../../aspose.diagram/savefileformat/) formatında kaydetmek için kullanılabilir. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, PDF, resim veya XPS'de blok olarak görünebilir. Bu karakterleri göstermek için MingLiu veya MS Gothic gibi DefaultFont'u ayarlayın. |
| [PageCount](../../aspose.diagram.saving/swfsaveoptions/pagecount/) { get; set; } | XPS'de render edilecek sayfa sayısını alır veya ayarlar. Varsayılan değer MaxValue'dir; bu, diyagramın tüm sayfalarının render edileceği anlamına gelir. |
| [PageIndex](../../aspose.diagram.saving/swfsaveoptions/pageindex/) { get; set; } | Render edilecek ilk sayfanın 0 tabanlı indeksini alır veya ayarlar. Varsayılan değer 0'dır. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/swfsaveoptions/saveforegroundpagesonly/) { get; set; } | Tüm sayfaların görüntü olarak mı yoksa yalnızca ön plan olarak mı kaydedileceğini belirtir. |
| override [SaveFormat](../../aspose.diagram.saving/swfsaveoptions/saveformat/) { get; set; } | Bu kaydetme seçenekleri nesnesi kullanıldığında render edilen diyagram sayfalarının kaydedileceği formatı belirtir. Sadece [`XPS`](../../aspose.diagram/savefileformat/) olabilir. |
| [ViewerIncluded](../../aspose.diagram.saving/swfsaveoptions/viewerincluded/) { get; set; } | Oluşturulan SWF belgesinin bütünleşik belge görüntüleyiciyi içerip içermeyeceğini belirtir. Varsayılan değer `true`. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Uyarı geri çağrısını alır veya ayarlar. |

### Ayrıca Bakınız

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


