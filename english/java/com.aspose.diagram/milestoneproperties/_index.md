---
title: MilestoneProperties
second_title: Aspose.Diagram for Java API Reference
description: Cell-level access to the settings of a Microsoft Visio milestone shape.
type: docs
weight: 267
url: /java/com.aspose.diagram/milestoneproperties/
---

**Inheritance:**
java.lang.Object
```
public class MilestoneProperties
```

Cell-level access to the settings of a Microsoft Visio milestone shape. Visio stores every milestone setting in User-defined Cells and Shape Data (Prop) rows; there is no dedicated milestone API:

    | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | /// Date: User.visMilestoneDate (Excel serial), mirrored in Prop.visMilestoneDate which /// carries F = SETATREF(User.visMilestoneDate) \\u9225?the wiring Microsoft Visio uses so /// edits in the Shape Data panel write back into the User cell. ///                                                                         |
    | /// Date format: User.visMask ("\{\{pattern\}\}") paired with the legacy picture id /// User.visMilestonePict. ///                                                                                                                                                                                                              |
    | /// Type: Prop.Type, a fixed list labeled "Milestone Type" with the entries /// "Circle;Cylindrical Line;Square;Diamond;Line;2 Triangle;Triangle;X;Pin" (the same /// list the Visio milestone masters carry). The User.LookupType formulas of the /// sub-shapes reference this row and are left for Visio to recalculate. /// |
    | Behavior: User.visAutoUpdate.                                                                                                                                                                                                                                                                                                   |

    |
## Constructors

| Constructor | Description |
| --- | --- |
| [MilestoneProperties(Shape shape)](#MilestoneProperties-com.aspose.diagram.Shape-) | Constructor. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDateFormat()](#getDateFormat--) | Date format of the milestone (0 - 30, see TimelineFormats). |
| [getDateFormatString()](#getDateFormatString--) | Date format string of the milestone, e.g. |
| [getMilestoneDate()](#getMilestoneDate--) | Milestone date. |
| [getShape()](#getShape--) | Parent shape. |
| [getType()](#getType--) | Type of the milestone: 0 = Circle, 1 = Cylindrical Line, 2 = Square, 3 = Diamond, 4 = Line, 5 = 2 Triangle, 6 = Triangle, 7 = X, 8 = Pin. |
| [hashCode()](#hashCode--) |  |
| [isAutoUpdate()](#isAutoUpdate--) | Whether to update data for markers (milestones, intervals) as they are moved on the timeline. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAutoUpdate(boolean value)](#setAutoUpdate-boolean-) | For the description of this property, please see [isAutoUpdate()](../../com.aspose.diagram/milestoneproperties\#isAutoUpdate--) |
| [setDateFormat(int value)](#setDateFormat-int-) | For the description of this property, please see [getDateFormat()](../../com.aspose.diagram/milestoneproperties\#getDateFormat--) |
| [setDateFormatString(String value)](#setDateFormatString-java.lang.String-) | For the description of this property, please see [getDateFormatString()](../../com.aspose.diagram/milestoneproperties\#getDateFormatString--) |
| [setMilestoneDate(DateTime value)](#setMilestoneDate-com.aspose.diagram.DateTime-) | For the description of this property, please see [getMilestoneDate()](../../com.aspose.diagram/milestoneproperties\#getMilestoneDate--) |
| [setType(int value)](#setType-int-) | For the description of this property, please see [getType()](../../com.aspose.diagram/milestoneproperties\#getType--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MilestoneProperties(Shape shape) {#MilestoneProperties-com.aspose.diagram.Shape-}
```
public MilestoneProperties(Shape shape)
```


Constructor.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Description |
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
### getDateFormat() {#getDateFormat--}
```
public int getDateFormat()
```


Date format of the milestone (0 - 30, see TimelineFormats). Returns -1 when the mask cell is absent or holds a custom string.

**Returns:**
int
### getDateFormatString() {#getDateFormatString--}
```
public String getDateFormatString()
```


Date format string of the milestone, e.g. "yyyy-MM-dd". The mask cell is written as "\{\{yyyy-MM-dd\}\}"; the legacy picture-id cell is left unchanged.

**Returns:**
java.lang.String
### getMilestoneDate() {#getMilestoneDate--}
```
public DateTime getMilestoneDate()
```


Milestone date.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### getShape() {#getShape--}
```
public Shape getShape()
```


Parent shape.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getType() {#getType--}
```
public int getType()
```


Type of the milestone: 0 = Circle, 1 = Cylindrical Line, 2 = Square, 3 = Diamond, 4 = Line, 5 = 2 Triangle, 6 = Triangle, 7 = X, 8 = Pin. Returns -1 when the Type row is absent or holds another value.

**Returns:**
int
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isAutoUpdate() {#isAutoUpdate--}
```
public boolean isAutoUpdate()
```


Whether to update data for markers (milestones, intervals) as they are moved on the timeline.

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




### setAutoUpdate(boolean value) {#setAutoUpdate-boolean-}
```
public void setAutoUpdate(boolean value)
```


For the description of this property, please see [isAutoUpdate()](../../com.aspose.diagram/milestoneproperties\#isAutoUpdate--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setDateFormat(int value) {#setDateFormat-int-}
```
public void setDateFormat(int value)
```


For the description of this property, please see [getDateFormat()](../../com.aspose.diagram/milestoneproperties\#getDateFormat--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setDateFormatString(String value) {#setDateFormatString-java.lang.String-}
```
public void setDateFormatString(String value)
```


For the description of this property, please see [getDateFormatString()](../../com.aspose.diagram/milestoneproperties\#getDateFormatString--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setMilestoneDate(DateTime value) {#setMilestoneDate-com.aspose.diagram.DateTime-}
```
public void setMilestoneDate(DateTime value)
```


For the description of this property, please see [getMilestoneDate()](../../com.aspose.diagram/milestoneproperties\#getMilestoneDate--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) |  |

### setType(int value) {#setType-int-}
```
public void setType(int value)
```


For the description of this property, please see [getType()](../../com.aspose.diagram/milestoneproperties\#getType--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

