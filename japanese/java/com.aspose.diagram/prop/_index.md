---
title: "プロパティ"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "カスタムプロパティを定義する要素と、データをシェイプに関連付ける要素を含みます。"
type: docs
weight: 329
url: /ja/java/com.aspose.diagram/prop/
---

**Inheritance:**
java.lang.Object
```
public class Prop
```

カスタムプロパティを定義する要素と、データをシェイプに関連付ける要素を含みます。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [Prop()](#Prop--) | コンストラクタ。 |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [deepClone()](#deepClone--) | このインスタンスのディープコピーを作成します。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendar()](#getCalendar--) | カスタムプロパティ、テキストフィールド、要素の数式に使用されるカレンダーを決定します。 |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | 要素がローカルで削除されたかどうかを示すフラグ。 |
| [getFormat()](#getFormat--) | Format 要素は、文字列、固定リスト、数値、可変リスト、日付または時刻、期間、または通貨であるカスタム プロパティの書式設定を指定します。 |
| [getID()](#getID--) | 要素の親要素内での一意の ID です。 |
| [getIX()](#getIX--) | 親要素内の要素のゼロベースインデックス。 |
| [getInvisible()](#getInvisible--) | Invisible 要素は、Microsoft Visio のカスタム プロパティ ダイアログ ボックスでカスタム プロパティが表示されるかどうかを指定します。 |
| [getLabel()](#getLabel--) | カスタム プロパティ ダイアログ ボックスにユーザーに表示されるラベルを指定します。 |
| [getLangID()](#getLangID--) | セルの数式、テキスト、カスタムプロパティ、またはコメントが入力された言語のロケール ID (LCID) を示します。 |
| [getName()](#getName--) | 要素の名前です。 |
| [getNameU()](#getNameU--) | 要素のユニバーサル名です。 |
| [getPrompt()](#getPrompt--) | Prompt 要素は、プロパティが選択されたときにカスタム プロパティ ダイアログ ボックスにユーザーに表示される説明的または指示的なテキストを指定します。 |
| [getSortKey()](#getSortKey--) | カスタム プロパティがアプリケーションのユーザーインターフェイスに一覧表示される順序を決定するキーを指定します。 |
| [getType()](#getType--) | タイプはカスタムプロパティ値のデータ型を指定します。 |
| [getValue()](#getValue--) | 明示的な名前空間でプレフィックスが付けられ、ドキュメントに保存される、ソリューション固有の整形式 XML データが含まれます。 |
| [getVerify()](#getVerify--) | インスタンスが作成されたとき、またはシェイプが複製またはコピーされたときに、ユーザーにシェイプのカスタム プロパティ情報の入力を求めるかどうかを指定します。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | このプロパティの説明については、[getDel()](../../com.aspose.diagram/prop\#getDel--) を参照してください。 |
| [setID(int value)](#setID-int-) | このプロパティの説明については、[getID()](../../com.aspose.diagram/prop\#getID--)をご覧ください。 |
| [setIX(int value)](#setIX-int-) | このプロパティの説明については、[getIX()](../../com.aspose.diagram/prop\#getIX--)をご覧ください。 |
| [setName(String value)](#setName-java.lang.String-) | このプロパティの説明については、[getName()](../../com.aspose.diagram/prop\#getName--)をご覧ください。 |
| [setNameU(String value)](#setNameU-java.lang.String-) | このプロパティの説明については、[getNameU()](../../com.aspose.diagram/prop\#getNameU--)をご覧ください。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Prop() {#Prop--}
```
public Prop()
```


コンストラクタ。

### deepClone() {#deepClone--}
```
public Prop deepClone()
```


このインスタンスのディープコピーを作成します。

**Returns:**
[Prop](../../com.aspose.diagram/prop) - 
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
### getCalendar() {#getCalendar--}
```
public Calendar getCalendar()
```


カスタムプロパティ、テキストフィールド、要素の数式に使用されるカレンダーを決定します。

**Returns:**
[Calendar](../../com.aspose.diagram/calendar)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDel() {#getDel--}
```
public int getDel()
```


要素がローカルで削除されたかどうかを示すフラグ。値が 1 の場合、要素がローカルで削除されたことを示します。

**Returns:**
int
### getFormat() {#getFormat--}
```
public StrValue getFormat()
```


Format 要素は、文字列、固定リスト、数値、可変リスト、日付または時刻、期間、または通貨であるカスタム プロパティの書式設定を指定します。カスタム プロパティのタイプは、対応する Type 要素で指定されます。

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getID() {#getID--}
```
public int getID()
```


要素の親要素内での一意の ID です。

**Returns:**
int
### getIX() {#getIX--}
```
public int getIX()
```


親要素内の要素のゼロベースインデックス。

**Returns:**
int
### getInvisible() {#getInvisible--}
```
public BoolValue getInvisible()
```


Invisible 要素は、Microsoft Visio のカスタム プロパティ ダイアログ ボックスでカスタム プロパティが表示されるかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLabel() {#getLabel--}
```
public Str2Value getLabel()
```


カスタム プロパティ ダイアログ ボックスにユーザーに表示されるラベルを指定します。

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getLangID() {#getLangID--}
```
public IntValue getLangID()
```


セルの数式、テキスト、カスタムプロパティ、またはコメントが入力された言語のロケール ID (LCID) を示します。

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getName() {#getName--}
```
public String getName()
```


要素の名前です。

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


要素のユニバーサル名です。

**Returns:**
java.lang.String
### getPrompt() {#getPrompt--}
```
public Str2Value getPrompt()
```


Prompt 要素は、プロパティが選択されたときにカスタム プロパティ ダイアログ ボックスにユーザーに表示される説明的または指示的なテキストを指定します。このテキストは、カスタム プロパティ ウィンドウでプロパティ上にマウスポインタを止めたときのツールチップとしても表示されます。

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getSortKey() {#getSortKey--}
```
public Str2Value getSortKey()
```


カスタム プロパティがアプリケーションのユーザーインターフェイスに一覧表示される順序を決定するキーを指定します。

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getType() {#getType--}
```
public TypeProp getType()
```


タイプはカスタムプロパティ値のデータ型を指定します。

**Returns:**
[TypeProp](../../com.aspose.diagram/typeprop)
### getValue() {#getValue--}
```
public Value getValue()
```


明示的な名前空間でプレフィックスが付けられ、ドキュメントに保存される、ソリューション固有の整形式 XML データが含まれます。

**Returns:**
[Value](../../com.aspose.diagram/value)
### getVerify() {#getVerify--}
```
public BoolValue getVerify()
```


インスタンスが作成されたとき、またはシェイプが複製またはコピーされたときに、ユーザーにシェイプのカスタム プロパティ情報の入力を求めるかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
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




### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


このプロパティの説明については、[getDel()](../../com.aspose.diagram/prop\#getDel--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


このプロパティの説明については、[getID()](../../com.aspose.diagram/prop\#getID--)をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


このプロパティの説明については、[getIX()](../../com.aspose.diagram/prop\#getIX--)をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


このプロパティの説明については、[getName()](../../com.aspose.diagram/prop\#getName--)をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


このプロパティの説明については、[getNameU()](../../com.aspose.diagram/prop\#getNameU--)をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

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

