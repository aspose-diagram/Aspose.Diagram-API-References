---
title: "Page.ConnectShapesViaConnector"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Page 메서드. 커넥터를 통해 도형을 연결합니다"
type: docs
url: /ko/net/aspose.diagram/page/connectshapesviaconnector/
---
## ConnectShapesViaConnector(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) {#connectshapesviaconnector}

연결자를 통해 도형을 연결합니다.

```csharp
public void ConnectShapesViaConnector(Shape shapeFrom, ConnectionPointPlace placeFrom, 
    Shape shapeTo, ConnectionPointPlace placeTo, Shape connector)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| shapeFrom | Shape | 커넥터가 시작되는 도형 [`Shape`](../../shape/). |
| placeFrom | ConnectionPointPlace | 첫 번째 도형에서 커넥터가 연결될 위치 [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/). |
| shapeTo | Shape | 커넥터가 끝나는 도형 [`Shape`](../../shape/). |
| placeTo | ConnectionPointPlace | 두 번째 도형에서 커넥터가 연결될 위치 [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/). |
| connector | Shape | 동적 커넥터 유형을 가진 도형 [`Shape`](../../shape/). |

### 또 보기

* class [Shape](../../shape/)
* enum [ConnectionPointPlace](../../../aspose.diagram.manipulation/connectionpointplace/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnector(long, ConnectionPointPlace, long, ConnectionPointPlace, long) {#connectshapesviaconnector_1}

연결자를 통해 도형을 연결합니다.

```csharp
public void ConnectShapesViaConnector(long shapeFromId, ConnectionPointPlace placeFrom, 
    long shapeToId, ConnectionPointPlace placeTo, long connectorId)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| shapeFromId | Int64 | 연결기가 시작되는 도형의 ID [`Shape`](../../shape/). |
| placeFrom | ConnectionPointPlace | 첫 번째 도형에서 커넥터가 연결될 위치 [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/). |
| shapeToId | Int64 | 커넥터가 끝나는 도형의 ID [`Shape`](../../shape/). |
| placeTo | ConnectionPointPlace | 두 번째 도형에서 커넥터가 연결될 위치 [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/). |
| connectorId | Int64 | 동적 커넥터 유형을 가진 도형의 ID [`Shape`](../../shape/). |

### 또 보기

* enum [ConnectionPointPlace](../../../aspose.diagram.manipulation/connectionpointplace/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnector(long, string, long, string, long) {#connectshapesviaconnector_2}

연결자를 통해 도형을 연결합니다.

```csharp
public void ConnectShapesViaConnector(long shapeFromId, string fromConnectionName, long shapeToId, 
    string toConnectionName, long connectorId)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| shapeFromId | Int64 | 연결기가 시작되는 도형의 ID [`Shape`](../../shape/). |
| fromConnectionName | 문자열 | 첫 번째 도형에서 커넥터가 연결될 연결 이름. |
| shapeToId | Int64 | 커넥터가 끝나는 도형의 ID [`Shape`](../../shape/). |
| toConnectionName | 문자열 | 커넥터가 연결될 두 번째 도형의 연결 이름. |
| connectorId | Int64 | 동적 커넥터 유형을 가진 도형의 ID [`Shape`](../../shape/). |

### 또 보기

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)


