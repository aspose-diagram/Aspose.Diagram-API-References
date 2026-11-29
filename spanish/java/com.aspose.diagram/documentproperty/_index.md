---
title: "DocumentProperty"
second_title: "Aspose.Diagram para Java API Reference"
description: "Representa una propiedad de documento personalizada o incorporada."
type: docs
weight: 134
url: /es/java/com.aspose.diagram/documentproperty/
---

**Inheritance:**
java.lang.Object
```
public class DocumentProperty
```

Representa una propiedad de documento personalizada o incorporada.
## Métodos

| Método | Descripción |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getName()](#getName--) | Devuelve el nombre de la propiedad. |
| [getSource()](#getSource--) | La fuente de contenido vinculada. |
| [getValue()](#getValue--) | el valor de la propiedad. |
| [hashCode()](#hashCode--) |  |
| [isGeneratedName()](#isGeneratedName--) | Devuelve true si esta propiedad no tiene un nombre en el almacenamiento OLE2 y se generó un nombre único solo para la API pública. |
| [isLinkedToContent()](#isLinkedToContent--) | Indica si esta propiedad está vinculada al contenido |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setValue(Object value)](#setValue-java.lang.Object-) | Para la descripción de esta propiedad, consulte [getValue()](../../com.aspose.diagram/documentproperty\#getValue--) |
| [toBool()](#toBool--) | Devuelve el valor de la propiedad como bool. |
| [toDateTime()](#toDateTime--) | Devuelve el valor de la propiedad como DateTime en la zona horaria local. |
| [toDouble()](#toDouble--) | Devuelve el valor de la propiedad como double. |
| [toInt()](#toInt--) | Devuelve el valor de la propiedad como integer. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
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


Devuelve el nombre de la propiedad.

**Returns:**
java.lang.String
### getSource() {#getSource--}
```
public String getSource()
```


La fuente de contenido vinculada.

**Returns:**
java.lang.String
### getValue() {#getValue--}
```
public Object getValue()
```


el valor de la propiedad.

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


Devuelve true si esta propiedad no tiene un nombre en el almacenamiento OLE2 y se generó un nombre único solo para la API pública.

**Returns:**
boolean
### isLinkedToContent() {#isLinkedToContent--}
```
public boolean isLinkedToContent()
```


Indica si esta propiedad está vinculada al contenido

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


Para la descripción de esta propiedad, consulte [getValue()](../../com.aspose.diagram/documentproperty\#getValue--)

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Object |  |

### toBool() {#toBool--}
```
public boolean toBool()
```


Devuelve el valor de la propiedad como bool.

Lanza una excepción si el tipo de propiedad no es PropertyType.Boolean.

**Returns:**
boolean
### toDateTime() {#toDateTime--}
```
public DateTime toDateTime()
```


Devuelve el valor de la propiedad como DateTime en la zona horaria local.

Lanza una excepción si el tipo de propiedad no es PropertyType.Date.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### toDouble() {#toDouble--}
```
public double toDouble()
```


Devuelve el valor de la propiedad como double. Lanza una excepción si el tipo de propiedad no es PropertyType.Float.

**Returns:**
double
### toInt() {#toInt--}
```
public int toInt()
```


Devuelve el valor de la propiedad como integer. Lanza una excepción si el tipo de propiedad no es PropertyType.Number.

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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

