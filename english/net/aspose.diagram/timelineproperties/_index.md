---
title: Class TimeLineProperties
second_title: Aspose.Diagram for .NET API Reference
description: Aspose.Diagram.TimeLineProperties class. Celllevel access to the settings of a Microsoft Visio timeline shape
type: docs
url: /net/aspose.diagram/timelineproperties/
---
## TimeLineProperties class

Cell-level access to the settings of a Microsoft Visio timeline shape.

```csharp
public class TimeLineProperties
```

## Constructors

| Name | Description |
| --- | --- |
| [TimeLineProperties](timelineproperties/)(Shape) | Constructor. |

## Properties

| Name | Description |
| --- | --- |
| [ArrowHead](../../aspose.diagram/timelineproperties/arrowhead/) { get; set; } | Arrowhead style of the timeline shape. |
| [BeginWeek](../../aspose.diagram/timelineproperties/beginweek/) { get; set; } | First day of the week (0 = Sunday ... 6 = Saturday). |
| [DateFormatForBE](../../aspose.diagram/timelineproperties/dateformatforbe/) { get; set; } | Date format for the begin and end dates (0 - 30, see TimelineFormats). |
| [DateFormatForIntm](../../aspose.diagram/timelineproperties/dateformatforintm/) { get; set; } | Date format for the interim ticks (0 - 30, see TimelineFormats). |
| [DateFormatStringForBE](../../aspose.diagram/timelineproperties/dateformatstringforbe/) { get; set; } | Date format string for the begin and end dates, e.g. "yyyy-MM-dd". The mask cell is written as "{{yyyy-MM-dd}}". |
| [DateFormatStringForIntm](../../aspose.diagram/timelineproperties/dateformatstringforintm/) { get; set; } | Date format string for the interim ticks, e.g. "yyyy-MM-dd". The mask cell is written as "{{yyyy-MM-dd}}". |
| [FiscalStart](../../aspose.diagram/timelineproperties/fiscalstart/) { get; set; } | First day of the fiscal year. |
| [IsAutoUpdate](../../aspose.diagram/timelineproperties/isautoupdate/) { get; set; } | Whether to update data for markers (milestones, intervals) as they are moved on the timeline. |
| [IsDisplayBE](../../aspose.diagram/timelineproperties/isdisplaybe/) { get; set; } | Whether to display the begin and end dates on the timeline. |
| [IsDisplayIntm](../../aspose.diagram/timelineproperties/isdisplayintm/) { get; set; } | Whether to display interim date/time ticks on the timeline. |
| [IsDisplayIntmDates](../../aspose.diagram/timelineproperties/isdisplayintmdates/) { get; set; } | Whether to display interim dates on the interim ticks. |
| [Shape](../../aspose.diagram/timelineproperties/shape/) { get; } | Parent shape. |
| [TimeLineType](../../aspose.diagram/timelineproperties/timelinetype/) { get; set; } | Type of the timeline shape. |
| [TimePeriodFinish](../../aspose.diagram/timelineproperties/timeperiodfinish/) { get; set; } | Time period for finish of the timeline shape. |
| [TimePeriodStart](../../aspose.diagram/timelineproperties/timeperiodstart/) { get; set; } | Time period for start of the timeline shape. |
| [TimeScale](../../aspose.diagram/timelineproperties/timescale/) { get; set; } | Scale of the timeline shape: 3 = days, 4 = weeks, 5 = months, 6 = quarters, 7 = years (0 - 2 are the unused sub-day scales). |

## Methods

| Name | Description |
| --- | --- |
| static [GetDoubleStringFromDateTime](../../aspose.diagram/timelineproperties/getdoublestringfromdatetime/)(DateTime) | Convert the date time to the invariant-culture serial string written to the Visio date cells. |

## Remarks

Visio stores every timeline setting in User-defined Cells and Shape Data (Prop) rows; there is no dedicated timeline API:

* Period: User.visBeginDate / visEndDate (Excel serials, 1899-12-30 system), mirrored in Prop.visBeginDate / visEndDate so the Shape Data panel shows the same values.
* Scale: User.visTimeScale (0 - 7). Shapes from older Visio versions read the legacy visMinorTimeScale cell instead; it is kept in sync when it exists.
* Date formats: User.visBEMask / visIntmMask ("{{pattern}}") paired with the legacy picture ids visBEPict / visIntmPict.
* Behavior: visFiscalStart, visArrowhead, visBeginWeek, visTLType, visDisplayBE, visDisplayIntm, visDisplayIntmDates, visAutoUpdate.

### See Also

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


