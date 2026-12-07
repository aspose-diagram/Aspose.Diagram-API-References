---
title: "Shape.GluedShapes"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Μέθοδος Shape. Επιστρέφει έναν πίνακα που περιέχει τα αναγνωριστικά των σχημάτων που είναι κολλημένα σε ένα σχήμα"
type: docs
url: /el/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

Επιστρέφει έναν πίνακα που περιέχει τα αναγνωριστικά των Shape που είναι κολλημένα σε ένα Shape.

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| flag | GluedShapesFlags | Η διαστατικότητα και η κατεύθυνση των σημείων σύνδεσης των σχημάτων που θα επιστραφούν. Δείτε τις Παρατηρήσεις για πιθανές τιμές[`GluedShapesFlags`](../../gluedshapesflags/) |
| categoryFilter | String | Φιλτράρει τον πίνακα των επιστρεφόμενων αναγνωριστικών σχήματος περιορίζοντάς τον στα αναγνωριστικά των σχημάτων που ταιριάζουν με το καθορισμένο categoryString. |
| otherShape | Shape | Προαιρετικό: επιπλέον σχήμα στο οποίο τα επιστρεφόμενα σχήματα πρέπει επίσης να είναι κολλημένα, μπορεί να είναι [`Shape`](../) ή null. |

### Τιμή Επιστροφής

IDs arrayInt64.

### Δείτε επίσης

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


