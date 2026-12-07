---
title: "Κλάση SaveOptions"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Aspose.Diagram.Saving.SaveOptions κλάση. Αυτή είναι μια αφηρημένη βασική κλάση για κλάσεις που επιτρέπουν στον χρήστη να καθορίσει πρόσθετες επιλογές κατά την αποθήκευση ενός διαγράμματος σε συγκεκριμένη μορφή."
type: docs
url: /el/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

Αυτή είναι μια αφηρημένη βασική κλάση για κλάσεις που επιτρέπουν στον χρήστη να καθορίζει πρόσθετες επιλογές κατά την αποθήκευση ενός διαγράμματος σε συγκεκριμένη μορφή.

```csharp
public abstract class SaveOptions
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Όταν οι χαρακτήρες στο διάγραμμα είναι Unicode και δεν έχουν οριστεί με τη σωστή τιμή γραμματοσειράς ή η γραμματοσειρά δεν είναι εγκατεστημένη τοπικά, μπορεί να εμφανίζονται ως μπλοκ σε pdf, εικόνα ή XPS. Ορίστε το DefaultFont, όπως MingLiu ή MS Gothic, για να εμφανιστούν αυτοί οι χαρακτήρες. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Καθορίζει τη μορφή στην οποία θα αποθηκευτεί το έγγραφο εάν χρησιμοποιηθεί αυτό το αντικείμενο επιλογών αποθήκευσης. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Λαμβάνει ή ορίζει το callback προειδοποίησης. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | Δημιουργεί ένα αντικείμενο επιλογών αποθήκευσης μιας κλάσης κατάλληλη για τη συγκεκριμένη μορφή αποθήκευσης. |

## Σχόλια

Μια παρουσία της κλάσης SaveOptions ή οποιασδήποτε παράγωγης κλάσης περνάει στις υπερφορτώσεις stream Save ή string Save, ώστε ο χρήστης να ορίσει προσαρμοσμένες επιλογές κατά την αποθήκευση ενός εγγράφου.

### Δείτε επίσης

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


