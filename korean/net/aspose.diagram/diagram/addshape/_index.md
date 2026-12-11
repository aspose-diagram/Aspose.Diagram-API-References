---
title: "Diagram.AddShape"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Diagram 메서드. 마스터에서 만든 도형을 특정 페이지에 추가합니다."
type: docs
url: /ko/net/aspose.diagram/diagram/addshape/
---
## AddShape(Shape, string, int) {#addshape}

마스터에 의해 생성된 도형을 특정 페이지에 추가합니다.

```csharp
public long AddShape(Shape newShape, string masterName, int pageNumber)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| newShape | Shape | 새 모양 객체[`Shape`](../../shape/). |
| masterName | 문자열 | 마스터 이름. |
| pageNumber | Int32 | 페이지 인덱스. |

### 반환 값

지정된 페이지의 도형 컬렉션 내에서 도형의 고유 ID입니다.

### 또 보기

* class [Shape](../../shape/)
* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, string, int) {#addshape_2}

정의된 PinX 및 PinY를 사용하여 페이지에 마스터가 만든 도형을 추가합니다.

```csharp
public long AddShape(double pinX, double pinY, string masterName, int pageNumber)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| pinX | Double | 페이지를 기준으로 도형 핀(회전 중심)의 x좌표를 지정합니다. |
| pinY | Double | 페이지를 기준으로 도형 핀(회전 중심)의 y좌표를 지정합니다. |
| masterName | 문자열 | 마스터 이름. |
| pageNumber | Int32 | 페이지 인덱스. |

### 반환 값

지정된 페이지의 도형 컬렉션 내에서 도형의 고유 ID입니다.

### 또 보기

* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, double, double, string, int) {#addshape_1}

정의된 PinX, PinY, Width 및 Height를 사용하여 페이지에 마스터가 만든 도형을 추가합니다.

```csharp
public long AddShape(double pinX, double pinY, double width, double height, string masterName, 
    int pageNumber)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| pinX | Double | 페이지를 기준으로 도형 핀(회전 중심)의 x좌표를 지정합니다. |
| pinY | Double | 페이지를 기준으로 도형 핀(회전 중심)의 y좌표를 지정합니다. |
| width | Double | 도형의 너비를 인치 단위로 지정합니다. |
| height | Double | 도형의 높이를 인치 단위로 지정합니다. |
| masterName | 문자열 | 마스터 이름. |
| pageNumber | Int32 | 페이지 인덱스. |

### 반환 값

지정된 페이지의 도형 컬렉션 내에서 도형의 고유 ID입니다.

### 또 보기

* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)


