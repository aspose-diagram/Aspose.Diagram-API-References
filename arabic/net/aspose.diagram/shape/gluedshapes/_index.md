---
title: "Shape.GluedShapes"
second_title: "Aspose.Diagram لـ .NET مرجع API"
description: "طريقة Shape. تُرجع مصفوفة تحتوي على معرفات الأشكال الملصوقة إلى شكل"
type: docs
url: /ar/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

تُرجع مصفوفة تحتوي على معرفات الأشكال الملصوقة إلى شكل.

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| flag | GluedShapesFlags | الأبعاد والاتجاهية لنقاط الاتصال للأشكال التي سيتم إرجاعها. راجع الملاحظات للقيم الممكنة [`GluedShapesFlags`](../../gluedshapesflags/). |
| categoryFilter | String | يقوم بتصفية مصفوفة معرّفات الأشكال المرتجعة عن طريق حصرها على المعرفات للأشكال التي تطابق السلسلة categoryString المحددة. |
| otherShape | Shape | اختياري: الشكل الإضافي الذي يجب أن تُلصق إليه الأشكال المرتجعة أيضًا، يمكن أن يكون [`Shape`](../) أو null. |

### قيمة الإرجاع

معرفات arrayInt64.

### انظر أيضًا

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


