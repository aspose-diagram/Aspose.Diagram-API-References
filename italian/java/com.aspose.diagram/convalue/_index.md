---
title: "ConValue"
second_title: "Aspose.Diagram per Java Riferimento API"
description: "Specifica il tipo di comportamento che la coordinata x o y della maniglia di controllo presenta dopo che la maniglia è stata spostata."
type: docs
weight: 76
url: /it/java/com.aspose.diagram/convalue/
---

**Inheritance:**
java.lang.Object
```
public final class ConValue
```

Specifica il tipo di comportamento che la coordinata x o y della maniglia di controllo presenta dopo che la maniglia è stata spostata.
## Campi

| Campo | Descrizione |
| --- | --- |
| [OFFSET_FROM_CENTER](#OFFSET-FROM-CENTER) | Offset dal centro. |
| [OFFSET_FROM_CENTER_HIDDEN](#OFFSET-FROM-CENTER-HIDDEN) | Offset dal centro, nascosto. |
| [OFFSET_FROM_LEFT_EDGE](#OFFSET-FROM-LEFT-EDGE) | Offset dal bordo sinistro. |
| [OFFSET_FROM_LEFT_EDGE_HIDDEN](#OFFSET-FROM-LEFT-EDGE-HIDDEN) | Offset dal bordo sinistro, nascosto. |
| [OFFSET_FROM_RIGHT_EDGE](#OFFSET-FROM-RIGHT-EDGE) | Offset dal bordo destro. |
| [OFFSET_FROM_RIGHT_EDGE_HIDDEN](#OFFSET-FROM-RIGHT-EDGE-HIDDEN) | Offset dal bordo destro, nascosto. |
| [PROPORTIONAL](#PROPORTIONAL) | Proporzionale. |
| [PROPORTIONAL_HIDDEN](#PROPORTIONAL-HIDDEN) | Proporzionale, nascosto. Stesso di 0, ma la maniglia di controllo non è visibile. |
| [PROPORTIONAL_LOCKED](#PROPORTIONAL-LOCKED) | Proporzionale bloccato. |
| [PROPORTIONAL_LOCKED_HIDDEN](#PROPORTIONAL-LOCKED-HIDDEN) | Proporzionale bloccato, nascosto. |
| [UNDEFINED](#UNDEFINED) | Non definito. |
## Metodi

| Metodo | Descrizione |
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
### OFFSET_FROM_CENTER {#OFFSET-FROM-CENTER}
```
public static final int OFFSET_FROM_CENTER
```


Offset dal centro. La maniglia di controllo è spostata di una distanza costante dal centro della forma.

### OFFSET_FROM_CENTER_HIDDEN {#OFFSET-FROM-CENTER-HIDDEN}
```
public static final int OFFSET_FROM_CENTER_HIDDEN
```


Offset dal centro, nascosto. Stesso di 3, ma la maniglia di controllo non è visibile.

### OFFSET_FROM_LEFT_EDGE {#OFFSET-FROM-LEFT-EDGE}
```
public static final int OFFSET_FROM_LEFT_EDGE
```


Offset dal bordo sinistro. La maniglia di controllo è spostata di una distanza costante dal lato sinistro della forma.

### OFFSET_FROM_LEFT_EDGE_HIDDEN {#OFFSET-FROM-LEFT-EDGE-HIDDEN}
```
public static final int OFFSET_FROM_LEFT_EDGE_HIDDEN
```


Offset dal bordo sinistro, nascosto. Stesso di 2, ma la maniglia di controllo non è visibile.

### OFFSET_FROM_RIGHT_EDGE {#OFFSET-FROM-RIGHT-EDGE}
```
public static final int OFFSET_FROM_RIGHT_EDGE
```


Offset dal bordo destro. La maniglia di controllo è spostata di una distanza costante dal lato destro della forma.

### OFFSET_FROM_RIGHT_EDGE_HIDDEN {#OFFSET-FROM-RIGHT-EDGE-HIDDEN}
```
public static final int OFFSET_FROM_RIGHT_EDGE_HIDDEN
```


Offset dal bordo destro, nascosto. Stesso di 4, ma la maniglia di controllo non è visibile.

### PROPORTIONAL {#PROPORTIONAL}
```
public static final int PROPORTIONAL
```


Proporzionale. La maniglia di controllo può essere spostata e si muove anche in proporzione con la forma quando questa viene allungata.

### PROPORTIONAL_HIDDEN {#PROPORTIONAL-HIDDEN}
```
public static final int PROPORTIONAL_HIDDEN
```


Proporzionale, nascosto. Stesso di 0, ma la maniglia di controllo non è visibile.

### PROPORTIONAL_LOCKED {#PROPORTIONAL-LOCKED}
```
public static final int PROPORTIONAL_LOCKED
```


Bloccato proporzionalmente. L'impugnatura di controllo si muove in proporzione alla forma, ma l'impugnatura di controllo stessa non può essere spostata.

### PROPORTIONAL_LOCKED_HIDDEN {#PROPORTIONAL-LOCKED-HIDDEN}
```
public static final int PROPORTIONAL_LOCKED_HIDDEN
```


Bloccato proporzionalmente, nascosto. Come il punto 1, ma l'impugnatura di controllo non è visibile.

### UNDEFINED {#UNDEFINED}
```
public static final int UNDEFINED
```


Non definito.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

