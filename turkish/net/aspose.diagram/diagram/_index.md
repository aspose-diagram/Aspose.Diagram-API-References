---
title: "Sınıf Diyagramı"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Diagram sınıfı. Visio nesneleri hiyerarşisinin kök öğesi."
type: docs
url: /tr/net/aspose.diagram/diagram/
---
## Diagram class

Visio nesneleri hiyerarşisinin kök öğesi.

```csharp
public class Diagram : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Diagram](diagram/#constructor)() | Varsayılan yapıcı. |
| [Diagram](diagram/#constructor_1)(Stream) | Public class constructor, akıştan diyagramı yükler. |
| [Diagram](diagram/#constructor_4)(string) | Public class constructor, dosyadan diyagramı yükler. |
| [Diagram](diagram/#constructor_2)(Stream, LoadFileFormat) | Public class constructor, önceden tanımlı formatı kullanarak akıştan diyagramı yükler. |
| [Diagram](diagram/#constructor_3)(Stream, LoadOptions) | Public class constructor, önceden tanımlı dosya yükleme seçeneklerini kullanarak akıştan diyagramı yükler. |
| [Diagram](diagram/#constructor_5)(string, LoadFileFormat) | Public class constructor, önceden tanımlı formatı kullanarak dosyadan diyagramı yükler. |
| [Diagram](diagram/#constructor_6)(string, LoadOptions) | Public class constructor, önceden tanımlı dosya yükleme seçeneklerini kullanarak dosyadan diyagramı yükler. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [ActivePage](../../aspose.diagram/diagram/activepage/) { get; } | Etkin sayfayı belirtir. |
| [Buildnum](../../aspose.diagram/diagram/buildnum/) { get; set; } | Belgeyi oluşturmak için kullanılan Visio örneğinin yapı numarası. |
| [Colors](../../aspose.diagram/diagram/colors/) { get; } | Belgenin renk tablosunu içerir. Her belge, şekiller, metin ve katmanlar gibi nesnelere uygulanabilen 24 standart rengi listeleyen tek bir renk tablosuna sahiptir. |
| [DataConnections](../../aspose.diagram/diagram/dataconnections/) { get; } | Belge için DataConnection öğelerini içerir. |
| [DataRecordSets](../../aspose.diagram/diagram/datarecordsets/) { get; } | Bir Document nesnesiyle ilişkili DataRecordset nesnelerinin koleksiyonu. |
| [DocLangID](../../aspose.diagram/diagram/doclangid/) { get; set; } | Kullanıcının Microsoft Office 2010 Dil Tercihleri'nde belirttiği kullanıcı arabirimi dilinin benzersiz kimliği. |
| [DocumentProps](../../aspose.diagram/diagram/documentprops/) { get; } | Belgenin başlığı, yazarı vb. gibi belge özelliği öğelerini içerir. |
| [DocumentSettings](../../aspose.diagram/diagram/documentsettings/) { get; } | Belge ayarlarını belirten öğeleri içerir. |
| [DocumentSheet](../../aspose.diagram/diagram/documentsheet/) { get; } | Bir belgenin ShapeSheet yapısını belirtir. |
| [EmailRoutingData](../../aspose.diagram/diagram/emailroutingdata/) { get; set; } | Belge için MIME (Multipurpose Internet Mail Extensions) kodlu MAPI e-posta yönlendirme fişi içerir. |
| [EventItems](../../aspose.diagram/diagram/eventitems/) { get; } | Bir nesnenin yanıt vermesi gereken her olay için bir EventItem öğesi içerir. |
| [FontDirs](../../aspose.diagram/diagram/fontdirs/) { set; } | Yazı tipleri klasör yolunu gösterir. |
| [Fonts](../../aspose.diagram/diagram/fonts/) { get; } | Font öğelerinin bir koleksiyonunu içerir. |
| [HeaderFooter](../../aspose.diagram/diagram/headerfooter/) { get; } | Bir belgenin başlık ve altbilgi öğelerini içerir. |
| [InterruptMonitor](../../aspose.diagram/diagram/interruptmonitor/) { get; set; } | Kesinti izleyicisini alır ve ayarlar. |
| [Key](../../aspose.diagram/diagram/key/) { get; set; } | Belgenin Visio dışındaki bir yerde değiştirilip değiştirilmediğini gösterir. Mevcut ise, Visio dosyanın içeriğini tamamen test eder. Visio dışındaki bir yerde oluşturduğunuz dosyalar için atlayın. |
| [Masters](../../aspose.diagram/diagram/masters/) { get; } | Master nesnelerinin koleksiyonu. |
| [Metric](../../aspose.diagram/diagram/metric/) { get; set; } | Çizimde metrik birimleri kullanıp kullanmayacağını belirtir. Bu özelliği True (1) olarak ayarlarsanız metrik birimler kullanılır; False (0) olarak ayarlarsanız İngiliz birimleri kullanılır. |
| [Pages](../../aspose.diagram/diagram/pages/) { get; } | Page nesnelerinin koleksiyonu. |
| [RibbonX](../../aspose.diagram/diagram/ribbonx/) { get; set; } | Şeridi kullanıcı arabirimini özelleştirmek için belgeye geçirilen Ribbon XML dizesi. |
| [SolutionXMLs](../../aspose.diagram/diagram/solutionxmls/) { get; } | XML değeri. |
| [Start](../../aspose.diagram/diagram/start/) { get; set; } | Belgenin Visio dışındaki bir yerde değiştirilip değiştirilmediğini gösterir. Mevcut ise, Visio dosyanın içeriğini tamamen test eder. Visio dışındaki bir yerde oluşturduğunuz dosyalar için atlayın. |
| [StyleSheets](../../aspose.diagram/diagram/stylesheets/) { get; } | Stil Sayfası nesnelerinin koleksiyonu. |
| [UserCustomUI](../../aspose.diagram/diagram/usercustomui/) { get; set; } | Belgeye, Hızlı Erişim araç çubuğunu veya şeridi özelleştirmek için geçirilen Ribbon XML dizesi. |
| [Validation](../../aspose.diagram/diagram/validation/) { get; } | Belge için diyagram doğrulama bilgilerini depolar. |
| [VbaProject](../../aspose.diagram/diagram/vbaproject/) { get; } | VbaProject'i alır[`VbaProject`](./vbaproject/). |
| [VbProjectData](../../aspose.diagram/diagram/vbprojectdata/) { get; set; } | Microsoft Visual Basic for Applications proje verilerini MIME (Multipurpose Internet Mail Extensions) kodlu formatta içerir. |
| [Version](../../aspose.diagram/diagram/version/) { get; set; } | Visio örneğinin sürüm numarası. Microsoft Visio 2010 = 14. |
| [Windows](../../aspose.diagram/diagram/windows/) { get; } | Bir belge için Pencere öğelerini içerir. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster)(Diagram, string) | Kaynak diyagramdan, master'ın Adı veya NameU'su ile diyagrama ekler. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_1)(Stream, int) | Şablon akışından, master'ın kimliğiyle diyagrama ekler. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_2)(Stream, string) | Şablon akışından, master'ın Adı veya NameU'su ile diyagrama ekler. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_3)(string, int) | Şablon dosyasından, master'ın kimliğiyle diyagrama ekler. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_4)(string, string) | Şablon dosyasından, master'ın Adı veya NameU'su ile diyagrama ekler. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape)(Shape, string, int) | Ana şablon tarafından oluşturulan şekli belirli bir sayfaya ekler. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_2)(double, double, string, int) | Ana şablon tarafından oluşturulan şekli, tanımlı PinX ve PinY ile sayfaya ekler. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_1)(double, double, double, double, string, int) | Ana şablon tarafından oluşturulan şekli, tanımlı PinX, PinY, Genişlik ve Yükseklik ile sayfaya ekler. |
| [Combine](../../aspose.diagram/diagram/combine/)(Diagram) | Başka bir Diagram nesnesiyle birleştirir. |
| [CopyTheme](../../aspose.diagram/diagram/copytheme/)(Diagram) | Kaynak Diagram'dan Tema kopyalar. |
| [Dispose](../../aspose.diagram/diagram/dispose/)() | Uygulama tanımlı, yönetilmeyen kaynakların serbest bırakılması, salınması veya sıfırlanmasıyla ilgili görevleri yürütür. |
| [GetDefaultFontDir](../../aspose.diagram/diagram/getdefaultfontdir/)() | Varsayılan Yazı Tipleri klasör yolunu al |
| [GetUnusedStyles](../../aspose.diagram/diagram/getunusedstyles/)() | Kullanılmayan Stilleri al |
| [HasHiddenInfo](../../aspose.diagram/diagram/hashiddeninfo/)() | Bu diyagramın gizli bilgi içerip içermediğini gösterir. |
| [Layout](../../aspose.diagram/diagram/layout/)(LayoutOptions) | Diyagramın tüm sayfaları için şekilleri düzenler ve/veya bağlayıcıları yeniden yönlendirir. |
| [Print](../../aspose.diagram/diagram/print/#print)() | Tüm belgeyi varsayılan yazıcıya yazdırır. |
| [Print](../../aspose.diagram/diagram/print/#print_2)(PrinterSettings) |  |
| [Print](../../aspose.diagram/diagram/print/#print_1)(PrintSaveOptions) | Tüm belgeyi varsayılan yazıcıya yazdırır. |
| [Print](../../aspose.diagram/diagram/print/#print_6)(string) | Belgeyi belirtilen yazıcıya, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini kullanarak yazdırır. |
| [Print](../../aspose.diagram/diagram/print/#print_3)(PrinterSettings, PrintSaveOptions) |  |
| [Print](../../aspose.diagram/diagram/print/#print_4)(PrinterSettings, string) | Belgeyi belirtilen yazıcı ayarlarına göre, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini ve bir belge adını kullanarak yazdırır. |
| [Print](../../aspose.diagram/diagram/print/#print_7)(string, PrintSaveOptions) | Belgeyi belirtilen yazıcıya, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini kullanarak yazdırır. |
| [Print](../../aspose.diagram/diagram/print/#print_8)(string, string) | Belgeyi, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini ve bir belge adını kullanarak yazdırır. |
| [Print](../../aspose.diagram/diagram/print/#print_5)(PrinterSettings, string, PrintSaveOptions) | Belgeyi belirtilen yazıcı ayarlarına göre, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini ve bir belge adını kullanarak yazdırır. |
| [Print](../../aspose.diagram/diagram/print/#print_9)(string, string, PrintSaveOptions) | Belgeyi, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini ve bir belge adını kullanarak yazdırır. |
| [Refresh](../../aspose.diagram/diagram/refresh/)() | Diagram'daki tüm DataRecordSet için Refresh yöntemini çağırır. |
| [RemoveHiddenInformation](../../aspose.diagram/diagram/removehiddeninformation/)(int) | Kullanılmayan bilgileri kaldır |
| [RemoveMacro](../../aspose.diagram/diagram/removemacro/)() | Bu diyagramdan VBA/makroyu kaldırır. |
| [Save](../../aspose.diagram/diagram/save/#save)(Stream, SaveFileFormat) | Diyagram verilerini akışa kaydeder. |
| [Save](../../aspose.diagram/diagram/save/#save_1)(Stream, SaveOptions) | Belirtilen kaydetme seçeneklerini kullanarak diyagramı bir akışa kaydeder. |
| [Save](../../aspose.diagram/diagram/save/#save_2)(string, SaveFileFormat) | Diyagram verilerini dosyaya kaydeder. |
| [Save](../../aspose.diagram/diagram/save/#save_3)(string, SaveOptions) | Belirtilen kaydetme seçeneklerini kullanarak belgeyi bir dosyaya kaydeder. |
| static [Export](../../aspose.diagram/diagram/export/#export)(Stream, Stream) | Diyagramı vsd akışından vdw akış formatına dışa aktarır. Henüz uygulanmadı. |
| static [Export](../../aspose.diagram/diagram/export/#export_1)(Stream, string) | Diyagramı vsd akışından *.vdw dosya formatına dışa aktarır. Henüz uygulanmadı. |
| static [Export](../../aspose.diagram/diagram/export/#export_2)(string, Stream) | Diyagramı vsd dosyasından vdw akış formatına dışa aktarır. Henüz uygulanmadı. |
| static [Export](../../aspose.diagram/diagram/export/#export_3)(string, string) | Diyagramı vsd'den vdw formatına dışa aktarır. Henüz uygulanmadı. |

### Ayrıca Bakınız

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


