---
title: "Κλάση XPSSaveOptions"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Aspose.Diagram.Saving.XPSSaveOptions κλάση. Επιτρέπει τον καθορισμό πρόσθετων επιλογών κατά την απόδοση σελίδων διαγράμματος σε XPS"
type: docs
url: /el/net/aspose.diagram.saving/xpssaveoptions/
---
## XPSSaveOptions class

Επιτρέπει τον καθορισμό πρόσθετων επιλογών κατά την απόδοση των σελίδων διαγράμματος σε XPS.

```csharp
public class XPSSaveOptions : SaveOptions
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [XPSSaveOptions](xpssaveoptions/)() | Αρχικοποιεί ένα νέο στιγμιότυπο αυτής της κλάσης που μπορεί να χρησιμοποιηθεί για την αποθήκευση ενός εγγράφου στη μορφή [`XPS`](../../aspose.diagram/savefileformat/). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Όταν οι χαρακτήρες στο διάγραμμα είναι Unicode και δεν έχουν οριστεί με τη σωστή τιμή γραμματοσειράς ή η γραμματοσειρά δεν είναι εγκατεστημένη τοπικά, μπορεί να εμφανίζονται ως μπλοκ σε pdf, εικόνα ή XPS. Ορίστε το DefaultFont, όπως MingLiu ή MS Gothic, για να εμφανιστούν αυτοί οι χαρακτήρες. |
| [ExportHiddenPage](../../aspose.diagram.saving/xpssaveoptions/exporthiddenpage/) { get; set; } | Ορίζει αν χρειάζεται εξαγωγή της κρυφής σελίδας ή όχι. |
| [PageCount](../../aspose.diagram.saving/xpssaveoptions/pagecount/) { get; set; } | Λαμβάνει ή ορίζει τον αριθμό των σελίδων που θα αποδοθούν σε XPS. Η προεπιλογή είναι MaxValue, που σημαίνει ότι όλες οι σελίδες του διαγράμματος θα αποδοθούν. |
| [PageIndex](../../aspose.diagram.saving/xpssaveoptions/pageindex/) { get; set; } | Λαμβάνει ή ορίζει τον δείκτη 0‑βάσης της πρώτης σελίδας που θα αποδοθεί. Η προεπιλογή είναι 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xpssaveoptions/saveforegroundpagesonly/) { get; set; } | Καθορίζει εάν όλες οι σελίδες θα αποθηκευτούν ως εικόνα ή μόνο το προσκήνιο. |
| override [SaveFormat](../../aspose.diagram.saving/xpssaveoptions/saveformat/) { get; set; } | Καθορίζει τη μορφή στην οποία θα αποθηκευτούν οι αποδοθείσες σελίδες διαγράμματος εάν χρησιμοποιηθεί αυτό το αντικείμενο επιλογών αποθήκευσης. Μπορεί να είναι μόνο [`XPS`](../../aspose.diagram/savefileformat/). |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Λαμβάνει ή ορίζει το callback προειδοποίησης. |

### Δείτε επίσης

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


