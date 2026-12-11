---
title: "Pencere"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Microsoft Visio örneğinde açık bir pencereyi temsil eder."
type: docs
weight: 468
url: /tr/java/com.aspose.diagram/window/
---

**Inheritance:**
java.lang.Object
```
public class Window
```

Microsoft Visio örneğinde açık bir pencereyi temsil eder. Bu öğe, DatadiagramML dosyası Visio tarafından ilk kez açıldığında uygulama çalışma alanında bir kullanıcı arayüzü penceresini tam olarak yeniden oluşturmak için gerekli bilgileri içerir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Window()](#Window--) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getContainer()](#getContainer--) | Kapsayıcının kimliği: Sayfa, Çalışma Sayfası veya Master. |
| [getContainerType()](#getContainerType--) | Aşağıdaki değerlerden biri olabilir: Document, Page veya Master. |
| [getDocument()](#getDocument--) | Bu pencerede görüntülenen belgenin dosya yolu. |
| [getDynamicGridEnabled()](#getDynamicGridEnabled--) | Dinamik ızgara özelliğinin bir belge veya pencere için etkin olup olmadığını belirtir. |
| [getGlueSettings()](#getGlueSettings--) | Belge içinde yapıştırma etkin olduğunda şekillerin yapıştığı nesneleri belirtir. |
| [getID()](#getID--) | Öğenin ebeveyn öğesi içindeki benzersiz kimliği. |
| [getMaster()](#getMaster--) | Bu pencere bir master gösteriyorsa Master kimliği. |
| [getPage()](#getPage--) | Bu pencere bir sayfa gösteriyorsa Sayfa kimliği. |
| [getParentWindow()](#getParentWindow--) | Bu şablon penceresinin bulunduğu pencerenin kimliği. |
| [getReadOnly()](#getReadOnly--) | Bu şablon bir belge şablonu değilse sadece okuma bayrağı. |
| [getSheet()](#getSheet--) | Kapsayıcıdaki çalışma sayfasının kimliği. |
| [getShowConnectionPoints()](#getShowConnectionPoints--) | Bir pencerede bağlantı noktalarının gösterilip gösterilmeyeceğini belirtir. |
| [getShowGrid()](#getShowGrid--) | Çizim penceresinde bir ızgaranın gösterilip gösterilmeyeceğini belirtir. |
| [getShowGuides()](#getShowGuides--) | Çizim penceresinde kılavuzların gösterilip gösterilmeyeceğini belirtir. |
| [getShowPageBreaks()](#getShowPageBreaks--) | Bir pencerede sayfa sonlarının gösterilip gösterilmeyeceğini belirtir. |
| [getShowRulers()](#getShowRulers--) | Çizim penceresinde cetvellerin gösterilip gösterilmeyeceğini belirtir. |
| [getSnapAngles()](#getSnapAngles--) | SnapAngle öğelerinin bir koleksiyonunu içerir. |
| [getSnapExtensions()](#getSnapExtensions--) | Etkin pencere için belirli bir yakalama uzantı ayarının etkinleştirilip etkinleştirilmediğini belirtir. |
| [getSnapSettings()](#getSnapSettings--) | Pencere içinde yakalama etkin olduğunda şekillerin yapıştığı nesneleri belirtir. |
| [getStencilGroup()](#getStencilGroup--) | Pencerenin üye olduğu birleştirilmiş şablon pencereler grubunu belirtir. |
| [getStencilGroupPos()](#getStencilGroupPos--) | Bir pencere içindeki bir grup içinde şablonun göreli konumunu belirten bir tam sayı içerir. |
| [getTabSplitterPos()](#getTabSplitterPos--) | Bir çizim penceresinin sayfa sekmesi denetiminin genişliğini (çizim penceresinin toplam genişliğinin bir kesri olarak) belirtir. |
| [getViewCenterX()](#getViewCenterX--) | İsteğe bağlı çift. |
| [getViewCenterY()](#getViewCenterY--) | İsteğe bağlı çift. |
| [getViewScale()](#getViewScale--) | İsteğe bağlı çift. |
| [getWindowHeight()](#getWindowHeight--) | Pencere dikdörtgeninin yüksekliği. |
| [getWindowLeft()](#getWindowLeft--) | Pencere dikdörtgeninin sol koordinatı. |
| [getWindowState()](#getWindowState--) | Bu öznitelik aşağıdaki değerlerin toplamı olabilir. |
| [getWindowTop()](#getWindowTop--) | Pencere dikdörtgeninin üst koordinatı. |
| [getWindowType()](#getWindowType--) | Aşağıdakilerden biri olabilecek bir enum değeri: Drawing, Sheet, Stencil veya Icon. WindowType='Stencil' olan bir Window öğesi, üst pencere çizim penceresinden (WindowType='Drawing') sonra ve diğer çizim pencere öğelerinden önce görünmelidir. |
| [getWindowWidth()](#getWindowWidth--) | Pencere dikdörtgeninin genişliği. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setContainer(int value)](#setContainer-int-) | Bu özelliğin açıklaması için lütfen [getContainer()](../../com.aspose.diagram/window\#getContainer--) bakınız. |
| [setContainerType(int value)](#setContainerType-int-) | Bu özelliğin açıklaması için lütfen [getContainerType()](../../com.aspose.diagram/window\#getContainerType--) bakınız. |
| [setDocument(String value)](#setDocument-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getDocument()](../../com.aspose.diagram/window\#getDocument--) bakınız. |
| [setDynamicGridEnabled(int value)](#setDynamicGridEnabled-int-) | Bu özelliğin açıklaması için lütfen [getDynamicGridEnabled()](../../com.aspose.diagram/window\#getDynamicGridEnabled--) bakınız. |
| [setGlueSettings(int value)](#setGlueSettings-int-) | Bu özelliğin açıklaması için lütfen [getGlueSettings()](../../com.aspose.diagram/window\#getGlueSettings--) bakınız. |
| [setID(int value)](#setID-int-) | Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/window\#getID--) bakınız. |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | Bu özelliğin açıklaması için lütfen [getMaster()](../../com.aspose.diagram/window\#getMaster--) bakınız. |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | Bu özelliğin açıklaması için lütfen [getPage()](../../com.aspose.diagram/window\#getPage--) bakınız. |
| [setParentWindow(int value)](#setParentWindow-int-) | Bu özelliğin açıklaması için lütfen [getParentWindow()](../../com.aspose.diagram/window\#getParentWindow--) bakınız. |
| [setReadOnly(int value)](#setReadOnly-int-) | Bu özelliğin açıklaması için lütfen [getReadOnly()](../../com.aspose.diagram/window\#getReadOnly--) bakınız. |
| [setSheet(int value)](#setSheet-int-) | Bu özelliğin açıklaması için lütfen [getSheet()](../../com.aspose.diagram/window\#getSheet--) bakınız. |
| [setShowConnectionPoints(int value)](#setShowConnectionPoints-int-) | Bu özelliğin açıklaması için lütfen [getShowConnectionPoints()](../../com.aspose.diagram/window\#getShowConnectionPoints--) bakınız. |
| [setShowGrid(int value)](#setShowGrid-int-) | Bu özelliğin açıklaması için lütfen [getShowGrid()](../../com.aspose.diagram/window\#getShowGrid--) bakınız. |
| [setShowGuides(int value)](#setShowGuides-int-) | Bu özelliğin açıklaması için lütfen [getShowGuides()](../../com.aspose.diagram/window\#getShowGuides--) bakınız. |
| [setShowPageBreaks(int value)](#setShowPageBreaks-int-) | Bu özelliğin açıklaması için lütfen [getShowPageBreaks()](../../com.aspose.diagram/window\#getShowPageBreaks--) bakınız. |
| [setShowRulers(int value)](#setShowRulers-int-) | Bu özelliğin açıklaması için lütfen [getShowRulers()](../../com.aspose.diagram/window\#getShowRulers--) adresine bakın. |
| [setSnapExtensions(int value)](#setSnapExtensions-int-) | Bu özelliğin açıklaması için lütfen [getSnapExtensions()](../../com.aspose.diagram/window\#getSnapExtensions--) adresine bakın. |
| [setSnapSettings(int value)](#setSnapSettings-int-) | Bu özelliğin açıklaması için lütfen [getSnapSettings()](../../com.aspose.diagram/window\#getSnapSettings--) adresine bakın. |
| [setStencilGroup(String value)](#setStencilGroup-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getStencilGroup()](../../com.aspose.diagram/window\#getStencilGroup--) adresine bakın. |
| [setStencilGroupPos(int value)](#setStencilGroupPos-int-) | Bu özelliğin açıklaması için lütfen [getStencilGroupPos()](../../com.aspose.diagram/window\#getStencilGroupPos--) adresine bakın. |
| [setTabSplitterPos(double value)](#setTabSplitterPos-double-) | Bu özelliğin açıklaması için lütfen [getTabSplitterPos()](../../com.aspose.diagram/window\#getTabSplitterPos--) adresine bakın. |
| [setViewCenterX(double value)](#setViewCenterX-double-) | Bu özelliğin açıklaması için lütfen [getViewCenterX()](../../com.aspose.diagram/window\#getViewCenterX--) adresine bakın. |
| [setViewCenterY(double value)](#setViewCenterY-double-) | Bu özelliğin açıklaması için lütfen [getViewCenterY()](../../com.aspose.diagram/window\#getViewCenterY--) adresine bakın. |
| [setViewScale(double value)](#setViewScale-double-) | Bu özelliğin açıklaması için lütfen [getViewScale()](../../com.aspose.diagram/window\#getViewScale--) adresine bakın. |
| [setWindowHeight(long value)](#setWindowHeight-long-) | Bu özelliğin açıklaması için lütfen [getWindowHeight()](../../com.aspose.diagram/window\#getWindowHeight--) adresine bakın. |
| [setWindowLeft(int value)](#setWindowLeft-int-) | Bu özelliğin açıklaması için lütfen [getWindowLeft()](../../com.aspose.diagram/window\#getWindowLeft--) adresine bakın. |
| [setWindowState(int value)](#setWindowState-int-) | Bu özelliğin açıklaması için lütfen [getWindowState()](../../com.aspose.diagram/window\#getWindowState--) adresine bakın. |
| [setWindowTop(int value)](#setWindowTop-int-) | Bu özelliğin açıklaması için lütfen [getWindowTop()](../../com.aspose.diagram/window\#getWindowTop--) adresine bakın. |
| [setWindowType(int value)](#setWindowType-int-) | Bu özelliğin açıklaması için lütfen [getWindowType()](../../com.aspose.diagram/window\#getWindowType--) adresine bakın. |
| [setWindowWidth(long value)](#setWindowWidth-long-) | Bu özelliğin açıklaması için lütfen [getWindowWidth()](../../com.aspose.diagram/window\#getWindowWidth--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Window() {#Window--}
```
public Window()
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getContainer() {#getContainer--}
```
public int getContainer()
```


Kapsayıcının kimliği: Page, Sheet veya Master. Yalnızca ContainerType belirtilmişse ilgili ve gereklidir.

**Returns:**
int
### getContainerType() {#getContainerType--}
```
public int getContainerType()
```


Aşağıdaki değerlerden biri olabilir: Document, Page veya Master. Yalnızca WindowType, Drawing veya Sheet olarak belirtildiğinde geçerlidir.

**Returns:**
int
### getDocument() {#getDocument--}
```
public String getDocument()
```


Bu pencerede görüntülenen belgenin dosya yolu. Bu öznitelik, WindowType değeri Stencil olarak belirtilen pencereler için ilgilidir.

**Returns:**
java.lang.String
### getDynamicGridEnabled() {#getDynamicGridEnabled--}
```
public int getDynamicGridEnabled()
```


Dinamik ızgara özelliğinin bir belge veya pencere için etkin olup olmadığını belirtir.

**Returns:**
int
### getGlueSettings() {#getGlueSettings--}
```
public int getGlueSettings()
```


Belge içinde yapıştırma etkin olduğunda şekillerin yapıştığı nesneleri belirtir.

**Returns:**
int
### getID() {#getID--}
```
public int getID()
```


Öğenin ebeveyn öğesi içindeki benzersiz kimliği.

**Returns:**
int
### getMaster() {#getMaster--}
```
public Master getMaster()
```


Bu pencere bir master gösteriyorsa Master kimliği.

**Returns:**
[Master](../../com.aspose.diagram/master)
### getPage() {#getPage--}
```
public Page getPage()
```


Bu pencere bir sayfa gösteriyorsa sayfa kimliği. Yalnızca WindowType değeri Drawing ve ContainerType değeri Page olarak belirtildiğinde geçerlidir.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParentWindow() {#getParentWindow--}
```
public int getParentWindow()
```


Bu şablon penceresinin bulunduğu pencerenin kimliği. Yalnızca WindowType değeri Stencil olarak belirtildiğinde geçerlidir.

**Returns:**
int
### getReadOnly() {#getReadOnly--}
```
public int getReadOnly()
```


Bu şablon bir belge şablonu değilse sadece okuma bayrağı.

**Returns:**
int
### getSheet() {#getSheet--}
```
public int getSheet()
```


Kapsayıcıdaki sayfa (sheet) kimliği. Yalnızca Container değeri Sheet olarak belirtildiğinde geçerlidir.

**Returns:**
int
### getShowConnectionPoints() {#getShowConnectionPoints--}
```
public int getShowConnectionPoints()
```


Bir pencerede bağlantı noktalarının gösterilip gösterilmeyeceğini belirtir.

**Returns:**
int
### getShowGrid() {#getShowGrid--}
```
public int getShowGrid()
```


Çizim penceresinde bir ızgaranın gösterilip gösterilmeyeceğini belirtir.

**Returns:**
int
### getShowGuides() {#getShowGuides--}
```
public int getShowGuides()
```


Çizim penceresinde kılavuzların gösterilip gösterilmeyeceğini belirtir.

**Returns:**
int
### getShowPageBreaks() {#getShowPageBreaks--}
```
public int getShowPageBreaks()
```


Bir pencerede sayfa sonlarının gösterilip gösterilmeyeceğini belirtir.

**Returns:**
int
### getShowRulers() {#getShowRulers--}
```
public int getShowRulers()
```


Çizim penceresinde cetvellerin gösterilip gösterilmeyeceğini belirtir.

**Returns:**
int
### getSnapAngles() {#getSnapAngles--}
```
public FloatPointNumCollection getSnapAngles()
```


SnapAngle öğelerinin bir koleksiyonunu içerir.

**Returns:**
[FloatPointNumCollection](../../com.aspose.diagram/floatpointnumcollection)
### getSnapExtensions() {#getSnapExtensions--}
```
public int getSnapExtensions()
```


Aktif pencere için belirli bir yakalama uzantısı ayarının etkin veya devre dışı olduğunu belirtir. Değer, aşağıdaki tabloda bulunan değerlerin toplamı olabilir.

**Returns:**
int
### getSnapSettings() {#getSnapSettings--}
```
public int getSnapSettings()
```


Pencerede yakalama (snap) etkin olduğunda şekillerin yapıştığı nesneleri belirtir. Değer, aşağıdaki tabloda yer alan değerlerin toplamı olabilir.

**Returns:**
int
### getStencilGroup() {#getStencilGroup--}
```
public String getStencilGroup()
```


Bu pencerenin üye olduğu birleştirilmiş şablon pencereleri grubunu belirtir. Bu öznitelik yalnızca WindowType özniteliği Stencil olan Window öğeleri için ve yalnızca şablon penceresi birleştirilmiş şablon pencereleri grubunun parçasıysa geçerlidir. Aynı birleştirilmiş grubun parçası olan tüm şablon pencereleri aynı StencilGroup öğe değerine sahiptir.

**Returns:**
java.lang.String
### getStencilGroupPos() {#getStencilGroupPos--}
```
public int getStencilGroupPos()
```


Bir pencere içindeki bir grup içinde şablonun göreli konumunu belirten bir tam sayı içerir.

**Returns:**
int
### getTabSplitterPos() {#getTabSplitterPos--}
```
public double getTabSplitterPos()
```


Bir çizim penceresinin sayfa sekmesi denetiminin genişliğini (çizim penceresinin toplam genişliğinin bir kesri olarak) belirtir.

**Returns:**
double
### getViewCenterX() {#getViewCenterX--}
```
public double getViewCenterX()
```


İsteğe bağlı çift.

**Returns:**
double
### getViewCenterY() {#getViewCenterY--}
```
public double getViewCenterY()
```


İsteğe bağlı çift.

**Returns:**
double
### getViewScale() {#getViewScale--}
```
public double getViewScale()
```


İsteğe bağlı çift.

**Returns:**
double
### getWindowHeight() {#getWindowHeight--}
```
public long getWindowHeight()
```


Pencere dikdörtgeninin yüksekliği.

**Returns:**
long
### getWindowLeft() {#getWindowLeft--}
```
public int getWindowLeft()
```


Pencere dikdörtgeninin sol koordinatı.

**Returns:**
int
### getWindowState() {#getWindowState--}
```
public int getWindowState()
```


Bu öznitelik aşağıdaki değerlerin toplamı olabilir.

**Returns:**
int
### getWindowTop() {#getWindowTop--}
```
public int getWindowTop()
```


Pencere dikdörtgeninin üst koordinatı.

**Returns:**
int
### getWindowType() {#getWindowType--}
```
public int getWindowType()
```


Aşağıdakilerden biri olabilecek bir enum değeri: Drawing, Sheet, Stencil veya Icon. WindowType='Stencil' olan bir Window öğesi, üst pencere çizim penceresinden (WindowType='Drawing') sonra ve diğer çizim pencere öğelerinden önce görünmelidir.

**Returns:**
int
### getWindowWidth() {#getWindowWidth--}
```
public long getWindowWidth()
```


Pencere dikdörtgeninin genişliği.

**Returns:**
long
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




### setContainer(int value) {#setContainer-int-}
```
public void setContainer(int value)
```


Bu özelliğin açıklaması için lütfen [getContainer()](../../com.aspose.diagram/window\#getContainer--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setContainerType(int value) {#setContainerType-int-}
```
public void setContainerType(int value)
```


Bu özelliğin açıklaması için lütfen [getContainerType()](../../com.aspose.diagram/window\#getContainerType--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setDocument(String value) {#setDocument-java.lang.String-}
```
public void setDocument(String value)
```


Bu özelliğin açıklaması için lütfen [getDocument()](../../com.aspose.diagram/window\#getDocument--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setDynamicGridEnabled(int value) {#setDynamicGridEnabled-int-}
```
public void setDynamicGridEnabled(int value)
```


Bu özelliğin açıklaması için lütfen [getDynamicGridEnabled()](../../com.aspose.diagram/window\#getDynamicGridEnabled--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setGlueSettings(int value) {#setGlueSettings-int-}
```
public void setGlueSettings(int value)
```


Bu özelliğin açıklaması için lütfen [getGlueSettings()](../../com.aspose.diagram/window\#getGlueSettings--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/window\#getID--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


Bu özelliğin açıklaması için lütfen [getMaster()](../../com.aspose.diagram/window\#getMaster--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


Bu özelliğin açıklaması için lütfen [getPage()](../../com.aspose.diagram/window\#getPage--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentWindow(int value) {#setParentWindow-int-}
```
public void setParentWindow(int value)
```


Bu özelliğin açıklaması için lütfen [getParentWindow()](../../com.aspose.diagram/window\#getParentWindow--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setReadOnly(int value) {#setReadOnly-int-}
```
public void setReadOnly(int value)
```


Bu özelliğin açıklaması için lütfen [getReadOnly()](../../com.aspose.diagram/window\#getReadOnly--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setSheet(int value) {#setSheet-int-}
```
public void setSheet(int value)
```


Bu özelliğin açıklaması için lütfen [getSheet()](../../com.aspose.diagram/window\#getSheet--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setShowConnectionPoints(int value) {#setShowConnectionPoints-int-}
```
public void setShowConnectionPoints(int value)
```


Bu özelliğin açıklaması için lütfen [getShowConnectionPoints()](../../com.aspose.diagram/window\#getShowConnectionPoints--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setShowGrid(int value) {#setShowGrid-int-}
```
public void setShowGrid(int value)
```


Bu özelliğin açıklaması için lütfen [getShowGrid()](../../com.aspose.diagram/window\#getShowGrid--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setShowGuides(int value) {#setShowGuides-int-}
```
public void setShowGuides(int value)
```


Bu özelliğin açıklaması için lütfen [getShowGuides()](../../com.aspose.diagram/window\#getShowGuides--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setShowPageBreaks(int value) {#setShowPageBreaks-int-}
```
public void setShowPageBreaks(int value)
```


Bu özelliğin açıklaması için lütfen [getShowPageBreaks()](../../com.aspose.diagram/window\#getShowPageBreaks--) bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setShowRulers(int value) {#setShowRulers-int-}
```
public void setShowRulers(int value)
```


Bu özelliğin açıklaması için lütfen [getShowRulers()](../../com.aspose.diagram/window\#getShowRulers--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setSnapExtensions(int value) {#setSnapExtensions-int-}
```
public void setSnapExtensions(int value)
```


Bu özelliğin açıklaması için lütfen [getSnapExtensions()](../../com.aspose.diagram/window\#getSnapExtensions--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setSnapSettings(int value) {#setSnapSettings-int-}
```
public void setSnapSettings(int value)
```


Bu özelliğin açıklaması için lütfen [getSnapSettings()](../../com.aspose.diagram/window\#getSnapSettings--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setStencilGroup(String value) {#setStencilGroup-java.lang.String-}
```
public void setStencilGroup(String value)
```


Bu özelliğin açıklaması için lütfen [getStencilGroup()](../../com.aspose.diagram/window\#getStencilGroup--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setStencilGroupPos(int value) {#setStencilGroupPos-int-}
```
public void setStencilGroupPos(int value)
```


Bu özelliğin açıklaması için lütfen [getStencilGroupPos()](../../com.aspose.diagram/window\#getStencilGroupPos--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setTabSplitterPos(double value) {#setTabSplitterPos-double-}
```
public void setTabSplitterPos(double value)
```


Bu özelliğin açıklaması için lütfen [getTabSplitterPos()](../../com.aspose.diagram/window\#getTabSplitterPos--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setViewCenterX(double value) {#setViewCenterX-double-}
```
public void setViewCenterX(double value)
```


Bu özelliğin açıklaması için lütfen [getViewCenterX()](../../com.aspose.diagram/window\#getViewCenterX--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setViewCenterY(double value) {#setViewCenterY-double-}
```
public void setViewCenterY(double value)
```


Bu özelliğin açıklaması için lütfen [getViewCenterY()](../../com.aspose.diagram/window\#getViewCenterY--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setViewScale(double value) {#setViewScale-double-}
```
public void setViewScale(double value)
```


Bu özelliğin açıklaması için lütfen [getViewScale()](../../com.aspose.diagram/window\#getViewScale--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setWindowHeight(long value) {#setWindowHeight-long-}
```
public void setWindowHeight(long value)
```


Bu özelliğin açıklaması için lütfen [getWindowHeight()](../../com.aspose.diagram/window\#getWindowHeight--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

### setWindowLeft(int value) {#setWindowLeft-int-}
```
public void setWindowLeft(int value)
```


Bu özelliğin açıklaması için lütfen [getWindowLeft()](../../com.aspose.diagram/window\#getWindowLeft--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setWindowState(int value) {#setWindowState-int-}
```
public void setWindowState(int value)
```


Bu özelliğin açıklaması için lütfen [getWindowState()](../../com.aspose.diagram/window\#getWindowState--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setWindowTop(int value) {#setWindowTop-int-}
```
public void setWindowTop(int value)
```


Bu özelliğin açıklaması için lütfen [getWindowTop()](../../com.aspose.diagram/window\#getWindowTop--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setWindowType(int value) {#setWindowType-int-}
```
public void setWindowType(int value)
```


Bu özelliğin açıklaması için lütfen [getWindowType()](../../com.aspose.diagram/window\#getWindowType--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setWindowWidth(long value) {#setWindowWidth-long-}
```
public void setWindowWidth(long value)
```


Bu özelliğin açıklaması için lütfen [getWindowWidth()](../../com.aspose.diagram/window\#getWindowWidth--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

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

