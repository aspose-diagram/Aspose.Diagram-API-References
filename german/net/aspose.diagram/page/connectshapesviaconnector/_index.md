---
title: "Page.ConnectShapesViaConnector"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Page-Methode. Formen über einen Verbinder verbinden"
type: docs
url: /de/net/aspose.diagram/page/connectshapesviaconnector/
---
## ConnectShapesViaConnector(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) {#connectshapesviaconnector}

Verbinde Objekte über einen Verbinder.

```csharp
public void ConnectShapesViaConnector(Shape shapeFrom, ConnectionPointPlace placeFrom, 
    Shape shapeTo, ConnectionPointPlace placeTo, Shape connector)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| shapeFrom | Shape | Die Form, an der der Verbinder beginnt [`Shape`](../../shape/). |
| placeFrom | ConnectionPointPlace | Der Ort auf der ersten Form, an dem der Verbinder verbunden wird [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/). |
| shapeTo | Shape | Die Form, an der der Verbinder endet [`Shape`](../../shape/). |
| placeTo | ConnectionPointPlace | Der Ort auf der zweiten Form, an dem der Verbinder verbunden wird [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/). |
| connector | Shape | Die Form vom Typ Dynamischer Verbinder [`Shape`](../../shape/). |

### Siehe auch

* class [Shape](../../shape/)
* enum [ConnectionPointPlace](../../../aspose.diagram.manipulation/connectionpointplace/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnector(long, ConnectionPointPlace, long, ConnectionPointPlace, long) {#connectshapesviaconnector_1}

Verbinde Objekte über einen Verbinder.

```csharp
public void ConnectShapesViaConnector(long shapeFromId, ConnectionPointPlace placeFrom, 
    long shapeToId, ConnectionPointPlace placeTo, long connectorId)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| shapeFromId | Int64 | Die ID der Form, an der der Connector beginnt [`Shape`](../../shape/). |
| placeFrom | ConnectionPointPlace | Der Ort auf der ersten Form, an dem der Verbinder verbunden wird [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/). |
| shapeToId | Int64 | Die ID der Form, an der der Connector endet [`Shape`](../../shape/). |
| placeTo | ConnectionPointPlace | Der Ort auf der zweiten Form, an dem der Verbinder verbunden wird [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/). |
| connectorId | Int64 | Die ID der Form mit dem Typ Dynamischer Connector [`Shape`](../../shape/). |

### Siehe auch

* enum [ConnectionPointPlace](../../../aspose.diagram.manipulation/connectionpointplace/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnector(long, string, long, string, long) {#connectshapesviaconnector_2}

Verbinde Objekte über einen Verbinder.

```csharp
public void ConnectShapesViaConnector(long shapeFromId, string fromConnectionName, long shapeToId, 
    string toConnectionName, long connectorId)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| shapeFromId | Int64 | Die ID der Form, an der der Connector beginnt [`Shape`](../../shape/). |
| fromConnectionName | String | Der Verbindungsname auf der ersten Form, an dem der Verbinder verbunden wird. |
| shapeToId | Int64 | Die ID der Form, an der der Connector endet [`Shape`](../../shape/). |
| toConnectionName | String | Der Verbindungsname auf der zweiten Form, an der der Connector angeschlossen wird. |
| connectorId | Int64 | Die ID der Form mit dem Typ Dynamischer Connector [`Shape`](../../shape/). |

### Siehe auch

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)


