---
title: "Kontrol"
second_title: "Aspose.Diagram untuk Java API Reference"
description: "Berisi elemen untuk koordinat x dan y dari setiap pegangan kontrol yang didefinisikan untuk sebuah bentuk serta elemen yang menentukan cara pegangan kontrol harus berperilaku."
type: docs
weight: 92
url: /id/java/com.aspose.diagram/control/
---

**Inheritance:**
java.lang.Object
```
public class Control
```

Berisi elemen untuk koordinat x dan y masing-masing pegangan kontrol yang didefinisikan untuk sebuah bentuk, serta elemen yang menentukan cara pegangan kontrol harus berperilaku.
## Konstruktor

| Konstruktor | Deskripsi |
| --- | --- |
| [Control()](#Control--) | Konstruktor. |
## Metode

| Metode | Deskripsi |
| --- | --- |
| [canGlue()](#canGlue--) | Menentukan apakah sebuah pegangan kontrol dapat ditempelkan ke bentuk lain. |
| [deepClone()](#deepClone--) | Membuat salinan dalam (deep copy) dari instance ini. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | Bendera yang menunjukkan apakah elemen telah dihapus secara lokal. |
| [getID()](#getID--) | ID unik elemen dalam elemen induknya. |
| [getIX()](#getIX--) | Indeks berbasis nol dari elemen dalam elemen induknya. |
| [getName()](#getName--) | Nama elemen. |
| [getNameU()](#getNameU--) | Nama universal elemen. |
| [getPrompt()](#getPrompt--) | Elemen prompt menentukan teks deskriptif yang muncul sebagai tooltip ketika penunjuk mouse dihentikan di atas pegangan kontrol sebuah bentuk. |
| [getX()](#getX--) | Koordinat x yang menunjukkan lokasi pegangan kontrol sebuah bentuk. |
| [getXCon()](#getXCon--) | Menentukan jenis perilaku yang ditunjukkan koordinat x dari pegangan kontrol setelah pegangan dipindahkan. |
| [getXDyn()](#getXDyn--) | Menentukan koordinat x untuk titik jangkar pegangan kontrol dalam koordinat lokal. |
| [getY()](#getY--) | Koordinat y yang menunjukkan lokasi pegangan kontrol sebuah bentuk. |
| [getYCon()](#getYCon--) | Menentukan jenis perilaku yang ditunjukkan koordinat x dari pegangan kontrol setelah pegangan dipindahkan. |
| [getYDyn()](#getYDyn--) | Menentukan koordinat y untuk titik jangkar pegangan kontrol dalam koordinat lokal. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCanGlue(BoolValue value)](#setCanGlue-com.aspose.diagram.BoolValue-) | Untuk deskripsi properti ini, silakan lihat [canGlue()](../../com.aspose.diagram/control\#canGlue--) |
| [setDel(int value)](#setDel-int-) | Untuk deskripsi properti ini, silakan lihat [getDel()](../../com.aspose.diagram/control\#getDel--) |
| [setID(int value)](#setID-int-) | Untuk deskripsi properti ini, silakan lihat [getID()](../../com.aspose.diagram/control\#getID--) |
| [setIX(int value)](#setIX-int-) | Untuk deskripsi properti ini, silakan lihat [getIX()](../../com.aspose.diagram/control\#getIX--) |
| [setName(String value)](#setName-java.lang.String-) | Untuk deskripsi properti ini, silakan lihat [getName()](../../com.aspose.diagram/control\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | Untuk deskripsi properti ini, silakan lihat [getNameU()](../../com.aspose.diagram/control\#getNameU--) |
| [setPrompt(Str2Value value)](#setPrompt-com.aspose.diagram.Str2Value-) | Untuk deskripsi properti ini, silakan lihat [getPrompt()](../../com.aspose.diagram/control\#getPrompt--) |
| [setX(DoubleValue value)](#setX-com.aspose.diagram.DoubleValue-) | Untuk deskripsi properti ini, silakan lihat [getX()](../../com.aspose.diagram/control\#getX--) |
| [setXCon(ConType value)](#setXCon-com.aspose.diagram.ConType-) | Untuk deskripsi properti ini, silakan lihat [getXCon()](../../com.aspose.diagram/control\#getXCon--) |
| [setXDyn(DoubleValue value)](#setXDyn-com.aspose.diagram.DoubleValue-) | Untuk deskripsi properti ini, silakan lihat [getXDyn()](../../com.aspose.diagram/control\#getXDyn--) |
| [setY(DoubleValue value)](#setY-com.aspose.diagram.DoubleValue-) | Untuk deskripsi properti ini, silakan lihat [getY()](../../com.aspose.diagram/control\#getY--) |
| [setYCon(ConType value)](#setYCon-com.aspose.diagram.ConType-) | Untuk deskripsi properti ini, silakan lihat [getYCon()](../../com.aspose.diagram/control\#getYCon--) |
| [setYDyn(DoubleValue value)](#setYDyn-com.aspose.diagram.DoubleValue-) | Untuk deskripsi properti ini, silakan lihat [getYDyn()](../../com.aspose.diagram/control\#getYDyn--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Control() {#Control--}
```
public Control()
```


Konstruktor.

### canGlue() {#canGlue--}
```
public BoolValue canGlue()
```


Menentukan apakah sebuah pegangan kontrol dapat ditempelkan ke bentuk lain.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Membuat salinan dalam (deep copy) dari instance ini.

**Returns:**
java.lang.Object -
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
### getDel() {#getDel--}
```
public int getDel()
```


Bendera yang menunjukkan apakah elemen telah dihapus secara lokal. Nilai 1 menunjukkan bahwa elemen dihapus secara lokal.

**Returns:**
int
### getID() {#getID--}
```
public int getID()
```


ID unik elemen dalam elemen induknya.

**Returns:**
int
### getIX() {#getIX--}
```
public int getIX()
```


Indeks berbasis nol dari elemen dalam elemen induknya.

**Returns:**
int
### getName() {#getName--}
```
public String getName()
```


Nama elemen.

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


Nama universal elemen.

**Returns:**
java.lang.String
### getPrompt() {#getPrompt--}
```
public Str2Value getPrompt()
```


Elemen prompt menentukan teks deskriptif yang muncul sebagai tooltip ketika penunjuk mouse dihentikan di atas pegangan kontrol sebuah bentuk.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getX() {#getX--}
```
public DoubleValue getX()
```


Koordinat x yang menunjukkan lokasi pegangan kontrol sebuah bentuk.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getXCon() {#getXCon--}
```
public ConType getXCon()
```


Menentukan jenis perilaku yang ditunjukkan koordinat x dari pegangan kontrol setelah pegangan dipindahkan.

**Returns:**
[ConType](../../com.aspose.diagram/contype)
### getXDyn() {#getXDyn--}
```
public DoubleValue getXDyn()
```


Menentukan koordinat x untuk titik jangkar pegangan kontrol dalam koordinat lokal. Titik jangkar digunakan untuk pengikatan karet selama dinamika.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getY() {#getY--}
```
public DoubleValue getY()
```


Koordinat y yang menunjukkan lokasi pegangan kontrol sebuah bentuk.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getYCon() {#getYCon--}
```
public ConType getYCon()
```


Menentukan jenis perilaku yang ditunjukkan koordinat x dari pegangan kontrol setelah pegangan dipindahkan.

**Returns:**
[ConType](../../com.aspose.diagram/contype)
### getYDyn() {#getYDyn--}
```
public DoubleValue getYDyn()
```


Menentukan koordinat y untuk titik jangkar pegangan kontrol dalam koordinat lokal. Titik jangkar digunakan untuk pengikatan karet selama dinamika.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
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




### setCanGlue(BoolValue value) {#setCanGlue-com.aspose.diagram.BoolValue-}
```
public void setCanGlue(BoolValue value)
```


Untuk deskripsi properti ini, silakan lihat [canGlue()](../../com.aspose.diagram/control\#canGlue--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Untuk deskripsi properti ini, silakan lihat [getDel()](../../com.aspose.diagram/control\#getDel--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


Untuk deskripsi properti ini, silakan lihat [getID()](../../com.aspose.diagram/control\#getID--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | int |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


Untuk deskripsi properti ini, silakan lihat [getIX()](../../com.aspose.diagram/control\#getIX--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Untuk deskripsi properti ini, silakan lihat [getName()](../../com.aspose.diagram/control\#getName--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Untuk deskripsi properti ini, silakan lihat [getNameU()](../../com.aspose.diagram/control\#getNameU--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | java.lang.String |  |

### setPrompt(Str2Value value) {#setPrompt-com.aspose.diagram.Str2Value-}
```
public void setPrompt(Str2Value value)
```


Untuk deskripsi properti ini, silakan lihat [getPrompt()](../../com.aspose.diagram/control\#getPrompt--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [Str2Value](../../com.aspose.diagram/str2value) |  |

### setX(DoubleValue value) {#setX-com.aspose.diagram.DoubleValue-}
```
public void setX(DoubleValue value)
```


Untuk deskripsi properti ini, silakan lihat [getX()](../../com.aspose.diagram/control\#getX--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setXCon(ConType value) {#setXCon-com.aspose.diagram.ConType-}
```
public void setXCon(ConType value)
```


Untuk deskripsi properti ini, silakan lihat [getXCon()](../../com.aspose.diagram/control\#getXCon--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [ConType](../../com.aspose.diagram/contype) |  |

### setXDyn(DoubleValue value) {#setXDyn-com.aspose.diagram.DoubleValue-}
```
public void setXDyn(DoubleValue value)
```


Untuk deskripsi properti ini, silakan lihat [getXDyn()](../../com.aspose.diagram/control\#getXDyn--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setY(DoubleValue value) {#setY-com.aspose.diagram.DoubleValue-}
```
public void setY(DoubleValue value)
```


Untuk deskripsi properti ini, silakan lihat [getY()](../../com.aspose.diagram/control\#getY--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setYCon(ConType value) {#setYCon-com.aspose.diagram.ConType-}
```
public void setYCon(ConType value)
```


Untuk deskripsi properti ini, silakan lihat [getYCon()](../../com.aspose.diagram/control\#getYCon--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [ConType](../../com.aspose.diagram/contype) |  |

### setYDyn(DoubleValue value) {#setYDyn-com.aspose.diagram.DoubleValue-}
```
public void setYDyn(DoubleValue value)
```


Untuk deskripsi properti ini, silakan lihat [getYDyn()](../../com.aspose.diagram/control\#getYDyn--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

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

