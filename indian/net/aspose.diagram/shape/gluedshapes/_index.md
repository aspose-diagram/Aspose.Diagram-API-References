---
title: "Shape.GluedShapes"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Shape मेथड। एक एरे लौटाता है जिसमें उन शेप्स के पहचानकर्ता होते हैं जो किसी शेप से चिपके होते हैं"
type: docs
url: /hi/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

एक एरे लौटाता है जिसमें उन आकारों के पहचानकर्ता होते हैं जो किसी आकार से चिपके हुए हैं।

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| flag | GluedShapesFlags | वापसी के लिए शेप्स के कनेक्शन पॉइंट्स की आयामिकता और दिशा। संभावित मानों के लिए Remarks देखें[`GluedShapesFlags`](../../gluedshapesflags/). |
| categoryFilter | स्ट्रिंग | वापसी किए गए शेप IDs की एरे को फ़िल्टर करता है, इसे निर्दिष्ट categoryString से मेल खाने वाले शेप्स के IDs तक सीमित करता है। |
| otherShape | Shape | वैकल्पिक: अतिरिक्त शेप जिससे लौटाए गए शेप्स भी चिपके होने चाहिए, यह [`Shape`](../) या null हो सकता है। |

### वापसी मान

IDs arrayInt64.

### संबंधित देखें

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


