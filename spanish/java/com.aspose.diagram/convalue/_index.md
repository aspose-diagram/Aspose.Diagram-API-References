---
title: "ConValue"
second_title: "Aspose.Diagram para Java API Reference"
description: "Especifica el tipo de comportamiento que la coordenada x o y del control de manipulación exhibe después de moverlo."
type: docs
weight: 76
url: /es/java/com.aspose.diagram/convalue/
---

**Inheritance:**
java.lang.Object
```
public final class ConValue
```

Especifica el tipo de comportamiento que la coordenada x o y del control de manipulación exhibe después de moverlo.
## Campos

| Campo | Descripción |
| --- | --- |
| [OFFSET_FROM_CENTER](#OFFSET-FROM-CENTER) | Desplazamiento desde el centro. |
| [OFFSET_FROM_CENTER_HIDDEN](#OFFSET-FROM-CENTER-HIDDEN) | Desplazamiento desde el centro, oculto. |
| [OFFSET_FROM_LEFT_EDGE](#OFFSET-FROM-LEFT-EDGE) | Desplazamiento desde el borde izquierdo. |
| [OFFSET_FROM_LEFT_EDGE_HIDDEN](#OFFSET-FROM-LEFT-EDGE-HIDDEN) | Desplazamiento desde el borde izquierdo, oculto. |
| [OFFSET_FROM_RIGHT_EDGE](#OFFSET-FROM-RIGHT-EDGE) | Desplazamiento desde el borde derecho. |
| [OFFSET_FROM_RIGHT_EDGE_HIDDEN](#OFFSET-FROM-RIGHT-EDGE-HIDDEN) | Desplazamiento desde el borde derecho, oculto. |
| [PROPORTIONAL](#PROPORTIONAL) | Proporcional. |
| [PROPORTIONAL_HIDDEN](#PROPORTIONAL-HIDDEN) | Proporcional, oculto. Igual que 0, pero el controlador no es visible. |
| [PROPORTIONAL_LOCKED](#PROPORTIONAL-LOCKED) | Proporcional bloqueado. |
| [PROPORTIONAL_LOCKED_HIDDEN](#PROPORTIONAL-LOCKED-HIDDEN) | Proporcional bloqueado, oculto. |
| [UNDEFINED](#UNDEFINED) | Indefinido. |
## Métodos

| Método | Descripción |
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


Desplazamiento desde el centro. El controlador está desplazado una distancia constante desde el centro de la forma.

### OFFSET_FROM_CENTER_HIDDEN {#OFFSET-FROM-CENTER-HIDDEN}
```
public static final int OFFSET_FROM_CENTER_HIDDEN
```


Desplazamiento desde el centro, oculto. Igual que 3, pero el controlador no es visible.

### OFFSET_FROM_LEFT_EDGE {#OFFSET-FROM-LEFT-EDGE}
```
public static final int OFFSET_FROM_LEFT_EDGE
```


Desplazamiento desde el borde izquierdo. El controlador está desplazado una distancia constante desde el lado izquierdo de la forma.

### OFFSET_FROM_LEFT_EDGE_HIDDEN {#OFFSET-FROM-LEFT-EDGE-HIDDEN}
```
public static final int OFFSET_FROM_LEFT_EDGE_HIDDEN
```


Desplazamiento desde el borde izquierdo, oculto. Igual que 2, pero el controlador no es visible.

### OFFSET_FROM_RIGHT_EDGE {#OFFSET-FROM-RIGHT-EDGE}
```
public static final int OFFSET_FROM_RIGHT_EDGE
```


Desplazamiento desde el borde derecho. El controlador está desplazado una distancia constante desde el lado derecho de la forma.

### OFFSET_FROM_RIGHT_EDGE_HIDDEN {#OFFSET-FROM-RIGHT-EDGE-HIDDEN}
```
public static final int OFFSET_FROM_RIGHT_EDGE_HIDDEN
```


Desplazamiento desde el borde derecho, oculto. Igual que 4, pero el controlador no es visible.

### PROPORTIONAL {#PROPORTIONAL}
```
public static final int PROPORTIONAL
```


Proporcional. El controlador se puede mover y también se desplaza en proporción con la forma cuando se estira.

### PROPORTIONAL_HIDDEN {#PROPORTIONAL-HIDDEN}
```
public static final int PROPORTIONAL_HIDDEN
```


Proporcional, oculto. Igual que 0, pero el controlador no es visible.

### PROPORTIONAL_LOCKED {#PROPORTIONAL-LOCKED}
```
public static final int PROPORTIONAL_LOCKED
```


Bloqueado proporcionalmente. El controlador de ajuste se mueve en proporción con la forma, pero el propio controlador no puede moverse.

### PROPORTIONAL_LOCKED_HIDDEN {#PROPORTIONAL-LOCKED-HIDDEN}
```
public static final int PROPORTIONAL_LOCKED_HIDDEN
```


Bloqueado proporcionalmente, oculto. Igual que el anterior, pero el controlador de ajuste no es visible.

### UNDEFINED {#UNDEFINED}
```
public static final int UNDEFINED
```


Indefinido.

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

