---
title: Class MilestoneProperties
second_title: Aspose.Diagram for .NET API Reference
description: Aspose.Diagram.MilestoneProperties class. Celllevel access to the settings of a Microsoft Visio milestone shape
type: docs
url: /net/aspose.diagram/milestoneproperties/
---
## MilestoneProperties class

Cell-level access to the settings of a Microsoft Visio milestone shape.

```csharp
public class MilestoneProperties
```

## Constructors

| Name | Description |
| --- | --- |
| [MilestoneProperties](milestoneproperties/)(Shape) | Constructor. |

## Properties

| Name | Description |
| --- | --- |
| [DateFormat](../../aspose.diagram/milestoneproperties/dateformat/) { get; set; } | Date format of the milestone (0 - 30, see TimelineFormats). Returns -1 when the mask cell is absent or holds a custom string. |
| [DateFormatString](../../aspose.diagram/milestoneproperties/dateformatstring/) { get; set; } | Date format string of the milestone, e.g. "yyyy-MM-dd". The mask cell is written as "{{yyyy-MM-dd}}"; the legacy picture-id cell is left unchanged. |
| [IsAutoUpdate](../../aspose.diagram/milestoneproperties/isautoupdate/) { get; set; } | Whether to update data for markers (milestones, intervals) as they are moved on the timeline. |
| [MilestoneDate](../../aspose.diagram/milestoneproperties/milestonedate/) { get; set; } | Milestone date. |
| [Shape](../../aspose.diagram/milestoneproperties/shape/) { get; } | Parent shape. |
| [Type](../../aspose.diagram/milestoneproperties/type/) { get; set; } | Type of the milestone: 0 = Circle, 1 = Cylindrical Line, 2 = Square, 3 = Diamond, 4 = Line, 5 = 2 Triangle, 6 = Triangle, 7 = X, 8 = Pin. Returns -1 when the Type row is absent or holds another value. |

## Remarks

Visio stores every milestone setting in User-defined Cells and Shape Data (Prop) rows; there is no dedicated milestone API:

* Date: User.visMilestoneDate (Excel serial), mirrored in Prop.visMilestoneDate which carries F = SETATREF(User.visMilestoneDate) — the wiring Microsoft Visio uses so edits in the Shape Data panel write back into the User cell.
* Date format: User.visMask ("{{pattern}}") paired with the legacy picture id User.visMilestonePict.
* Type: Prop.Type, a fixed list labeled "Milestone Type" with the entries "Circle;Cylindrical Line;Square;Diamond;Line;2 Triangle;Triangle;X;Pin" (the same list the Visio milestone masters carry). The User.LookupType formulas of the sub-shapes reference this row and are left for Visio to recalculate.
* Behavior: User.visAutoUpdate.

Unlike the previous MilestoneHelper: the Prop row is kept in sync with the User cell (the old code left it stale whenever the User cell already existed), Type creates the Prop.Type row with its label and dropdown list instead of silently doing nothing, DateFormat creates the mask cells, IsAutoUpdate writes the given value instead of a hard-coded "1", and every getter reads the cell instead of a cached field.

### See Also

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


