---
title: "Page.ConnectShapesViaConnectorIndex"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Page विधि। कनेक्टर इंडेक्स के माध्यम से आकारों को जोड़ें"
type: docs
url: /hi/net/aspose.diagram/page/connectshapesviaconnectorindex/
---
## ConnectShapesViaConnectorIndex(long, int, long, int, long) {#connectshapesviaconnectorindex_1}

कनेक्टर इंडेक्स के माध्यम से आकारों को जोड़ें।

```csharp
public void ConnectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, 
    int toIndex, long connectorId)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| shapeFromId | Int64 | Connector जहाँ शुरू होता है, उस shape का ID [`Shape`](../../shape/). |
| fromIndex | Int32 | पहले आकार पर कनेक्शन का इंडेक्स |
| shapeToId | Int64 | कनेक्टर जहाँ समाप्त होता है उस आकार का ID [`Shape`](../../shape/). |
| toIndex | Int32 | दूसरे आकार पर कनेक्शन का इंडेक्स |
| connectorId | Int64 | डायनामिक कनेक्टर प्रकार वाले आकार का ID [`Shape`](../../shape/). |

### संबंधित देखें

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnectorIndex(Shape, int, Shape, int, Shape) {#connectshapesviaconnectorindex}

कनेक्टर इंडेक्स के माध्यम से आकारों को जोड़ें।

```csharp
public void ConnectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, 
    int toIndex, Shape connector)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| shapeFrom | Shape | कनेक्टर जहाँ शुरू होता है वह आकार [`Shape`](../../shape/). |
| fromIndex | Int32 | पहले आकार पर कनेक्शन का इंडेक्स |
| shapeTo | Shape | कनेक्टर जहाँ समाप्त होता है वह आकार [`Shape`](../../shape/). |
| toIndex | Int32 | दूसरे आकार पर कनेक्शन का इंडेक्स |
| connector | Shape | डायनामिक कनेक्टर प्रकार वाला आकार [`Shape`](../../shape/). |

### संबंधित देखें

* class [Shape](../../shape/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)


