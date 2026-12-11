---
title: "DocumentProperty"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "カスタムまたは組み込みのドキュメント プロパティを表します。"
type: docs
weight: 134
url: /ja/java/com.aspose.diagram/documentproperty/
---

**Inheritance:**
java.lang.Object
```
public class DocumentProperty
```

カスタムまたは組み込みのドキュメント プロパティを表します。
## メソッド

| メソッド | 説明 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getName()](#getName--) | プロパティの名前を返します。 |
| [getSource()](#getSource--) | リンクされたコンテンツのソース。 |
| [getValue()](#getValue--) | プロパティの値。 |
| [hashCode()](#hashCode--) |  |
| [isGeneratedName()](#isGeneratedName--) | このプロパティが OLE2 ストレージに名前を持たず、公開 API 用に一意の名前が生成された場合は true を返します。 |
| [isLinkedToContent()](#isLinkedToContent--) | このプロパティがコンテンツにリンクされているかどうかを示します |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setValue(Object value)](#setValue-java.lang.Object-) | このプロパティの説明については、[getValue()](../../com.aspose.diagram/documentproperty\#getValue--) を参照してください |
| [toBool()](#toBool--) | プロパティの値を bool として返します。 |
| [toDateTime()](#toDateTime--) | プロパティの値をローカルタイムゾーンの DateTime として返します。 |
| [toDouble()](#toDouble--) | プロパティの値を double として返します。 |
| [toInt()](#toInt--) | プロパティの値を integer として返します。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getName() {#getName--}
```
public String getName()
```


プロパティの名前を返します。

**Returns:**
java.lang.String
### getSource() {#getSource--}
```
public String getSource()
```


リンクされたコンテンツのソース。

**Returns:**
java.lang.String
### getValue() {#getValue--}
```
public Object getValue()
```


プロパティの値。

**Returns:**
java.lang.Object
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isGeneratedName() {#isGeneratedName--}
```
public boolean isGeneratedName()
```


このプロパティが OLE2 ストレージに名前を持たず、公開 API 用に一意の名前が生成された場合は true を返します。

**Returns:**
boolean
### isLinkedToContent() {#isLinkedToContent--}
```
public boolean isLinkedToContent()
```


このプロパティがコンテンツにリンクされているかどうかを示します

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setValue(Object value) {#setValue-java.lang.Object-}
```
public void setValue(Object value)
```


このプロパティの説明については、[getValue()](../../com.aspose.diagram/documentproperty\#getValue--) を参照してください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.Object |  |

### toBool() {#toBool--}
```
public boolean toBool()
```


プロパティの値を bool として返します。

プロパティの型が PropertyType.Boolean でない場合、例外をスローします。

**Returns:**
boolean
### toDateTime() {#toDateTime--}
```
public DateTime toDateTime()
```


プロパティの値をローカルタイムゾーンの DateTime として返します。

プロパティの型が PropertyType.Date でない場合、例外をスローします。

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### toDouble() {#toDouble--}
```
public double toDouble()
```


プロパティの値を double として返します。プロパティの型が PropertyType.Float でない場合、例外をスローします。

**Returns:**
double
### toInt() {#toInt--}
```
public int toInt()
```


プロパティの値を integer として返します。プロパティの型が PropertyType.Number でない場合、例外をスローします。

**Returns:**
int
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

