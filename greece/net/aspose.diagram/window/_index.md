---
title: "Class Window"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Aspose.Diagram.Window class. Αντιπροσωπεύει ένα ανοιχτό παράθυρο σε μια παρουσία του Microsoft Visio. Αυτό το στοιχείο περιέχει τις πληροφορίες που απαιτούνται για την ακριβή αναδημιουργία ενός παραθύρου διεπαφής χρήστη στον χώρο εργασίας της εφαρμογής όταν το αρχείο DatadiagramML ανοίγει αρχικά από το Visio."
type: docs
url: /el/net/aspose.diagram/window/
---
## Window class

Αναπαριστά ένα ανοιχτό παράθυρο σε μια παρουσία του Microsoft Visio. Αυτό το στοιχείο περιέχει τις πληροφορίες που απαιτούνται για την ακριβή αναδημιουργία ενός παραθύρου διεπαφής χρήστη στον χώρο εργασίας της εφαρμογής όταν το αρχείο DatadiagramML ανοίγει αρχικά από το Visio.

```csharp
public class Window
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Window](window/)() | Κατασκευαστής. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | Αναγνωριστικό (ID) του περιέκτη: Page, Sheet ή Master. Σχετικό και απαραίτητο μόνο εάν έχει καθοριστεί το ContainerType. |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | Μπορεί να είναι μία από τις ακόλουθες τιμές: Document, Page ή Master. Ισχύει μόνο όταν το WindowType ορίζεται ως Drawing ή Sheet. |
| [Document](../../aspose.diagram/window/document/) { get; set; } | Διαδρομή αρχείου του εγγράφου που εμφανίζεται σε αυτό το παράθυρο. Αυτό το χαρακτηριστικό είναι σχετικό για παράθυρα των οποίων το WindowType έχει οριστεί ως Stencil. |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | Καθορίζει εάν η λειτουργία δυναμικού πλέγματος είναι ενεργοποιημένη για ένα έγγραφο ή παράθυρο. |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | Καθορίζει τα αντικείμενα στα οποία κόλλονται τα σχήματα όταν η κόλληση είναι ενεργοποιημένη στο έγγραφο. |
| [ID](../../aspose.diagram/window/id/) { get; set; } | Το μοναδικό ID του στοιχείου μέσα στο γονικό του στοιχείο. |
| [Master](../../aspose.diagram/window/master/) { get; set; } | Αναγνωριστικό Master εάν αυτό το παράθυρο εμφανίζει ένα master. |
| [Page](../../aspose.diagram/window/page/) { get; set; } | Αναγνωριστικό Page εάν αυτό το παράθυρο εμφανίζει μια σελίδα. Σχετικό μόνο όταν το WindowType έχει οριστεί ως Drawing και το ContainerType ως Page. |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | Αναγνωριστικό του παραθύρου στο οποίο περιλαμβάνεται αυτό το stencil παράθυρο. Σχετικό μόνο όταν το WindowType έχει οριστεί ως Stencil. |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | Σημαία μόνο για ανάγνωση εάν αυτό το στένσιλ δεν είναι στένσιλ εγγράφου. |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | Αναγνωριστικό του φύλλου στο container. Σχετικό μόνο όταν το Container ορίζεται ως Sheet. |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | Καθορίζει αν τα σημεία σύνδεσης εμφανίζονται σε ένα παράθυρο. |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | Καθορίζει αν εμφανίζεται πλέγμα στο παράθυρο σχεδίασης. |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | Καθορίζει αν εμφανίζονται οδηγίες στο παράθυρο σχεδίασης. |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | Καθορίζει αν εμφανίζονται αλλαγές σελίδας σε ένα παράθυρο. |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | Καθορίζει αν εμφανίζονται χάρακες στο παράθυρο σχεδίασης. |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | Περιέχει μια συλλογή από στοιχεία SnapAngle. |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | Καθορίζει αν μια συγκεκριμένη ρύθμιση επέκτασης προσαρμογής είναι ενεργοποιημένη ή απενεργοποιημένη για το ενεργό παράθυρο. Η τιμή μπορεί να είναι το άθροισμα των τιμών στον παρακάτω πίνακα. |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | Καθορίζει τα αντικείμενα στα οποία προσαρμόζονται τα σχήματα όταν η προσαρμογή είναι ενεργή στο παράθυρο. Η τιμή μπορεί να είναι άθροισμα των τιμών στον παρακάτω πίνακα. |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | Καθορίζει την ομάδα των συγχωνευμένων παραθύρων στένσιλ των οποίων το παράθυρο είναι μέλος. Αυτό το χαρακτηριστικό είναι σχετικό μόνο για στοιχεία Window των οποίων το χαρακτηριστικό WindowType είναι Stencil, και μόνο εάν το παράθυρο στένσιλ αποτελεί μέρος μιας συγχωνευμένης ομάδας παραθύρων στένσιλ. Όλα τα παράθυρα στένσιλ που ανήκουν στην ίδια συγχωνευμένη ομάδα έχουν την ίδια τιμή στοιχείου StencilGroup. |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | Περιέχει έναν ακέραιο που καθορίζει τη σχετική θέση ενός στένσιλ μέσα σε μια ομάδα σε ένα παράθυρο. |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | Καθορίζει το πλάτος του ελέγχου καρτέλας σελίδας ενός παραθύρου σχεδίασης (ως κλάσμα του συνολικού πλάτους του παραθύρου σχεδίασης). |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | Προαιρετικό double. |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | Προαιρετικό double. |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | Προαιρετικό double. |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | Ύψος του ορθογωνίου του παραθύρου. |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | Αριστερή συντεταγμένη του ορθογωνίου του παραθύρου. |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | Αυτό το χαρακτηριστικό μπορεί να είναι άθροισμα των παρακάτω τιμών. |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | Άνω συντεταγμένη του ορθογωνίου του παραθύρου. |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | Μια απαριθμημένη τιμή που μπορεί να είναι μία από τις παρακάτω: Drawing, Sheet, Stencil ή Icon. Ένα στοιχείο Window με WindowType='Stencil' πρέπει να εμφανίζεται μετά το γονικό του παράθυρο σχεδίασης (WindowType='Drawing') και πριν από οποιαδήποτε άλλα στοιχεία παραθύρων σχεδίασης. |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | Πλάτος του ορθογωνίου του παραθύρου. |

### Δείτε επίσης

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


