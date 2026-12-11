---
title: "LoadOptions"
second_title: "Aspose.Diagram untuk Java API Reference"
description: "Memungkinkan untuk menentukan opsi tambahan saat memuat diagram ke dalam objek Diagram."
type: docs
weight: 250
url: /id/java/com.aspose.diagram/loadoptions/
---

**Inheritance:**
java.lang.Object
```
public class LoadOptions
```

Memungkinkan untuk menentukan opsi tambahan saat memuat diagram ke dalam objek Diagram.
## Konstruktor

| Konstruktor | Deskripsi |
| --- | --- |
| [LoadOptions()](#LoadOptions--) | Menginisialisasi instance baru dari kelas ini dengan nilai default. |
| [LoadOptions(int format)](#LoadOptions-int-) | Menginisialisasi instance baru dari kelas ini dengan format yang ditentukan. |
## Metode

| Metode | Deskripsi |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontConfigs()](#getFontConfigs--) | konfigurasi font individual. |
| [getInterruptMonitor()](#getInterruptMonitor--) | monitor interupsi. |
| [getLoadFilter()](#getLoadFilter--) | Filter untuk menunjukkan cara memuat data. |
| [getLoadFormat()](#getLoadFormat--) | Menentukan format diagram yang akan dimuat. |
| [getLocale()](#getLocale--) | Locale yang digunakan untuk diagram pada saat file dimuat. |
| [getPages()](#getPages--) | Menentukan indeks halaman yang akan dimuat. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFontConfigs(IndividualFontConfigs value)](#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-) | Untuk deskripsi properti ini, silakan lihat [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--) |
| [setInterruptMonitor(AbstractInterruptMonitor value)](#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-) | Untuk deskripsi properti ini, silakan lihat [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--) |
| [setLoadFilter(LoadFilter value)](#setLoadFilter-com.aspose.diagram.LoadFilter-) | Untuk deskripsi properti ini, silakan lihat [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--) |
| [setLoadFormat(int value)](#setLoadFormat-int-) | Untuk deskripsi properti ini, silakan lihat [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--) |
| [setLocale(Locale value)](#setLocale-java.util.Locale-) | Untuk deskripsi properti ini, silakan lihat [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--) |
| [setPages(ArrayList value)](#setPages-java.util.ArrayList-) | Untuk deskripsi properti ini, silakan lihat [getPages()](../../com.aspose.diagram/loadoptions\#getPages--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LoadOptions() {#LoadOptions--}
```
public LoadOptions()
```


Menginisialisasi instance baru dari kelas ini dengan nilai default. Format file default ditetapkan sebagai Aspose.Diagram.LoadFileFormat.

### LoadOptions(int format) {#LoadOptions-int-}
```
public LoadOptions(int format)
```


Menginisialisasi instance baru dari kelas ini dengan format yang ditentukan.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| format | int | Aspose.Diagram.LoadFileFormat format file yang dimuat. |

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFontConfigs() {#getFontConfigs--}
```
public IndividualFontConfigs getFontConfigs()
```


konfigurasi font individual. Hanya berfungsi untuk [Diagram](../../com.aspose.diagram/diagram) yang menggunakan [LoadOptions](../../com.aspose.diagram/loadoptions) ini untuk memuat.

**Returns:**
[IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs)
### getInterruptMonitor() {#getInterruptMonitor--}
```
public AbstractInterruptMonitor getInterruptMonitor()
```


monitor interupsi.

**Returns:**
[AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor)
### getLoadFilter() {#getLoadFilter--}
```
public LoadFilter getLoadFilter()
```


Filter untuk menunjukkan cara memuat data.

**Returns:**
[LoadFilter](../../com.aspose.diagram/loadfilter)
### getLoadFormat() {#getLoadFormat--}
```
public int getLoadFormat()
```


Menentukan format diagram yang akan dimuat. Defaultnya adalah Aspose.Diagram.LoadFileFormat. Baca/tulis Aspose.Diagram.LoadFileFormat.

**Returns:**
int
### getLocale() {#getLocale--}
```
public Locale getLocale()
```


Locale yang digunakan untuk diagram pada saat file dimuat.

**Returns:**
java.util.Locale
### getPages() {#getPages--}
```
public ArrayList getPages()
```


Menentukan indeks halaman yang akan dimuat.

**Returns:**
java.util.ArrayList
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




### setFontConfigs(IndividualFontConfigs value) {#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-}
```
public void setFontConfigs(IndividualFontConfigs value)
```


Untuk deskripsi properti ini, silakan lihat [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs) |  |

### setInterruptMonitor(AbstractInterruptMonitor value) {#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-}
```
public void setInterruptMonitor(AbstractInterruptMonitor value)
```


Untuk deskripsi properti ini, silakan lihat [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor) |  |

### setLoadFilter(LoadFilter value) {#setLoadFilter-com.aspose.diagram.LoadFilter-}
```
public void setLoadFilter(LoadFilter value)
```


Untuk deskripsi properti ini, silakan lihat [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [LoadFilter](../../com.aspose.diagram/loadfilter) |  |

### setLoadFormat(int value) {#setLoadFormat-int-}
```
public void setLoadFormat(int value)
```


Untuk deskripsi properti ini, silakan lihat [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | int |  |

### setLocale(Locale value) {#setLocale-java.util.Locale-}
```
public void setLocale(Locale value)
```


Untuk deskripsi properti ini, silakan lihat [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | java.util.Locale |  |

### setPages(ArrayList value) {#setPages-java.util.ArrayList-}
```
public void setPages(ArrayList value)
```


Untuk deskripsi properti ini, silakan lihat [getPages()](../../com.aspose.diagram/loadoptions\#getPages--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | java.util.ArrayList |  |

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

