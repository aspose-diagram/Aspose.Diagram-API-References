---
title: "DataRecordSet"
second_title: "Aspose.Diagram untuk Java API Reference"
description: "Menyimpan format, menyegarkan, dan menampilkan data yang diquery dari basis data di Microsoft Visio."
type: docs
weight: 118
url: /id/java/com.aspose.diagram/datarecordset/
---

**Inheritance:**
java.lang.Object
```
public class DataRecordSet
```

Menyimpan, memformat, menyegarkan, dan menampilkan data yang diambil dari basis data di Microsoft Visio.
## Konstruktor

| Konstruktor | Deskripsi |
| --- | --- |
| [DataRecordSet()](#DataRecordSet--) | Konstruktor. |
## Metode

| Metode | Deskripsi |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getADOData()](#getADOData--) | Berisi XML yang sesuai dengan skema XML klasik ADO untuk recordset ADO dan yang menjelaskan data dalam data recordset. |
| [getAutoLinkComparison()](#getAutoLinkComparison--) | Mendefinisikan aturan yang membandingkan kolom dalam elemen DataRecordset induk dengan item data bentuk dari tindakan penautan otomatis terakhir yang berhasil dilakukan di antarmuka pengguna. |
| [getChecksum()](#getChecksum--) | Nilai checksum, dihasilkan oleh Visio, dan berdasarkan properti data-recordset. |
| [getClass()](#getClass--) |  |
| [getCommand()](#getCommand--) | String perintah yang digunakan untuk menanyakan data dari sumber data. |
| [getConnectionID()](#getConnectionID--) | ID koneksi untuk objek DataConnection yang terkait. |
| [getDataColumns()](#getDataColumns--) | Berisi semua elemen DataColumn dalam data recordset. |
| [getID()](#getID--) | ID data recordset, unik dalam dokumen. |
| [getName()](#getName--) | Nama tampilan (atau "friendly") dari data recordset. |
| [getNextRowID()](#getNextRowID--) | ID baris Visio berikutnya yang tersedia. |
| [getOptions()](#getOptions--) | Opsi yang diterapkan pada data recordset. |
| [getPrimaryKeys()](#getPrimaryKeys--) | Mengidentifikasi satu atau lebih kolom kunci utama dalam data recordset. |
| [getRefreshConflicts()](#getRefreshConflicts--) | Menunjukkan baris dalam data recordset yang terhubung ke shape yang berada dalam konflik setelah data recordset disegarkan. |
| [getRefreshInterval()](#getRefreshInterval--) | Seberapa sering (dalam menit) Visio menyegarkan data recordset secara otomatis. |
| [getRefreshNoReconciliationUI()](#getRefreshNoReconciliationUI--) | Apakah antarmuka pengguna data-reconciliation harus dinonaktifkan. |
| [getRefreshOverwriteAll()](#getRefreshOverwriteAll--) | Apakah menimpa perubahan pengguna pada item data shape dalam shape yang terhubung ke data ketika data recordset disegarkan. |
| [getReplaceLinks()](#getReplaceLinks--) | Mendefinisikan bagaimana tautan shape-data diperlakukan ketika shape disalin atau dipotong. 1 untuk mengganti tautan yang ada pada shape target. 0 untuk mempertahankan tautan yang ada pada shape target. |
| [getRowMaps()](#getRowMaps--) | Memetakan baris data-recordset ke sebuah shape. |
| [getRowOrder()](#getRowOrder--) | Apakah menggunakan urutan baris dalam data recordset sebagai kunci utama. |
| [getTimeRefreshed()](#getTimeRefreshed--) | Tanggal dan waktu data recordset terakhir disegarkan. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refresh(int connectionType)](#refresh-int-) | Menjalankan string query yang terkait dengan DataRecordset yang terhubung (berbasis non-XML) dan memperbarui shape yang terhubung dengan data baru dari sumber data yang dikembalikan oleh query. |
| [setADOData(String value)](#setADOData-java.lang.String-) | Untuk deskripsi properti ini, silakan lihat [getADOData()](../../com.aspose.diagram/datarecordset\#getADOData--) |
| [setChecksum(long value)](#setChecksum-long-) | Untuk deskripsi properti ini, silakan lihat \{@link DataRecordSet\#(getChecksum() & 0xFFFFFFFFL)\} |
| [setCommand(String value)](#setCommand-java.lang.String-) | Untuk deskripsi properti ini, silakan lihat [getCommand()](../../com.aspose.diagram/datarecordset\#getCommand--) |
| [setConnectionID(long value)](#setConnectionID-long-) | Untuk deskripsi properti ini, silakan lihat \{@link DataRecordSet\#(getConnectionID() & 0xFFFFFFFFL)\} |
| [setID(long value)](#setID-long-) | Untuk deskripsi properti ini, silakan lihat \{@link DataRecordSet\#(getID() & 0xFFFFFFFFL)\} |
| [setName(String value)](#setName-java.lang.String-) | Untuk deskripsi properti ini, silakan lihat [getName()](../../com.aspose.diagram/datarecordset\#getName--) |
| [setNextRowID(long value)](#setNextRowID-long-) | Untuk deskripsi properti ini, silakan lihat \{@link DataRecordSet\#(getNextRowID() & 0xFFFFFFFFL)\} |
| [setOptions(int value)](#setOptions-int-) | Untuk deskripsi properti ini, silakan lihat [getOptions()](../../com.aspose.diagram/datarecordset\#getOptions--) |
| [setRefreshInterval(long value)](#setRefreshInterval-long-) | Untuk deskripsi properti ini, silakan lihat \{@link DataRecordSet\#(getRefreshInterval() & 0xFFFFFFFFL)\} |
| [setRefreshNoReconciliationUI(int value)](#setRefreshNoReconciliationUI-int-) | Untuk deskripsi properti ini, silakan lihat [getRefreshNoReconciliationUI()](../../com.aspose.diagram/datarecordset\#getRefreshNoReconciliationUI--) |
| [setRefreshOverwriteAll(int value)](#setRefreshOverwriteAll-int-) | Untuk deskripsi properti ini, silakan lihat [getRefreshOverwriteAll()](../../com.aspose.diagram/datarecordset\#getRefreshOverwriteAll--) |
| [setReplaceLinks(int value)](#setReplaceLinks-int-) | Untuk deskripsi properti ini, silakan lihat [getReplaceLinks()](../../com.aspose.diagram/datarecordset\#getReplaceLinks--) |
| [setRowOrder(int value)](#setRowOrder-int-) | Untuk deskripsi properti ini, silakan lihat [getRowOrder()](../../com.aspose.diagram/datarecordset\#getRowOrder--) |
| [setTimeRefreshed(DateTime value)](#setTimeRefreshed-com.aspose.diagram.DateTime-) | Untuk deskripsi properti ini, silakan lihat [getTimeRefreshed()](../../com.aspose.diagram/datarecordset\#getTimeRefreshed--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DataRecordSet() {#DataRecordSet--}
```
public DataRecordSet()
```


Konstruktor.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getADOData() {#getADOData--}
```
public String getADOData()
```


Berisi XML yang sesuai dengan skema XML klasik ADO untuk recordset ADO dan yang menjelaskan data dalam data recordset.

**Returns:**
java.lang.String
### getAutoLinkComparison() {#getAutoLinkComparison--}
```
public AutoLinkComparison getAutoLinkComparison()
```


Mendefinisikan aturan yang membandingkan kolom dalam elemen DataRecordset induk dengan item data bentuk dari tindakan penautan otomatis terakhir yang berhasil dilakukan di antarmuka pengguna.

**Returns:**
[AutoLinkComparison](../../com.aspose.diagram/autolinkcomparison)
### getChecksum() {#getChecksum--}
```
public long getChecksum()
```


Nilai checksum, dihasilkan oleh Visio, dan berdasarkan properti data-recordset. Atur atribut ini menjadi 0; Visio menghitung ulang nilai ini saat runtime.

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


String perintah yang digunakan untuk menanyakan data dari sumber data.

**Returns:**
java.lang.String
### getConnectionID() {#getConnectionID--}
```
public long getConnectionID()
```


ID koneksi untuk objek DataConnection yang terkait. Tidak ada untuk sumber data XML.

**Returns:**
long
### getDataColumns() {#getDataColumns--}
```
public DataColumnCollection getDataColumns()
```


Berisi semua elemen DataColumn dalam data recordset.

**Returns:**
[DataColumnCollection](../../com.aspose.diagram/datacolumncollection)
### getID() {#getID--}
```
public long getID()
```


ID data recordset, unik dalam dokumen.

**Returns:**
long
### getName() {#getName--}
```
public String getName()
```


Nama tampilan (atau "friendly") dari data recordset.

**Returns:**
java.lang.String
### getNextRowID() {#getNextRowID--}
```
public long getNextRowID()
```


ID baris Visio berikutnya yang tersedia.

**Returns:**
long
### getOptions() {#getOptions--}
```
public int getOptions()
```


Opsi yang diterapkan pada data recordset. Nilai yang mungkin dapat berupa kombinasi satu atau lebih dari yang ditampilkan pada tabel berikut.

**Returns:**
int
### getPrimaryKeys() {#getPrimaryKeys--}
```
public ArrayList<String> getPrimaryKeys()
```


Mengidentifikasi satu atau lebih kolom kunci utama dalam data recordset.

**Returns:**
java.util.ArrayList<java.lang.String>
### getRefreshConflicts() {#getRefreshConflicts--}
```
public RowCollection getRefreshConflicts()
```


Menunjukkan baris dalam data recordset yang terhubung ke shape yang berada dalam konflik setelah data recordset disegarkan. RowID - Menunjukkan baris dalam data recordset yang terhubung ke shape yang berada dalam konflik setelah data recordset disegarkan. ShapeID - ID Shape dari shape yang terlibat dalam konflik. PageID - ID Halaman dari shape yang terlibat dalam konflik.

**Returns:**
[RowCollection](../../com.aspose.diagram/rowcollection)
### getRefreshInterval() {#getRefreshInterval--}
```
public long getRefreshInterval()
```


Seberapa sering (dalam menit) Visio menyegarkan data recordset secara otomatis. Nilai ini harus 1 atau lebih.

**Returns:**
long
### getRefreshNoReconciliationUI() {#getRefreshNoReconciliationUI--}
```
public int getRefreshNoReconciliationUI()
```


Apakah antarmuka pengguna data-reconciliation harus dinonaktifkan. True (1) untuk menonaktifkan antarmuka pengguna (UI). False (0) untuk mengaktifkan UI.

**Returns:**
int
### getRefreshOverwriteAll() {#getRefreshOverwriteAll--}
```
public int getRefreshOverwriteAll()
```


Apakah menimpa perubahan pengguna pada item data shape dalam shape yang terhubung ke data ketika data recordset disegarkan.

**Returns:**
int
### getReplaceLinks() {#getReplaceLinks--}
```
public int getReplaceLinks()
```


Mendefinisikan bagaimana tautan shape-data diperlakukan ketika shape disalin atau dipotong. 1 untuk mengganti tautan yang ada pada shape target. 0 untuk mempertahankan tautan yang ada pada shape target. Jika atribut ini tidak ada, Visio menanyakan kepada pengguna apakah akan mengganti tautan saat menyalin atau memotong.

**Returns:**
int
### getRowMaps() {#getRowMaps--}
```
public RowCollection getRowMaps()
```


Memetakan baris data-recordset ke sebuah shape. RowID - ID Baris dari baris, unik dalam data recordset. ShapeID - ID Shape dari shape yang terhubung ke data dalam baris data-recordset yang diidentifikasi oleh RowID. PageID - ID Halaman dari shape yang terhubung ke data dalam baris data-recordset yang diidentifikasi oleh RowID.

**Returns:**
[RowCollection](../../com.aspose.diagram/rowcollection)
### getRowOrder() {#getRowOrder--}
```
public int getRowOrder()
```


Apakah akan menggunakan urutan baris dalam data recordset sebagai kunci utama. True (1) jika ID baris ditentukan oleh urutan baris. False (0) jika ID baris ditentukan oleh nilai dalam kolom kunci utama data recordset.

**Returns:**
int
### getTimeRefreshed() {#getTimeRefreshed--}
```
public DateTime getTimeRefreshed()
```


Tanggal dan waktu data recordset terakhir disegarkan.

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


Menjalankan string query yang terkait dengan DataRecordset yang terhubung (berbasis non-XML) dan memperbarui shape yang terhubung dengan data baru dari sumber data yang dikembalikan oleh query.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| connectionType | int | Jenis penyedia yang akan digunakan untuk connectionAspose.Diagram.Manipulation.DataConnectionType. |

### setADOData(String value) {#setADOData-java.lang.String-}
```
public void setADOData(String value)
```


Untuk deskripsi properti ini, silakan lihat [getADOData()](../../com.aspose.diagram/datarecordset\#getADOData--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | java.lang.String |  |

### setChecksum(long value) {#setChecksum-long-}
```
public void setChecksum(long value)
```


Untuk deskripsi properti ini, silakan lihat \{@link DataRecordSet\#(getChecksum() & 0xFFFFFFFFL)\}

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | long |  |

### setCommand(String value) {#setCommand-java.lang.String-}
```
public void setCommand(String value)
```


Untuk deskripsi properti ini, silakan lihat [getCommand()](../../com.aspose.diagram/datarecordset\#getCommand--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | java.lang.String |  |

### setConnectionID(long value) {#setConnectionID-long-}
```
public void setConnectionID(long value)
```


Untuk deskripsi properti ini, silakan lihat \{@link DataRecordSet\#(getConnectionID() & 0xFFFFFFFFL)\}

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | long |  |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


Untuk deskripsi properti ini, silakan lihat \{@link DataRecordSet\#(getID() & 0xFFFFFFFFL)\}

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | long |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Untuk deskripsi properti ini, silakan lihat [getName()](../../com.aspose.diagram/datarecordset\#getName--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | java.lang.String |  |

### setNextRowID(long value) {#setNextRowID-long-}
```
public void setNextRowID(long value)
```


Untuk deskripsi properti ini, silakan lihat \{@link DataRecordSet\#(getNextRowID() & 0xFFFFFFFFL)\}

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | long |  |

### setOptions(int value) {#setOptions-int-}
```
public void setOptions(int value)
```


Untuk deskripsi properti ini, silakan lihat [getOptions()](../../com.aspose.diagram/datarecordset\#getOptions--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | int |  |

### setRefreshInterval(long value) {#setRefreshInterval-long-}
```
public void setRefreshInterval(long value)
```


Untuk deskripsi properti ini, silakan lihat \{@link DataRecordSet\#(getRefreshInterval() & 0xFFFFFFFFL)\}

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | long |  |

### setRefreshNoReconciliationUI(int value) {#setRefreshNoReconciliationUI-int-}
```
public void setRefreshNoReconciliationUI(int value)
```


Untuk deskripsi properti ini, silakan lihat [getRefreshNoReconciliationUI()](../../com.aspose.diagram/datarecordset\#getRefreshNoReconciliationUI--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | int |  |

### setRefreshOverwriteAll(int value) {#setRefreshOverwriteAll-int-}
```
public void setRefreshOverwriteAll(int value)
```


Untuk deskripsi properti ini, silakan lihat [getRefreshOverwriteAll()](../../com.aspose.diagram/datarecordset\#getRefreshOverwriteAll--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | int |  |

### setReplaceLinks(int value) {#setReplaceLinks-int-}
```
public void setReplaceLinks(int value)
```


Untuk deskripsi properti ini, silakan lihat [getReplaceLinks()](../../com.aspose.diagram/datarecordset\#getReplaceLinks--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | int |  |

### setRowOrder(int value) {#setRowOrder-int-}
```
public void setRowOrder(int value)
```


Untuk deskripsi properti ini, silakan lihat [getRowOrder()](../../com.aspose.diagram/datarecordset\#getRowOrder--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | int |  |

### setTimeRefreshed(DateTime value) {#setTimeRefreshed-com.aspose.diagram.DateTime-}
```
public void setTimeRefreshed(DateTime value)
```


Untuk deskripsi properti ini, silakan lihat [getTimeRefreshed()](../../com.aspose.diagram/datarecordset\#getTimeRefreshed--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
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
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

