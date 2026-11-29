---
title: "DiagramSaveOptions"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Visio VDXVSX formatına bir diyagram kaydederken ek seçenekleri belirtmek için kullanılabilir."
type: docs
weight: 125
url: /tr/java/com.aspose.diagram/diagramsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.SaveOptions](../../com.aspose.diagram/saveoptions)
```
public class DiagramSaveOptions extends SaveOptions
```

Visio (VDX\VSX) formatına bir diyagram kaydederken ek seçenekleri belirtmek için kullanılabilir. Şu anda yalnızca SaveFormat özelliğini sağlar, ancak gelecekte başka seçenekler eklenecek.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [DiagramSaveOptions()](#DiagramSaveOptions--) | VDX formatında bir diyagram kaydetmek için kullanılabilecek bu sınıfın yeni bir örneğini başlatır. |
| [DiagramSaveOptions(int saveFormat)](#DiagramSaveOptions-int-) | VDX veya VSX formatında bir diyagram kaydetmek için kullanılabilecek bu sınıfın yeni bir örneğini başlatır. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [createSaveOptions(int saveFormat)](#createSaveOptions-int-) | Belirtilen kaydetme formatına uygun bir sınıfın kaydetme seçenekleri nesnesini oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAutoFitPageToDrawingContent()](#getAutoFitPageToDrawingContent--) | Sayfanın çizim içeriğine sığacak şekilde büyütülüp büyütülmeyeceğini tanımlar. |
| [getClass()](#getClass--) |  |
| [getDefaultFont()](#getDefaultFont--) | Diyagramdaki karakterler Unicode olduğunda ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, pdf, görüntü veya XPS'de blok olarak görünebilir. |
| [getSaveFormat()](#getSaveFormat--) | Bu kaydetme seçenekleri nesnesi kullanılırsa oluşturulan diyagramın kaydedileceği formatı belirtir. |
| [getWarningCallback()](#getWarningCallback--) | uyarı geri çağrısı. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAutoFitPageToDrawingContent(boolean value)](#setAutoFitPageToDrawingContent-boolean-) | Bu özelliğin açıklaması için lütfen [getAutoFitPageToDrawingContent()](../../com.aspose.diagram/diagramsaveoptions\#getAutoFitPageToDrawingContent--) adresine bakın. |
| [setDefaultFont(String value)](#setDefaultFont-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--) adresine bakın. |
| [setSaveFormat(int value)](#setSaveFormat-int-) | Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/diagramsaveoptions\#getSaveFormat--) adresine bakın. |
| [setWarningCallback(IWarningCallback value)](#setWarningCallback-com.aspose.diagram.IWarningCallback-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DiagramSaveOptions() {#DiagramSaveOptions--}
```
public DiagramSaveOptions()
```


VDX formatında bir diyagram kaydetmek için kullanılabilecek bu sınıfın yeni bir örneğini başlatır.

### DiagramSaveOptions(int saveFormat) {#DiagramSaveOptions-int-}
```
public DiagramSaveOptions(int saveFormat)
```


VDX veya VSX formatında bir diyagram kaydetmek için kullanılabilecek bu sınıfın yeni bir örneğini başlatır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| saveFormat | int |  |

### createSaveOptions(int saveFormat) {#createSaveOptions-int-}
```
public static SaveOptions createSaveOptions(int saveFormat)
```


Belirtilen kaydetme formatına uygun bir sınıfın kaydetme seçenekleri nesnesini oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| saveFormat | int | Kaydetme seçenekleri nesnesi oluşturulacak Aspose.Diagram.SaveFileFormat. |

**Returns:**
[SaveOptions](../../com.aspose.diagram/saveoptions) - An object of a class that derives from [SaveOptions](../../com.aspose.diagram/saveoptions).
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
### getAutoFitPageToDrawingContent() {#getAutoFitPageToDrawingContent--}
```
public boolean getAutoFitPageToDrawingContent()
```


Sayfanın çizim içeriğine sığacak şekilde büyütülüp büyütülmeyeceğini tanımlar. Varsayılan değer false'tur.

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefaultFont() {#getDefaultFont--}
```
public String getDefaultFont()
```


Diyagramdaki karakterler Unicode ise ve doğru yazı tipi değeri ayarlanmamış ya da yazı tipi yerel olarak yüklü değilse, pdf, görüntü veya XPS'te blok olarak görünebilir. MingLiu veya MS Gothic gibi bir DefaultFont ayarlayarak bu karakterlerin gösterilmesini sağlayın.

**Returns:**
java.lang.String
### getSaveFormat() {#getSaveFormat--}
```
public int getSaveFormat()
```


Bu kaydetme seçenekleri nesnesi kullanılırsa oluşturulan diyagramın kaydedileceği formatı belirtir. Aspose.Diagram.SaveFileFormat veya Aspose.Diagram.SaveFileFormat olabilir.

**Returns:**
int
### getWarningCallback() {#getWarningCallback--}
```
public IWarningCallback getWarningCallback()
```


uyarı geri çağrısı.

**Returns:**
[IWarningCallback](../../com.aspose.diagram/iwarningcallback)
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




### setAutoFitPageToDrawingContent(boolean value) {#setAutoFitPageToDrawingContent-boolean-}
```
public void setAutoFitPageToDrawingContent(boolean value)
```


Bu özelliğin açıklaması için lütfen [getAutoFitPageToDrawingContent()](../../com.aspose.diagram/diagramsaveoptions\#getAutoFitPageToDrawingContent--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setDefaultFont(String value) {#setDefaultFont-java.lang.String-}
```
public void setDefaultFont(String value)
```


Bu özelliğin açıklaması için lütfen [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setSaveFormat(int value) {#setSaveFormat-int-}
```
public void setSaveFormat(int value)
```


Bu özelliğin açıklaması için lütfen [getSaveFormat()](../../com.aspose.diagram/diagramsaveoptions\#getSaveFormat--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setWarningCallback(IWarningCallback value) {#setWarningCallback-com.aspose.diagram.IWarningCallback-}
```
public void setWarningCallback(IWarningCallback value)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IWarningCallback](../../com.aspose.diagram/iwarningcallback) |  |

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

