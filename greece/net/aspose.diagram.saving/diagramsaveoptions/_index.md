---
title: "Κλάση DiagramSaveOptions"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Aspose.Diagram.Saving.DiagramSaveOptions κλάση. Μπορεί να χρησιμοποιηθεί για τον καθορισμό πρόσθετων επιλογών κατά την αποθήκευση ενός διαγράμματος σε μορφή Visio VDXVSX."
type: docs
url: /el/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

Μπορεί να χρησιμοποιηθεί για τον καθορισμό πρόσθετων επιλογών κατά την αποθήκευση ενός διαγράμματος σε μορφή Visio (VDX\VSX).

```csharp
public class DiagramSaveOptions : SaveOptions
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | Αρχικοποιεί ένα νέο αντικείμενο αυτής της κλάσης που μπορεί να χρησιμοποιηθεί για την αποθήκευση ενός διαγράμματος σε μορφή VDX. |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | Αρχικοποιεί ένα νέο αντικείμενο αυτής της κλάσης που μπορεί να χρησιμοποιηθεί για την αποθήκευση ενός διαγράμματος σε μορφή VDX ή VSX. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | Ορίζει εάν χρειάζεται να μεγεθυνθεί η σελίδα ώστε να χωρέσει το περιεχόμενο του σχεδίου ή όχι. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Όταν οι χαρακτήρες στο διάγραμμα είναι Unicode και δεν έχουν οριστεί με τη σωστή τιμή γραμματοσειράς ή η γραμματοσειρά δεν είναι εγκατεστημένη τοπικά, μπορεί να εμφανίζονται ως μπλοκ σε pdf, εικόνα ή XPS. Ορίστε το DefaultFont, όπως MingLiu ή MS Gothic, για να εμφανιστούν αυτοί οι χαρακτήρες. |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | Καθορίζει τη μορφή στην οποία θα αποθηκευτεί το αποδιδόμενο διάγραμμα εάν χρησιμοποιηθεί αυτό το αντικείμενο επιλογών αποθήκευσης. Μπορεί να είναι [`VDX`](../../aspose.diagram/savefileformat/) ή [`VSX`](../../aspose.diagram/savefileformat/). |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Λαμβάνει ή ορίζει το callback προειδοποίησης. |

## Σχόλια

Προς το παρόν παρέχει μόνο την ιδιότητα SaveFormat, αλλά στο μέλλον θα προστεθούν και άλλες επιλογές.

### Δείτε επίσης

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


