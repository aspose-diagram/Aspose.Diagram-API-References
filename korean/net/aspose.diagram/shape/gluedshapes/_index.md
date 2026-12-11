---
title: "Shape.GluedShapes"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Shape 메서드. 도형에 붙어 있는 도형들의 식별자를 포함하는 배열을 반환합니다"
type: docs
url: /ko/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

도형에 붙어 있는 도형들의 식별자를 포함하는 배열을 반환합니다.

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| flag | GluedShapesFlags | 반환할 도형의 연결점의 차원 및 방향성. 가능한 값은 Remarks를 참조하십시오[`GluedShapesFlags`](../../gluedshapesflags/). |
| categoryFilter | 문자열 | 반환된 도형 ID 배열을 지정된 categoryString과 일치하는 도형의 ID로 제한하여 필터링합니다. |
| otherShape | Shape | 옵션: 반환된 도형이 추가로 붙어 있어야 하는 추가 도형으로, [`Shape`](../) 또는 null일 수 있습니다. |

### 반환 값

IDs arrayInt64.

### 또 보기

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


