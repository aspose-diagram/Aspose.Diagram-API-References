---
title: "LoadOptions"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "Diagram オブジェクトにダイアグラムを読み込む際に追加オプションを指定できます。"
type: docs
weight: 250
url: /ja/java/com.aspose.diagram/loadoptions/
---

**Inheritance:**
java.lang.Object
```
public class LoadOptions
```

Diagram オブジェクトにダイアグラムを読み込む際に追加オプションを指定できます。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [LoadOptions()](#LoadOptions--) | このクラスの新しいインスタンスをデフォルト値で初期化します。 |
| [LoadOptions(int format)](#LoadOptions-int-) | 指定されたフォーマットでこのクラスの新しいインスタンスを初期化します。 |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontConfigs()](#getFontConfigs--) | 個別のフォント設定です。 |
| [getInterruptMonitor()](#getInterruptMonitor--) | 割り込みモニターです。 |
| [getLoadFilter()](#getLoadFilter--) | データのロード方法を示すフィルターです。 |
| [getLoadFormat()](#getLoadFormat--) | ロードする図のフォーマットを指定します。 |
| [getLocale()](#getLocale--) | ファイルがロードされた時点で図に使用されるロケールです。 |
| [getPages()](#getPages--) | ロードするページのインデックスを指定します。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFontConfigs(IndividualFontConfigs value)](#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-) | このプロパティの説明については、[getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--) を参照してください。 |
| [setInterruptMonitor(AbstractInterruptMonitor value)](#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-) | このプロパティの説明については、[getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--) を参照してください。 |
| [setLoadFilter(LoadFilter value)](#setLoadFilter-com.aspose.diagram.LoadFilter-) | このプロパティの説明については、[getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--) を参照してください。 |
| [setLoadFormat(int value)](#setLoadFormat-int-) | このプロパティの説明については、[getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--) を参照してください。 |
| [setLocale(Locale value)](#setLocale-java.util.Locale-) | このプロパティの説明については、[getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--) を参照してください。 |
| [setPages(ArrayList value)](#setPages-java.util.ArrayList-) | このプロパティの説明については、[getPages()](../../com.aspose.diagram/loadoptions\#getPages--) を参照してください。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LoadOptions() {#LoadOptions--}
```
public LoadOptions()
```


このクラスの新しいインスタンスをデフォルト値で初期化します。デフォルトのファイル形式は Aspose.Diagram.LoadFileFormat に設定されています。

### LoadOptions(int format) {#LoadOptions-int-}
```
public LoadOptions(int format)
```


指定されたフォーマットでこのクラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| フォーマット | int | Aspose.Diagram.LoadFileFormat ロードファイル形式です。 |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| パラメータ | 型 | 説明 |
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


個別のフォント設定です。この [Diagram](../../com.aspose.diagram/diagram) がこの [LoadOptions](../../com.aspose.diagram/loadoptions) を使用してロードする場合にのみ機能します。

**Returns:**
[IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs)
### getInterruptMonitor() {#getInterruptMonitor--}
```
public AbstractInterruptMonitor getInterruptMonitor()
```


割り込みモニターです。

**Returns:**
[AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor)
### getLoadFilter() {#getLoadFilter--}
```
public LoadFilter getLoadFilter()
```


データのロード方法を示すフィルターです。

**Returns:**
[LoadFilter](../../com.aspose.diagram/loadfilter)
### getLoadFormat() {#getLoadFormat--}
```
public int getLoadFormat()
```


ロードする図のフォーマットを指定します。デフォルトは Aspose.Diagram.LoadFileFormat です。Aspose.Diagram.LoadFileFormat の読み書きが可能です。

**Returns:**
int
### getLocale() {#getLocale--}
```
public Locale getLocale()
```


ファイルがロードされた時点で図に使用されるロケールです。

**Returns:**
java.util.Locale
### getPages() {#getPages--}
```
public ArrayList getPages()
```


ロードするページのインデックスを指定します。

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


このプロパティの説明については、[getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs) |  |

### setInterruptMonitor(AbstractInterruptMonitor value) {#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-}
```
public void setInterruptMonitor(AbstractInterruptMonitor value)
```


このプロパティの説明については、[getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor) |  |

### setLoadFilter(LoadFilter value) {#setLoadFilter-com.aspose.diagram.LoadFilter-}
```
public void setLoadFilter(LoadFilter value)
```


このプロパティの説明については、[getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [LoadFilter](../../com.aspose.diagram/loadfilter) |  |

### setLoadFormat(int value) {#setLoadFormat-int-}
```
public void setLoadFormat(int value)
```


このプロパティの説明については、[getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setLocale(Locale value) {#setLocale-java.util.Locale-}
```
public void setLocale(Locale value)
```


このプロパティの説明については、[getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.util.Locale |  |

### setPages(ArrayList value) {#setPages-java.util.ArrayList-}
```
public void setPages(ArrayList value)
```


このプロパティの説明については、[getPages()](../../com.aspose.diagram/loadoptions\#getPages--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.util.ArrayList |  |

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
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

