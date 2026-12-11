---
title: "PdfPermissions enum'ı"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Saving.PdfPermissions enum'ı. PDF belgesi için kullanıcı izinlerini belirtir"
type: docs
url: /tr/net/aspose.diagram.saving/pdfpermissions/
---
## PdfPermissions enumeration

PDF belgesi için kullanıcı izinlerini belirtir.

```csharp
[Flags]
public enum PdfPermissions
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| DisallowAll | `0` | PDF belgesi üzerindeki tüm işlemlere izin vermez. Bu varsayılan değerdir. |
| Printing | `4` | Belgeyi yazdırmaya izin verir. |
| ModifyContents | `8` | Belgenin içeriğini değiştirmeye izin verir. |
| ContentCopy | `10` | Belgeden metin ve grafik kopyalamaya veya başka yollarla çıkarmaya izin verir, erişilebilirlik amaçlı çıkarma dahil. |
| ModifyAnnotations | `20` | Metin açıklamaları eklemeye veya değiştirmeye izin verir. RC4 40-bit şifreleme kullanıldığında, bu seçenek aynı zamanda form alanlarını doldurmaya da izin verir. |
| FillIn | `100` | Formları doldurmaya ve belgeyi imzalamaya izin verir. RC4 40-bit şifreleme kullanıldığında, bu seçenek yok sayılır ve ModifyAnnotations ayarlandığında form doldurma her zaman izin verilir. |
| ContentCopyForAccessibility | `200` | Engelli kullanıcılar için erişilebilirliği desteklemek veya diğer amaçlarla metin ve grafik çıkarmaya izin verir. RC4 40-bit şifreleme kullanıldığında, bu seçenek yok sayılır ve ContentCopy ayarlandığında erişilebilirliğe izin verilir. |
| DocumentAssembly | `400` | Belgeyi birleştirmeye izin verir: sayfaları ekleme, döndürme veya silme ve yer imleri veya küçük resimler gibi gezinme öğeleri oluşturma. RC4 40-bit şifreleme kullanıldığında, bu seçenek yok sayılır ve ModifyContents ayarlandığında belge birleştirmeye izin verilir. |
| HighResolutionPrinting | `804` | Belgeyi mümkün olan en yüksek çözünürlükte yazdırmaya izin verir. RC4 40-bit şifreleme kullanıldığında, bu seçenek yok sayılır ve Printing ayarlandığında yüksek çözünürlüklü yazdırmaya izin verilir. |
| AllowAll | `FFFF` | PDF belgesi üzerindeki tüm işlemlere izin verir. |

### Ayrıca Bakınız

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


