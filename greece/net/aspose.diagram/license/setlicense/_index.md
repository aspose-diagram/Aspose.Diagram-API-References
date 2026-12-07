---
title: "License.SetLicense"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "License μέθοδος. Παρέχει άδεια στο στοιχείο"
type: docs
url: /el/net/aspose.diagram/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

Δίνει άδεια στο στοιχείο.

```csharp
public void SetLicense(string licenseName)
```

## Σχόλια

Προσπαθεί να βρει την άδεια στις ακόλουθες τοποθεσίες:

1. Ρητή διαδρομή.

2. Ο φάκελος της συναρμολόγησης του στοιχείου.

3. Ο φάκελος της συναρμολόγησης κλήσης του πελάτη.

4. Ο φάκελος της αρχικής συναρμολόγησης.

5. Ένας ενσωματωμένος πόρος στη συναρμολόγηση κλήσης του πελάτη.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. Ρητή διαδρομή.

2. Ένας ενσωματωμένος πόρος στη συναρμολόγηση κλήσης του πελάτη.

2. Ο φάκελος του αρχείου jar του στοιχείου.

## Παραδείγματα

Σε αυτό το παράδειγμα, θα γίνει προσπάθεια να βρεθεί ένα αρχείο άδειας με όνομα MyLicense.lic στον φάκελο που περιέχει το στοιχείο, στον φάκελο που περιέχει το καλούντα σύνολο, στον φάκελο του κύριου συνόλου και, τέλος, στους ενσωματωμένους πόρους του καλούντα συνόλου.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

το αρχείο component jar:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

Μπορεί να είναι πλήρες ή σύντομο όνομα αρχείου ή όνομα ενσωματωμένου πόρου. Χρησιμοποιήστε μια κενή συμβολοσειρά για να μεταβείτε σε λειτουργία αξιολόγησης.

### Δείτε επίσης

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)

---

## SetLicense(Stream) {#setlicense}

Δίνει άδεια στο στοιχείο.

```csharp
public void SetLicense(Stream stream)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ροή | Ροή | Μία ροή που περιέχει την άδεια. |

## Σχόλια

Χρησιμοποιήστε αυτή τη μέθοδο για να φορτώσετε μια άδεια από μια ροή.

## Παραδείγματα

```csharp
[C#]

License license = new License();
license.SetLicense(myStream);


[Visual Basic]

Dim license as License = new License
license.SetLicense(myStream)

License license = new License();
license.setLicense(myStream);
```

### Δείτε επίσης

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)


