---
title: "Κλάση License"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Aspose.Diagram.License κλάση. Παρέχει μεθόδους για την αδειοδότηση του στοιχείου."
type: docs
url: /el/net/aspose.diagram/license/
---
## License class

Παρέχει μεθόδους για την αδειοδότηση του στοιχείου.

```csharp
public class License
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [License](license/)() | Αρχικοποιεί ένα νέο αντικείμενο αυτής της κλάσης. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [SetLicense](../../aspose.diagram/license/setlicense/#setlicense)(Stream) | Δίνει άδεια στο στοιχείο. |
| [SetLicense](../../aspose.diagram/license/setlicense/#setlicense_1)(string) | Δίνει άδεια στο στοιχείο. |

## Παραδείγματα

Σε αυτό το παράδειγμα, θα γίνει προσπάθεια να βρεθεί ένα αρχείο άδειας με όνομα MyLicense.lic στον φάκελο που περιέχει το στοιχείο, στον φάκελο που περιέχει το καλούντα σύνολο, στον φάκελο του κύριου συνόλου και, τέλος, στους ενσωματωμένους πόρους του καλούντα συνόλου.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

το αρχείο component jar:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Δείτε επίσης

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


