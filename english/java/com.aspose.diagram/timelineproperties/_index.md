---
title: TimeLineProperties
second_title: Aspose.Diagram for Java API Reference
description: Cell-level access to the settings of a Microsoft Visio timeline shape.
type: docs
weight: 435
url: /java/com.aspose.diagram/timelineproperties/
---

**Inheritance:**
java.lang.Object
```
public class TimeLineProperties
```

Cell-level access to the settings of a Microsoft Visio timeline shape. Visio stores every timeline setting in User-defined Cells and Shape Data (Prop) rows; there is no dedicated timeline API:

    | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | /// Period: User.visBeginDate / visEndDate (Excel serials, 1899-12-30 system), mirrored in /// Prop.visBeginDate / visEndDate so the Shape Data panel shows the same values. /// |
    | /// Scale: User.visTimeScale (0 - 7). Shapes from older Visio versions read the legacy /// visMinorTimeScale cell instead; it is kept in sync when it exists. ///                |
    | /// Date formats: User.visBEMask / visIntmMask ("\{\{pattern\}\}") paired with the legacy /// picture ids visBEPict / visIntmPict. ///                                           |
    | /// Behavior: visFiscalStart, visArrowhead, visBeginWeek, visTLType, visDisplayBE, /// visDisplayIntm, visDisplayIntmDates, visAutoUpdate. ///                                   |

    |
## Constructors

