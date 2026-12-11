---
title: "StyleSheet"
second_title: "Aspose.Diagram for Java API Reference"
description: "表示文档中定义的样式。"
type: docs
weight: 416
url: /zh/java/com.aspose.diagram/stylesheet/
---

**Inheritance:**
java.lang.Object
```
public class StyleSheet
```

表示文档中定义的样式。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [StyleSheet()](#StyleSheet--) | 构造函数。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [deepClone()](#deepClone--) | 创建此实例的深度副本。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getChars()](#getChars--) | 包含 Char 元素的集合。 |
| [getClass()](#getClass--) |  |
| [getConnectionABCDs()](#getConnectionABCDs--) | 包含 ConnectionABCD 元素的集合。 |
| [getConnections()](#getConnections--) | 包含 Connection 元素的集合。 |
| [getEvent()](#getEvent--) | 包含指定控制形状事件的公式的元素。 |
| [getFill()](#getFill--) | 包含形状及其投影的当前填充格式值，包括图案、前景色和背景色。 |
| [getFillStyle()](#getFillStyle--) | StyleSheet 元素，此样式从中继承填充格式。 |
| [getForeign()](#getForeign--) | 包含指定在 Microsoft Visio 文档中使用的来自其他程序的对象宽度和高度的元素。 |
| [getForeignData()](#getForeignData--) | 包含 MIME（多用途互联网邮件扩展）编码的图片数据 BLOB，例如 Windows 元文件、位图或 OLE 数据。 |
| [getGroup()](#getGroup--) | 包含控制如何将形状添加到组、移动组成员以及选择组的元素. |
| [getHelp()](#getHelp--) | 包含指定 Shape 元素帮助文件主题和版权信息的元素. |
| [getID()](#getID--) | 元素在其父元素中的唯一 ID。 |
| [getImage()](#getImage--) | 包含位图的伽马、亮度、对比度、模糊、锐化、去噪和透明度值。 |
| [getLayout()](#getLayout--) | 包含控制形状放置和连接器路由设置的元素。 |
| [getLine()](#getLine--) | 包含控制形状线条属性（如图案、粗细和颜色）的元素。 |
| [getLineStyle()](#getLineStyle--) | StyleSheet 元素，此样式从中继承线条格式。 |
| [getMisc()](#getMisc--) | 包含指定 Shape 元素帮助文件主题和版权信息的元素. |
| [getName()](#getName--) | 元素的名称。 |
| [getNameU()](#getNameU--) | 元素的通用名称。 |
| [getPageLayout()](#getPageLayout--) | 包含 Diagram，控制形状和连接器的页面布局设置，例如页面上所有形状之间的间距、页面上所有连接器之间的间距，以及页面上所有连接器的路由样式。 |
| [getParas()](#getParas--) | 包含 Para 元素的集合。 |
| [getProtection()](#getProtection--) | 锁定有助于防止对形状的意外更改，但在其他情况下不会阻止 Microsoft Visio 重置值。 |
| [getRulerGrid()](#getRulerGrid--) | 包含指定页面尺子和网格设置的元素。 |
| [getStyleProp()](#getStyleProp--) | 包含控制样式行为的元素，例如样式是否包含文本、线条和填充属性。 |
| [getTabsCollection()](#getTabsCollection--) | 包含一组 Tab 元素。 |
| [getTextBlock()](#getTextBlock--) | 包含指定形状文本块中文本对齐、边距和默认制表位位置的元素。 |
| [getTextStyle()](#getTextStyle--) | StyleSheet 元素，此样式从中继承文本格式。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | 有关此属性的描述，请参阅 [getFillStyle()](../../com.aspose.diagram/stylesheet\#getFillStyle--) |
| [setID(int value)](#setID-int-) | 有关此属性的描述，请参阅 [getID()](../../com.aspose.diagram/stylesheet\#getID--) |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | 有关此属性的描述，请参阅 [getLineStyle()](../../com.aspose.diagram/stylesheet\#getLineStyle--) |
| [setName(String value)](#setName-java.lang.String-) | 有关此属性的描述，请参阅 [getName()](../../com.aspose.diagram/stylesheet\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | 有关此属性的描述，请参阅 [getNameU()](../../com.aspose.diagram/stylesheet\#getNameU--) |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | 有关此属性的描述，请参阅 [getTextStyle()](../../com.aspose.diagram/stylesheet\#getTextStyle--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### StyleSheet() {#StyleSheet--}
```
public StyleSheet()
```


构造函数。

### deepClone() {#deepClone--}
```
public Object deepClone()
```


创建此实例的深度副本。

**Returns:**
java.lang.Object -
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getChars() {#getChars--}
```
public CharCollection getChars()
```


包含 Char 元素的集合。

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


包含 ConnectionABCD 元素的集合。

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


包含 Connection 元素的集合。

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getEvent() {#getEvent--}
```
public Event getEvent()
```


包含指定控制形状事件的公式的元素。

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFill() {#getFill--}
```
public Fill getFill()
```


包含形状及其投影的当前填充格式值，包括图案、前景色和背景色。

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


StyleSheet 元素，此样式从中继承填充格式。

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


包含指定来自其他程序的对象在 Microsoft Visio 文档中宽度和高度的元素。同时包括指定对象图像在其边界内偏移距离的元素。

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


包含 MIME（多用途互联网邮件扩展）编码的图片数据 BLOB，例如 Windows 元文件、位图或 OLE 数据。

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getGroup() {#getGroup--}
```
public Group getGroup()
```


包含控制如何将形状添加到组、移动组成员以及选择组的元素.

**Returns:**
[Group](../../com.aspose.diagram/group)
### getHelp() {#getHelp--}
```
public Help getHelp()
```


包含指定 Shape 元素帮助文件主题和版权信息的元素.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getID() {#getID--}
```
public int getID()
```


元素在其父元素中的唯一 ID。

**Returns:**
int
### getImage() {#getImage--}
```
public Image getImage()
```


包含位图的伽马、亮度、对比度、模糊、锐化、去噪和透明度值。

**Returns:**
[Image](../../com.aspose.diagram/image)
### getLayout() {#getLayout--}
```
public Layout getLayout()
```


包含控制形状放置和连接器路由设置的元素。

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getLine() {#getLine--}
```
public Line getLine()
```


包含控制形状线属性的元素，例如图案、粗细和颜色。这些元素决定线端是否已格式化（例如，带有箭头），线端格式的大小，应用于线的圆角半径，以及线帽样式（圆形或方形）。

**Returns:**
[Line](../../com.aspose.diagram/line)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


StyleSheet 元素，此样式从中继承线条格式。

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMisc() {#getMisc--}
```
public Misc getMisc()
```


包含指定 Shape 元素帮助文件主题和版权信息的元素.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getName() {#getName--}
```
public String getName()
```


元素的名称。

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


元素的通用名称。

**Returns:**
java.lang.String
### getPageLayout() {#getPageLayout--}
```
public PageLayout getPageLayout()
```


包含 Diagram，控制形状和连接器的页面布局设置，例如页面上所有形状之间的间距、页面上所有连接器之间的间距，以及页面上所有连接器的路由样式。

**Returns:**
[PageLayout](../../com.aspose.diagram/pagelayout)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


包含 Para 元素的集合。

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


锁定有助于防止对形状的意外更改，但不会阻止 Microsoft Visio 在其他情况下重置值。它也不能防止在 ShapeSheet 窗口中所做的更改。

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getRulerGrid() {#getRulerGrid--}
```
public RulerGrid getRulerGrid()
```


包含指定页面尺子和网格设置的元素。

**Returns:**
[RulerGrid](../../com.aspose.diagram/rulergrid)
### getStyleProp() {#getStyleProp--}
```
public StyleProp getStyleProp()
```


包含控制样式行为的元素，例如样式是否包含文本、线条和填充属性。

**Returns:**
[StyleProp](../../com.aspose.diagram/styleprop)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


包含一组 Tab 元素。

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getTextBlock() {#getTextBlock--}
```
public TextBlock getTextBlock()
```


包含指定形状文本块中文本对齐、边距和默认制表位位置的元素。

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


StyleSheet 元素，此样式从中继承文本格式。

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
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




### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


有关此属性的描述，请参阅 [getFillStyle()](../../com.aspose.diagram/stylesheet\#getFillStyle--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


有关此属性的描述，请参阅 [getID()](../../com.aspose.diagram/stylesheet\#getID--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


有关此属性的描述，请参阅 [getLineStyle()](../../com.aspose.diagram/stylesheet\#getLineStyle--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


有关此属性的描述，请参阅 [getName()](../../com.aspose.diagram/stylesheet\#getName--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


有关此属性的描述，请参阅 [getNameU()](../../com.aspose.diagram/stylesheet\#getNameU--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


有关此属性的描述，请参阅 [getTextStyle()](../../com.aspose.diagram/stylesheet\#getTextStyle--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

