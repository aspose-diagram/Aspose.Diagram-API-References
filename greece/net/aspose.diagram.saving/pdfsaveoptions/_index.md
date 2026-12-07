---
title: "Κλάση PdfSaveOptions"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Κλάση Aspose.Diagram.Saving.PdfSaveOptions. Επιτρέπει τον καθορισμό πρόσθετων επιλογών κατά την απόδοση σελίδων διαγράμματος σε PDF"
type: docs
url: /el/net/aspose.diagram.saving/pdfsaveoptions/
---
## PdfSaveOptions class

Επιτρέπει τον καθορισμό πρόσθετων επιλογών κατά την απόδοση των σελίδων του διαγράμματος σε PDF.

```csharp
public class PdfSaveOptions : RenderingSaveOptions
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/)() | Αρχικοποιεί ένα νέο στιγμιότυπο αυτής της κλάσης που μπορεί να χρησιμοποιηθεί για την αποθήκευση ενός εγγράφου στη μορφή [`Pdf`](../../aspose.diagram/savefileformat/). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Λαμβάνει ή ορίζει την περιοχή των σχημάτων που θα αποθηκευτεί. |
| [Bookmark](../../aspose.diagram.saving/pdfsaveoptions/bookmark/) { get; set; } | Λαμβάνει και ορίζει το αντικείμενο [`PdfBookmarkEntry`](../pdfbookmarkentry/). |
| [Compliance](../../aspose.diagram.saving/pdfsaveoptions/compliance/) { get; set; } | Επιθυμητό επίπεδο συμμόρφωσης για το παραγόμενο έγγραφο PDF. Η προεπιλογή είναι Pdf15. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Όταν οι χαρακτήρες στο διάγραμμα είναι Unicode και δεν έχουν οριστεί με τη σωστή τιμή γραμματοσειράς ή η γραμματοσειρά δεν είναι εγκατεστημένη τοπικά, μπορεί να εμφανίζονται ως μπλοκ σε pdf, εικόνα ή XPS. Ορίστε το DefaultFont, όπως MingLiu ή MS Gothic, για να εμφανιστούν αυτοί οι χαρακτήρες. |
| [DigitalSignatureDetails](../../aspose.diagram.saving/pdfsaveoptions/digitalsignaturedetails/) { get; set; } | Λαμβάνει ή ορίζει λεπτομέρειες ψηφιακής υπογραφής. Εάν δεν οριστεί, δεν θα γίνει υπογραφή. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Ρύθμιση για την απόδοση του μετααρχείου Emf. |
| [EncryptionDetails](../../aspose.diagram.saving/pdfsaveoptions/encryptiondetails/) { get; set; } | Λαμβάνει ή ορίζει λεπτομέρειες κρυπτογράφησης. Εάν δεν οριστεί, δεν θα γίνει κρυπτογράφηση. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Καθορίζει αν θα γίνει μεγέθυνση της σελίδας. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Ορίζει αν χρειάζεται εξαγωγή των σχημάτων οδηγού ή όχι. |
| [ExportHiddenPage](../../aspose.diagram.saving/pdfsaveoptions/exporthiddenpage/) { get; set; } | Ορίζει αν χρειάζεται εξαγωγή της κρυφής σελίδας ή όχι. |
| [HorizontalResolution](../../aspose.diagram.saving/pdfsaveoptions/horizontalresolution/) { get; set; } | Λαμβάνει ή ορίζει την οριζόντια ανάλυση για τις παραγόμενες εικόνες, σε κουκκίδες ανά ίντσα. Εφαρμόζεται η μέθοδος δημιουργίας εικόνας εκτός από εικόνες μορφής Emf. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Ορίζει αν χρειάζεται εξαγωγή των σχολίων. |
| [JpegQuality](../../aspose.diagram.saving/pdfsaveoptions/jpegquality/) { get; set; } | Καθορίζει την ποιότητα της συμπίεσης JPEG για εικόνες (εάν χρησιμοποιείται συμπίεση JPEG). Η προεπιλογή είναι 95. |
| [PageCount](../../aspose.diagram.saving/pdfsaveoptions/pagecount/) { get; set; } | Λαμβάνει ή ορίζει τον αριθμό σελίδων που θα αποδοθούν σε PDF. Η προεπιλογή είναι MaxValue, που σημαίνει ότι όλες οι σελίδες του διαγράμματος θα αποδοθούν. |
| [PageIndex](../../aspose.diagram.saving/pdfsaveoptions/pageindex/) { get; set; } | Λαμβάνει ή ορίζει τον δείκτη 0‑βάσης της πρώτης σελίδας που θα αποδοθεί. Η προεπιλογή είναι 0. |
| [PageSavingCallback](../../aspose.diagram.saving/pdfsaveoptions/pagesavingcallback/) { get; set; } | Έλεγχος/Ένδειξη προόδου της διαδικασίας αποθήκευσης σελίδας. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Λαμβάνει ή ορίζει το μέγεθος σελίδας για τις παραγόμενες εικόνες. Μπορεί να είναι [`PageSize`](../pagesize/) ή null. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/pdfsaveoptions/saveforegroundpagesonly/) { get; set; } | Καθορίζει εάν όλες οι σελίδες θα αποθηκευτούν ως εικόνα ή μόνο το προσκήνιο. |
| override [SaveFormat](../../aspose.diagram.saving/pdfsaveoptions/saveformat/) { get; set; } | Καθορίζει τη μορφή στην οποία θα αποθηκευτούν οι αποδιδόμενες σελίδες διαγράμματος εάν χρησιμοποιηθεί αυτό το αντικείμενο επιλογών αποθήκευσης. Μπορεί να είναι μόνο [`PDF`](../../aspose.diagram/savefileformat/). |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Λαμβάνει ή ορίζει τα σχήματα προς απόδοση. Η προεπιλεγμένη καταμέτρηση είναι 0. |
| [SplitMultiPages](../../aspose.diagram.saving/pdfsaveoptions/splitmultipages/) { get; set; } | Ορίζει εάν το διάγραμμα θα χωριστεί σε πολλαπλές σελίδες σύμφωνα με τη ρύθμιση της σελίδας. |
| [TextCompression](../../aspose.diagram.saving/pdfsaveoptions/textcompression/) { get; set; } | Καθορίζει τον τύπο συμπίεσης που θα χρησιμοποιηθεί για όλες τις ροές περιεχομένου εκτός από τις εικόνες. Η προεπιλογή είναι Flate. |
| [VerticalResolution](../../aspose.diagram.saving/pdfsaveoptions/verticalresolution/) { get; set; } | Λαμβάνει ή ορίζει την κάθετη ανάλυση για τις παραγόμενες εικόνες, σε κουκκίδες ανά ίντσα. Εφαρμόζεται στη μέθοδο δημιουργίας εικόνας εκτός από την εικόνα μορφής Emf. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Λαμβάνει ή ορίζει το callback προειδοποίησης. |

### Δείτε επίσης

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


