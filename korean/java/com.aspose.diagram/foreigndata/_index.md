---
title: "ForeignData"
second_title: "Aspose.Diagram for Java API Reference"
description: "Contains a MIME Multipurpose Internet Mail Extensions encoded BLOB of picture data such as Windows metafile bitmap or OLE data."
type: docs
weight: 174
url: /ko/java/com.aspose.diagram/foreigndata/
---

**Inheritance:**
java.lang.Object
```
public class ForeignData
```

Windows 메타파일, 비트맵 또는 OLE 데이터와 같은 그림 데이터의 MIME(다목적 인터넷 메일 확장) 인코딩 BLOB을 포함합니다.
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [deepClone()](#deepClone--) | Creates deep copy of this instance. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCompressionLevel()](#getCompressionLevel--) | 이 속성은 외부 데이터가 DIB, JPG, PNG, TIFF 또는 GIF 파일과 같은 래스터 기반 외부 객체인 경우에만 의미가 있습니다. |
| [getCompressionType()](#getCompressionType--) | 이 속성은 외부 데이터가 DIB, JPG, PNG, TIFF 또는 GIF 파일과 같은 래스터 기반 외부 객체인 경우에만 의미가 있습니다. |
| [getExtentX()](#getExtentX--) | This attribute is only meaningful if the foreign data is a metafile. |
| [getExtentY()](#getExtentY--) | This attribute is only meaningful if the foreign data is a metafile. |
| [getForeignType()](#getForeignType--) | 데이터 유형. |
| [getImageData()](#getImageData--) | Represents image of ole object as byte array. |
| [getMappingMode()](#getMappingMode--) | This attribute is only meaningful if the foreign data is a metafile. |
| [getObjectData()](#getObjectData--) | Represents embedded ole object data as byte array. |
| [getObjectHeight()](#getObjectHeight--) | This attribute is only meaningful if the foreign data is an OLE2 embedded object. |
| [getObjectSourceFullName()](#getObjectSourceFullName--) | Returns the source full name of the source file for the linked OLE object. |
| [getObjectType()](#getObjectType--) | ForeignType 속성이 "Object"인 경우, ForeignData 요소에도 ObjectType 속성이 있어야 합니다. |
| [getObjectWidth()](#getObjectWidth--) | This attribute is only meaningful if the foreign data is an OLE2 embedded object. |
| [getShowAsIcon()](#getShowAsIcon--) | This attribute is only meaningful if the foreign data is an OLE2 embedded object. |
| [getValue()](#getValue--) | Windows 메타파일, 비트맵 또는 OLE 데이터와 같은 그림 데이터의 MIME(다목적 인터넷 메일 확장) 인코딩 BLOB을 포함합니다. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCompressionLevel(double value)](#setCompressionLevel-double-) | For the description of this property, please see [getCompressionLevel()](../../com.aspose.diagram/foreigndata\#getCompressionLevel--) |
| [setCompressionType(int value)](#setCompressionType-int-) | For the description of this property, please see [getCompressionType()](../../com.aspose.diagram/foreigndata\#getCompressionType--) |
| [setExtentX(double value)](#setExtentX-double-) | For the description of this property, please see [getExtentX()](../../com.aspose.diagram/foreigndata\#getExtentX--) |
| [setExtentY(double value)](#setExtentY-double-) | For the description of this property, please see [getExtentY()](../../com.aspose.diagram/foreigndata\#getExtentY--) |
| [setForeignType(int value)](#setForeignType-int-) | For the description of this property, please see [getForeignType()](../../com.aspose.diagram/foreigndata\#getForeignType--) |
| [setImageData(byte[] value)](#setImageData-byte---) | For the description of this property, please see [getImageData()](../../com.aspose.diagram/foreigndata\#getImageData--) |
| [setMappingMode(int value)](#setMappingMode-int-) | For the description of this property, please see [getMappingMode()](../../com.aspose.diagram/foreigndata\#getMappingMode--) |
| [setObjectData(byte[] value)](#setObjectData-byte---) | For the description of this property, please see [getObjectData()](../../com.aspose.diagram/foreigndata\#getObjectData--) |
| [setObjectHeight(double value)](#setObjectHeight-double-) | For the description of this property, please see [getObjectHeight()](../../com.aspose.diagram/foreigndata\#getObjectHeight--) |
| [setObjectSourceFullName(String value)](#setObjectSourceFullName-java.lang.String-) | For the description of this property, please see [getObjectSourceFullName()](../../com.aspose.diagram/foreigndata\#getObjectSourceFullName--) |
| [setObjectType(int value)](#setObjectType-int-) | For the description of this property, please see [getObjectType()](../../com.aspose.diagram/foreigndata\#getObjectType--) |
| [setObjectWidth(double value)](#setObjectWidth-double-) | For the description of this property, please see [getObjectWidth()](../../com.aspose.diagram/foreigndata\#getObjectWidth--) |
| [setShowAsIcon(int value)](#setShowAsIcon-int-) | For the description of this property, please see [getShowAsIcon()](../../com.aspose.diagram/foreigndata\#getShowAsIcon--) |
| [setValue(byte[] value)](#setValue-byte---) | For the description of this property, please see [getValue()](../../com.aspose.diagram/foreigndata\#getValue--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Creates deep copy of this instance.

**Returns:**
java.lang.Object -
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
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


This attribute is only meaningful if the foreign data is a raster-based foreign object, such as a DIB, JPG, PNG, TIFF, or GIF file. The value indicates the level of compression applied to the file. Compression level is measured in hundreds of a percent.

**Returns:**
double
### getCompressionType() {#getCompressionType--}
```
public int getCompressionType()
```


This attribute is only meaningful if the foreign data is a raster-based foreign object, such as a DIB, JPG, PNG, TIFF, or GIF file. The value indicates the type of compression applied to the file.

**Returns:**
int
### getExtentX() {#getExtentX--}
```
public double getExtentX()
```


This attribute is only meaningful if the foreign data is a metafile. The value indicates the horizontal extent of the metafile.

**Returns:**
double
### getExtentY() {#getExtentY--}
```
public double getExtentY()
```


This attribute is only meaningful if the foreign data is a metafile. The value indicates the vertical extent of the metafile.

**Returns:**
double
### getForeignType() {#getForeignType--}
```
public int getForeignType()
```


데이터 유형.

**Returns:**
int
### getImageData() {#getImageData--}
```
public byte[] getImageData()
```


Represents image of ole object as byte array.

**Returns:**
byte[]
### getMappingMode() {#getMappingMode--}
```
public int getMappingMode()
```


This attribute is only meaningful if the foreign data is a metafile. The value indicates the metafile mapping mode.

**Returns:**
int
### getObjectData() {#getObjectData--}
```
public byte[] getObjectData()
```


Represents embedded ole object data as byte array.

**Returns:**
byte[]
### getObjectHeight() {#getObjectHeight--}
```
public double getObjectHeight()
```


This attribute is only meaningful if the foreign data is an OLE2 embedded object. The value expresses the height of the object in page units.

**Returns:**
double
### getObjectSourceFullName() {#getObjectSourceFullName--}
```
public String getObjectSourceFullName()
```


Returns the source full name of the source file for the linked OLE object. Only supports setting the source full name when the file type is OleFileType.Unknown. Such as wav file ,avi file..etc..

**Returns:**
java.lang.String
### getObjectType() {#getObjectType--}
```
public int getObjectType()
```


ForeignType 속성이 "Object"인 경우, ForeignData 요소에도 ObjectType 속성이 있어야 합니다.

**Returns:**
int
### getObjectWidth() {#getObjectWidth--}
```
public double getObjectWidth()
```


This attribute is only meaningful if the foreign data is an OLE2 embedded object. The value expresses the width of the object in page units.

**Returns:**
double
### getShowAsIcon() {#getShowAsIcon--}
```
public int getShowAsIcon()
```


This attribute is only meaningful if the foreign data is an OLE2 embedded object.

**Returns:**
int
### getValue() {#getValue--}
```
public byte[] getValue()
```


Windows 메타파일, 비트맵 또는 OLE 데이터와 같은 그림 데이터의 MIME(다목적 인터넷 메일 확장) 인코딩 BLOB을 포함합니다.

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


For the description of this property, please see [getCompressionLevel()](../../com.aspose.diagram/foreigndata\#getCompressionLevel--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | double |  |

### setCompressionType(int value) {#setCompressionType-int-}
```
public void setCompressionType(int value)
```


For the description of this property, please see [getCompressionType()](../../com.aspose.diagram/foreigndata\#getCompressionType--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### setExtentX(double value) {#setExtentX-double-}
```
public void setExtentX(double value)
```


For the description of this property, please see [getExtentX()](../../com.aspose.diagram/foreigndata\#getExtentX--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | double |  |

### setExtentY(double value) {#setExtentY-double-}
```
public void setExtentY(double value)
```


For the description of this property, please see [getExtentY()](../../com.aspose.diagram/foreigndata\#getExtentY--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | double |  |

### setForeignType(int value) {#setForeignType-int-}
```
public void setForeignType(int value)
```


For the description of this property, please see [getForeignType()](../../com.aspose.diagram/foreigndata\#getForeignType--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### setImageData(byte[] value) {#setImageData-byte---}
```
public void setImageData(byte[] value)
```


For the description of this property, please see [getImageData()](../../com.aspose.diagram/foreigndata\#getImageData--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | byte[] |  |

### setMappingMode(int value) {#setMappingMode-int-}
```
public void setMappingMode(int value)
```


For the description of this property, please see [getMappingMode()](../../com.aspose.diagram/foreigndata\#getMappingMode--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### setObjectData(byte[] value) {#setObjectData-byte---}
```
public void setObjectData(byte[] value)
```


For the description of this property, please see [getObjectData()](../../com.aspose.diagram/foreigndata\#getObjectData--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | byte[] |  |

### setObjectHeight(double value) {#setObjectHeight-double-}
```
public void setObjectHeight(double value)
```


For the description of this property, please see [getObjectHeight()](../../com.aspose.diagram/foreigndata\#getObjectHeight--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | double |  |

### setObjectSourceFullName(String value) {#setObjectSourceFullName-java.lang.String-}
```
public void setObjectSourceFullName(String value)
```


For the description of this property, please see [getObjectSourceFullName()](../../com.aspose.diagram/foreigndata\#getObjectSourceFullName--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### setObjectType(int value) {#setObjectType-int-}
```
public void setObjectType(int value)
```


For the description of this property, please see [getObjectType()](../../com.aspose.diagram/foreigndata\#getObjectType--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### setObjectWidth(double value) {#setObjectWidth-double-}
```
public void setObjectWidth(double value)
```


For the description of this property, please see [getObjectWidth()](../../com.aspose.diagram/foreigndata\#getObjectWidth--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | double |  |

### setShowAsIcon(int value) {#setShowAsIcon-int-}
```
public void setShowAsIcon(int value)
```


For the description of this property, please see [getShowAsIcon()](../../com.aspose.diagram/foreigndata\#getShowAsIcon--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### setValue(byte[] value) {#setValue-byte---}
```
public void setValue(byte[] value)
```


For the description of this property, please see [getValue()](../../com.aspose.diagram/foreigndata\#getValue--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | byte[] |  |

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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

