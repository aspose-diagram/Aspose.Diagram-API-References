---
title: "SnapSettings 열거형"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.SnapSettings 열거형. 창에서 스냅이 활성화될 때 도형이 맞춰지는 객체를 지정합니다. 값은 여러 값의 합일 수 있습니다."
type: docs
url: /ko/net/aspose.diagram/snapsettings/
---
## SnapSettings enumeration

창에서 스냅이 활성화될 때 도형이 맞추는 객체를 지정합니다. 값은 여러 값의 합일 수 있습니다.

```csharp
[Flags]
public enum SnapSettings
```

### 값들

| 이름 | 값 | 설명 |
| --- | --- | --- |
| None | `0` | 아무것에도 스냅되지 않음. |
| RulerSubdivisions | `1` | 눈금자 세분화에 스냅합니다. |
| Grid | `2` | 그리드에 맞추기. |
| Guides | `4` | 가이드에 맞추기. |
| Handles | `8` | 선택 핸들에 맞추기. |
| Vertices | `10` | 정점에 맞추기. |
| ConnectionPoints | `20` | 연결 지점에 맞추기. |
| Geometry | `100` | 도형의 보이는 가장자리에 맞추기. |
| AlignmentBox | `200` | 정렬 상자에 맞추기. |
| Extensions | `400` | 도형 확장 옵션에 맞추기. |
| Disabled | `8000` | 스냅 비활성화. |
| Intersections | `10000` | 교차점에 맞추기. |
| Undefined | `FFFFFFFF80000000` | 정의되지 않음. |

### 또 보기

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


