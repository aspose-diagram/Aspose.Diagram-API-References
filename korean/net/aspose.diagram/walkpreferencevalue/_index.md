---
title: "열거형 WalkPreferenceValue"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.WalkPreferenceValue 열거형. 도형이 모호한 위치로 이동할 때 동적 접착을 사용하여 접착된 도형의 수평 또는 수직 연결 지점으로 1D 도형의 끝점이 이동하는지를 지정합니다."
type: docs
url: /ko/net/aspose.diagram/walkpreferencevalue/
---
## WalkPreferenceValue enumeration

동적 접착을 사용하여 도형이 모호한 위치로 이동할 때 1차원 도형의 끝점이 붙어 있는 도형의 수평 또는 수직 연결점으로 이동하는지를 지정합니다.

```csharp
public enum WalkPreferenceValue
```

### 값들

| 이름 | 값 | 설명 |
| --- | --- | --- |
| SideToSideConnections | `0` | 기본값. 1-D 도형의 양쪽 끝점이 수평 연결 지점(측면-측면 연결)으로 이동합니다. |
| TopToSideOrBottomToSideConnections | `1` | 1-D 도형의 시작점은 수직 연결 지점으로 이동하고, 끝점은 수평 연결 지점으로 이동합니다(위-측면 또는 아래-측면 연결). |
| SideToTopOrSideToBottomConnections | `2` | 1-D 도형의 시작점은 수평 연결 지점으로 이동하고, 끝점은 수직 연결 지점으로 이동합니다(측면-위 또는 측면-아래 연결). |
| TopToBottomConnections | `3` | 1-D 도형의 양쪽 끝점이 수직 연결 지점(위-아래 연결)으로 이동합니다. |
| Undefined | `-2147483648` | 정의되지 않음. |

### 또 보기

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


