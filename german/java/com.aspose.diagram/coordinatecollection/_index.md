---
title: "CoordinateCollection"
second_title: "Aspose.Diagram for Java API-Referenz"
description: "Koordinatensammlung."
type: docs
weight: 107
url: /de/java/com.aspose.diagram/coordinatecollection/
---

**Inheritance:**
java.lang.Object, com.aspose.diagram.Collection
```
public class CoordinateCollection extends Collection<Coordinate>
```

Koordinatensammlung.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [add(T o)](#add-T-) |  |
| [add(ArcTo item)](#add-com.aspose.diagram.ArcTo-) | Füge das ArcTo-Objekt zur Sammlung hinzu. |
| [add(Coordinate item)](#add-com.aspose.diagram.Coordinate-) | Füge das Coordinate-Objekt zur Sammlung hinzu. |
| [add(Ellipse item)](#add-com.aspose.diagram.Ellipse-) | Füge das Ellipse-Objekt zur Sammlung hinzu. |
| [add(EllipticalArcTo item)](#add-com.aspose.diagram.EllipticalArcTo-) | Füge das EllipticalArcTo-Objekt zur Sammlung hinzu. |
| [add(InfiniteLine item)](#add-com.aspose.diagram.InfiniteLine-) | Füge das InfiniteLine-Objekt zur Sammlung hinzu. |
| [add(LineTo item)](#add-com.aspose.diagram.LineTo-) | Füge das LineTo-Objekt zur Sammlung hinzu. |
| [add(MoveTo item)](#add-com.aspose.diagram.MoveTo-) | Füge das MoveTo-Objekt zur Sammlung hinzu. |
| [add(NURBSTo item)](#add-com.aspose.diagram.NURBSTo-) | Füge das NURBSTo-Objekt zur Sammlung hinzu. |
| [add(PolylineTo item)](#add-com.aspose.diagram.PolylineTo-) | Füge das PolylineTo-Objekt zur Sammlung hinzu. |
| [add(RelCubBezTo item)](#add-com.aspose.diagram.RelCubBezTo-) | Füge das RelCubBezTo-Objekt zur Sammlung hinzu. |
| [add(RelEllipticalArcTo item)](#add-com.aspose.diagram.RelEllipticalArcTo-) | Füge das RelEllipticalArcTo-Objekt zur Sammlung hinzu. |
| [add(RelLineTo item)](#add-com.aspose.diagram.RelLineTo-) | Füge das RelLineTo-Objekt zur Sammlung hinzu. |
| [add(RelMoveTo item)](#add-com.aspose.diagram.RelMoveTo-) | Füge das RelMoveTo-Objekt zur Sammlung hinzu. |
| [add(RelQuadBezTo item)](#add-com.aspose.diagram.RelQuadBezTo-) | Füge das RelQuadBezTo-Objekt zur Sammlung hinzu. |
| [add(SplineKnot item)](#add-com.aspose.diagram.SplineKnot-) | Fügen Sie das SplineKnot-Objekt zur Sammlung hinzu. |
| [add(SplineStart item)](#add-com.aspose.diagram.SplineStart-) | Fügen Sie das SplineStart-Objekt zur Sammlung hinzu. |
| [clear()](#clear--) |  |
| [contains(Object o)](#contains-java.lang.Object-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getArcToCol()](#getArcToCol--) | Enthält die x‑ und y‑Koordinaten sowie die Krümmung eines Kreisbogens, die jeweils durch die Elemente X, Y und A dargestellt werden. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) |  |
| [getEllipseCol()](#getEllipseCol--) | Enthält Elemente, die die x- und y-Koordinaten des Mittelpunktes der Ellipse sowie zweier Punkte auf der Ellipse angeben. |
| [getEllipticalArcToCol()](#getEllipticalArcToCol--) | Enthält Elemente, die Informationen über einen elliptischen Bogen angeben. |
| [getInfiniteLineCol()](#getInfiniteLineCol--) | Enthält Elemente, die die x- und y-Koordinaten von zwei Punkten auf einer unendlichen Linie angeben. |
| [getInnerList()](#getInnerList--) |  |
| [getLineToCol()](#getLineToCol--) | Enthält die x- und y-Koordinaten des Endknotens eines geraden Liniensegments. |
| [getMoveToCol()](#getMoveToCol--) | Enthält die x- und y-Koordinaten des ersten Scheitelpunkts einer Form oder die x- und y-Koordinaten des ersten Scheitelpunkts nach einer Unterbrechung im Pfad. |
| [getNURBSToCol()](#getNURBSToCol--) | Enthält die x- und y-Koordinaten, die Position des vorletzten Knotens, die Position des letzten Gewichts, die Position des ersten Knotens, die Position des ersten Gewichts sowie die Formel für einen nicht-uniformen rationalen B-Spline (NURBS). |
| [getPolylineToCol()](#getPolylineToCol--) | Enthält die X‑ und Y‑Koordinaten des letzten Punktes einer Polylinie sowie eine Polylinien‑Formel. |
| [getRelCubBezToCol()](#getRelCubBezToCol--) | Enthält x- und y-Koordinaten für die Punkte eines RelCubBezTo. Koordinaten werden als relative Koordinaten angegeben. |
| [getRelEllipticalArcToCol()](#getRelEllipticalArcToCol--) | Enthält Elemente, die Informationen über einen elliptischen Bogen angeben. Koordinaten werden als relative Koordinaten angegeben. |
| [getRelLineToCol()](#getRelLineToCol--) | Enthält die x- und y-Koordinaten des Endknotens eines geraden Liniensegments. |
| [getRelMoveToCol()](#getRelMoveToCol--) | Enthält die x- und y-Koordinaten des ersten Scheitelpunkts einer Form oder die x- und y-Koordinaten des ersten Scheitelpunkts nach einem Pfadunterbruch. Koordinaten werden als relative Koordinaten angegeben. |
| [getRelQuadBezToCol()](#getRelQuadBezToCol--) | Enthält x- und y-Koordinaten für die Punkte eines RelQuadBezTo. Koordinaten werden als relative Koordinaten angegeben. |
| [getSplineKnotCol()](#getSplineKnotCol--) | Enthält x‑ und y‑Koordinaten für den Kontrollpunkt einer Spline und den Knoten einer Spline, dargestellt durch die Elemente X, Y bzw. A. |
| [getSplineStartCol()](#getSplineStartCol--) | Enthält x‑ und y‑Koordinaten für den zweiten Kontrollpunkt einer Spline, ihren zweiten Knoten, ihren ersten Knoten, den letzten Knoten und den Grad der Spline. |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) |  |
| [isExist(int index)](#isExist-int-) |  |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(ArcTo item)](#remove-com.aspose.diagram.ArcTo-) | Entfernen Sie das ArcTo-Objekt aus der Sammlung. |
| [remove(Coordinate item)](#remove-com.aspose.diagram.Coordinate-) | Entfernen Sie das Coordinate-Objekt aus der Sammlung. |
| [remove(Ellipse item)](#remove-com.aspose.diagram.Ellipse-) | Entfernen Sie das Ellipse-Objekt aus der Sammlung. |
| [remove(EllipticalArcTo item)](#remove-com.aspose.diagram.EllipticalArcTo-) | Entfernen Sie das EllipticalArcTo-Objekt aus der Sammlung. |
| [remove(InfiniteLine item)](#remove-com.aspose.diagram.InfiniteLine-) | Entfernen Sie das InfiniteLine-Objekt aus der Sammlung. |
| [remove(LineTo item)](#remove-com.aspose.diagram.LineTo-) | Entfernen Sie das LineTo-Objekt aus der Sammlung. |
| [remove(MoveTo item)](#remove-com.aspose.diagram.MoveTo-) | Entfernen Sie das MoveTo-Objekt aus der Sammlung. |
| [remove(NURBSTo item)](#remove-com.aspose.diagram.NURBSTo-) | Entfernen Sie das NURBSTo-Objekt aus der Sammlung. |
| [remove(PolylineTo item)](#remove-com.aspose.diagram.PolylineTo-) | Entfernen Sie das PolylineTo-Objekt aus der Sammlung. |
| [remove(RelCubBezTo item)](#remove-com.aspose.diagram.RelCubBezTo-) | Entfernen Sie das RelCubBezTo-Objekt aus der Sammlung. |
| [remove(RelEllipticalArcTo item)](#remove-com.aspose.diagram.RelEllipticalArcTo-) | Entfernen Sie das RelEllipticalArcTo-Objekt aus der Sammlung. |
| [remove(RelLineTo item)](#remove-com.aspose.diagram.RelLineTo-) | Entfernen Sie das RelLineTo-Objekt aus der Sammlung. |
| [remove(RelMoveTo item)](#remove-com.aspose.diagram.RelMoveTo-) | Entfernen Sie das RelMoveTo-Objekt aus der Sammlung. |
| [remove(RelQuadBezTo item)](#remove-com.aspose.diagram.RelQuadBezTo-) | Entfernen Sie das RelQuadBezTo-Objekt aus der Sammlung. |
| [remove(SplineKnot item)](#remove-com.aspose.diagram.SplineKnot-) | Entfernen Sie das SplineKnot-Objekt aus der Sammlung. |
| [remove(SplineStart item)](#remove-com.aspose.diagram.SplineStart-) | Entfernen Sie das SplineStart-Objekt aus der Sammlung. |
| [removeAt(int index)](#removeAt-int-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### add(T o) {#add-T-}
```
public int add(T o)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| o | T |  |

**Returns:**
int
### add(ArcTo item) {#add-com.aspose.diagram.ArcTo-}
```
public int add(ArcTo item)
```


Füge das ArcTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [ArcTo](../../com.aspose.diagram/arcto) |  |

**Returns:**
int -
### add(Coordinate item) {#add-com.aspose.diagram.Coordinate-}
```
public int add(Coordinate item)
```


Füge das Coordinate-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [Coordinate](../../com.aspose.diagram/coordinate) |  |

**Returns:**
int
### add(Ellipse item) {#add-com.aspose.diagram.Ellipse-}
```
public int add(Ellipse item)
```


Füge das Ellipse-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [Ellipse](../../com.aspose.diagram/ellipse) |  |

**Returns:**
int -
### add(EllipticalArcTo item) {#add-com.aspose.diagram.EllipticalArcTo-}
```
public int add(EllipticalArcTo item)
```


Füge das EllipticalArcTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) |  |

**Returns:**
int -
### add(InfiniteLine item) {#add-com.aspose.diagram.InfiniteLine-}
```
public int add(InfiniteLine item)
```


Füge das InfiniteLine-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [InfiniteLine](../../com.aspose.diagram/infiniteline) |  |

**Returns:**
int -
### add(LineTo item) {#add-com.aspose.diagram.LineTo-}
```
public int add(LineTo item)
```


Füge das LineTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [LineTo](../../com.aspose.diagram/lineto) |  |

**Returns:**
int -
### add(MoveTo item) {#add-com.aspose.diagram.MoveTo-}
```
public int add(MoveTo item)
```


Füge das MoveTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [MoveTo](../../com.aspose.diagram/moveto) |  |

**Returns:**
int -
### add(NURBSTo item) {#add-com.aspose.diagram.NURBSTo-}
```
public int add(NURBSTo item)
```


Füge das NURBSTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [NURBSTo](../../com.aspose.diagram/nurbsto) |  |

**Returns:**
int -
### add(PolylineTo item) {#add-com.aspose.diagram.PolylineTo-}
```
public int add(PolylineTo item)
```


Füge das PolylineTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [PolylineTo](../../com.aspose.diagram/polylineto) |  |

**Returns:**
int -
### add(RelCubBezTo item) {#add-com.aspose.diagram.RelCubBezTo-}
```
public int add(RelCubBezTo item)
```


Füge das RelCubBezTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [RelCubBezTo](../../com.aspose.diagram/relcubbezto) |  |

**Returns:**
int -
### add(RelEllipticalArcTo item) {#add-com.aspose.diagram.RelEllipticalArcTo-}
```
public int add(RelEllipticalArcTo item)
```


Füge das RelEllipticalArcTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [RelEllipticalArcTo](../../com.aspose.diagram/relellipticalarcto) |  |

**Returns:**
int -
### add(RelLineTo item) {#add-com.aspose.diagram.RelLineTo-}
```
public int add(RelLineTo item)
```


Füge das RelLineTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [RelLineTo](../../com.aspose.diagram/rellineto) |  |

**Returns:**
int -
### add(RelMoveTo item) {#add-com.aspose.diagram.RelMoveTo-}
```
public int add(RelMoveTo item)
```


Füge das RelMoveTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [RelMoveTo](../../com.aspose.diagram/relmoveto) |  |

**Returns:**
int -
### add(RelQuadBezTo item) {#add-com.aspose.diagram.RelQuadBezTo-}
```
public int add(RelQuadBezTo item)
```


Füge das RelQuadBezTo-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [RelQuadBezTo](../../com.aspose.diagram/relquadbezto) |  |

**Returns:**
int -
### add(SplineKnot item) {#add-com.aspose.diagram.SplineKnot-}
```
public int add(SplineKnot item)
```


Fügen Sie das SplineKnot-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [SplineKnot](../../com.aspose.diagram/splineknot) |  |

**Returns:**
int -
### add(SplineStart item) {#add-com.aspose.diagram.SplineStart-}
```
public int add(SplineStart item)
```


Fügen Sie das SplineStart-Objekt zur Sammlung hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [SplineStart](../../com.aspose.diagram/splinestart) |  |

**Returns:**
int -
### clear() {#clear--}
```
public void clear()
```




### contains(Object o) {#contains-java.lang.Object-}
```
public boolean contains(Object o)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public T get(int index)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Index | int |  |

**Returns:**
T
### getArcToCol() {#getArcToCol--}
```
public ArcToCollection getArcToCol()
```


Enthält die x‑ und y‑Koordinaten sowie die Krümmung eines Kreisbogens, die jeweils durch die Elemente X, Y und A dargestellt werden.

**Returns:**
[ArcToCollection](../../com.aspose.diagram/arctocollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCount() {#getCount--}
```
public int getCount()
```




**Returns:**
int
### getEllipseCol() {#getEllipseCol--}
```
public EllipseCollection getEllipseCol()
```


Enthält Elemente, die die x- und y-Koordinaten des Mittelpunktes der Ellipse sowie zweier Punkte auf der Ellipse angeben.

**Returns:**
[EllipseCollection](../../com.aspose.diagram/ellipsecollection)
### getEllipticalArcToCol() {#getEllipticalArcToCol--}
```
public EllipticalArcToCollection getEllipticalArcToCol()
```


Enthält Elemente, die Informationen über einen elliptischen Bogen angeben.

**Returns:**
[EllipticalArcToCollection](../../com.aspose.diagram/ellipticalarctocollection)
### getInfiniteLineCol() {#getInfiniteLineCol--}
```
public InfiniteLineCollection getInfiniteLineCol()
```


Enthält Elemente, die die x- und y-Koordinaten von zwei Punkten auf einer unendlichen Linie angeben. Die X- und Y-Elemente geben die x- und y-Koordinaten des ersten Punktes an, und die A- und B-Elemente geben die x- und y-Koordinaten des zweiten Punktes an.

**Returns:**
[InfiniteLineCollection](../../com.aspose.diagram/infinitelinecollection)
### getInnerList() {#getInnerList--}
```
public ArrayList<T> getInnerList()
```




**Returns:**
java.util.ArrayList<T>
### getLineToCol() {#getLineToCol--}
```
public LineToCollection getLineToCol()
```


Enthält x- und y-Koordinaten des Endknotens eines geraden Liniensegments. Diese Koordinaten sind in den X- bzw. Y-Elementen enthalten.

**Returns:**
[LineToCollection](../../com.aspose.diagram/linetocollection)
### getMoveToCol() {#getMoveToCol--}
```
public MoveToCollection getMoveToCol()
```


Enthält die x- und y-Koordinaten des ersten Scheitelpunkts einer Form oder die x- und y-Koordinaten des ersten Scheitelpunkts nach einer Unterbrechung im Pfad.

**Returns:**
[MoveToCollection](../../com.aspose.diagram/movetocollection)
### getNURBSToCol() {#getNURBSToCol--}
```
public NURBSToCollection getNURBSToCol()
```


Enthält die x- und y-Koordinaten, die Position des vorletzten Knotens, die Position des letzten Gewichts, die Position des ersten Knotens, die Position des ersten Gewichts und die Formel für einen nicht-uniformen rationalen B‑Spline (NURBS). Diese Informationen sind in den Elementen X, Y, A, B, C, D und E jeweils angegeben.

**Returns:**
[NURBSToCollection](../../com.aspose.diagram/nurbstocollection)
### getPolylineToCol() {#getPolylineToCol--}
```
public PolylineToCollection getPolylineToCol()
```


Enthält x- und y-Koordinaten des letzten Punktes einer Polylinie sowie eine Polylinien-Formel. Die Koordinaten werden in den X- und Y-Elementen angegeben, und die Formel wird im A-Element angegeben.

**Returns:**
[PolylineToCollection](../../com.aspose.diagram/polylinetocollection)
### getRelCubBezToCol() {#getRelCubBezToCol--}
```
public RelCubBezToCollection getRelCubBezToCol()
```


Enthält x- und y-Koordinaten für die Punkte eines RelCubBezTo. Koordinaten werden als relative Koordinaten angegeben.

**Returns:**
[RelCubBezToCollection](../../com.aspose.diagram/relcubbeztocollection)
### getRelEllipticalArcToCol() {#getRelEllipticalArcToCol--}
```
public RelEllipticalArcToCollection getRelEllipticalArcToCol()
```


Enthält Elemente, die Informationen über einen elliptischen Bogen angeben. Koordinaten werden als relative Koordinaten angegeben.

**Returns:**
[RelEllipticalArcToCollection](../../com.aspose.diagram/relellipticalarctocollection)
### getRelLineToCol() {#getRelLineToCol--}
```
public RelLineToCollection getRelLineToCol()
```


Enthält x- und y-Koordinaten des Endknotens eines geraden Liniensegments. Diese Koordinaten sind in den X- bzw. Y-Elementen enthalten. Koordinaten werden als relative Koordinaten angegeben.

**Returns:**
[RelLineToCollection](../../com.aspose.diagram/rellinetocollection)
### getRelMoveToCol() {#getRelMoveToCol--}
```
public RelMoveToCollection getRelMoveToCol()
```


Enthält die x- und y-Koordinaten des ersten Scheitelpunkts einer Form oder die x- und y-Koordinaten des ersten Scheitelpunkts nach einem Pfadunterbruch. Koordinaten werden als relative Koordinaten angegeben.

**Returns:**
[RelMoveToCollection](../../com.aspose.diagram/relmovetocollection)
### getRelQuadBezToCol() {#getRelQuadBezToCol--}
```
public RelQuadBezToCollection getRelQuadBezToCol()
```


Enthält x- und y-Koordinaten für die Punkte eines RelQuadBezTo. Koordinaten werden als relative Koordinaten angegeben.

**Returns:**
[RelQuadBezToCollection](../../com.aspose.diagram/relquadbeztocollection)
### getSplineKnotCol() {#getSplineKnotCol--}
```
public SplineKnotCollection getSplineKnotCol()
```


Enthält x‑ und y‑Koordinaten für den Kontrollpunkt einer Spline und den Knoten einer Spline, dargestellt durch die Elemente X, Y bzw. A.

**Returns:**
[SplineKnotCollection](../../com.aspose.diagram/splineknotcollection)
### getSplineStartCol() {#getSplineStartCol--}
```
public SplineStartCollection getSplineStartCol()
```


Enthält x- und y-Koordinaten für den zweiten Kontrollpunkt einer Spline, ihren zweiten Knoten, ihren ersten Knoten, den letzten Knoten und den Grad der Spline. Diese Informationen sind jeweils in den Elementen X, Y, A, B, C und D enthalten.

**Returns:**
[SplineStartCollection](../../com.aspose.diagram/splinestartcollection)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(Object o) {#indexOf-java.lang.Object-}
```
public int indexOf(Object o)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
int
### isExist(int index) {#isExist-int-}
```
public boolean isExist(int index)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Index | int |  |

**Returns:**
boolean
### iterator() {#iterator--}
```
public Iterator<T> iterator()
```




**Returns:**
java.util.Iterator<T>
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(ArcTo item) {#remove-com.aspose.diagram.ArcTo-}
```
public void remove(ArcTo item)
```


Entfernen Sie das ArcTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [ArcTo](../../com.aspose.diagram/arcto) |  |

### remove(Coordinate item) {#remove-com.aspose.diagram.Coordinate-}
```
public void remove(Coordinate item)
```


Entfernen Sie das Coordinate-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [Coordinate](../../com.aspose.diagram/coordinate) |  |

### remove(Ellipse item) {#remove-com.aspose.diagram.Ellipse-}
```
public void remove(Ellipse item)
```


Entfernen Sie das Ellipse-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [Ellipse](../../com.aspose.diagram/ellipse) |  |

### remove(EllipticalArcTo item) {#remove-com.aspose.diagram.EllipticalArcTo-}
```
public void remove(EllipticalArcTo item)
```


Entfernen Sie das EllipticalArcTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) |  |

### remove(InfiniteLine item) {#remove-com.aspose.diagram.InfiniteLine-}
```
public void remove(InfiniteLine item)
```


Entfernen Sie das InfiniteLine-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [InfiniteLine](../../com.aspose.diagram/infiniteline) |  |

### remove(LineTo item) {#remove-com.aspose.diagram.LineTo-}
```
public void remove(LineTo item)
```


Entfernen Sie das LineTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [LineTo](../../com.aspose.diagram/lineto) |  |

### remove(MoveTo item) {#remove-com.aspose.diagram.MoveTo-}
```
public void remove(MoveTo item)
```


Entfernen Sie das MoveTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [MoveTo](../../com.aspose.diagram/moveto) |  |

### remove(NURBSTo item) {#remove-com.aspose.diagram.NURBSTo-}
```
public void remove(NURBSTo item)
```


Entfernen Sie das NURBSTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [NURBSTo](../../com.aspose.diagram/nurbsto) |  |

### remove(PolylineTo item) {#remove-com.aspose.diagram.PolylineTo-}
```
public void remove(PolylineTo item)
```


Entfernen Sie das PolylineTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [PolylineTo](../../com.aspose.diagram/polylineto) |  |

### remove(RelCubBezTo item) {#remove-com.aspose.diagram.RelCubBezTo-}
```
public void remove(RelCubBezTo item)
```


Entfernen Sie das RelCubBezTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [RelCubBezTo](../../com.aspose.diagram/relcubbezto) |  |

### remove(RelEllipticalArcTo item) {#remove-com.aspose.diagram.RelEllipticalArcTo-}
```
public void remove(RelEllipticalArcTo item)
```


Entfernen Sie das RelEllipticalArcTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [RelEllipticalArcTo](../../com.aspose.diagram/relellipticalarcto) |  |

### remove(RelLineTo item) {#remove-com.aspose.diagram.RelLineTo-}
```
public void remove(RelLineTo item)
```


Entfernen Sie das RelLineTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [RelLineTo](../../com.aspose.diagram/rellineto) |  |

### remove(RelMoveTo item) {#remove-com.aspose.diagram.RelMoveTo-}
```
public void remove(RelMoveTo item)
```


Entfernen Sie das RelMoveTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [RelMoveTo](../../com.aspose.diagram/relmoveto) |  |

### remove(RelQuadBezTo item) {#remove-com.aspose.diagram.RelQuadBezTo-}
```
public void remove(RelQuadBezTo item)
```


Entfernen Sie das RelQuadBezTo-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [RelQuadBezTo](../../com.aspose.diagram/relquadbezto) |  |

### remove(SplineKnot item) {#remove-com.aspose.diagram.SplineKnot-}
```
public void remove(SplineKnot item)
```


Entfernen Sie das SplineKnot-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [SplineKnot](../../com.aspose.diagram/splineknot) |  |

### remove(SplineStart item) {#remove-com.aspose.diagram.SplineStart-}
```
public void remove(SplineStart item)
```


Entfernen Sie das SplineStart-Objekt aus der Sammlung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| item | [SplineStart](../../com.aspose.diagram/splinestart) |  |

### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Index | int |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

