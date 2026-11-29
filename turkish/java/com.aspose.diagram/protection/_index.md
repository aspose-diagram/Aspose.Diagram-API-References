---
title: "Protection"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Kilitleme, şeklin istem dışı değişikliklerini önlemeye yardımcı olur ancak Microsoft Visio'nun diğer durumlarda değerleri sıfırlamasını engellemez."
type: docs
weight: 332
url: /tr/java/com.aspose.diagram/protection/
---

**Inheritance:**
java.lang.Object
```
public class Protection
```

Kilitleme, şekle istem dışı yapılan değişiklikleri önlemeye yardımcı olur ancak Microsoft Visio'nun diğer durumlarda değerleri sıfırlamasını engellemez. Ayrıca ShapeSheet penceresinde yapılan değişikliklere karşı koruma sağlamaz.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getLockAspect()](#getLockAspect--) | Şeklin en‑boy oranının kilitli olup olmadığını belirtir. |
| [getLockBegin()](#getLockBegin--) | 1‑D şeklin başlangıç noktasının belirli bir konuma kilitli olup olmadığını belirtir. |
| [getLockCalcWH()](#getLockCalcWH--) | Bir şeklin seçim dikdörtgeninin kilitli olup olmadığını belirtir; böylece bir köşe düzenlendiğinde veya Geom öğesinde bir eleman türü değiştirildiğinde yeniden hesaplanamaz. |
| [getLockCrop()](#getLockCrop--) | Microsoft Visio'daki Kırpma aracıyla kırpılmaya karşı yabancı bir nesnenin kilitli olup olmadığını belirtir. |
| [getLockCustProp()](#getLockCustProp--) | Kullanıcının, Tanımlı Özel Özellikler iletişim kutusunu kullanarak kullanıcı arabiriminde (UI) özel özellikleri ekleyip, silebileceğini veya değiştirebileceğini belirler. |
| [getLockDelete()](#getLockDelete--) | Bir şeklin silinmeye karşı kilitli olup olmadığını belirtir. |
| [getLockEnd()](#getLockEnd--) | 1‑D şeklin bitiş noktasının belirli bir konuma kilitli olup olmadığını belirtir. |
| [getLockFormat()](#getLockFormat--) | Bir şeklin biçimlendirmesinin kilitli olup olmadığını belirtir; böylece değiştirilemez. |
| [getLockFromGroupFormat()](#getLockFromGroupFormat--) | Alt şeklin, Visio kullanıcı arabiriminde bir üst grup şekline uygulanan biçimlendirme değişikliklerini engellemesine izin verir; aksi takdirde bu değişiklikler bireysel grup şekillerine de yayılır. |
| [getLockGroup()](#getLockGroup--) | Bir grubun kilitli olup olmadığını belirtir; böylece grup ayrıştırılamaz. |
| [getLockHeight()](#getLockHeight--) | Şeklin yüksekliğinin kilitli olup olmadığını belirtir. |
| [getLockMoveX()](#getLockMoveX--) | Şeklin yatay konumunun kilitli olup olmadığını belirtir; böylece yatay olarak hareket ettirilemez. |
| [getLockMoveY()](#getLockMoveY--) | Şeklin dikey konumunun kilitli olup olmadığını belirtir; böylece dikey olarak hareket ettirilemez. |
| [getLockRotate()](#getLockRotate--) | Şeklin, Microsoft Visio'daki Döndürme aracı veya Sol Döndürme / Sağ Döndürme komutlarıyla döndürülmeye karşı kilitli olup olmadığını belirtir. |
| [getLockSelect()](#getLockSelect--) | Bir şeklin seçim dikdörtgeninin kilitli olup olmadığını belirtir; böylece bir köşe düzenlendiğinde veya Geom öğesinde bir eleman türü değiştirildiğinde yeniden hesaplanamaz. |
| [getLockTextEdit()](#getLockTextEdit--) | Bir şeklin metninin kilitli olup olmadığını belirtir; böylece düzenlenemez. |
| [getLockThemeColors()](#getLockThemeColors--) | Kullanıcıların şekle tema renkleri uygulamasını engeller. |
| [getLockThemeEffects()](#getLockThemeEffects--) | Kullanıcıların şekle tema efektleri uygulamasını engeller. |
| [getLockVtxEdit()](#getLockVtxEdit--) | Bir şeklin köşelerinin kilitli olup olmadığını belirtir; böylece araç çubuğundaki hiçbir araçla düzenlenemez. |
| [getLockWidth()](#getLockWidth--) | Şeklin genişliğinin kilitli olup olmadığını belirtir; böylece şekil yeniden boyutlandırıldığında değişmez. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/protection\#getDel--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getLockAspect() {#getLockAspect--}
```
public BoolValue getLockAspect()
```


Şeklin en‑boy oranının kilitlenip kilitlenmediğini belirtir. Kilitli ise, şekil yalnızca orantılı olarak yeniden boyutlandırılabilir; tek bir boyutta yeniden boyutlandırılamaz.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockBegin() {#getLockBegin--}
```
public BoolValue getLockBegin()
```


1‑D şeklin başlangıç noktasının belirli bir konuma kilitli olup olmadığını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockCalcWH() {#getLockCalcWH--}
```
public BoolValue getLockCalcWH()
```


Bir şeklin seçim dikdörtgeninin kilitli olup olmadığını belirtir; böylece bir köşe düzenlendiğinde veya Geom öğesinde bir eleman türü değiştirildiğinde yeniden hesaplanamaz.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockCrop() {#getLockCrop--}
```
public BoolValue getLockCrop()
```


Microsoft Visio'daki Kırpma aracıyla kırpılmaya karşı yabancı bir nesnenin kilitli olup olmadığını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockCustProp() {#getLockCustProp--}
```
public BoolValue getLockCustProp()
```


Kullanıcının, Tanımlı Özel Özellikler iletişim kutusunu kullanarak kullanıcı arabiriminde (UI) özel özellikleri ekleyip, silebileceğini veya değiştirebileceğini belirler.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockDelete() {#getLockDelete--}
```
public BoolValue getLockDelete()
```


Bir şeklin silinmeye karşı kilitli olup olmadığını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockEnd() {#getLockEnd--}
```
public BoolValue getLockEnd()
```


1‑D şeklin bitiş noktasının belirli bir konuma kilitli olup olmadığını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockFormat() {#getLockFormat--}
```
public BoolValue getLockFormat()
```


Bir şeklin biçimlendirmesinin kilitlenip kilitlenmediğini belirtir, böylece değiştirilemez. Özellikle, bu öğe metin, çizgi ve dolgu biçimlendirmesinin değiştirilmesine veya şeklin hangi Style öğesinden devralındığının değiştirilmesine karşı korur.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockFromGroupFormat() {#getLockFromGroupFormat--}
```
public BoolValue getLockFromGroupFormat()
```


Alt şeklin, Visio kullanıcı arabiriminde bir üst grup şekline uygulanan biçimlendirme değişikliklerini engellemesine izin verir; aksi takdirde bu değişiklikler bireysel grup şekillerine de yayılır.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockGroup() {#getLockGroup--}
```
public BoolValue getLockGroup()
```


Bir grubun kilitli olup olmadığını belirtir; böylece grup ayrıştırılamaz.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockHeight() {#getLockHeight--}
```
public BoolValue getLockHeight()
```


Şeklin yüksekliğinin kilitlenip kilitlenmediğini belirtir. Kilitli ise, şekil yeniden boyutlandırıldığında yüksekliği değişmez.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockMoveX() {#getLockMoveX--}
```
public BoolValue getLockMoveX()
```


Şeklin yatay konumunun kilitli olup olmadığını belirtir; böylece yatay olarak hareket ettirilemez.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockMoveY() {#getLockMoveY--}
```
public BoolValue getLockMoveY()
```


Şeklin dikey konumunun kilitli olup olmadığını belirtir; böylece dikey olarak hareket ettirilemez.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockRotate() {#getLockRotate--}
```
public BoolValue getLockRotate()
```


Şeklin, Microsoft Visio'daki Döndürme aracı veya Sol Döndürme / Sağ Döndürme komutlarıyla döndürülmeye karşı kilitli olup olmadığını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockSelect() {#getLockSelect--}
```
public BoolValue getLockSelect()
```


Bir şeklin seçim dikdörtgeninin kilitli olup olmadığını belirtir; böylece bir köşe düzenlendiğinde veya Geom öğesinde bir eleman türü değiştirildiğinde yeniden hesaplanamaz.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockTextEdit() {#getLockTextEdit--}
```
public BoolValue getLockTextEdit()
```


Bir şeklin metninin kilitlenip kilitlenmediğini ve böylece düzenlenemeyeceğini belirtir. Ancak, metin bir stil uygulanarak, Metin iletişim kutusunun Yazı tipi sekmesindeki Stil seçenekleri kullanılarak hâlâ biçimlendirilebilir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockThemeColors() {#getLockThemeColors--}
```
public BoolValue getLockThemeColors()
```


Kullanıcıların şekle tema renkleri uygulamasını engeller.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockThemeEffects() {#getLockThemeEffects--}
```
public BoolValue getLockThemeEffects()
```


Kullanıcıların şekle tema efektleri uygulamasını engeller.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockVtxEdit() {#getLockVtxEdit--}
```
public BoolValue getLockVtxEdit()
```


Bir şeklin köşelerinin kilitli olup olmadığını belirtir; böylece araç çubuğundaki hiçbir araçla düzenlenemez.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockWidth() {#getLockWidth--}
```
public BoolValue getLockWidth()
```


Şeklin genişliğinin kilitli olup olmadığını belirtir; böylece şekil yeniden boyutlandırıldığında değişmez.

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


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/protection\#getDel--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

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

