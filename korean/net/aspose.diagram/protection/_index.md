---
title: "클래스 Protection"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Protection 클래스. 잠금은 도형에 대한 의도치 않은 변경을 방지하는 데 도움이 되지만, 다른 상황에서 Microsoft Visio가 값을 재설정하는 것을 방지하지는 않습니다. 또한 ShapeSheet 창에서 이루어지는 변경으로부터 보호하지도 않습니다."
type: docs
url: /ko/net/aspose.diagram/protection/
---
## Protection class

잠금은 도형에 대한 의도치 않은 변경을 방지하는 데 도움이 되지만 다른 상황에서 Microsoft Visio가 값을 재설정하는 것을 방지하지는 않습니다. 또한 ShapeSheet 창에서 이루어진 변경으로부터 보호하지도 않습니다.

```csharp
public class Protection
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [Del](../../aspose.diagram/protection/del/) { get; set; } | 요소가 로컬에서 삭제되었는지 여부를 나타내는 플래그입니다. 값이 1이면 요소가 로컬에서 삭제된 것을 의미합니다. |
| [LockAspect](../../aspose.diagram/protection/lockaspect/) { get; } | 도형의 종횡비가 잠겨 있는지 지정합니다. 잠겨 있으면 도형은 비례적으로만 크기를 조정할 수 있으며, 단일 차원으로 크기를 조정할 수 없습니다. |
| [LockBegin](../../aspose.diagram/protection/lockbegin/) { get; } | 1차원 도형의 시작점이 특정 위치에 잠겨 있는지 지정합니다. |
| [LockCalcWH](../../aspose.diagram/protection/lockcalcwh/) { get; } | 도형의 선택 사각형이 잠겨 있어 정점이 편집되거나 Geom 요소에서 요소 유형이 변경될 때 재계산되지 않도록 지정합니다. |
| [LockCrop](../../aspose.diagram/protection/lockcrop/) { get; } | Microsoft Visio의 자르기 도구로 외부 객체가 잘려지는 것을 방지하도록 잠겨 있는지 지정합니다. |
| [LockCustProp](../../aspose.diagram/protection/lockcustprop/) { get; } | 사용자가 정의 사용자 속성 대화 상자를 사용하여 사용자 인터페이스(UI)에서 사용자 정의 속성을 추가, 삭제 또는 수정할 수 있는지 결정합니다. |
| [LockDelete](../../aspose.diagram/protection/lockdelete/) { get; } | 도형이 삭제되는 것을 방지하도록 잠겨 있는지 지정합니다. |
| [LockEnd](../../aspose.diagram/protection/lockend/) { get; } | 1차원 도형의 끝점이 특정 위치에 고정되어 있는지 여부를 지정합니다. |
| [LockFormat](../../aspose.diagram/protection/lockformat/) { get; } | 도형의 서식이 잠겨 있어 변경할 수 없는지 여부를 지정합니다. 구체적으로, 이 요소는 텍스트, 선 및 채우기 서식 변경이나 도형이 상속받는 Style 요소의 변경을 방지합니다. |
| [LockFromGroupFormat](../../aspose.diagram/protection/lockfromgroupformat/) { get; } | Visio 사용자 인터페이스에서 상위 그룹 도형에 적용되는 서식 변경이 하위 도형에 전달되는 것을 차단하도록 허용합니다. |
| [LockGroup](../../aspose.diagram/protection/lockgroup/) { get; } | 그룹이 잠겨 있어 그룹 해제가 불가능한지 여부를 지정합니다. |
| [LockHeight](../../aspose.diagram/protection/lockheight/) { get; } | 도형의 높이가 잠겨 있는지 여부를 지정합니다. 잠겨 있으면 도형 크기를 조정해도 높이가 변하지 않습니다. |
| [LockMoveX](../../aspose.diagram/protection/lockmovex/) { get; } | 도형의 가로 위치가 잠겨 있어 수평으로 이동할 수 없는지 여부를 지정합니다. |
| [LockMoveY](../../aspose.diagram/protection/lockmovey/) { get; } | 도형의 세로 위치가 잠겨 있어 수직으로 이동할 수 없는지 여부를 지정합니다. |
| [LockRotate](../../aspose.diagram/protection/lockrotate/) { get; } | Microsoft Visio의 회전 도구 또는 왼쪽 회전/오른쪽 회전 명령으로 도형이 회전되는 것을 방지하도록 잠겨 있는지 여부를 지정합니다. |
| [LockSelect](../../aspose.diagram/protection/lockselect/) { get; } | 도형의 선택 사각형이 잠겨 있어 정점이 편집되거나 Geom 요소에서 요소 유형이 변경될 때 재계산되지 않도록 지정합니다. |
| [LockTextEdit](../../aspose.diagram/protection/locktextedit/) { get; } | 도형의 텍스트가 잠겨 있어 편집할 수 없는지 여부를 지정합니다. 그러나 텍스트는 스타일을 적용하거나 텍스트 대화 상자에서 글꼴 탭의 스타일 옵션을 사용하여 서식은 적용될 수 있습니다. |
| [LockThemeColors](../../aspose.diagram/protection/lockthemecolors/) { get; } | 사용자가 도형에 테마 색상을 적용하는 것을 방지합니다. |
| [LockThemeEffects](../../aspose.diagram/protection/lockthemeeffects/) { get; } | 사용자가 도형에 테마 효과를 적용하는 것을 방지합니다. |
| [LockVtxEdit](../../aspose.diagram/protection/lockvtxedit/) { get; } | 도형의 정점이 잠겨 있어 툴바의 어떤 도구로도 편집할 수 없는지 여부를 지정합니다. |
| [LockWidth](../../aspose.diagram/protection/lockwidth/) { get; } | 도형의 너비가 잠겨 있어 도형 크기를 조정해도 변하지 않는지 여부를 지정합니다. |

### 또 보기

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


