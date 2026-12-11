---
title: "PdfPermissions"
second_title: "Aspose.Diagram for Java API Referansı"
description: "PDF belgesi için kullanıcı izinlerini belirtir."
type: docs
weight: 300
url: /tr/java/com.aspose.diagram/pdfpermissions/
---

**Inheritance:**
java.lang.Object
```
public final class PdfPermissions
```

PDF belgesi için kullanıcı izinlerini belirtir.
## Alanlar

| Alan | Açıklama |
| --- | --- |
| [ALLOW_ALL](#ALLOW-ALL) | PDF belgesinde tüm işlemlere izin verir. |
| [CONTENT_COPY](#CONTENT-COPY) | Belgeden metin ve grafik kopyalamaya veya başka yollarla çıkarmaya izin verir, erişilebilirlik amaçlı çıkarımı da içerir. |
| [CONTENT_COPY_FOR_ACCESSIBILITY](#CONTENT-COPY-FOR-ACCESSIBILITY) | Engelli kullanıcılar için erişilebilirliği desteklemek veya diğer amaçlarla metin ve grafik çıkarmaya izin verir. |
| [DISALLOW_ALL](#DISALLOW-ALL) | PDF belgesinde tüm işlemlere izin vermez. |
| [DOCUMENT_ASSEMBLY](#DOCUMENT-ASSEMBLY) | Belgeyi birleştirmeye izin verir: sayfa ekleme, döndürme veya silme ve yer imleri veya küçük resimler gibi gezinme öğeleri oluşturma. |
| [FILL_IN](#FILL-IN) | Formları doldurmaya ve belgeyi imzalamaya izin verir. |
| [HIGH_RESOLUTION_PRINTING](#HIGH-RESOLUTION-PRINTING) | Belgenin mümkün olan en yüksek çözünürlükte yazdırılmasına izin verir. RC4 40-bit şifreleme kullanıldığında, bu seçenek yok sayılır ve Printing ayarlandığında yüksek çözünürlüklü yazdırma izin verilir. |
| [MODIFY_ANNOTATIONS](#MODIFY-ANNOTATIONS) | Metin ek açıklamalarının eklenmesine veya değiştirilmesine izin verir. |
| [MODIFY_CONTENTS](#MODIFY-CONTENTS) | Belgenin \u9225\u6a9a içeriğinin değiştirilmesine izin verir. |
| [PRINTING](#PRINTING) | Belgenin yazdırılmasına izin verir. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ALLOW_ALL {#ALLOW-ALL}
```
public static final int ALLOW_ALL
```


PDF belgesinde tüm işlemlere izin verir.

### CONTENT_COPY {#CONTENT-COPY}
```
public static final int CONTENT_COPY
```


Belgeden metin ve grafik kopyalamaya veya başka yollarla çıkarmaya izin verir, erişilebilirlik amaçlı çıkarımı da içerir.

### CONTENT_COPY_FOR_ACCESSIBILITY {#CONTENT-COPY-FOR-ACCESSIBILITY}
```
public static final int CONTENT_COPY_FOR_ACCESSIBILITY
```


Engelli kullanıcılar için erişilebilirliği desteklemek veya diğer amaçlarla metin ve grafik çıkarılmasına izin verir. RC4 40-bit şifreleme kullanıldığında, bu seçenek yok sayılır ve ContentCopy ayarlandığında erişilebilirliğe izin verilir.

### DISALLOW_ALL {#DISALLOW-ALL}
```
public static final int DISALLOW_ALL
```


PDF belgesi üzerindeki tüm işlemlere izin vermez. Bu varsayılan değerdir.

### DOCUMENT_ASSEMBLY {#DOCUMENT-ASSEMBLY}
```
public static final int DOCUMENT_ASSEMBLY
```


Belgeyi birleştirmeye izin verir: sayfaları ekleme, döndürme veya silme ve yer imleri veya küçük resim gibi gezinme öğeleri oluşturma. RC4 40-bit şifreleme kullanıldığında, bu seçenek yok sayılır ve ModifyContents ayarlandığında belge birleştirmeye izin verilir.

### FILL_IN {#FILL-IN}
```
public static final int FILL_IN
```


Formları doldurmaya ve belgeyi imzalamaya izin verir. RC4 40-bit şifreleme kullanıldığında, bu seçenek yok sayılır ve ModifyAnnotations ayarlandığında form doldurmaya izin verilir.

### HIGH_RESOLUTION_PRINTING {#HIGH-RESOLUTION-PRINTING}
```
public static final int HIGH_RESOLUTION_PRINTING
```


Belgenin mümkün olan en yüksek çözünürlükte yazdırılmasına izin verir. RC4 40-bit şifreleme kullanıldığında, bu seçenek yok sayılır ve Printing ayarlandığında yüksek çözünürlüklü yazdırma izin verilir.

### MODIFY_ANNOTATIONS {#MODIFY-ANNOTATIONS}
```
public static final int MODIFY_ANNOTATIONS
```


Metin ek açıklamalarının eklenmesine veya değiştirilmesine izin verir. RC4 40-bit şifreleme kullanıldığında, bu seçenek aynı zamanda form alanlarını doldurmaya da izin verir.

### MODIFY_CONTENTS {#MODIFY-CONTENTS}
```
public static final int MODIFY_CONTENTS
```


Belgenin \u9225\u6a9a içeriğinin değiştirilmesine izin verir.

### PRINTING {#PRINTING}
```
public static final int PRINTING
```


Belgenin yazdırılmasına izin verir.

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

