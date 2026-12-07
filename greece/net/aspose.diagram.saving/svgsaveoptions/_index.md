---
title: "Κλάση SVGSaveOptions"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Κλάση Aspose.Diagram.Saving.SVGSaveOptions. Επιτρέπει τον καθορισμό πρόσθετων επιλογών κατά την απόδοση των σελίδων διαγράμματος σε SVG."
type: docs
url: /el/net/aspose.diagram.saving/svgsaveoptions/
---
## SVGSaveOptions class

Επιτρέπει τον καθορισμό πρόσθετων επιλογών κατά την απόδοση των σελίδων του διαγράμματος σε SVG.

```csharp
public class SVGSaveOptions : RenderingSaveOptions
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [SVGSaveOptions](svgsaveoptions/)() | Αρχικοποιεί ένα νέο στιγμιότυπο αυτής της κλάσης που μπορεί να χρησιμοποιηθεί για την αποθήκευση ενός εγγράφου στη μορφή [`XPS`](../../aspose.diagram/savefileformat/). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Λαμβάνει ή ορίζει την περιοχή των σχημάτων που θα αποθηκευτεί. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CustomImagePath](../../aspose.diagram.saving/svgsaveoptions/customimagepath/) { get; set; } | Η προσαρμοσμένη διαδρομή (URL) του χρήστη αποθηκεύεται στο παραγόμενο αρχείο svg για την εικόνα. Εάν δεν οριστεί από τον χρήστη, θα χρησιμοποιηθεί ο τρέχων φάκελος. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Όταν οι χαρακτήρες στο διάγραμμα είναι Unicode και δεν έχουν οριστεί με τη σωστή τιμή γραμματοσειράς ή η γραμματοσειρά δεν είναι εγκατεστημένη τοπικά, μπορεί να εμφανίζονται ως μπλοκ σε pdf, εικόνα ή XPS. Ορίστε το DefaultFont, όπως MingLiu ή MS Gothic, για να εμφανιστούν αυτοί οι χαρακτήρες. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Ρύθμιση για την απόδοση του μετααρχείου Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Καθορίζει αν θα γίνει μεγέθυνση της σελίδας. |
| [ExportElementAsRectTag](../../aspose.diagram.saving/svgsaveoptions/exportelementasrecttag/) { get; set; } | Καθορίζει αν χρειάζεται η εξαγωγή των στοιχείων ορθογωνίου ως ετικέτα rect ή όχι. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Ορίζει αν χρειάζεται εξαγωγή των σχημάτων οδηγού ή όχι. |
| [ExportHiddenPage](../../aspose.diagram.saving/svgsaveoptions/exporthiddenpage/) { get; set; } | Ορίζει αν χρειάζεται εξαγωγή της κρυφής σελίδας ή όχι. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Ορίζει αν χρειάζεται εξαγωγή των σχολίων. |
| [IsExportScaleInMatrix](../../aspose.diagram.saving/svgsaveoptions/isexportscaleinmatrix/) { get; set; } | Καθορίζει αν χρειάζεται η εξαγωγή της κλίμακας σε μήτρα ή όχι. |
| [IsSavingCustomLinePattern](../../aspose.diagram.saving/svgsaveoptions/issavingcustomlinepattern/) { get; set; } | Καθορίζει εάν αποθηκεύεται προσαρμοσμένο μοτίβο γραμμής. |
| [IsSavingImageSeparately](../../aspose.diagram.saving/svgsaveoptions/issavingimageseparately/) { get; set; } | Καθορίζει εάν η εικόνα αποθηκεύεται ξεχωριστά. |
| [PageIndex](../../aspose.diagram.saving/svgsaveoptions/pageindex/) { get; set; } | Αποκτά ή ορίζει τον δείκτη μηδενικής βάσης της σελίδας προς απόδοση. Η προεπιλογή είναι 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Λαμβάνει ή ορίζει το μέγεθος σελίδας για τις παραγόμενες εικόνες. Μπορεί να είναι [`PageSize`](../pagesize/) ή null. |
| [Quality](../../aspose.diagram.saving/svgsaveoptions/quality/) { get; set; } | Αποκτά ή ορίζει μια τιμή που καθορίζει την ποιότητα των παραγόμενων εικόνων, η οποία εφαρμόζεται μόνο όταν αποθηκεύονται σελίδες στη μορφή `Jpeg`. Η προεπιλεγμένη τιμή είναι 100. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Καθορίζει τη μορφή στην οποία θα αποθηκευτεί το έγγραφο εάν χρησιμοποιηθεί αυτό το αντικείμενο επιλογών αποθήκευσης. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Λαμβάνει ή ορίζει τα σχήματα προς απόδοση. Η προεπιλεγμένη καταμέτρηση είναι 0. |
| [SVGFitToViewPort](../../aspose.diagram.saving/svgsaveoptions/svgfittoviewport/) { get; set; } | Εάν αυτή η ιδιότητα είναι true, το παραγόμενο svg θα προσαρμοστεί στο παράθυρο προβολής. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Λαμβάνει ή ορίζει το callback προειδοποίησης. |

### Δείτε επίσης

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


