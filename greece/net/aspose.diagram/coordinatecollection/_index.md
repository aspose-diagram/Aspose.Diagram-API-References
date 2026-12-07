---
title: "Κλάση CoordinateCollection"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Aspose.Diagram.CoordinateCollection κλάση. Συλλογή συντεταγμένων"
type: docs
url: /el/net/aspose.diagram/coordinatecollection/
---
## CoordinateCollection class

Συλλογή Coordinate.

```csharp
public class CoordinateCollection : Collection<Coordinate>
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [ArcToCol](../../aspose.diagram/coordinatecollection/arctocol/) { get; } | Περιέχει τις συντεταγμένες x και y και την καμπυλότητα ενός κυκλικού τόξου που αντιπροσωπεύονται αντίστοιχα από τα στοιχεία X, Y και A. |
| [Capacity](../../aspose.diagram/collection-1/capacity/) { get; set; } |  |
| [Count](../../aspose.diagram/collection-1/count/) { get; } |  |
| [EllipseCol](../../aspose.diagram/coordinatecollection/ellipsecol/) { get; } | Περιέχει στοιχεία που καθορίζουν τις συντεταγμένες x και y του κεντρικού σημείου της έλλειψης και δύο σημείων στην έλλειψη. |
| [EllipticalArcToCol](../../aspose.diagram/coordinatecollection/ellipticalarctocol/) { get; } | Περιέχει στοιχεία που καθορίζουν πληροφορίες για ένα ελλειπτικό τόξο. |
| [InfiniteLineCol](../../aspose.diagram/coordinatecollection/infinitelinecol/) { get; } | Περιέχει στοιχεία που καθορίζουν τις συντεταγμένες x και y δύο σημείων σε μια άπειρη γραμμή. Τα στοιχεία X και Y καθορίζουν τις συντεταγμένες x και y του πρώτου σημείου, ενώ τα στοιχεία A και B καθορίζουν τις συντεταγμένες x και y του δεύτερου σημείου. |
| [Item](../../aspose.diagram/collection-1/item/) { get; set; } |  |
| [LineToCol](../../aspose.diagram/coordinatecollection/linetocol/) { get; } | Περιέχει τις συντεταγμένες x και y του τελικού κορυφαίου σημείου ενός ευθύγραμμου τμήματος. Αυτές οι συντεταγμένες περιλαμβάνονται στα στοιχεία X και Y, αντίστοιχα. |
| [MoveToCol](../../aspose.diagram/coordinatecollection/movetocol/) { get; } | Περιέχει τις συντεταγμένες x και y της πρώτης κορυφής ενός σχήματος, ή περιέχει τις συντεταγμένες x και y της πρώτης κορυφής μετά από μια διακοπή σε μια διαδρομή. |
| [NURBSToCol](../../aspose.diagram/coordinatecollection/nurbstocol/) { get; } | Περιέχει τις συντεταγμένες x και y, τη θέση του προτελευταίου κόμπου, τη θέση του τελευταίου βάρους, τη θέση του πρώτου κόμπου, τη θέση του πρώτου βάρους και τον τύπο για μια μη ομοιόμορφη ρη rational B-spline (NURBS). Αυτές οι πληροφορίες καθορίζονται στα στοιχεία X, Y, A, B, C, D και E, αντίστοιχα. |
| [PolylineToCol](../../aspose.diagram/coordinatecollection/polylinetocol/) { get; } | Περιέχει τις συντεταγμένες x και y του τελευταίου σημείου μιας πολυγραμμής και έναν τύπο πολυγραμμής. Οι συντεταγμένες καθορίζονται στα στοιχεία X και Y, ενώ ο τύπος καθορίζεται στο στοιχείο A. |
| [RelCubBezToCol](../../aspose.diagram/coordinatecollection/relcubbeztocol/) { get; } | Περιέχει συντεταγμένες x και y για τα σημεία ενός RelCubBezTo. Οι συντεταγμένες καθορίζονται ως σχετικές. |
| [RelEllipticalArcToCol](../../aspose.diagram/coordinatecollection/relellipticalarctocol/) { get; } | Περιέχει στοιχεία που καθορίζουν πληροφορίες για ένα ελλειπτικό τόξο. Οι συντεταγμένες καθορίζονται ως σχετικές συντεταγμένες. |
| [RelLineToCol](../../aspose.diagram/coordinatecollection/rellinetocol/) { get; } | Περιέχει τις συντεταγμένες x και y της τελικής κορυφής ενός ευθύγραμμου τμήματος. Αυτές οι συντεταγμένες περιέχονται στα στοιχεία X και Y, αντίστοιχα. Οι συντεταγμένες καθορίζονται ως σχετικές συντεταγμένες. |
| [RelMoveToCol](../../aspose.diagram/coordinatecollection/relmovetocol/) { get; } | Περιέχει τις συντεταγμένες x και y της πρώτης κορυφής ενός σχήματος, ή περιέχει τις συντεταγμένες x και y της πρώτης κορυφής μετά από μια διακοπή σε μια διαδρομή. Οι συντεταγμένες καθορίζονται ως σχετικές συντεταγμένες. |
| [RelQuadBezToCol](../../aspose.diagram/coordinatecollection/relquadbeztocol/) { get; } | Περιέχει συντεταγμένες x και y για τα σημεία ενός RelQuadBezTo. Οι συντεταγμένες καθορίζονται ως σχετικές. |
| [SplineKnotCol](../../aspose.diagram/coordinatecollection/splineknotcol/) { get; } | Περιέχει συντεταγμένες x και y για το σημείο ελέγχου μιας καμπύλης spline και για έναν κόμβο spline, που αντιπροσωπεύονται από τα στοιχεία X, Y και A, αντίστοιχα. |
| [SplineStartCol](../../aspose.diagram/coordinatecollection/splinestartcol/) { get; } | Περιέχει συντεταγμένες x και y για το δεύτερο σημείο ελέγχου μιας spline, τον δεύτερο κόμβο της, τον πρώτο κόμβο, τον τελευταίο κόμβο και το βαθμό της spline. Αυτές οι πληροφορίες περιλαμβάνονται στα στοιχεία X, Y, A, B, C και D, αντίστοιχα. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Add](../../aspose.diagram/coordinatecollection/add/#add)(ArcTo) | Προσθέστε το αντικείμενο ArcTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_1)(Coordinate) | Προσθέστε το αντικείμενο Coordinate στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_2)(Ellipse) | Προσθέστε το αντικείμενο Ellipse στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_3)(EllipticalArcTo) | Προσθέστε το αντικείμενο EllipticalArcTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_4)(InfiniteLine) | Προσθέστε το αντικείμενο InfiniteLine στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_5)(LineTo) | Προσθέστε το αντικείμενο LineTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_6)(MoveTo) | Προσθέστε το αντικείμενο MoveTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_7)(NURBSTo) | Προσθέστε το αντικείμενο NURBSTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_8)(PolylineTo) | Προσθέστε το αντικείμενο PolylineTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_9)(RelCubBezTo) | Προσθέστε το αντικείμενο RelCubBezTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_10)(RelEllipticalArcTo) | Προσθέστε το αντικείμενο RelEllipticalArcTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_11)(RelLineTo) | Προσθέστε το αντικείμενο RelLineTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_12)(RelMoveTo) | Προσθέστε το αντικείμενο RelMoveTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_13)(RelQuadBezTo) | Προσθέστε το αντικείμενο RelQuadBezTo στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_14)(SplineKnot) | Προσθέστε το αντικείμενο SplineKnot στη συλλογή. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_15)(SplineStart) | Προσθέστε το αντικείμενο SplineStart στη συλλογή. |
| [BinarySearch](../../aspose.diagram/collection-1/binarysearch/)(Coordinate) |  |
| [BinarySearch](../../aspose.diagram/collection-1/binarysearch/)(Coordinate, IComparer&lt;Coordinate&gt;) |  |
| [BinarySearch](../../aspose.diagram/collection-1/binarysearch/)(int, int, Coordinate, IComparer&lt;Coordinate&gt;) |  |
| [Clear](../../aspose.diagram/collection-1/clear/)() |  |
| [Contains](../../aspose.diagram/collection-1/contains/)(Coordinate) |  |
| [CopyTo](../../aspose.diagram/collection-1/copyto/)(Coordinate[]) |  |
| [CopyTo](../../aspose.diagram/collection-1/copyto/)(Coordinate[], int) |  |
| [CopyTo](../../aspose.diagram/collection-1/copyto/)(int, Coordinate[], int, int) |  |
| [Exists](../../aspose.diagram/collection-1/exists/)(Predicate&lt;Coordinate&gt;) |  |
| [Find](../../aspose.diagram/collection-1/find/)(Predicate&lt;Coordinate&gt;) |  |
| [FindAll](../../aspose.diagram/collection-1/findall/)(Predicate&lt;Coordinate&gt;) |  |
| [FindIndex](../../aspose.diagram/collection-1/findindex/)(Predicate&lt;Coordinate&gt;) |  |
| [FindIndex](../../aspose.diagram/collection-1/findindex/)(int, Predicate&lt;Coordinate&gt;) |  |
| [FindIndex](../../aspose.diagram/collection-1/findindex/)(int, int, Predicate&lt;Coordinate&gt;) |  |
| [FindLast](../../aspose.diagram/collection-1/findlast/)(Predicate&lt;Coordinate&gt;) |  |
| [FindLastIndex](../../aspose.diagram/collection-1/findlastindex/)(Predicate&lt;Coordinate&gt;) |  |
| [FindLastIndex](../../aspose.diagram/collection-1/findlastindex/)(int, Predicate&lt;Coordinate&gt;) |  |
| [FindLastIndex](../../aspose.diagram/collection-1/findlastindex/)(int, int, Predicate&lt;Coordinate&gt;) |  |
| [GetEnumerator](../../aspose.diagram/collection-1/getenumerator/)() |  |
| [IndexOf](../../aspose.diagram/collection-1/indexof/)(Coordinate) |  |
| [IndexOf](../../aspose.diagram/collection-1/indexof/)(Coordinate, int) |  |
| [IndexOf](../../aspose.diagram/collection-1/indexof/)(Coordinate, int, int) |  |
| [LastIndexOf](../../aspose.diagram/collection-1/lastindexof/)(Coordinate) |  |
| [LastIndexOf](../../aspose.diagram/collection-1/lastindexof/)(Coordinate, int) |  |
| [LastIndexOf](../../aspose.diagram/collection-1/lastindexof/)(Coordinate, int, int) |  |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove)(ArcTo) | Αφαιρέστε το αντικείμενο ArcTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_1)(Coordinate) | Αφαιρέστε το αντικείμενο Coordinate από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_2)(Ellipse) | Αφαιρέστε το αντικείμενο Ellipse από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_3)(EllipticalArcTo) | Αφαιρέστε το αντικείμενο EllipticalArcTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_4)(InfiniteLine) | Αφαιρέστε το αντικείμενο InfiniteLine από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_5)(LineTo) | Αφαιρέστε το αντικείμενο LineTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_6)(MoveTo) | Αφαιρέστε το αντικείμενο MoveTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_7)(NURBSTo) | Αφαιρέστε το αντικείμενο NURBSTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_8)(PolylineTo) | Αφαιρέστε το αντικείμενο PolylineTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_9)(RelCubBezTo) | Αφαιρέστε το αντικείμενο RelCubBezTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_10)(RelEllipticalArcTo) | Αφαιρέστε το αντικείμενο RelEllipticalArcTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_11)(RelLineTo) | Αφαιρέστε το αντικείμενο RelLineTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_12)(RelMoveTo) | Αφαιρέστε το αντικείμενο RelMoveTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_13)(RelQuadBezTo) | Αφαιρέστε το αντικείμενο RelQuadBezTo από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_14)(SplineKnot) | Αφαιρέστε το αντικείμενο SplineKnot από τη συλλογή. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_15)(SplineStart) | Αφαιρέστε το αντικείμενο SplineStart από τη συλλογή. |
| [RemoveAt](../../aspose.diagram/collection-1/removeat/)(int) |  |

### Δείτε επίσης

* class [Collection&lt;T&gt;](../collection-1/)
* class [Coordinate](../coordinate/)
* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


