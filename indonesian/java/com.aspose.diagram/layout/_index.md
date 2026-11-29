---
title: "Tata Letak"
second_title: "Aspose.Diagram untuk Java API Reference"
description: "Berisi elemen yang mengontrol penempatan bentuk dan pengaturan routing konektor."
type: docs
weight: 225
url: /id/java/com.aspose.diagram/layout/
---

**Inheritance:**
java.lang.Object
```
public class Layout
```

Berisi elemen yang mengontrol penempatan bentuk dan pengaturan routing konektor.
## Metode

| Metode | Deskripsi |
| --- | --- |
| [deepClone()](#deepClone--) | Membuat salinan dalam (deep copy) dari instance ini. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getConFixedCode()](#getConFixedCode--) | Menentukan kapan konektor mengalihkan rute. |
| [getConLineJumpCode()](#getConLineJumpCode--) | Menentukan apakah sebuah konektor melompat ketika dua konektor saling bersilangan, |
| [getConLineJumpDirX()](#getConLineJumpDirX--) | Menentukan arah lompatan garis untuk lompatan garis yang terjadi pada segmen horizontal dari konektor dinamis. |
| [getConLineJumpDirY()](#getConLineJumpDirY--) | Menentukan arah lompatan garis untuk lompatan garis yang terjadi pada segmen vertikal dari konektor dinamis. |
| [getConLineJumpStyle()](#getConLineJumpStyle--) | Menentukan gaya lompatan garis untuk lompatan garis pada konektor dinamis. |
| [getConLineRouteExt()](#getConLineRouteExt--) | Menentukan tampilan konektor. |
| [getDel()](#getDel--) | Bendera yang menunjukkan apakah elemen telah dihapus secara lokal. |
| [getDisplayLevel()](#getDisplayLevel--) | Menentukan pita tingkat tampilan (rentang relatif pengelompokan urutan-Z) untuk bentuk. |
| [getRelationships()](#getRelationships--) | Menyimpan hubungan antara kontainer, daftar, penjelasan, dan bentuk. |
| [getShapeFixedCode()](#getShapeFixedCode--) | Menentukan perilaku penempatan untuk bentuk yang dapat ditempatkan. |
| [getShapePermeablePlace()](#getShapePermeablePlace--) | Menentukan apakah bentuk yang dapat ditempatkan dapat diletakkan di atas sebuah bentuk ketika pengguna memilih Lay Out Shapes (menu Shapes). |
| [getShapePermeableX()](#getShapePermeableX--) | Menentukan apakah konektor dapat merutekan secara horizontal melalui bentuk. |
| [getShapePermeableY()](#getShapePermeableY--) | Menentukan apakah konektor dapat merutekan secara vertikal melalui bentuk. |
| [getShapePlaceFlip()](#getShapePlaceFlip--) | Menentukan bagaimana bentuk yang dapat ditempatkan dibalik dan/atau diputar pada halaman ketika pengguna memilih Lay Out Shapes (menu Shapes). |
| [getShapePlaceStyle()](#getShapePlaceStyle--) | Menentukan gaya penempatan untuk anak-anak. |
| [getShapePlowCode()](#getShapePlowCode--) | Menentukan apakah bentuk yang dapat ditempatkan bergerak menjauh ketika Anda menyeret bentuk lain yang dapat ditempatkan dekat dengan bentuk tersebut pada halaman gambar. |
| [getShapeRouteStyle()](#getShapeRouteStyle--) | Menentukan gaya routing dan arah untuk konektor pada halaman gambar. |
| [getShapeSplit()](#getShapeSplit--) | Menentukan apakah bentuk ini dapat memisahkan bentuk-bentuk yang dapat dipisah. |
| [getShapeSplittable()](#getShapeSplittable--) | Menentukan apakah bentuk 1-D ini dapat dipisah. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Untuk deskripsi properti ini, silakan lihat [getDel()](../../com.aspose.diagram/layout\#getDel--) |
| [setShapePlaceStyle(ShapePlaceStyle value)](#setShapePlaceStyle-com.aspose.diagram.ShapePlaceStyle-) | Untuk deskripsi properti ini, silakan lihat [getShapePlaceStyle()](../../com.aspose.diagram/layout\#getShapePlaceStyle--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getConFixedCode() {#getConFixedCode--}
```
public ConFixedCode getConFixedCode()
```


Menentukan kapan konektor mengalihkan rute.

**Returns:**
[ConFixedCode](../../com.aspose.diagram/confixedcode)
### getConLineJumpCode() {#getConLineJumpCode--}
```
public ConLineJumpCode getConLineJumpCode()
```


Menentukan apakah sebuah konektor melompat ketika dua konektor saling bersilangan,

**Returns:**
[ConLineJumpCode](../../com.aspose.diagram/conlinejumpcode)
### getConLineJumpDirX() {#getConLineJumpDirX--}
```
public ConLineJumpDirX getConLineJumpDirX()
```


Menentukan arah lompatan garis untuk lompatan garis yang terjadi pada segmen horizontal dari konektor dinamis.

**Returns:**
[ConLineJumpDirX](../../com.aspose.diagram/conlinejumpdirx)
### getConLineJumpDirY() {#getConLineJumpDirY--}
```
public ConLineJumpDirY getConLineJumpDirY()
```


Menentukan arah lompatan garis untuk lompatan garis yang terjadi pada segmen vertikal dari konektor dinamis.

**Returns:**
[ConLineJumpDirY](../../com.aspose.diagram/conlinejumpdiry)
### getConLineJumpStyle() {#getConLineJumpStyle--}
```
public ConLineJumpStyle getConLineJumpStyle()
```


Menentukan gaya lompatan garis untuk lompatan garis pada konektor dinamis.

**Returns:**
[ConLineJumpStyle](../../com.aspose.diagram/conlinejumpstyle)
### getConLineRouteExt() {#getConLineRouteExt--}
```
public ConLineRouteExt getConLineRouteExt()
```


Menentukan tampilan konektor.

**Returns:**
[ConLineRouteExt](../../com.aspose.diagram/conlinerouteext)
### getDel() {#getDel--}
```
public int getDel()
```


Bendera yang menunjukkan apakah elemen telah dihapus secara lokal. Nilai 1 menunjukkan bahwa elemen dihapus secara lokal.

**Returns:**
int
### getDisplayLevel() {#getDisplayLevel--}
```
public IntValue getDisplayLevel()
```


Menentukan pita tingkat tampilan (rentang relatif pengelompokan urutan-Z) untuk bentuk.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getRelationships() {#getRelationships--}
```
public BoolValue getRelationships()
```


Menyimpan hubungan antara kontainer, daftar, penjelasan, dan bentuk.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapeFixedCode() {#getShapeFixedCode--}
```
public ShapeFixedCode getShapeFixedCode()
```


Menentukan perilaku penempatan untuk bentuk yang dapat ditempatkan.

**Returns:**
[ShapeFixedCode](../../com.aspose.diagram/shapefixedcode)
### getShapePermeablePlace() {#getShapePermeablePlace--}
```
public BoolValue getShapePermeablePlace()
```


Menentukan apakah bentuk yang dapat ditempatkan dapat diletakkan di atas sebuah bentuk ketika pengguna memilih Lay Out Shapes (menu Shapes).

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePermeableX() {#getShapePermeableX--}
```
public BoolValue getShapePermeableX()
```


Menentukan apakah konektor dapat merutekan secara horizontal melalui bentuk.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePermeableY() {#getShapePermeableY--}
```
public BoolValue getShapePermeableY()
```


Menentukan apakah konektor dapat merutekan secara vertikal melalui bentuk.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePlaceFlip() {#getShapePlaceFlip--}
```
public ShapePlaceFlip getShapePlaceFlip()
```


Menentukan bagaimana bentuk yang dapat ditempatkan dibalik dan/atau diputar pada halaman ketika pengguna memilih Lay Out Shapes (menu Shapes).

**Returns:**
[ShapePlaceFlip](../../com.aspose.diagram/shapeplaceflip)
### getShapePlaceStyle() {#getShapePlaceStyle--}
```
public ShapePlaceStyle getShapePlaceStyle()
```


Menentukan gaya penempatan untuk anak-anak.

**Returns:**
[ShapePlaceStyle](../../com.aspose.diagram/shapeplacestyle)
### getShapePlowCode() {#getShapePlowCode--}
```
public ShapePlowCode getShapePlowCode()
```


Menentukan apakah bentuk yang dapat ditempatkan bergerak menjauh ketika Anda menyeret bentuk lain yang dapat ditempatkan dekat dengan bentuk tersebut pada halaman gambar.

**Returns:**
[ShapePlowCode](../../com.aspose.diagram/shapeplowcode)
### getShapeRouteStyle() {#getShapeRouteStyle--}
```
public ShapeRouteStyle getShapeRouteStyle()
```


Menentukan gaya routing dan arah untuk konektor pada halaman gambar.

**Returns:**
[ShapeRouteStyle](../../com.aspose.diagram/shaperoutestyle)
### getShapeSplit() {#getShapeSplit--}
```
public BoolValue getShapeSplit()
```


Menentukan apakah bentuk ini dapat memisahkan bentuk-bentuk yang dapat dipisah.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapeSplittable() {#getShapeSplittable--}
```
public BoolValue getShapeSplittable()
```


Menentukan apakah bentuk 1-D ini dapat dipisah.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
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




### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Untuk deskripsi properti ini, silakan lihat [getDel()](../../com.aspose.diagram/layout\#getDel--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | int |  |

### setShapePlaceStyle(ShapePlaceStyle value) {#setShapePlaceStyle-com.aspose.diagram.ShapePlaceStyle-}
```
public void setShapePlaceStyle(ShapePlaceStyle value)
```


Untuk deskripsi properti ini, silakan lihat [getShapePlaceStyle()](../../com.aspose.diagram/layout\#getShapePlaceStyle--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| value | [ShapePlaceStyle](../../com.aspose.diagram/shapeplacestyle) |  |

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

