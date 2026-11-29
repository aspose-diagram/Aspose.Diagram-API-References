---
title: "ForeignData"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "Windows メタファイルビットマップや OLE データなどの画像データを含む、MIME マルチパーパスインターネットメール拡張 (MIME Multipurpose Internet Mail Extensions) でエンコードされた BLOB を保持します。"
type: docs
weight: 174
url: /ja/java/com.aspose.diagram/foreigndata/
---

**Inheritance:**
java.lang.Object
```
public class ForeignData
```

Windows メタファイル、ビットマップ、OLE データなどの画像データの MIME (Multipurpose Internet Mail Extensions) エンコードされた BLOB を含みます。
## メソッド

| メソッド | 説明 |
| --- | --- |
| [deepClone()](#deepClone--) | このインスタンスのディープコピーを作成します。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCompressionLevel()](#getCompressionLevel--) | この属性は、外部データが DIB、JPG、PNG、TIFF、または GIF ファイルなどのラスターベースの外部オブジェクトである場合にのみ意味があります。 |
| [getCompressionType()](#getCompressionType--) | この属性は、外部データが DIB、JPG、PNG、TIFF、または GIF ファイルなどのラスターベースの外部オブジェクトである場合にのみ意味があります。 |
| [getExtentX()](#getExtentX--) | この属性は、外部データがメタファイルの場合にのみ意味があります。 |
| [getExtentY()](#getExtentY--) | この属性は、外部データがメタファイルの場合にのみ意味があります。 |
| [getForeignType()](#getForeignType--) | データ型。 |
| [getImageData()](#getImageData--) | OLE オブジェクトの画像をバイト配列として表します。 |
| [getMappingMode()](#getMappingMode--) | この属性は、外部データがメタファイルの場合にのみ意味があります。 |
| [getObjectData()](#getObjectData--) | 埋め込みOLEオブジェクトデータをバイト配列として表します。 |
| [getObjectHeight()](#getObjectHeight--) | この属性は、外部データがOLE2埋め込みオブジェクトの場合にのみ意味があります。 |
| [getObjectSourceFullName()](#getObjectSourceFullName--) | リンクされたOLEオブジェクトのソースファイルの完全な名前を返します。 |
| [getObjectType()](#getObjectType--) | ForeignType 属性が "Object" の場合、ForeignData 要素にも ObjectType 属性が必要です。 |
| [getObjectWidth()](#getObjectWidth--) | この属性は、外部データがOLE2埋め込みオブジェクトの場合にのみ意味があります。 |
| [getShowAsIcon()](#getShowAsIcon--) | この属性は、外部データがOLE2埋め込みオブジェクトの場合にのみ意味があります。 |
| [getValue()](#getValue--) | Windows メタファイル、ビットマップ、OLE データなどの画像データの MIME (Multipurpose Internet Mail Extensions) エンコードされた BLOB を含みます。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCompressionLevel(double value)](#setCompressionLevel-double-) | このプロパティの説明については、[getCompressionLevel()](../../com.aspose.diagram/foreigndata\#getCompressionLevel--) をご覧ください。 |
| [setCompressionType(int value)](#setCompressionType-int-) | このプロパティの説明については、[getCompressionType()](../../com.aspose.diagram/foreigndata\#getCompressionType--) をご覧ください。 |
| [setExtentX(double value)](#setExtentX-double-) | このプロパティの説明については、[getExtentX()](../../com.aspose.diagram/foreigndata\#getExtentX--) をご覧ください。 |
| [setExtentY(double value)](#setExtentY-double-) | このプロパティの説明については、[getExtentY()](../../com.aspose.diagram/foreigndata\#getExtentY--) をご覧ください。 |
| [setForeignType(int value)](#setForeignType-int-) | このプロパティの説明については、[getForeignType()](../../com.aspose.diagram/foreigndata\#getForeignType--) をご覧ください。 |
| [setImageData(byte[] value)](#setImageData-byte---) | このプロパティの説明については、[getImageData()](../../com.aspose.diagram/foreigndata\#getImageData--) をご覧ください。 |
| [setMappingMode(int value)](#setMappingMode-int-) | このプロパティの説明については、[getMappingMode()](../../com.aspose.diagram/foreigndata\#getMappingMode--) をご覧ください。 |
| [setObjectData(byte[] value)](#setObjectData-byte---) | このプロパティの説明については、[getObjectData()](../../com.aspose.diagram/foreigndata\#getObjectData--) をご覧ください。 |
| [setObjectHeight(double value)](#setObjectHeight-double-) | このプロパティの説明については、[getObjectHeight()](../../com.aspose.diagram/foreigndata\#getObjectHeight--) をご覧ください。 |
| [setObjectSourceFullName(String value)](#setObjectSourceFullName-java.lang.String-) | このプロパティの説明については、[getObjectSourceFullName()](../../com.aspose.diagram/foreigndata\#getObjectSourceFullName--) をご覧ください。 |
| [setObjectType(int value)](#setObjectType-int-) | このプロパティの説明については、[getObjectType()](../../com.aspose.diagram/foreigndata\#getObjectType--) をご覧ください。 |
| [setObjectWidth(double value)](#setObjectWidth-double-) | このプロパティの説明については、[getObjectWidth()](../../com.aspose.diagram/foreigndata\#getObjectWidth--) をご覧ください。 |
| [setShowAsIcon(int value)](#setShowAsIcon-int-) | このプロパティの説明については、[getShowAsIcon()](../../com.aspose.diagram/foreigndata\#getShowAsIcon--) をご覧ください。 |
| [setValue(byte[] value)](#setValue-byte---) | このプロパティの説明については、[getValue()](../../com.aspose.diagram/foreigndata\#getValue--) をご覧ください。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### deepClone() {#deepClone--}
```
public Object deepClone()
```


このインスタンスのディープコピーを作成します。

**Returns:**
java.lang.Object -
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
### getCompressionLevel() {#getCompressionLevel--}
```
public double getCompressionLevel()
```


この属性は、外部データがDIB、JPG、PNG、TIFF、GIFファイルなどのラスタベースの外部オブジェクトの場合にのみ意味があります。値はファイルに適用された圧縮レベルを示します。圧縮レベルはパーセントの百分の一単位で測定されます。

**Returns:**
double
### getCompressionType() {#getCompressionType--}
```
public int getCompressionType()
```


この属性は、外部データがDIB、JPG、PNG、TIFF、GIFファイルなどのラスタベースの外部オブジェクトの場合にのみ意味があります。値はファイルに適用された圧縮タイプを示します。

**Returns:**
int
### getExtentX() {#getExtentX--}
```
public double getExtentX()
```


この属性は、外部データがメタファイルの場合にのみ意味があります。値はメタファイルの水平範囲を示します。

**Returns:**
double
### getExtentY() {#getExtentY--}
```
public double getExtentY()
```


この属性は、外部データがメタファイルの場合にのみ意味があります。値はメタファイルの垂直範囲を示します。

**Returns:**
double
### getForeignType() {#getForeignType--}
```
public int getForeignType()
```


データ型。

**Returns:**
int
### getImageData() {#getImageData--}
```
public byte[] getImageData()
```


OLE オブジェクトの画像をバイト配列として表します。

**Returns:**
byte[]
### getMappingMode() {#getMappingMode--}
```
public int getMappingMode()
```


この属性は、外部データがメタファイルの場合にのみ意味があります。値はメタファイルのマッピングモードを示します。

**Returns:**
int
### getObjectData() {#getObjectData--}
```
public byte[] getObjectData()
```


埋め込みOLEオブジェクトデータをバイト配列として表します。

**Returns:**
byte[]
### getObjectHeight() {#getObjectHeight--}
```
public double getObjectHeight()
```


この属性は、外部データがOLE2埋め込みオブジェクトの場合にのみ意味があります。値はオブジェクトの高さをページ単位で表します。

**Returns:**
double
### getObjectSourceFullName() {#getObjectSourceFullName--}
```
public String getObjectSourceFullName()
```


リンクされたOLEオブジェクトのソースファイルの完全な名前を返します。ファイルタイプが OleFileType.Unknown の場合にのみ、ソースの完全名の設定をサポートします。例：wav ファイル、avi ファイルなど。

**Returns:**
java.lang.String
### getObjectType() {#getObjectType--}
```
public int getObjectType()
```


ForeignType 属性が "Object" の場合、ForeignData 要素にも ObjectType 属性が必要です。

**Returns:**
int
### getObjectWidth() {#getObjectWidth--}
```
public double getObjectWidth()
```


この属性は、外部データがOLE2埋め込みオブジェクトの場合にのみ意味があります。値はオブジェクトの幅をページ単位で表します。

**Returns:**
double
### getShowAsIcon() {#getShowAsIcon--}
```
public int getShowAsIcon()
```


この属性は、外部データがOLE2埋め込みオブジェクトの場合にのみ意味があります。

**Returns:**
int
### getValue() {#getValue--}
```
public byte[] getValue()
```


Windows メタファイル、ビットマップ、OLE データなどの画像データの MIME (Multipurpose Internet Mail Extensions) エンコードされた BLOB を含みます。

**Returns:**
byte[]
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




### setCompressionLevel(double value) {#setCompressionLevel-double-}
```
public void setCompressionLevel(double value)
```


このプロパティの説明については、[getCompressionLevel()](../../com.aspose.diagram/foreigndata\#getCompressionLevel--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | double |  |

### setCompressionType(int value) {#setCompressionType-int-}
```
public void setCompressionType(int value)
```


このプロパティの説明については、[getCompressionType()](../../com.aspose.diagram/foreigndata\#getCompressionType--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setExtentX(double value) {#setExtentX-double-}
```
public void setExtentX(double value)
```


このプロパティの説明については、[getExtentX()](../../com.aspose.diagram/foreigndata\#getExtentX--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | double |  |

### setExtentY(double value) {#setExtentY-double-}
```
public void setExtentY(double value)
```


このプロパティの説明については、[getExtentY()](../../com.aspose.diagram/foreigndata\#getExtentY--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | double |  |

### setForeignType(int value) {#setForeignType-int-}
```
public void setForeignType(int value)
```


このプロパティの説明については、[getForeignType()](../../com.aspose.diagram/foreigndata\#getForeignType--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setImageData(byte[] value) {#setImageData-byte---}
```
public void setImageData(byte[] value)
```


このプロパティの説明については、[getImageData()](../../com.aspose.diagram/foreigndata\#getImageData--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | byte[] |  |

### setMappingMode(int value) {#setMappingMode-int-}
```
public void setMappingMode(int value)
```


このプロパティの説明については、[getMappingMode()](../../com.aspose.diagram/foreigndata\#getMappingMode--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setObjectData(byte[] value) {#setObjectData-byte---}
```
public void setObjectData(byte[] value)
```


このプロパティの説明については、[getObjectData()](../../com.aspose.diagram/foreigndata\#getObjectData--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | byte[] |  |

### setObjectHeight(double value) {#setObjectHeight-double-}
```
public void setObjectHeight(double value)
```


このプロパティの説明については、[getObjectHeight()](../../com.aspose.diagram/foreigndata\#getObjectHeight--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | double |  |

### setObjectSourceFullName(String value) {#setObjectSourceFullName-java.lang.String-}
```
public void setObjectSourceFullName(String value)
```


このプロパティの説明については、[getObjectSourceFullName()](../../com.aspose.diagram/foreigndata\#getObjectSourceFullName--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setObjectType(int value) {#setObjectType-int-}
```
public void setObjectType(int value)
```


このプロパティの説明については、[getObjectType()](../../com.aspose.diagram/foreigndata\#getObjectType--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setObjectWidth(double value) {#setObjectWidth-double-}
```
public void setObjectWidth(double value)
```


このプロパティの説明については、[getObjectWidth()](../../com.aspose.diagram/foreigndata\#getObjectWidth--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | double |  |

### setShowAsIcon(int value) {#setShowAsIcon-int-}
```
public void setShowAsIcon(int value)
```


このプロパティの説明については、[getShowAsIcon()](../../com.aspose.diagram/foreigndata\#getShowAsIcon--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setValue(byte[] value) {#setValue-byte---}
```
public void setValue(byte[] value)
```


このプロパティの説明については、[getValue()](../../com.aspose.diagram/foreigndata\#getValue--) をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | byte[] |  |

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

