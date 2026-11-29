---
title: "LoadOptions"
second_title: "Aspose.Diagram para Java API Reference"
description: "Permite especificar opciones adicionales al cargar un diagrama en un objeto Diagram."
type: docs
weight: 250
url: /es/java/com.aspose.diagram/loadoptions/
---

**Inheritance:**
java.lang.Object
```
public class LoadOptions
```

Permite especificar opciones adicionales al cargar un diagrama en un objeto Diagram.
## Constructores

| Constructor | Descripción |
| --- | --- |
| [LoadOptions()](#LoadOptions--) | Inicializa una nueva instancia de esta clase con valores predeterminados. |
| [LoadOptions(int format)](#LoadOptions-int-) | Inicializa una nueva instancia de esta clase con el formato especificado. |
## Métodos

| Método | Descripción |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontConfigs()](#getFontConfigs--) | configuraciones de fuentes individuales. |
| [getInterruptMonitor()](#getInterruptMonitor--) | el monitor de interrupciones. |
| [getLoadFilter()](#getLoadFilter--) | El filtro que indica cómo cargar datos. |
| [getLoadFormat()](#getLoadFormat--) | Especifica el formato del diagrama a cargar. |
| [getLocale()](#getLocale--) | el Locale utilizado para el diagrama en el momento en que se cargó el archivo. |
| [getPages()](#getPages--) | Especifica el índice de las páginas a cargar. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFontConfigs(IndividualFontConfigs value)](#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-) | Para la descripción de esta propiedad, consulte [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--) |
| [setInterruptMonitor(AbstractInterruptMonitor value)](#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-) | Para la descripción de esta propiedad, consulte [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--) |
| [setLoadFilter(LoadFilter value)](#setLoadFilter-com.aspose.diagram.LoadFilter-) | Para la descripción de esta propiedad, consulte [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--) |
| [setLoadFormat(int value)](#setLoadFormat-int-) | Para la descripción de esta propiedad, consulte [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--) |
| [setLocale(Locale value)](#setLocale-java.util.Locale-) | Para la descripción de esta propiedad, consulte [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--) |
| [setPages(ArrayList value)](#setPages-java.util.ArrayList-) | Para la descripción de esta propiedad, consulte [getPages()](../../com.aspose.diagram/loadoptions\#getPages--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LoadOptions() {#LoadOptions--}
```
public LoadOptions()
```


Inicializa una nueva instancia de esta clase con valores predeterminados. El formato de archivo predeterminado se establece como Aspose.Diagram.LoadFileFormat.

### LoadOptions(int format) {#LoadOptions-int-}
```
public LoadOptions(int format)
```


Inicializa una nueva instancia de esta clase con el formato especificado.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| formato | int | Aspose.Diagram.LoadFileFormat formato de archivo. |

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
### getFontConfigs() {#getFontConfigs--}
```
public IndividualFontConfigs getFontConfigs()
```


configuraciones de fuentes individuales. Solo funciona para el [Diagram](../../com.aspose.diagram/diagram) que utiliza este [LoadOptions](../../com.aspose.diagram/loadoptions) para cargar.

**Returns:**
[IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs)
### getInterruptMonitor() {#getInterruptMonitor--}
```
public AbstractInterruptMonitor getInterruptMonitor()
```


el monitor de interrupciones.

**Returns:**
[AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor)
### getLoadFilter() {#getLoadFilter--}
```
public LoadFilter getLoadFilter()
```


El filtro que indica cómo cargar datos.

**Returns:**
[LoadFilter](../../com.aspose.diagram/loadfilter)
### getLoadFormat() {#getLoadFormat--}
```
public int getLoadFormat()
```


Especifica el formato del diagrama a cargar. El predeterminado es Aspose.Diagram.LoadFileFormat. Lectura/escritura Aspose.Diagram.LoadFileFormat.

**Returns:**
int
### getLocale() {#getLocale--}
```
public Locale getLocale()
```


el Locale utilizado para el diagrama en el momento en que se cargó el archivo.

**Returns:**
java.util.Locale
### getPages() {#getPages--}
```
public ArrayList getPages()
```


Especifica el índice de las páginas a cargar.

**Returns:**
java.util.ArrayList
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




### setFontConfigs(IndividualFontConfigs value) {#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-}
```
public void setFontConfigs(IndividualFontConfigs value)
```


Para la descripción de esta propiedad, consulte [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--)

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs) |  |

### setInterruptMonitor(AbstractInterruptMonitor value) {#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-}
```
public void setInterruptMonitor(AbstractInterruptMonitor value)
```


Para la descripción de esta propiedad, consulte [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--)

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor) |  |

### setLoadFilter(LoadFilter value) {#setLoadFilter-com.aspose.diagram.LoadFilter-}
```
public void setLoadFilter(LoadFilter value)
```


Para la descripción de esta propiedad, consulte [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--)

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [LoadFilter](../../com.aspose.diagram/loadfilter) |  |

### setLoadFormat(int value) {#setLoadFormat-int-}
```
public void setLoadFormat(int value)
```


Para la descripción de esta propiedad, consulte [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--)

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int |  |

### setLocale(Locale value) {#setLocale-java.util.Locale-}
```
public void setLocale(Locale value)
```


Para la descripción de esta propiedad, consulte [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--)

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.util.Locale |  |

### setPages(ArrayList value) {#setPages-java.util.ArrayList-}
```
public void setPages(ArrayList value)
```


Para la descripción de esta propiedad, consulte [getPages()](../../com.aspose.diagram/loadoptions\#getPages--)

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.util.ArrayList |  |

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

