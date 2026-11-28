---
title: "LoadOptions"
second_title: "Aspose.Diagram for Java API Reference"
description: "允许在将图表加载到 Diagram 对象时指定附加选项。"
type: docs
weight: 250
url: /zh/java/com.aspose.diagram/loadoptions/
---

**Inheritance:**
java.lang.Object
```
public class LoadOptions
```

允许在将图表加载到 Diagram 对象时指定附加选项。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [LoadOptions()](#LoadOptions--) | 使用默认值初始化此类的新实例。 |
| [LoadOptions(int format)](#LoadOptions-int-) | 使用指定的格式初始化此类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontConfigs()](#getFontConfigs--) | 单独的字体配置。 |
| [getInterruptMonitor()](#getInterruptMonitor--) | 中断监视器。 |
| [getLoadFilter()](#getLoadFilter--) | 用于指示如何加载数据的过滤器。 |
| [getLoadFormat()](#getLoadFormat--) | 指定要加载的图表的格式。 |
| [getLocale()](#getLocale--) | 加载文件时用于图表的 Locale。 |
| [getPages()](#getPages--) | 指定要加载的页面索引。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFontConfigs(IndividualFontConfigs value)](#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-) | 有关此属性的描述，请参阅 [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--) |
| [setInterruptMonitor(AbstractInterruptMonitor value)](#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-) | 有关此属性的描述，请参阅 [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--) |
| [setLoadFilter(LoadFilter value)](#setLoadFilter-com.aspose.diagram.LoadFilter-) | 有关此属性的描述，请参阅 [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--) |
| [setLoadFormat(int value)](#setLoadFormat-int-) | 有关此属性的描述，请参阅 [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--) |
| [setLocale(Locale value)](#setLocale-java.util.Locale-) | 有关此属性的描述，请参阅 [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--) |
| [setPages(ArrayList value)](#setPages-java.util.ArrayList-) | 有关此属性的描述，请参阅 [getPages()](../../com.aspose.diagram/loadoptions\#getPages--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LoadOptions() {#LoadOptions--}
```
public LoadOptions()
```


使用默认值初始化此类的新实例。默认文件格式设置为 Aspose.Diagram.LoadFileFormat。

### LoadOptions(int format) {#LoadOptions-int-}
```
public LoadOptions(int format)
```


使用指定的格式初始化此类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 格式 | int | Aspose.Diagram.LoadFileFormat 加载文件格式。 |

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFontConfigs() {#getFontConfigs--}
```
public IndividualFontConfigs getFontConfigs()
```


单独的字体配置。仅适用于 [Diagram](../../com.aspose.diagram/diagram) 使用此 [LoadOptions](../../com.aspose.diagram/loadoptions) 加载。

**Returns:**
[IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs)
### getInterruptMonitor() {#getInterruptMonitor--}
```
public AbstractInterruptMonitor getInterruptMonitor()
```


中断监视器。

**Returns:**
[AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor)
### getLoadFilter() {#getLoadFilter--}
```
public LoadFilter getLoadFilter()
```


用于指示如何加载数据的过滤器。

**Returns:**
[LoadFilter](../../com.aspose.diagram/loadfilter)
### getLoadFormat() {#getLoadFormat--}
```
public int getLoadFormat()
```


指定要加载的图表的格式。默认是 Aspose.Diagram.LoadFileFormat。读取/写入 Aspose.Diagram.LoadFileFormat。

**Returns:**
int
### getLocale() {#getLocale--}
```
public Locale getLocale()
```


加载文件时用于图表的 Locale。

**Returns:**
java.util.Locale
### getPages() {#getPages--}
```
public ArrayList getPages()
```


指定要加载的页面索引。

**Returns:**
java.util.ArrayList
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




### setFontConfigs(IndividualFontConfigs value) {#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-}
```
public void setFontConfigs(IndividualFontConfigs value)
```


有关此属性的描述，请参阅 [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs) |  |

### setInterruptMonitor(AbstractInterruptMonitor value) {#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-}
```
public void setInterruptMonitor(AbstractInterruptMonitor value)
```


有关此属性的描述，请参阅 [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor) |  |

### setLoadFilter(LoadFilter value) {#setLoadFilter-com.aspose.diagram.LoadFilter-}
```
public void setLoadFilter(LoadFilter value)
```


有关此属性的描述，请参阅 [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [LoadFilter](../../com.aspose.diagram/loadfilter) |  |

### setLoadFormat(int value) {#setLoadFormat-int-}
```
public void setLoadFormat(int value)
```


有关此属性的描述，请参阅 [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setLocale(Locale value) {#setLocale-java.util.Locale-}
```
public void setLocale(Locale value)
```


有关此属性的描述，请参阅 [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.Locale |  |

### setPages(ArrayList value) {#setPages-java.util.ArrayList-}
```
public void setPages(ArrayList value)
```


有关此属性的描述，请参阅 [getPages()](../../com.aspose.diagram/loadoptions\#getPages--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.ArrayList |  |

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

