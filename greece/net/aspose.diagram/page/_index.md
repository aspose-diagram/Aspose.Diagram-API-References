---
title: "Κλάση Page"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Η κλάση Aspose.Diagram.Page. Περιέχει στοιχεία που ορίζουν μια σελίδα στο έγγραφο"
type: docs
url: /el/net/aspose.diagram/page/
---
## Page class

Περιέχει στοιχεία που ορίζουν μια σελίδα στο έγγραφο.

```csharp
public class Page : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Page](page/#constructor)() | Κατασκευαστής. |
| [Page](page/#constructor_1)(int) | Κατασκευαστής. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | Το αναγνωριστικό (ID) της αρχικής σελίδας σχεδίου που σημειώθηκε σε ξεχωριστές επικάλυψεις σημειώσεων από τους αξιολογητές του σχεδίου. |
| [Background](../../aspose.diagram/page/background/) { get; set; } | Μία σημαία που υποδεικνύει αν η σελίδα είναι σελίδα φόντου. |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | Η σελίδα φόντου της σελίδας. |
| [Connects](../../aspose.diagram/page/connects/) { get; } | Περιέχει ένα στοιχείο Connect για κάθε σύνδεση μεταξύ δύο σχημάτων σε ένα σχέδιο. |
| [ID](../../aspose.diagram/page/id/) { get; set; } | Το μοναδικό ID του στοιχείου μέσα στο γονικό του στοιχείο. |
| [Name](../../aspose.diagram/page/name/) { get; set; } | Το όνομα του στοιχείου. |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | Το καθολικό όνομα του στοιχείου. |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Συλλογή Page. |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | Περιέχει στοιχεία που ορίζουν το φύλλο σελίδας για ένα στοιχείο Page ή Master. |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | Εφαρμόστε ένα προκαθορισμένο θέμα σε αυτή τη σελίδα |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | Εφαρμόστε μια προκαθορισμένη παραλλαγή θέματος γρήγορης μορφής σε αυτή τη σελίδα |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | Εφαρμόστε μια προεπιλεγμένη παραλλαγή θέματος σε αυτή τη σελίδα |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | Το ID του αξιολογητή που σχετίζεται με την επικάλυψη σήμανσης. |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | Συλλογή σχημάτων. |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | Τα ViewCenterX και ViewCenterY καθορίζουν ένα κεντρικό σημείο σε μια σελίδα που η νέα προβολή (παράθυρο) υποθέτει όταν ανοίγει αρχικά. |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | Τα ViewCenterX και ViewCenterY καθορίζουν ένα κεντρικό σημείο σε μια σελίδα που η νέα προβολή (παράθυρο) υποθέτει όταν ανοίγει αρχικά. |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | Ο προεπιλεγμένος συντελεστής μεγέθυνσης που χρησιμοποιείται όταν ανοίγεται μια νέα προβολή (παράθυρο) της σελίδας. Για παράδειγμα, 1 = 100 %; 1,5 = 150 %, κ.λπ. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | Δημιουργεί έναν έλεγχο Activex. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | Προσθέτει σχόλιο σε ένα σχήμα με το ID του σχήματος. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | Προσθέτει σχόλιο σε ένα σχήμα. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | Προσθέτει σχόλιο με καθορισμένα PinX και PinY. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | Προσθέτει σχήμα που δημιουργήθηκε από το master σε συγκεκριμένη σελίδα. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX και PinY. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX και PinY. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX, PinY, Width και Height. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX και PinY. |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | Προσθέτει κείμενο με καθορισμένα PinX και PinY. |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | Προσθέτει κείμενο με καθορισμένα PinX και PinY. |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | Εφαρμόζει στυλ για ολόκληρη τη σελίδα. |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | Αυτόματη απόσταση σχημάτων |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | Φέρνει ένα σχήμα, ορισμένο με ID, μία θέση μπροστά στη σειρά z. |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | Φέρνει ένα σχήμα, ορισμένο με ID, στην κορυφή της σειράς z. |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | Κεντράρει τα σχήματα μιας σελίδας σε σχέση με το μέγεθος της σελίδας. Η κεντράριση των σχημάτων δεν αλλάζει τη θέση τους μεταξύ τους. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | Συνδέει σχήματα μέσω σύνδεσμου. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | Συνδέει σχήματα μέσω σύνδεσμου. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | Συνδέει σχήματα μέσω σύνδεσμου. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | Συνδέει σχήματα μέσω δείκτη σύνδεσμου. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | Συνδέει σχήματα μέσω δείκτη σύνδεσμου. |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | Εκτελεί εργασίες που ορίζονται από την εφαρμογή και σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων. |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | Η διαδικασία σχεδίασης καμπύλης Bézier. Ο αριθμός των σημείων πρέπει να είναι ίσος ή μεγαλύτερος από 3. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | Η διαδικασία σχεδίασης μιας μόνο γραμμής. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | Η διαδικασία σχεδίασης γραμμής. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | Η διαδικασία σχεδίασης γραμμής. |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | Η διαδικασία σχεδίασης ωοειδούς. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | Η διαδικασία σχεδίασης πολυγραμμής. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | Η διαδικασία σχεδίασης πολυγραμμής. |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | Η διαδικασία σχεδίασης ορθογωνίου. |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | Η διαδικασία σχεδίασης σπλάιν. |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | Η διαδικασία δημιουργίας Container. |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | Συγκόλληση σχημάτων |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | Συγκόλληση σχημάτων. |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | Συγκόλληση σχημάτων σε container |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | Συγκόλληση σχημάτων σε container χρησιμοποιώντας το όνομα σύνδεσης |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | Συγκόλληση σχημάτων με το αναγνωριστικό σύνδεσης σε container |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | Συγκόλληση σχήματος στο BeginX του Connector |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | Συγκόλληση σχήματος στο EndX του Connector |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | Διατάσσει τα σχήματα και/ή επαναδρομολογεί τους συνδέσμους για τη σελίδα. |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | Μετακινεί τη σελίδα σε άλλη θέση στις σελίδες. |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | Μετακινεί ένα σχήμα, ορισμένο με ID, μία θέση πίσω στη σειρά z. |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | Μετακινεί ένα σχήμα, ορισμένο με ID, στο τέλος της σειράς z. |

### Δείτε επίσης

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


