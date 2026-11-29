---
title: "GluedShapesFlags"
second_title: "Aspose.Diagram for Java API Reference"
description: "आयामिकता और दिशा के आधार पर उन कनेक्शन पॉइंट्स को जो किसी विशेष आकार से जुड़े होते हैं, जो Shape.GluedShapes मेथड को पास किया जाता है, कौन से आकार लौटाने हैं, इसे पहचानने वाले कॉन्स्टेंट्स को निर्दिष्ट करता है।"
type: docs
weight: 186
url: /hi/java/com.aspose.diagram/gluedshapesflags/
---

**Inheritance:**
java.lang.Object
```
public final class GluedShapesFlags
```

ऐसे स्थिरांक निर्दिष्ट करता है जो यह पहचानते हैं कि किन आकारों को लौटाना है, विशेष आकार से जुड़े कनेक्शन बिंदुओं की आयामिकता और दिशा के आधार पर; इसे Shape.GluedShapes मेथड को पास किया जाता है।
## फ़ील्ड्स

| फ़ील्ड | विवरण |
| --- | --- |
| [GLUED_SHAPES_ALL_1_D](#GLUED-SHAPES-ALL-1-D) | इस आकार से जुड़े सभी 1-D आकारों के IDs लौटाएँ। |
| [GLUED_SHAPES_ALL_2_D](#GLUED-SHAPES-ALL-2-D) | इस आकार से जुड़े सभी 2-D आकारों और उन सभी 2-D आकारों को लौटाएँ जिनसे यह आकार जुड़ा है। |
| [GLUED_SHAPES_INCOMING_1_D](#GLUED-SHAPES-INCOMING-1-D) | जिसके अंत बिंदु इस आकार से जुड़े हैं, ऐसे 1-D आकारों के IDs लौटाएँ। |
| [GLUED_SHAPES_INCOMING_2_D](#GLUED-SHAPES-INCOMING-2-D) | यदि स्रोत ऑब्जेक्ट 1-D आकार है, तो उस 2-D आकार के IDs लौटाएँ जिससे प्रारंभ बिंदु जुड़ा है। |
| [GLUED_SHAPES_OUTGOING_1_D](#GLUED-SHAPES-OUTGOING-1-D) | जिसके प्रारंभ बिंदु इस आकार से जुड़े हैं, ऐसे 1-D आकारों के IDs लौटाएँ। |
| [GLUED_SHAPES_OUTGOING_2_D](#GLUED-SHAPES-OUTGOING-2-D) | यदि स्रोत ऑब्जेक्ट 1-D आकार है, तो उस 2-D आकार के IDs लौटाएँ जिससे अंत बिंदु जुड़ा है। |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GLUED_SHAPES_ALL_1_D {#GLUED-SHAPES-ALL-1-D}
```
public static final int GLUED_SHAPES_ALL_1_D
```


इस आकार से जुड़े सभी 1-D आकारों के IDs लौटाएँ।

### GLUED_SHAPES_ALL_2_D {#GLUED-SHAPES-ALL-2-D}
```
public static final int GLUED_SHAPES_ALL_2_D
```


इस आकार से जुड़े सभी 2-D आकारों और उन सभी 2-D आकारों को लौटाएँ जिनसे यह आकार जुड़ा है।

### GLUED_SHAPES_INCOMING_1_D {#GLUED-SHAPES-INCOMING-1-D}
```
public static final int GLUED_SHAPES_INCOMING_1_D
```


जिसके अंत बिंदु इस आकार से जुड़े हैं, ऐसे 1-D आकारों के IDs लौटाएँ।

### GLUED_SHAPES_INCOMING_2_D {#GLUED-SHAPES-INCOMING-2-D}
```
public static final int GLUED_SHAPES_INCOMING_2_D
```


यदि स्रोत ऑब्जेक्ट 1-D आकार है, तो उस 2-D आकार के IDs लौटाएँ जिससे प्रारंभ बिंदु जुड़ा है। यदि स्रोत ऑब्जेक्ट 2-D आकार है, तो इस आकार से जुड़े 2-D आकारों के IDs लौटाएँ।

### GLUED_SHAPES_OUTGOING_1_D {#GLUED-SHAPES-OUTGOING-1-D}
```
public static final int GLUED_SHAPES_OUTGOING_1_D
```


जिसके प्रारंभ बिंदु इस आकार से जुड़े हैं, ऐसे 1-D आकारों के IDs लौटाएँ।

### GLUED_SHAPES_OUTGOING_2_D {#GLUED-SHAPES-OUTGOING-2-D}
```
public static final int GLUED_SHAPES_OUTGOING_2_D
```


यदि स्रोत ऑब्जेक्ट 1-D आकार है, तो उस 2-D आकार के IDs लौटाएँ जिससे अंत बिंदु जुड़ा है। यदि स्रोत ऑब्जेक्ट 2-D आकार है, तो उन 2-D आकारों के IDs लौटाएँ जिनसे यह आकार जुड़ा है।

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

