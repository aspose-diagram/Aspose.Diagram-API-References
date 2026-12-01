---
title: "क्लास Page"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Page क्लास। दस्तावेज़ में एक पृष्ठ को परिभाषित करने वाले तत्व शामिल करता है।"
type: docs
url: /hi/net/aspose.diagram/page/
---
## Page class

दस्तावेज़ में एक पेज को परिभाषित करने वाले तत्व शामिल करता है।

```csharp
public class Page : IDisposable
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Page](page/#constructor)() | कंस्ट्रक्टर। |
| [Page](page/#constructor_1)(int) | कंस्ट्रक्टर। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | ड्राइंग के समीक्षकों द्वारा अलग-अलग मार्कअप ओवरले पर चिह्नित मूल ड्राइंग पृष्ठ का आईडी। |
| [Background](../../aspose.diagram/page/background/) { get; set; } | एक फ़्लैग जो दर्शाता है कि पृष्ठ पृष्ठभूमि पृष्ठ है या नहीं। |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | पृष्ठ की पृष्ठभूमि पृष्ठ। |
| [Connects](../../aspose.diagram/page/connects/) { get; } | ड्रॉइंग में दो आकारों के बीच प्रत्येक कनेक्शन के लिए एक Connect तत्व शामिल करता है। |
| [ID](../../aspose.diagram/page/id/) { get; set; } | इस तत्व के पैरेंट तत्व के भीतर तत्व की अद्वितीय आईडी। |
| [Name](../../aspose.diagram/page/name/) { get; set; } | तत्व का नाम। |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | तत्व का सार्वभौमिक नाम। |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | पेज संग्रह। |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | पेज या मास्टर एलिमेंट के लिए पेज शीट को परिभाषित करने वाले तत्व शामिल करता है। |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | इस पृष्ठ पर एक प्रीसेट थीम लागू करें |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | इस पृष्ठ पर एक प्रीसेट थीम वैरिएंट क्विकस्टाइल लागू करें |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | इस पृष्ठ पर एक पूर्वनिर्धारित थीम वैरिएंट लागू करें |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | मार्कअप ओवरले से जुड़े समीक्षक की आईडी। |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | आकार संग्रह। |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX और ViewCenterY पृष्ठ पर एक केंद्र बिंदु निर्दिष्ट करते हैं जिसे नई दृश्य (विंडो) प्रारंभ में खुलते समय अपनाती है। |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX और ViewCenterY पृष्ठ पर एक केंद्र बिंदु निर्दिष्ट करते हैं जिसे नई दृश्य (विंडो) प्रारंभ में खुलते समय अपनाती है। |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | पृष्ठ के नए दृश्य (विंडो) के खुलने पर उपयोग करने के लिए डिफ़ॉल्ट आवर्धन कारक। उदाहरण के लिए, 1 = 100%; 1.5 = 150%, आदि। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | एक Activex कंट्रोल बनाता है। |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | आकार की आईडी के साथ आकार में टिप्पणी जोड़ता है। |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | एक आकार में टिप्पणी जोड़ता है। |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | परिभाषित PinX और PinY के साथ टिप्पणी जोड़ता है। |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | मास्टर द्वारा निर्मित आकार को विशिष्ट पृष्ठ पर जोड़ता है। |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | परिभाषित PinX और PinY के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है। |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | परिभाषित PinX और PinY के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है। |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | परिभाषित PinX, PinY, चौड़ाई और ऊँचाई के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है। |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | परिभाषित PinX और PinY के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है। |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | परिभाषित PinX और PinY के साथ पाठ जोड़ता है। |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | परिभाषित PinX और PinY के साथ पाठ जोड़ता है। |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | पूरा पृष्ठ के लिए शैली लागू करता है। |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | आकारों के बीच स्वचालित अंतराल |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | आईडी द्वारा परिभाषित आकार को z-क्रम में एक स्थिति आगे ले जाता है। |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | आईडी द्वारा परिभाषित आकार को z-क्रम के सामने ले जाता है। |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | पृष्ठ के विस्तार के संबंध में पृष्ठ के आकारों को केंद्रित करता है। आकारों को केंद्रित करने से उनकी आपस में स्थिति नहीं बदलती। |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | कनेक्टर के माध्यम से आकारों को जोड़ें। |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | कनेक्टर के माध्यम से आकारों को जोड़ें। |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | कनेक्टर के माध्यम से आकारों को जोड़ें। |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | कनेक्टर इंडेक्स के माध्यम से आकारों को जोड़ें। |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | कनेक्टर इंडेक्स के माध्यम से आकारों को जोड़ें। |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | बेज़ियर ड्रॉ करने की प्रक्रिया। बिंदुओं की लंबाई 3 या अधिक होनी चाहिए। |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | एकल रेखा ड्रॉ करने की प्रक्रिया। |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | रेखा ड्रॉ करने की प्रक्रिया। |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | रेखा ड्रॉ करने की प्रक्रिया। |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | ओवल ड्रॉ करने की प्रक्रिया। |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | पॉलीलाइन ड्रॉ करने की प्रक्रिया। |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | पॉलीलाइन बनाने की प्रक्रिया। |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | आयत बनाने की प्रक्रिया। |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | स्प्लाइन बनाने की प्रक्रिया। |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | कंटेनर बनाने की प्रक्रिया। |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | आकारों को चिपकाएँ |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | आकारों को चिपकाएँ। |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | कंटेनर में आकारों को चिपकाएँ |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | कनेक्शन नाम का उपयोग करके कंटेनर में आकारों को चिपकाएँ |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | कंटेनर में कनेक्शन आईडी द्वारा आकारों को चिपकाएँ |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | कनेक्टर के BeginX से आकार को चिपकाएँ |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | कनेक्टर के EndX से आकार को चिपकाएँ |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | पृष्ठ के लिए आकारों को व्यवस्थित करता है और/या कनेक्टरों को पुनः मार्गित करता है। |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | पृष्ठ को पृष्ठों में किसी अन्य स्थान पर ले जाता है। |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | आईडी द्वारा परिभाषित आकार को z-क्रम में एक स्थिति पीछे ले जाता है। |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | आईडी द्वारा परिभाषित आकार को z-क्रम के पीछे ले जाता है। |

### संबंधित देखें

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


