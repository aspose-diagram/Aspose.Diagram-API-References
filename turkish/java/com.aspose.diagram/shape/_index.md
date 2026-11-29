---
title: "Şekil"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir Ana Sayfa veya grup şekil öğesinde bir şekli tanımlayan öğeleri içerir."
type: docs
weight: 378
url: /tr/java/com.aspose.diagram/shape/
---

**Inheritance:**
java.lang.Object
```
public class Shape
```

Bir Master, Sayfa veya grup şekil öğesinde bir şekli tanımlayan öğeleri içerir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Shape()](#Shape--) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [bringForward()](#bringForward--) | Şekli z-sırasında bir konum ileri getirir. |
| [bringToFront()](#bringToFront--) | Şekli z-sırasının önüne getirir. |
| [centerDrawing()](#centerDrawing--) | Şekli sayfanın kapsamına göre ortalar |
| [connectedShapes(int flag, String categoryFilter)](#connectedShapes-int-java.lang.String-) | Şekle bağlı olan şekillerin tanımlayıcılarını (ID'leri) içeren bir dizi döndürür. |
| [convertToGroup()](#convertToGroup--) | Başka bir uygulamadan (bağlantılı veya gömülü bir nesne) bir seçimi veya nesneyi bir gruba dönüştürür. |
| [copy(Shape source)](#copy-com.aspose.diagram.Shape-) |  |
| [dependsOnShapes()](#dependsOnShapes--) | Bir şekle bağımlı olan şekillerin tanımlayıcılarını içeren bir dizi döndürür. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActiveXControl()](#getActiveXControl--) | ActiveX denetimini alır. |
| [getActs()](#getActs--) | Act öğelerinin bir koleksiyonunu içerir. |
| [getAlign()](#getAlign--) | Şeklin yapıştırıldığı kılavuz veya kılavuz noktasına göre hizalamasını gösterir. |
| [getChars()](#getChars--) | Char öğelerinin bir koleksiyonunu içerir. |
| [getClass()](#getClass--) |  |
| [getClippingPath()](#getClippingPath--) | Kırpma Yolu dize değerini içerir. |
| [getConnectionABCDs()](#getConnectionABCDs--) | ConnectionABCD öğelerinin bir koleksiyonunu içerir. |
| [getConnections()](#getConnections--) | Connection öğelerinin bir koleksiyonunu içerir. |
| [getConnectorRule()](#getConnectorRule--) | Şekle bağlı olan şekil kimliğini ve bağlantıyı içeren bir connectorRule döndürür. |
| [getConnectorsType()](#getConnectorsType--) | Bağlayıcıların tipini al. |
| [getContainerProperties()](#getContainerProperties--) | Şeklin ContainerProperties özelliklerini içerir. |
| [getControlData()](#getControlData--) | Denetimin verilerini alır. |
| [getControls()](#getControls--) | Denetim öğelerinin bir koleksiyonunu içerir. |
| [getData1()](#getData1--) | Bir şekil hakkında ek bilgi sağlamak için kullanılan isteğe bağlı bir dize değerini içerir. |
| [getData2()](#getData2--) | Bir şekil hakkında ek bilgi sağlamak için kullanılan isteğe bağlı bir dize değerini içerir. |
| [getData3()](#getData3--) | Bir şekil hakkında ek bilgi sağlamak için kullanılan isteğe bağlı bir dize değerini içerir. |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getDiagram()](#getDiagram--) | Visio nesneleri hiyerarşisinin kök öğesi. |
| [getDisplayText()](#getDisplayText--) | Arayüzde görüntülenen metni al. |
| [getEvent()](#getEvent--) | Şekil olaylarını kontrol eden formülleri belirten öğeleri içerir. |
| [getFields()](#getFields--) | Alan öğelerinin bir koleksiyonunu içerir. |
| [getFill()](#getFill--) | Şeklin ve şeklin gölgesinin mevcut dolgu biçimlendirme değerlerini, desen, ön plan rengi ve arka plan rengi dahil, içerir. |
| [getFillStyle()](#getFillStyle--) | Bu şeklin doldurma biçimlendirmesini devraldığı Stil Sayfası. |
| [getForeign()](#getForeign--) | Microsoft Visio belgesinde kullanılan başka bir programdan bir nesnenin genişlik ve yüksekliğini belirten öğeleri içerir. |
| [getForeignData()](#getForeignData--) | Windows metafile, bitmap veya OLE verisi gibi resim verilerinin MIME (Multipurpose Internet Mail Extensions) kodlu BLOB'unu içerir. |
| [getGeoms()](#getGeoms--) | Geom öğelerinin bir koleksiyonunu içerir. |
| [getGroup()](#getGroup--) | Şekilleri bir gruba ekleme, grup üyelerini taşıma ve grupları seçme şeklini kontrol eden öğeleri içerir. |
| [getHelp()](#getHelp--) | Şekil öğesinin Yardım dosyası konusunu ve telif hakkı bilgilerini belirten öğeleri içerir. |
| [getHyperlinks()](#getHyperlinks--) | Hyperlink öğelerinin bir koleksiyonunu içerir. |
| [getID()](#getID--) | Öğenin ebeveyn öğesi içindeki benzersiz kimliği. |
| [getImage()](#getImage--) | Bir bitmap için gama, parlaklık, kontrast, bulanıklık, keskinleştirme, gürültü giderme ve şeffaflık değerlerini içerir. |
| [getInheritActs()](#getInheritActs--) | Ana şekil tarafından devralınan şeklin eylemlerini içerir. |
| [getInheritChars()](#getInheritChars--) | Ana şekil tarafından devralınan şeklin karakter değerlerini içerir. |
| [getInheritConnections()](#getInheritConnections--) | Ana şekil tarafından devralınan şeklin bağlantılarını içerir. |
| [getInheritControls()](#getInheritControls--) | Ana şekil tarafından devralınan şekil için denetimleri içerir. |
| [getInheritEvent()](#getInheritEvent--) | Ana şekil tarafından devralınan şekil için Olayı içerir. |
| [getInheritFields()](#getInheritFields--) | Ana şekil tarafından devralınan şekil için alanları içerir. |
| [getInheritFill()](#getInheritFill--) | Ana stil ve ana şekil tarafından devralınan şekil için dolgu biçimlendirme değerlerini içerir. |
| [getInheritGeoms()](#getInheritGeoms--) | Ana şekil tarafından devralınan şekil için Geoms değerlerini içerir. |
| [getInheritGroup()](#getInheritGroup--) |  |
| [getInheritHelp()](#getInheritHelp--) | Ana şekil tarafından devralınan şekil için Yardımı içerir. |
| [getInheritHyperlinks()](#getInheritHyperlinks--) | Ana şekil tarafından devralınan şekil için Hipermalinkleri içerir. |
| [getInheritLayerMem()](#getInheritLayerMem--) | Ana şekil tarafından devralınan şekil için LayerMem'i içerir. |
| [getInheritLayout()](#getInheritLayout--) | Ana şekil tarafından devralınan şekil için Düzeni içerir. |
| [getInheritLine()](#getInheritLine--) | Ana stil ve ana şekil tarafından devralınan şekil için çizgi biçimlendirme değerlerini içerir. |
| [getInheritMisc()](#getInheritMisc--) | Ana şekil tarafından devralınan şekil için Misc'i içerir. |
| [getInheritParas()](#getInheritParas--) | Ana stil ve ana şekil tarafından devralınan şekil için paras'ı içerir. |
| [getInheritProps()](#getInheritProps--) | Ana şekil tarafından devralınan şekil için props'ı içerir. |
| [getInheritProtection()](#getInheritProtection--) | Ana şekil tarafından devralınan şekil için Koruma'yı içerir. |
| [getInheritScratchs()](#getInheritScratchs--) | Ana şekil tarafından devralınan şekil için scratchs'ı içerir. |
| [getInheritTabs()](#getInheritTabs--) | Ana stil ve ana şekil tarafından devralınan şekil için sekmeleri içerir. |
| [getInheritTextBlock()](#getInheritTextBlock--) | Ana stil ve ana şekil tarafından devralınan şekil için textblock değerlerini içerir. |
| [getInheritTextXForm()](#getInheritTextXForm--) | Ana stil ve ana şekil tarafından devralınan şekil için textxform değerlerini içerir. |
| [getInheritUsers()](#getInheritUsers--) | Ana şekil tarafından devralınan şekil için kullanıcıları içerir. |
| [getInheritXForm()](#getInheritXForm--) |  |
| [getInheritXForm1D()](#getInheritXForm1D--) |  |
| [getLayerMem()](#getLayerMem--) | Şeklin atandığı her katmanı belirten LayerMember öğesini içerir. |
| [getLayout()](#getLayout--) | Şekil yerleşimini ve bağlayıcı yönlendirme ayarlarını kontrol eden öğeleri içerir. |
| [getLine()](#getLine--) | Desen, kalınlık ve renk gibi bir şeklin çizgi özelliklerini kontrol eden öğeleri içerir. |
| [getLineStyle()](#getLineStyle--) | Bu şeklin çizgi biçimlendirmesini devraldığı Stil Sayfası |
| [getMaster()](#getMaster--) | Şeklin verilerini devraldığı Ana Şekil. |
| [getMasterShape()](#getMasterShape--) | Bu öznitelik yalnızca bir grup şeklinin üyesi olan şekillerde bulunabilir ve grup bir ana şeklin örneğidir. |
| [getMisc()](#getMisc--) | Şekil öğesinin Yardım dosyası konusunu ve telif hakkı bilgilerini belirten öğeleri içerir. |
| [getName()](#getName--) | Öğenin adı. |
| [getNameU()](#getNameU--) | Öğenin evrensel adı. |
| [getOneD()](#getOneD--) | Şeklin tek boyutlu (1-D) bir nesne gibi davranıp davranmadığını belirler. |
| [getPage()](#getPage--) | Visio nesneleri hiyerarşisinin kök öğesi. |
| [getParas()](#getParas--) | Para öğelerinin bir koleksiyonunu içerir. |
| [getParentShape()](#getParentShape--) | Şeklin ebeveyni. |
| [getProps()](#getProps--) | Prop öğelerinin bir koleksiyonunu içerir. |
| [getProtection()](#getProtection--) | Kilitleme, şeklin istem dışı değişikliklerini önlemeye yardımcı olur ancak Microsoft Visio'nun diğer durumlarda değerleri sıfırlamasını engellemez. |
| [getPureText()](#getPureText--) | Metin dizesini al |
| [getRelationFlag(Shape shape)](#getRelationFlag-com.aspose.diagram.Shape-) | Bir şeklin diğer şekle olan ilişkisini temsil eden RelationFlag döndürür. |
| [getRelationShapeCollection()](#getRelationShapeCollection--) | Bir şeklin ilişkili şekillerini temsil eden RelationShapeCollection döndürür. |
| [getRootShape()](#getRootShape--) | Bu şekil bir ana örnek parçasıysa, örneğin en üst düzey şekli döndürür. |
| [getScratchs()](#getScratchs--) | Scratch öğelerinin bir koleksiyonunu içerir. |
| [getShapes()](#getShapes--) | Shape öğelerinden oluşan bir koleksiyon içerir. |
| [getSmartTagDefs()](#getSmartTagDefs--) | SmartTagDef öğelerinin bir koleksiyonunu içerir. |
| [getTabsCollection()](#getTabsCollection--) | Tab öğelerinin bir koleksiyonunu içerir. |
| [getText()](#getText--) | Bir şeklin metnini içerir. |
| [getTextBlock()](#getTextBlock--) | Bir şeklin metin bloğundaki metnin hizalamasını, kenar boşluklarını ve varsayılan sekme duraklama konumlarını belirten öğeleri içerir. |
| [getTextStyle()](#getTextStyle--) | Bu şeklin metin biçimlendirmesini devraldığı StyleSheet. |
| [getTextXForm()](#getTextXForm--) | Bir şeklin metin bloğu hakkında konumlandırma bilgilerini belirten öğeleri içerir. |
| [getThreeDFormat()](#getThreeDFormat--) | ThreeDFormat değerini alır. |
| [getTwoD()](#getTwoD--) | Şeklin iki boyutlu (2-D) bir nesne gibi davranıp davranmadığını belirler. |
| [getType()](#getType--) | Bir şeklin türü. |
| [getUniqueID()](#getUniqueID--) | Şekle atanan bir GUID (küresel benzersiz tanımlayıcı). |
| [getUsers()](#getUsers--) | User öğelerinin bir koleksiyonunu içerir. |
| [getXForm()](#getXForm--) | Bir şekil hakkında genel konumlandırma bilgilerini belirten öğeleri içerir. |
| [getXForm1D()](#getXForm1D--) | Bir 1-D şeklin başlangıç ve bitiş noktasının x ve y koordinatlarını içerir. |
| [getZOrderIndex()](#getZOrderIndex--) | Kılavuz şekli dışındaki bir şeklin z-sırasındaki indeksini döndürür. |
| [gluedShapes(int flag, String categoryFilter, Shape otherShape)](#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-) | Bir şekle yapıştırılmış şekillerin tanımlayıcılarını içeren bir dizi döndürür. |
| [hasThemeColor()](#hasThemeColor--) | Şeklin tema rengine sahip olup olmadığını alır. |
| [hashCode()](#hashCode--) |  |
| [isConnected(Shape shape)](#isConnected-com.aspose.diagram.Shape-) | Bu iki şeklin bağlanıp bağlanmadığını gösterir. |
| [isContain(Shape shape)](#isContain-com.aspose.diagram.Shape-) | Bu şeklin başka bir şekli içerip içermediğini gösterir. |
| [isGlued(Shape shape)](#isGlued-com.aspose.diagram.Shape-) | Bu iki şeklin yapıştırılıp yapıştırılmadığını gösterir. |
| [isInGroup()](#isInGroup--) | Bu şeklin bir grup şeklin içinde olup olmadığını gösterir. |
| [isIntersect(Shape shape)](#isIntersect-com.aspose.diagram.Shape-) | Bu şeklin başka bir şekle kesişip kesişmediğini gösterir. |
| [move(double dX, double dY)](#move-double-double-) | Şekli mevcut konumundan dX ve dY inç kadar hareket ettirir. |
| [moveTo(double newPinX, double newPinY)](#moveTo-double-double-) | Şekli sayfadaki yeni mutlak konuma taşır. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshData()](#refreshData--) |  |
| [refreshData(CalculateOptions options)](#refreshData-com.aspose.diagram.CalculateOptions-) | Şeklin metni veya diğerleri değiştirildiğinde xform, bağlantı ve geom dahil olmak üzere şeklin konumunu yeniler. |
| [replaceText(String text, String replaceText)](#replaceText-java.lang.String-java.lang.String-) | Bir şeklin metin dizesini değiştirir. |
| [sendBackward()](#sendBackward--) | Şekli z-sırasında bir konum geriye hareket ettirir. |
| [sendToBack()](#sendToBack--) | Şekli z-sırasının sonuna (arka tarafa) taşır. |
| [setAngle(double angle)](#setAngle-double-) | Şeklin yeni açısını ayarlar. |
| [setClippingPath(String value)](#setClippingPath-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--) adresine bakın. |
| [setConnectorJumpValue(int code, int style)](#setConnectorJumpValue-int-int-) | Bağlayıcı için Jump kod değeri ve Jump stil değeri ayarlayın |
| [setConnectorsType(int type)](#setConnectorsType-int-) | Bağlayıcıların türünü ayarlayın |
| [setContainerProperties(ContainerProperties value)](#setContainerProperties-com.aspose.diagram.ContainerProperties-) | Bu özelliğin açıklaması için lütfen [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--) adresine bakın |
| [setData1(String value)](#setData1-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getData1()](../../com.aspose.diagram/shape\#getData1--) adresine bakın |
| [setData2(String value)](#setData2-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getData2()](../../com.aspose.diagram/shape\#getData2--) adresine bakın |
| [setData3(String value)](#setData3-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getData3()](../../com.aspose.diagram/shape\#getData3--) adresine bakın |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/shape\#getDel--) adresine bakın |
| [setDiagram(Diagram value)](#setDiagram-com.aspose.diagram.Diagram-) | Bu özelliğin açıklaması için lütfen [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--) adresine bakın |
| [setEvent(Event value)](#setEvent-com.aspose.diagram.Event-) | Bu özelliğin açıklaması için lütfen [getEvent()](../../com.aspose.diagram/shape\#getEvent--) adresine bakın |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | Bu özelliğin açıklaması için lütfen [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--) adresine bakın |
| [setHeight(double height)](#setHeight-double-) | Şeklin yeni yüksekliğini ayarlar. |
| [setID(long value)](#setID-long-) | Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/shape\#getID--) adresine bakın |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | Bu özelliğin açıklaması için lütfen [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--) adresine bakın |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | Bu özelliğin açıklaması için lütfen [getMaster()](../../com.aspose.diagram/shape\#getMaster--) adresine bakın |
| [setMasterShape(Shape value)](#setMasterShape-com.aspose.diagram.Shape-) | Bu özelliğin açıklaması için lütfen [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--) adresine bakın |
| [setName(String value)](#setName-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/shape\#getName--) adresine bakın |
| [setNameU(String value)](#setNameU-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getNameU()](../../com.aspose.diagram/shape\#getNameU--) adresine bakın |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | Bu özelliğin açıklaması için lütfen [getPage()](../../com.aspose.diagram/shape\#getPage--) adresine bakın |
| [setParentShape(Shape value)](#setParentShape-com.aspose.diagram.Shape-) | Bu özelliğin açıklaması için lütfen [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--) adresine bakın |
| [setPresetTheme(int value)](#setPresetTheme-int-) | Bu şekle önceden ayarlanmış bir tema uygulayın |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | Bu şekle önceden ayarlanmış bir tema varyantı hızlı stilini uygulayın |
| [setPresetThemeStyleMatrics(int styleIndex, int colorIndex)](#setPresetThemeStyleMatrics-int-int-) | Bu şekle önceden ayarlanmış bir tema varyantı hızlı stilini uygulayın, şekil stilleri açılır listesindeki tema stilleri seçenekleri gibi |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | Bu şekle önceden ayarlanmış bir tema varyantı uygulayın |
| [setProps(PropCollection value)](#setProps-com.aspose.diagram.PropCollection-) | Bu özelliğin açıklaması için lütfen [getProps()](../../com.aspose.diagram/shape\#getProps--) adresine bakın |
| [setText(Text value)](#setText-com.aspose.diagram.Text-) | Bu özelliğin açıklaması için lütfen [getText()](../../com.aspose.diagram/shape\#getText--) adresine bakın |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | Bu özelliğin açıklaması için lütfen [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--) adresine bakın. |
| [setTwoD(boolean value)](#setTwoD-boolean-) | Bu özelliğin açıklaması için lütfen [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--) adresine bakın. |
| [setType(int value)](#setType-int-) | Bu özelliğin açıklaması için lütfen [getType()](../../com.aspose.diagram/shape\#getType--) adresine bakın. |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | Bu özelliğin açıklaması için lütfen [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--) adresine bakın. |
| [setWidth(double width)](#setWidth-double-) | Şeklin yeni genişliğini ayarlar. |
| [setXForm(XForm value)](#setXForm-com.aspose.diagram.XForm-) | Bu özelliğin açıklaması için lütfen [getXForm()](../../com.aspose.diagram/shape\#getXForm--) adresine bakın. |
| [setXForm1D(XForm1D value)](#setXForm1D-com.aspose.diagram.XForm1D-) | Bu özelliğin açıklaması için lütfen [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--) adresine bakın. |
| [toHTML(InputStream stream, HTMLSaveOptions options)](#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-) | Şeklin HTML'sini oluşturur ve belirtilen formatta bir akışa kaydeder. |
| [toHTML(OutputStream stream, HTMLSaveOptions options)](#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-) | Şeklin HTML'sini oluşturur ve belirtilen formatta bir akışa kaydeder. |
| [toHTML(String fileName, HTMLSaveOptions options)](#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-) | HTML'yi oluşturur ve bir dosyaya kaydeder. |
| [toImage(InputStream stream, ImageSaveOptions options)](#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-) | Şeklin görüntüsünü oluşturur ve belirtilen formatta bir akışa kaydeder. |
| [toImage(OutputStream stream, ImageSaveOptions options)](#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-) | Şeklin görüntüsünü oluşturur ve belirtilen formatta bir akışa kaydeder. |
| [toImage(String imageFile, ImageSaveOptions options)](#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-) | Şeklin görüntüsünü oluşturur ve bir dosyaya kaydeder. |
| [toPdf(InputStream stream)](#toPdf-java.io.InputStream-) | Şeklin PDF'ini oluşturur ve bir akışa kaydeder. |
| [toPdf(OutputStream stream)](#toPdf-java.io.OutputStream-) | Şeklin PDF'ini oluşturur ve bir akışa kaydeder. |
| [toPdf(String fileName)](#toPdf-java.lang.String-) | Şekli bir PDF dosyasına kaydeder. |
| [toString()](#toString--) |  |
| [toSvg(String fileName, SVGSaveOptions options)](#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-) | Şekli bir SVG dosyasına kaydeder. |
| [ungroup()](#ungroup--) | Şekli Gruplamadan Çıkar |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Shape() {#Shape--}
```
public Shape()
```


Yapıcı.

### bringForward() {#bringForward--}
```
public void bringForward()
```


Şekli z-sırasında bir konum ileri getirir.

### bringToFront() {#bringToFront--}
```
public void bringToFront()
```


Şekli z-sırasının önüne getirir.

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


Şekli sayfanın kapsamına göre ortalar

### connectedShapes(int flag, String categoryFilter) {#connectedShapes-int-java.lang.String-}
```
public long[] connectedShapes(int flag, String categoryFilter)
```


Şekle bağlı olan şekillerin tanımlayıcılarını (ID'leri) içeren bir dizi döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| bayrak | int | Bağlayıcıların yönlülüğüne göre döndürülen şekil kimlikleri dizisini filtreler. Olası değerler için Açıklamalara bakın Aspose.Diagram.ConnectedShapesFlags. |
| categoryFilter | java.lang.String | Döndürülen şekil kimlikleri dizisini, belirtilen categoryString ile eşleşen şekillerin kimlikleriyle sınırlayarak filtreler. |

**Returns:**
long[] - kimlikler dizisi long.
### convertToGroup() {#convertToGroup--}
```
public void convertToGroup()
```


Başka bir uygulamadan (bağlantılı veya gömülü bir nesne) bir seçimi veya nesneyi bir gruba dönüştürür.

### copy(Shape source) {#copy-com.aspose.diagram.Shape-}
```
public void copy(Shape source)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| source | [Shape](../../com.aspose.diagram/shape) | Kaynak şekil |

### dependsOnShapes() {#dependsOnShapes--}
```
public long[] dependsOnShapes()
```


Bir şekle bağımlı olan şekillerin tanımlayıcılarını içeren bir dizi döndürür.

**Returns:**
long[] - kimlikler dizisi long.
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
### getActiveXControl() {#getActiveXControl--}
```
public ActiveXControl getActiveXControl()
```


ActiveX denetimini alır.

**Returns:**
[ActiveXControl](../../com.aspose.diagram/activexcontrol)
### getActs() {#getActs--}
```
public ActCollection getActs()
```


Act öğelerinin bir koleksiyonunu içerir.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getAlign() {#getAlign--}
```
public Align getAlign()
```


Bir şeklin, yapıştırıldığı kılavuz veya kılavuz noktasına göre hizalamasını gösterir. Align öğesi yalnızca kılavuzlara veya kılavuz noktalarına yapıştırılmış şekiller için görünür.

**Returns:**
[Align](../../com.aspose.diagram/align)
### getChars() {#getChars--}
```
public CharCollection getChars()
```


Char öğelerinin bir koleksiyonunu içerir.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClippingPath() {#getClippingPath--}
```
public String getClippingPath()
```


Kırpma Yolu dize değerini içerir.

**Returns:**
java.lang.String
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


ConnectionABCD öğelerinin bir koleksiyonunu içerir.

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


Connection öğelerinin bir koleksiyonunu içerir.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getConnectorRule() {#getConnectorRule--}
```
public ConnectorRule getConnectorRule()
```


Şekle bağlı olan şekil kimliğini ve bağlantıyı içeren bir connectorRule döndürür.

**Returns:**
[ConnectorRule](../../com.aspose.diagram/connectorrule) - ConnectorRule.
### getConnectorsType() {#getConnectorsType--}
```
public int getConnectorsType()
```


Bağlayıcıların tipini al.

**Returns:**
int
### getContainerProperties() {#getContainerProperties--}
```
public ContainerProperties getContainerProperties()
```


Şeklin ContainerProperties özelliklerini içerir.

**Returns:**
[ContainerProperties](../../com.aspose.diagram/containerproperties)
### getControlData() {#getControlData--}
```
public byte[] getControlData()
```


Denetimin verilerini alır.

**Returns:**
byte[]
### getControls() {#getControls--}
```
public ControlCollection getControls()
```


Denetim öğelerinin bir koleksiyonunu içerir.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getData1() {#getData1--}
```
public String getData1()
```


Bir şekil hakkında ek bilgi sağlamak için kullanılan isteğe bağlı bir dize değerini içerir.

**Returns:**
java.lang.String
### getData2() {#getData2--}
```
public String getData2()
```


Bir şekil hakkında ek bilgi sağlamak için kullanılan isteğe bağlı bir dize değerini içerir.

**Returns:**
java.lang.String
### getData3() {#getData3--}
```
public String getData3()
```


Bir şekil hakkında ek bilgi sağlamak için kullanılan isteğe bağlı bir dize değerini içerir.

**Returns:**
java.lang.String
### getDel() {#getDel--}
```
public int getDel()
```


Yerel olarak öğenin silinip silinmediğini gösteren bir işaret. Değer 1, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getDiagram() {#getDiagram--}
```
public Diagram getDiagram()
```


Visio nesneleri hiyerarşisinin kök öğesi.

**Returns:**
[Diagram](../../com.aspose.diagram/diagram)
### getDisplayText() {#getDisplayText--}
```
public String getDisplayText()
```


Arayüzde görüntülenen metni al.

**Returns:**
java.lang.String
### getEvent() {#getEvent--}
```
public Event getEvent()
```


Şekil olaylarını kontrol eden formülleri belirten öğeleri içerir.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFields() {#getFields--}
```
public FieldCollection getFields()
```


Alan öğelerinin bir koleksiyonunu içerir.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getFill() {#getFill--}
```
public Fill getFill()
```


Şeklin ve şeklin gölgesinin mevcut dolgu biçimlendirme değerlerini, desen, ön plan rengi ve arka plan rengi dahil, içerir.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


Bu şeklin doldurma biçimlendirmesini devraldığı Stil Sayfası.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


Microsoft Visio belgesinde kullanılan başka bir programdan bir nesnenin genişlik ve yüksekliğini belirten öğeleri içerir. Ayrıca nesnenin görüntüsünün kenarları içinde ne kadar kaydırıldığını belirten öğeleri de içerir.

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


Windows metafile, bitmap veya OLE verisi gibi resim verilerinin MIME (Multipurpose Internet Mail Extensions) kodlu BLOB'unu içerir.

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getGeoms() {#getGeoms--}
```
public GeomCollection getGeoms()
```


Geom öğelerinin bir koleksiyonunu içerir.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getGroup() {#getGroup--}
```
public Group getGroup()
```


Şekilleri bir gruba ekleme, grup üyelerini taşıma ve grupları seçme şeklini kontrol eden öğeleri içerir.

**Returns:**
[Group](../../com.aspose.diagram/group)
### getHelp() {#getHelp--}
```
public Help getHelp()
```


Şekil öğesinin Yardım dosyası konusunu ve telif hakkı bilgilerini belirten öğeleri içerir.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getHyperlinks() {#getHyperlinks--}
```
public HyperlinkCollection getHyperlinks()
```


Hyperlink öğelerinin bir koleksiyonunu içerir.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getID() {#getID--}
```
public long getID()
```


Öğenin ebeveyn öğesi içindeki benzersiz kimliği.

**Returns:**
long
### getImage() {#getImage--}
```
public Image getImage()
```


Bir bitmap için gama, parlaklık, kontrast, bulanıklık, keskinleştirme, gürültü giderme ve şeffaflık değerlerini içerir.

**Returns:**
[Image](../../com.aspose.diagram/image)
### getInheritActs() {#getInheritActs--}
```
public ActCollection getInheritActs()
```


Ana şekil tarafından devralınan şeklin eylemlerini içerir.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getInheritChars() {#getInheritChars--}
```
public CharCollection getInheritChars()
```


Ana şekil tarafından devralınan şeklin karakter değerlerini içerir.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getInheritConnections() {#getInheritConnections--}
```
public ConnectionCollection getInheritConnections()
```


Ana şekil tarafından devralınan şeklin bağlantılarını içerir.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getInheritControls() {#getInheritControls--}
```
public ControlCollection getInheritControls()
```


Ana şekil tarafından devralınan şekil için denetimleri içerir.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getInheritEvent() {#getInheritEvent--}
```
public Event getInheritEvent()
```


Ana şekil tarafından devralınan şekil için Olayı içerir.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getInheritFields() {#getInheritFields--}
```
public FieldCollection getInheritFields()
```


Ana şekil tarafından devralınan şekil için alanları içerir.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getInheritFill() {#getInheritFill--}
```
public Fill getInheritFill()
```


Ana stil ve ana şekil tarafından devralınan şekil için dolgu biçimlendirme değerlerini içerir.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getInheritGeoms() {#getInheritGeoms--}
```
public GeomCollection getInheritGeoms()
```


Ana şekil tarafından devralınan şekil için Geoms değerlerini içerir.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getInheritGroup() {#getInheritGroup--}
```
public Group getInheritGroup()
```




**Returns:**
[Group](../../com.aspose.diagram/group)
### getInheritHelp() {#getInheritHelp--}
```
public Help getInheritHelp()
```


Ana şekil tarafından devralınan şekil için Yardımı içerir.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getInheritHyperlinks() {#getInheritHyperlinks--}
```
public HyperlinkCollection getInheritHyperlinks()
```


Ana şekil tarafından devralınan şekil için Hipermalinkleri içerir.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getInheritLayerMem() {#getInheritLayerMem--}
```
public LayerMem getInheritLayerMem()
```


Ana şekil tarafından devralınan şekil için LayerMem'i içerir.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getInheritLayout() {#getInheritLayout--}
```
public Layout getInheritLayout()
```


Ana şekil tarafından devralınan şekil için Düzeni içerir.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getInheritLine() {#getInheritLine--}
```
public Line getInheritLine()
```


Ana stil ve ana şekil tarafından devralınan şekil için çizgi biçimlendirme değerlerini içerir.

**Returns:**
[Line](../../com.aspose.diagram/line)
### getInheritMisc() {#getInheritMisc--}
```
public Misc getInheritMisc()
```


Ana şekil tarafından devralınan şekil için Misc'i içerir.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getInheritParas() {#getInheritParas--}
```
public ParaCollection getInheritParas()
```


Ana stil ve ana şekil tarafından devralınan şekil için paras'ı içerir.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getInheritProps() {#getInheritProps--}
```
public PropCollection getInheritProps()
```


Ana şekil tarafından devralınan şekil için props'ı içerir.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getInheritProtection() {#getInheritProtection--}
```
public Protection getInheritProtection()
```


Ana şekil tarafından devralınan şekil için Koruma'yı içerir.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getInheritScratchs() {#getInheritScratchs--}
```
public ScratchCollection getInheritScratchs()
```


Ana şekil tarafından devralınan şekil için scratchs'ı içerir.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getInheritTabs() {#getInheritTabs--}
```
public TabsCollection getInheritTabs()
```


Ana stil ve ana şekil tarafından devralınan şekil için sekmeleri içerir.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getInheritTextBlock() {#getInheritTextBlock--}
```
public TextBlock getInheritTextBlock()
```


Ana stil ve ana şekil tarafından devralınan şekil için textblock değerlerini içerir.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getInheritTextXForm() {#getInheritTextXForm--}
```
public TextXForm getInheritTextXForm()
```


Ana stil ve ana şekil tarafından devralınan şekil için textxform değerlerini içerir.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getInheritUsers() {#getInheritUsers--}
```
public UserCollection getInheritUsers()
```


Ana şekil tarafından devralınan şekil için kullanıcıları içerir.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getInheritXForm() {#getInheritXForm--}
```
public XForm getInheritXForm()
```




**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getInheritXForm1D() {#getInheritXForm1D--}
```
public XForm1D getInheritXForm1D()
```




**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getLayerMem() {#getLayerMem--}
```
public LayerMem getLayerMem()
```


Şeklin atandığı her katmanı belirten LayerMember öğesini içerir.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getLayout() {#getLayout--}
```
public Layout getLayout()
```


Şekil yerleşimini ve bağlayıcı yönlendirme ayarlarını kontrol eden öğeleri içerir.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getLine() {#getLine--}
```
public Line getLine()
```


Bir şeklin çizgi özelliklerini kontrol eden öğeleri içerir, örneğin desen, kalınlık ve renk. Bu öğeler, çizgi uçlarının biçimlendirilip biçimlendirilmediğini (örneğin bir ok başı ile), çizgi ucu biçimlerinin boyutunu, çizgiye uygulanan yuvarlama çemberinin yarıçapını ve çizgi uç stili (yuvarlak veya kare) belirler.

**Returns:**
[Line](../../com.aspose.diagram/line)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


Bu şeklin çizgi biçimlendirmesini devraldığı Stil Sayfası

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMaster() {#getMaster--}
```
public Master getMaster()
```


Şeklin verilerini devraldığı Ana Şekil.

**Returns:**
[Master](../../com.aspose.diagram/master)
### getMasterShape() {#getMasterShape--}
```
public Shape getMasterShape()
```


Bu öznitelik yalnızca bir grup şeklinin üyesi olan ve grubun bir ana şeklin örneği olduğu şekillerde bulunabilir. Öznitelik, ana şekildeki ilgili alt şekle referans veren bir kimlik içerir.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getMisc() {#getMisc--}
```
public Misc getMisc()
```


Şekil öğesinin Yardım dosyası konusunu ve telif hakkı bilgilerini belirten öğeleri içerir.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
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
### getOneD() {#getOneD--}
```
public boolean getOneD()
```


Şeklin tek boyutlu (1-D) bir nesne olarak davranıp davranmadığını belirler. Salt okunur.

**Returns:**
boolean
### getPage() {#getPage--}
```
public Page getPage()
```


Visio nesneleri hiyerarşisinin kök öğesi.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


Para öğelerinin bir koleksiyonunu içerir.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getParentShape() {#getParentShape--}
```
public Shape getParentShape()
```


Şeklin ebeveyni.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getProps() {#getProps--}
```
public PropCollection getProps()
```


Prop öğelerinin bir koleksiyonunu içerir.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


Kilitleme, şekle istem dışı yapılan değişiklikleri önlemeye yardımcı olur ancak Microsoft Visio'nun diğer durumlarda değerleri sıfırlamasını engellemez. Ayrıca ShapeSheet penceresinde yapılan değişikliklere karşı koruma sağlamaz.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getPureText() {#getPureText--}
```
public String getPureText()
```


Metin dizesini al

**Returns:**
java.lang.String
### getRelationFlag(Shape shape) {#getRelationFlag-com.aspose.diagram.Shape-}
```
public int getRelationFlag(Shape shape)
```


Bir şeklin diğer şekle olan ilişkisini temsil eden RelationFlag döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | Şekil |

**Returns:**
int
### getRelationShapeCollection() {#getRelationShapeCollection--}
```
public RelationShapeCollection getRelationShapeCollection()
```


Bir şeklin ilişkili şekillerini temsil eden RelationShapeCollection döndürür.

**Returns:**
[RelationShapeCollection](../../com.aspose.diagram/relationshapecollection)
### getRootShape() {#getRootShape--}
```
public Shape getRootShape()
```


Bu şekil bir ana örneğin parçasıysa, örneğin üst düzey şekli döndürür. Salt okunur.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getScratchs() {#getScratchs--}
```
public ScratchCollection getScratchs()
```


Scratch öğelerinin bir koleksiyonunu içerir.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Shape öğelerinden oluşan bir koleksiyon içerir.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmartTagDefs() {#getSmartTagDefs--}
```
public SmartTagDefCollection getSmartTagDefs()
```


SmartTagDef öğelerinin bir koleksiyonunu içerir.

**Returns:**
[SmartTagDefCollection](../../com.aspose.diagram/smarttagdefcollection)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


Tab öğelerinin bir koleksiyonunu içerir.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getText() {#getText--}
```
public Text getText()
```


Bir şeklin metnini içerir.

**Returns:**
[Text](../../com.aspose.diagram/text)
### getTextBlock() {#getTextBlock--}
```
public TextBlock getTextBlock()
```


Bir şeklin metin bloğundaki metnin hizalamasını, kenar boşluklarını ve varsayılan sekme duraklama konumlarını belirten öğeleri içerir.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


Bu şeklin metin biçimlendirmesini devraldığı StyleSheet.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getTextXForm() {#getTextXForm--}
```
public TextXForm getTextXForm()
```


Bir şeklin metin bloğu hakkında konumlandırma bilgilerini belirten öğeleri içerir.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getThreeDFormat() {#getThreeDFormat--}
```
public ThreeDFormat getThreeDFormat()
```


ThreeDFormat değerini alır.

**Returns:**
[ThreeDFormat](../../com.aspose.diagram/threedformat)
### getTwoD() {#getTwoD--}
```
public boolean getTwoD()
```


Şeklin iki boyutlu (2-D) bir nesne gibi davranıp davranmadığını belirler.

**Returns:**
boolean
### getType() {#getType--}
```
public int getType()
```


Bir şeklin türü. Aşağıdaki değerlerden biri olabilir: Group, Shape, Guide veya Foreign.

**Returns:**
int
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


Şekle atanan bir GUID (küresel benzersiz tanımlayıcı).

**Returns:**
java.util.UUID
### getUsers() {#getUsers--}
```
public UserCollection getUsers()
```


User öğelerinin bir koleksiyonunu içerir.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getXForm() {#getXForm--}
```
public XForm getXForm()
```


Bir şekil hakkında genel konumlandırma bilgilerini belirten öğeleri içerir.

**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getXForm1D() {#getXForm1D--}
```
public XForm1D getXForm1D()
```


1-D şeklin başlangıç ve bitiş noktasının x ve y koordinatlarını içerir. Bu öğe yalnızca 1-D şekiller için görünür.

**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getZOrderIndex() {#getZOrderIndex--}
```
public int getZOrderIndex()
```


Kılavuz şekli dışındaki bir şeklin z-sırasındaki indeksini döndürür.

**Returns:**
int
### gluedShapes(int flag, String categoryFilter, Shape otherShape) {#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-}
```
public long[] gluedShapes(int flag, String categoryFilter, Shape otherShape)
```


Bir şekle yapıştırılmış şekillerin tanımlayıcılarını içeren bir dizi döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| bayrak | int | Şekillerin dönüşüm noktalarının boyutluluğu ve yönlülüğü döndürülmek üzere. Olası değerler için Açıklamalara bakın Aspose.Diagram.GluedShapesFlags. |
| categoryFilter | java.lang.String | Döndürülen şekil kimlikleri dizisini, belirtilen categoryString ile eşleşen şekillerin kimlikleriyle sınırlayarak filtreler. |
| otherShape | [Shape](../../com.aspose.diagram/shape) | İsteğe bağlı: döndürülen şekillerin ayrıca yapıştırılması gereken ek şekil, [Shape](../../com.aspose.diagram/shape) veya null olabilir. |

**Returns:**
long[] - kimlikler dizisi long.
### hasThemeColor() {#hasThemeColor--}
```
public boolean hasThemeColor()
```


Şeklin tema rengine sahip olup olmadığını alır.

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isConnected(Shape shape) {#isConnected-com.aspose.diagram.Shape-}
```
public boolean isConnected(Shape shape)
```


Bu iki şeklin bağlanıp bağlanmadığını gösterir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | şekil |

**Returns:**
boolean
### isContain(Shape shape) {#isContain-com.aspose.diagram.Shape-}
```
public boolean isContain(Shape shape)
```


Bu şeklin başka bir şekli içerip içermediğini gösterir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### isGlued(Shape shape) {#isGlued-com.aspose.diagram.Shape-}
```
public boolean isGlued(Shape shape)
```


Bu iki şeklin yapıştırılıp yapıştırılmadığını gösterir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | şekil |

**Returns:**
boolean
### isInGroup() {#isInGroup--}
```
public boolean isInGroup()
```


Bu şeklin bir grup şeklin içinde olup olmadığını gösterir.

**Returns:**
boolean
### isIntersect(Shape shape) {#isIntersect-com.aspose.diagram.Shape-}
```
public boolean isIntersect(Shape shape)
```


Bu şeklin başka bir şekle kesişip kesişmediğini gösterir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### move(double dX, double dY) {#move-double-double-}
```
public void move(double dX, double dY)
```


Şekli mevcut konumundan dX ve dY inç kadar hareket ettirir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| dX | double | X ofsetdouble. |
| dY | double | Y ofsetdouble. |

### moveTo(double newPinX, double newPinY) {#moveTo-double-double-}
```
public void moveTo(double newPinX, double newPinY)
```


Şekli sayfadaki yeni mutlak konuma taşır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| newPinX | double | Şeklin piminin (dönme merkezi) yeni x-koordinatı, ebeveyninin kökenine göre. double. |
| newPinY | double | Şeklin piminin (dönme merkezi) yeni y-koordinatı, ebeveyninin kökenine göre. double. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### refreshData() {#refreshData--}
```
public void refreshData()
```




### refreshData(CalculateOptions options) {#refreshData-com.aspose.diagram.CalculateOptions-}
```
public void refreshData(CalculateOptions options)
```


Şeklin konumunu, xform, bağlantı ve geom dahil olmak üzere, şeklin metni veya diğerleri değiştirildiğinde yeniler. Şeklin metni gibi şekil verilerini toplayıp ardından şeklin konumunu hesaplayacağız. Bu yöntem yalnızca şekil verilerini yenilemek için kullanılır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| options | [CalculateOptions](../../com.aspose.diagram/calculateoptions) |  |

### replaceText(String text, String replaceText) {#replaceText-java.lang.String-java.lang.String-}
```
public void replaceText(String text, String replaceText)
```


Bir şeklin metin dizesini değiştirir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | java.lang.String |  |
| replaceText | java.lang.String |  |

### sendBackward() {#sendBackward--}
```
public void sendBackward()
```


Şekli z-sırasında bir konum geriye hareket ettirir.

### sendToBack() {#sendToBack--}
```
public void sendToBack()
```


Şekli z-sırasının sonuna (arka tarafa) taşır.

### setAngle(double angle) {#setAngle-double-}
```
public void setAngle(double angle)
```


Şeklin yeni açısını ayarlar. Açının birimi radyandır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| angle | double | Yeni açı, birimi radyan olup derece değildirdouble. |

### setClippingPath(String value) {#setClippingPath-java.lang.String-}
```
public void setClippingPath(String value)
```


Bu özelliğin açıklaması için lütfen [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setConnectorJumpValue(int code, int style) {#setConnectorJumpValue-int-int-}
```
public void setConnectorJumpValue(int code, int style)
```


Bağlayıcı için Jump kod değeri ve Jump stil değeri ayarlayın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kod | int | Jump Kod Değeri |
| stil | int | Jump Kod Stili |

### setConnectorsType(int type) {#setConnectorsType-int-}
```
public void setConnectorsType(int type)
```


Bağlayıcıların türünü ayarlayın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tür | int | Bağlayıcılar tür değeri |

### setContainerProperties(ContainerProperties value) {#setContainerProperties-com.aspose.diagram.ContainerProperties-}
```
public void setContainerProperties(ContainerProperties value)
```


Bu özelliğin açıklaması için lütfen [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ContainerProperties](../../com.aspose.diagram/containerproperties) |  |

### setData1(String value) {#setData1-java.lang.String-}
```
public void setData1(String value)
```


Bu özelliğin açıklaması için lütfen [getData1()](../../com.aspose.diagram/shape\#getData1--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setData2(String value) {#setData2-java.lang.String-}
```
public void setData2(String value)
```


Bu özelliğin açıklaması için lütfen [getData2()](../../com.aspose.diagram/shape\#getData2--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setData3(String value) {#setData3-java.lang.String-}
```
public void setData3(String value)
```


Bu özelliğin açıklaması için lütfen [getData3()](../../com.aspose.diagram/shape\#getData3--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/shape\#getDel--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setDiagram(Diagram value) {#setDiagram-com.aspose.diagram.Diagram-}
```
public void setDiagram(Diagram value)
```


Bu özelliğin açıklaması için lütfen [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Diagram](../../com.aspose.diagram/diagram) |  |

### setEvent(Event value) {#setEvent-com.aspose.diagram.Event-}
```
public void setEvent(Event value)
```


Bu özelliğin açıklaması için lütfen [getEvent()](../../com.aspose.diagram/shape\#getEvent--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Event](../../com.aspose.diagram/event) |  |

### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


Bu özelliğin açıklaması için lütfen [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setHeight(double height) {#setHeight-double-}
```
public void setHeight(double height)
```


Şeklin yeni yüksekliğini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yükseklik | double | Yeni yükseklikdouble. |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/shape\#getID--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


Bu özelliğin açıklaması için lütfen [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


Bu özelliğin açıklaması için lütfen [getMaster()](../../com.aspose.diagram/shape\#getMaster--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setMasterShape(Shape value) {#setMasterShape-com.aspose.diagram.Shape-}
```
public void setMasterShape(Shape value)
```


Bu özelliğin açıklaması için lütfen [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/shape\#getName--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Bu özelliğin açıklaması için lütfen [getNameU()](../../com.aspose.diagram/shape\#getNameU--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


Bu özelliğin açıklaması için lütfen [getPage()](../../com.aspose.diagram/shape\#getPage--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentShape(Shape value) {#setParentShape-com.aspose.diagram.Shape-}
```
public void setParentShape(Shape value)
```


Bu özelliğin açıklaması için lütfen [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


Bu şekle önceden ayarlanmış bir tema uygulayın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


Bu şekle önceden ayarlanmış bir tema varyantı hızlı stilini uygulayın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPresetThemeStyleMatrics(int styleIndex, int colorIndex) {#setPresetThemeStyleMatrics-int-int-}
```
public void setPresetThemeStyleMatrics(int styleIndex, int colorIndex)
```


Bu şekle önceden ayarlanmış bir tema varyantı hızlı stilini uygulayın, şekil stilleri açılır listesindeki tema stilleri seçenekleri gibi

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| styleIndex | int | stil matrislerinin satırı |
| colorIndex | int | stil matrislerinin sütunu |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


Bu şekle önceden ayarlanmış bir tema varyantı uygulayın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setProps(PropCollection value) {#setProps-com.aspose.diagram.PropCollection-}
```
public void setProps(PropCollection value)
```


Bu özelliğin açıklaması için lütfen [getProps()](../../com.aspose.diagram/shape\#getProps--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [PropCollection](../../com.aspose.diagram/propcollection) |  |

### setText(Text value) {#setText-com.aspose.diagram.Text-}
```
public void setText(Text value)
```


Bu özelliğin açıklaması için lütfen [getText()](../../com.aspose.diagram/shape\#getText--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Text](../../com.aspose.diagram/text) |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


Bu özelliğin açıklaması için lütfen [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setTwoD(boolean value) {#setTwoD-boolean-}
```
public void setTwoD(boolean value)
```


Bu özelliğin açıklaması için lütfen [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setType(int value) {#setType-int-}
```
public void setType(int value)
```


Bu özelliğin açıklaması için lütfen [getType()](../../com.aspose.diagram/shape\#getType--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


Bu özelliğin açıklaması için lütfen [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.util.UUID |  |

### setWidth(double width) {#setWidth-double-}
```
public void setWidth(double width)
```


Şeklin yeni genişliğini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| genişlik | double | Yeni widthdouble. |

### setXForm(XForm value) {#setXForm-com.aspose.diagram.XForm-}
```
public void setXForm(XForm value)
```


Bu özelliğin açıklaması için lütfen [getXForm()](../../com.aspose.diagram/shape\#getXForm--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [XForm](../../com.aspose.diagram/xform) |  |

### setXForm1D(XForm1D value) {#setXForm1D-com.aspose.diagram.XForm1D-}
```
public void setXForm1D(XForm1D value)
```


Bu özelliğin açıklaması için lütfen [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [XForm1D](../../com.aspose.diagram/xform1d) |  |

### toHTML(InputStream stream, HTMLSaveOptions options) {#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(InputStream stream, HTMLSaveOptions options)
```


Şeklin HTML'sini oluşturur ve belirtilen formatta bir akışa kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.InputStream | Çıktı akışı. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Ek HTML oluşturma seçenekleri |

### toHTML(OutputStream stream, HTMLSaveOptions options) {#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(OutputStream stream, HTMLSaveOptions options)
```


Şeklin HTML'sini oluşturur ve belirtilen formatta bir akışa kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.OutputStream | Çıktı akışı. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Ek HTML oluşturma seçenekleri |

### toHTML(String fileName, HTMLSaveOptions options) {#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(String fileName, HTMLSaveOptions options)
```


HTML'yi oluşturur ve bir dosyaya kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fileName | java.lang.String | Tam yol içeren dosya adı. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | HTML kaydetme seçenekleri |

### toImage(InputStream stream, ImageSaveOptions options) {#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(InputStream stream, ImageSaveOptions options)
```


Şeklin görüntüsünü oluşturur ve belirtilen formatta bir akışa kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.InputStream | Çıktı akışı. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Ek görüntü oluşturma seçenekleri |

### toImage(OutputStream stream, ImageSaveOptions options) {#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(OutputStream stream, ImageSaveOptions options)
```


Şeklin görüntüsünü oluşturur ve belirtilen formatta bir akışa kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.OutputStream | Çıktı akışı. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Ek görüntü oluşturma seçenekleri |

### toImage(String imageFile, ImageSaveOptions options) {#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(String imageFile, ImageSaveOptions options)
```


Şekil görüntüsünü oluşturur ve bir dosyaya kaydeder. Dosya adının uzantısı görüntünün formatını belirler.

Görüntünün formatı, dosya adının uzantısı kullanılarak belirtilir. Örneğin, "myfile.png" belirtirseniz, görüntü PNG formatında kaydedilir. Aşağıdaki dosya uzantıları tanınır: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| imageFile | java.lang.String | Tam yol içeren görüntü dosya adı. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Ek görüntü oluşturma seçenekleri |

### toPdf(InputStream stream) {#toPdf-java.io.InputStream-}
```
public void toPdf(InputStream stream)
```


Şeklin PDF'ini oluşturur ve bir akışa kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.InputStream | Çıktı akışı. |

### toPdf(OutputStream stream) {#toPdf-java.io.OutputStream-}
```
public void toPdf(OutputStream stream)
```


Şeklin PDF'ini oluşturur ve bir akışa kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.OutputStream | Çıktı akışı. |

### toPdf(String fileName) {#toPdf-java.lang.String-}
```
public void toPdf(String fileName)
```


Şekli bir PDF dosyasına kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fileName | java.lang.String | tam yol içeren pdf dosya adı |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toSvg(String fileName, SVGSaveOptions options) {#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-}
```
public void toSvg(String fileName, SVGSaveOptions options)
```


Şekli bir SVG dosyasına kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fileName | java.lang.String | tam yol içeren svg dosya adı |
| options | [SVGSaveOptions](../../com.aspose.diagram/svgsaveoptions) | Svg kaydetme seçenekleri |

### ungroup() {#ungroup--}
```
public void ungroup()
```


Şekli Gruplamadan Çıkar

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

