---
title: "Κλάση HTMLSaveOptions"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Aspose.Diagram.Saving.HTMLSaveOptions κλάση. Επιτρέπει τον καθορισμό πρόσθετων επιλογών κατά την απόδοση σελίδων διαγράμματος σε HTML"
type: docs
url: /el/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

Επιτρέπει τον καθορισμό πρόσθετων επιλογών κατά την απόδοση των σελίδων του διαγράμματος σε HTML.

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | Αρχικοποιεί ένα νέο αντικείμενο αυτής της κλάσης που μπορεί να χρησιμοποιηθεί για την αποθήκευση ενός εγγράφου στη μορφή [`HTML`](../../aspose.diagram/savefileformat/) . |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Λαμβάνει ή ορίζει την περιοχή των σχημάτων που θα αποθηκευτεί. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Όταν οι χαρακτήρες στο διάγραμμα είναι Unicode και δεν έχουν οριστεί με τη σωστή τιμή γραμματοσειράς ή η γραμματοσειρά δεν είναι εγκατεστημένη τοπικά, μπορεί να εμφανίζονται ως μπλοκ σε pdf, εικόνα ή XPS. Ορίστε το DefaultFont, όπως MingLiu ή MS Gothic, για να εμφανιστούν αυτοί οι χαρακτήρες. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Ρύθμιση για την απόδοση του μετααρχείου Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Καθορίζει αν θα γίνει μεγέθυνση της σελίδας. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Ορίζει αν χρειάζεται εξαγωγή των σχημάτων οδηγού ή όχι. |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | Ορίζει αν χρειάζεται εξαγωγή της κρυφής σελίδας ή όχι. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Ορίζει αν χρειάζεται εξαγωγή των σχολίων. |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | Λαμβάνει ή ορίζει τον αριθμό των σελίδων που θα αποδοθούν σε HTML. Η προεπιλογή είναι MaxValue, που σημαίνει ότι όλες οι σελίδες του διαγράμματος θα αποδοθούν. |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | Λαμβάνει ή ορίζει τον δείκτη 0‑βάσης της πρώτης σελίδας που θα αποδοθεί. Η προεπιλογή είναι 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Λαμβάνει ή ορίζει το μέγεθος σελίδας για τις παραγόμενες εικόνες. Μπορεί να είναι [`PageSize`](../pagesize/) ή null. |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | Λαμβάνει ή ορίζει την ανάλυση για το παραγόμενο html, σε κουκκίδες ανά ίντσα. |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | Υποδεικνύει αν θα αποθηκευτεί το html ως ένα μόνο αρχείο. Η προεπιλεγμένη τιμή είναι false. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | Καθορίζει εάν όλες οι σελίδες θα αποθηκευτούν ως εικόνα ή μόνο το προσκήνιο. |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | Καθορίζει τη μορφή στην οποία θα αποθηκευτούν οι αποδομένες σελίδες διαγράμματος εάν χρησιμοποιηθεί αυτό το αντικείμενο επιλογών αποθήκευσης. Μπορεί να είναι μόνο [`HTML`](../../aspose.diagram/savefileformat/). |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | Ορίζει εάν χρειάζεται η εξαγωγή του τίτλου ή όχι. |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | Καθορίζει εάν η γραμμή εργαλείων αποθήκευσης είναι ενεργή. Η προεπιλεγμένη τιμή είναι true. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Λαμβάνει ή ορίζει τα σχήματα προς απόδοση. Η προεπιλεγμένη καταμέτρηση είναι 0. |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | Λαμβάνει ή ορίζει το IStreamProvider για την εξαγωγή αντικειμένων. |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | Λαμβάνει ή ορίζει τον τίτλο του διαγράμματος για απόδοση σε HTML. Εάν ο Title είναι null, θα χρησιμοποιηθεί το Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/) ως Τίτλος. Εάν το Diagram.DocumentProperties.Title είναι null ή κενό, θα χρησιμοποιηθεί το όνομα αρχείου του Diagram ως Τίτλος. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Λαμβάνει ή ορίζει το callback προειδοποίησης. |

### Δείτε επίσης

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


