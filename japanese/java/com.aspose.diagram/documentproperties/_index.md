---
title: "DocumentProperties"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "ドキュメントのタイトル、作者などのプロパティ要素を含みます。"
type: docs
weight: 133
url: /ja/java/com.aspose.diagram/documentproperties/
---

**Inheritance:**
java.lang.Object
```
public class DocumentProperties
```

ドキュメントのタイトル、作成者などのプロパティ要素を含みます。
## メソッド

| メソッド | 説明 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAlternateNames()](#getAlternateNames--) | ドキュメントの代替名を指定します。 |
| [getBuildNumberCreated()](#getBuildNumberCreated--) | ドキュメント作成に使用されたインスタンスの完全なビルド番号を含みます。 |
| [getBuildNumberEdited()](#getBuildNumberEdited--) | ドキュメントの最終編集に使用されたインスタンスのビルド番号を含みます。 |
| [getCategory()](#getCategory--) | フローチャートやオフィスレイアウトなど、図面の種類を示す説明テキストを指定します。 |
| [getClass()](#getClass--) |  |
| [getCompany()](#getCompany--) | 図面を作成した会社、または図面の作成先となる会社を特定するユーザー入力情報を含みます。 |
| [getCreator()](#getCreator--) | ファイルを作成した人物または最終更新した人物を識別します。 |
| [getCustomProps()](#getCustomProps--) | CustomProp のコレクションです。 |
| [getDesc()](#getDesc--) | ドキュメントの説明テキスト文字列を含みます。 |
| [getHyperlinkBase()](#getHyperlinkBase--) | 相対ハイパーリンクに使用されるパスを含みます（リンクされたファイルの場所が Microsoft Visio 図に対して相対的に記述されるハイパーリンク）。 |
| [getKeywords()](#getKeywords--) | プロジェクト名、クライアント名、バージョン番号など、ファイルに関するトピックやその他の重要な情報を識別するテキスト文字列を含みます。 |
| [getLanguage()](#getLanguage--) | 言語を指定します。 |
| [getManager()](#getManager--) | プロジェクトまたは部門の責任者を特定するユーザー入力テキスト文字列を含みます。 |
| [getPreviewPicture()](#getPreviewPicture--) | ドキュメントのプレビューとして機能するメタファイルストリームを含みます。 |
| [getSubject()](#getSubject--) | ドキュメントの内容を説明するユーザー定義テキスト文字列を含みます。 |
| [getTemplate()](#getTemplate--) | ドキュメントが作成されたテンプレートのファイル名を指定する文字列値を含みます。 |
| [getTimeCreated()](#getTimeCreated--) | ドキュメントが作成された日時を示す値を含みます。 |
| [getTimeEdited()](#getTimeEdited--) | ドキュメントが最終編集された日時を示す値を含みます。 |
| [getTimePrinted()](#getTimePrinted--) | ドキュメントが最終印刷された日時を示す値を含みます。 |
| [getTimeSaved()](#getTimeSaved--) | ドキュメントが最終保存された日時を示す値を含みます。 |
| [getTitle()](#getTitle--) | ドキュメントの説明タイトルとして機能するユーザー定義テキスト文字列を含みます。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAlternateNames(String value)](#setAlternateNames-java.lang.String-) | このプロパティの説明については、[getAlternateNames()](../../com.aspose.diagram/documentproperties\#getAlternateNames--) を参照してください。 |
| [setBuildNumberCreated(String value)](#setBuildNumberCreated-java.lang.String-) | このプロパティの説明については、[getBuildNumberCreated()](../../com.aspose.diagram/documentproperties\#getBuildNumberCreated--) を参照してください。 |
| [setBuildNumberEdited(String value)](#setBuildNumberEdited-java.lang.String-) | このプロパティの説明については、[getBuildNumberEdited()](../../com.aspose.diagram/documentproperties\#getBuildNumberEdited--) を参照してください。 |
| [setCategory(String value)](#setCategory-java.lang.String-) | このプロパティの説明については、[getCategory()](../../com.aspose.diagram/documentproperties\#getCategory--) を参照してください。 |
| [setCompany(String value)](#setCompany-java.lang.String-) | このプロパティの説明については、[getCompany()](../../com.aspose.diagram/documentproperties\#getCompany--) を参照してください。 |
| [setCreator(String value)](#setCreator-java.lang.String-) | このプロパティの説明については、[getCreator()](../../com.aspose.diagram/documentproperties\#getCreator--) を参照してください。 |
| [setDesc(String value)](#setDesc-java.lang.String-) | このプロパティの説明については、[getDesc()](../../com.aspose.diagram/documentproperties\#getDesc--) を参照してください。 |
| [setHyperlinkBase(String value)](#setHyperlinkBase-java.lang.String-) | このプロパティの説明については、[getHyperlinkBase()](../../com.aspose.diagram/documentproperties\#getHyperlinkBase--) を参照してください。 |
| [setKeywords(String value)](#setKeywords-java.lang.String-) | このプロパティの説明については、[getKeywords()](../../com.aspose.diagram/documentproperties\#getKeywords--) を参照してください。 |
| [setLanguage(String value)](#setLanguage-java.lang.String-) | このプロパティの説明については、[getLanguage()](../../com.aspose.diagram/documentproperties\#getLanguage--) を参照してください。 |
| [setManager(String value)](#setManager-java.lang.String-) | このプロパティの説明については、[getManager()](../../com.aspose.diagram/documentproperties\#getManager--) を参照してください。 |
| [setPreviewPicture(byte[] value)](#setPreviewPicture-byte---) | このプロパティの説明については、[getPreviewPicture()](../../com.aspose.diagram/documentproperties\#getPreviewPicture--) を参照してください。 |
| [setSubject(String value)](#setSubject-java.lang.String-) | このプロパティの説明については、[getSubject()](../../com.aspose.diagram/documentproperties\#getSubject--) を参照してください。 |
| [setTemplate(String value)](#setTemplate-java.lang.String-) | このプロパティの説明については、[getTemplate()](../../com.aspose.diagram/documentproperties\#getTemplate--) を参照してください。 |
| [setTimeCreated(DateTime value)](#setTimeCreated-com.aspose.diagram.DateTime-) | このプロパティの説明については、[getTimeCreated()](../../com.aspose.diagram/documentproperties\#getTimeCreated--) を参照してください。 |
| [setTimeEdited(DateTime value)](#setTimeEdited-com.aspose.diagram.DateTime-) | このプロパティの説明については、[getTimeEdited()](../../com.aspose.diagram/documentproperties\#getTimeEdited--) を参照してください。 |
| [setTimePrinted(DateTime value)](#setTimePrinted-com.aspose.diagram.DateTime-) | このプロパティの説明については、[getTimePrinted()](../../com.aspose.diagram/documentproperties\#getTimePrinted--) を参照してください。 |
| [setTimeSaved(DateTime value)](#setTimeSaved-com.aspose.diagram.DateTime-) | このプロパティの説明については、[getTimeSaved()](../../com.aspose.diagram/documentproperties\#getTimeSaved--) を参照してください。 |
| [setTitle(String value)](#setTitle-java.lang.String-) | このプロパティの説明については、[getTitle()](../../com.aspose.diagram/documentproperties\#getTitle--) を参照してください。 |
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
### getAlternateNames() {#getAlternateNames--}
```
public String getAlternateNames()
```


ドキュメントの代替名を指定します。

**Returns:**
java.lang.String
### getBuildNumberCreated() {#getBuildNumberCreated--}
```
public String getBuildNumberCreated()
```


ドキュメント作成に使用されたインスタンスの完全なビルド番号を含みます。

**Returns:**
java.lang.String
### getBuildNumberEdited() {#getBuildNumberEdited--}
```
public String getBuildNumberEdited()
```


ドキュメントの最終編集に使用されたインスタンスのビルド番号を含みます。

**Returns:**
java.lang.String
### getCategory() {#getCategory--}
```
public String getCategory()
```


フローチャートやオフィスレイアウトなど、図面の種類を示す説明テキストを指定します。このテキストは、Microsoft Visio のプロパティ ダイアログ ボックスの「カテゴリ」欄にも入力できます。

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCompany() {#getCompany--}
```
public String getCompany()
```


図面を作成する会社または作成先の会社を示す、ユーザーが入力した情報を含みます。最大長は 63 文字です。

**Returns:**
java.lang.String
### getCreator() {#getCreator--}
```
public String getCreator()
```


ファイルを作成した人物または最終更新者を識別します。最大長は 63 文字です。

**Returns:**
java.lang.String
### getCustomProps() {#getCustomProps--}
```
public CustomPropCollection getCustomProps()
```


CustomProp のコレクションです。

**Returns:**
[CustomPropCollection](../../com.aspose.diagram/custompropcollection)
### getDesc() {#getDesc--}
```
public String getDesc()
```


ドキュメントの説明テキスト文字列を含みます。この要素は、目的、最近の変更、保留中の変更など、ドキュメントに関する重要な情報を保存するために使用します。最大長は 191 文字です。

**Returns:**
java.lang.String
### getHyperlinkBase() {#getHyperlinkBase--}
```
public String getHyperlinkBase()
```


相対ハイパーリンクに使用するパスを含みます（リンク先ファイルの場所が Microsoft Visio 図に対して相対的に記述されるハイパーリンク）。デフォルトでは、別のパスがこの要素で指定されない限り、ハイパーリンクのパスは現在のドキュメントに対して相対的です。最大長は 256 文字です。

**Returns:**
java.lang.String
### getKeywords() {#getKeywords--}
```
public String getKeywords()
```


トピックやその他の重要情報（プロジェクト名、クライアント名、バージョン番号など）を識別するテキスト文字列を含みます。最大文字列長は 63 文字です。

**Returns:**
java.lang.String
### getLanguage() {#getLanguage--}
```
public String getLanguage()
```


言語を指定します。

```
setLanguage("en-GB");
         setLanguage("en-US");
```

**Returns:**
java.lang.String
### getManager() {#getManager--}
```
public String getManager()
```


プロジェクトまたは部門の担当者を識別する、ユーザーが入力したテキスト文字列を含みます。最大長は 63 文字です。

**Returns:**
java.lang.String
### getPreviewPicture() {#getPreviewPicture--}
```
public byte[] getPreviewPicture()
```


ドキュメントのプレビューとして機能するメタファイルストリームを含みます。

**Returns:**
byte[]
### getSubject() {#getSubject--}
```
public String getSubject()
```


ドキュメントの内容を説明するユーザー定義のテキスト文字列を含みます。最大長は 63 文字です。

**Returns:**
java.lang.String
### getTemplate() {#getTemplate--}
```
public String getTemplate()
```


ドキュメントが作成されたテンプレートのファイル名を指定する文字列値を含みます。

**Returns:**
java.lang.String
### getTimeCreated() {#getTimeCreated--}
```
public DateTime getTimeCreated()
```


ドキュメントが作成された日時を示す値を含みます。

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### getTimeEdited() {#getTimeEdited--}
```
public DateTime getTimeEdited()
```


ドキュメントが最終編集された日時を示す値を含みます。

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### getTimePrinted() {#getTimePrinted--}
```
public DateTime getTimePrinted()
```


ドキュメントが最終印刷された日時を示す値を含みます。

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### getTimeSaved() {#getTimeSaved--}
```
public DateTime getTimeSaved()
```


ドキュメントが最終保存された日時を示す値を含みます。

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### getTitle() {#getTitle--}
```
public String getTitle()
```


ドキュメントの説明タイトルとして機能するユーザー定義のテキスト文字列を含みます。最大長は 63 文字です。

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




### setAlternateNames(String value) {#setAlternateNames-java.lang.String-}
```
public void setAlternateNames(String value)
```


このプロパティの説明については、[getAlternateNames()](../../com.aspose.diagram/documentproperties\#getAlternateNames--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setBuildNumberCreated(String value) {#setBuildNumberCreated-java.lang.String-}
```
public void setBuildNumberCreated(String value)
```


このプロパティの説明については、[getBuildNumberCreated()](../../com.aspose.diagram/documentproperties\#getBuildNumberCreated--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setBuildNumberEdited(String value) {#setBuildNumberEdited-java.lang.String-}
```
public void setBuildNumberEdited(String value)
```


このプロパティの説明については、[getBuildNumberEdited()](../../com.aspose.diagram/documentproperties\#getBuildNumberEdited--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setCategory(String value) {#setCategory-java.lang.String-}
```
public void setCategory(String value)
```


このプロパティの説明については、[getCategory()](../../com.aspose.diagram/documentproperties\#getCategory--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setCompany(String value) {#setCompany-java.lang.String-}
```
public void setCompany(String value)
```


このプロパティの説明については、[getCompany()](../../com.aspose.diagram/documentproperties\#getCompany--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setCreator(String value) {#setCreator-java.lang.String-}
```
public void setCreator(String value)
```


このプロパティの説明については、[getCreator()](../../com.aspose.diagram/documentproperties\#getCreator--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setDesc(String value) {#setDesc-java.lang.String-}
```
public void setDesc(String value)
```


このプロパティの説明については、[getDesc()](../../com.aspose.diagram/documentproperties\#getDesc--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setHyperlinkBase(String value) {#setHyperlinkBase-java.lang.String-}
```
public void setHyperlinkBase(String value)
```


このプロパティの説明については、[getHyperlinkBase()](../../com.aspose.diagram/documentproperties\#getHyperlinkBase--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setKeywords(String value) {#setKeywords-java.lang.String-}
```
public void setKeywords(String value)
```


このプロパティの説明については、[getKeywords()](../../com.aspose.diagram/documentproperties\#getKeywords--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setLanguage(String value) {#setLanguage-java.lang.String-}
```
public void setLanguage(String value)
```


このプロパティの説明については、[getLanguage()](../../com.aspose.diagram/documentproperties\#getLanguage--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setManager(String value) {#setManager-java.lang.String-}
```
public void setManager(String value)
```


このプロパティの説明については、[getManager()](../../com.aspose.diagram/documentproperties\#getManager--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setPreviewPicture(byte[] value) {#setPreviewPicture-byte---}
```
public void setPreviewPicture(byte[] value)
```


このプロパティの説明については、[getPreviewPicture()](../../com.aspose.diagram/documentproperties\#getPreviewPicture--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | byte[] |  |

### setSubject(String value) {#setSubject-java.lang.String-}
```
public void setSubject(String value)
```


このプロパティの説明については、[getSubject()](../../com.aspose.diagram/documentproperties\#getSubject--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setTemplate(String value) {#setTemplate-java.lang.String-}
```
public void setTemplate(String value)
```


このプロパティの説明については、[getTemplate()](../../com.aspose.diagram/documentproperties\#getTemplate--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setTimeCreated(DateTime value) {#setTimeCreated-com.aspose.diagram.DateTime-}
```
public void setTimeCreated(DateTime value)
```


このプロパティの説明については、[getTimeCreated()](../../com.aspose.diagram/documentproperties\#getTimeCreated--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) |  |

### setTimeEdited(DateTime value) {#setTimeEdited-com.aspose.diagram.DateTime-}
```
public void setTimeEdited(DateTime value)
```


このプロパティの説明については、[getTimeEdited()](../../com.aspose.diagram/documentproperties\#getTimeEdited--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) |  |

### setTimePrinted(DateTime value) {#setTimePrinted-com.aspose.diagram.DateTime-}
```
public void setTimePrinted(DateTime value)
```


このプロパティの説明については、[getTimePrinted()](../../com.aspose.diagram/documentproperties\#getTimePrinted--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) |  |

### setTimeSaved(DateTime value) {#setTimeSaved-com.aspose.diagram.DateTime-}
```
public void setTimeSaved(DateTime value)
```


このプロパティの説明については、[getTimeSaved()](../../com.aspose.diagram/documentproperties\#getTimeSaved--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) |  |

### setTitle(String value) {#setTitle-java.lang.String-}
```
public void setTitle(String value)
```


このプロパティの説明については、[getTitle()](../../com.aspose.diagram/documentproperties\#getTitle--) を参照してください。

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

