---
title: "LowCodePdfSaveOptions"
second_title: "Aspose.Diagram for Java API Reference"
description: "以低代码方式保存 PDF 的选项。"
type: docs
weight: 254
url: /zh/java/com.aspose.diagram/lowcodepdfsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.LowCodeSaveOptions](../../com.aspose.diagram/lowcodesaveoptions)
```
public class LowCodePdfSaveOptions extends LowCodeSaveOptions
```

以低代码方式保存 PDF 的选项。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [LowCodePdfSaveOptions()](#LowCodePdfSaveOptions--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getOutputFile()](#getOutputFile--) | 用于保存生成数据的文件。 |
| [getOutputStream()](#getOutputStream--) | 用于写入的 Stream。 |
| [getPdfOptions()](#getPdfOptions--) | 用于保存 PDF 文件的选项。 |
| [getSaveFormat()](#getSaveFormat--) | 输出的保存格式。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setOutputFile(String value)](#setOutputFile-java.lang.String-) | 有关此属性的描述，请参阅 [getOutputFile()](../../com.aspose.diagram/lowcodesaveoptions\\#getOutputFile--) |
| [setOutputStream(InputStream value)](#setOutputStream-java.io.InputStream-) | 有关此属性的描述，请参阅 [getOutputStream()](../../com.aspose.diagram/lowcodesaveoptions\\#getOutputStream--) |
| [setPdfOptions(PdfSaveOptions value)](#setPdfOptions-com.aspose.diagram.PdfSaveOptions-) | 有关此属性的描述，请参阅 [getPdfOptions()](../../com.aspose.diagram/lowcodepdfsaveoptions\\#getPdfOptions--) |
| [setSaveFormat(int value)](#setSaveFormat-int-) | 有关此属性的描述，请参阅 [getSaveFormat()](../../com.aspose.diagram/lowcodepdfsaveoptions\\#getSaveFormat--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LowCodePdfSaveOptions() {#LowCodePdfSaveOptions--}
```
public LowCodePdfSaveOptions()
```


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
### getOutputFile() {#getOutputFile--}
```
public String getOutputFile()
```


用于保存生成数据的文件。当将此属性设置为非 null 或非空字符串时，[getOutputStream()](../../com.aspose.diagram/lowcodesaveoptions\\#getOutputStream--) 将被忽略。

**Returns:**
java.lang.String
### getOutputStream() {#getOutputStream--}
```
public InputStream getOutputStream()
```


用于写入的流。当将此属性设置为非 null 值时，[getOutputFile()](../../com.aspose.diagram/lowcodesaveoptions\#getOutputFile--) 将被忽略。

**Returns:**
java.io.InputStream
### getPdfOptions() {#getPdfOptions--}
```
public PdfSaveOptions getPdfOptions()
```


用于保存 PDF 文件的选项。

**Returns:**
[PdfSaveOptions](../../com.aspose.diagram/pdfsaveoptions)
### getSaveFormat() {#getSaveFormat--}
```
public int getSaveFormat()
```


输出的保存格式。若转换为 pdf，只能是 SaveFileFormat.PDF。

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




### setOutputFile(String value) {#setOutputFile-java.lang.String-}
```
public void setOutputFile(String value)
```


有关此属性的描述，请参阅 [getOutputFile()](../../com.aspose.diagram/lowcodesaveoptions\\#getOutputFile--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setOutputStream(InputStream value) {#setOutputStream-java.io.InputStream-}
```
public void setOutputStream(InputStream value)
```


有关此属性的描述，请参阅 [getOutputStream()](../../com.aspose.diagram/lowcodesaveoptions\\#getOutputStream--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.io.InputStream |  |

### setPdfOptions(PdfSaveOptions value) {#setPdfOptions-com.aspose.diagram.PdfSaveOptions-}
```
public void setPdfOptions(PdfSaveOptions value)
```


有关此属性的描述，请参阅 [getPdfOptions()](../../com.aspose.diagram/lowcodepdfsaveoptions\\#getPdfOptions--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [PdfSaveOptions](../../com.aspose.diagram/pdfsaveoptions) |  |

### setSaveFormat(int value) {#setSaveFormat-int-}
```
public void setSaveFormat(int value)
```


有关此属性的描述，请参阅 [getSaveFormat()](../../com.aspose.diagram/lowcodepdfsaveoptions\\#getSaveFormat--)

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

