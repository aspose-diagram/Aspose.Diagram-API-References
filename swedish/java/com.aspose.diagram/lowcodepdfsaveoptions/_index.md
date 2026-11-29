---
title: "LowCodePdfSaveOptions"
second_title: "Aspose.Diagram för Java API-referens"
description: "Alternativ för att spara PDF på ett lågt kodsätt."
type: docs
weight: 254
url: /sv/java/com.aspose.diagram/lowcodepdfsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.LowCodeSaveOptions](../../com.aspose.diagram/lowcodesaveoptions)
```
public class LowCodePdfSaveOptions extends LowCodeSaveOptions
```

Alternativ för att spara PDF på ett lågt kodsätt.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [LowCodePdfSaveOptions()](#LowCodePdfSaveOptions--) |  |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getOutputFile()](#getOutputFile--) | filen för att spara den genererade datan. |
| [getOutputStream()](#getOutputStream--) | strömmen för att skriva. |
| [getPdfOptions()](#getPdfOptions--) | Alternativen för att spara Pdf‑filen. |
| [getSaveFormat()](#getSaveFormat--) | Sparaformatet för utdata. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setOutputFile(String value)](#setOutputFile-java.lang.String-) | För beskrivningen av denna egenskap, se [getOutputFile()](../../com.aspose.diagram/lowcodesaveoptions\#getOutputFile--) |
| [setOutputStream(InputStream value)](#setOutputStream-java.io.InputStream-) | För beskrivningen av denna egenskap, se [getOutputStream()](../../com.aspose.diagram/lowcodesaveoptions\#getOutputStream--) |
| [setPdfOptions(PdfSaveOptions value)](#setPdfOptions-com.aspose.diagram.PdfSaveOptions-) | För beskrivningen av denna egenskap, se [getPdfOptions()](../../com.aspose.diagram/lowcodepdfsaveoptions\#getPdfOptions--) |
| [setSaveFormat(int value)](#setSaveFormat-int-) | För beskrivningen av denna egenskap, se [getSaveFormat()](../../com.aspose.diagram/lowcodepdfsaveoptions\#getSaveFormat--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LowCodePdfSaveOptions() {#LowCodePdfSaveOptions--}
```
public LowCodePdfSaveOptions()
```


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
### getOutputFile() {#getOutputFile--}
```
public String getOutputFile()
```


filen för att spara den genererade datan. När du sätter denna egenskap till ett värde annat än null eller en tom sträng, kommer [getOutputStream()](../../com.aspose.diagram/lowcodesaveoptions\#getOutputStream--) att ignoreras.

**Returns:**
java.lang.String
### getOutputStream() {#getOutputStream--}
```
public InputStream getOutputStream()
```


strömmen för skrivning. När du sätter denna egenskap till ett värde annat än null, kommer [getOutputFile()](../../com.aspose.diagram/lowcodesaveoptions\#getOutputFile--) att ignoreras.

**Returns:**
java.io.InputStream
### getPdfOptions() {#getPdfOptions--}
```
public PdfSaveOptions getPdfOptions()
```


Alternativen för att spara Pdf‑filen.

**Returns:**
[PdfSaveOptions](../../com.aspose.diagram/pdfsaveoptions)
### getSaveFormat() {#getSaveFormat--}
```
public int getSaveFormat()
```


Sparaformatet för utdata. För konvertering till pdf kan det endast vara SaveFileFormat.PDF.

**Returns:**
int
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




### setOutputFile(String value) {#setOutputFile-java.lang.String-}
```
public void setOutputFile(String value)
```


För beskrivningen av denna egenskap, se [getOutputFile()](../../com.aspose.diagram/lowcodesaveoptions\#getOutputFile--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### setOutputStream(InputStream value) {#setOutputStream-java.io.InputStream-}
```
public void setOutputStream(InputStream value)
```


För beskrivningen av denna egenskap, se [getOutputStream()](../../com.aspose.diagram/lowcodesaveoptions\#getOutputStream--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.io.InputStream |  |

### setPdfOptions(PdfSaveOptions value) {#setPdfOptions-com.aspose.diagram.PdfSaveOptions-}
```
public void setPdfOptions(PdfSaveOptions value)
```


För beskrivningen av denna egenskap, se [getPdfOptions()](../../com.aspose.diagram/lowcodepdfsaveoptions\#getPdfOptions--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [PdfSaveOptions](../../com.aspose.diagram/pdfsaveoptions) |  |

### setSaveFormat(int value) {#setSaveFormat-int-}
```
public void setSaveFormat(int value)
```


För beskrivningen av denna egenskap, se [getSaveFormat()](../../com.aspose.diagram/lowcodepdfsaveoptions\#getSaveFormat--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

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

