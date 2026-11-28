---
title: "DataColumn"
second_title: "Aspose.Diagram for Java API Reference"
description: "定义数据列在 Visio 用户界面中外部数据窗口的显示方式，并通过定义其数据类型和格式来限定列中的数据。"
type: docs
weight: 113
url: /zh/java/com.aspose.diagram/datacolumn/
---

**Inheritance:**
java.lang.Object
```
public class DataColumn
```

定义数据列在 Visio 用户界面中外部数据窗口的显示方式，并通过定义其数据类型和格式来限定列中的数据。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [DataColumn()](#DataColumn--) | 构造函数。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendar()](#getCalendar--) | 数据列的日历 ID。 |
| [getClass()](#getClass--) |  |
| [getColumnNameID()](#getColumnNameID--) | 数据列的外部名称。 |
| [getCurrency()](#getCurrency--) | 数据列的货币 ID。 |
| [getDataType()](#getDataType--) | 数据列中数据的类型。 |
| [getDegree()](#getDegree--) | 指定单位的次数（幂），例如平方或立方。 |
| [getDisplayOrder()](#getDisplayOrder--) | 定义数据列在外部数据窗口中的显示位置，从最左侧列（0）到最右侧列（最大值）。 |
| [getDisplayWidth()](#getDisplayWidth--) | 外部数据窗口中数据列的宽度。 |
| [getHyperlink()](#getHyperlink--) | 当形状链接到数据时，数据列是否在形状中创建超链接。 |
| [getLabel()](#getLabel--) | 数据列的标签。 |
| [getLangID()](#getLangID--) | 数据列的语言 ID |
| [getMapped()](#getMapped--) | 指定列在外部数据窗口中是否可见。 |
| [getName()](#getName--) | 数据列的内部名称。 |
| [getOrigLabel()](#getOrigLabel--) | 列标签由底层 ADO 接口返回给 Visio。 |
| [getUnitType()](#getUnitType--) | 数据列中数据的单位类型。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCalendar(int value)](#setCalendar-int-) | 有关此属性的描述，请参见 \{@link DataColumn\#(getCalendar() & 0xFFFF)\} |
| [setColumnNameID(String value)](#setColumnNameID-java.lang.String-) | 有关此属性的描述，请参见 [getColumnNameID()](../../com.aspose.diagram/datacolumn\#getColumnNameID--) |
| [setCurrency(int value)](#setCurrency-int-) | 有关此属性的描述，请参见 \{@link DataColumn\#(getCurrency() & 0xFFFF)\} |
| [setDataType(int value)](#setDataType-int-) | 有关此属性的描述，请参见 \{@link DataColumn\#(getDataType() & 0xFFFF)\} |
| [setDegree(long value)](#setDegree-long-) | 有关此属性的描述，请参见 [getDegree()](../../com.aspose.diagram/datacolumn\#getDegree--) |
| [setDisplayOrder(long value)](#setDisplayOrder-long-) | 有关此属性的描述，请参见 [getDisplayOrder()](../../com.aspose.diagram/datacolumn\#getDisplayOrder--) |
| [setDisplayWidth(long value)](#setDisplayWidth-long-) | 有关此属性的描述，请参见 [getDisplayWidth()](../../com.aspose.diagram/datacolumn\#getDisplayWidth--) |
| [setHyperlink(int value)](#setHyperlink-int-) | 有关此属性的描述，请参见 [getHyperlink()](../../com.aspose.diagram/datacolumn\#getHyperlink--) |
| [setLabel(String value)](#setLabel-java.lang.String-) | 有关此属性的描述，请参见 [getLabel()](../../com.aspose.diagram/datacolumn\#getLabel--) |
| [setLangID(long value)](#setLangID-long-) | 有关此属性的描述，请参见 [getLangID()](../../com.aspose.diagram/datacolumn\#getLangID--) |
| [setMapped(int value)](#setMapped-int-) | 有关此属性的描述，请参见 [getMapped()](../../com.aspose.diagram/datacolumn\#getMapped--) |
| [setName(String value)](#setName-java.lang.String-) | 有关此属性的描述，请参见 [getName()](../../com.aspose.diagram/datacolumn\#getName--) |
| [setOrigLabel(String value)](#setOrigLabel-java.lang.String-) | 有关此属性的描述，请参见 [getOrigLabel()](../../com.aspose.diagram/datacolumn\#getOrigLabel--) |
| [setUnitType(String value)](#setUnitType-java.lang.String-) | 有关此属性的描述，请参见 [getUnitType()](../../com.aspose.diagram/datacolumn\#getUnitType--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DataColumn() {#DataColumn--}
```
public DataColumn()
```


构造函数。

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
### getCalendar() {#getCalendar--}
```
public int getCalendar()
```


数据列的日历 ID。

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColumnNameID() {#getColumnNameID--}
```
public String getColumnNameID()
```


数据列的外部名称。出现在“外部数据”窗口的标题中以及数据图形的标签中。

**Returns:**
java.lang.String
### getCurrency() {#getCurrency--}
```
public int getCurrency()
```


数据列的货币 ID。

**Returns:**
int
### getDataType() {#getDataType--}
```
public int getDataType()
```


数据列中数据的类型。

**Returns:**
int
### getDegree() {#getDegree--}
```
public long getDegree()
```


指定单位的次数（幂），例如平方或立方。默认值（属性缺失）为 1。

**Returns:**
long
### getDisplayOrder() {#getDisplayOrder--}
```
public long getDisplayOrder()
```


定义数据列在外部数据窗口中的显示位置，从最左侧列（0）到最右侧列（最大值）。

**Returns:**
long
### getDisplayWidth() {#getDisplayWidth--}
```
public long getDisplayWidth()
```


外部数据窗口中数据列的宽度。

**Returns:**
long
### getHyperlink() {#getHyperlink--}
```
public int getHyperlink()
```


当形状链接到数据时，数据列是否在形状中创建超链接。

**Returns:**
int
### getLabel() {#getLabel--}
```
public String getLabel()
```


数据列的标签。

**Returns:**
java.lang.String
### getLangID() {#getLangID--}
```
public long getLangID()
```


数据列的语言 ID

**Returns:**
long
### getMapped() {#getMapped--}
```
public int getMapped()
```


指定列在“外部数据”窗口中是否可见。True（1）表示列可见；false（0）表示列不可见。默认值（属性缺失）为列可见。

**Returns:**
int
### getName() {#getName--}
```
public String getName()
```


数据列的内部名称。用作形状数据项（自定义属性）的行名称，当形状链接到数据行时，该属性会添加到形状上。

**Returns:**
java.lang.String
### getOrigLabel() {#getOrigLabel--}
```
public String getOrigLabel()
```


列标签由底层 ADO 接口返回给 Visio。

**Returns:**
java.lang.String
### getUnitType() {#getUnitType--}
```
public String getUnitType()
```


数据列中数据的单位类型。

**Returns:**
java.lang.String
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




### setCalendar(int value) {#setCalendar-int-}
```
public void setCalendar(int value)
```


有关此属性的描述，请参见 \{@link DataColumn\#(getCalendar() & 0xFFFF)\}

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setColumnNameID(String value) {#setColumnNameID-java.lang.String-}
```
public void setColumnNameID(String value)
```


有关此属性的描述，请参见 [getColumnNameID()](../../com.aspose.diagram/datacolumn\#getColumnNameID--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setCurrency(int value) {#setCurrency-int-}
```
public void setCurrency(int value)
```


有关此属性的描述，请参见 \{@link DataColumn\#(getCurrency() & 0xFFFF)\}

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setDataType(int value) {#setDataType-int-}
```
public void setDataType(int value)
```


有关此属性的描述，请参见 \{@link DataColumn\#(getDataType() & 0xFFFF)\}

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setDegree(long value) {#setDegree-long-}
```
public void setDegree(long value)
```


有关此属性的描述，请参见 [getDegree()](../../com.aspose.diagram/datacolumn\#getDegree--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | long |  |

### setDisplayOrder(long value) {#setDisplayOrder-long-}
```
public void setDisplayOrder(long value)
```


有关此属性的描述，请参见 [getDisplayOrder()](../../com.aspose.diagram/datacolumn\#getDisplayOrder--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | long |  |

### setDisplayWidth(long value) {#setDisplayWidth-long-}
```
public void setDisplayWidth(long value)
```


有关此属性的描述，请参见 [getDisplayWidth()](../../com.aspose.diagram/datacolumn\#getDisplayWidth--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | long |  |

### setHyperlink(int value) {#setHyperlink-int-}
```
public void setHyperlink(int value)
```


有关此属性的描述，请参见 [getHyperlink()](../../com.aspose.diagram/datacolumn\#getHyperlink--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setLabel(String value) {#setLabel-java.lang.String-}
```
public void setLabel(String value)
```


有关此属性的描述，请参见 [getLabel()](../../com.aspose.diagram/datacolumn\#getLabel--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setLangID(long value) {#setLangID-long-}
```
public void setLangID(long value)
```


有关此属性的描述，请参见 [getLangID()](../../com.aspose.diagram/datacolumn\#getLangID--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | long |  |

### setMapped(int value) {#setMapped-int-}
```
public void setMapped(int value)
```


有关此属性的描述，请参见 [getMapped()](../../com.aspose.diagram/datacolumn\#getMapped--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


有关此属性的描述，请参见 [getName()](../../com.aspose.diagram/datacolumn\#getName--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setOrigLabel(String value) {#setOrigLabel-java.lang.String-}
```
public void setOrigLabel(String value)
```


有关此属性的描述，请参见 [getOrigLabel()](../../com.aspose.diagram/datacolumn\#getOrigLabel--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setUnitType(String value) {#setUnitType-java.lang.String-}
```
public void setUnitType(String value)
```


有关此属性的描述，请参见 [getUnitType()](../../com.aspose.diagram/datacolumn\#getUnitType--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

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

