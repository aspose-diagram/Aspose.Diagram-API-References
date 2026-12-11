---
title: "StreamProviderOptions"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Akış seçeneklerini temsil eder."
type: docs
weight: 413
url: /tr/java/com.aspose.diagram/streamprovideroptions/
---

**Inheritance:**
java.lang.Object
```
public class StreamProviderOptions
```

Akış seçeneklerini temsil eder.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [StreamProviderOptions()](#StreamProviderOptions--) |  |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefaultPath()](#getDefaultPath--) | Referans alınan kaynak için oluşturulan html dosyasında kaydedilen varsayılan yol(URL). |
| [getStream()](#getStream--) | Kaydedilen veriyi yazmak için çıktı akışını alır/ayarlar |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCustomPath(String value)](#setCustomPath-java.lang.String-) | Referans alınan kaynak için oluşturulan html dosyasında kaydedilen kullanıcı özelleştirilmiş yol(URL). |
| [setStream(OutputStream value)](#setStream-java.io.OutputStream-) | Bu özelliğin açıklaması için lütfen [getStream()](../../com.aspose.diagram/streamprovideroptions\#getStream--) adresine bakın |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### StreamProviderOptions() {#StreamProviderOptions--}
```
public StreamProviderOptions()
```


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
### getDefaultPath() {#getDefaultPath--}
```
public String getDefaultPath()
```


Referans alınan kaynak için oluşturulan html dosyasında kaydedilen varsayılan yol(URL). Örneğin, sheet verileri xxx\_files/sheet001.htm içinde kaydedilir, ana html dosyasında kullanılan url "src=\"xxx\_files/sheet001.htm\"" gibi olmalıdır.

**Returns:**
java.lang.String
### getStream() {#getStream--}
```
public OutputStream getStream()
```


Kaydedilen veriyi yazmak için çıktı akışını alır/ayarlar

**Returns:**
java.io.OutputStream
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




### setCustomPath(String value) {#setCustomPath-java.lang.String-}
```
public void setCustomPath(String value)
```


Referans alınan kaynak için oluşturulan html dosyasında kaydedilen kullanıcı özelleştirilmiş yol(URL). Kullanıcı tarafından tanımlanmazsa, DefaultPath kullanılacaktır. Örneğin, sheet verileri kullanıcı tarafından d:/sheet001.htm konumuna kaydedilir, ana html dosyasında kullanılan url "d:/sheet001.htm" veya ana html dosyası tarafından erişilebilen başka geçerli bir göreli yol olmalıdır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setStream(OutputStream value) {#setStream-java.io.OutputStream-}
```
public void setStream(OutputStream value)
```


Bu özelliğin açıklaması için lütfen [getStream()](../../com.aspose.diagram/streamprovideroptions\#getStream--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.io.OutputStream |  |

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

