---
title: "WalkPreferenceValue"
second_title: "Aspose.Diagram for Java API Reference"
description: "Specifies whether an endpoint of a 1-D shape moves to a horizontal or vertical connection point on the shape it is glued to using dynamic glue when the shape is moved to an ambiguous position."
type: docs
weight: 465
url: /ko/java/com.aspose.diagram/walkpreferencevalue/
---

**Inheritance:**
java.lang.Object
```
public final class WalkPreferenceValue
```

동적 접착을 사용하여 모양이 모호한 위치로 이동할 때 1차원 모양의 끝점이 접착된 모양의 수평 또는 수직 연결 지점으로 이동하는지를 지정합니다.
## 필드

| 필드 | 설명 |
| --- | --- |
| [SIDE_TO_SIDE_CONNECTIONS](#SIDE-TO-SIDE-CONNECTIONS) | The default. |
| [SIDE_TO_TOP_OR_SIDE_TO_BOTTOM_CONNECTIONS](#SIDE-TO-TOP-OR-SIDE-TO-BOTTOM-CONNECTIONS) | The begin point of the 1-D shape moves to a horizontal connection point, and the end point moves to a vertical connection point (side-to-top or side-to-bottom connections). |
| [TOP_TO_BOTTOM_CONNECTIONS](#TOP-TO-BOTTOM-CONNECTIONS) | Both endpoints of the 1-D shape move to vertical connection points (top-to-bottom connections). |
| [TOP_TO_SIDE_OR_BOTTOM_TO_SIDE_CONNECTIONS](#TOP-TO-SIDE-OR-BOTTOM-TO-SIDE-CONNECTIONS) | The begin point of the 1-D shape moves to a vertical connection point, and the end point moves to a horizontal connection point (top-to-side or bottom-to-side connections). |
| [UNDEFINED](#UNDEFINED) | 정의되지 않음. |
## 메서드

| 메서드 | 설명 |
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
### SIDE_TO_SIDE_CONNECTIONS {#SIDE-TO-SIDE-CONNECTIONS}
```
public static final int SIDE_TO_SIDE_CONNECTIONS
```


The default. Both endpoints of the 1-D shape move to horizontal connection points (side-to-side connections).

### SIDE_TO_TOP_OR_SIDE_TO_BOTTOM_CONNECTIONS {#SIDE-TO-TOP-OR-SIDE-TO-BOTTOM-CONNECTIONS}
```
public static final int SIDE_TO_TOP_OR_SIDE_TO_BOTTOM_CONNECTIONS
```


The begin point of the 1-D shape moves to a horizontal connection point, and the end point moves to a vertical connection point (side-to-top or side-to-bottom connections).

### TOP_TO_BOTTOM_CONNECTIONS {#TOP-TO-BOTTOM-CONNECTIONS}
```
public static final int TOP_TO_BOTTOM_CONNECTIONS
```


Both endpoints of the 1-D shape move to vertical connection points (top-to-bottom connections).

### TOP_TO_SIDE_OR_BOTTOM_TO_SIDE_CONNECTIONS {#TOP-TO-SIDE-OR-BOTTOM-TO-SIDE-CONNECTIONS}
```
public static final int TOP_TO_SIDE_OR_BOTTOM_TO_SIDE_CONNECTIONS
```


The begin point of the 1-D shape moves to a vertical connection point, and the end point moves to a horizontal connection point (top-to-side or bottom-to-side connections).

### UNDEFINED {#UNDEFINED}
```
public static final int UNDEFINED
```


정의되지 않음.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