| Constructor | Description |
| --- | --- |
| [TimeLineProperties(Shape shape)](#TimeLineProperties-com.aspose.diagram.Shape-) | Constructor. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getArrowHead()](#getArrowHead--) | Arrowhead style of the timeline shape. |
| [getBeginWeek()](#getBeginWeek--) | First day of the week (0 = Sunday ... 6 = Saturday). |
| [getClass()](#getClass--) |  |
| [getDateFormatForBE()](#getDateFormatForBE--) | Date format for the begin and end dates (0 - 30, see TimelineFormats). |
| [getDateFormatForIntm()](#getDateFormatForIntm--) | Date format for the interim ticks (0 - 30, see TimelineFormats). |
| [getDateFormatStringForBE()](#getDateFormatStringForBE--) | Date format string for the begin and end dates, e.g. |
| [getDateFormatStringForIntm()](#getDateFormatStringForIntm--) | Date format string for the interim ticks, e.g. |
| [getDoubleStringFromDateTime(DateTime dateTime)](#getDoubleStringFromDateTime-com.aspose.diagram.DateTime-) | Convert the date time to the invariant-culture serial string written to the Visio date cells. |
| [getFiscalStart()](#getFiscalStart--) | First day of the fiscal year. |
| [getShape()](#getShape--) | Parent shape. |
| [getTimeLineType()](#getTimeLineType--) | Type of the timeline shape. |
| [getTimePeriodFinish()](#getTimePeriodFinish--) | Time period for finish of the timeline shape. |
| [getTimePeriodStart()](#getTimePeriodStart--) | Time period for start of the timeline shape. |
| [getTimeScale()](#getTimeScale--) | Scale of the timeline shape: 3 = days, 4 = weeks, 5 = months, 6 = quarters, 7 = years (0 - 2 are the unused sub-day scales). |
| [hashCode()](#hashCode--) |  |
| [isAutoUpdate()](#isAutoUpdate--) | Whether to update data for markers (milestones, intervals) as they are moved on the timeline. |
| [isDisplayBE()](#isDisplayBE--) | Whether to display the begin and end dates on the timeline. |
| [isDisplayIntm()](#isDisplayIntm--) | Whether to display interim date/time ticks on the timeline. |
| [isDisplayIntmDates()](#isDisplayIntmDates--) | Whether to display interim dates on the interim ticks. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setArrowHead(int value)](#setArrowHead-int-) | For the description of this property, please see [getArrowHead()](../../com.aspose.diagram/timelineproperties\#getArrowHead--) |
| [setAutoUpdate(boolean value)](#setAutoUpdate-boolean-) | For the description of this property, please see [isAutoUpdate()](../../com.aspose.diagram/timelineproperties\#isAutoUpdate--) |
| [setBeginWeek(int value)](#setBeginWeek-int-) | For the description of this property, please see [getBeginWeek()](../../com.aspose.diagram/timelineproperties\#getBeginWeek--) |
| [setDateFormatForBE(int value)](#setDateFormatForBE-int-) | For the description of this property, please see [getDateFormatForBE()](../../com.aspose.diagram/timelineproperties\#getDateFormatForBE--) |
| [setDateFormatForIntm(int value)](#setDateFormatForIntm-int-) | For the description of this property, please see [getDateFormatForIntm()](../../com.aspose.diagram/timelineproperties\#getDateFormatForIntm--) |
| [setDateFormatStringForBE(String value)](#setDateFormatStringForBE-java.lang.String-) | For the description of this property, please see [getDateFormatStringForBE()](../../com.aspose.diagram/timelineproperties\#getDateFormatStringForBE--) |
| [setDateFormatStringForIntm(String value)](#setDateFormatStringForIntm-java.lang.String-) | For the description of this property, please see [getDateFormatStringForIntm()](../../com.aspose.diagram/timelineproperties\#getDateFormatStringForIntm--) |
| [setDisplayBE(boolean value)](#setDisplayBE-boolean-) | For the description of this property, please see [isDisplayBE()](../../com.aspose.diagram/timelineproperties\#isDisplayBE--) |
| [setDisplayIntm(boolean value)](#setDisplayIntm-boolean-) | For the description of this property, please see [isDisplayIntm()](../../com.aspose.diagram/timelineproperties\#isDisplayIntm--) |
| [setDisplayIntmDates(boolean value)](#setDisplayIntmDates-boolean-) | For the description of this property, please see [isDisplayIntmDates()](../../com.aspose.diagram/timelineproperties\#isDisplayIntmDates--) |
| [setFiscalStart(DateTime value)](#setFiscalStart-com.aspose.diagram.DateTime-) | For the description of this property, please see [getFiscalStart()](../../com.aspose.diagram/timelineproperties\#getFiscalStart--) |
| [setTimeLineType(int value)](#setTimeLineType-int-) | For the description of this property, please see [getTimeLineType()](../../com.aspose.diagram/timelineproperties\#getTimeLineType--) |
| [setTimePeriodFinish(DateTime value)](#setTimePeriodFinish-com.aspose.diagram.DateTime-) | For the description of this property, please see [getTimePeriodFinish()](../../com.aspose.diagram/timelineproperties\#getTimePeriodFinish--) |
| [setTimePeriodStart(DateTime value)](#setTimePeriodStart-com.aspose.diagram.DateTime-) | For the description of this property, please see [getTimePeriodStart()](../../com.aspose.diagram/timelineproperties\#getTimePeriodStart--) |
| [setTimeScale(int value)](#setTimeScale-int-) | For the description of this property, please see [getTimeScale()](../../com.aspose.diagram/timelineproperties\#getTimeScale--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TimeLineProperties(Shape shape) {#TimeLineProperties-com.aspose.diagram.Shape-}
```
public TimeLineProperties(Shape shape)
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
### getArrowHead() {#getArrowHead--}
```
public int getArrowHead()
```


Arrowhead style of the timeline shape.

**Returns:**
int
### getBeginWeek() {#getBeginWeek--}
```
public int getBeginWeek()
```


First day of the week (0 = Sunday ... 6 = Saturday).

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDateFormatForBE() {#getDateFormatForBE--}
```
public int getDateFormatForBE()
```


Date format for the begin and end dates (0 - 30, see TimelineFormats).

**Returns:**
int
### getDateFormatForIntm() {#getDateFormatForIntm--}
```
public int getDateFormatForIntm()
```


Date format for the interim ticks (0 - 30, see TimelineFormats).

**Returns:**
int
### getDateFormatStringForBE() {#getDateFormatStringForBE--}
```
public String getDateFormatStringForBE()
```


Date format string for the begin and end dates, e.g. "yyyy-MM-dd". The mask cell is written as "\{\{yyyy-MM-dd\}\}".

**Returns:**
java.lang.String
### getDateFormatStringForIntm() {#getDateFormatStringForIntm--}
```
public String getDateFormatStringForIntm()
```


Date format string for the interim ticks, e.g. "yyyy-MM-dd". The mask cell is written as "\{\{yyyy-MM-dd\}\}".

**Returns:**
java.lang.String
### getDoubleStringFromDateTime(DateTime dateTime) {#getDoubleStringFromDateTime-com.aspose.diagram.DateTime-}
```
public static String getDoubleStringFromDateTime(DateTime dateTime)
```


Convert the date time to the invariant-culture serial string written to the Visio date cells.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| dateTime | [DateTime](../../com.aspose.diagram/datetime) |  |

**Returns:**
java.lang.String
### getFiscalStart() {#getFiscalStart--}
```
public DateTime getFiscalStart()
```


First day of the fiscal year.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### getShape() {#getShape--}
```
public Shape getShape()
```


Parent shape.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getTimeLineType() {#getTimeLineType--}
```
public int getTimeLineType()
```


Type of the timeline shape.

**Returns:**
int
### getTimePeriodFinish() {#getTimePeriodFinish--}
```
public DateTime getTimePeriodFinish()
```


Time period for finish of the timeline shape.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### getTimePeriodStart() {#getTimePeriodStart--}
```
public DateTime getTimePeriodStart()
```


Time period for start of the timeline shape.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### getTimeScale() {#getTimeScale--}
```
public int getTimeScale()
```


Scale of the timeline shape: 3 = days, 4 = weeks, 5 = months, 6 = quarters, 7 = years (0 - 2 are the unused sub-day scales).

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
### isDisplayBE() {#isDisplayBE--}
```
public boolean isDisplayBE()
```


Whether to display the begin and end dates on the timeline.

**Returns:**
boolean
### isDisplayIntm() {#isDisplayIntm--}
```
public boolean isDisplayIntm()
```


Whether to display interim date/time ticks on the timeline.

**Returns:**
boolean
### isDisplayIntmDates() {#isDisplayIntmDates--}
```
public boolean isDisplayIntmDates()
```


Whether to display interim dates on the interim ticks.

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




### setArrowHead(int value) {#setArrowHead-int-}
```
public void setArrowHead(int value)
```


For the description of this property, please see [getArrowHead()](../../com.aspose.diagram/timelineproperties\#getArrowHead--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setAutoUpdate(boolean value) {#setAutoUpdate-boolean-}
```
public void setAutoUpdate(boolean value)
```


For the description of this property, please see [isAutoUpdate()](../../com.aspose.diagram/timelineproperties\#isAutoUpdate--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setBeginWeek(int value) {#setBeginWeek-int-}
```
public void setBeginWeek(int value)
```


For the description of this property, please see [getBeginWeek()](../../com.aspose.diagram/timelineproperties\#getBeginWeek--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setDateFormatForBE(int value) {#setDateFormatForBE-int-}
```
public void setDateFormatForBE(int value)
```


For the description of this property, please see [getDateFormatForBE()](../../com.aspose.diagram/timelineproperties\#getDateFormatForBE--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setDateFormatForIntm(int value) {#setDateFormatForIntm-int-}
```
public void setDateFormatForIntm(int value)
```


For the description of this property, please see [getDateFormatForIntm()](../../com.aspose.diagram/timelineproperties\#getDateFormatForIntm--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setDateFormatStringForBE(String value) {#setDateFormatStringForBE-java.lang.String-}
```
public void setDateFormatStringForBE(String value)
```


For the description of this property, please see [getDateFormatStringForBE()](../../com.aspose.diagram/timelineproperties\#getDateFormatStringForBE--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setDateFormatStringForIntm(String value) {#setDateFormatStringForIntm-java.lang.String-}
```
public void setDateFormatStringForIntm(String value)
```


For the description of this property, please see [getDateFormatStringForIntm()](../../com.aspose.diagram/timelineproperties\#getDateFormatStringForIntm--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setDisplayBE(boolean value) {#setDisplayBE-boolean-}
```
public void setDisplayBE(boolean value)
```


For the description of this property, please see [isDisplayBE()](../../com.aspose.diagram/timelineproperties\#isDisplayBE--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setDisplayIntm(boolean value) {#setDisplayIntm-boolean-}
```
public void setDisplayIntm(boolean value)
```


For the description of this property, please see [isDisplayIntm()](../../com.aspose.diagram/timelineproperties\#isDisplayIntm--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setDisplayIntmDates(boolean value) {#setDisplayIntmDates-boolean-}
```
public void setDisplayIntmDates(boolean value)
```


For the description of this property, please see [isDisplayIntmDates()](../../com.aspose.diagram/timelineproperties\#isDisplayIntmDates--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setFiscalStart(DateTime value) {#setFiscalStart-com.aspose.diagram.DateTime-}
```
public void setFiscalStart(DateTime value)
```


For the description of this property, please see [getFiscalStart()](../../com.aspose.diagram/timelineproperties\#getFiscalStart--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) |  |

### setTimeLineType(int value) {#setTimeLineType-int-}
```
public void setTimeLineType(int value)
```


For the description of this property, please see [getTimeLineType()](../../com.aspose.diagram/timelineproperties\#getTimeLineType--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setTimePeriodFinish(DateTime value) {#setTimePeriodFinish-com.aspose.diagram.DateTime-}
```
public void setTimePeriodFinish(DateTime value)
```


For the description of this property, please see [getTimePeriodFinish()](../../com.aspose.diagram/timelineproperties\#getTimePeriodFinish--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) |  |

### setTimePeriodStart(DateTime value) {#setTimePeriodStart-com.aspose.diagram.DateTime-}
```
public void setTimePeriodStart(DateTime value)
```


For the description of this property, please see [getTimePeriodStart()](../../com.aspose.diagram/timelineproperties\#getTimePeriodStart--)

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) |  |

### setTimeScale(int value) {#setTimeScale-int-}
```
public void setTimeScale(int value)
```


For the description of this property, please see [getTimeScale()](../../com.aspose.diagram/timelineproperties\#getTimeScale--)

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

