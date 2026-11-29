---
title: "DataRecordSet"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Microsoft Visio'da bir veritabanından sorgulanan verileri depolar, biçimlendirir, yeniler ve ortaya çıkar."
type: docs
weight: 118
url: /tr/java/com.aspose.diagram/datarecordset/
---

**Inheritance:**
java.lang.Object
```
public class DataRecordSet
```

Microsoft Visio'da bir veritabanından sorgulanan verileri depolar, biçimler, yeniler ve ortaya çıkarır.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [DataRecordSet()](#DataRecordSet--) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getADOData()](#getADOData--) | ADO kayıt kümesi için klasik ADO XML şemasına uyan ve veri kayıt kümesindeki verileri tanımlayan XML içerir. |
| [getAutoLinkComparison()](#getAutoLinkComparison--) | Kullanıcı arayüzünde gerçekleştirilen son başarılı otomatik bağlama eyleminden elde edilen şekil veri öğesiyle, üst DataRecordset öğesindeki bir sütunu karşılaştıran bir kural tanımlar. |
| [getChecksum()](#getChecksum--) | Visio tarafından oluşturulan ve veri-kayıt kümesi özelliklerine dayanan bir sağlama (checksum) değeri. |
| [getClass()](#getClass--) |  |
| [getCommand()](#getCommand--) | Veri kaynağından veri sorgulamak için kullanılan komut dizesi. |
| [getConnectionID()](#getConnectionID--) | İlgili DataConnection nesnesi için bağlantı kimliği. |
| [getDataColumns()](#getDataColumns--) | Bir veri kayıt kümesindeki tüm DataColumn öğelerini içerir. |
| [getID()](#getID--) | Belge içinde benzersiz olan veri kayıt kümesi kimliği. |
| [getName()](#getName--) | Veri kayıt kümesinin görüntüleme (veya "kullanıcı dostu") adı. |
| [getNextRowID()](#getNextRowID--) | Bir sonraki kullanılabilir Visio satır kimliği. |
| [getOptions()](#getOptions--) | Veri kayıt kümesine uygulanacak seçenekler. |
| [getPrimaryKeys()](#getPrimaryKeys--) | Veri kayıt kümesindeki bir veya daha fazla birincil anahtar sütununu tanımlar. |
| [getRefreshConflicts()](#getRefreshConflicts--) | Veri kayıt kümesi yenilendikten sonra bir şekille ilişkili ve çakışma yaşayan bir satırı gösterir. |
| [getRefreshInterval()](#getRefreshInterval--) | Visio'nun veri kayıt kümesini otomatik olarak ne sıklıkta (dakika cinsinden) yenilediği. |
| [getRefreshNoReconciliationUI()](#getRefreshNoReconciliationUI--) | Veri uzlaştırma kullanıcı arayüzünün devre dışı bırakılıp bırakılmayacağı. |
| [getRefreshOverwriteAll()](#getRefreshOverwriteAll--) | Veri kayıt kümesi yenilendiğinde, veriyle bağlantılı şekillerdeki şekil veri öğelerine yapılan kullanıcı değişikliklerinin üzerine yazılıp yazılmayacağı. |
| [getReplaceLinks()](#getReplaceLinks--) | Şekiller kopyalandığında veya kesildiğinde şekil-veri bağlantılarının nasıl ele alınacağını tanımlar. 1 hedef şekildeki mevcut bağlantıların yerine yenisini koyar. 0 hedef şekildeki mevcut bağlantıları korur. |
| [getRowMaps()](#getRowMaps--) | Bir veri-kayıt kümesi satırını bir şekle eşler. |
| [getRowOrder()](#getRowOrder--) | Veri kayıt kümesindeki satırların sırasının birincil anahtar olarak kullanılıp kullanılmayacağı. |
| [getTimeRefreshed()](#getTimeRefreshed--) | Veri kayıt kümesinin en son yenilendiği tarih ve saat. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refresh(int connectionType)](#refresh-int-) | Bağlı (XML dışı) DataRecordSet ile ilişkili sorgu dizesini çalıştırır ve sorgu tarafından döndürülen veri kaynağından yeni verilerle bağlantılı şekilleri günceller. |
| [setADOData(String value)](#setADOData-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getADOData()](../../com.aspose.diagram/datarecordset\#getADOData--) |
| [setChecksum(long value)](#setChecksum-long-) | Bu özelliğin açıklaması için lütfen \{@link DataRecordSet\#(getChecksum() & 0xFFFFFFFFL)\} |
| [setCommand(String value)](#setCommand-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getCommand()](../../com.aspose.diagram/datarecordset\#getCommand--) |
| [setConnectionID(long value)](#setConnectionID-long-) | Bu özelliğin açıklaması için lütfen \{@link DataRecordSet\#(getConnectionID() & 0xFFFFFFFFL)\} |
| [setID(long value)](#setID-long-) | Bu özelliğin açıklaması için lütfen \{@link DataRecordSet\#(getID() & 0xFFFFFFFFL)\} adresine bakın. |
| [setName(String value)](#setName-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/datarecordset\#getName--) adresine bakın. |
| [setNextRowID(long value)](#setNextRowID-long-) | Bu özelliğin açıklaması için lütfen \{@link DataRecordSet\#(getNextRowID() & 0xFFFFFFFFL)\} adresine bakın. |
| [setOptions(int value)](#setOptions-int-) | Bu özelliğin açıklaması için lütfen [getOptions()](../../com.aspose.diagram/datarecordset\#getOptions--) adresine bakın. |
| [setRefreshInterval(long value)](#setRefreshInterval-long-) | Bu özelliğin açıklaması için lütfen \{@link DataRecordSet\#(getRefreshInterval() & 0xFFFFFFFFL)\} adresine bakın. |
| [setRefreshNoReconciliationUI(int value)](#setRefreshNoReconciliationUI-int-) | Bu özelliğin açıklaması için lütfen [getRefreshNoReconciliationUI()](../../com.aspose.diagram/datarecordset\#getRefreshNoReconciliationUI--) adresine bakın. |
| [setRefreshOverwriteAll(int value)](#setRefreshOverwriteAll-int-) | Bu özelliğin açıklaması için lütfen [getRefreshOverwriteAll()](../../com.aspose.diagram/datarecordset\#getRefreshOverwriteAll--) adresine bakın. |
| [setReplaceLinks(int value)](#setReplaceLinks-int-) | Bu özelliğin açıklaması için lütfen [getReplaceLinks()](../../com.aspose.diagram/datarecordset\#getReplaceLinks--) adresine bakın. |
| [setRowOrder(int value)](#setRowOrder-int-) | Bu özelliğin açıklaması için lütfen [getRowOrder()](../../com.aspose.diagram/datarecordset\#getRowOrder--) adresine bakın. |
| [setTimeRefreshed(DateTime value)](#setTimeRefreshed-com.aspose.diagram.DateTime-) | Bu özelliğin açıklaması için lütfen [getTimeRefreshed()](../../com.aspose.diagram/datarecordset\#getTimeRefreshed--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DataRecordSet() {#DataRecordSet--}
```
public DataRecordSet()
```


Yapıcı.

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
### getADOData() {#getADOData--}
```
public String getADOData()
```


ADO kayıt kümesi için klasik ADO XML şemasına uyan ve veri kayıt kümesindeki verileri tanımlayan XML içerir.

**Returns:**
java.lang.String
### getAutoLinkComparison() {#getAutoLinkComparison--}
```
public AutoLinkComparison getAutoLinkComparison()
```


Kullanıcı arayüzünde gerçekleştirilen son başarılı otomatik bağlama eyleminden elde edilen şekil veri öğesiyle, üst DataRecordset öğesindeki bir sütunu karşılaştıran bir kural tanımlar.

**Returns:**
[AutoLinkComparison](../../com.aspose.diagram/autolinkcomparison)
### getChecksum() {#getChecksum--}
```
public long getChecksum()
```


Visio tarafından oluşturulan ve veri kayıt kümesi özelliklerine dayanan bir sağlama değeri. Bu özniteliği 0 olarak ayarlayın; Visio bu değeri çalışma zamanında yeniden hesaplar.

**Returns:**
long
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCommand() {#getCommand--}
```
public String getCommand()
```


Veri kaynağından veri sorgulamak için kullanılan komut dizesi.

**Returns:**
java.lang.String
### getConnectionID() {#getConnectionID--}
```
public long getConnectionID()
```


İlgili DataConnection nesnesi için bağlantı kimliği. XML veri kaynakları için mevcut değildir.

**Returns:**
long
### getDataColumns() {#getDataColumns--}
```
public DataColumnCollection getDataColumns()
```


Bir veri kayıt kümesindeki tüm DataColumn öğelerini içerir.

**Returns:**
[DataColumnCollection](../../com.aspose.diagram/datacolumncollection)
### getID() {#getID--}
```
public long getID()
```


Belge içinde benzersiz olan veri kayıt kümesi kimliği.

**Returns:**
long
### getName() {#getName--}
```
public String getName()
```


Veri kayıt kümesinin görüntüleme (veya "kullanıcı dostu") adı.

**Returns:**
java.lang.String
### getNextRowID() {#getNextRowID--}
```
public long getNextRowID()
```


Bir sonraki kullanılabilir Visio satır kimliği.

**Returns:**
long
### getOptions() {#getOptions--}
```
public int getOptions()
```


Veri kayıt kümesine uygulanacak seçenekler. Olası değerler, aşağıdaki tabloda gösterilenlerden bir veya daha fazlasının herhangi bir kombinasyonu olabilir.

**Returns:**
int
### getPrimaryKeys() {#getPrimaryKeys--}
```
public ArrayList<String> getPrimaryKeys()
```


Veri kayıt kümesindeki bir veya daha fazla birincil anahtar sütununu tanımlar.

**Returns:**
java.util.ArrayList<java.lang.String>
### getRefreshConflicts() {#getRefreshConflicts--}
```
public RowCollection getRefreshConflicts()
```


Veri kayıt kümesinin yenilenmesinden sonra bir şekille ilişkili ve çakışma içinde olan bir satırı gösterir. RowID - Veri kayıt kümesinin yenilenmesinden sonra bir şekille ilişkili ve çakışma içinde olan bir satırı gösterir. ShapeID - Çakışmada yer alan şeklin Şekil Kimliği. PageID - Çakışmada yer alan şeklin Sayfa Kimliği.

**Returns:**
[RowCollection](../../com.aspose.diagram/rowcollection)
### getRefreshInterval() {#getRefreshInterval--}
```
public long getRefreshInterval()
```


Visio'nun veri kayıt kümesini otomatik olarak ne sıklıkla (dakika cinsinden) yenilediği. Bu değer 1 veya daha büyük olmalıdır.

**Returns:**
long
### getRefreshNoReconciliationUI() {#getRefreshNoReconciliationUI--}
```
public int getRefreshNoReconciliationUI()
```


Veri uzlaştırma kullanıcı arayüzünün devre dışı bırakılıp bırakılmayacağı. Kullanıcı arayüzünü (UI) devre dışı bırakmak için True (1). UI'yi etkinleştirmek için False (0).

**Returns:**
int
### getRefreshOverwriteAll() {#getRefreshOverwriteAll--}
```
public int getRefreshOverwriteAll()
```


Veri kayıt kümesi yenilendiğinde, veriyle bağlantılı şekillerdeki şekil veri öğelerine yapılan kullanıcı değişikliklerinin üzerine yazılıp yazılmayacağı.

**Returns:**
int
### getReplaceLinks() {#getReplaceLinks--}
```
public int getReplaceLinks()
```


Şekiller kopyalandığında veya kesildiğinde şekil-veri bağlantılarının nasıl ele alındığını tanımlar. Hedef şekildeki mevcut bağlantıları değiştirmek için 1. Hedef şekildeki mevcut bağlantıları korumak için 0. Bu öznitelik yoksa, Visio kullanıcıya kopyalama veya kesme sırasında bağlantıların değiştirilip değiştirilmeyeceğini sorar.

**Returns:**
int
### getRowMaps() {#getRowMaps--}
```
public RowCollection getRowMaps()
```


Bir veri kayıt kümesi satırını bir şekle eşler. RowID - Veri kayıt kümesi içinde benzersiz olan satırın Satır Kimliği. ShapeID - RowID ile tanımlanan veri kayıt kümesi satırındaki veriye bağlı şeklin Şekil Kimliği. PageID - RowID ile tanımlanan veri kayıt kümesi satırındaki veriye bağlı şeklin Sayfa Kimliği.

**Returns:**
[RowCollection](../../com.aspose.diagram/rowcollection)
### getRowOrder() {#getRowOrder--}
```
public int getRowOrder()
```


Veri kayıt kümesindeki satırların sırasının birincil anahtar olarak kullanılıp kullanılmayacağı. Satır kimlikleri satır sırasına göre belirleniyorsa True (1). Satır kimlikleri veri kayıt kümesinin birincil anahtar sütun(lar)ındaki değerlere göre belirleniyorsa False (0).

**Returns:**
int
### getTimeRefreshed() {#getTimeRefreshed--}
```
public DateTime getTimeRefreshed()
```


Veri kayıt kümesinin en son yenilendiği tarih ve saat.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### refresh(int connectionType) {#refresh-int-}
```
public void refresh(int connectionType)
```


Bağlı (XML dışı) DataRecordSet ile ilişkili sorgu dizesini çalıştırır ve sorgu tarafından döndürülen veri kaynağından yeni verilerle bağlantılı şekilleri günceller.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| connectionType | int | Bağlantı için kullanılacak sağlayıcı türü Aspose.Diagram.Manipulation.DataConnectionType. |

### setADOData(String value) {#setADOData-java.lang.String-}
```
public void setADOData(String value)
```


Bu özelliğin açıklaması için lütfen [getADOData()](../../com.aspose.diagram/datarecordset\#getADOData--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setChecksum(long value) {#setChecksum-long-}
```
public void setChecksum(long value)
```


Bu özelliğin açıklaması için lütfen \{@link DataRecordSet\#(getChecksum() & 0xFFFFFFFFL)\}

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

### setCommand(String value) {#setCommand-java.lang.String-}
```
public void setCommand(String value)
```


Bu özelliğin açıklaması için lütfen [getCommand()](../../com.aspose.diagram/datarecordset\#getCommand--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setConnectionID(long value) {#setConnectionID-long-}
```
public void setConnectionID(long value)
```


Bu özelliğin açıklaması için lütfen \{@link DataRecordSet\#(getConnectionID() & 0xFFFFFFFFL)\}

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


Bu özelliğin açıklaması için lütfen \{@link DataRecordSet\#(getID() & 0xFFFFFFFFL)\} adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/datarecordset\#getName--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setNextRowID(long value) {#setNextRowID-long-}
```
public void setNextRowID(long value)
```


Bu özelliğin açıklaması için lütfen \{@link DataRecordSet\#(getNextRowID() & 0xFFFFFFFFL)\} adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

### setOptions(int value) {#setOptions-int-}
```
public void setOptions(int value)
```


Bu özelliğin açıklaması için lütfen [getOptions()](../../com.aspose.diagram/datarecordset\#getOptions--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setRefreshInterval(long value) {#setRefreshInterval-long-}
```
public void setRefreshInterval(long value)
```


Bu özelliğin açıklaması için lütfen \{@link DataRecordSet\#(getRefreshInterval() & 0xFFFFFFFFL)\} adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

### setRefreshNoReconciliationUI(int value) {#setRefreshNoReconciliationUI-int-}
```
public void setRefreshNoReconciliationUI(int value)
```


Bu özelliğin açıklaması için lütfen [getRefreshNoReconciliationUI()](../../com.aspose.diagram/datarecordset\#getRefreshNoReconciliationUI--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setRefreshOverwriteAll(int value) {#setRefreshOverwriteAll-int-}
```
public void setRefreshOverwriteAll(int value)
```


Bu özelliğin açıklaması için lütfen [getRefreshOverwriteAll()](../../com.aspose.diagram/datarecordset\#getRefreshOverwriteAll--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setReplaceLinks(int value) {#setReplaceLinks-int-}
```
public void setReplaceLinks(int value)
```


Bu özelliğin açıklaması için lütfen [getReplaceLinks()](../../com.aspose.diagram/datarecordset\#getReplaceLinks--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setRowOrder(int value) {#setRowOrder-int-}
```
public void setRowOrder(int value)
```


Bu özelliğin açıklaması için lütfen [getRowOrder()](../../com.aspose.diagram/datarecordset\#getRowOrder--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setTimeRefreshed(DateTime value) {#setTimeRefreshed-com.aspose.diagram.DateTime-}
```
public void setTimeRefreshed(DateTime value)
```


Bu özelliğin açıklaması için lütfen [getTimeRefreshed()](../../com.aspose.diagram/datarecordset\#getTimeRefreshed--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) |  |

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

