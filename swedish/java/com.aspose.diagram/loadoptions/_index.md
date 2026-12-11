---
title: "LoadOptions"
second_title: "Aspose.Diagram för Java API-referens"
description: "Tillåter att specificera ytterligare alternativ när ett diagram laddas in i ett Diagram-objekt."
type: docs
weight: 250
url: /sv/java/com.aspose.diagram/loadoptions/
---

**Inheritance:**
java.lang.Object
```
public class LoadOptions
```

Tillåter att specificera ytterligare alternativ när ett diagram laddas in i ett Diagram-objekt.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [LoadOptions()](#LoadOptions--) | Initierar en ny instans av den här klassen med standardvärden. |
| [LoadOptions(int format)](#LoadOptions-int-) | Initierar en ny instans av den här klassen med det angivna formatet. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontConfigs()](#getFontConfigs--) | individuella teckensnittskonfigurationer. |
| [getInterruptMonitor()](#getInterruptMonitor--) | avbrottsövervakaren. |
| [getLoadFilter()](#getLoadFilter--) | Filtret som anger hur data ska laddas. |
| [getLoadFormat()](#getLoadFormat--) | Anger formatet för diagrammet som ska laddas. |
| [getLocale()](#getLocale--) | den Locale som användes för diagrammet när filen laddades. |
| [getPages()](#getPages--) | Anger indexet för de sidor som ska laddas. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFontConfigs(IndividualFontConfigs value)](#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-) | För beskrivningen av den här egenskapen, se [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--) |
| [setInterruptMonitor(AbstractInterruptMonitor value)](#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-) | För beskrivningen av den här egenskapen, se [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--) |
| [setLoadFilter(LoadFilter value)](#setLoadFilter-com.aspose.diagram.LoadFilter-) | För beskrivningen av den här egenskapen, se [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--) |
| [setLoadFormat(int value)](#setLoadFormat-int-) | För beskrivningen av den här egenskapen, se [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--) |
| [setLocale(Locale value)](#setLocale-java.util.Locale-) | För beskrivningen av den här egenskapen, se [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--) |
| [setPages(ArrayList value)](#setPages-java.util.ArrayList-) | För beskrivningen av den här egenskapen, se [getPages()](../../com.aspose.diagram/loadoptions\#getPages--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LoadOptions() {#LoadOptions--}
```
public LoadOptions()
```


Initierar en ny instans av den här klassen med standardvärden. Standardfilformatet är satt till Aspose.Diagram.LoadFileFormat.

### LoadOptions(int format) {#LoadOptions-int-}
```
public LoadOptions(int format)
```


Initierar en ny instans av den här klassen med det angivna formatet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| format | int | Aspose.Diagram.LoadFileFormat laddningsfilformat. |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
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


individuella teckensnittskonfigurationer. Fungerar endast för [Diagram](../../com.aspose.diagram/diagram) som använder dessa [LoadOptions](../../com.aspose.diagram/loadoptions) för att läsa in.

**Returns:**
[IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs)
### getInterruptMonitor() {#getInterruptMonitor--}
```
public AbstractInterruptMonitor getInterruptMonitor()
```


avbrottsövervakaren.

**Returns:**
[AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor)
### getLoadFilter() {#getLoadFilter--}
```
public LoadFilter getLoadFilter()
```


Filtret som anger hur data ska laddas.

**Returns:**
[LoadFilter](../../com.aspose.diagram/loadfilter)
### getLoadFormat() {#getLoadFormat--}
```
public int getLoadFormat()
```


Anger formatet för diagrammet som ska läsas in. Standard är Aspose.Diagram.LoadFileFormat. Läs/skriv Aspose.Diagram.LoadFileFormat.

**Returns:**
int
### getLocale() {#getLocale--}
```
public Locale getLocale()
```


den Locale som användes för diagrammet när filen laddades.

**Returns:**
java.util.Locale
### getPages() {#getPages--}
```
public ArrayList getPages()
```


Anger indexet för de sidor som ska laddas.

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


För beskrivningen av den här egenskapen, se [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs) |  |

### setInterruptMonitor(AbstractInterruptMonitor value) {#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-}
```
public void setInterruptMonitor(AbstractInterruptMonitor value)
```


För beskrivningen av den här egenskapen, se [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor) |  |

### setLoadFilter(LoadFilter value) {#setLoadFilter-com.aspose.diagram.LoadFilter-}
```
public void setLoadFilter(LoadFilter value)
```


För beskrivningen av den här egenskapen, se [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [LoadFilter](../../com.aspose.diagram/loadfilter) |  |

### setLoadFormat(int value) {#setLoadFormat-int-}
```
public void setLoadFormat(int value)
```


För beskrivningen av den här egenskapen, se [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### setLocale(Locale value) {#setLocale-java.util.Locale-}
```
public void setLocale(Locale value)
```


För beskrivningen av den här egenskapen, se [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.util.Locale |  |

### setPages(ArrayList value) {#setPages-java.util.ArrayList-}
```
public void setPages(ArrayList value)
```


För beskrivningen av den här egenskapen, se [getPages()](../../com.aspose.diagram/loadoptions\#getPages--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.util.ArrayList |  |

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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

