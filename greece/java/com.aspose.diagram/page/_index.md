---
title: "Σελίδα"
second_title: "Aspose.Diagram για Java API Reference"
description: "Περιέχει στοιχεία που ορίζουν μια σελίδα στο έγγραφο."
type: docs
weight: 278
url: /el/java/com.aspose.diagram/page/
---

**Inheritance:**
java.lang.Object
```
public class Page
```

Περιέχει στοιχεία που ορίζουν μια σελίδα στο έγγραφο.
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [Page()](#Page--) | Κατασκευαστής. |
| [Page(int ID)](#Page-int-) | Κατασκευαστής. |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [addActiveXControl(int type, double pinX, double pinY, double width, double height)](#addActiveXControl-int-double-double-double-double-) | Δημιουργεί ένα Activex Control. |
| [addComment(Shape shape, String comment)](#addComment-com.aspose.diagram.Shape-java.lang.String-) | Προσθέτει σχόλιο σε ένα σχήμα. |
| [addComment(double pinX, double pinY, String comment)](#addComment-double-double-java.lang.String-) | Προσθέτει σχόλιο με καθορισμένα PinX και PinY. |
| [addComment(long shapeID, String comment)](#addComment-long-java.lang.String-) | Προσθέτει σχόλιο σε ένα σχήμα με το αναγνωριστικό του σχήματος. |
| [addShape(Shape newShape, String masterName)](#addShape-com.aspose.diagram.Shape-java.lang.String-) | Προσθέτει σχήμα που δημιουργήθηκε από το master σε συγκεκριμένη σελίδα. |
| [addShape(double pinX, double pinY, double width, double height, InputStream stream)](#addShape-double-double-double-double-java.io.InputStream-) |  |
| [addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream)](#addShape-double-double-double-double-java.io.InputStream-java.io.InputStream-) |  |
| [addShape(double pinX, double pinY, double width, double height, String masterName)](#addShape-double-double-double-double-java.lang.String-) | Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX,PinY,Width και Height. |
| [addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate)](#addShape-double-double-double-double-java.lang.String-boolean-) | Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX και PinY. |
| [addShape(double pinX, double pinY, String masterName)](#addShape-double-double-java.lang.String-) | Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX και PinY. |
| [addShape(double pinX, double pinY, String masterName, boolean isCalculate)](#addShape-double-double-java.lang.String-boolean-) | Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX και PinY. |
| [addText(double pinX, double pinY, double width, double height, String text)](#addText-double-double-double-double-java.lang.String-) | Προσθέτει κείμενο με καθορισμένα PinX και PinY. |
| [addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size)](#addText-double-double-double-double-java.lang.String-java.lang.String-java.lang.String-double-) | Προσθέτει κείμενο με καθορισμένα PinX και PinY. |
| [applyStyle(int textStyle, int lineStyle, int fillStyle)](#applyStyle-int-int-int-) | Εφαρμόζει στυλ για ολόκληρη τη σελίδα. |
| [autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options)](#autoSpaceShapes-com.aspose.diagram.ShapeCollection-com.aspose.diagram.AutoSpaceOptions-) | Αυτόματη απόσταση σχημάτων |
| [bringForward(long shapeId)](#bringForward-long-) | Μεταφέρει ένα σχήμα, ορισμένο με ID, μία θέση μπροστά στη σειρά z. |
| [bringToFront(long shapeId)](#bringToFront-long-) | Μεταφέρει ένα σχήμα, ορισμένο με ID, στο μπροστινό μέρος της σειράς z. |
| [centerDrawing()](#centerDrawing--) | Κεντράρει τα σχήματα της σελίδας σε σχέση με το μέγεθος της σελίδας. |
| [connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector)](#connectShapesViaConnector-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | Συνδέει σχήματα μέσω σύνδεσμου. |
| [connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId)](#connectShapesViaConnector-long-int-long-int-long-) | Συνδέει σχήματα μέσω σύνδεσμου. |
| [connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId)](#connectShapesViaConnector-long-java.lang.String-long-java.lang.String-long-) | Συνδέει σχήματα μέσω σύνδεσμου. |
| [connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector)](#connectShapesViaConnectorIndex-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | Συνδέει σχήματα μέσω δείκτη σύνδεσμου. |
| [connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId)](#connectShapesViaConnectorIndex-long-int-long-int-long-) | Συνδέει σχήματα μέσω δείκτη σύνδεσμου. |
| [copy(Page source)](#copy-com.aspose.diagram.Page-) |  |
| [dispose()](#dispose--) | Εκτελεί εργασίες ορισμένες από την εφαρμογή που σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων. |
| [drawEllipse(double pinX, double pinY, double width, double height)](#drawEllipse-double-double-double-double-) | Η διαδικασία σχεδίασης Έλλειψης. |
| [drawLine(double beginX, double beginY, double endX, double endY)](#drawLine-double-double-double-double-) | Η διαδικασία σχεδίασης μιας μοναδικής γραμμής. |
| [drawLine(double pinX, double pinY, double width, double height, double[] xyArray)](#drawLine-double-double-double-double-double---) | Η διαδικασία σχεδίασης γραμμής. |
| [drawOwal(double x1, double y1, double x2, double y2)](#drawOwal-double-double-double-double-) | Η διαδικασία σχεδίασης ωοειδούς. |
| [drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray)](#drawPolyline-double-double-double-double-double---) | Η διαδικασία σχεδίασης Πολυγραμμής. |
| [drawPolyline(double[] xyArray)](#drawPolyline-double---) | Η διαδικασία σχεδίασης Πολυγραμμής. |
| [drawRectangle(double x1, double y1, double x2, double y2)](#drawRectangle-double-double-double-double-) | Η διαδικασία σχεδίασης ορθογωνίου. |
| [drawRectangle(float pinX, float pinY, double width, double height)](#drawRectangle-float-float-double-double-) | Η διαδικασία σχεδίασης ορθογωνίου. |
| [dropContainer(Shape targetShape)](#dropContainer-com.aspose.diagram.Shape-) | Η διαδικασία δημιουργίας Container. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAssociatedPage()](#getAssociatedPage--) | Το ID της αρχικής σελίδας σχεδίασης που σημειώθηκε σε ξεχωριστές επικάλυψεις σημειώσεων από τους αξιολογητές του σχεδίου. |
| [getBackPage()](#getBackPage--) | Η σελίδα φόντου της σελίδας. |
| [getBackground()](#getBackground--) | Μία σημαία που υποδεικνύει αν η σελίδα είναι σελίδα φόντου. |
| [getClass()](#getClass--) |  |
| [getConnects()](#getConnects--) | Περιέχει ένα στοιχείο Connect για κάθε σύνδεση μεταξύ δύο σχημάτων σε ένα σχέδιο. |
| [getID()](#getID--) | Το μοναδικό ID του στοιχείου μέσα στο γονικό του στοιχείο. |
| [getName()](#getName--) | Το όνομα του στοιχείου. |
| [getNameU()](#getNameU--) | Το καθολικό όνομα του στοιχείου. |
| [getPageSheet()](#getPageSheet--) | Περιέχει στοιχεία που ορίζουν το φύλλο σελίδας για ένα στοιχείο Page ή Master. |
| [getPages()](#getPages--) | Συλλογή σελίδων. |
| [getReviewerID()](#getReviewerID--) | Το ID του αξιολογητή που σχετίζεται με την επικάλυψη σημειώσεων. |
| [getShapes()](#getShapes--) | Συλλογή σχημάτων. |
| [getViewCenterX()](#getViewCenterX--) | Τα ViewCenterX και ViewCenterY καθορίζουν ένα κεντρικό σημείο σε μια σελίδα που μια νέα προβολή (παράθυρο) υιοθετεί όταν ανοίγει αρχικά. |
| [getViewCenterY()](#getViewCenterY--) | Τα ViewCenterX και ViewCenterY καθορίζουν ένα κεντρικό σημείο σε μια σελίδα που μια νέα προβολή (παράθυρο) υιοθετεί όταν ανοίγει αρχικά. |
| [getViewScale()](#getViewScale--) | Ο προεπιλεγμένος συντελεστής μεγέθυνσης που χρησιμοποιείται όταν ανοίγεται μια νέα προβολή (παράθυρο) της σελίδας. |
| [glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId)](#glueShapeToConnectorBeginX-long-java.lang.String-long-) | Κολλήστε το σχήμα στο BeginX του Connector |
| [glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId)](#glueShapeToConnectorEndX-long-java.lang.String-long-) | Κολλήστε το σχήμα στο EndX του Connector |
| [glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo)](#glueShapes-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | Κολλήστε σχήματα. |
| [glueShapes(long shapeFromId, int placeTo, long shapeToId)](#glueShapes-long-int-long-) | Συνένωση σχημάτων |
| [glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId)](#glueShapesInContainer-long-int-int-long-) | Συνένωση σχημάτων σε δοχείο |
| [glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId)](#glueShapesInContainer-long-java.lang.String-java.lang.String-long-) | Συνένωση σχημάτων σε δοχείο χρησιμοποιώντας το όνομα σύνδεσης |
| [glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId)](#glueShapesInContainerByID-long-int-int-long-) | Συνένωση σχημάτων με ID σύνδεσης σε δοχείο |
| [hashCode()](#hashCode--) |  |
| [layout(LayoutOptions options)](#layout-com.aspose.diagram.LayoutOptions-) | Διατάσσει τα σχήματα και/ή επανακατευθύνει τους συνδέσμους για τη σελίδα. |
| [moveTo(int index)](#moveTo-int-) | Μετακινεί τη σελίδα σε άλλη θέση στις σελίδες. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [sendBackward(long shapeId)](#sendBackward-long-) | Μετακινεί ένα σχήμα, ορισμένο με ID, μία θέση πίσω στη σειρά z. |
| [sendToBack(long shapeId)](#sendToBack-long-) | Μετακινεί ένα σχήμα, ορισμένο με ID, στο τέλος της σειράς z. |
| [setAssociatedPage(Page value)](#setAssociatedPage-com.aspose.diagram.Page-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getAssociatedPage()](../../com.aspose.diagram/page\#getAssociatedPage--) |
| [setBackPage(Page value)](#setBackPage-com.aspose.diagram.Page-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getBackPage()](../../com.aspose.diagram/page\#getBackPage--) |
| [setBackground(int value)](#setBackground-int-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getBackground()](../../com.aspose.diagram/page\#getBackground--) |
| [setID(int value)](#setID-int-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getID()](../../com.aspose.diagram/page\#getID--) |
| [setName(String value)](#setName-java.lang.String-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getName()](../../com.aspose.diagram/page\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getNameU()](../../com.aspose.diagram/page\#getNameU--) |
| [setPages(PageCollection value)](#setPages-com.aspose.diagram.PageCollection-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getPages()](../../com.aspose.diagram/page\#getPages--) |
| [setPresetTheme(int value)](#setPresetTheme-int-) | Εφαρμόστε ένα προεπιλεγμένο θέμα σε αυτή τη σελίδα |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | Εφαρμόστε μια προεπιλεγμένη παραλλαγή quickstyle σε αυτή τη σελίδα |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | Εφαρμόστε μια προεπιλεγμένη παραλλαγή θέματος σε αυτή τη σελίδα |
| [setReviewerID(int value)](#setReviewerID-int-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getReviewerID()](../../com.aspose.diagram/page\#getReviewerID--) |
| [setViewCenterX(double value)](#setViewCenterX-double-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getViewCenterX()](../../com.aspose.diagram/page\#getViewCenterX--) |
| [setViewCenterY(double value)](#setViewCenterY-double-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getViewCenterY()](../../com.aspose.diagram/page\#getViewCenterY--) |
| [setViewScale(double value)](#setViewScale-double-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getViewScale()](../../com.aspose.diagram/page\#getViewScale--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Page() {#Page--}
```
public Page()
```


Κατασκευαστής.

### Page(int ID) {#Page-int-}
```
public Page(int ID)
```


Κατασκευαστής.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ID | int |  |

### addActiveXControl(int type, double pinX, double pinY, double width, double height) {#addActiveXControl-int-double-double-double-double-}
```
public long addActiveXControl(int type, double pinX, double pinY, double width, double height)
```


Δημιουργεί ένα Activex Control.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τύπος | int | Ο τύπος του ελέγχου. |
| pinX | double | Καθορίζει την x-συντεταγμένη του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| πλάτος | double | Καθορίζει το πλάτος του σχήματος σε ίντσες. |
| ύψος | double | Καθορίζει το ύψος του σχήματος σε ίντσες. |

**Returns:**
long -
### addComment(Shape shape, String comment) {#addComment-com.aspose.diagram.Shape-java.lang.String-}
```
public void addComment(Shape shape, String comment)
```


Προσθέτει σχόλιο σε ένα σχήμα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | Καθορίζει το σχήμα που προσθέτει το σχόλιο. |
| comment | java.lang.String | Συμβολοσειρά σχολίου. |

### addComment(double pinX, double pinY, String comment) {#addComment-double-double-java.lang.String-}
```
public void addComment(double pinX, double pinY, String comment)
```


Προσθέτει σχόλιο με καθορισμένα PinX και PinY.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double | Καθορίζει τη συντεταγμένη x του καρφίτσωματος του σχολίου (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του σχολίου (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| comment | java.lang.String | Συμβολοσειρά σχολίου. |

### addComment(long shapeID, String comment) {#addComment-long-java.lang.String-}
```
public void addComment(long shapeID, String comment)
```


Προσθέτει σχόλιο σε ένα σχήμα με το αναγνωριστικό του σχήματος.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeID | long | Το ID του σχήματος που προσθέτει το σχόλιο. |
| comment | java.lang.String | Συμβολοσειρά σχολίου. |

### addShape(Shape newShape, String masterName) {#addShape-com.aspose.diagram.Shape-java.lang.String-}
```
public long addShape(Shape newShape, String masterName)
```


Προσθέτει σχήμα που δημιουργήθηκε από το master σε συγκεκριμένη σελίδα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| newShape | [Shape](../../com.aspose.diagram/shape) | Νέο αντικείμενο σχήματος[Shape](../../com.aspose.diagram/shape). |
| masterName | java.lang.String | Όνομα του master. |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### addShape(double pinX, double pinY, double width, double height, InputStream stream) {#addShape-double-double-double-double-java.io.InputStream-}
```
public long addShape(double pinX, double pinY, double width, double height, InputStream stream)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double |  |
| pinY | double |  |
| πλάτος | double |  |
| ύψος | double |  |
| stream | java.io.InputStream |  |

**Returns:**
long
### addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream) {#addShape-double-double-double-double-java.io.InputStream-java.io.InputStream-}
```
public long addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double |  |
| pinY | double |  |
| πλάτος | double |  |
| ύψος | double |  |
| imageStream | java.io.InputStream |  |
| objectDataStream | java.io.InputStream |  |

**Returns:**
long
### addShape(double pinX, double pinY, double width, double height, String masterName) {#addShape-double-double-double-double-java.lang.String-}
```
public long addShape(double pinX, double pinY, double width, double height, String masterName)
```


Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX,PinY,Width και Height.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double | Καθορίζει την x-συντεταγμένη του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| πλάτος | double | Καθορίζει το πλάτος του σχήματος σε ίντσες. |
| ύψος | double | Καθορίζει το ύψος του σχήματος σε ίντσες. |
| masterName | java.lang.String | Όνομα του master. |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate) {#addShape-double-double-double-double-java.lang.String-boolean-}
```
public long addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate)
```


Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX και PinY.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double | Καθορίζει την x-συντεταγμένη του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| πλάτος | double | Καθορίζει το πλάτος του σχήματος σε ίντσες. |
| ύψος | double | Καθορίζει το ύψος του σχήματος σε ίντσες. |
| masterName | java.lang.String | Όνομα του master. |
| isCalculate | boolean | Είναι σχήμα υπολογισμού ή όχι. |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### addShape(double pinX, double pinY, String masterName) {#addShape-double-double-java.lang.String-}
```
public long addShape(double pinX, double pinY, String masterName)
```


Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX και PinY.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double | Καθορίζει την x-συντεταγμένη του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| masterName | java.lang.String | Όνομα του master. |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### addShape(double pinX, double pinY, String masterName, boolean isCalculate) {#addShape-double-double-java.lang.String-boolean-}
```
public long addShape(double pinX, double pinY, String masterName, boolean isCalculate)
```


Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX και PinY.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double | Καθορίζει την x-συντεταγμένη του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| masterName | java.lang.String | Όνομα του master. |
| isCalculate | boolean | Είναι σχήμα υπολογισμού ή όχι. |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### addText(double pinX, double pinY, double width, double height, String text) {#addText-double-double-double-double-java.lang.String-}
```
public Shape addText(double pinX, double pinY, double width, double height, String text)
```


Προσθέτει κείμενο με καθορισμένα PinX και PinY.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double | Καθορίζει τη συντεταγμένη x του καρφίτσωματος του κειμένου (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του κειμένου (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| πλάτος | double |  |
| ύψος | double |  |
| κείμενο | java.lang.String | Συμβολοσειρά κειμένου. |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - Returns a shape object that represents the new text object.
### addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size) {#addText-double-double-double-double-java.lang.String-java.lang.String-java.lang.String-double-}
```
public Shape addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size)
```


Προσθέτει κείμενο με καθορισμένα PinX και PinY.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double | Καθορίζει τη συντεταγμένη x του καρφίτσωματος του κειμένου (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του κειμένου (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| πλάτος | double | Καθορίζει το πλάτος του κειμένου. |
| ύψος | double | Καθορίζει το ύψος του κειμένου. |
| κείμενο | java.lang.String | Συμβολοσειρά κειμένου. |
| fontName | java.lang.String | όνομα γραμματοσειράς κειμένου. |
| fontColor | java.lang.String | χρώμα γραμματοσειράς κειμένου. |
| μέγεθος | double | μέγεθος γραμματοσειράς κειμένου. |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - Returns a shape object that represents the new text object.
### applyStyle(int textStyle, int lineStyle, int fillStyle) {#applyStyle-int-int-int-}
```
public void applyStyle(int textStyle, int lineStyle, int fillStyle)
```


Εφαρμόζει στυλ για ολόκληρη τη σελίδα. Η προεπιλεγμένη τιμή είναι -1.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| textStyle | int | αναγνωριστικό στυλ κειμένου. |
| lineStyle | int | αναγνωριστικό στυλ γραμμής. |
| fillStyle | int | αναγνωριστικό στυλ γεμίσματος. |

### autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options) {#autoSpaceShapes-com.aspose.diagram.ShapeCollection-com.aspose.diagram.AutoSpaceOptions-}
```
public void autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options)
```


Αυτόματη απόσταση σχημάτων

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapes | [ShapeCollection](../../com.aspose.diagram/shapecollection) | Καθορίζει ότι τα σχήματα θα είναι αυτόματα διαχωρισμένα. |
| options | [AutoSpaceOptions](../../com.aspose.diagram/autospaceoptions) |  |

### bringForward(long shapeId) {#bringForward-long-}
```
public void bringForward(long shapeId)
```


Μεταφέρει ένα σχήμα, ορισμένο με ID, μία θέση μπροστά στη σειρά z.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeId | long | Αναγνωριστικό του σχήματος.long |

### bringToFront(long shapeId) {#bringToFront-long-}
```
public void bringToFront(long shapeId)
```


Μεταφέρει ένα σχήμα, ορισμένο με ID, στο μπροστινό μέρος της σειράς z.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeId | long | Αναγνωριστικό του σχήματος.long |

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


Κεντράρει τα σχήματα μιας σελίδας σε σχέση με το μέγεθος της σελίδας. Η κεντράρισμα των σχημάτων δεν αλλάζει τη θέση τους μεταξύ τους.

### connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector) {#connectShapesViaConnector-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector)
```


Συνδέει σχήματα μέσω σύνδεσμου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | Το σχήμα όπου ξεκινά ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| placeFrom | int | Η θέση στο πρώτο σχήμα όπου θα συνδεθεί ο σύνδεσμος Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | Το σχήμα όπου τελειώνει ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| placeTo | int | Η θέση στο δεύτερο σχήμα όπου θα συνδεθεί ο σύνδεσμος Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| connector | [Shape](../../com.aspose.diagram/shape) | Το σχήμα με τύπο Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId) {#connectShapesViaConnector-long-int-long-int-long-}
```
public void connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId)
```


Συνδέει σχήματα μέσω σύνδεσμου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFromId | long | Το αναγνωριστικό του σχήματος όπου ξεκινά ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| placeFrom | int | Η θέση στο πρώτο σχήμα όπου θα συνδεθεί ο σύνδεσμος Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| shapeToId | long | Το αναγνωριστικό του σχήματος όπου τελειώνει ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| placeTo | int | Η θέση στο δεύτερο σχήμα όπου θα συνδεθεί ο σύνδεσμος Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| connectorId | long | Το αναγνωριστικό (ID) του σχήματος με τύπο Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId) {#connectShapesViaConnector-long-java.lang.String-long-java.lang.String-long-}
```
public void connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId)
```


Συνδέει σχήματα μέσω σύνδεσμου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFromId | long | Το αναγνωριστικό του σχήματος όπου ξεκινά ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| fromConnectionName | java.lang.String | Το όνομα σύνδεσης στο πρώτο σχήμα όπου θα συνδεθεί ο σύνδεσμος. |
| shapeToId | long | Το αναγνωριστικό του σχήματος όπου τελειώνει ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| toConnectionName | java.lang.String | Το όνομα σύνδεσης στο δεύτερο σχήμα όπου θα συνδεθεί ο σύνδεσμος. |
| connectorId | long | Το αναγνωριστικό (ID) του σχήματος με τύπο Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector) {#connectShapesViaConnectorIndex-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector)
```


Συνδέει σχήματα μέσω δείκτη σύνδεσμου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | Το σχήμα όπου ξεκινά ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| fromIndex | int | Ο δείκτης της σύνδεσης στο πρώτο σχήμα |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | Το σχήμα όπου τελειώνει ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| toIndex | int | Ο δείκτης της σύνδεσης στο δεύτερο σχήμα |
| connector | [Shape](../../com.aspose.diagram/shape) | Το σχήμα με τύπο Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId) {#connectShapesViaConnectorIndex-long-int-long-int-long-}
```
public void connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId)
```


Συνδέει σχήματα μέσω δείκτη σύνδεσμου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFromId | long | Το αναγνωριστικό του σχήματος όπου ξεκινά ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| fromIndex | int | Ο δείκτης της σύνδεσης στο πρώτο σχήμα |
| shapeToId | long | Το αναγνωριστικό του σχήματος όπου τελειώνει ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| toIndex | int | Ο δείκτης της σύνδεσης στο δεύτερο σχήμα |
| connectorId | long | Το αναγνωριστικό (ID) του σχήματος με τύπο Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### copy(Page source) {#copy-com.aspose.diagram.Page-}
```
public void copy(Page source)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| source | [Page](../../com.aspose.diagram/page) |  |

### dispose() {#dispose--}
```
public void dispose()
```


Εκτελεί εργασίες ορισμένες από την εφαρμογή που σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων.

### drawEllipse(double pinX, double pinY, double width, double height) {#drawEllipse-double-double-double-double-}
```
public long drawEllipse(double pinX, double pinY, double width, double height)
```


Η διαδικασία σχεδίασης Έλλειψης.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double | Καθορίζει την x-συντεταγμένη του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| πλάτος | double | Καθορίζει το πλάτος του σχήματος |
| ύψος | double | Καθορίζει το ύψος του σχήματος |

**Returns:**
long -
### drawLine(double beginX, double beginY, double endX, double endY) {#drawLine-double-double-double-double-}
```
public long drawLine(double beginX, double beginY, double endX, double endY)
```


Η διαδικασία σχεδίασης μιας μοναδικής γραμμής.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| beginX | double | Καθορίζει τη αρχική συντεταγμένη x της θέσης του σχήματος σε σχέση με τη σελίδα. |
| beginY | double | Καθορίζει τη αρχική συντεταγμένη y της θέσης του σχήματος σε σχέση με τη σελίδα. |
| endX | double | Καθορίζει τη τελική συντεταγμένη x της θέσης του σχήματος σε σχέση με τη σελίδα. |
| endY | double | Καθορίζει τη τελική συντεταγμένη y της θέσης του σχήματος σε σχέση με τη σελίδα. |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### drawLine(double pinX, double pinY, double width, double height, double[] xyArray) {#drawLine-double-double-double-double-double---}
```
public long drawLine(double pinX, double pinY, double width, double height, double[] xyArray)
```


Η διαδικασία σχεδίασης γραμμής.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double | Καθορίζει την x-συντεταγμένη του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| πλάτος | double | Καθορίζει το πλάτος του σχήματος |
| ύψος | double | Καθορίζει το ύψος του σχήματος |
| xyArray | double[] | Ένας πίνακας εναλλασσόμενων τιμών x και y που ορίζει σημεία στο νέο σχήμα |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### drawOwal(double x1, double y1, double x2, double y2) {#drawOwal-double-double-double-double-}
```
public long drawOwal(double x1, double y1, double x2, double y2)
```


Η διαδικασία σχεδίασης ωοειδούς.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| x1 | double | Καθορίζει τη συντεταγμένη x που αντιπροσωπεύει την κάτω αριστερή γωνία του ορθογωνίου |
| y1 | double | Καθορίζει τη συντεταγμένη y που αντιπροσωπεύει την κάτω αριστερή γωνία του ορθογωνίου |
| x2 | double | Καθορίζει τη συντεταγμένη x που αντιπροσωπεύει την πάνω δεξιά γωνία του ορθογωνίου |
| y2 | double | Καθορίζει τη συντεταγμένη y που αντιπροσωπεύει την πάνω δεξιά γωνία του ορθογωνίου |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray) {#drawPolyline-double-double-double-double-double---}
```
public long drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray)
```


Η διαδικασία σχεδίασης Πολυγραμμής.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | double | Καθορίζει την x-συντεταγμένη του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | double | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| πλάτος | double | Καθορίζει το πλάτος του σχήματος |
| ύψος | double | Καθορίζει το ύψος του σχήματος |
| xyArray | double[] | Ένας πίνακας εναλλασσόμενων τιμών x και y που ορίζει σημεία στο νέο σχήμα |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### drawPolyline(double[] xyArray) {#drawPolyline-double---}
```
public long drawPolyline(double[] xyArray)
```


Η διαδικασία σχεδίασης Πολυγραμμής.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| xyArray | double[] | Ένας πίνακας εναλλασσόμενων τιμών x και y που ορίζει σημεία στο νέο σχήμα |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### drawRectangle(double x1, double y1, double x2, double y2) {#drawRectangle-double-double-double-double-}
```
public long drawRectangle(double x1, double y1, double x2, double y2)
```


Η διαδικασία σχεδίασης ορθογωνίου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| x1 | double | Καθορίζει τη συντεταγμένη x που αντιπροσωπεύει την κάτω αριστερή γωνία του ορθογωνίου |
| y1 | double | Καθορίζει τη συντεταγμένη y που αντιπροσωπεύει την κάτω αριστερή γωνία του ορθογωνίου |
| x2 | double | Καθορίζει τη συντεταγμένη x που αντιπροσωπεύει την πάνω δεξιά γωνία του ορθογωνίου |
| y2 | double | Καθορίζει τη συντεταγμένη y που αντιπροσωπεύει την πάνω δεξιά γωνία του ορθογωνίου |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### drawRectangle(float pinX, float pinY, double width, double height) {#drawRectangle-float-float-double-double-}
```
public long drawRectangle(float pinX, float pinY, double width, double height)
```


Η διαδικασία σχεδίασης ορθογωνίου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| pinX | float | Καθορίζει την x-συντεταγμένη του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| pinY | float | Καθορίζει τη συντεταγμένη y του καρφίτσωματος του σχήματος (κέντρο περιστροφής) σε σχέση με τη σελίδα. |
| πλάτος | double | Καθορίζει το πλάτος του σχήματος |
| ύψος | double | Καθορίζει το ύψος του σχήματος |

**Returns:**
long - Το μοναδικό ID του σχήματος μέσα στη συλλογή σχημάτων στη συγκεκριμένη σελίδα.
### dropContainer(Shape targetShape) {#dropContainer-com.aspose.diagram.Shape-}
```
public Shape dropContainer(Shape targetShape)
```


Η διαδικασία δημιουργίας Container.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| targetShape | [Shape](../../com.aspose.diagram/shape) | σχήμα-στόχος |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - The shape within shapes collection on the specified page.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAssociatedPage() {#getAssociatedPage--}
```
public Page getAssociatedPage()
```


Το ID της αρχικής σελίδας σχεδίασης που σημειώθηκε σε ξεχωριστές επικάλυψεις σημειώσεων από τους αξιολογητές του σχεδίου.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getBackPage() {#getBackPage--}
```
public Page getBackPage()
```


Η σελίδα φόντου της σελίδας.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getBackground() {#getBackground--}
```
public int getBackground()
```


Μία σημαία που υποδεικνύει αν η σελίδα είναι σελίδα φόντου.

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


Περιέχει ένα στοιχείο Connect για κάθε σύνδεση μεταξύ δύο σχημάτων σε ένα σχέδιο.

**Returns:**
[ConnectCollection](../../com.aspose.diagram/connectcollection)
### getID() {#getID--}
```
public int getID()
```


Το μοναδικό ID του στοιχείου μέσα στο γονικό του στοιχείο.

**Returns:**
int
### getName() {#getName--}
```
public String getName()
```


Το όνομα του στοιχείου.

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


Το καθολικό όνομα του στοιχείου.

**Returns:**
java.lang.String
### getPageSheet() {#getPageSheet--}
```
public PageSheet getPageSheet()
```


Περιέχει στοιχεία που ορίζουν το φύλλο σελίδας για ένα στοιχείο Page ή Master.

**Returns:**
[PageSheet](../../com.aspose.diagram/pagesheet)
### getPages() {#getPages--}
```
public PageCollection getPages()
```


Συλλογή σελίδων.

**Returns:**
[PageCollection](../../com.aspose.diagram/pagecollection)
### getReviewerID() {#getReviewerID--}
```
public int getReviewerID()
```


Το ID του αξιολογητή που σχετίζεται με την επικάλυψη σημειώσεων.

**Returns:**
int
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Συλλογή σχημάτων.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getViewCenterX() {#getViewCenterX--}
```
public double getViewCenterX()
```


Τα ViewCenterX και ViewCenterY καθορίζουν ένα κεντρικό σημείο σε μια σελίδα που μια νέα προβολή (παράθυρο) υιοθετεί όταν ανοίγει αρχικά.

**Returns:**
double
### getViewCenterY() {#getViewCenterY--}
```
public double getViewCenterY()
```


Τα ViewCenterX και ViewCenterY καθορίζουν ένα κεντρικό σημείο σε μια σελίδα που μια νέα προβολή (παράθυρο) υιοθετεί όταν ανοίγει αρχικά.

**Returns:**
double
### getViewScale() {#getViewScale--}
```
public double getViewScale()
```


Ο προεπιλεγμένος συντελεστής μεγέθυνσης που χρησιμοποιείται όταν ανοίγεται μια νέα προβολή (παράθυρο) της σελίδας. Για παράδειγμα, 1 = 100%; 1.5 = 150%, κ.λπ.

**Returns:**
double
### glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId) {#glueShapeToConnectorBeginX-long-java.lang.String-long-}
```
public void glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId)
```


Κολλήστε το σχήμα στο BeginX του Connector

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFromId | long | Το αναγνωριστικό του σχήματος όπου ξεκινά ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| connectionName | java.lang.String | Το όνομα σύνδεσης στο σχήμα όπου θα συνδεθεί ο σύνδεσμος. |
| connectorId | long | Το αναγνωριστικό (ID) του σχήματος με τύπο Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId) {#glueShapeToConnectorEndX-long-java.lang.String-long-}
```
public void glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId)
```


Κολλήστε το σχήμα στο EndX του Connector

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeToId | long | Το αναγνωριστικό του σχήματος όπου τελειώνει ο σύνδεσμος [Shape](../../com.aspose.diagram/shape). |
| connectionName | java.lang.String | Το όνομα σύνδεσης στο δεύτερο σχήμα όπου θα συνδεθεί ο σύνδεσμος. |
| connectorId | long | Το αναγνωριστικό (ID) του σχήματος με τύπο Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo) {#glueShapes-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo)
```


Κολλήστε σχήματα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | Το σχήμα από το οποίο είναι κόλλα [Shape](../../com.aspose.diagram/shape). |
| placeTo | int | Η θέση στο πρώτο σχήμα όπου θα κολλήσει Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | Το σχήμα όπου θα κολλήσει το [Shape](../../com.aspose.diagram/shape). |

### glueShapes(long shapeFromId, int placeTo, long shapeToId) {#glueShapes-long-int-long-}
```
public void glueShapes(long shapeFromId, int placeTo, long shapeToId)
```


Συνένωση σχημάτων

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFromId | long | Το ID του σχήματος από το οποίο είναι κόλλα [Shape](../../com.aspose.diagram/shape). |
| placeTo | int | Η θέση στο πρώτο σχήμα όπου θα κολλήσει Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| shapeToId | long | Το ID του σχήματος όπου θα κολλήσει το [Shape](../../com.aspose.diagram/shape). |

### glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId) {#glueShapesInContainer-long-int-int-long-}
```
public void glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId)
```


Συνένωση σχημάτων σε δοχείο

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFromId | long | Το ID του σχήματος από το οποίο είναι κόλλα [Shape](../../com.aspose.diagram/shape). |
| shapeToBeginConnectionIndex | int | Η θέση στον πρώτο δείκτη σύνδεσης όπου θα κολλήσει. |
| shapeToEndConnectionIndex | int | Η θέση στον τελικό δείκτη σύνδεσης όπου θα κολλήσει. |
| shapeToId | long | Το ID του σχήματος όπου θα κολλήσει το [Shape](../../com.aspose.diagram/shape). |

### glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId) {#glueShapesInContainer-long-java.lang.String-java.lang.String-long-}
```
public void glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId)
```


Συνένωση σχημάτων σε δοχείο χρησιμοποιώντας το όνομα σύνδεσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFromId | long | Το ID του σχήματος από το οποίο είναι κόλλα [Shape](../../com.aspose.diagram/shape). |
| shapeToBeginConnectionName | java.lang.String | Η θέση στο πρώτο όνομα σύνδεσης όπου θα κολλήσει. |
| shapeToEndConnectionName | java.lang.String | Η θέση στο τελικό όνομα σύνδεσης όπου θα κολλήσει. |
| shapeToId | long | Το ID του σχήματος όπου θα κολλήσει το [Shape](../../com.aspose.diagram/shape). |

### glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId) {#glueShapesInContainerByID-long-int-int-long-}
```
public void glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId)
```


Συνένωση σχημάτων με ID σύνδεσης σε δοχείο

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeFromId | long | Το ID του σχήματος από το οποίο είναι κόλλα [Shape](../../com.aspose.diagram/shape). |
| shapeToBeginConnectionID | int | Η θέση στο πρώτο αναγνωριστικό σύνδεσης όπου θα κολλήσει. |
| shapeToEndConnectionID | int | Η θέση στο αναγνωριστικό της τελικής σύνδεσης όπου να κολλήσετε . |
| shapeToId | long | Το ID του σχήματος όπου θα κολλήσει το [Shape](../../com.aspose.diagram/shape). |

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


Διατάσσει τα σχήματα και/ή επανακατευθύνει τους συνδέσμους για τη σελίδα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| options | [LayoutOptions](../../com.aspose.diagram/layoutoptions) | Χρησιμοποιώντας το [LayoutOptions](../../com.aspose.diagram/layoutoptions) για να διαμορφώσετε τις επιλογές διάταξης. |

### moveTo(int index) {#moveTo-int-}
```
public void moveTo(int index)
```


Μετακινεί τη σελίδα σε άλλη θέση στις σελίδες.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| index | int | Δείκτης σελίδας προορισμού. |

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


Μετακινεί ένα σχήμα, ορισμένο με ID, μία θέση πίσω στη σειρά z.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeId | long | Αναγνωριστικό του σχήματος.long |

### sendToBack(long shapeId) {#sendToBack-long-}
```
public void sendToBack(long shapeId)
```


Μετακινεί ένα σχήμα, ορισμένο με ID, στο τέλος της σειράς z.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shapeId | long | Αναγνωριστικό του σχήματος.long |

### setAssociatedPage(Page value) {#setAssociatedPage-com.aspose.diagram.Page-}
```
public void setAssociatedPage(Page value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getAssociatedPage()](../../com.aspose.diagram/page\#getAssociatedPage--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setBackPage(Page value) {#setBackPage-com.aspose.diagram.Page-}
```
public void setBackPage(Page value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getBackPage()](../../com.aspose.diagram/page\#getBackPage--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setBackground(int value) {#setBackground-int-}
```
public void setBackground(int value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getBackground()](../../com.aspose.diagram/page\#getBackground--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getID()](../../com.aspose.diagram/page\#getID--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getName()](../../com.aspose.diagram/page\#getName--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getNameU()](../../com.aspose.diagram/page\#getNameU--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### setPages(PageCollection value) {#setPages-com.aspose.diagram.PageCollection-}
```
public void setPages(PageCollection value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getPages()](../../com.aspose.diagram/page\#getPages--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [PageCollection](../../com.aspose.diagram/pagecollection) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


Εφαρμόστε ένα προεπιλεγμένο θέμα σε αυτή τη σελίδα

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


Εφαρμόστε μια προεπιλεγμένη παραλλαγή quickstyle σε αυτή τη σελίδα

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


Εφαρμόστε μια προεπιλεγμένη παραλλαγή θέματος σε αυτή τη σελίδα

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setReviewerID(int value) {#setReviewerID-int-}
```
public void setReviewerID(int value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getReviewerID()](../../com.aspose.diagram/page\#getReviewerID--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setViewCenterX(double value) {#setViewCenterX-double-}
```
public void setViewCenterX(double value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getViewCenterX()](../../com.aspose.diagram/page\#getViewCenterX--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | double |  |

### setViewCenterY(double value) {#setViewCenterY-double-}
```
public void setViewCenterY(double value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getViewCenterY()](../../com.aspose.diagram/page\#getViewCenterY--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | double |  |

### setViewScale(double value) {#setViewScale-double-}
```
public void setViewScale(double value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getViewScale()](../../com.aspose.diagram/page\#getViewScale--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | double |  |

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
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

