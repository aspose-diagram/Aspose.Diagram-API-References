---
title: "ForeignData"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Windows metafile bitmap'i veya OLE verisi gibi resim verilerinin MIME Çok Amaçlı Internet Mail Uzantıları (MIME Multipurpose Internet Mail Extensions) ile kodlanmış BLOB'unu içerir."
type: docs
weight: 174
url: /tr/java/com.aspose.diagram/foreigndata/
---

**Inheritance:**
java.lang.Object
```
public class ForeignData
```

Windows metafile, bitmap veya OLE verisi gibi resim verilerinin MIME (Multipurpose Internet Mail Extensions) kodlu BLOB'unu içerir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCompressionLevel()](#getCompressionLevel--) | Bu öznitelik yalnızca dış veri bir DIB, JPG, PNG, TIFF veya GIF dosyası gibi raster tabanlı bir dış nesne olduğunda anlamlıdır. |
| [getCompressionType()](#getCompressionType--) | Bu öznitelik yalnızca dış veri bir DIB, JPG, PNG, TIFF veya GIF dosyası gibi raster tabanlı bir dış nesne olduğunda anlamlıdır. |
| [getExtentX()](#getExtentX--) | Bu öznitelik yalnızca dış veri bir metafile ise anlamlıdır. |
| [getExtentY()](#getExtentY--) | Bu öznitelik yalnızca dış veri bir metafile ise anlamlıdır. |
| [getForeignType()](#getForeignType--) | Veri türü. |
| [getImageData()](#getImageData--) | OLE nesnesinin görüntüsünü bayt dizisi olarak temsil eder. |
| [getMappingMode()](#getMappingMode--) | Bu öznitelik yalnızca dış veri bir metafile ise anlamlıdır. |
| [getObjectData()](#getObjectData--) | Gömülü ole nesne verisini bayt dizisi olarak temsil eder. |
| [getObjectHeight()](#getObjectHeight--) | Bu öznitelik yalnızca yabancı veri bir OLE2 gömülü nesne ise anlamlıdır. |
| [getObjectSourceFullName()](#getObjectSourceFullName--) | Bağlantılı OLE nesnesi için kaynak dosyanın tam adını döndürür. |
| [getObjectType()](#getObjectType--) | ForeignType özniteliği "Object" ise, ForeignData öğesi de bir ObjectType özniteliğine sahip olmalıdır. |
| [getObjectWidth()](#getObjectWidth--) | Bu öznitelik yalnızca yabancı veri bir OLE2 gömülü nesne ise anlamlıdır. |
| [getShowAsIcon()](#getShowAsIcon--) | Bu öznitelik yalnızca yabancı veri bir OLE2 gömülü nesne ise anlamlıdır. |
| [getValue()](#getValue--) | Windows metafile, bitmap veya OLE verisi gibi resim verilerinin MIME (Multipurpose Internet Mail Extensions) kodlu BLOB'unu içerir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCompressionLevel(double value)](#setCompressionLevel-double-) | Bu özelliğin açıklaması için lütfen [getCompressionLevel()](../../com.aspose.diagram/foreigndata\#getCompressionLevel--) adresine bakın. |
| [setCompressionType(int value)](#setCompressionType-int-) | Bu özelliğin açıklaması için lütfen [getCompressionType()](../../com.aspose.diagram/foreigndata\#getCompressionType--) adresine bakın. |
| [setExtentX(double value)](#setExtentX-double-) | Bu özelliğin açıklaması için lütfen [getExtentX()](../../com.aspose.diagram/foreigndata\#getExtentX--) adresine bakın. |
| [setExtentY(double value)](#setExtentY-double-) | Bu özelliğin açıklaması için lütfen [getExtentY()](../../com.aspose.diagram/foreigndata\#getExtentY--) adresine bakın. |
| [setForeignType(int value)](#setForeignType-int-) | Bu özelliğin açıklaması için lütfen [getForeignType()](../../com.aspose.diagram/foreigndata\#getForeignType--) adresine bakın. |
| [setImageData(byte[] value)](#setImageData-byte---) | Bu özelliğin açıklaması için lütfen [getImageData()](../../com.aspose.diagram/foreigndata\#getImageData--) adresine bakın. |
| [setMappingMode(int value)](#setMappingMode-int-) | Bu özelliğin açıklaması için lütfen [getMappingMode()](../../com.aspose.diagram/foreigndata\#getMappingMode--) adresine bakın. |
| [setObjectData(byte[] value)](#setObjectData-byte---) | Bu özelliğin açıklaması için lütfen [getObjectData()](../../com.aspose.diagram/foreigndata\#getObjectData--) adresine bakın. |
| [setObjectHeight(double value)](#setObjectHeight-double-) | Bu özelliğin açıklaması için lütfen [getObjectHeight()](../../com.aspose.diagram/foreigndata\#getObjectHeight--) adresine bakın. |
| [setObjectSourceFullName(String value)](#setObjectSourceFullName-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getObjectSourceFullName()](../../com.aspose.diagram/foreigndata\#getObjectSourceFullName--) adresine bakın. |
| [setObjectType(int value)](#setObjectType-int-) | Bu özelliğin açıklaması için lütfen [getObjectType()](../../com.aspose.diagram/foreigndata\#getObjectType--) adresine bakın. |
| [setObjectWidth(double value)](#setObjectWidth-double-) | Bu özelliğin açıklaması için lütfen [getObjectWidth()](../../com.aspose.diagram/foreigndata\#getObjectWidth--) adresine bakın. |
| [setShowAsIcon(int value)](#setShowAsIcon-int-) | Bu özelliğin açıklaması için lütfen [getShowAsIcon()](../../com.aspose.diagram/foreigndata\#getShowAsIcon--) adresine bakın. |
| [setValue(byte[] value)](#setValue-byte---) | Bu özelliğin açıklaması için lütfen [getValue()](../../com.aspose.diagram/foreigndata\#getValue--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Bu örneğin derin bir kopyasını oluşturur.

**Returns:**
java.lang.Object -
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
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


Bu öznitelik yalnızca yabancı veri bir raster tabanlı nesne, örneğin DIB, JPG, PNG, TIFF veya GIF dosyası ise anlamlıdır. Değer, dosyaya uygulanan sıkıştırma seviyesini gösterir. Sıkıştırma seviyesi yüzde yüzlerce birim olarak ölçülür.

**Returns:**
double
### getCompressionType() {#getCompressionType--}
```
public int getCompressionType()
```


Bu öznitelik yalnızca yabancı veri bir raster tabanlı nesne, örneğin DIB, JPG, PNG, TIFF veya GIF dosyası ise anlamlıdır. Değer, dosyaya uygulanan sıkıştırma tipini gösterir.

**Returns:**
int
### getExtentX() {#getExtentX--}
```
public double getExtentX()
```


Bu öznitelik yalnızca yabancı veri bir metafile ise anlamlıdır. Değer, metafilenin yatay genişliğini gösterir.

**Returns:**
double
### getExtentY() {#getExtentY--}
```
public double getExtentY()
```


Bu öznitelik yalnızca yabancı veri bir metafile ise anlamlıdır. Değer, metafilenin dikey genişliğini gösterir.

**Returns:**
double
### getForeignType() {#getForeignType--}
```
public int getForeignType()
```


Veri türü.

**Returns:**
int
### getImageData() {#getImageData--}
```
public byte[] getImageData()
```


OLE nesnesinin görüntüsünü bayt dizisi olarak temsil eder.

**Returns:**
byte[]
### getMappingMode() {#getMappingMode--}
```
public int getMappingMode()
```


Bu öznitelik yalnızca yabancı veri bir metafile ise anlamlıdır. Değer, metafilenin eşleme modunu gösterir.

**Returns:**
int
### getObjectData() {#getObjectData--}
```
public byte[] getObjectData()
```


Gömülü ole nesne verisini bayt dizisi olarak temsil eder.

**Returns:**
byte[]
### getObjectHeight() {#getObjectHeight--}
```
public double getObjectHeight()
```


Bu öznitelik yalnızca yabancı veri bir OLE2 gömülü nesne ise anlamlıdır. Değer, nesnenin sayfa birimlerinde yüksekliğini ifade eder.

**Returns:**
double
### getObjectSourceFullName() {#getObjectSourceFullName--}
```
public String getObjectSourceFullName()
```


Bağlantılı OLE nesnesi için kaynak dosyanın tam adını döndürür. Kaynak tam adı yalnızca dosya türü OleFileType.Unknown olduğunda ayarlanabilir. Örneğin wav dosyası, avi dosyası vb.

**Returns:**
java.lang.String
### getObjectType() {#getObjectType--}
```
public int getObjectType()
```


ForeignType özniteliği "Object" ise, ForeignData öğesi de bir ObjectType özniteliğine sahip olmalıdır.

**Returns:**
int
### getObjectWidth() {#getObjectWidth--}
```
public double getObjectWidth()
```


Bu öznitelik yalnızca yabancı veri bir OLE2 gömülü nesne ise anlamlıdır. Değer, nesnenin sayfa birimlerinde genişliğini ifade eder.

**Returns:**
double
### getShowAsIcon() {#getShowAsIcon--}
```
public int getShowAsIcon()
```


Bu öznitelik yalnızca yabancı veri bir OLE2 gömülü nesne ise anlamlıdır.

**Returns:**
int
### getValue() {#getValue--}
```
public byte[] getValue()
```


Windows metafile, bitmap veya OLE verisi gibi resim verilerinin MIME (Multipurpose Internet Mail Extensions) kodlu BLOB'unu içerir.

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


Bu özelliğin açıklaması için lütfen [getCompressionLevel()](../../com.aspose.diagram/foreigndata\#getCompressionLevel--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setCompressionType(int value) {#setCompressionType-int-}
```
public void setCompressionType(int value)
```


Bu özelliğin açıklaması için lütfen [getCompressionType()](../../com.aspose.diagram/foreigndata\#getCompressionType--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setExtentX(double value) {#setExtentX-double-}
```
public void setExtentX(double value)
```


Bu özelliğin açıklaması için lütfen [getExtentX()](../../com.aspose.diagram/foreigndata\#getExtentX--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setExtentY(double value) {#setExtentY-double-}
```
public void setExtentY(double value)
```


Bu özelliğin açıklaması için lütfen [getExtentY()](../../com.aspose.diagram/foreigndata\#getExtentY--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setForeignType(int value) {#setForeignType-int-}
```
public void setForeignType(int value)
```


Bu özelliğin açıklaması için lütfen [getForeignType()](../../com.aspose.diagram/foreigndata\#getForeignType--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setImageData(byte[] value) {#setImageData-byte---}
```
public void setImageData(byte[] value)
```


Bu özelliğin açıklaması için lütfen [getImageData()](../../com.aspose.diagram/foreigndata\#getImageData--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | byte[] |  |

### setMappingMode(int value) {#setMappingMode-int-}
```
public void setMappingMode(int value)
```


Bu özelliğin açıklaması için lütfen [getMappingMode()](../../com.aspose.diagram/foreigndata\#getMappingMode--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setObjectData(byte[] value) {#setObjectData-byte---}
```
public void setObjectData(byte[] value)
```


Bu özelliğin açıklaması için lütfen [getObjectData()](../../com.aspose.diagram/foreigndata\#getObjectData--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | byte[] |  |

### setObjectHeight(double value) {#setObjectHeight-double-}
```
public void setObjectHeight(double value)
```


Bu özelliğin açıklaması için lütfen [getObjectHeight()](../../com.aspose.diagram/foreigndata\#getObjectHeight--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setObjectSourceFullName(String value) {#setObjectSourceFullName-java.lang.String-}
```
public void setObjectSourceFullName(String value)
```


Bu özelliğin açıklaması için lütfen [getObjectSourceFullName()](../../com.aspose.diagram/foreigndata\#getObjectSourceFullName--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setObjectType(int value) {#setObjectType-int-}
```
public void setObjectType(int value)
```


Bu özelliğin açıklaması için lütfen [getObjectType()](../../com.aspose.diagram/foreigndata\#getObjectType--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setObjectWidth(double value) {#setObjectWidth-double-}
```
public void setObjectWidth(double value)
```


Bu özelliğin açıklaması için lütfen [getObjectWidth()](../../com.aspose.diagram/foreigndata\#getObjectWidth--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double |  |

### setShowAsIcon(int value) {#setShowAsIcon-int-}
```
public void setShowAsIcon(int value)
```


Bu özelliğin açıklaması için lütfen [getShowAsIcon()](../../com.aspose.diagram/foreigndata\#getShowAsIcon--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setValue(byte[] value) {#setValue-byte---}
```
public void setValue(byte[] value)
```


Bu özelliğin açıklaması için lütfen [getValue()](../../com.aspose.diagram/foreigndata\#getValue--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | byte[] |  |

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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

