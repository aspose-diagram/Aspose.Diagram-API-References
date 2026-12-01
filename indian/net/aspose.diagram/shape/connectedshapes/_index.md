---
title: "Shape.ConnectedShapes"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Shape method. उन आकारों के पहचानकर्ता IDs वाले एक एरे को लौटाता है जो इस आकार से जुड़े होते हैं।"
type: docs
url: /hi/net/aspose.diagram/shape/connectedshapes/
---
## Shape.ConnectedShapes method

एक एरे लौटाता है जिसमें उन आकारों के पहचानकर्ता (IDs) होते हैं जो इस आकार से जुड़े होते हैं।

```csharp
public long[] ConnectedShapes(ConnectedShapesFlags flag, string categoryFilter)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| flag | ConnectedShapesFlags | कनेक्टरों की दिशा के आधार पर लौटाए गए shape IDs के एरे को फ़िल्टर करता है। संभावित मानों के लिए Remarks देखें[`ConnectedShapesFlags`](../../connectedshapesflags/). |
| categoryFilter | स्ट्रिंग | वापसी किए गए शेप IDs की एरे को फ़िल्टर करता है, इसे निर्दिष्ट categoryString से मेल खाने वाले शेप्स के IDs तक सीमित करता है। |

### वापसी मान

IDs arrayInt64.

### संबंधित देखें

* enum [ConnectedShapesFlags](../../connectedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


