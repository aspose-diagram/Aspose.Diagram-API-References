---
title: "Sınıf SaveOptions"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Saving.SaveOptions sınıfı. Bu, bir diyagramı belirli bir formatta kaydederken kullanıcının ek seçenekler belirtmesine izin veren sınıflar için soyut bir temel sınıftır"
type: docs
url: /tr/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

Bu, bir diyagramı belirli bir formata kaydederken kullanıcıya ek seçenekleri belirtme imkanı sağlayan sınıflar için soyut bir temel sınıftır.

```csharp
public abstract class SaveOptions
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, PDF, resim veya XPS'de blok olarak görünebilir. Bu karakterleri göstermek için MingLiu veya MS Gothic gibi DefaultFont'u ayarlayın. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Bu kaydetme seçenekleri nesnesi kullanıldığında belgenin kaydedileceği formatı belirtir. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Uyarı geri çağrısını alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | Belirtilen kaydetme formatı için uygun bir sınıfın kaydetme seçenekleri nesnesini oluşturur. |

## Açıklamalar

SaveOptions sınıfının bir örneği veya türetilmiş herhangi bir sınıf, belge kaydedilirken kullanıcıya özel seçenekler tanımlaması için stream Save veya string Save aşırı yüklemelerine geçirilir.

### Ayrıca Bakınız

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


