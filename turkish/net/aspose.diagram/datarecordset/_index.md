---
title: "Sınıf DataRecordSet"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.DataRecordSet sınıfı. Microsoft Visio'da bir veritabanından sorgulanan verileri depolar, yeniler ve ortaya çıkarır"
type: docs
url: /tr/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

Microsoft Visio'da bir veritabanından sorgulanan verileri depolar, biçimlendirir, yeniler ve dışa aktarır.

```csharp
public class DataRecordSet
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [DataRecordSet](datarecordset/)() | Yapıcı. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | ADO kayıt kümesi için ADO klasik XML şemasına uygun ve veri kayıt kümesindeki verileri tanımlayan XML içerir. |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | Kullanıcı arabiriminde gerçekleştirilen son başarılı otomatik bağlama eylemindeki şekil veri öğesiyle üst DataRecordset öğesindeki bir sütunu karşılaştıran bir kural tanımlar. |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | Visio tarafından oluşturulan ve veri-kayıt kümesi özelliklerine dayanan bir sağlama değeri. Bu özniteliği 0 olarak ayarlayın; Visio bu değeri çalışma zamanında yeniden hesaplar. |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | Veri kaynağından veri sorgulamak için kullanılan komut dizesi. |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | İlgili DataConnection nesnesi için bağlantı kimliği. XML veri kaynakları için mevcut değildir. |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | Bir veri kayıt kümesindeki tüm DataColumn öğelerini içerir. |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | Belge içinde benzersiz olan veri kayıt kümesi kimliği. |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | Veri kayıt kümesinin görüntü (veya "kullanıcı dostu") adı. |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | Sonraki kullanılabilir Visio satır kimliği. |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | Veri kayıt kümesine uygulanacak seçenekler. Olası değerler, aşağıdaki tabloda gösterilen bir veya daha fazla değerin herhangi bir kombinasyonu olabilir. |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | Veri kayıt kümesindeki bir veya daha fazla birincil anahtar sütununu tanımlar. |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | Veri kayıt kümesi yenilendikten sonra bir şekille ilişkili ve çakışma içinde olan bir satırı gösterir. RowID - Veri kayıt kümesi yenilendikten sonra bir şekille ilişkili ve çakışma içinde olan bir satırı gösterir. ShapeID - Çakışmada yer alan şeklin Shape ID'si. PageID - Çakışmada yer alan şeklin Page ID'si. |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Visio'nun veri kayıt kümesini otomatik olarak ne sıklıkta (dakika cinsinden) yenilediği. Bu değer 1 veya daha büyük olmalıdır. |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | Veri uzlaştırma kullanıcı arayüzünün devre dışı bırakılıp bırakılmayacağı. Kullanıcı arayüzünü (UI) devre dışı bırakmak için True (1). UI'yi etkinleştirmek için False (0). |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | Veri kayıt kümesi yenilendiğinde, veriyle ilişkili şekillerdeki şekil veri öğelerine yapılan kullanıcı değişikliklerinin üzerine yazılıp yazılmayacağı. |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | Şekiller kopyalandığında veya kesildiğinde şekil-veri bağlantılarının nasıl ele alındığını tanımlar. Hedef şekilde mevcut bağlantıları değiştirmek için 1. Hedef şekilde mevcut bağlantıları korumak için 0. Bu öznitelik yoksa, Visio kullanıcıya kopyalama veya kesme sırasında bağlantıların değiştirilip değiştirilmeyeceğini sorar. |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | Bir veri-kayıt kümesi satırını bir şekle eşler. RowID - Veri kayıt kümesi içinde benzersiz satır kimliği. ShapeID - RowID ile tanımlanan veri-kayıt kümesi satırına bağlı şeklin Shape ID'si. PageID - RowID ile tanımlanan veri-kayıt kümesi satırına bağlı şeklin Page ID'si. |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | Veri kayıt kümesindeki satırların sırasını birincil anahtar olarak kullanıp kullanmayacağı. Satır kimlikleri satır sırasına göre belirleniyorsa True (1). Satır kimlikleri veri kayıt kümesinin birincil anahtar sütun(lar)ındaki değerlere göre belirleniyorsa False (0). |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | DataRecordset'in son yenilendiği tarih ve saat. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | Bağlı (XML tabanlı olmayan) DataRecordset ile ilişkili sorgu dizesini yürütür ve sorgu tarafından döndürülen veri kaynağından yeni verilerle bağlanmış şekilleri günceller. |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | Bağlı (XML tabanlı olmayan) DataRecordset ile ilişkili sorgu dizesini yürütür ve sorgu tarafından döndürülen veri kaynağından yeni verilerle bağlanmış şekilleri günceller. |

### Ayrıca Bakınız

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


