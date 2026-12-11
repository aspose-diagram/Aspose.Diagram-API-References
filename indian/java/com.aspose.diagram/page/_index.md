---
title: "पृष्ठ"
second_title: "Aspose.Diagram for Java API Reference"
description: "दस्तावेज़ में एक पृष्ठ को परिभाषित करने वाले तत्वों को शामिल करता है।"
type: docs
weight: 278
url: /hi/java/com.aspose.diagram/page/
---

**Inheritance:**
java.lang.Object
```
public class Page
```

दस्तावेज़ में एक पृष्ठ को परिभाषित करने वाले तत्वों को शामिल करता है।
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [Page()](#Page--) | कंस्ट्रक्टर। |
| [Page(int ID)](#Page-int-) | कंस्ट्रक्टर। |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [addActiveXControl(int type, double pinX, double pinY, double width, double height)](#addActiveXControl-int-double-double-double-double-) | एक Activex कंट्रोल बनाता है। |
| [addComment(Shape shape, String comment)](#addComment-com.aspose.diagram.Shape-java.lang.String-) | एक आकार में टिप्पणी जोड़ता है। |
| [addComment(double pinX, double pinY, String comment)](#addComment-double-double-java.lang.String-) | परिभाषित PinX और PinY के साथ टिप्पणी जोड़ता है। |
| [addComment(long shapeID, String comment)](#addComment-long-java.lang.String-) | आकार के ID के साथ आकार में टिप्पणी जोड़ता है। |
| [addShape(Shape newShape, String masterName)](#addShape-com.aspose.diagram.Shape-java.lang.String-) | मास्टर द्वारा निर्मित आकार को विशिष्ट पृष्ठ पर जोड़ता है। |
| [addShape(double pinX, double pinY, double width, double height, InputStream stream)](#addShape-double-double-double-double-java.io.InputStream-) |  |
| [addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream)](#addShape-double-double-double-double-java.io.InputStream-java.io.InputStream-) |  |
| [addShape(double pinX, double pinY, double width, double height, String masterName)](#addShape-double-double-double-double-java.lang.String-) | परिभाषित PinX, PinY, Width और Height के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है। |
| [addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate)](#addShape-double-double-double-double-java.lang.String-boolean-) | परिभाषित PinX और PinY के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है। |
| [addShape(double pinX, double pinY, String masterName)](#addShape-double-double-java.lang.String-) | परिभाषित PinX और PinY के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है। |
| [addShape(double pinX, double pinY, String masterName, boolean isCalculate)](#addShape-double-double-java.lang.String-boolean-) | परिभाषित PinX और PinY के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है। |
| [addText(double pinX, double pinY, double width, double height, String text)](#addText-double-double-double-double-java.lang.String-) | परिभाषित PinX और PinY के साथ टेक्स्ट जोड़ता है। |
| [addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size)](#addText-double-double-double-double-java.lang.String-java.lang.String-java.lang.String-double-) | परिभाषित PinX और PinY के साथ टेक्स्ट जोड़ता है। |
| [applyStyle(int textStyle, int lineStyle, int fillStyle)](#applyStyle-int-int-int-) | पूरा पृष्ठ के लिए शैली लागू करता है। |
| [autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options)](#autoSpaceShapes-com.aspose.diagram.ShapeCollection-com.aspose.diagram.AutoSpaceOptions-) | आकारों के बीच स्वतः स्पेसिंग |
| [bringForward(long shapeId)](#bringForward-long-) | ID द्वारा परिभाषित आकार को z-क्रम में एक स्थिति आगे ले जाता है। |
| [bringToFront(long shapeId)](#bringToFront-long-) | ID द्वारा परिभाषित आकार को z-क्रम के सामने ले जाता है। |
| [centerDrawing()](#centerDrawing--) | पृष्ठ के विस्तार के सापेक्ष पृष्ठ के आकारों को केंद्रित करता है। |
| [connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector)](#connectShapesViaConnector-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | कनेक्टर के माध्यम से आकारों को जोड़ता है। |
| [connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId)](#connectShapesViaConnector-long-int-long-int-long-) | कनेक्टर के माध्यम से आकारों को जोड़ता है। |
| [connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId)](#connectShapesViaConnector-long-java.lang.String-long-java.lang.String-long-) | कनेक्टर के माध्यम से आकारों को जोड़ता है। |
| [connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector)](#connectShapesViaConnectorIndex-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | कनेक्टर इंडेक्स के माध्यम से आकारों को जोड़ता है। |
| [connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId)](#connectShapesViaConnectorIndex-long-int-long-int-long-) | कनेक्टर इंडेक्स के माध्यम से आकारों को जोड़ता है। |
| [copy(Page source)](#copy-com.aspose.diagram.Page-) |  |
| [dispose()](#dispose--) | अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित एप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है। |
| [drawEllipse(double pinX, double pinY, double width, double height)](#drawEllipse-double-double-double-double-) | एलिप्स बनाने की प्रक्रिया। |
| [drawLine(double beginX, double beginY, double endX, double endY)](#drawLine-double-double-double-double-) | एकल रेखा बनाने की प्रक्रिया। |
| [drawLine(double pinX, double pinY, double width, double height, double[] xyArray)](#drawLine-double-double-double-double-double---) | रेखा बनाने की प्रक्रिया। |
| [drawOwal(double x1, double y1, double x2, double y2)](#drawOwal-double-double-double-double-) | ओवल बनाने की प्रक्रिया। |
| [drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray)](#drawPolyline-double-double-double-double-double---) | पॉलीलाइन बनाने की प्रक्रिया। |
| [drawPolyline(double[] xyArray)](#drawPolyline-double---) | पॉलीलाइन बनाने की प्रक्रिया। |
| [drawRectangle(double x1, double y1, double x2, double y2)](#drawRectangle-double-double-double-double-) | आयत बनाने की प्रक्रिया। |
| [drawRectangle(float pinX, float pinY, double width, double height)](#drawRectangle-float-float-double-double-) | आयत बनाने की प्रक्रिया। |
| [dropContainer(Shape targetShape)](#dropContainer-com.aspose.diagram.Shape-) | कंटेनर बनाने की प्रक्रिया। |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAssociatedPage()](#getAssociatedPage--) | ड्राइंग समीक्षकों द्वारा अलग-अलग मार्कअप ओवरले पर चिह्नित मूल ड्राइंग पृष्ठ का ID। |
| [getBackPage()](#getBackPage--) | पृष्ठ की पृष्ठभूमि पृष्ठ। |
| [getBackground()](#getBackground--) | एक फ़्लैग जो दर्शाता है कि पृष्ठ पृष्ठभूमि पृष्ठ है या नहीं। |
| [getClass()](#getClass--) |  |
| [getConnects()](#getConnects--) | ड्राइंग में दो आकारों के बीच प्रत्येक कनेक्शन के लिए एक Connect तत्व शामिल है। |
| [getID()](#getID--) | तत्व के पैरेंट तत्व के भीतर अद्वितीय ID। |
| [getName()](#getName--) | तत्व का नाम। |
| [getNameU()](#getNameU--) | तत्व का सार्वभौमिक नाम। |
| [getPageSheet()](#getPageSheet--) | एक पृष्ठ या मास्टर तत्व के लिए पृष्ठ शीट को परिभाषित करने वाले तत्वों को शामिल करता है। |
| [getPages()](#getPages--) | पृष्ठ संग्रह। |
| [getReviewerID()](#getReviewerID--) | मार्कअप ओवरले से जुड़े समीक्षक का ID। |
| [getShapes()](#getShapes--) | आकार संग्रह। |
| [getViewCenterX()](#getViewCenterX--) | ViewCenterX और ViewCenterY पृष्ठ पर एक केंद्र बिंदु निर्दिष्ट करते हैं जिसे नई दृश्य (विंडो) प्रारंभिक रूप से खोलते समय अपनाती है। |
| [getViewCenterY()](#getViewCenterY--) | ViewCenterX और ViewCenterY पृष्ठ पर एक केंद्र बिंदु निर्दिष्ट करते हैं जिसे नई दृश्य (विंडो) प्रारंभिक रूप से खोलते समय अपनाती है। |
| [getViewScale()](#getViewScale--) | पृष्ठ की नई दृश्य (विंडो) खोलते समय उपयोग करने के लिए डिफ़ॉल्ट आवर्धन गुणांक। |
| [glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId)](#glueShapeToConnectorBeginX-long-java.lang.String-long-) | आकार को कनेक्टर के BeginX से जोड़ें |
| [glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId)](#glueShapeToConnectorEndX-long-java.lang.String-long-) | आकार को कनेक्टर के EndX से जोड़ें |
| [glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo)](#glueShapes-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | आकारों को जोड़ें। |
| [glueShapes(long shapeFromId, int placeTo, long shapeToId)](#glueShapes-long-int-long-) | आकारों को जोड़ें |
| [glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId)](#glueShapesInContainer-long-int-int-long-) | कंटेनर में आकारों को जोड़ें |
| [glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId)](#glueShapesInContainer-long-java.lang.String-java.lang.String-long-) | कनेक्शन नाम का उपयोग करके कंटेनर में आकारों को जोड़ें |
| [glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId)](#glueShapesInContainerByID-long-int-int-long-) | कंटेनर में कनेक्शन आईडी द्वारा आकारों को जोड़ें |
| [hashCode()](#hashCode--) |  |
| [layout(LayoutOptions options)](#layout-com.aspose.diagram.LayoutOptions-) | पृष्ठ के लिए आकारों को व्यवस्थित करता है और/या कनेक्टर्स को पुनः मार्गित करता है। |
| [moveTo(int index)](#moveTo-int-) | पृष्ठ को पृष्ठों में किसी अन्य स्थान पर ले जाता है। |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [sendBackward(long shapeId)](#sendBackward-long-) | आईडी द्वारा परिभाषित आकार को ज़-ऑर्डर में एक स्थिति पीछे ले जाता है। |
| [sendToBack(long shapeId)](#sendToBack-long-) | आईडी द्वारा परिभाषित आकार को ज़-ऑर्डर के पीछे ले जाता है। |
| [setAssociatedPage(Page value)](#setAssociatedPage-com.aspose.diagram.Page-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getAssociatedPage()](../../com.aspose.diagram/page\#getAssociatedPage--) |
| [setBackPage(Page value)](#setBackPage-com.aspose.diagram.Page-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getBackPage()](../../com.aspose.diagram/page\#getBackPage--) |
| [setBackground(int value)](#setBackground-int-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getBackground()](../../com.aspose.diagram/page\#getBackground--) |
| [setID(int value)](#setID-int-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getID()](../../com.aspose.diagram/page\#getID--) |
| [setName(String value)](#setName-java.lang.String-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getName()](../../com.aspose.diagram/page\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getNameU()](../../com.aspose.diagram/page\#getNameU--) |
| [setPages(PageCollection value)](#setPages-com.aspose.diagram.PageCollection-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getPages()](../../com.aspose.diagram/page\#getPages--) |
| [setPresetTheme(int value)](#setPresetTheme-int-) | इस पृष्ठ पर एक प्रीसेट थीम लागू करें |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | इस पृष्ठ पर एक प्रीसेट थीम वैरिएंट क्विकस्टाइल लागू करें |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | इस पृष्ठ पर एक प्रीसेट थीम वैरिएंट लागू करें |
| [setReviewerID(int value)](#setReviewerID-int-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getReviewerID()](../../com.aspose.diagram/page\#getReviewerID--) |
| [setViewCenterX(double value)](#setViewCenterX-double-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getViewCenterX()](../../com.aspose.diagram/page\#getViewCenterX--) |
| [setViewCenterY(double value)](#setViewCenterY-double-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getViewCenterY()](../../com.aspose.diagram/page\#getViewCenterY--) |
| [setViewScale(double value)](#setViewScale-double-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getViewScale()](../../com.aspose.diagram/page\#getViewScale--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Page() {#Page--}
```
public Page()
```


कंस्ट्रक्टर।

### Page(int ID) {#Page-int-}
```
public Page(int ID)
```


कंस्ट्रक्टर।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| ID | int |  |

### addActiveXControl(int type, double pinX, double pinY, double width, double height) {#addActiveXControl-int-double-double-double-double-}
```
public long addActiveXControl(int type, double pinX, double pinY, double width, double height)
```


एक Activex कंट्रोल बनाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| प्रकार | int | नियंत्रण का प्रकार। |
| pinX | double | आकार के पिन (घूर्णन केंद्र) का x-निर्देशांक पृष्ठ के सापेक्ष निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष shape के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| चौड़ाई | double | shape की चौड़ाई इंच में निर्दिष्ट करता है। |
| ऊँचाई | double | shape की ऊँचाई इंच में निर्दिष्ट करता है। |

**Returns:**
long -
### addComment(Shape shape, String comment) {#addComment-com.aspose.diagram.Shape-java.lang.String-}
```
public void addComment(Shape shape, String comment)
```


एक आकार में टिप्पणी जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | comment जोड़ने वाले shape को निर्दिष्ट करता है। |
| comment | java.lang.String | Comment की स्ट्रिंग। |

### addComment(double pinX, double pinY, String comment) {#addComment-double-double-java.lang.String-}
```
public void addComment(double pinX, double pinY, String comment)
```


परिभाषित PinX और PinY के साथ टिप्पणी जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double | पृष्ठ के सापेक्ष comment के pin (center of rotation) का x-निर्देशांक निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष comment के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| comment | java.lang.String | Comment की स्ट्रिंग। |

### addComment(long shapeID, String comment) {#addComment-long-java.lang.String-}
```
public void addComment(long shapeID, String comment)
```


आकार के ID के साथ आकार में टिप्पणी जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeID | long | comment जोड़ने वाले shape का ID। |
| comment | java.lang.String | Comment की स्ट्रिंग। |

### addShape(Shape newShape, String masterName) {#addShape-com.aspose.diagram.Shape-java.lang.String-}
```
public long addShape(Shape newShape, String masterName)
```


मास्टर द्वारा निर्मित आकार को विशिष्ट पृष्ठ पर जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| newShape | [Shape](../../com.aspose.diagram/shape) | नया shape ऑब्जेक्ट[Shape](../../com.aspose.diagram/shape). |
| masterName | java.lang.String | Master का नाम। |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### addShape(double pinX, double pinY, double width, double height, InputStream stream) {#addShape-double-double-double-double-java.io.InputStream-}
```
public long addShape(double pinX, double pinY, double width, double height, InputStream stream)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double |  |
| pinY | double |  |
| चौड़ाई | double |  |
| ऊँचाई | double |  |
| stream | java.io.InputStream |  |

**Returns:**
long
### addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream) {#addShape-double-double-double-double-java.io.InputStream-java.io.InputStream-}
```
public long addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double |  |
| pinY | double |  |
| चौड़ाई | double |  |
| ऊँचाई | double |  |
| imageStream | java.io.InputStream |  |
| objectDataStream | java.io.InputStream |  |

**Returns:**
long
### addShape(double pinX, double pinY, double width, double height, String masterName) {#addShape-double-double-double-double-java.lang.String-}
```
public long addShape(double pinX, double pinY, double width, double height, String masterName)
```


परिभाषित PinX, PinY, Width और Height के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double | आकार के पिन (घूर्णन केंद्र) का x-निर्देशांक पृष्ठ के सापेक्ष निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष shape के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| चौड़ाई | double | shape की चौड़ाई इंच में निर्दिष्ट करता है। |
| ऊँचाई | double | shape की ऊँचाई इंच में निर्दिष्ट करता है। |
| masterName | java.lang.String | Master का नाम। |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate) {#addShape-double-double-double-double-java.lang.String-boolean-}
```
public long addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate)
```


परिभाषित PinX और PinY के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double | आकार के पिन (घूर्णन केंद्र) का x-निर्देशांक पृष्ठ के सापेक्ष निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष shape के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| चौड़ाई | double | shape की चौड़ाई इंच में निर्दिष्ट करता है। |
| ऊँचाई | double | shape की ऊँचाई इंच में निर्दिष्ट करता है। |
| masterName | java.lang.String | Master का नाम। |
| isCalculate | boolean | Calculate shape है या नहीं। |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### addShape(double pinX, double pinY, String masterName) {#addShape-double-double-java.lang.String-}
```
public long addShape(double pinX, double pinY, String masterName)
```


परिभाषित PinX और PinY के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double | आकार के पिन (घूर्णन केंद्र) का x-निर्देशांक पृष्ठ के सापेक्ष निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष shape के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| masterName | java.lang.String | Master का नाम। |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### addShape(double pinX, double pinY, String masterName, boolean isCalculate) {#addShape-double-double-java.lang.String-boolean-}
```
public long addShape(double pinX, double pinY, String masterName, boolean isCalculate)
```


परिभाषित PinX और PinY के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double | आकार के पिन (घूर्णन केंद्र) का x-निर्देशांक पृष्ठ के सापेक्ष निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष shape के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| masterName | java.lang.String | Master का नाम। |
| isCalculate | boolean | Calculate shape है या नहीं। |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### addText(double pinX, double pinY, double width, double height, String text) {#addText-double-double-double-double-java.lang.String-}
```
public Shape addText(double pinX, double pinY, double width, double height, String text)
```


परिभाषित PinX और PinY के साथ टेक्स्ट जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double | पृष्ठ के सापेक्ष text के pin (center of rotation) का x-निर्देशांक निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष text के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| चौड़ाई | double |  |
| ऊँचाई | double |  |
| टेक्स्ट | java.lang.String | text स्ट्रिंग। |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - Returns a shape object that represents the new text object.
### addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size) {#addText-double-double-double-double-java.lang.String-java.lang.String-java.lang.String-double-}
```
public Shape addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size)
```


परिभाषित PinX और PinY के साथ टेक्स्ट जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double | पृष्ठ के सापेक्ष text के pin (center of rotation) का x-निर्देशांक निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष text के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| चौड़ाई | double | text की चौड़ाई निर्दिष्ट करता है। |
| ऊँचाई | double | text की ऊँचाई निर्दिष्ट करता है। |
| टेक्स्ट | java.lang.String | text स्ट्रिंग। |
| fontName | java.lang.String | पाठ फ़ॉन्ट नाम। |
| fontColor | java.lang.String | पाठ फ़ॉन्ट रंग। |
| आकार | double | पाठ फ़ॉन्ट आकार। |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - Returns a shape object that represents the new text object.
### applyStyle(int textStyle, int lineStyle, int fillStyle) {#applyStyle-int-int-int-}
```
public void applyStyle(int textStyle, int lineStyle, int fillStyle)
```


पूरे पृष्ठ के लिए शैली लागू करता है। डिफ़ॉल्ट मान -1 है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| textStyle | int | पाठ शैली आईडी। |
| lineStyle | int | रेखा शैली आईडी। |
| fillStyle | int | भरण शैली आईडी। |

### autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options) {#autoSpaceShapes-com.aspose.diagram.ShapeCollection-com.aspose.diagram.AutoSpaceOptions-}
```
public void autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options)
```


आकारों के बीच स्वतः स्पेसिंग

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapes | [ShapeCollection](../../com.aspose.diagram/shapecollection) | आकारों को स्वतः अंतरित करने को निर्दिष्ट करता है। |
| options | [AutoSpaceOptions](../../com.aspose.diagram/autospaceoptions) |  |

### bringForward(long shapeId) {#bringForward-long-}
```
public void bringForward(long shapeId)
```


ID द्वारा परिभाषित आकार को z-क्रम में एक स्थिति आगे ले जाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeId | long | shape.long की आईडी |

### bringToFront(long shapeId) {#bringToFront-long-}
```
public void bringToFront(long shapeId)
```


ID द्वारा परिभाषित आकार को z-क्रम के सामने ले जाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeId | long | shape.long की आईडी |

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


पृष्ठ के विस्तार के संबंध में पृष्ठ के आकारों को केंद्रित करता है। आकारों को केंद्रित करने से उनकी आपस में स्थिति नहीं बदलती।

### connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector) {#connectShapesViaConnector-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector)
```


कनेक्टर के माध्यम से आकारों को जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | कनेक्टर जहाँ शुरू होता है वह आकार [Shape](../../com.aspose.diagram/shape)। |
| placeFrom | int | पहले आकार पर वह स्थान जहाँ कनेक्टर जुड़ता है Aspose.Diagram.Manipulation.ConnectionPointPlace। |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | कनेक्टर जहाँ समाप्त होता है वह आकार [Shape](../../com.aspose.diagram/shape)। |
| placeTo | int | दूसरे आकार पर वह स्थान जहाँ कनेक्टर जुड़ता है Aspose.Diagram.Manipulation.ConnectionPointPlace। |
| connector | [Shape](../../com.aspose.diagram/shape) | डायनामिक कनेक्टर प्रकार वाला आकार [Shape](../../com.aspose.diagram/shape)। |

### connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId) {#connectShapesViaConnector-long-int-long-int-long-}
```
public void connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId)
```


कनेक्टर के माध्यम से आकारों को जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFromId | long | कनेक्टर जहाँ शुरू होता है उस आकार की आईडी [Shape](../../com.aspose.diagram/shape)। |
| placeFrom | int | पहले आकार पर वह स्थान जहाँ कनेक्टर जुड़ता है Aspose.Diagram.Manipulation.ConnectionPointPlace। |
| shapeToId | long | कनेक्टर जहाँ समाप्त होता है उस आकार की आईडी [Shape](../../com.aspose.diagram/shape)। |
| placeTo | int | दूसरे आकार पर वह स्थान जहाँ कनेक्टर जुड़ता है Aspose.Diagram.Manipulation.ConnectionPointPlace। |
| connectorId | long | डायनामिक कनेक्टर प्रकार के आकार की ID [Shape](../../com.aspose.diagram/shape) है। |

### connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId) {#connectShapesViaConnector-long-java.lang.String-long-java.lang.String-long-}
```
public void connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId)
```


कनेक्टर के माध्यम से आकारों को जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFromId | long | कनेक्टर जहाँ शुरू होता है उस आकार की आईडी [Shape](../../com.aspose.diagram/shape)। |
| fromConnectionName | java.lang.String | पहले आकार पर वह कनेक्शन नाम जहाँ कनेक्टर जुड़ा जाएगा। |
| shapeToId | long | कनेक्टर जहाँ समाप्त होता है उस आकार की आईडी [Shape](../../com.aspose.diagram/shape)। |
| toConnectionName | java.lang.String | दूसरे आकार पर वह कनेक्शन नाम जहाँ कनेक्टर जुड़ा जाएगा। |
| connectorId | long | डायनामिक कनेक्टर प्रकार के आकार की ID [Shape](../../com.aspose.diagram/shape) है। |

### connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector) {#connectShapesViaConnectorIndex-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector)
```


कनेक्टर इंडेक्स के माध्यम से आकारों को जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | कनेक्टर जहाँ शुरू होता है वह आकार [Shape](../../com.aspose.diagram/shape)। |
| fromIndex | int | पहले आकार पर कनेक्शन का सूचकांक |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | कनेक्टर जहाँ समाप्त होता है वह आकार [Shape](../../com.aspose.diagram/shape)। |
| toIndex | int | दूसरे आकार पर कनेक्शन का सूचकांक |
| connector | [Shape](../../com.aspose.diagram/shape) | डायनामिक कनेक्टर प्रकार वाला आकार [Shape](../../com.aspose.diagram/shape)। |

### connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId) {#connectShapesViaConnectorIndex-long-int-long-int-long-}
```
public void connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId)
```


कनेक्टर इंडेक्स के माध्यम से आकारों को जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFromId | long | कनेक्टर जहाँ शुरू होता है उस आकार की आईडी [Shape](../../com.aspose.diagram/shape)। |
| fromIndex | int | पहले आकार पर कनेक्शन का सूचकांक |
| shapeToId | long | कनेक्टर जहाँ समाप्त होता है उस आकार की आईडी [Shape](../../com.aspose.diagram/shape)। |
| toIndex | int | दूसरे आकार पर कनेक्शन का सूचकांक |
| connectorId | long | डायनामिक कनेक्टर प्रकार के आकार की ID [Shape](../../com.aspose.diagram/shape) है। |

### copy(Page source) {#copy-com.aspose.diagram.Page-}
```
public void copy(Page source)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| source | [Page](../../com.aspose.diagram/page) |  |

### dispose() {#dispose--}
```
public void dispose()
```


अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित एप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है।

### drawEllipse(double pinX, double pinY, double width, double height) {#drawEllipse-double-double-double-double-}
```
public long drawEllipse(double pinX, double pinY, double width, double height)
```


एलिप्स बनाने की प्रक्रिया।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double | आकार के पिन (घूर्णन केंद्र) का x-निर्देशांक पृष्ठ के सापेक्ष निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष shape के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| चौड़ाई | double | आकार की चौड़ाई निर्दिष्ट करता है |
| ऊँचाई | double | आकार की ऊँचाई निर्दिष्ट करता है |

**Returns:**
long -
### drawLine(double beginX, double beginY, double endX, double endY) {#drawLine-double-double-double-double-}
```
public long drawLine(double beginX, double beginY, double endX, double endY)
```


एकल रेखा बनाने की प्रक्रिया।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| beginX | double | पृष्ठ के सापेक्ष आकार की स्थिति के प्रारंभिक x-निर्देशांक को निर्दिष्ट करता है। |
| beginY | double | पृष्ठ के सापेक्ष आकार की स्थिति के प्रारंभिक y-निर्देशांक को निर्दिष्ट करता है। |
| endX | double | पृष्ठ के सापेक्ष आकार की स्थिति के अंतिम x-निर्देशांक को निर्दिष्ट करता है। |
| endY | double | पृष्ठ के सापेक्ष आकार की स्थिति के अंतिम y-निर्देशांक को निर्दिष्ट करता है। |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### drawLine(double pinX, double pinY, double width, double height, double[] xyArray) {#drawLine-double-double-double-double-double---}
```
public long drawLine(double pinX, double pinY, double width, double height, double[] xyArray)
```


रेखा बनाने की प्रक्रिया।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double | आकार के पिन (घूर्णन केंद्र) का x-निर्देशांक पृष्ठ के सापेक्ष निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष shape के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| चौड़ाई | double | आकार की चौड़ाई निर्दिष्ट करता है |
| ऊँचाई | double | आकार की ऊँचाई निर्दिष्ट करता है |
| xyArray | double[] | एक एरे जिसमें वैकल्पिक x और y मान होते हैं जो नए आकार में बिंदुओं को परिभाषित करता है |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### drawOwal(double x1, double y1, double x2, double y2) {#drawOwal-double-double-double-double-}
```
public long drawOwal(double x1, double y1, double x2, double y2)
```


ओवल बनाने की प्रक्रिया।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| x1 | double | आयत के निचले-बाएँ कोने को दर्शाने वाला x-निर्देशांक निर्दिष्ट करता है |
| y1 | double | आयत के निचले-बाएँ कोने को दर्शाने वाले y-निर्देशांक को निर्दिष्ट करता है |
| x2 | double | आयत के ऊपर-दाएँ कोने को दर्शाने वाले x-निर्देशांक को निर्दिष्ट करता है |
| y2 | double | आयत के ऊपर-दाएँ कोने को दर्शाने वाले y-निर्देशांक को निर्दिष्ट करता है |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray) {#drawPolyline-double-double-double-double-double---}
```
public long drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray)
```


पॉलीलाइन बनाने की प्रक्रिया।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | double | आकार के पिन (घूर्णन केंद्र) का x-निर्देशांक पृष्ठ के सापेक्ष निर्दिष्ट करता है। |
| pinY | double | पृष्ठ के सापेक्ष shape के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| चौड़ाई | double | आकार की चौड़ाई निर्दिष्ट करता है |
| ऊँचाई | double | आकार की ऊँचाई निर्दिष्ट करता है |
| xyArray | double[] | एक एरे जिसमें वैकल्पिक x और y मान होते हैं जो नए आकार में बिंदुओं को परिभाषित करता है |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### drawPolyline(double[] xyArray) {#drawPolyline-double---}
```
public long drawPolyline(double[] xyArray)
```


पॉलीलाइन बनाने की प्रक्रिया।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| xyArray | double[] | एक एरे जिसमें वैकल्पिक x और y मान होते हैं जो नए आकार में बिंदुओं को परिभाषित करता है |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### drawRectangle(double x1, double y1, double x2, double y2) {#drawRectangle-double-double-double-double-}
```
public long drawRectangle(double x1, double y1, double x2, double y2)
```


आयत बनाने की प्रक्रिया।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| x1 | double | आयत के निचले-बाएँ कोने को दर्शाने वाला x-निर्देशांक निर्दिष्ट करता है |
| y1 | double | आयत के निचले-बाएँ कोने को दर्शाने वाले y-निर्देशांक को निर्दिष्ट करता है |
| x2 | double | आयत के ऊपर-दाएँ कोने को दर्शाने वाले x-निर्देशांक को निर्दिष्ट करता है |
| y2 | double | आयत के ऊपर-दाएँ कोने को दर्शाने वाले y-निर्देशांक को निर्दिष्ट करता है |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### drawRectangle(float pinX, float pinY, double width, double height) {#drawRectangle-float-float-double-double-}
```
public long drawRectangle(float pinX, float pinY, double width, double height)
```


आयत बनाने की प्रक्रिया।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| pinX | float | आकार के पिन (घूर्णन केंद्र) का x-निर्देशांक पृष्ठ के सापेक्ष निर्दिष्ट करता है। |
| pinY | float | पृष्ठ के सापेक्ष shape के pin (center of rotation) का y-निर्देशांक निर्दिष्ट करता है। |
| चौड़ाई | double | आकार की चौड़ाई निर्दिष्ट करता है |
| ऊँचाई | double | आकार की ऊँचाई निर्दिष्ट करता है |

**Returns:**
long - निर्दिष्ट पृष्ठ पर shapes संग्रह में shape का अद्वितीय ID।
### dropContainer(Shape targetShape) {#dropContainer-com.aspose.diagram.Shape-}
```
public Shape dropContainer(Shape targetShape)
```


कंटेनर बनाने की प्रक्रिया।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| targetShape | [Shape](../../com.aspose.diagram/shape) | लक्ष्य आकृति |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - The shape within shapes collection on the specified page.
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
### getAssociatedPage() {#getAssociatedPage--}
```
public Page getAssociatedPage()
```


ड्राइंग समीक्षकों द्वारा अलग-अलग मार्कअप ओवरले पर चिह्नित मूल ड्राइंग पृष्ठ का ID।

**Returns:**
[Page](../../com.aspose.diagram/page)
### getBackPage() {#getBackPage--}
```
public Page getBackPage()
```


पृष्ठ की पृष्ठभूमि पृष्ठ।

**Returns:**
[Page](../../com.aspose.diagram/page)
### getBackground() {#getBackground--}
```
public int getBackground()
```


एक फ़्लैग जो दर्शाता है कि पृष्ठ पृष्ठभूमि पृष्ठ है या नहीं।

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConnects() {#getConnects--}
```
public ConnectCollection getConnects()
```


ड्राइंग में दो आकारों के बीच प्रत्येक कनेक्शन के लिए एक Connect तत्व शामिल है।

**Returns:**
[ConnectCollection](../../com.aspose.diagram/connectcollection)
### getID() {#getID--}
```
public int getID()
```


तत्व के पैरेंट तत्व के भीतर अद्वितीय ID।

**Returns:**
int
### getName() {#getName--}
```
public String getName()
```


तत्व का नाम।

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


तत्व का सार्वभौमिक नाम।

**Returns:**
java.lang.String
### getPageSheet() {#getPageSheet--}
```
public PageSheet getPageSheet()
```


एक पृष्ठ या मास्टर तत्व के लिए पृष्ठ शीट को परिभाषित करने वाले तत्वों को शामिल करता है।

**Returns:**
[PageSheet](../../com.aspose.diagram/pagesheet)
### getPages() {#getPages--}
```
public PageCollection getPages()
```


पृष्ठ संग्रह।

**Returns:**
[PageCollection](../../com.aspose.diagram/pagecollection)
### getReviewerID() {#getReviewerID--}
```
public int getReviewerID()
```


मार्कअप ओवरले से जुड़े समीक्षक का ID।

**Returns:**
int
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


आकार संग्रह।

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getViewCenterX() {#getViewCenterX--}
```
public double getViewCenterX()
```


ViewCenterX और ViewCenterY पृष्ठ पर एक केंद्र बिंदु निर्दिष्ट करते हैं जिसे नई दृश्य (विंडो) प्रारंभिक रूप से खोलते समय अपनाती है।

**Returns:**
double
### getViewCenterY() {#getViewCenterY--}
```
public double getViewCenterY()
```


ViewCenterX और ViewCenterY पृष्ठ पर एक केंद्र बिंदु निर्दिष्ट करते हैं जिसे नई दृश्य (विंडो) प्रारंभिक रूप से खोलते समय अपनाती है।

**Returns:**
double
### getViewScale() {#getViewScale--}
```
public double getViewScale()
```


जब पृष्ठ का नया दृश्य (विंडो) खोला जाता है तो उपयोग करने के लिए डिफ़ॉल्ट आवर्धन गुणांक। उदाहरण के लिए, 1 = 100%; 1.5 = 150%, आदि।

**Returns:**
double
### glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId) {#glueShapeToConnectorBeginX-long-java.lang.String-long-}
```
public void glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId)
```


आकार को कनेक्टर के BeginX से जोड़ें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFromId | long | कनेक्टर जहाँ शुरू होता है उस आकार की आईडी [Shape](../../com.aspose.diagram/shape)। |
| connectionName | java.lang.String | कनेक्टर जहाँ जुड़ेंगे, उस आकार पर कनेक्शन नाम। |
| connectorId | long | डायनामिक कनेक्टर प्रकार के आकार की ID [Shape](../../com.aspose.diagram/shape) है। |

### glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId) {#glueShapeToConnectorEndX-long-java.lang.String-long-}
```
public void glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId)
```


आकार को कनेक्टर के EndX से जोड़ें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeToId | long | कनेक्टर जहाँ समाप्त होता है उस आकार की आईडी [Shape](../../com.aspose.diagram/shape)। |
| connectionName | java.lang.String | दूसरे आकार पर वह कनेक्शन नाम जहाँ कनेक्टर जुड़ा जाएगा। |
| connectorId | long | डायनामिक कनेक्टर प्रकार के आकार की ID [Shape](../../com.aspose.diagram/shape) है। |

### glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo) {#glueShapes-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo)
```


आकारों को जोड़ें।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | वह आकार जो [Shape](../../com.aspose.diagram/shape) से चिपका हुआ है। |
| placeTo | int | पहले आकार पर वह स्थान जहाँ Aspose.Diagram.Manipulation.ConnectionPointPlace को चिपकाना है। |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | वह आकार जहाँ [Shape](../../com.aspose.diagram/shape) को चिपकाना है। |

### glueShapes(long shapeFromId, int placeTo, long shapeToId) {#glueShapes-long-int-long-}
```
public void glueShapes(long shapeFromId, int placeTo, long shapeToId)
```


आकारों को जोड़ें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFromId | long | वह आकार का ID जो [Shape](../../com.aspose.diagram/shape) से चिपका हुआ है। |
| placeTo | int | पहले आकार पर वह स्थान जहाँ Aspose.Diagram.Manipulation.ConnectionPointPlace को चिपकाना है। |
| shapeToId | long | वह आकार का ID जहाँ [Shape](../../com.aspose.diagram/shape) को चिपकाना है। |

### glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId) {#glueShapesInContainer-long-int-int-long-}
```
public void glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId)
```


कंटेनर में आकारों को जोड़ें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFromId | long | वह आकार का ID जो [Shape](../../com.aspose.diagram/shape) से चिपका हुआ है। |
| shapeToBeginConnectionIndex | int | पहले कनेक्शन इंडेक्स पर वह स्थान जहाँ चिपकाना है। |
| shapeToEndConnectionIndex | int | अंतिम कनेक्शन इंडेक्स पर वह स्थान जहाँ चिपकाना है। |
| shapeToId | long | वह आकार का ID जहाँ [Shape](../../com.aspose.diagram/shape) को चिपकाना है। |

### glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId) {#glueShapesInContainer-long-java.lang.String-java.lang.String-long-}
```
public void glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId)
```


कनेक्शन नाम का उपयोग करके कंटेनर में आकारों को जोड़ें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFromId | long | वह आकार का ID जो [Shape](../../com.aspose.diagram/shape) से चिपका हुआ है। |
| shapeToBeginConnectionName | java.lang.String | पहले कनेक्शन नाम पर वह स्थान जहाँ चिपकाना है। |
| shapeToEndConnectionName | java.lang.String | अंतिम कनेक्शन नाम पर वह स्थान जहाँ चिपकाना है। |
| shapeToId | long | वह आकार का ID जहाँ [Shape](../../com.aspose.diagram/shape) को चिपकाना है। |

### glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId) {#glueShapesInContainerByID-long-int-int-long-}
```
public void glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId)
```


कंटेनर में कनेक्शन आईडी द्वारा आकारों को जोड़ें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeFromId | long | वह आकार का ID जो [Shape](../../com.aspose.diagram/shape) से चिपका हुआ है। |
| shapeToBeginConnectionID | int | पहले कनेक्शन ID पर वह स्थान जहाँ चिपकाना है। |
| shapeToEndConnectionID | int | एंड कनेक्शन आईडी पर वह स्थान जहाँ गोंद लगाना है। |
| shapeToId | long | वह आकार का ID जहाँ [Shape](../../com.aspose.diagram/shape) को चिपकाना है। |

### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### layout(LayoutOptions options) {#layout-com.aspose.diagram.LayoutOptions-}
```
public void layout(LayoutOptions options)
```


पृष्ठ के लिए आकारों को व्यवस्थित करता है और/या कनेक्टर्स को पुनः मार्गित करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| options | [LayoutOptions](../../com.aspose.diagram/layoutoptions) | लेआउट विकल्पों को कॉन्फ़िगर करने के लिए [LayoutOptions](../../com.aspose.diagram/layoutoptions) का उपयोग करें। |

### moveTo(int index) {#moveTo-int-}
```
public void moveTo(int index)
```


पृष्ठ को पृष्ठों में किसी अन्य स्थान पर ले जाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| इंडेक्स | int | गंतव्य पृष्ठ सूचकांक। |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### sendBackward(long shapeId) {#sendBackward-long-}
```
public void sendBackward(long shapeId)
```


आईडी द्वारा परिभाषित आकार को ज़-ऑर्डर में एक स्थिति पीछे ले जाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeId | long | shape.long की आईडी |

### sendToBack(long shapeId) {#sendToBack-long-}
```
public void sendToBack(long shapeId)
```


आईडी द्वारा परिभाषित आकार को ज़-ऑर्डर के पीछे ले जाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shapeId | long | shape.long की आईडी |

### setAssociatedPage(Page value) {#setAssociatedPage-com.aspose.diagram.Page-}
```
public void setAssociatedPage(Page value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getAssociatedPage()](../../com.aspose.diagram/page\#getAssociatedPage--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setBackPage(Page value) {#setBackPage-com.aspose.diagram.Page-}
```
public void setBackPage(Page value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getBackPage()](../../com.aspose.diagram/page\#getBackPage--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setBackground(int value) {#setBackground-int-}
```
public void setBackground(int value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getBackground()](../../com.aspose.diagram/page\#getBackground--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getID()](../../com.aspose.diagram/page\#getID--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getName()](../../com.aspose.diagram/page\#getName--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getNameU()](../../com.aspose.diagram/page\#getNameU--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setPages(PageCollection value) {#setPages-com.aspose.diagram.PageCollection-}
```
public void setPages(PageCollection value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getPages()](../../com.aspose.diagram/page\#getPages--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [PageCollection](../../com.aspose.diagram/pagecollection) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


इस पृष्ठ पर एक प्रीसेट थीम लागू करें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


इस पृष्ठ पर एक प्रीसेट थीम वैरिएंट क्विकस्टाइल लागू करें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


इस पृष्ठ पर एक प्रीसेट थीम वैरिएंट लागू करें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setReviewerID(int value) {#setReviewerID-int-}
```
public void setReviewerID(int value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getReviewerID()](../../com.aspose.diagram/page\#getReviewerID--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setViewCenterX(double value) {#setViewCenterX-double-}
```
public void setViewCenterX(double value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getViewCenterX()](../../com.aspose.diagram/page\#getViewCenterX--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | double |  |

### setViewCenterY(double value) {#setViewCenterY-double-}
```
public void setViewCenterY(double value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getViewCenterY()](../../com.aspose.diagram/page\#getViewCenterY--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | double |  |

### setViewScale(double value) {#setViewScale-double-}
```
public void setViewScale(double value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getViewScale()](../../com.aspose.diagram/page\#getViewScale--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | double |  |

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

