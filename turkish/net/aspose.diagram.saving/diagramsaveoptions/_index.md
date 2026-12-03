---
title: "Sınıf DiagramSaveOptions"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Saving.DiagramSaveOptions sınıfı. Bir diyagramı Visio VDXVSX formatında kaydederken ek seçenekleri belirtmek için kullanılabilir."
type: docs
url: /tr/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

Bir diyagramı Visio (VDX\\VSX) formatında kaydederken ek seçenekleri belirtmekte kullanılabilir.

```csharp
public class DiagramSaveOptions : SaveOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | Bu sınıfın yeni bir örneğini başlatır; bu örnek VDX formatında bir diyagram kaydetmek için kullanılabilir. |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | Bu sınıfın yeni bir örneğini başlatır; bu örnek VDX veya VSX formatında bir diyagram kaydetmek için kullanılabilir. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | Sayfanın çizim içeriğine sığdırmak için büyütülüp büyütülmeyeceğini tanımlar. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, PDF, resim veya XPS'de blok olarak görünebilir. Bu karakterleri göstermek için MingLiu veya MS Gothic gibi DefaultFont'u ayarlayın. |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | Bu kaydetme seçenekleri nesnesi kullanılırsa oluşturulan diyagramın kaydedileceği formatı belirtir. [`VDX`](../../aspose.diagram/savefileformat/) veya [`VSX`](../../aspose.diagram/savefileformat/) olabilir. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Uyarı geri çağrısını alır veya ayarlar. |

## Açıklamalar

Şu anda yalnızca SaveFormat özelliğini sağlar, ancak gelecekte başka seçenekler eklenecektir.

### Ayrıca Bakınız

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


