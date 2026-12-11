---
title: "Paragraf"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Şekillerin metni için girintiler, satır aralığı, madde işaretleri ve paragrafların yatay hizalaması gibi paragraf biçimlendirme öğelerini içerir."
type: docs
weight: 292
url: /tr/java/com.aspose.diagram/para/
---

**Inheritance:**
java.lang.Object
```
public class Para
```

Şeklin metni için paragraf biçimlendirme öğelerini içerir, örneğin girintiler, satır aralığı, madde işaretleri ve paragrafların yatay hizalaması.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Para()](#Para--) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBullet()](#getBullet--) | Madde işareti stilini belirler. |
| [getBulletFont()](#getBulletFont--) | Özel bir madde işareti dizesi belirtildiğinde ve Bullet öğesindeki değer sıfırdan farklı olduğunda metni biçimlendirmek için kullanılan yazı tipinin numarasını temsil eder. |
| [getBulletFontSize()](#getBulletFontSize--) | Bir madde işaretinin boyutunu belirtir. |
| [getBulletStr()](#getBulletStr--) | "Özel bir madde işareti stili oluşturmak için kullanılır. |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getFlags()](#getFlags--) | Metin yönünün soldan sağa mı yoksa sağdan sola mı olduğunu gösterir. |
| [getHorzAlign()](#getHorzAlign--) | Şeklin metin bloğundaki metnin yatay hizalamasını belirtir. |
| [getIX()](#getIX--) | Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi. |
| [getIndFirst()](#getIndFirst--) | Şeklin metin bloğundaki her paragrafın ilk satırının, paragrafın sol girintisinden ne kadar içeriye kaydırıldığını belirtir. |
| [getIndLeft()](#getIndLeft--) | Bir paragraftaki tüm metin satırlarının, metin bloğunun sol kenar boşluğundan ne kadar içeriye kaydırıldığını belirtir. |
| [getIndRight()](#getIndRight--) | Bir paragraftaki tüm metin satırlarının, metin bloğunun sağ kenar boşluğundan ne kadar içeriye kaydırıldığını belirtir. |
| [getLocalizeBulletFont()](#getLocalizeBulletFont--) | Madde işareti yazı tipinin yerelleştirilip (başka bir dile çevrilip) çevrilmeyeceğini belirtir. |
| [getSpAfter()](#getSpAfter--) | Şeklin metin bloğundaki her paragraftan sonra eklenen boşluk miktarını belirtir. |
| [getSpBefore()](#getSpBefore--) | Şeklin metin bloğundaki her paragraftan önce eklenen boşluk miktarını belirtir. |
| [getSpLine()](#getSpLine--) | Bir metin satırı ile bir sonraki satır arasındaki mesafeyi belirtir; %100 bir metin satırının yüksekliğine eşittir. |
| [getTextPosAfterBullet()](#getTextPosAfterBullet--) | Paragrafın ilk satırı ile madde işareti arasındaki mesafeyi temsil eder. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBullet(Bullet value)](#setBullet-com.aspose.diagram.Bullet-) | Bu özelliğin açıklaması için lütfen [getBullet()](../../com.aspose.diagram/para\#getBullet--) adresine bakın |
| [setBulletFont(IntValue value)](#setBulletFont-com.aspose.diagram.IntValue-) | Bu özelliğin açıklaması için lütfen [getBulletFont()](../../com.aspose.diagram/para\#getBulletFont--) adresine bakın |
| [setBulletFontSize(DoubleValue value)](#setBulletFontSize-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getBulletFontSize()](../../com.aspose.diagram/para\#getBulletFontSize--) adresine bakın |
| [setBulletStr(Str2Value value)](#setBulletStr-com.aspose.diagram.Str2Value-) | Bu özelliğin açıklaması için lütfen [getBulletStr()](../../com.aspose.diagram/para\#getBulletStr--) adresine bakın |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/para\#getDel--) adresine bakın |
| [setFlags(BoolValue value)](#setFlags-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getFlags()](../../com.aspose.diagram/para\#getFlags--) adresine bakın |
| [setHorzAlign(HorzAlign value)](#setHorzAlign-com.aspose.diagram.HorzAlign-) | Bu özelliğin açıklaması için lütfen [getHorzAlign()](../../com.aspose.diagram/para\#getHorzAlign--) adresine bakın |
| [setIX(int value)](#setIX-int-) | Bu özelliğin açıklaması için lütfen [getIX()](../../com.aspose.diagram/para\#getIX--) adresine bakın |
| [setIndFirst(DoubleValue value)](#setIndFirst-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getIndFirst()](../../com.aspose.diagram/para\#getIndFirst--) adresine bakın |
| [setIndLeft(DoubleValue value)](#setIndLeft-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getIndLeft()](../../com.aspose.diagram/para\#getIndLeft--) adresine bakın |
| [setIndRight(DoubleValue value)](#setIndRight-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getIndRight()](../../com.aspose.diagram/para\#getIndRight--) adresine bakın |
| [setLocalizeBulletFont(LocalizeFont value)](#setLocalizeBulletFont-com.aspose.diagram.LocalizeFont-) | Bu özelliğin açıklaması için lütfen [getLocalizeBulletFont()](../../com.aspose.diagram/para\#getLocalizeBulletFont--) adresine bakın |
| [setSpAfter(DoubleValue value)](#setSpAfter-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen bakın [getSpAfter()](../../com.aspose.diagram/para\#getSpAfter--) |
| [setSpBefore(DoubleValue value)](#setSpBefore-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen bakın [getSpBefore()](../../com.aspose.diagram/para\#getSpBefore--) |
| [setSpLine(DoubleValue value)](#setSpLine-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen bakın [getSpLine()](../../com.aspose.diagram/para\#getSpLine--) |
| [setTextPosAfterBullet(DoubleValue value)](#setTextPosAfterBullet-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen bakın [getTextPosAfterBullet()](../../com.aspose.diagram/para\#getTextPosAfterBullet--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Para() {#Para--}
```
public Para()
```


Yapıcı.

### deepClone() {#deepClone--}
```
public Object deepClone()
```


Bu örneğin derin bir kopyasını oluşturur.

**Returns:**
java.lang.Object -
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
### getBullet() {#getBullet--}
```
public Bullet getBullet()
```


Madde işareti stilini belirler.

**Returns:**
[Bullet](../../com.aspose.diagram/bullet)
### getBulletFont() {#getBulletFont--}
```
public IntValue getBulletFont()
```


Özel bir madde işareti dizesi belirtildiğinde ve Bullet öğesindeki değer sıfırdan farklı olduğunda metni biçimlendirmek için kullanılan yazı tipinin numarasını temsil eder.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getBulletFontSize() {#getBulletFontSize--}
```
public DoubleValue getBulletFontSize()
```


Bir madde işaretinin boyutunu belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getBulletStr() {#getBulletStr--}
```
public Str2Value getBulletStr()
```


"Özel bir madde işareti stili oluşturmak için kullanılır. Stili bir dize olarak girin (tırnak işaretleri içinde). Örneğin, ""ooo."""

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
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
### getFlags() {#getFlags--}
```
public BoolValue getFlags()
```


Metin yönünün soldan sağa mı yoksa sağdan sola mı olduğunu gösterir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getHorzAlign() {#getHorzAlign--}
```
public HorzAlign getHorzAlign()
```


Şeklin metin bloğundaki metnin yatay hizalamasını belirtir.

**Returns:**
[HorzAlign](../../com.aspose.diagram/horzalign)
### getIX() {#getIX--}
```
public int getIX()
```


Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi.

**Returns:**
int
### getIndFirst() {#getIndFirst--}
```
public DoubleValue getIndFirst()
```


Şeklin metin bloğundaki her paragrafın ilk satırının, paragrafın sol girintisinden ne kadar içeriye kaydırıldığını belirtir. Bu değer çizimin ölçeğinden bağımsızdır. Çizim ölçeklendirilirse, ilk satır girintisi aynı kalır.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getIndLeft() {#getIndLeft--}
```
public DoubleValue getIndLeft()
```


Bir paragraftaki tüm metin satırlarının, metin bloğunun sol kenarından ne kadar içeriye kaydırıldığını belirtir. Bu değer çizimin ölçeğinden bağımsızdır. Çizim ölçeklendirilirse, sol girinti aynı kalır.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getIndRight() {#getIndRight--}
```
public DoubleValue getIndRight()
```


Bir paragraftaki tüm metin satırlarının, metin bloğunun sağ kenarından ne kadar içeriye kaydırıldığını belirtir. Bu değer çizimin ölçeğinden bağımsızdır. Çizim ölçeklendirilirse, sağ girinti aynı kalır.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLocalizeBulletFont() {#getLocalizeBulletFont--}
```
public LocalizeFont getLocalizeBulletFont()
```


Madde işareti yazı tipinin yerelleştirilip (başka bir dile çevrilip) çevrilmeyeceğini belirtir.

**Returns:**
[LocalizeFont](../../com.aspose.diagram/localizefont)
### getSpAfter() {#getSpAfter--}
```
public DoubleValue getSpAfter()
```


Şeklin metin bloğundaki her paragraftan sonra eklenen boşluk miktarını belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getSpBefore() {#getSpBefore--}
```
public DoubleValue getSpBefore()
```


Şeklin metin bloğundaki her paragraftan önce eklenen boşluk miktarını belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getSpLine() {#getSpLine--}
```
public DoubleValue getSpLine()
```


Bir metin satırı ile bir sonraki satır arasındaki mesafeyi belirtir; %100 bir metin satırının yüksekliğine eşittir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getTextPosAfterBullet() {#getTextPosAfterBullet--}
```
public DoubleValue getTextPosAfterBullet()
```


Paragrafın ilk satırı ile madde işareti arasındaki mesafeyi temsil eder.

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




### setBullet(Bullet value) {#setBullet-com.aspose.diagram.Bullet-}
```
public void setBullet(Bullet value)
```


Bu özelliğin açıklaması için lütfen [getBullet()](../../com.aspose.diagram/para\#getBullet--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Bullet](../../com.aspose.diagram/bullet) |  |

### setBulletFont(IntValue value) {#setBulletFont-com.aspose.diagram.IntValue-}
```
public void setBulletFont(IntValue value)
```


Bu özelliğin açıklaması için lütfen [getBulletFont()](../../com.aspose.diagram/para\#getBulletFont--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setBulletFontSize(DoubleValue value) {#setBulletFontSize-com.aspose.diagram.DoubleValue-}
```
public void setBulletFontSize(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getBulletFontSize()](../../com.aspose.diagram/para\#getBulletFontSize--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setBulletStr(Str2Value value) {#setBulletStr-com.aspose.diagram.Str2Value-}
```
public void setBulletStr(Str2Value value)
```


Bu özelliğin açıklaması için lütfen [getBulletStr()](../../com.aspose.diagram/para\#getBulletStr--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Str2Value](../../com.aspose.diagram/str2value) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/para\#getDel--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setFlags(BoolValue value) {#setFlags-com.aspose.diagram.BoolValue-}
```
public void setFlags(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getFlags()](../../com.aspose.diagram/para\#getFlags--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setHorzAlign(HorzAlign value) {#setHorzAlign-com.aspose.diagram.HorzAlign-}
```
public void setHorzAlign(HorzAlign value)
```


Bu özelliğin açıklaması için lütfen [getHorzAlign()](../../com.aspose.diagram/para\#getHorzAlign--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [HorzAlign](../../com.aspose.diagram/horzalign) |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


Bu özelliğin açıklaması için lütfen [getIX()](../../com.aspose.diagram/para\#getIX--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setIndFirst(DoubleValue value) {#setIndFirst-com.aspose.diagram.DoubleValue-}
```
public void setIndFirst(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getIndFirst()](../../com.aspose.diagram/para\#getIndFirst--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setIndLeft(DoubleValue value) {#setIndLeft-com.aspose.diagram.DoubleValue-}
```
public void setIndLeft(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getIndLeft()](../../com.aspose.diagram/para\#getIndLeft--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setIndRight(DoubleValue value) {#setIndRight-com.aspose.diagram.DoubleValue-}
```
public void setIndRight(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getIndRight()](../../com.aspose.diagram/para\#getIndRight--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setLocalizeBulletFont(LocalizeFont value) {#setLocalizeBulletFont-com.aspose.diagram.LocalizeFont-}
```
public void setLocalizeBulletFont(LocalizeFont value)
```


Bu özelliğin açıklaması için lütfen [getLocalizeBulletFont()](../../com.aspose.diagram/para\#getLocalizeBulletFont--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [LocalizeFont](../../com.aspose.diagram/localizefont) |  |

### setSpAfter(DoubleValue value) {#setSpAfter-com.aspose.diagram.DoubleValue-}
```
public void setSpAfter(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen bakın [getSpAfter()](../../com.aspose.diagram/para\#getSpAfter--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setSpBefore(DoubleValue value) {#setSpBefore-com.aspose.diagram.DoubleValue-}
```
public void setSpBefore(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen bakın [getSpBefore()](../../com.aspose.diagram/para\#getSpBefore--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setSpLine(DoubleValue value) {#setSpLine-com.aspose.diagram.DoubleValue-}
```
public void setSpLine(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen bakın [getSpLine()](../../com.aspose.diagram/para\#getSpLine--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setTextPosAfterBullet(DoubleValue value) {#setTextPosAfterBullet-com.aspose.diagram.DoubleValue-}
```
public void setTextPosAfterBullet(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen bakın [getTextPosAfterBullet()](../../com.aspose.diagram/para\#getTextPosAfterBullet--)

**Parameters:**
| Parametre | Tür | Açıklama |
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

