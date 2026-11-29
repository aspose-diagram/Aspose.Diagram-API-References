---
title: "Diyagram"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Visio nesneleri hiyerarşisinin kök öğesi."
type: docs
weight: 122
url: /tr/java/com.aspose.diagram/diagram/
---

**Inheritance:**
java.lang.Object
```
public class Diagram
```

Visio nesneleri hiyerarşisinin kök öğesi.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Diagram()](#Diagram--) |  |
| [Diagram(String filename)](#Diagram-java.lang.String-) | Public class constructor, dosyadan diyagramı yükler. |
| [Diagram(InputStream stream)](#Diagram-java.io.InputStream-) | Public class constructor, akıştan diyagramı yükler. |
| [Diagram(InputStream stream, int format)](#Diagram-java.io.InputStream-int-) | Public class constructor, önceden tanımlı formatı kullanarak akıştan diyagramı yükler. |
| [Diagram(InputStream stream, LoadOptions options)](#Diagram-java.io.InputStream-com.aspose.diagram.LoadOptions-) | Public class constructor, önceden tanımlı dosya yükleme seçeneklerini kullanarak akıştan diyagramı yükler. |
| [Diagram(String filename, int format)](#Diagram-java.lang.String-int-) | Public class constructor, önceden tanımlı formatı kullanarak dosyadan diyagramı yükler. |
| [Diagram(String filename, LoadOptions options)](#Diagram-java.lang.String-com.aspose.diagram.LoadOptions-) | Public class constructor, önceden tanımlı dosya yükleme seçeneklerini kullanarak dosyadan diyagramı yükler. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [addMaster(Diagram srcDiagram, String masterName)](#addMaster-com.aspose.diagram.Diagram-java.lang.String-) | Kaynak diyagramdan, master'ın Name veya NameU'su ile diyagrama master ekler. |
| [addMaster(InputStream templateStream, int masterID)](#addMaster-java.io.InputStream-int-) | Şablon akışından, master'ın ID'si ile diyagrama master ekler. |
| [addMaster(InputStream templateStream, String masterName)](#addMaster-java.io.InputStream-java.lang.String-) | Şablon akışından, master'ın Name veya NameU'su ile diyagrama master ekler. |
| [addMaster(String templateFilePath, int masterID)](#addMaster-java.lang.String-int-) | Şablon dosyasından, master'ın ID'si ile diyagrama master ekler. |
| [addMaster(String templateFilePath, String masterName)](#addMaster-java.lang.String-java.lang.String-) | Şablon dosyasından, master'ın Name veya NameU'su ile diyagrama master ekler. |
| [addShape(Shape newShape, String masterName, int pageNumber)](#addShape-com.aspose.diagram.Shape-java.lang.String-int-) | Ana şablondan oluşturulan şekli belirli bir sayfaya ekler. |
| [addShape(double pinX, double pinY, double width, double height, String masterName, int pageNumber)](#addShape-double-double-double-double-java.lang.String-int-) | Tanımlı PinX, PinY, Genişlik ve Yükseklik ile sayfada ana şablondan oluşturulan şekli ekler. |
| [addShape(double pinX, double pinY, String masterName, int pageNumber)](#addShape-double-double-java.lang.String-int-) | Tanımlı PinX ve PinY ile sayfada ana şablondan oluşturulan şekli ekler. |
| [combine(Diagram secondDiagram)](#combine-com.aspose.diagram.Diagram-) | Başka bir Diagram nesnesiyle birleştirir. |
| [copyTheme(Diagram source)](#copyTheme-com.aspose.diagram.Diagram-) | Kaynak Diagram'dan Tema kopyalar. |
| [dispose()](#dispose--) | Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [export(InputStream inputVsd, InputStream outputVdw)](#export-java.io.InputStream-java.io.InputStream-) | Diyagramı vsd akışından vdw akış formatına dışa aktarır. |
| [export(InputStream inputVsd, String outputVdw)](#export-java.io.InputStream-java.lang.String-) | Diyagramı vsd akışından \*.vdw dosya formatına dışa aktarır. |
| [export(String inputVsd, InputStream outputVdw)](#export-java.lang.String-java.io.InputStream-) | Diyagramı vsd dosyasından vdw akış formatına dışa aktarır. |
| [export(String inputVsd, String outputVdw)](#export-java.lang.String-java.lang.String-) | Diyagramı vsd'den vdw formatına dışa aktarır. |
| [getActivePage()](#getActivePage--) | Etkin sayfayı belirtir. |
| [getBuildnum()](#getBuildnum--) | Belgeyi oluşturmak için kullanılan Visio örneğinin derleme numarası. |
| [getClass()](#getClass--) |  |
| [getColors()](#getColors--) | Belgenin renk tablosunu içerir |
| [getDataConnections()](#getDataConnections--) | Belge için DataConnection öğelerini içerir. |
| [getDataRecordSets()](#getDataRecordSets--) | Bir Document nesnesiyle ilişkili DataRecordset nesnelerinin koleksiyonu. |
| [getDefaultFontDir()](#getDefaultFontDir--) | Varsayılan Yazı Tipleri klasör yolunu al. |
| [getDocLangID()](#getDocLangID--) | Kullanıcının Microsoft Office 2010 Dil Tercihleri'nde belirttiği kullanıcı arayüzü dilinin benzersiz kimliği. |
| [getDocumentProps()](#getDocumentProps--) | Belgenin başlığı, yazarı vb. gibi belge özelliği öğelerini içerir. |
| [getDocumentSettings()](#getDocumentSettings--) | Belge ayarlarını belirten öğeleri içerir. |
| [getDocumentSheet()](#getDocumentSheet--) | Bir belgenin ShapeSheet yapısını belirtir. |
| [getEmailRoutingData()](#getEmailRoutingData--) | Belge için MIME (Multipurpose Internet Mail Extensions) kodlu MAPI e-posta yönlendirme fişi içerir. |
| [getEventItems()](#getEventItems--) | Bir nesnenin yanıt vermesi gereken her olay için bir EventItem öğesi içerir. |
| [getFonts()](#getFonts--) | Font öğelerinin bir koleksiyonunu içerir |
| [getHeaderFooter()](#getHeaderFooter--) | Bir belgenin üstbilgi ve altbilgi öğelerini içerir. |
| [getInterruptMonitor()](#getInterruptMonitor--) | kesinti izleyicisi. |
| [getKey()](#getKey--) | Belgenin Visio dışındaki bir yerde değiştirilip değiştirilmediğini gösterir. |
| [getMasters()](#getMasters--) | Master nesnelerinin koleksiyonu. |
| [getMetric()](#getMetric--) | Çizimde metrik birimlerin kullanılıp kullanılmayacağını belirtir. |
| [getPages()](#getPages--) | Page nesnelerinin koleksiyonu. |
| [getRibbonX()](#getRibbonX--) | Şeridi kullanıcı arayüzünü özelleştirmek için belgeye iletilen Ribbon XML dizesi. |
| [getSolutionXMLs()](#getSolutionXMLs--) | XML değeri. |
| [getStart()](#getStart--) | Belgenin Visio dışındaki bir yerde değiştirilip değiştirilmediğini gösterir. |
| [getStyleSheets()](#getStyleSheets--) | StyleSheet nesnelerinin koleksiyonu. |
| [getUnusedStyles()](#getUnusedStyles--) | Kullanılmayan Stilleri al |
| [getUserCustomUI()](#getUserCustomUI--) | Hızlı Erişim araç çubuğunu veya şeridi özelleştirmek için belgeye iletilen Ribbon XML dizesi. |
| [getValidation()](#getValidation--) | Belge için diyagram doğrulamasıyla ilgili bilgileri depolar. |
| [getVbProjectData()](#getVbProjectData--) | Microsoft Visual Basic for Applications proje verilerini MIME (Multipurpose Internet Mail Extensions) kodlu formatta içerir. |
| [getVbaProject()](#getVbaProject--) | Alır VbaProject[getVbaProject()](../../com.aspose.diagram/diagram\#getVbaProject--). |
| [getVersion()](#getVersion--) | Visio örneğinin sürüm numarası. |
| [getWindows()](#getWindows--) | Bir belge için Window öğelerini içerir. |
| [hasHiddenInfo()](#hasHiddenInfo--) | Bu diyagramın gizli bilgi içerip içermediğini gösterir. |
| [hashCode()](#hashCode--) |  |
| [layout(LayoutOptions options)](#layout-com.aspose.diagram.LayoutOptions-) | Diyagramın tüm sayfaları için şekilleri yerleştirir ve/veya bağlayıcıları yeniden yönlendirir. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [print(String printerName)](#print-java.lang.String-) | Belirtilen yazıcıya tüm belgeyi, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini kullanarak yazdır. |
| [print(String printerName, PrintSaveOptions options)](#print-java.lang.String-com.aspose.diagram.PrintSaveOptions-) | Belirtilen yazıcıya tüm belgeyi, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini kullanarak yazdır. |
| [print(String printerName, String documentName)](#print-java.lang.String-java.lang.String-) | Belgeyi, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini ve bir belge adını kullanarak yazdırır. |
| [print(String printerName, String documentName, PrintSaveOptions options)](#print-java.lang.String-java.lang.String-com.aspose.diagram.PrintSaveOptions-) | Belgeyi, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini ve bir belge adını kullanarak yazdırır. |
| [removeHiddenInformation(int item)](#removeHiddenInformation-int-) | Kullanılmayan bilgileri kaldır |
| [removeMacro()](#removeMacro--) | Bu diyagramdan VBA/makroyu kaldırır. |
| [save(OutputStream stream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.aspose.diagram.SaveOptions-) | Diyagramı akışa kaydet. |
| [save(OutputStream stream, int format)](#save-java.io.OutputStream-int-) | Diyagramı akışa kaydet. |
| [save(String filename, SaveOptions options)](#save-java.lang.String-com.aspose.diagram.SaveOptions-) | Belgeyi belirtilen kaydetme seçeneklerini kullanarak bir dosyaya kaydeder. |
| [save(String filename, int format)](#save-java.lang.String-int-) | Diyagram verilerini dosyaya kaydeder. |
| [setBuildnum(long value)](#setBuildnum-long-) | Bu özelliğin açıklaması için lütfen [getBuildnum()](../../com.aspose.diagram/diagram\#getBuildnum--) |
| [setDocLangID(int value)](#setDocLangID-int-) | Bu özelliğin açıklaması için lütfen [getDocLangID()](../../com.aspose.diagram/diagram\#getDocLangID--) |
| [setEmailRoutingData(byte[] value)](#setEmailRoutingData-byte---) | Bu özelliğin açıklaması için lütfen [getEmailRoutingData()](../../com.aspose.diagram/diagram\#getEmailRoutingData--) |
| [setFontDirs(String[] value)](#setFontDirs-java.lang.String---) | Fonts klasör yolunu gösterir. |
| [setInterruptMonitor(AbstractInterruptMonitor value)](#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-) | Bu özelliğin açıklaması için lütfen [getInterruptMonitor()](../../com.aspose.diagram/diagram\#getInterruptMonitor--) |
| [setKey(String value)](#setKey-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getKey()](../../com.aspose.diagram/diagram\#getKey--) |
| [setMetric(int value)](#setMetric-int-) | Bu özelliğin açıklaması için lütfen [getMetric()](../../com.aspose.diagram/diagram\#getMetric--) |
| [setRibbonX(String value)](#setRibbonX-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getRibbonX()](../../com.aspose.diagram/diagram\#getRibbonX--) |
| [setStart(long value)](#setStart-long-) | Bu özelliğin açıklaması için lütfen [getStart()](../../com.aspose.diagram/diagram\#getStart--) |
| [setUserCustomUI(String value)](#setUserCustomUI-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getUserCustomUI()](../../com.aspose.diagram/diagram\#getUserCustomUI--) |
| [setVbProjectData(byte[] value)](#setVbProjectData-byte---) | Bu özelliğin açıklaması için lütfen [getVbProjectData()](../../com.aspose.diagram/diagram\#getVbProjectData--) |
| [setVersion(String value)](#setVersion-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getVersion()](../../com.aspose.diagram/diagram\#getVersion--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Diagram() {#Diagram--}
```
public Diagram()
```


### Diagram(String filename) {#Diagram-java.lang.String-}
```
public Diagram(String filename)
```


Public class constructor, dosyadan diyagramı yükler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | java.lang.String | Dosya adı. |

### Diagram(InputStream stream) {#Diagram-java.io.InputStream-}
```
public Diagram(InputStream stream)
```


Public class constructor, akıştan diyagramı yükler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.InputStream | Veri akışı. |

### Diagram(InputStream stream, int format) {#Diagram-java.io.InputStream-int-}
```
public Diagram(InputStream stream, int format)
```


Public class constructor, önceden tanımlı formatı kullanarak akıştan diyagramı yükler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.InputStream | Veri akışı. |
| format | int | Veri Aspose.Diagram.LoadFileFormat. |

### Diagram(InputStream stream, LoadOptions options) {#Diagram-java.io.InputStream-com.aspose.diagram.LoadOptions-}
```
public Diagram(InputStream stream, LoadOptions options)
```


Public class constructor, önceden tanımlı dosya yükleme seçeneklerini kullanarak akıştan diyagramı yükler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.InputStream | Veri akışı. |
| options | [LoadOptions](../../com.aspose.diagram/loadoptions) | Veri [LoadOptions](../../com.aspose.diagram/loadoptions). |

### Diagram(String filename, int format) {#Diagram-java.lang.String-int-}
```
public Diagram(String filename, int format)
```


Public class constructor, önceden tanımlı formatı kullanarak dosyadan diyagramı yükler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | java.lang.String | Dosya adı. |
| format | int | Dosya biçimi. |

### Diagram(String filename, LoadOptions options) {#Diagram-java.lang.String-com.aspose.diagram.LoadOptions-}
```
public Diagram(String filename, LoadOptions options)
```


Public class constructor, önceden tanımlı dosya yükleme seçeneklerini kullanarak dosyadan diyagramı yükler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | java.lang.String | Dosya adı. |
| options | [LoadOptions](../../com.aspose.diagram/loadoptions) | Veri [LoadOptions](../../com.aspose.diagram/loadoptions). |

### addMaster(Diagram srcDiagram, String masterName) {#addMaster-com.aspose.diagram.Diagram-java.lang.String-}
```
public int addMaster(Diagram srcDiagram, String masterName)
```


Kaynak diyagramdan, master'ın Name veya NameU'su ile diyagrama master ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| srcDiagram | [Diagram](../../com.aspose.diagram/diagram) | kaynak diyagram. |
| masterName | java.lang.String | Ustanın Adı veya NameU. |

**Returns:**
int - Bu diyagramdaki ustalar koleksiyonunda ustanın benzersiz kimliği.
### addMaster(InputStream templateStream, int masterID) {#addMaster-java.io.InputStream-int-}
```
public int addMaster(InputStream templateStream, int masterID)
```


Şablon akışından, master'ın ID'si ile diyagrama master ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| templateStream | java.io.InputStream | şablon akışı. |
| masterID | int | Şablondaki masterlar koleksiyonunda masterın benzersiz kimliği. |

**Returns:**
int - Bu diyagramdaki ustalar koleksiyonunda ustanın benzersiz kimliği.
### addMaster(InputStream templateStream, String masterName) {#addMaster-java.io.InputStream-java.lang.String-}
```
public int addMaster(InputStream templateStream, String masterName)
```


Şablon akışından, master'ın Name veya NameU'su ile diyagrama master ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| templateStream | java.io.InputStream | şablon akışı. |
| masterName | java.lang.String | Ustanın Adı veya NameU. |

**Returns:**
int - Bu diyagramdaki ustalar koleksiyonunda ustanın benzersiz kimliği.
### addMaster(String templateFilePath, int masterID) {#addMaster-java.lang.String-int-}
```
public int addMaster(String templateFilePath, int masterID)
```


Şablon dosyasından, master'ın ID'si ile diyagrama master ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| templateFilePath | java.lang.String | Şablon dosyasının yolu (vdx, vst veya vsd formatında olabilir). |
| masterID | int | Şablondaki masterlar koleksiyonunda masterın benzersiz kimliği. |

**Returns:**
int - Bu diyagramdaki ustalar koleksiyonunda ustanın benzersiz kimliği.
### addMaster(String templateFilePath, String masterName) {#addMaster-java.lang.String-java.lang.String-}
```
public int addMaster(String templateFilePath, String masterName)
```


Şablon dosyasından, master'ın Name veya NameU'su ile diyagrama master ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| templateFilePath | java.lang.String | Şablon dosyasının yolu (vdx, vst veya vsd formatında olabilir). |
| masterName | java.lang.String | Ustanın Adı veya NameU. |

**Returns:**
int - Bu diyagramdaki ustalar koleksiyonunda ustanın benzersiz kimliği.
### addShape(Shape newShape, String masterName, int pageNumber) {#addShape-com.aspose.diagram.Shape-java.lang.String-int-}
```
public long addShape(Shape newShape, String masterName, int pageNumber)
```


Ana şablondan oluşturulan şekli belirli bir sayfaya ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| newShape | [Shape](../../com.aspose.diagram/shape) | Yeni şekil nesnesi[Shape](../../com.aspose.diagram/shape). |
| masterName | java.lang.String | Master'ın adı. |
| pageNumber | int | Sayfa indeksi. |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### addShape(double pinX, double pinY, double width, double height, String masterName, int pageNumber) {#addShape-double-double-double-double-java.lang.String-int-}
```
public long addShape(double pinX, double pinY, double width, double height, String masterName, int pageNumber)
```


Tanımlı PinX, PinY, Genişlik ve Yükseklik ile sayfada ana şablondan oluşturulan şekli ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Şeklin pininin (dönme merkezi) sayfaya göre x koordinatını belirtir. |
| pinY | double | Şeklin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| genişlik | double | Şeklin genişliğini inç cinsinden belirtir. |
| yükseklik | double | Şeklin yüksekliğini inç cinsinden belirtir. |
| masterName | java.lang.String | Master'ın adı. |
| pageNumber | int | Sayfa indeksi. |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### addShape(double pinX, double pinY, String masterName, int pageNumber) {#addShape-double-double-java.lang.String-int-}
```
public long addShape(double pinX, double pinY, String masterName, int pageNumber)
```


Tanımlı PinX ve PinY ile sayfada ana şablondan oluşturulan şekli ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Şeklin pininin (dönme merkezi) sayfaya göre x koordinatını belirtir. |
| pinY | double | Şeklin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| masterName | java.lang.String | Master'ın adı. |
| pageNumber | int | Sayfa indeksi. |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### combine(Diagram secondDiagram) {#combine-com.aspose.diagram.Diagram-}
```
public void combine(Diagram secondDiagram)
```


Başka bir Diagram nesnesiyle birleştirir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| secondDiagram | [Diagram](../../com.aspose.diagram/diagram) | Başka bir Diagram nesnesi. |

### copyTheme(Diagram source) {#copyTheme-com.aspose.diagram.Diagram-}
```
public void copyTheme(Diagram source)
```


Kaynak Diagram'dan Tema kopyalar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| source | [Diagram](../../com.aspose.diagram/diagram) | kaynak diyagram. |

### dispose() {#dispose--}
```
public void dispose()
```


Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### export(InputStream inputVsd, InputStream outputVdw) {#export-java.io.InputStream-java.io.InputStream-}
```
public static void export(InputStream inputVsd, InputStream outputVdw)
```


Diagramı vsd akışından vdw akış formatına dışa aktarır. Henüz uygulanmadı.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| inputVsd | java.io.InputStream | vsd akışı. |
| outputVdw | java.io.InputStream | vdw akışı. |

### export(InputStream inputVsd, String outputVdw) {#export-java.io.InputStream-java.lang.String-}
```
public static void export(InputStream inputVsd, String outputVdw)
```


Diagramı vsd akışından \*.vdw dosya formatına dışa aktarır. Henüz uygulanmadı.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| inputVsd | java.io.InputStream | \*.vsd dosya adı. |
| outputVdw | java.lang.String | vdw akışı. |

### export(String inputVsd, InputStream outputVdw) {#export-java.lang.String-java.io.InputStream-}
```
public static void export(String inputVsd, InputStream outputVdw)
```


Diagramı vsd dosyasından vdw akış formatına dışa aktarır. Henüz uygulanmadı.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| inputVsd | java.lang.String | \*.vsd dosya adı. |
| outputVdw | java.io.InputStream | vdw akışı. |

### export(String inputVsd, String outputVdw) {#export-java.lang.String-java.lang.String-}
```
public static void export(String inputVsd, String outputVdw)
```


Diagramı vsd'den vdw formatına dışa aktarır. Henüz uygulanmadı.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| inputVsd | java.lang.String | \*.vsd dosya adı. |
| outputVdw | java.lang.String | \*.vdw dosya adı. |

### getActivePage() {#getActivePage--}
```
public Page getActivePage()
```


Etkin sayfayı belirtir.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getBuildnum() {#getBuildnum--}
```
public long getBuildnum()
```


Belgeyi oluşturmak için kullanılan Visio örneğinin derleme numarası.

**Returns:**
long
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColors() {#getColors--}
```
public ColorEntryCollection getColors()
```


Belgenin renk tablosunu içerir. Her belge, şekiller, metin ve katmanlar gibi nesnelere uygulanabilen 24 standart rengi listeleyen tek bir renk tablosuna sahiptir.

**Returns:**
[ColorEntryCollection](../../com.aspose.diagram/colorentrycollection)
### getDataConnections() {#getDataConnections--}
```
public DataConnectionCollection getDataConnections()
```


Belge için DataConnection öğelerini içerir.

**Returns:**
[DataConnectionCollection](../../com.aspose.diagram/dataconnectioncollection)
### getDataRecordSets() {#getDataRecordSets--}
```
public DataRecordSetCollection getDataRecordSets()
```


Bir Document nesnesiyle ilişkili DataRecordset nesnelerinin koleksiyonu.

**Returns:**
[DataRecordSetCollection](../../com.aspose.diagram/datarecordsetcollection)
### getDefaultFontDir() {#getDefaultFontDir--}
```
public ArrayList getDefaultFontDir()
```


Varsayılan Yazı Tipleri klasör yolunu al.

**Returns:**
java.util.ArrayList
### getDocLangID() {#getDocLangID--}
```
public int getDocLangID()
```


Kullanıcının Microsoft Office 2010 Dil Tercihleri'nde belirttiği kullanıcı arayüzü dilinin benzersiz kimliği.

**Returns:**
int
### getDocumentProps() {#getDocumentProps--}
```
public DocumentProperties getDocumentProps()
```


Belgenin başlığı, yazarı vb. gibi belge özelliği öğelerini içerir.

**Returns:**
[DocumentProperties](../../com.aspose.diagram/documentproperties)
### getDocumentSettings() {#getDocumentSettings--}
```
public DocumentSettings getDocumentSettings()
```


Belge ayarlarını belirten öğeleri içerir.

**Returns:**
[DocumentSettings](../../com.aspose.diagram/documentsettings)
### getDocumentSheet() {#getDocumentSheet--}
```
public DocumentSheet getDocumentSheet()
```


Bir belgenin ShapeSheet yapısını belirtir.

**Returns:**
[DocumentSheet](../../com.aspose.diagram/documentsheet)
### getEmailRoutingData() {#getEmailRoutingData--}
```
public byte[] getEmailRoutingData()
```


Belge için MIME (Multipurpose Internet Mail Extensions) kodlu MAPI e-posta yönlendirme fişi içerir.

**Returns:**
byte[]
### getEventItems() {#getEventItems--}
```
public EventItemCollection getEventItems()
```


Bir nesnenin yanıt vermesi gereken her olay için bir EventItem öğesi içerir.

**Returns:**
[EventItemCollection](../../com.aspose.diagram/eventitemcollection)
### getFonts() {#getFonts--}
```
public FontCollection getFonts()
```


Font öğelerinin bir koleksiyonunu içerir

**Returns:**
[FontCollection](../../com.aspose.diagram/fontcollection)
### getHeaderFooter() {#getHeaderFooter--}
```
public HeaderFooter getHeaderFooter()
```


Bir belgenin üstbilgi ve altbilgi öğelerini içerir.

**Returns:**
[HeaderFooter](../../com.aspose.diagram/headerfooter)
### getInterruptMonitor() {#getInterruptMonitor--}
```
public AbstractInterruptMonitor getInterruptMonitor()
```


kesinti izleyicisi.

**Returns:**
[AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor)
### getKey() {#getKey--}
```
public String getKey()
```


Belgenin Visio dışındaki bir yerde değiştirilip değiştirilmediğini gösterir. Mevcut ise, Visio dosyanın içeriğini tamamen test eder. Visio dışındaki dosyalar için atlayın.

**Returns:**
java.lang.String
### getMasters() {#getMasters--}
```
public MasterCollection getMasters()
```


Master nesnelerinin koleksiyonu.

**Returns:**
[MasterCollection](../../com.aspose.diagram/mastercollection)
### getMetric() {#getMetric--}
```
public int getMetric()
```


Çizimde metrik birimlerin kullanılıp kullanılmayacağını belirler. Bu özelliği True (1) olarak ayarlarsanız metrik birimler kullanılır; False (0) olarak ayarlarsanız İngiliz birimleri kullanılır.

**Returns:**
int
### getPages() {#getPages--}
```
public PageCollection getPages()
```


Page nesnelerinin koleksiyonu.

**Returns:**
[PageCollection](../../com.aspose.diagram/pagecollection)
### getRibbonX() {#getRibbonX--}
```
public String getRibbonX()
```


Şeridi kullanıcı arayüzünü özelleştirmek için belgeye iletilen Ribbon XML dizesi.

**Returns:**
java.lang.String
### getSolutionXMLs() {#getSolutionXMLs--}
```
public SolutionXMLCollection getSolutionXMLs()
```


XML değeri.

**Returns:**
[SolutionXMLCollection](../../com.aspose.diagram/solutionxmlcollection)
### getStart() {#getStart--}
```
public long getStart()
```


Belgenin Visio dışındaki bir yerde değiştirilip değiştirilmediğini gösterir. Mevcut ise, Visio dosyanın içeriğini tamamen test eder. Visio dışındaki dosyalar için atlayın.

**Returns:**
long
### getStyleSheets() {#getStyleSheets--}
```
public StyleSheetCollection getStyleSheets()
```


StyleSheet nesnelerinin koleksiyonu.

**Returns:**
[StyleSheetCollection](../../com.aspose.diagram/stylesheetcollection)
### getUnusedStyles() {#getUnusedStyles--}
```
public StyleSheetCollection getUnusedStyles()
```


Kullanılmayan Stilleri al

**Returns:**
[StyleSheetCollection](../../com.aspose.diagram/stylesheetcollection)
### getUserCustomUI() {#getUserCustomUI--}
```
public String getUserCustomUI()
```


Hızlı Erişim araç çubuğunu veya şeridi özelleştirmek için belgeye iletilen Ribbon XML dizesi.

**Returns:**
java.lang.String
### getValidation() {#getValidation--}
```
public Validation getValidation()
```


Belge için diyagram doğrulamasıyla ilgili bilgileri depolar.

**Returns:**
[Validation](../../com.aspose.diagram/validation)
### getVbProjectData() {#getVbProjectData--}
```
public byte[] getVbProjectData()
```


Microsoft Visual Basic for Applications proje verilerini MIME (Multipurpose Internet Mail Extensions) kodlu formatta içerir.

**Returns:**
byte[]
### getVbaProject() {#getVbaProject--}
```
public VbaProject getVbaProject()
```


Alır VbaProject[getVbaProject()](../../com.aspose.diagram/diagram\#getVbaProject--).

**Returns:**
[VbaProject](../../com.aspose.diagram/vbaproject)
### getVersion() {#getVersion--}
```
public String getVersion()
```


Visio örneğinin sürüm numarası. Microsoft Visio 2010 = 14.

**Returns:**
java.lang.String
### getWindows() {#getWindows--}
```
public WindowCollection getWindows()
```


Bir belge için Window öğelerini içerir.

**Returns:**
[WindowCollection](../../com.aspose.diagram/windowcollection)
### hasHiddenInfo() {#hasHiddenInfo--}
```
public boolean hasHiddenInfo()
```


Bu diyagramın gizli bilgi içerip içermediğini gösterir.

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### layout(LayoutOptions options) {#layout-com.aspose.diagram.LayoutOptions-}
```
public void layout(LayoutOptions options)
```


Diyagramın tüm sayfaları için şekilleri yerleştirir ve/veya bağlayıcıları yeniden yönlendirir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| options | [LayoutOptions](../../com.aspose.diagram/layoutoptions) | Düzen seçeneklerini yapılandırmak için [LayoutOptions](../../com.aspose.diagram/layoutoptions) kullanın. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### print(String printerName) {#print-java.lang.String-}
```
public void print(String printerName)
```


Belgenin tamamını belirtilen yazıcıya, standart (kullanıcı arayüzü olmayan) yazdırma denetleyicisini kullanarak yazdırır. printerName null veya boş ise varsayılan yazıcı kullanılacaktır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| printerName | java.lang.String | Yazıcının adı. Null olabilir. |

### print(String printerName, PrintSaveOptions options) {#print-java.lang.String-com.aspose.diagram.PrintSaveOptions-}
```
public void print(String printerName, PrintSaveOptions options)
```


Belgenin tamamını belirtilen yazıcıya, standart (kullanıcı arayüzü olmayan) yazdırma denetleyicisini kullanarak yazdırır. printerName null veya boş ise varsayılan yazıcı kullanılacaktır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| printerName | java.lang.String | Yazıcının adı. Null olabilir. |
| options | [PrintSaveOptions](../../com.aspose.diagram/printsaveoptions) | Yazdırma seçenekleri. |

### print(String printerName, String documentName) {#print-java.lang.String-java.lang.String-}
```
public void print(String printerName, String documentName)
```


Belgeyi, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini ve bir belge adını kullanarak yazdırır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| printerName | java.lang.String | Yazıcının adı. Null olabilir. |
| documentName | java.lang.String | Belgeyi yazdırırken (örneğin, bir yazdırma durumu ileti kutusunda veya yazıcı kuyruğunda) görüntülenecek belge adı. |

### print(String printerName, String documentName, PrintSaveOptions options) {#print-java.lang.String-java.lang.String-com.aspose.diagram.PrintSaveOptions-}
```
public void print(String printerName, String documentName, PrintSaveOptions options)
```


Belgeyi, standart (kullanıcı arayüzü olmadan) yazdırma denetleyicisini ve bir belge adını kullanarak yazdırır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| printerName | java.lang.String | Yazıcının adı. Null olabilir. |
| documentName | java.lang.String | Belgeyi yazdırırken (örneğin, bir yazdırma durumu ileti kutusunda veya yazıcı kuyruğunda) görüntülenecek belge adı. |
| options | [PrintSaveOptions](../../com.aspose.diagram/printsaveoptions) | Yazdırma seçenekleri. |

### removeHiddenInformation(int item) {#removeHiddenInformation-int-}
```
public void removeHiddenInformation(int item)
```


Kullanılmayan bilgileri kaldır

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| öğe | int | RemoveHiddenInfoItem. |

### removeMacro() {#removeMacro--}
```
public void removeMacro()
```


Bu diyagramdan VBA/makroyu kaldırır.

### save(OutputStream stream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.aspose.diagram.SaveOptions-}
```
public void save(OutputStream stream, SaveOptions saveOptions)
```


Diyagramı akışa kaydet.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.OutputStream | Dosya akışı. |
| saveOptions | [SaveOptions](../../com.aspose.diagram/saveoptions) | Kaydetme seçenekleri. |

### save(OutputStream stream, int format) {#save-java.io.OutputStream-int-}
```
public void save(OutputStream stream, int format)
```


Diyagramı akışa kaydet.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.OutputStream | Dosya akışı. |
| format | int |  |

### save(String filename, SaveOptions options) {#save-java.lang.String-com.aspose.diagram.SaveOptions-}
```
public void save(String filename, SaveOptions options)
```


Belgeyi belirtilen kaydetme seçeneklerini kullanarak bir dosyaya kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | java.lang.String | Dosya adı. |
| options | [SaveOptions](../../com.aspose.diagram/saveoptions) | [SaveOptions](../../com.aspose.diagram/saveoptions) diagram kaydetme seçenekleri. |

### save(String filename, int format) {#save-java.lang.String-int-}
```
public void save(String filename, int format)
```


Diyagram verilerini dosyaya kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | java.lang.String | Dosya adı. |
| format | int | Aspose.Diagram.SaveFileFormat kaydetme dosya formatı. |

### setBuildnum(long value) {#setBuildnum-long-}
```
public void setBuildnum(long value)
```


Bu özelliğin açıklaması için lütfen [getBuildnum()](../../com.aspose.diagram/diagram\#getBuildnum--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

### setDocLangID(int value) {#setDocLangID-int-}
```
public void setDocLangID(int value)
```


Bu özelliğin açıklaması için lütfen [getDocLangID()](../../com.aspose.diagram/diagram\#getDocLangID--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setEmailRoutingData(byte[] value) {#setEmailRoutingData-byte---}
```
public void setEmailRoutingData(byte[] value)
```


Bu özelliğin açıklaması için lütfen [getEmailRoutingData()](../../com.aspose.diagram/diagram\#getEmailRoutingData--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | byte[] |  |

### setFontDirs(String[] value) {#setFontDirs-java.lang.String---}
```
public void setFontDirs(String[] value)
```


Fonts klasör yolunu gösterir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String[] |  |

### setInterruptMonitor(AbstractInterruptMonitor value) {#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-}
```
public void setInterruptMonitor(AbstractInterruptMonitor value)
```


Bu özelliğin açıklaması için lütfen [getInterruptMonitor()](../../com.aspose.diagram/diagram\#getInterruptMonitor--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor) |  |

### setKey(String value) {#setKey-java.lang.String-}
```
public void setKey(String value)
```


Bu özelliğin açıklaması için lütfen [getKey()](../../com.aspose.diagram/diagram\#getKey--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setMetric(int value) {#setMetric-int-}
```
public void setMetric(int value)
```


Bu özelliğin açıklaması için lütfen [getMetric()](../../com.aspose.diagram/diagram\#getMetric--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setRibbonX(String value) {#setRibbonX-java.lang.String-}
```
public void setRibbonX(String value)
```


Bu özelliğin açıklaması için lütfen [getRibbonX()](../../com.aspose.diagram/diagram\#getRibbonX--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setStart(long value) {#setStart-long-}
```
public void setStart(long value)
```


Bu özelliğin açıklaması için lütfen [getStart()](../../com.aspose.diagram/diagram\#getStart--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

### setUserCustomUI(String value) {#setUserCustomUI-java.lang.String-}
```
public void setUserCustomUI(String value)
```


Bu özelliğin açıklaması için lütfen [getUserCustomUI()](../../com.aspose.diagram/diagram\#getUserCustomUI--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setVbProjectData(byte[] value) {#setVbProjectData-byte---}
```
public void setVbProjectData(byte[] value)
```


Bu özelliğin açıklaması için lütfen [getVbProjectData()](../../com.aspose.diagram/diagram\#getVbProjectData--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | byte[] |  |

### setVersion(String value) {#setVersion-java.lang.String-}
```
public void setVersion(String value)
```


Bu özelliğin açıklaması için lütfen [getVersion()](../../com.aspose.diagram/diagram\#getVersion--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

