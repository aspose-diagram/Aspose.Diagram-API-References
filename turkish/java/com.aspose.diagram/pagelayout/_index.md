---
title: "PageLayout"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Sayfada tüm şekiller arasındaki boşluk, sayfada tüm bağlayıcılar arasındaki boşluk ve sayfadaki tüm bağlayıcıların yönlendirme stili gibi şekil ve bağlayıcılar için sayfa düzeni ayarlarını kontrol eden hücreleri içerir."
type: docs
weight: 281
url: /tr/java/com.aspose.diagram/pagelayout/
---

**Inheritance:**
java.lang.Object
```
public class PageLayout
```

Sayfadaki tüm şekiller arasındaki boşluk, tüm bağlayıcılar arasındaki boşluk ve tüm bağlayıcıların yönlendirme stili gibi şekil ve bağlayıcılar için sayfa düzeni ayarlarını kontrol eden hücreleri içerir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAvenueSizeX()](#getAvenueSizeX--) | Microsoft Visio'yu kullanarak çizim sayfasındaki şekilleri düzenlediğinizde şekiller arasındaki dikey boşluk miktarını belirler. |
| [getAvenueSizeY()](#getAvenueSizeY--) | Microsoft Visio'yu kullanarak çizim sayfasındaki şekilleri düzenlediğinizde şekiller arasındaki dikey boşluk miktarını belirler. |
| [getAvoidPageBreaks()](#getAvoidPageBreaks--) | Kullanıcı Şekilleri Yerleştir (Şekil menüsü) seçtiğinde, şekillerin sayfada nasıl yerleştirileceğini belirtir. |
| [getBlockSizeX()](#getBlockSizeX--) | Microsoft Visio'yu kullanarak çizim sayfasındaki şekilleri düzenlediğinizde şekillerinizin sığması gereken dikey blok boyutunu, yani alanı belirler. |
| [getBlockSizeY()](#getBlockSizeY--) | Microsoft Visio'yu kullanarak çizim sayfasındaki şekilleri düzenlediğinizde şekiller arasındaki yatay boşluk miktarını belirler. |
| [getClass()](#getClass--) |  |
| [getCtrlAsInput()](#getCtrlAsInput--) | Kontrol tutamaçlarıyla şekilleri kullanırken hangi şeklin ebeveyn olduğunu belirler. |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getDynamicsOff()](#getDynamicsOff--) | Yerleştirilebilir şekillerin hareket edip etmediğini ve bağlayıcıların çizim sayfasındaki diğer şekil ve bağlayıcıların etrafında yeniden yönlendirilip yönlendirilmediğini belirtir. |
| [getEnableGrid()](#getEnableGrid--) | Kullanıcı Lay Out Shapes (Şekil menüsü) seçeneğini seçtiğinde Microsoft Visio'nun şekilleri dahili bir sayfa ızgarasına göre düzenleyip düzenlemediğini belirtir. |
| [getLineAdjustFrom()](#getLineAdjustFrom--) | Dinamik bağlayıcıların birbirlerinin üzerine yönlendirildiğinde aralarına boşluk bırakılacağını belirtir. |
| [getLineAdjustTo()](#getLineAdjustTo--) | Dinamik bağlayıcıların birbirlerinin üzerine yönlendirildiğinde üst üste hizalanacağını belirtir. |
| [getLineJumpCode()](#getLineJumpCode--) | Çizim sayfasındaki yerel çizgi atlama stiline sahip olmayan tüm bağlayıcılar için çizgi atlama stilini belirtir. |
| [getLineJumpFactorX()](#getLineJumpFactorX--) | Sayfadaki dinamik bağlayıcıların yatay bölümlerindeki hat atlamalarının boyutunu, LineToLineX öğesinin değerinin yüzde olarak belirtir (bu öğe çizim sayfasındaki tüm bağlayıcılar arasındaki yatay boşluğu belirler). |
| [getLineJumpFactorY()](#getLineJumpFactorY--) | Sayfadaki dinamik bağlayıcıların dikey bölümlerindeki hat atlamalarının boyutunu, LineToLineY öğesinin değerinin yüzde olarak belirtir (bu öğe çizim sayfasındaki tüm bağlayıcılar arasındaki dikey boşluğu belirler). |
| [getLineJumpStyle()](#getLineJumpStyle--) | Çizim sayfasındaki dinamik bağlayıcıların yatay segmentlerinde, yerel atlama yönü uygulanmamış satır atlamalarının yönünü belirtir. |
| [getLineRouteExt()](#getLineRouteExt--) | Bir sayfadaki tüm bağlayıcılar için varsayılan görünümü belirtir. |
| [getLineToLineX()](#getLineToLineX--) | Çizim sayfasındaki dinamik bağlayıcılar arasındaki minimum yatay boşluğu belirtir. |
| [getLineToLineY()](#getLineToLineY--) | Çizim sayfasındaki dinamik bağlayıcılar arasındaki minimum dikey boşluğu belirtir. |
| [getLineToNodeX()](#getLineToNodeX--) | Çizim sayfasındaki dinamik bağlayıcılar ile şekiller arasındaki minimum dikey boşluğu belirtir. |
| [getLineToNodeY()](#getLineToNodeY--) | Microsoft Visio'yu kullanarak şekilleri çizim sayfasına yerleştirirken, her şeklin sığması gereken alan olan yatay blok boyutunu belirler. |
| [getPageLineJumpDirX()](#getPageLineJumpDirX--) | Çizim sayfasındaki dikey dinamik bağlayıcıların satır atlamalarının yönünü, yerel bir atlama yönü uygulanmamışsa belirtir. |
| [getPageLineJumpDirY()](#getPageLineJumpDirY--) | Çizim sayfasındaki dinamik bağlayıcılar ile şekiller arasındaki minimum yatay boşluğu belirtir. |
| [getPageShapeSplit()](#getPageShapeSplit--) | Sayfadaki şekillerin otomatik olarak bölünüp bölünemeyeceğini gösterir. |
| [getPlaceDepth()](#getPlaceDepth--) | Kullanıcı, yerleştirilebilir bir şekli başka bir yerleştirilebilir şeklin yanına sürüklediğinde, yerleştirilebilir şekillerin uzaklaşmasını belirler. |
| [getPlaceFlip()](#getPlaceFlip--) | Microsoft Visio'da Şekilleri Yerleştir komutu kullanılarak şekiller yerleştirildiğinde, yerleştirilebilir şekillerin sayfada nasıl döndürüleceğini ve/veya çevrileceğini belirtir. |
| [getPlaceStyle()](#getPlaceStyle--) | Yerel yönlendirme stiline sahip olmayan çizim sayfasındaki tüm dinamik bağlayıcılar için yönlendirme stilini ve yönünü belirtir. |
| [getPlowCode()](#getPlowCode--) | Atlamalar ekleyebileceğiniz dinamik bağlayıcıları belirler. |
| [getResizePage()](#getResizePage--) | Kullanıcı, Şekilleri Düzenle (Şekiller menüsü) seçeneğini seçtikten sonra çizimi kapsayacak şekilde sayfayı büyütüp büyütmeyeceğini belirtir. |
| [getRouteStyle()](#getRouteStyle--) | Otomatik olarak yerleştirilen bir çizim için, yerleşim oluşturulmadan önce çizimin nasıl analiz edileceğini ve yerleşim tipini belirleyen yöntemi belirtir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/pagelayout\#getDel--) adresine bakın. |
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
### getAvenueSizeX() {#getAvenueSizeX--}
```
public DoubleValue getAvenueSizeX()
```


Microsoft Visio'yu kullanarak çizim sayfasındaki şekilleri düzenlediğinizde şekiller arasındaki dikey boşluk miktarını belirler.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getAvenueSizeY() {#getAvenueSizeY--}
```
public DoubleValue getAvenueSizeY()
```


Microsoft Visio'yu kullanarak çizim sayfasındaki şekilleri düzenlediğinizde şekiller arasındaki dikey boşluk miktarını belirler.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getAvoidPageBreaks() {#getAvoidPageBreaks--}
```
public BoolValue getAvoidPageBreaks()
```


Kullanıcı Şekilleri Yerleştir (Şekil menüsü) seçtiğinde, şekillerin sayfada nasıl yerleştirileceğini belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getBlockSizeX() {#getBlockSizeX--}
```
public DoubleValue getBlockSizeX()
```


Microsoft Visio'yu kullanarak çizim sayfasındaki şekilleri düzenlediğinizde şekillerinizin sığması gereken dikey blok boyutunu, yani alanı belirler.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getBlockSizeY() {#getBlockSizeY--}
```
public DoubleValue getBlockSizeY()
```


Microsoft Visio'yu kullanarak çizim sayfasındaki şekilleri düzenlediğinizde şekiller arasındaki yatay boşluk miktarını belirler.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCtrlAsInput() {#getCtrlAsInput--}
```
public BoolValue getCtrlAsInput()
```


Kontrol tutamaçlarıyla şekilleri kullanırken hangi şeklin ebeveyn olduğunu belirler. Bu öğe, çizim sayfasındaki tüm şekillerin davranışını ayarlar.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getDel() {#getDel--}
```
public int getDel()
```


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getDynamicsOff() {#getDynamicsOff--}
```
public BoolValue getDynamicsOff()
```


Yerleştirilebilir şekillerin hareket edip etmediğini ve bağlayıcıların çizim sayfasındaki diğer şekil ve bağlayıcıların etrafında yeniden yönlendirilip yönlendirilmediğini belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getEnableGrid() {#getEnableGrid--}
```
public BoolValue getEnableGrid()
```


Kullanıcı Lay Out Shapes (Şekil menüsü) seçeneğini seçtiğinde Microsoft Visio'nun şekilleri dahili bir sayfa ızgarasına göre düzenleyip düzenlemediğini belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLineAdjustFrom() {#getLineAdjustFrom--}
```
public LineAdjustFrom getLineAdjustFrom()
```


Dinamik bağlayıcıların birbirlerinin üzerine yönlendirildiğinde aralarına boşluk bırakılacağını belirtir.

**Returns:**
[LineAdjustFrom](../../com.aspose.diagram/lineadjustfrom)
### getLineAdjustTo() {#getLineAdjustTo--}
```
public LineAdjustTo getLineAdjustTo()
```


Dinamik bağlayıcıların birbirlerinin üzerine yönlendirildiğinde üst üste hizalanacağını belirtir.

**Returns:**
[LineAdjustTo](../../com.aspose.diagram/lineadjustto)
### getLineJumpCode() {#getLineJumpCode--}
```
public LineJumpCode getLineJumpCode()
```


Çizim sayfasındaki yerel çizgi atlama stiline sahip olmayan tüm bağlayıcılar için çizgi atlama stilini belirtir.

**Returns:**
[LineJumpCode](../../com.aspose.diagram/linejumpcode)
### getLineJumpFactorX() {#getLineJumpFactorX--}
```
public DoubleValue getLineJumpFactorX()
```


Sayfadaki dinamik bağlayıcıların yatay bölümlerindeki çizgi atlamalarının boyutunu, LineToLineX öğesinin değerinin yüzdesi olarak belirtir (bu öğe, çizim sayfasındaki tüm bağlayıcılar arasındaki yatay boşluğu belirtir). Bu öğenin değeri 0 ile 10 arasında değişir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineJumpFactorY() {#getLineJumpFactorY--}
```
public DoubleValue getLineJumpFactorY()
```


Sayfadaki dinamik bağlayıcıların dikey bölümlerindeki çizgi atlamalarının boyutunu, LineToLineY öğesinin değerinin yüzdesi olarak belirtir (bu öğe, çizim sayfasındaki tüm bağlayıcılar arasındaki dikey boşluğu belirtir). Bu öğe 0 ile 10 arasında bir değer alabilir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineJumpStyle() {#getLineJumpStyle--}
```
public LineJumpStyle getLineJumpStyle()
```


Çizim sayfasındaki dinamik bağlayıcıların yatay segmentlerinde, yerel atlama yönü uygulanmamış satır atlamalarının yönünü belirtir.

**Returns:**
[LineJumpStyle](../../com.aspose.diagram/linejumpstyle)
### getLineRouteExt() {#getLineRouteExt--}
```
public LineRouteExt getLineRouteExt()
```


Bir sayfadaki tüm bağlayıcılar için varsayılan görünümü belirtir.

**Returns:**
[LineRouteExt](../../com.aspose.diagram/linerouteext)
### getLineToLineX() {#getLineToLineX--}
```
public DoubleValue getLineToLineX()
```


Çizim sayfasındaki dinamik bağlayıcılar arasındaki minimum yatay boşluğu belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToLineY() {#getLineToLineY--}
```
public DoubleValue getLineToLineY()
```


Çizim sayfasındaki dinamik bağlayıcılar arasındaki minimum dikey boşluğu belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToNodeX() {#getLineToNodeX--}
```
public DoubleValue getLineToNodeX()
```


Çizim sayfasındaki dinamik bağlayıcılar ile şekiller arasındaki minimum dikey boşluğu belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToNodeY() {#getLineToNodeY--}
```
public DoubleValue getLineToNodeY()
```


Microsoft Visio'yu kullanarak şekilleri çizim sayfasına yerleştirirken, her şeklin sığması gereken alan olan yatay blok boyutunu belirler.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageLineJumpDirX() {#getPageLineJumpDirX--}
```
public PageLineJumpDirX getPageLineJumpDirX()
```


Çizim sayfasındaki dikey dinamik bağlayıcıların satır atlamalarının yönünü, yerel bir atlama yönü uygulanmamışsa belirtir.

**Returns:**
[PageLineJumpDirX](../../com.aspose.diagram/pagelinejumpdirx)
### getPageLineJumpDirY() {#getPageLineJumpDirY--}
```
public PageLineJumpDirY getPageLineJumpDirY()
```


Çizim sayfasındaki dinamik bağlayıcılar ile şekiller arasındaki minimum yatay boşluğu belirtir.

**Returns:**
[PageLineJumpDirY](../../com.aspose.diagram/pagelinejumpdiry)
### getPageShapeSplit() {#getPageShapeSplit--}
```
public BoolValue getPageShapeSplit()
```


Sayfadaki şekillerin otomatik olarak bölünüp bölünemeyeceğini gösterir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPlaceDepth() {#getPlaceDepth--}
```
public PlaceDepth getPlaceDepth()
```


Kullanıcı, yerleştirilebilir bir şekli başka bir yerleştirilebilir şeklin yanına sürüklediğinde, yerleştirilebilir şekillerin uzaklaşmasını belirler.

**Returns:**
[PlaceDepth](../../com.aspose.diagram/placedepth)
### getPlaceFlip() {#getPlaceFlip--}
```
public PlaceFlip getPlaceFlip()
```


Microsoft Visio'da Şekilleri Yerleştir komutu kullanılarak şekiller sayfaya yerleştirildiğinde, yerleştirilebilir şekillerin sayfada nasıl döndürüleceğini ve/veya çevrileceğini belirtir. Aşağıdaki onaltılık değerler izin verilir.

**Returns:**
[PlaceFlip](../../com.aspose.diagram/placeflip)
### getPlaceStyle() {#getPlaceStyle--}
```
public PlaceStyle getPlaceStyle()
```


Yerel yönlendirme stiline sahip olmayan çizim sayfasındaki tüm dinamik bağlayıcılar için yönlendirme stilini ve yönünü belirtir.

**Returns:**
[PlaceStyle](../../com.aspose.diagram/placestyle)
### getPlowCode() {#getPlowCode--}
```
public BoolValue getPlowCode()
```


Atlamalar ekleyebileceğiniz dinamik bağlayıcıları belirler.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getResizePage() {#getResizePage--}
```
public BoolValue getResizePage()
```


Kullanıcı, Şekilleri Düzenle (Şekiller menüsü) seçeneğini seçtikten sonra çizimi kapsayacak şekilde sayfayı büyütüp büyütmeyeceğini belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getRouteStyle() {#getRouteStyle--}
```
public RouteStyle getRouteStyle()
```


Otomatik olarak yerleştirilen bir çizim için, yerleşim oluşturulmadan önce çizimin nasıl analiz edileceğini ve yerleşim tipini belirleyen yöntemi belirtir.

**Returns:**
[RouteStyle](../../com.aspose.diagram/routestyle)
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


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/pagelayout\#getDel--) adresine bakın.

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

