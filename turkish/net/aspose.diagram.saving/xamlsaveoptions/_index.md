---
title: "Sınıf XAMLSaveOptions"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Saving.XAMLSaveOptions sınıfı. Diyagram sayfalarını XAML'ye render ederken ek seçenekler belirtmeye izin verir"
type: docs
url: /tr/net/aspose.diagram.saving/xamlsaveoptions/
---
## XAMLSaveOptions class

Diyagram sayfalarını XAML'e render ederken ek seçenekler belirtmeye izin verir.

```csharp
public class XAMLSaveOptions : SaveOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [XAMLSaveOptions](xamlsaveoptions/)() | Bu sınıfın yeni bir örneğini başlatır; bu örnek, bir belgeyi [`XAML`](../../aspose.diagram/savefileformat/) formatında kaydetmek için kullanılabilir. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, PDF, resim veya XPS'de blok olarak görünebilir. Bu karakterleri göstermek için MingLiu veya MS Gothic gibi DefaultFont'u ayarlayın. |
| [PageCount](../../aspose.diagram.saving/xamlsaveoptions/pagecount/) { get; set; } | XAML'de render edilecek sayfa sayısını alır veya ayarlar. Varsayılan değer MaxValue'dir ve diyagramın tüm sayfalarının render edileceği anlamına gelir. |
| [PageIndex](../../aspose.diagram.saving/xamlsaveoptions/pageindex/) { get; set; } | Render edilecek ilk sayfanın 0 tabanlı indeksini alır veya ayarlar. Varsayılan değer 0'dır. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xamlsaveoptions/saveforegroundpagesonly/) { get; set; } | Tüm sayfaların görüntü olarak mı yoksa yalnızca ön plan olarak mı kaydedileceğini belirtir. |
| override [SaveFormat](../../aspose.diagram.saving/xamlsaveoptions/saveformat/) { get; set; } | Bu kaydetme seçenekleri nesnesi kullanıldığında render edilen diyagram sayfalarının kaydedileceği formatı belirtir. Sadece [`XAML`](../../aspose.diagram/savefileformat/) olabilir. |
| [StreamProvider](../../aspose.diagram.saving/xamlsaveoptions/streamprovider/) { get; set; } | Nesneleri dışa aktarmak için IStreamProvider'ı alır veya ayarlar. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Uyarı geri çağrısını alır veya ayarlar. |

### Ayrıca Bakınız

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


