---
title: "CoordinateCollection"
second_title: "Aspose.Diagram for Java API Reference"
description: "좌표 컬렉션."
type: docs
weight: 107
url: /ko/java/com.aspose.diagram/coordinatecollection/
---

**Inheritance:**
java.lang.Object, com.aspose.diagram.Collection
```
public class CoordinateCollection extends Collection<Coordinate>
```

좌표 컬렉션.
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [add(T o)](#add-T-) |  |
| [add(ArcTo item)](#add-com.aspose.diagram.ArcTo-) | Add the ArcTo object in the collection. |
| [add(Coordinate item)](#add-com.aspose.diagram.Coordinate-) | Add the Coordinate object in the collection. |
| [add(Ellipse item)](#add-com.aspose.diagram.Ellipse-) | Add the Ellipse object in the collection. |
| [add(EllipticalArcTo item)](#add-com.aspose.diagram.EllipticalArcTo-) | Add the EllipticalArcTo object in the collection. |
| [add(InfiniteLine item)](#add-com.aspose.diagram.InfiniteLine-) | Add the InfiniteLine object in the collection. |
| [add(LineTo item)](#add-com.aspose.diagram.LineTo-) | Add the LineTo object in the collection. |
| [add(MoveTo item)](#add-com.aspose.diagram.MoveTo-) | Add the MoveTo object in the collection. |
| [add(NURBSTo item)](#add-com.aspose.diagram.NURBSTo-) | Add the NURBSTo object in the collection. |
| [add(PolylineTo item)](#add-com.aspose.diagram.PolylineTo-) | Add the PolylineTo object in the collection. |
| [add(RelCubBezTo item)](#add-com.aspose.diagram.RelCubBezTo-) | Add the RelCubBezTo object in the collection. |
| [add(RelEllipticalArcTo item)](#add-com.aspose.diagram.RelEllipticalArcTo-) | Add the RelEllipticalArcTo object in the collection. |
| [add(RelLineTo item)](#add-com.aspose.diagram.RelLineTo-) | Add the RelLineTo object in the collection. |
| [add(RelMoveTo item)](#add-com.aspose.diagram.RelMoveTo-) | Add the RelMoveTo object in the collection. |
| [add(RelQuadBezTo item)](#add-com.aspose.diagram.RelQuadBezTo-) | Add the RelQuadBezTo object in the collection. |
| [add(SplineKnot item)](#add-com.aspose.diagram.SplineKnot-) | Add the SplineKnot object in the collection. |
| [add(SplineStart item)](#add-com.aspose.diagram.SplineStart-) | Add the SplineStart object in the collection. |
| [clear()](#clear--) |  |
| [contains(Object o)](#contains-java.lang.Object-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getArcToCol()](#getArcToCol--) | 각각 X, Y, A 요소로 표시되는 원호의 x 및 y 좌표와 활을 포함합니다. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) |  |
| [getEllipseCol()](#getEllipseCol--) | 타원의 중심점 및 타원 위의 두 점의 x 및 y 좌표를 지정하는 요소를 포함합니다. |
| [getEllipticalArcToCol()](#getEllipticalArcToCol--) | 타원 호에 대한 정보를 지정하는 요소를 포함합니다. |
| [getInfiniteLineCol()](#getInfiniteLineCol--) | 무한선상의 두 점에 대한 x 및 y 좌표를 지정하는 요소를 포함합니다. |
| [getInnerList()](#getInnerList--) |  |
| [getLineToCol()](#getLineToCol--) | 직선 세그먼트의 끝 정점에 대한 x 및 y 좌표를 포함합니다. |
| [getMoveToCol()](#getMoveToCol--) | 모양의 첫 번째 정점의 x 및 y 좌표를 포함하거나, 경로에서 끊어진 후 첫 번째 정점의 x 및 y 좌표를 포함합니다. |
| [getNURBSToCol()](#getNURBSToCol--) | x 및 y 좌표, 두 번째 마지막 매듭 위치, 마지막 가중치 위치, 첫 번째 매듭 위치, 첫 번째 가중치 위치 및 비균일 유리 B-스플라인(NURBS)의 수식을 포함합니다. |
| [getPolylineToCol()](#getPolylineToCol--) | 폴리라인의 마지막 점의 x 및 y 좌표와 폴리라인 수식을 포함합니다. |
| [getRelCubBezToCol()](#getRelCubBezToCol--) | Contains x- and y-coordinates for a RelCubBezTo's points.Coordinates are specified as relative coordinates. |
| [getRelEllipticalArcToCol()](#getRelEllipticalArcToCol--) | 타원형 호에 대한 정보를 지정하는 요소를 포함합니다. 좌표는 상대 좌표로 지정됩니다. |
| [getRelLineToCol()](#getRelLineToCol--) | 직선 세그먼트의 끝 정점에 대한 x 및 y 좌표를 포함합니다. |
| [getRelMoveToCol()](#getRelMoveToCol--) | 모양의 첫 번째 정점에 대한 x 및 y 좌표를 포함하거나, 경로에서 끊김 후 첫 번째 정점에 대한 x 및 y 좌표를 포함합니다. 좌표는 상대 좌표로 지정됩니다. |
| [getRelQuadBezToCol()](#getRelQuadBezToCol--) | Contains x- and y-coordinates for a RelQuadBezTo's points.Coordinates are specified as relative coordinates. |
| [getSplineKnotCol()](#getSplineKnotCol--) | 스플라인의 제어점 및 스플라인의 매듭에 대한 x 및 y 좌표를 포함하며, 각각 X, Y, A 요소로 표시됩니다. |
| [getSplineStartCol()](#getSplineStartCol--) | 스플라인의 두 번째 제어점, 두 번째 매듭, 첫 번째 매듭, 마지막 매듭 및 스플라인 차수에 대한 x 및 y 좌표를 포함합니다. |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) |  |
| [isExist(int index)](#isExist-int-) |  |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(ArcTo item)](#remove-com.aspose.diagram.ArcTo-) | Remove the ArcTo object from the collection. |
| [remove(Coordinate item)](#remove-com.aspose.diagram.Coordinate-) | Remove the Coordinate object from the collection. |
| [remove(Ellipse item)](#remove-com.aspose.diagram.Ellipse-) | Remove the Ellipse object from the collection. |
| [remove(EllipticalArcTo item)](#remove-com.aspose.diagram.EllipticalArcTo-) | Remove the EllipticalArcTo object from the collection. |
| [remove(InfiniteLine item)](#remove-com.aspose.diagram.InfiniteLine-) | Remove the InfiniteLine object from the collection. |
| [remove(LineTo item)](#remove-com.aspose.diagram.LineTo-) | Remove the LineTo object from the collection. |
| [remove(MoveTo item)](#remove-com.aspose.diagram.MoveTo-) | Remove the MoveTo object from the collection. |
| [remove(NURBSTo item)](#remove-com.aspose.diagram.NURBSTo-) | Remove the NURBSTo object from the collection. |
| [remove(PolylineTo item)](#remove-com.aspose.diagram.PolylineTo-) | Remove the PolylineTo object from the collection. |
| [remove(RelCubBezTo item)](#remove-com.aspose.diagram.RelCubBezTo-) | Remove the RelCubBezTo object from the collection. |
| [remove(RelEllipticalArcTo item)](#remove-com.aspose.diagram.RelEllipticalArcTo-) | Remove the RelEllipticalArcTo object from the collection. |
| [remove(RelLineTo item)](#remove-com.aspose.diagram.RelLineTo-) | Remove the RelLineTo object from the collection. |
| [remove(RelMoveTo item)](#remove-com.aspose.diagram.RelMoveTo-) | Remove the RelMoveTo object from the collection. |
| [remove(RelQuadBezTo item)](#remove-com.aspose.diagram.RelQuadBezTo-) | Remove the RelQuadBezTo object from the collection. |
| [remove(SplineKnot item)](#remove-com.aspose.diagram.SplineKnot-) | Remove the SplineKnot object from the collection. |
| [remove(SplineStart item)](#remove-com.aspose.diagram.SplineStart-) | Remove the SplineStart object from the collection. |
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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| o | T |  |

**Returns:**
int
### add(ArcTo item) {#add-com.aspose.diagram.ArcTo-}
```
public int add(ArcTo item)
```


Add the ArcTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [ArcTo](../../com.aspose.diagram/arcto) |  |

**Returns:**
int -
### add(Coordinate item) {#add-com.aspose.diagram.Coordinate-}
```
public int add(Coordinate item)
```


Add the Coordinate object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [Coordinate](../../com.aspose.diagram/coordinate) |  |

**Returns:**
int
### add(Ellipse item) {#add-com.aspose.diagram.Ellipse-}
```
public int add(Ellipse item)
```


Add the Ellipse object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [Ellipse](../../com.aspose.diagram/ellipse) |  |

**Returns:**
int -
### add(EllipticalArcTo item) {#add-com.aspose.diagram.EllipticalArcTo-}
```
public int add(EllipticalArcTo item)
```


Add the EllipticalArcTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) |  |

**Returns:**
int -
### add(InfiniteLine item) {#add-com.aspose.diagram.InfiniteLine-}
```
public int add(InfiniteLine item)
```


Add the InfiniteLine object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [InfiniteLine](../../com.aspose.diagram/infiniteline) |  |

**Returns:**
int -
### add(LineTo item) {#add-com.aspose.diagram.LineTo-}
```
public int add(LineTo item)
```


Add the LineTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [LineTo](../../com.aspose.diagram/lineto) |  |

**Returns:**
int -
### add(MoveTo item) {#add-com.aspose.diagram.MoveTo-}
```
public int add(MoveTo item)
```


Add the MoveTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [MoveTo](../../com.aspose.diagram/moveto) |  |

**Returns:**
int -
### add(NURBSTo item) {#add-com.aspose.diagram.NURBSTo-}
```
public int add(NURBSTo item)
```


Add the NURBSTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [NURBSTo](../../com.aspose.diagram/nurbsto) |  |

**Returns:**
int -
### add(PolylineTo item) {#add-com.aspose.diagram.PolylineTo-}
```
public int add(PolylineTo item)
```


Add the PolylineTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [PolylineTo](../../com.aspose.diagram/polylineto) |  |

**Returns:**
int -
### add(RelCubBezTo item) {#add-com.aspose.diagram.RelCubBezTo-}
```
public int add(RelCubBezTo item)
```


Add the RelCubBezTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [RelCubBezTo](../../com.aspose.diagram/relcubbezto) |  |

**Returns:**
int -
### add(RelEllipticalArcTo item) {#add-com.aspose.diagram.RelEllipticalArcTo-}
```
public int add(RelEllipticalArcTo item)
```


Add the RelEllipticalArcTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [RelEllipticalArcTo](../../com.aspose.diagram/relellipticalarcto) |  |

**Returns:**
int -
### add(RelLineTo item) {#add-com.aspose.diagram.RelLineTo-}
```
public int add(RelLineTo item)
```


Add the RelLineTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [RelLineTo](../../com.aspose.diagram/rellineto) |  |

**Returns:**
int -
### add(RelMoveTo item) {#add-com.aspose.diagram.RelMoveTo-}
```
public int add(RelMoveTo item)
```


Add the RelMoveTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [RelMoveTo](../../com.aspose.diagram/relmoveto) |  |

**Returns:**
int -
### add(RelQuadBezTo item) {#add-com.aspose.diagram.RelQuadBezTo-}
```
public int add(RelQuadBezTo item)
```


Add the RelQuadBezTo object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [RelQuadBezTo](../../com.aspose.diagram/relquadbezto) |  |

**Returns:**
int -
### add(SplineKnot item) {#add-com.aspose.diagram.SplineKnot-}
```
public int add(SplineKnot item)
```


Add the SplineKnot object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [SplineKnot](../../com.aspose.diagram/splineknot) |  |

**Returns:**
int -
### add(SplineStart item) {#add-com.aspose.diagram.SplineStart-}
```
public int add(SplineStart item)
```


Add the SplineStart object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public T get(int index)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 인덱스 | int |  |

**Returns:**
T
### getArcToCol() {#getArcToCol--}
```
public ArcToCollection getArcToCol()
```


각각 X, Y, A 요소로 표시되는 원호의 x 및 y 좌표와 활을 포함합니다.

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


타원의 중심점 및 타원 위의 두 점의 x 및 y 좌표를 지정하는 요소를 포함합니다.

**Returns:**
[EllipseCollection](../../com.aspose.diagram/ellipsecollection)
### getEllipticalArcToCol() {#getEllipticalArcToCol--}
```
public EllipticalArcToCollection getEllipticalArcToCol()
```


타원 호에 대한 정보를 지정하는 요소를 포함합니다.

**Returns:**
[EllipticalArcToCollection](../../com.aspose.diagram/ellipticalarctocollection)
### getInfiniteLineCol() {#getInfiniteLineCol--}
```
public InfiniteLineCollection getInfiniteLineCol()
```


Contains elements specifying the x- and y-coordinates of two points on an infinite line. The X and Y elements specify the x- and y-coordinates of the first point, and the A and B elements specify the x- and y-coordinates of the second point.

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


Contains x- and y-coordinates of the ending vertex of a straight line segment. These coordinates are contained in the X and Y elements, respectively.

**Returns:**
[LineToCollection](../../com.aspose.diagram/linetocollection)
### getMoveToCol() {#getMoveToCol--}
```
public MoveToCollection getMoveToCol()
```


모양의 첫 번째 정점의 x 및 y 좌표를 포함하거나, 경로에서 끊어진 후 첫 번째 정점의 x 및 y 좌표를 포함합니다.

**Returns:**
[MoveToCollection](../../com.aspose.diagram/movetocollection)
### getNURBSToCol() {#getNURBSToCol--}
```
public NURBSToCollection getNURBSToCol()
```


Contains the x- and y-coordinates, position of the second to last knot, position of the last weight, position of the first knot, position of the first weight, and the formula for a nonuniform rational B-spline (NURBS). This information is specified in the X, Y, A, B, C, D, and E elements, respectively.

**Returns:**
[NURBSToCollection](../../com.aspose.diagram/nurbstocollection)
### getPolylineToCol() {#getPolylineToCol--}
```
public PolylineToCollection getPolylineToCol()
```


Contains x- and y-coordinates of the last point of a polyline and a polyline formula. The coordinates are specified in the X and Y elements, and the formula is specified in the A element.

**Returns:**
[PolylineToCollection](../../com.aspose.diagram/polylinetocollection)
### getRelCubBezToCol() {#getRelCubBezToCol--}
```
public RelCubBezToCollection getRelCubBezToCol()
```


Contains x- and y-coordinates for a RelCubBezTo's points.Coordinates are specified as relative coordinates.

**Returns:**
[RelCubBezToCollection](../../com.aspose.diagram/relcubbeztocollection)
### getRelEllipticalArcToCol() {#getRelEllipticalArcToCol--}
```
public RelEllipticalArcToCollection getRelEllipticalArcToCol()
```


타원형 호에 대한 정보를 지정하는 요소를 포함합니다. 좌표는 상대 좌표로 지정됩니다.

**Returns:**
[RelEllipticalArcToCollection](../../com.aspose.diagram/relellipticalarctocollection)
### getRelLineToCol() {#getRelLineToCol--}
```
public RelLineToCollection getRelLineToCol()
```


Contains x- and y-coordinates of the ending vertex of a straight line segment. These coordinates are contained in the X and Y elements, respectively.Coordinates are specified as relative coordinates.

**Returns:**
[RelLineToCollection](../../com.aspose.diagram/rellinetocollection)
### getRelMoveToCol() {#getRelMoveToCol--}
```
public RelMoveToCollection getRelMoveToCol()
```


모양의 첫 번째 정점에 대한 x 및 y 좌표를 포함하거나, 경로에서 끊김 후 첫 번째 정점에 대한 x 및 y 좌표를 포함합니다. 좌표는 상대 좌표로 지정됩니다.

**Returns:**
[RelMoveToCollection](../../com.aspose.diagram/relmovetocollection)
### getRelQuadBezToCol() {#getRelQuadBezToCol--}
```
public RelQuadBezToCollection getRelQuadBezToCol()
```


Contains x- and y-coordinates for a RelQuadBezTo's points.Coordinates are specified as relative coordinates.

**Returns:**
[RelQuadBezToCollection](../../com.aspose.diagram/relquadbeztocollection)
### getSplineKnotCol() {#getSplineKnotCol--}
```
public SplineKnotCollection getSplineKnotCol()
```


스플라인의 제어점 및 스플라인의 매듭에 대한 x 및 y 좌표를 포함하며, 각각 X, Y, A 요소로 표시됩니다.

**Returns:**
[SplineKnotCollection](../../com.aspose.diagram/splineknotcollection)
### getSplineStartCol() {#getSplineStartCol--}
```
public SplineStartCollection getSplineStartCol()
```


Contains x- and y-coordinates for a spline's second control point, its second knot, its first knot, the last knot, and the degree of the spline. This information is contained in the X, Y, A, B, C, and D elements, respectively.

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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
int
### isExist(int index) {#isExist-int-}
```
public boolean isExist(int index)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 인덱스 | int |  |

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


Remove the ArcTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [ArcTo](../../com.aspose.diagram/arcto) |  |

### remove(Coordinate item) {#remove-com.aspose.diagram.Coordinate-}
```
public void remove(Coordinate item)
```


Remove the Coordinate object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [Coordinate](../../com.aspose.diagram/coordinate) |  |

### remove(Ellipse item) {#remove-com.aspose.diagram.Ellipse-}
```
public void remove(Ellipse item)
```


Remove the Ellipse object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [Ellipse](../../com.aspose.diagram/ellipse) |  |

### remove(EllipticalArcTo item) {#remove-com.aspose.diagram.EllipticalArcTo-}
```
public void remove(EllipticalArcTo item)
```


Remove the EllipticalArcTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) |  |

### remove(InfiniteLine item) {#remove-com.aspose.diagram.InfiniteLine-}
```
public void remove(InfiniteLine item)
```


Remove the InfiniteLine object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [InfiniteLine](../../com.aspose.diagram/infiniteline) |  |

### remove(LineTo item) {#remove-com.aspose.diagram.LineTo-}
```
public void remove(LineTo item)
```


Remove the LineTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [LineTo](../../com.aspose.diagram/lineto) |  |

### remove(MoveTo item) {#remove-com.aspose.diagram.MoveTo-}
```
public void remove(MoveTo item)
```


Remove the MoveTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [MoveTo](../../com.aspose.diagram/moveto) |  |

### remove(NURBSTo item) {#remove-com.aspose.diagram.NURBSTo-}
```
public void remove(NURBSTo item)
```


Remove the NURBSTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [NURBSTo](../../com.aspose.diagram/nurbsto) |  |

### remove(PolylineTo item) {#remove-com.aspose.diagram.PolylineTo-}
```
public void remove(PolylineTo item)
```


Remove the PolylineTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [PolylineTo](../../com.aspose.diagram/polylineto) |  |

### remove(RelCubBezTo item) {#remove-com.aspose.diagram.RelCubBezTo-}
```
public void remove(RelCubBezTo item)
```


Remove the RelCubBezTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [RelCubBezTo](../../com.aspose.diagram/relcubbezto) |  |

### remove(RelEllipticalArcTo item) {#remove-com.aspose.diagram.RelEllipticalArcTo-}
```
public void remove(RelEllipticalArcTo item)
```


Remove the RelEllipticalArcTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [RelEllipticalArcTo](../../com.aspose.diagram/relellipticalarcto) |  |

### remove(RelLineTo item) {#remove-com.aspose.diagram.RelLineTo-}
```
public void remove(RelLineTo item)
```


Remove the RelLineTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [RelLineTo](../../com.aspose.diagram/rellineto) |  |

### remove(RelMoveTo item) {#remove-com.aspose.diagram.RelMoveTo-}
```
public void remove(RelMoveTo item)
```


Remove the RelMoveTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [RelMoveTo](../../com.aspose.diagram/relmoveto) |  |

### remove(RelQuadBezTo item) {#remove-com.aspose.diagram.RelQuadBezTo-}
```
public void remove(RelQuadBezTo item)
```


Remove the RelQuadBezTo object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [RelQuadBezTo](../../com.aspose.diagram/relquadbezto) |  |

### remove(SplineKnot item) {#remove-com.aspose.diagram.SplineKnot-}
```
public void remove(SplineKnot item)
```


Remove the SplineKnot object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [SplineKnot](../../com.aspose.diagram/splineknot) |  |

### remove(SplineStart item) {#remove-com.aspose.diagram.SplineStart-}
```
public void remove(SplineStart item)
```


Remove the SplineStart object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| item | [SplineStart](../../com.aspose.diagram/splinestart) |  |

### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 인덱스 | int |  |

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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

