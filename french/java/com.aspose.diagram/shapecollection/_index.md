---
title: "ShapeCollection"
second_title: "Référence API d'Aspose.Diagram pour Java"
description: "Collection de formes."
type: docs
weight: 379
url: /fr/java/com.aspose.diagram/shapecollection/
---

**Inheritance:**
java.lang.Object, com.aspose.diagram.Collection
```
public class ShapeCollection extends Collection<Shape>
```

Collection de formes.
## Méthodes

| Méthode | Description |
| --- | --- |
| [add(T o)](#add-T-) |  |
| [add(Shape item)](#add-com.aspose.diagram.Shape-) | Ajouter la forme dans la collection. |
| [clear()](#clear--) |  |
| [contains(Object o)](#contains-java.lang.Object-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) |  |
| [getInnerList()](#getInnerList--) |  |
| [getShape(String name)](#getShape-java.lang.String-) | Obtient l'élément avec le nom spécifié. |
| [getShape(long ID)](#getShape-long-) | Obtient l'élément avec l'ID spécifié. |
| [getShapeIncludingChild(int id)](#getShapeIncludingChild-int-) | Obtient l'élément incluant sa forme enfant à l'ID spécifié. |
| [getShapeIncludingChild(String name)](#getShapeIncludingChild-java.lang.String-) | Obtient l'élément incluant sa forme enfant au nom spécifié. |
| [group(Shape[] groupItems)](#group-com.aspose.diagram.Shape---) | Regroupez les formes. |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) |  |
| [isExist(int index)](#isExist-int-) |  |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(Shape item)](#remove-com.aspose.diagram.Shape-) | Supprimez la forme de la collection. |
| [removeAt(int index)](#removeAt-int-) |  |
| [removeDependsOn(Shape item)](#removeDependsOn-com.aspose.diagram.Shape-) | Supprimez les formes, y compris les formes DEPENDSON, de la collection. |
| [toString()](#toString--) |  |
| [unGroup(Shape groupShape)](#unGroup-com.aspose.diagram.Shape-) | Dégroupez la forme. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### add(T o) {#add-T-}
```
public int add(T o)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| o | T |  |

**Returns:**
int
### add(Shape item) {#add-com.aspose.diagram.Shape-}
```
public int add(Shape item)
```


Ajouter la forme dans la collection.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| item | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
int - ID
### clear() {#clear--}
```
public void clear()
```




### contains(Object o) {#contains-java.lang.Object-}
```
public boolean contains(Object o)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public T get(int index)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| indice | int |  |

**Returns:**
T
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCount() {#getCount--}
```
public int getCount()
```




**Returns:**
int
### getInnerList() {#getInnerList--}
```
public ArrayList<T> getInnerList()
```




**Returns:**
java.util.ArrayList<T>
### getShape(String name) {#getShape-java.lang.String-}
```
public Shape getShape(String name)
```


Obtient l'élément avec le nom spécifié.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| nom | java.lang.String |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### getShape(long ID) {#getShape-long-}
```
public Shape getShape(long ID)
```


Obtient l'élément avec l'ID spécifié.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| ID | long |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### getShapeIncludingChild(int id) {#getShapeIncludingChild-int-}
```
public Shape getShapeIncludingChild(int id)
```


Obtient l'élément incluant sa forme enfant à l'ID spécifié.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| id | int |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### getShapeIncludingChild(String name) {#getShapeIncludingChild-java.lang.String-}
```
public Shape getShapeIncludingChild(String name)
```


Obtient l'élément incluant sa forme enfant au nom spécifié.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| nom | java.lang.String |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### group(Shape[] groupItems) {#group-com.aspose.diagram.Shape---}
```
public Shape group(Shape[] groupItems)
```


Regroupez les formes. La forme dans les groupItems ne doit pas être groupée. La forme doit être dans cette collection Shapes.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| groupItems | [Shape\[\]](../../com.aspose.diagram/shape) | les éléments du groupe. |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - Return the group shape.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(Object o) {#indexOf-java.lang.Object-}
```
public int indexOf(Object o)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
int
### isExist(int index) {#isExist-int-}
```
public boolean isExist(int index)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| indice | int |  |

**Returns:**
boolean
### iterator() {#iterator--}
```
public Iterator<T> iterator()
```




**Returns:**
java.util.Iterator<T>
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(Shape item) {#remove-com.aspose.diagram.Shape-}
```
public void remove(Shape item)
```


Supprimez la forme de la collection.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| item | [Shape](../../com.aspose.diagram/shape) | Forme |

### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| indice | int |  |

### removeDependsOn(Shape item) {#removeDependsOn-com.aspose.diagram.Shape-}
```
public void removeDependsOn(Shape item)
```


Supprimez les formes, y compris les formes DEPENDSON, de la collection.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| item | [Shape](../../com.aspose.diagram/shape) | Forme |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### unGroup(Shape groupShape) {#unGroup-com.aspose.diagram.Shape-}
```
public void unGroup(Shape groupShape)
```


Dégroupez la forme.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| groupShape | [Shape](../../com.aspose.diagram/shape) | la forme du groupe. |

### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

