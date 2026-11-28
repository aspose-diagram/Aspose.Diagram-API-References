---
title: "DocumentSettings"
second_title: "Aspose.Diagram for Java API Reference"
description: "包含指定文档设置的元素。"
type: docs
weight: 136
url: /zh/java/com.aspose.diagram/documentsettings/
---

**Inheritance:**
java.lang.Object
```
public class DocumentSettings
```

包含指定文档设置的元素。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAttachedToolbars()](#getAttachedToolbars--) | 一个 MIME（多用途互联网邮件扩展）编码的 Microsoft Visio 用户界面（VSU）文件，表示自定义工具栏。 |
| [getClass()](#getClass--) |  |
| [getCustomMenusFile()](#getCustomMenusFile--) | 包含定义文档自定义菜单和加速键的 Microsoft Visio 用户界面（.vsu）文件的名称。 |
| [getCustomToolbarsFile()](#getCustomToolbarsFile--) | 包含定义文档自定义工具栏和状态栏的 Microsoft Visio 用户界面（.vsu）文件的名称。 |
| [getDefaultFillStyle()](#getDefaultFillStyle--) | 指定 StyleSheet 元素的 ID。 |
| [getDefaultGuideStyle()](#getDefaultGuideStyle--) | 指定 StyleSheet 元素的 ID。 |
| [getDefaultLineStyle()](#getDefaultLineStyle--) | 指定 StyleSheet 元素的 ID。 |
| [getDefaultTextStyle()](#getDefaultTextStyle--) | 指定 StyleSheet 元素的 ID。 |
| [getDynamicGridEnabled()](#getDynamicGridEnabled--) | 指定是否为文档或窗口启用动态网格功能。 |
| [getGlueSettings()](#getGlueSettings--) | 指定在文档中启用粘合时，形状粘合到的对象. |
| [getProtectBkgnds()](#getProtectBkgnds--) | 指定是否阻止用户删除或编辑背景页面。 |
| [getProtectMasters()](#getProtectMasters--) | 指定是否阻止用户创建、编辑或删除母版。 |
| [getProtectShapes()](#getProtectShapes--) | 指定是否阻止用户选择其 LockSelect 元素设置为 1 的形状。 |
| [getProtectStyles()](#getProtectStyles--) | 指定是否阻止用户创建或编辑样式。 |
| [getSnapAngles()](#getSnapAngles--) | 包含 SnapAngle 元素的集合。 |
| [getSnapExtensions()](#getSnapExtensions--) | 指定特定的捕捉扩展设置在活动窗口中是启用还是禁用。 |
| [getSnapSettings()](#getSnapSettings--) | 指定在窗口中捕捉激活时形状所捕捉到的对象。 |
| [getTopPage()](#getTopPage--) | 指定在 Microsoft Visio 打开文档时应显示的页面 ID。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAttachedToolbars(byte[] value)](#setAttachedToolbars-byte---) | 有关此属性的描述，请参阅 [getAttachedToolbars()](../../com.aspose.diagram/documentsettings\#getAttachedToolbars--) |
| [setCustomMenusFile(String value)](#setCustomMenusFile-java.lang.String-) | 有关此属性的描述，请参阅 [getCustomMenusFile()](../../com.aspose.diagram/documentsettings\#getCustomMenusFile--) |
| [setCustomToolbarsFile(String value)](#setCustomToolbarsFile-java.lang.String-) | 有关此属性的描述，请参阅 [getCustomToolbarsFile()](../../com.aspose.diagram/documentsettings\#getCustomToolbarsFile--) |
| [setDefaultFillStyle(int value)](#setDefaultFillStyle-int-) | 有关此属性的描述，请参阅 [getDefaultFillStyle()](../../com.aspose.diagram/documentsettings\#getDefaultFillStyle--) |
| [setDefaultGuideStyle(int value)](#setDefaultGuideStyle-int-) | 有关此属性的描述，请参阅 [getDefaultGuideStyle()](../../com.aspose.diagram/documentsettings\#getDefaultGuideStyle--) |
| [setDefaultLineStyle(int value)](#setDefaultLineStyle-int-) | 有关此属性的描述，请参阅 [getDefaultLineStyle()](../../com.aspose.diagram/documentsettings\#getDefaultLineStyle--) |
| [setDefaultTextStyle(int value)](#setDefaultTextStyle-int-) | 有关此属性的描述，请参阅 [getDefaultTextStyle()](../../com.aspose.diagram/documentsettings\#getDefaultTextStyle--) |
| [setDynamicGridEnabled(int value)](#setDynamicGridEnabled-int-) | 有关此属性的描述，请参阅 [getDynamicGridEnabled()](../../com.aspose.diagram/documentsettings\#getDynamicGridEnabled--) |
| [setGlueSettings(int value)](#setGlueSettings-int-) | 有关此属性的描述，请参阅 [getGlueSettings()](../../com.aspose.diagram/documentsettings\#getGlueSettings--) |
| [setProtectBkgnds(int value)](#setProtectBkgnds-int-) | 有关此属性的描述，请参阅 [getProtectBkgnds()](../../com.aspose.diagram/documentsettings\#getProtectBkgnds--) |
| [setProtectMasters(int value)](#setProtectMasters-int-) | 有关此属性的描述，请参阅 [getProtectMasters()](../../com.aspose.diagram/documentsettings\#getProtectMasters--) |
| [setProtectShapes(int value)](#setProtectShapes-int-) | 有关此属性的描述，请参阅 [getProtectShapes()](../../com.aspose.diagram/documentsettings\#getProtectShapes--) |
| [setProtectStyles(int value)](#setProtectStyles-int-) | 有关此属性的描述，请参阅 [getProtectStyles()](../../com.aspose.diagram/documentsettings\#getProtectStyles--) |
| [setSnapAngles(FloatPointNumCollection value)](#setSnapAngles-com.aspose.diagram.FloatPointNumCollection-) | 有关此属性的描述，请参阅 [getSnapAngles()](../../com.aspose.diagram/documentsettings\#getSnapAngles--) |
| [setSnapExtensions(int value)](#setSnapExtensions-int-) | 有关此属性的描述，请参阅 [getSnapExtensions()](../../com.aspose.diagram/documentsettings\#getSnapExtensions--) |
| [setSnapSettings(int value)](#setSnapSettings-int-) | 有关此属性的描述，请参阅 [getSnapSettings()](../../com.aspose.diagram/documentsettings\#getSnapSettings--) |
| [setTopPage(int value)](#setTopPage-int-) | 有关此属性的描述，请参阅 [getTopPage()](../../com.aspose.diagram/documentsettings\#getTopPage--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getAttachedToolbars() {#getAttachedToolbars--}
```
public byte[] getAttachedToolbars()
```


一个 MIME（多用途互联网邮件扩展）编码的 Microsoft Visio 用户界面（VSU）文件，表示自定义工具栏。

**Returns:**
byte[]
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCustomMenusFile() {#getCustomMenusFile--}
```
public String getCustomMenusFile()
```


包含定义文档自定义菜单和加速键的 Microsoft Visio 用户界面（.vsu）文件的名称。

**Returns:**
java.lang.String
### getCustomToolbarsFile() {#getCustomToolbarsFile--}
```
public String getCustomToolbarsFile()
```


包含定义文档自定义工具栏和状态栏的 Microsoft Visio 用户界面（.vsu）文件的名称。

**Returns:**
java.lang.String
### getDefaultFillStyle() {#getDefaultFillStyle--}
```
public int getDefaultFillStyle()
```


指定 StyleSheet 元素的 ID。下次用户使用绘图工具创建形状时，形状将从指定的 StyleSheet 元素继承填充样式。

**Returns:**
int
### getDefaultGuideStyle() {#getDefaultGuideStyle--}
```
public int getDefaultGuideStyle()
```


指定 StyleSheet 元素的 ID。下次用户创建参考线时，参考线将从指定的 StyleSheet 元素继承其参考线样式。

**Returns:**
int
### getDefaultLineStyle() {#getDefaultLineStyle--}
```
public int getDefaultLineStyle()
```


指定 StyleSheet 元素的 ID。下次用户使用绘图工具创建形状时，形状将从指定的 StyleSheet 元素继承线条样式。

**Returns:**
int
### getDefaultTextStyle() {#getDefaultTextStyle--}
```
public int getDefaultTextStyle()
```


指定 StyleSheet 元素的 ID。下次用户使用绘图工具创建形状时，形状将从指定的 StyleSheet 元素继承文字样式。

**Returns:**
int
### getDynamicGridEnabled() {#getDynamicGridEnabled--}
```
public int getDynamicGridEnabled()
```


指定是否为文档或窗口启用动态网格功能。

**Returns:**
int
### getGlueSettings() {#getGlueSettings--}
```
public int getGlueSettings()
```


指定在文档中启用粘合时，形状粘合到的对象.

**Returns:**
int
### getProtectBkgnds() {#getProtectBkgnds--}
```
public int getProtectBkgnds()
```


指定是否阻止用户删除或编辑背景页面。

**Returns:**
int
### getProtectMasters() {#getProtectMasters--}
```
public int getProtectMasters()
```


指定是否阻止用户创建、编辑或删除母版。无论此设置如何，用户仍可以创建母版的实例。

**Returns:**
int
### getProtectShapes() {#getProtectShapes--}
```
public int getProtectShapes()
```


指定是否阻止用户选择其 LockSelect 元素设置为 1 的形状。

**Returns:**
int
### getProtectStyles() {#getProtectStyles--}
```
public int getProtectStyles()
```


指定是否阻止用户创建或编辑样式。不过，无论此设置如何，用户仍可以应用样式。

**Returns:**
int
### getSnapAngles() {#getSnapAngles--}
```
public FloatPointNumCollection getSnapAngles()
```


包含 SnapAngle 元素的集合。

**Returns:**
[FloatPointNumCollection](../../com.aspose.diagram/floatpointnumcollection)
### getSnapExtensions() {#getSnapExtensions--}
```
public int getSnapExtensions()
```


指定特定的捕捉扩展设置在活动窗口中是启用还是禁用。

**Returns:**
int
### getSnapSettings() {#getSnapSettings--}
```
public int getSnapSettings()
```


指定在窗口中捕捉激活时形状所捕捉到的对象。

**Returns:**
int
### getTopPage() {#getTopPage--}
```
public int getTopPage()
```


指定在 Microsoft Visio 打开文档时应显示的页面 ID。

**Returns:**
int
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




### setAttachedToolbars(byte[] value) {#setAttachedToolbars-byte---}
```
public void setAttachedToolbars(byte[] value)
```


有关此属性的描述，请参阅 [getAttachedToolbars()](../../com.aspose.diagram/documentsettings\#getAttachedToolbars--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | byte[] |  |

### setCustomMenusFile(String value) {#setCustomMenusFile-java.lang.String-}
```
public void setCustomMenusFile(String value)
```


有关此属性的描述，请参阅 [getCustomMenusFile()](../../com.aspose.diagram/documentsettings\#getCustomMenusFile--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setCustomToolbarsFile(String value) {#setCustomToolbarsFile-java.lang.String-}
```
public void setCustomToolbarsFile(String value)
```


有关此属性的描述，请参阅 [getCustomToolbarsFile()](../../com.aspose.diagram/documentsettings\#getCustomToolbarsFile--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setDefaultFillStyle(int value) {#setDefaultFillStyle-int-}
```
public void setDefaultFillStyle(int value)
```


有关此属性的描述，请参阅 [getDefaultFillStyle()](../../com.aspose.diagram/documentsettings\#getDefaultFillStyle--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setDefaultGuideStyle(int value) {#setDefaultGuideStyle-int-}
```
public void setDefaultGuideStyle(int value)
```


有关此属性的描述，请参阅 [getDefaultGuideStyle()](../../com.aspose.diagram/documentsettings\#getDefaultGuideStyle--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setDefaultLineStyle(int value) {#setDefaultLineStyle-int-}
```
public void setDefaultLineStyle(int value)
```


有关此属性的描述，请参阅 [getDefaultLineStyle()](../../com.aspose.diagram/documentsettings\#getDefaultLineStyle--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setDefaultTextStyle(int value) {#setDefaultTextStyle-int-}
```
public void setDefaultTextStyle(int value)
```


有关此属性的描述，请参阅 [getDefaultTextStyle()](../../com.aspose.diagram/documentsettings\#getDefaultTextStyle--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setDynamicGridEnabled(int value) {#setDynamicGridEnabled-int-}
```
public void setDynamicGridEnabled(int value)
```


有关此属性的描述，请参阅 [getDynamicGridEnabled()](../../com.aspose.diagram/documentsettings\#getDynamicGridEnabled--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setGlueSettings(int value) {#setGlueSettings-int-}
```
public void setGlueSettings(int value)
```


有关此属性的描述，请参阅 [getGlueSettings()](../../com.aspose.diagram/documentsettings\#getGlueSettings--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setProtectBkgnds(int value) {#setProtectBkgnds-int-}
```
public void setProtectBkgnds(int value)
```


有关此属性的描述，请参阅 [getProtectBkgnds()](../../com.aspose.diagram/documentsettings\#getProtectBkgnds--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setProtectMasters(int value) {#setProtectMasters-int-}
```
public void setProtectMasters(int value)
```


有关此属性的描述，请参阅 [getProtectMasters()](../../com.aspose.diagram/documentsettings\#getProtectMasters--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setProtectShapes(int value) {#setProtectShapes-int-}
```
public void setProtectShapes(int value)
```


有关此属性的描述，请参阅 [getProtectShapes()](../../com.aspose.diagram/documentsettings\#getProtectShapes--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setProtectStyles(int value) {#setProtectStyles-int-}
```
public void setProtectStyles(int value)
```


有关此属性的描述，请参阅 [getProtectStyles()](../../com.aspose.diagram/documentsettings\#getProtectStyles--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setSnapAngles(FloatPointNumCollection value) {#setSnapAngles-com.aspose.diagram.FloatPointNumCollection-}
```
public void setSnapAngles(FloatPointNumCollection value)
```


有关此属性的描述，请参阅 [getSnapAngles()](../../com.aspose.diagram/documentsettings\#getSnapAngles--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [FloatPointNumCollection](../../com.aspose.diagram/floatpointnumcollection) |  |

### setSnapExtensions(int value) {#setSnapExtensions-int-}
```
public void setSnapExtensions(int value)
```


有关此属性的描述，请参阅 [getSnapExtensions()](../../com.aspose.diagram/documentsettings\#getSnapExtensions--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setSnapSettings(int value) {#setSnapSettings-int-}
```
public void setSnapSettings(int value)
```


有关此属性的描述，请参阅 [getSnapSettings()](../../com.aspose.diagram/documentsettings\#getSnapSettings--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setTopPage(int value) {#setTopPage-int-}
```
public void setTopPage(int value)
```


有关此属性的描述，请参阅 [getTopPage()](../../com.aspose.diagram/documentsettings\#getTopPage--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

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

