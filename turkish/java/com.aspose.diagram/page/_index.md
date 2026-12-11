---
title: "Sayfa"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Belgedeki bir sayfayı tanımlayan öğeleri içerir."
type: docs
weight: 278
url: /tr/java/com.aspose.diagram/page/
---

**Inheritance:**
java.lang.Object
```
public class Page
```

Belgedeki bir sayfayı tanımlayan öğeleri içerir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Page()](#Page--) | Yapıcı. |
| [Page(int ID)](#Page-int-) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [addActiveXControl(int type, double pinX, double pinY, double width, double height)](#addActiveXControl-int-double-double-double-double-) | Bir Activex Kontrolü oluşturur. |
| [addComment(Shape shape, String comment)](#addComment-com.aspose.diagram.Shape-java.lang.String-) | Bir şekle yorum ekler. |
| [addComment(double pinX, double pinY, String comment)](#addComment-double-double-java.lang.String-) | Tanımlı PinX ve PinY ile yorum ekler. |
| [addComment(long shapeID, String comment)](#addComment-long-java.lang.String-) | Şeklin kimliğiyle bir şekle yorum ekler. |
| [addShape(Shape newShape, String masterName)](#addShape-com.aspose.diagram.Shape-java.lang.String-) | Ana şablondan oluşturulan şekli belirli bir sayfaya ekler. |
| [addShape(double pinX, double pinY, double width, double height, InputStream stream)](#addShape-double-double-double-double-java.io.InputStream-) |  |
| [addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream)](#addShape-double-double-double-double-java.io.InputStream-java.io.InputStream-) |  |
| [addShape(double pinX, double pinY, double width, double height, String masterName)](#addShape-double-double-double-double-java.lang.String-) | Tanımlı PinX, PinY, Genişlik ve Yükseklik ile sayfada ana şablondan oluşturulan şekli ekler. |
| [addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate)](#addShape-double-double-double-double-java.lang.String-boolean-) | Tanımlı PinX ve PinY ile sayfada ana şablondan oluşturulan şekli ekler. |
| [addShape(double pinX, double pinY, String masterName)](#addShape-double-double-java.lang.String-) | Tanımlı PinX ve PinY ile sayfada ana şablondan oluşturulan şekli ekler. |
| [addShape(double pinX, double pinY, String masterName, boolean isCalculate)](#addShape-double-double-java.lang.String-boolean-) | Tanımlı PinX ve PinY ile sayfada ana şablondan oluşturulan şekli ekler. |
| [addText(double pinX, double pinY, double width, double height, String text)](#addText-double-double-double-double-java.lang.String-) | Tanımlı PinX ve PinY ile Metin ekler. |
| [addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size)](#addText-double-double-double-double-java.lang.String-java.lang.String-java.lang.String-double-) | Tanımlı PinX ve PinY ile Metin ekler. |
| [applyStyle(int textStyle, int lineStyle, int fillStyle)](#applyStyle-int-int-int-) | Tam sayfa için stil uygular. |
| [autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options)](#autoSpaceShapes-com.aspose.diagram.ShapeCollection-com.aspose.diagram.AutoSpaceOptions-) | Şekiller arasında otomatik boşluk |
| [bringForward(long shapeId)](#bringForward-long-) | ID ile tanımlanan bir şekli z-sırasında bir konum ileri getirir. |
| [bringToFront(long shapeId)](#bringToFront-long-) | ID ile tanımlanan bir şekli z-sırasının önüne getirir. |
| [centerDrawing()](#centerDrawing--) | Sayfanın şekillerini sayfanın kapsamına göre ortalar. |
| [connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector)](#connectShapesViaConnector-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | Şekilleri bağlayıcı aracılığıyla bağlar. |
| [connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId)](#connectShapesViaConnector-long-int-long-int-long-) | Şekilleri bağlayıcı aracılığıyla bağlar. |
| [connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId)](#connectShapesViaConnector-long-java.lang.String-long-java.lang.String-long-) | Şekilleri bağlayıcı aracılığıyla bağlar. |
| [connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector)](#connectShapesViaConnectorIndex-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | Şekilleri bağlayıcı indeksiyle bağlar. |
| [connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId)](#connectShapesViaConnectorIndex-long-int-long-int-long-) | Şekilleri bağlayıcı indeksiyle bağlar. |
| [copy(Page source)](#copy-com.aspose.diagram.Page-) |  |
| [dispose()](#dispose--) | Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür. |
| [drawEllipse(double pinX, double pinY, double width, double height)](#drawEllipse-double-double-double-double-) | Elips çizme süreci. |
| [drawLine(double beginX, double beginY, double endX, double endY)](#drawLine-double-double-double-double-) | Tek çizgi çizme süreci. |
| [drawLine(double pinX, double pinY, double width, double height, double[] xyArray)](#drawLine-double-double-double-double-double---) | Çizgi çizme süreci. |
| [drawOwal(double x1, double y1, double x2, double y2)](#drawOwal-double-double-double-double-) | Oval çizme süreci. |
| [drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray)](#drawPolyline-double-double-double-double-double---) | Çoklu çizgi (Polyline) çizme süreci. |
| [drawPolyline(double[] xyArray)](#drawPolyline-double---) | Çoklu çizgi (Polyline) çizme süreci. |
| [drawRectangle(double x1, double y1, double x2, double y2)](#drawRectangle-double-double-double-double-) | Dikdörtgen çizme süreci. |
| [drawRectangle(float pinX, float pinY, double width, double height)](#drawRectangle-float-float-double-double-) | Dikdörtgen çizme süreci. |
| [dropContainer(Shape targetShape)](#dropContainer-com.aspose.diagram.Shape-) | Konteyner oluşturma süreci. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAssociatedPage()](#getAssociatedPage--) | Çizimin inceleyicileri tarafından ayrı işaretleme katmanlarıyla işaretlenen orijinal çizim sayfasının kimliği. |
| [getBackPage()](#getBackPage--) | Sayfanın arka plan sayfası. |
| [getBackground()](#getBackground--) | Sayfanın arka plan sayfası olup olmadığını gösteren bayrak. |
| [getClass()](#getClass--) |  |
| [getConnects()](#getConnects--) | Bir çizimde iki şekil arasındaki her bağlantı için bir Connect öğesi içerir. |
| [getID()](#getID--) | Öğenin ebeveyn öğesi içindeki benzersiz kimliği. |
| [getName()](#getName--) | Öğenin adı. |
| [getNameU()](#getNameU--) | Öğenin evrensel adı. |
| [getPageSheet()](#getPageSheet--) | Sayfa veya Master öğesi için sayfa sayfasını tanımlayan öğeleri içerir. |
| [getPages()](#getPages--) | Sayfa koleksiyonu. |
| [getReviewerID()](#getReviewerID--) | İşaretleme katmanı ile ilişkili inceleyicinin kimliği. |
| [getShapes()](#getShapes--) | Şekil koleksiyonu. |
| [getViewCenterX()](#getViewCenterX--) | ViewCenterX ve ViewCenterY, yeni bir görünüm (pencere) ilk açıldığında sayfada varsaydığı merkez noktayı belirtir. |
| [getViewCenterY()](#getViewCenterY--) | ViewCenterX ve ViewCenterY, yeni bir görünüm (pencere) ilk açıldığında sayfada varsaydığı merkez noktayı belirtir. |
| [getViewScale()](#getViewScale--) | Sayfanın yeni bir görünümü (pencere) açıldığında kullanılacak varsayılan büyütme faktörü. |
| [glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId)](#glueShapeToConnectorBeginX-long-java.lang.String-long-) | Şekli Bağlayıcının BeginX'ine yapıştır. |
| [glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId)](#glueShapeToConnectorEndX-long-java.lang.String-long-) | Şekli Bağlayıcının EndX'ine yapıştır. |
| [glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo)](#glueShapes-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | Şekilleri yapıştır. |
| [glueShapes(long shapeFromId, int placeTo, long shapeToId)](#glueShapes-long-int-long-) | Şekilleri yapıştır |
| [glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId)](#glueShapesInContainer-long-int-int-long-) | Konteynerdeki şekilleri yapıştır |
| [glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId)](#glueShapesInContainer-long-java.lang.String-java.lang.String-long-) | Bağlantı adı kullanarak konteynerdeki şekilleri yapıştır |
| [glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId)](#glueShapesInContainerByID-long-int-int-long-) | Konteynerde bağlantı kimliğiyle şekilleri yapıştır |
| [hashCode()](#hashCode--) |  |
| [layout(LayoutOptions options)](#layout-com.aspose.diagram.LayoutOptions-) | Sayfa için şekilleri düzenler ve/veya bağlayıcıları yeniden yönlendirir. |
| [moveTo(int index)](#moveTo-int-) | Sayfayı sayfalar içinde başka bir konuma taşır. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [sendBackward(long shapeId)](#sendBackward-long-) | ID ile tanımlanan bir şekli z-sırasında bir konum geriye hareket ettirir. |
| [sendToBack(long shapeId)](#sendToBack-long-) | ID ile tanımlanan bir şekli z-sırasının sonuna taşır. |
| [setAssociatedPage(Page value)](#setAssociatedPage-com.aspose.diagram.Page-) | Bu özelliğin açıklaması için lütfen [getAssociatedPage()](../../com.aspose.diagram/page\#getAssociatedPage--) adresine bakın |
| [setBackPage(Page value)](#setBackPage-com.aspose.diagram.Page-) | Bu özelliğin açıklaması için lütfen [getBackPage()](../../com.aspose.diagram/page\#getBackPage--) adresine bakın |
| [setBackground(int value)](#setBackground-int-) | Bu özelliğin açıklaması için lütfen [getBackground()](../../com.aspose.diagram/page\#getBackground--) adresine bakın |
| [setID(int value)](#setID-int-) | Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/page\#getID--) adresine bakın |
| [setName(String value)](#setName-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/page\#getName--) adresine bakın |
| [setNameU(String value)](#setNameU-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getNameU()](../../com.aspose.diagram/page\#getNameU--) adresine bakın |
| [setPages(PageCollection value)](#setPages-com.aspose.diagram.PageCollection-) | Bu özelliğin açıklaması için lütfen [getPages()](../../com.aspose.diagram/page\#getPages--) adresine bakın |
| [setPresetTheme(int value)](#setPresetTheme-int-) | Bu sayfaya önceden ayarlanmış bir tema uygula |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | Bu sayfaya önceden ayarlanmış tema varyantı hızlı stilini uygula |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | Bu sayfaya önceden ayarlanmış tema varyantı uygula |
| [setReviewerID(int value)](#setReviewerID-int-) | Bu özelliğin açıklaması için lütfen [getReviewerID()](../../com.aspose.diagram/page\#getReviewerID--) adresine bakın |
| [setViewCenterX(double value)](#setViewCenterX-double-) | Bu özelliğin açıklaması için lütfen [getViewCenterX()](../../com.aspose.diagram/page\#getViewCenterX--) adresine bakın |
| [setViewCenterY(double value)](#setViewCenterY-double-) | Bu özelliğin açıklaması için lütfen [getViewCenterY()](../../com.aspose.diagram/page\#getViewCenterY--) adresine bakın |
| [setViewScale(double value)](#setViewScale-double-) | Bu özelliğin açıklaması için lütfen [getViewScale()](../../com.aspose.diagram/page\#getViewScale--) adresine bakın |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Page() {#Page--}
```
public Page()
```


Yapıcı.

### Page(int ID) {#Page-int-}
```
public Page(int ID)
```


Yapıcı.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ID | int |  |

### addActiveXControl(int type, double pinX, double pinY, double width, double height) {#addActiveXControl-int-double-double-double-double-}
```
public long addActiveXControl(int type, double pinX, double pinY, double width, double height)
```


Bir Activex Kontrolü oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tür | int | Denetimin türü. |
| pinX | double | Şeklin pininin (dönme merkezi) sayfaya göre x koordinatını belirtir. |
| pinY | double | Şeklin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| genişlik | double | Şeklin genişliğini inç cinsinden belirtir. |
| yükseklik | double | Şeklin yüksekliğini inç cinsinden belirtir. |

**Returns:**
long -
### addComment(Shape shape, String comment) {#addComment-com.aspose.diagram.Shape-java.lang.String-}
```
public void addComment(Shape shape, String comment)
```


Bir şekle yorum ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | Yorum ekleyen şekli belirtir. |
| yorum | java.lang.String | Yorumun dizesi. |

### addComment(double pinX, double pinY, String comment) {#addComment-double-double-java.lang.String-}
```
public void addComment(double pinX, double pinY, String comment)
```


Tanımlı PinX ve PinY ile yorum ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Yorumun piminin (dönme merkezi) x koordinatını sayfaya göre belirtir. |
| pinY | double | Yorumun piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| yorum | java.lang.String | Yorumun dizesi. |

### addComment(long shapeID, String comment) {#addComment-long-java.lang.String-}
```
public void addComment(long shapeID, String comment)
```


Şeklin kimliğiyle bir şekle yorum ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeID | long | Yorum ekleyen şeklin kimliği. |
| yorum | java.lang.String | Yorumun dizesi. |

### addShape(Shape newShape, String masterName) {#addShape-com.aspose.diagram.Shape-java.lang.String-}
```
public long addShape(Shape newShape, String masterName)
```


Ana şablondan oluşturulan şekli belirli bir sayfaya ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| newShape | [Shape](../../com.aspose.diagram/shape) | Yeni şekil nesnesi[Shape](../../com.aspose.diagram/shape). |
| masterName | java.lang.String | Master'ın adı. |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### addShape(double pinX, double pinY, double width, double height, InputStream stream) {#addShape-double-double-double-double-java.io.InputStream-}
```
public long addShape(double pinX, double pinY, double width, double height, InputStream stream)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double |  |
| pinY | double |  |
| genişlik | double |  |
| yükseklik | double |  |
| stream | java.io.InputStream |  |

**Returns:**
long
### addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream) {#addShape-double-double-double-double-java.io.InputStream-java.io.InputStream-}
```
public long addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double |  |
| pinY | double |  |
| genişlik | double |  |
| yükseklik | double |  |
| imageStream | java.io.InputStream |  |
| objectDataStream | java.io.InputStream |  |

**Returns:**
long
### addShape(double pinX, double pinY, double width, double height, String masterName) {#addShape-double-double-double-double-java.lang.String-}
```
public long addShape(double pinX, double pinY, double width, double height, String masterName)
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

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate) {#addShape-double-double-double-double-java.lang.String-boolean-}
```
public long addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate)
```


Tanımlı PinX ve PinY ile sayfada ana şablondan oluşturulan şekli ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Şeklin pininin (dönme merkezi) sayfaya göre x koordinatını belirtir. |
| pinY | double | Şeklin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| genişlik | double | Şeklin genişliğini inç cinsinden belirtir. |
| yükseklik | double | Şeklin yüksekliğini inç cinsinden belirtir. |
| masterName | java.lang.String | Master'ın adı. |
| isCalculate | boolean | Calculate şekli mi değil mi. |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### addShape(double pinX, double pinY, String masterName) {#addShape-double-double-java.lang.String-}
```
public long addShape(double pinX, double pinY, String masterName)
```


Tanımlı PinX ve PinY ile sayfada ana şablondan oluşturulan şekli ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Şeklin pininin (dönme merkezi) sayfaya göre x koordinatını belirtir. |
| pinY | double | Şeklin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| masterName | java.lang.String | Master'ın adı. |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### addShape(double pinX, double pinY, String masterName, boolean isCalculate) {#addShape-double-double-java.lang.String-boolean-}
```
public long addShape(double pinX, double pinY, String masterName, boolean isCalculate)
```


Tanımlı PinX ve PinY ile sayfada ana şablondan oluşturulan şekli ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Şeklin pininin (dönme merkezi) sayfaya göre x koordinatını belirtir. |
| pinY | double | Şeklin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| masterName | java.lang.String | Master'ın adı. |
| isCalculate | boolean | Calculate şekli mi değil mi. |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### addText(double pinX, double pinY, double width, double height, String text) {#addText-double-double-double-double-java.lang.String-}
```
public Shape addText(double pinX, double pinY, double width, double height, String text)
```


Tanımlı PinX ve PinY ile Metin ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Metnin piminin (dönme merkezi) x koordinatını sayfaya göre belirtir. |
| pinY | double | Metnin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| genişlik | double |  |
| yükseklik | double |  |
| metin | java.lang.String | metin dizesi. |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - Returns a shape object that represents the new text object.
### addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size) {#addText-double-double-double-double-java.lang.String-java.lang.String-java.lang.String-double-}
```
public Shape addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size)
```


Tanımlı PinX ve PinY ile Metin ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Metnin piminin (dönme merkezi) x koordinatını sayfaya göre belirtir. |
| pinY | double | Metnin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| genişlik | double | Metnin genişliğini belirtir. |
| yükseklik | double | Metnin yüksekliğini belirtir. |
| metin | java.lang.String | metin dizesi. |
| fontName | java.lang.String | metin yazı tipi adı. |
| fontColor | java.lang.String | metin yazı tipi rengi. |
| boyut | double | metin yazı tipi boyutu. |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - Returns a shape object that represents the new text object.
### applyStyle(int textStyle, int lineStyle, int fillStyle) {#applyStyle-int-int-int-}
```
public void applyStyle(int textStyle, int lineStyle, int fillStyle)
```


Tam sayfa için stil uygular. Varsayılan değer -1'dir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| textStyle | int | metin Stil kimliği. |
| lineStyle | int | çizgi Stil kimliği. |
| fillStyle | int | dolgu Stil kimliği. |

### autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options) {#autoSpaceShapes-com.aspose.diagram.ShapeCollection-com.aspose.diagram.AutoSpaceOptions-}
```
public void autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options)
```


Şekiller arasında otomatik boşluk

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapes | [ShapeCollection](../../com.aspose.diagram/shapecollection) | Şekillerin otomatik aralıklı olmasını belirtir. |
| options | [AutoSpaceOptions](../../com.aspose.diagram/autospaceoptions) |  |

### bringForward(long shapeId) {#bringForward-long-}
```
public void bringForward(long shapeId)
```


ID ile tanımlanan bir şekli z-sırasında bir konum ileri getirir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeId | long | shape.long'ın kimliği |

### bringToFront(long shapeId) {#bringToFront-long-}
```
public void bringToFront(long shapeId)
```


ID ile tanımlanan bir şekli z-sırasının önüne getirir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeId | long | shape.long'ın kimliği |

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


Bir sayfanın şekillerini sayfanın kapsamına göre ortalar. Şekilleri ortalamak, birbirlerine göre konumlarını değiştirmez.

### connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector) {#connectShapesViaConnector-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector)
```


Şekilleri bağlayıcı aracılığıyla bağlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | Bağlayıcının başladığı şekil [Shape](../../com.aspose.diagram/shape). |
| placeFrom | int | Bağlayıcının bağlanacağı ilk şeklin üzerindeki konum Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | Bağlayıcının bittiği şekil [Shape](../../com.aspose.diagram/shape). |
| placeTo | int | Bağlayıcının bağlanacağı ikinci şeklin üzerindeki konum Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| connector | [Shape](../../com.aspose.diagram/shape) | Dinamik bağlayıcı türüne sahip şekil [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId) {#connectShapesViaConnector-long-int-long-int-long-}
```
public void connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId)
```


Şekilleri bağlayıcı aracılığıyla bağlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFromId | long | Bağlayıcının başladığı şeklin kimliği [Shape](../../com.aspose.diagram/shape). |
| placeFrom | int | Bağlayıcının bağlanacağı ilk şeklin üzerindeki konum Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| shapeToId | long | Bağlayıcının bittiği şeklin kimliği [Shape](../../com.aspose.diagram/shape). |
| placeTo | int | Bağlayıcının bağlanacağı ikinci şeklin üzerindeki konum Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| connectorId | long | Dinamik bağlayıcı türündeki şeklin kimliği [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId) {#connectShapesViaConnector-long-java.lang.String-long-java.lang.String-long-}
```
public void connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId)
```


Şekilleri bağlayıcı aracılığıyla bağlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFromId | long | Bağlayıcının başladığı şeklin kimliği [Shape](../../com.aspose.diagram/shape). |
| fromConnectionName | java.lang.String | Bağlayıcının bağlanacağı ilk şeklin üzerindeki bağlantı adı. |
| shapeToId | long | Bağlayıcının bittiği şeklin kimliği [Shape](../../com.aspose.diagram/shape). |
| toConnectionName | java.lang.String | Bağlayıcının bağlanacağı ikinci şeklin üzerindeki bağlantı adı. |
| connectorId | long | Dinamik bağlayıcı türündeki şeklin kimliği [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector) {#connectShapesViaConnectorIndex-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector)
```


Şekilleri bağlayıcı indeksiyle bağlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | Bağlayıcının başladığı şekil [Shape](../../com.aspose.diagram/shape). |
| fromIndex | int | İlk şeklin üzerindeki bağlantının indeksi |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | Bağlayıcının bittiği şekil [Shape](../../com.aspose.diagram/shape). |
| toIndex | int | İkinci şeklin üzerindeki bağlantının indeksi |
| connector | [Shape](../../com.aspose.diagram/shape) | Dinamik bağlayıcı türüne sahip şekil [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId) {#connectShapesViaConnectorIndex-long-int-long-int-long-}
```
public void connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId)
```


Şekilleri bağlayıcı indeksiyle bağlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFromId | long | Bağlayıcının başladığı şeklin kimliği [Shape](../../com.aspose.diagram/shape). |
| fromIndex | int | İlk şeklin üzerindeki bağlantının indeksi |
| shapeToId | long | Bağlayıcının bittiği şeklin kimliği [Shape](../../com.aspose.diagram/shape). |
| toIndex | int | İkinci şeklin üzerindeki bağlantının indeksi |
| connectorId | long | Dinamik bağlayıcı türündeki şeklin kimliği [Shape](../../com.aspose.diagram/shape). |

### copy(Page source) {#copy-com.aspose.diagram.Page-}
```
public void copy(Page source)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| source | [Page](../../com.aspose.diagram/page) |  |

### dispose() {#dispose--}
```
public void dispose()
```


Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür.

### drawEllipse(double pinX, double pinY, double width, double height) {#drawEllipse-double-double-double-double-}
```
public long drawEllipse(double pinX, double pinY, double width, double height)
```


Elips çizme süreci.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Şeklin pininin (dönme merkezi) sayfaya göre x koordinatını belirtir. |
| pinY | double | Şeklin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| genişlik | double | Şeklin genişliğini belirtir |
| yükseklik | double | Şeklin yüksekliğini belirtir |

**Returns:**
long -
### drawLine(double beginX, double beginY, double endX, double endY) {#drawLine-double-double-double-double-}
```
public long drawLine(double beginX, double beginY, double endX, double endY)
```


Tek çizgi çizme süreci.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| beginX | double | Şeklin sayfaya göre konumunun başlangıç x koordinatını belirtir. |
| beginY | double | Şeklin sayfaya göre konumunun başlangıç y koordinatını belirtir. |
| endX | double | Şeklin sayfaya göre konumunun bitiş x koordinatını belirtir. |
| endY | double | Şeklin sayfaya göre konumunun bitiş y koordinatını belirtir. |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### drawLine(double pinX, double pinY, double width, double height, double[] xyArray) {#drawLine-double-double-double-double-double---}
```
public long drawLine(double pinX, double pinY, double width, double height, double[] xyArray)
```


Çizgi çizme süreci.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Şeklin pininin (dönme merkezi) sayfaya göre x koordinatını belirtir. |
| pinY | double | Şeklin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| genişlik | double | Şeklin genişliğini belirtir |
| yükseklik | double | Şeklin yüksekliğini belirtir |
| xyArray | double[] | Yeni şeklin noktasını tanımlayan, x ve y değerlerinin dönüşümlü olarak bulunduğu bir dizi |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### drawOwal(double x1, double y1, double x2, double y2) {#drawOwal-double-double-double-double-}
```
public long drawOwal(double x1, double y1, double x2, double y2)
```


Oval çizme süreci.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x1 | double | Dikdörtgenin sol-alt köşesini temsil eden x koordinatını belirtir |
| y1 | double | Dikdörtgenin sol-alt köşesini temsil eden y-koordinatını belirtir |
| x2 | double | Dikdörtgenin sağ-üst köşesini temsil eden x-koordinatını belirtir |
| y2 | double | Dikdörtgenin sağ-üst köşesini temsil eden y-koordinatını belirtir |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray) {#drawPolyline-double-double-double-double-double---}
```
public long drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray)
```


Çoklu çizgi (Polyline) çizme süreci.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | double | Şeklin pininin (dönme merkezi) sayfaya göre x koordinatını belirtir. |
| pinY | double | Şeklin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| genişlik | double | Şeklin genişliğini belirtir |
| yükseklik | double | Şeklin yüksekliğini belirtir |
| xyArray | double[] | Yeni şeklin noktasını tanımlayan, x ve y değerlerinin dönüşümlü olarak bulunduğu bir dizi |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### drawPolyline(double[] xyArray) {#drawPolyline-double---}
```
public long drawPolyline(double[] xyArray)
```


Çoklu çizgi (Polyline) çizme süreci.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| xyArray | double[] | Yeni şeklin noktasını tanımlayan, x ve y değerlerinin dönüşümlü olarak bulunduğu bir dizi |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### drawRectangle(double x1, double y1, double x2, double y2) {#drawRectangle-double-double-double-double-}
```
public long drawRectangle(double x1, double y1, double x2, double y2)
```


Dikdörtgen çizme süreci.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x1 | double | Dikdörtgenin sol-alt köşesini temsil eden x koordinatını belirtir |
| y1 | double | Dikdörtgenin sol-alt köşesini temsil eden y-koordinatını belirtir |
| x2 | double | Dikdörtgenin sağ-üst köşesini temsil eden x-koordinatını belirtir |
| y2 | double | Dikdörtgenin sağ-üst köşesini temsil eden y-koordinatını belirtir |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### drawRectangle(float pinX, float pinY, double width, double height) {#drawRectangle-float-float-double-double-}
```
public long drawRectangle(float pinX, float pinY, double width, double height)
```


Dikdörtgen çizme süreci.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pinX | float | Şeklin pininin (dönme merkezi) sayfaya göre x koordinatını belirtir. |
| pinY | float | Şeklin piminin (dönme merkezi) y koordinatını sayfaya göre belirtir. |
| genişlik | double | Şeklin genişliğini belirtir |
| yükseklik | double | Şeklin yüksekliğini belirtir |

**Returns:**
long - Belirtilen sayfadaki şekiller koleksiyonunda şeklin benzersiz kimliği.
### dropContainer(Shape targetShape) {#dropContainer-com.aspose.diagram.Shape-}
```
public Shape dropContainer(Shape targetShape)
```


Konteyner oluşturma süreci.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| targetShape | [Shape](../../com.aspose.diagram/shape) | hedef şekil |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - The shape within shapes collection on the specified page.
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
### getAssociatedPage() {#getAssociatedPage--}
```
public Page getAssociatedPage()
```


Çizimin inceleyicileri tarafından ayrı işaretleme katmanlarıyla işaretlenen orijinal çizim sayfasının kimliği.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getBackPage() {#getBackPage--}
```
public Page getBackPage()
```


Sayfanın arka plan sayfası.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getBackground() {#getBackground--}
```
public int getBackground()
```


Sayfanın arka plan sayfası olup olmadığını gösteren bayrak.

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConnects() {#getConnects--}
```
public ConnectCollection getConnects()
```


Bir çizimde iki şekil arasındaki her bağlantı için bir Connect öğesi içerir.

**Returns:**
[ConnectCollection](../../com.aspose.diagram/connectcollection)
### getID() {#getID--}
```
public int getID()
```


Öğenin ebeveyn öğesi içindeki benzersiz kimliği.

**Returns:**
int
### getName() {#getName--}
```
public String getName()
```


Öğenin adı.

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


Öğenin evrensel adı.

**Returns:**
java.lang.String
### getPageSheet() {#getPageSheet--}
```
public PageSheet getPageSheet()
```


Sayfa veya Master öğesi için sayfa sayfasını tanımlayan öğeleri içerir.

**Returns:**
[PageSheet](../../com.aspose.diagram/pagesheet)
### getPages() {#getPages--}
```
public PageCollection getPages()
```


Sayfa koleksiyonu.

**Returns:**
[PageCollection](../../com.aspose.diagram/pagecollection)
### getReviewerID() {#getReviewerID--}
```
public int getReviewerID()
```


İşaretleme katmanı ile ilişkili inceleyicinin kimliği.

**Returns:**
int
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Şekil koleksiyonu.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getViewCenterX() {#getViewCenterX--}
```
public double getViewCenterX()
```


ViewCenterX ve ViewCenterY, yeni bir görünüm (pencere) ilk açıldığında sayfada varsaydığı merkez noktayı belirtir.

**Returns:**
double
### getViewCenterY() {#getViewCenterY--}
```
public double getViewCenterY()
```


ViewCenterX ve ViewCenterY, yeni bir görünüm (pencere) ilk açıldığında sayfada varsaydığı merkez noktayı belirtir.

**Returns:**
double
### getViewScale() {#getViewScale--}
```
public double getViewScale()
```


Sayfanın yeni bir görünümü (pencere) açıldığında kullanılacak varsayılan büyütme faktörüdür. Örneğin, 1 = %100; 1,5 = %150 ve benzeri.

**Returns:**
double
### glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId) {#glueShapeToConnectorBeginX-long-java.lang.String-long-}
```
public void glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId)
```


Şekli Bağlayıcının BeginX'ine yapıştır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFromId | long | Bağlayıcının başladığı şeklin kimliği [Shape](../../com.aspose.diagram/shape). |
| connectionName | java.lang.String | Bağlayıcının bağlanacağı şeklin üzerindeki bağlantı adı . |
| connectorId | long | Dinamik bağlayıcı türündeki şeklin kimliği [Shape](../../com.aspose.diagram/shape). |

### glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId) {#glueShapeToConnectorEndX-long-java.lang.String-long-}
```
public void glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId)
```


Şekli Bağlayıcının EndX'ine yapıştır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeToId | long | Bağlayıcının bittiği şeklin kimliği [Shape](../../com.aspose.diagram/shape). |
| connectionName | java.lang.String | Bağlayıcının bağlanacağı ikinci şeklin üzerindeki bağlantı adı. |
| connectorId | long | Dinamik bağlayıcı türündeki şeklin kimliği [Shape](../../com.aspose.diagram/shape). |

### glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo) {#glueShapes-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo)
```


Şekilleri yapıştır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | Yapıştırılan şekil [Shape](../../com.aspose.diagram/shape) kaynağından. |
| placeTo | int | İlk şeklin üzerinde Aspose.Diagram.Manipulation.ConnectionPointPlace'ı yapıştırılacak konum. |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | Yapıştırılacak şekil [Shape](../../com.aspose.diagram/shape). |

### glueShapes(long shapeFromId, int placeTo, long shapeToId) {#glueShapes-long-int-long-}
```
public void glueShapes(long shapeFromId, int placeTo, long shapeToId)
```


Şekilleri yapıştır

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFromId | long | [Shape](../../com.aspose.diagram/shape) kaynağından gelen şeklin kimliği. |
| placeTo | int | İlk şeklin üzerinde Aspose.Diagram.Manipulation.ConnectionPointPlace'ı yapıştırılacak konum. |
| shapeToId | long | [Shape](../../com.aspose.diagram/shape) üzerine yapıştırılacak şeklin kimliği. |

### glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId) {#glueShapesInContainer-long-int-int-long-}
```
public void glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId)
```


Konteynerdeki şekilleri yapıştır

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFromId | long | [Shape](../../com.aspose.diagram/shape) kaynağından gelen şeklin kimliği. |
| shapeToBeginConnectionIndex | int | İlk bağlantı indeksinde yapıştırılacak konum . |
| shapeToEndConnectionIndex | int | Son bağlantı indeksinde yapıştırılacak konum . |
| shapeToId | long | [Shape](../../com.aspose.diagram/shape) üzerine yapıştırılacak şeklin kimliği. |

### glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId) {#glueShapesInContainer-long-java.lang.String-java.lang.String-long-}
```
public void glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId)
```


Bağlantı adı kullanarak konteynerdeki şekilleri yapıştır

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFromId | long | [Shape](../../com.aspose.diagram/shape) kaynağından gelen şeklin kimliği. |
| shapeToBeginConnectionName | java.lang.String | İlk bağlantı adında yapıştırılacak konum . |
| shapeToEndConnectionName | java.lang.String | Son bağlantı adında yapıştırılacak konum . |
| shapeToId | long | [Shape](../../com.aspose.diagram/shape) üzerine yapıştırılacak şeklin kimliği. |

### glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId) {#glueShapesInContainerByID-long-int-int-long-}
```
public void glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId)
```


Konteynerde bağlantı kimliğiyle şekilleri yapıştır

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeFromId | long | [Shape](../../com.aspose.diagram/shape) kaynağından gelen şeklin kimliği. |
| shapeToBeginConnectionID | int | İlk bağlantı kimliğinde yapıştırılacak konum . |
| shapeToEndConnectionID | int | Uç bağlantı kimliğinde yapıştırılacak konum. |
| shapeToId | long | [Shape](../../com.aspose.diagram/shape) üzerine yapıştırılacak şeklin kimliği. |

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


Sayfa için şekilleri düzenler ve/veya bağlayıcıları yeniden yönlendirir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| options | [LayoutOptions](../../com.aspose.diagram/layoutoptions) | Düzen seçeneklerini yapılandırmak için [LayoutOptions](../../com.aspose.diagram/layoutoptions) kullanın. |

### moveTo(int index) {#moveTo-int-}
```
public void moveTo(int index)
```


Sayfayı sayfalar içinde başka bir konuma taşır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int | Hedef sayfa indeksi. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### sendBackward(long shapeId) {#sendBackward-long-}
```
public void sendBackward(long shapeId)
```


ID ile tanımlanan bir şekli z-sırasında bir konum geriye hareket ettirir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeId | long | shape.long'ın kimliği |

### sendToBack(long shapeId) {#sendToBack-long-}
```
public void sendToBack(long shapeId)
```


ID ile tanımlanan bir şekli z-sırasının sonuna taşır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shapeId | long | shape.long'ın kimliği |

### setAssociatedPage(Page value) {#setAssociatedPage-com.aspose.diagram.Page-}
```
public void setAssociatedPage(Page value)
```


Bu özelliğin açıklaması için lütfen [getAssociatedPage()](../../com.aspose.diagram/page\#getAssociatedPage--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setBackPage(Page value) {#setBackPage-com.aspose.diagram.Page-}
```
public void setBackPage(Page value)
```


Bu özelliğin açıklaması için lütfen [getBackPage()](../../com.aspose.diagram/page\#getBackPage--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setBackground(int value) {#setBackground-int-}
```
public void setBackground(int value)
```


Bu özelliğin açıklaması için lütfen [getBackground()](../../com.aspose.diagram/page\#getBackground--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/page\#getID--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/page\#getName--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Bu özelliğin açıklaması için lütfen [getNameU()](../../com.aspose.diagram/page\#getNameU--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setPages(PageCollection value) {#setPages-com.aspose.diagram.PageCollection-}
```
public void setPages(PageCollection value)
```


Bu özelliğin açıklaması için lütfen [getPages()](../../com.aspose.diagram/page\#getPages--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [PageCollection](../../com.aspose.diagram/pagecollection) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


Bu sayfaya önceden ayarlanmış bir tema uygula

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


Bu sayfaya önceden ayarlanmış tema varyantı hızlı stilini uygula

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


Bu sayfaya önceden ayarlanmış tema varyantı uygula

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setReviewerID(int value) {#setReviewerID-int-}
```
public void setReviewerID(int value)
```


Bu özelliğin açıklaması için lütfen [getReviewerID()](../../com.aspose.diagram/page\#getReviewerID--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setViewCenterX(double value) {#setViewCenterX-double-}
```
public void setViewCenterX(double value)
```


Bu özelliğin açıklaması için lütfen [getViewCenterX()](../../com.aspose.diagram/page\#getViewCenterX--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setViewCenterY(double value) {#setViewCenterY-double-}
```
public void setViewCenterY(double value)
```


Bu özelliğin açıklaması için lütfen [getViewCenterY()](../../com.aspose.diagram/page\#getViewCenterY--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setViewScale(double value) {#setViewScale-double-}
```
public void setViewScale(double value)
```


Bu özelliğin açıklaması için lütfen [getViewScale()](../../com.aspose.diagram/page\#getViewScale--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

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

