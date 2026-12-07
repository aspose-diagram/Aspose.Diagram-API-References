---
title: "Κλάση Metered"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Aspose.Diagram.Metered class. Παρέχει μεθόδους για ορισμό του κλειδιού μετρητή"
type: docs
url: /el/net/aspose.diagram/metered/
---
## Metered class

Παρέχει μεθόδους για τον ορισμό του μετρημένου κλειδιού.

```csharp
public class Metered
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Metered](metered/)() | Αρχικοποιεί ένα νέο αντικείμενο αυτής της κλάσης. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [GetProductName](../../aspose.diagram/metered/getproductname/)() | Λαμβάνει το όνομα προϊόντος |
| [SetMeteredKey](../../aspose.diagram/metered/setmeteredkey/)(string, string) | Ορίζει το δημόσιο και ιδιωτικό κλειδί του μετρητή. Εάν αγοράσετε άδεια μετρητή, όταν ξεκινάτε την εφαρμογή, αυτό το API πρέπει να κληθεί· συνήθως, αυτό είναι αρκετό. Ωστόσο, εάν αποτυγχάνει συνεχώς η μεταφόρτωση των δεδομένων κατανάλωσης και υπερβεί τις 24 ώρες, η άδεια θα μετατραπεί σε κατάσταση αξιολόγησης· για να αποφύγετε αυτήν την περίπτωση, θα πρέπει να ελέγχετε τακτικά την κατάσταση της άδειας· εάν είναι σε κατάσταση αξιολόγησης, καλέστε ξανά αυτό το API. |
| static [GetConsumptionCredit](../../aspose.diagram/metered/getconsumptioncredit/)() | Λαμβάνει το πιστωτικό ποσό κατανάλωσης |
| static [GetConsumptionQuantity](../../aspose.diagram/metered/getconsumptionquantity/)() | Λαμβάνει το μέγεθος αρχείου κατανάλωσης |
| static [IsMeteredLicensed](../../aspose.diagram/metered/ismeteredlicensed/)() | Ελέγχει εάν το metered είναι αδειοδοτημένο |

## Παραδείγματα

Σε αυτό το παράδειγμα, θα γίνει προσπάθεια να οριστεί το δημόσιο και ιδιωτικό κλειδί του metered

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

το αρχείο component jar:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Δείτε επίσης

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


