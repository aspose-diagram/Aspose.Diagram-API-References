---
title: "CoordinateCollection"
second_title: "Aspose.Diagram for Java API Reference"
description: "Коллекция координат."
type: docs
weight: 107
url: /ru/java/com.aspose.diagram/coordinatecollection/
---

**Inheritance:**
java.lang.Object, com.aspose.diagram.Collection
```
public class CoordinateCollection extends Collection<Coordinate>
```

Коллекция координат.
## Методы

| Метод | Описание |
| --- | --- |
| [add(T o)](#add-T-) |  |
| [add(ArcTo item)](#add-com.aspose.diagram.ArcTo-) | Добавьте объект ArcTo в коллекцию. |
| [add(Coordinate item)](#add-com.aspose.diagram.Coordinate-) | Добавьте объект Coordinate в коллекцию. |
| [add(Ellipse item)](#add-com.aspose.diagram.Ellipse-) | Добавьте объект Ellipse в коллекцию. |
| [add(EllipticalArcTo item)](#add-com.aspose.diagram.EllipticalArcTo-) | Добавьте объект EllipticalArcTo в коллекцию. |
| [add(InfiniteLine item)](#add-com.aspose.diagram.InfiniteLine-) | Добавьте объект InfiniteLine в коллекцию. |
| [add(LineTo item)](#add-com.aspose.diagram.LineTo-) | Добавьте объект LineTo в коллекцию. |
| [add(MoveTo item)](#add-com.aspose.diagram.MoveTo-) | Добавьте объект MoveTo в коллекцию. |
| [add(NURBSTo item)](#add-com.aspose.diagram.NURBSTo-) | Добавьте объект NURBSTo в коллекцию. |
| [add(PolylineTo item)](#add-com.aspose.diagram.PolylineTo-) | Добавьте объект PolylineTo в коллекцию. |
| [add(RelCubBezTo item)](#add-com.aspose.diagram.RelCubBezTo-) | Добавьте объект RelCubBezTo в коллекцию. |
| [add(RelEllipticalArcTo item)](#add-com.aspose.diagram.RelEllipticalArcTo-) | Добавьте объект RelEllipticalArcTo в коллекцию. |
| [add(RelLineTo item)](#add-com.aspose.diagram.RelLineTo-) | Добавьте объект RelLineTo в коллекцию. |
| [add(RelMoveTo item)](#add-com.aspose.diagram.RelMoveTo-) | Добавьте объект RelMoveTo в коллекцию. |
| [add(RelQuadBezTo item)](#add-com.aspose.diagram.RelQuadBezTo-) | Добавьте объект RelQuadBezTo в коллекцию. |
| [add(SplineKnot item)](#add-com.aspose.diagram.SplineKnot-) | Добавьте объект SplineKnot в коллекцию. |
| [add(SplineStart item)](#add-com.aspose.diagram.SplineStart-) | Добавьте объект SplineStart в коллекцию. |
| [clear()](#clear--) |  |
| [contains(Object o)](#contains-java.lang.Object-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getArcToCol()](#getArcToCol--) | Содержит координаты x и y и прогиб дуги круга, представленные соответственно элементами X, Y и A. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) |  |
| [getEllipseCol()](#getEllipseCol--) | Содержит элементы, задающие координаты x и y центральной точки эллипса и двух точек на эллипсе. |
| [getEllipticalArcToCol()](#getEllipticalArcToCol--) | Содержит элементы, указывающие информацию об эллиптической дуге. |
| [getInfiniteLineCol()](#getInfiniteLineCol--) | Содержит элементы, указывающие координаты x и y двух точек на бесконечной линии. |
| [getInnerList()](#getInnerList--) |  |
| [getLineToCol()](#getLineToCol--) | Содержит координаты x и y конечной вершины отрезка прямой линии. |
| [getMoveToCol()](#getMoveToCol--) | Содержит координаты x и y первой вершины фигуры, либо координаты x и y первой вершины после разрыва в пути. |
| [getNURBSToCol()](#getNURBSToCol--) | Содержит координаты x и y, позицию предпоследнего узла, позицию последнего веса, позицию первого узла, позицию первого веса и формулу для неравномерного рационального B-сплайна (NURBS). |
| [getPolylineToCol()](#getPolylineToCol--) | Содержит координаты x и y последней точки полилинии и формулу полилинии. |
| [getRelCubBezToCol()](#getRelCubBezToCol--) | Содержит координаты x и y точек RelCubBezTo. Координаты задаются как относительные координаты. |
| [getRelEllipticalArcToCol()](#getRelEllipticalArcToCol--) | Содержит элементы, указывающие информацию об эллиптической дуге. Координаты задаются как относительные координаты. |
| [getRelLineToCol()](#getRelLineToCol--) | Содержит координаты x и y конечной вершины отрезка прямой линии. |
| [getRelMoveToCol()](#getRelMoveToCol--) | Содержит координаты x и y первой вершины фигуры, либо координаты x и y первой вершины после разрыва в пути. Координаты задаются как относительные координаты. |
| [getRelQuadBezToCol()](#getRelQuadBezToCol--) | Содержит координаты x и y для точек RelQuadBezTo.Координаты указаны как относительные координаты. |
| [getSplineKnotCol()](#getSplineKnotCol--) | Содержит координаты x и y для контрольной точки сплайна и узла сплайна, представленные элементами X, Y и A соответственно. |
| [getSplineStartCol()](#getSplineStartCol--) | Содержит координаты x и y для второй контрольной точки сплайна, его второго узла, первого узла, последнего узла и степени сплайна. |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) |  |
| [isExist(int index)](#isExist-int-) |  |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(ArcTo item)](#remove-com.aspose.diagram.ArcTo-) | Удалить объект ArcTo из коллекции. |
| [remove(Coordinate item)](#remove-com.aspose.diagram.Coordinate-) | Удалить объект Coordinate из коллекции. |
| [remove(Ellipse item)](#remove-com.aspose.diagram.Ellipse-) | Удалить объект Ellipse из коллекции. |
| [remove(EllipticalArcTo item)](#remove-com.aspose.diagram.EllipticalArcTo-) | Удалить объект EllipticalArcTo из коллекции. |
| [remove(InfiniteLine item)](#remove-com.aspose.diagram.InfiniteLine-) | Удалить объект InfiniteLine из коллекции. |
| [remove(LineTo item)](#remove-com.aspose.diagram.LineTo-) | Удалить объект LineTo из коллекции. |
| [remove(MoveTo item)](#remove-com.aspose.diagram.MoveTo-) | Удалить объект MoveTo из коллекции. |
| [remove(NURBSTo item)](#remove-com.aspose.diagram.NURBSTo-) | Удалить объект NURBSTo из коллекции. |
| [remove(PolylineTo item)](#remove-com.aspose.diagram.PolylineTo-) | Удалить объект PolylineTo из коллекции. |
| [remove(RelCubBezTo item)](#remove-com.aspose.diagram.RelCubBezTo-) | Удалить объект RelCubBezTo из коллекции. |
| [remove(RelEllipticalArcTo item)](#remove-com.aspose.diagram.RelEllipticalArcTo-) | Удалить объект RelEllipticalArcTo из коллекции. |
| [remove(RelLineTo item)](#remove-com.aspose.diagram.RelLineTo-) | Удалить объект RelLineTo из коллекции. |
| [remove(RelMoveTo item)](#remove-com.aspose.diagram.RelMoveTo-) | Удалить объект RelMoveTo из коллекции. |
| [remove(RelQuadBezTo item)](#remove-com.aspose.diagram.RelQuadBezTo-) | Удалить объект RelQuadBezTo из коллекции. |
| [remove(SplineKnot item)](#remove-com.aspose.diagram.SplineKnot-) | Удалить объект SplineKnot из коллекции. |
| [remove(SplineStart item)](#remove-com.aspose.diagram.SplineStart-) | Удалить объект SplineStart из коллекции. |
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
| Параметр | Тип | Описание |
| --- | --- | --- |
| o | T |  |

**Returns:**
int
### add(ArcTo item) {#add-com.aspose.diagram.ArcTo-}
```
public int add(ArcTo item)
```


Добавьте объект ArcTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [ArcTo](../../com.aspose.diagram/arcto) |  |

**Returns:**
int -
### add(Coordinate item) {#add-com.aspose.diagram.Coordinate-}
```
public int add(Coordinate item)
```


Добавьте объект Coordinate в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [Coordinate](../../com.aspose.diagram/coordinate) |  |

**Returns:**
int
### add(Ellipse item) {#add-com.aspose.diagram.Ellipse-}
```
public int add(Ellipse item)
```


Добавьте объект Ellipse в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [Ellipse](../../com.aspose.diagram/ellipse) |  |

**Returns:**
int -
### add(EllipticalArcTo item) {#add-com.aspose.diagram.EllipticalArcTo-}
```
public int add(EllipticalArcTo item)
```


Добавьте объект EllipticalArcTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) |  |

**Returns:**
int -
### add(InfiniteLine item) {#add-com.aspose.diagram.InfiniteLine-}
```
public int add(InfiniteLine item)
```


Добавьте объект InfiniteLine в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [InfiniteLine](../../com.aspose.diagram/infiniteline) |  |

**Returns:**
int -
### add(LineTo item) {#add-com.aspose.diagram.LineTo-}
```
public int add(LineTo item)
```


Добавьте объект LineTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [LineTo](../../com.aspose.diagram/lineto) |  |

**Returns:**
int -
### add(MoveTo item) {#add-com.aspose.diagram.MoveTo-}
```
public int add(MoveTo item)
```


Добавьте объект MoveTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [MoveTo](../../com.aspose.diagram/moveto) |  |

**Returns:**
int -
### add(NURBSTo item) {#add-com.aspose.diagram.NURBSTo-}
```
public int add(NURBSTo item)
```


Добавьте объект NURBSTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [NURBSTo](../../com.aspose.diagram/nurbsto) |  |

**Returns:**
int -
### add(PolylineTo item) {#add-com.aspose.diagram.PolylineTo-}
```
public int add(PolylineTo item)
```


Добавьте объект PolylineTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [PolylineTo](../../com.aspose.diagram/polylineto) |  |

**Returns:**
int -
### add(RelCubBezTo item) {#add-com.aspose.diagram.RelCubBezTo-}
```
public int add(RelCubBezTo item)
```


Добавьте объект RelCubBezTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [RelCubBezTo](../../com.aspose.diagram/relcubbezto) |  |

**Returns:**
int -
### add(RelEllipticalArcTo item) {#add-com.aspose.diagram.RelEllipticalArcTo-}
```
public int add(RelEllipticalArcTo item)
```


Добавьте объект RelEllipticalArcTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [RelEllipticalArcTo](../../com.aspose.diagram/relellipticalarcto) |  |

**Returns:**
int -
### add(RelLineTo item) {#add-com.aspose.diagram.RelLineTo-}
```
public int add(RelLineTo item)
```


Добавьте объект RelLineTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [RelLineTo](../../com.aspose.diagram/rellineto) |  |

**Returns:**
int -
### add(RelMoveTo item) {#add-com.aspose.diagram.RelMoveTo-}
```
public int add(RelMoveTo item)
```


Добавьте объект RelMoveTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [RelMoveTo](../../com.aspose.diagram/relmoveto) |  |

**Returns:**
int -
### add(RelQuadBezTo item) {#add-com.aspose.diagram.RelQuadBezTo-}
```
public int add(RelQuadBezTo item)
```


Добавьте объект RelQuadBezTo в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [RelQuadBezTo](../../com.aspose.diagram/relquadbezto) |  |

**Returns:**
int -
### add(SplineKnot item) {#add-com.aspose.diagram.SplineKnot-}
```
public int add(SplineKnot item)
```


Добавьте объект SplineKnot в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [SplineKnot](../../com.aspose.diagram/splineknot) |  |

**Returns:**
int -
### add(SplineStart item) {#add-com.aspose.diagram.SplineStart-}
```
public int add(SplineStart item)
```


Добавьте объект SplineStart в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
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
| Параметр | Тип | Описание |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public T get(int index)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | int |  |

**Returns:**
T
### getArcToCol() {#getArcToCol--}
```
public ArcToCollection getArcToCol()
```


Содержит координаты x и y и прогиб дуги круга, представленные соответственно элементами X, Y и A.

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


Содержит элементы, задающие координаты x и y центральной точки эллипса и двух точек на эллипсе.

**Returns:**
[EllipseCollection](../../com.aspose.diagram/ellipsecollection)
### getEllipticalArcToCol() {#getEllipticalArcToCol--}
```
public EllipticalArcToCollection getEllipticalArcToCol()
```


Содержит элементы, указывающие информацию об эллиптической дуге.

**Returns:**
[EllipticalArcToCollection](../../com.aspose.diagram/ellipticalarctocollection)
### getInfiniteLineCol() {#getInfiniteLineCol--}
```
public InfiniteLineCollection getInfiniteLineCol()
```


Содержит элементы, указывающие координаты x и y двух точек на бесконечной линии. Элементы X и Y указывают координаты x и y первой точки, а элементы A и B — координаты x и y второй точки.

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


Содержит координаты x и y конечной вершины отрезка прямой линии. Эти координаты находятся в элементах X и Y соответственно.

**Returns:**
[LineToCollection](../../com.aspose.diagram/linetocollection)
### getMoveToCol() {#getMoveToCol--}
```
public MoveToCollection getMoveToCol()
```


Содержит координаты x и y первой вершины фигуры, либо координаты x и y первой вершины после разрыва в пути.

**Returns:**
[MoveToCollection](../../com.aspose.diagram/movetocollection)
### getNURBSToCol() {#getNURBSToCol--}
```
public NURBSToCollection getNURBSToCol()
```


Содержит координаты x и y, позицию предпоследнего узла, позицию последнего веса, позицию первого узла, позицию первого веса и формулу для неравномерного рационального B-сплайна (NURBS). Эта информация указана соответственно в элементах X, Y, A, B, C, D и E.

**Returns:**
[NURBSToCollection](../../com.aspose.diagram/nurbstocollection)
### getPolylineToCol() {#getPolylineToCol--}
```
public PolylineToCollection getPolylineToCol()
```


Содержит координаты x и y последней точки полилинии и формулу полилинии. Координаты задаются в элементах X и Y, а формула задаётся в элементе A.

**Returns:**
[PolylineToCollection](../../com.aspose.diagram/polylinetocollection)
### getRelCubBezToCol() {#getRelCubBezToCol--}
```
public RelCubBezToCollection getRelCubBezToCol()
```


Содержит координаты x и y точек RelCubBezTo. Координаты задаются как относительные координаты.

**Returns:**
[RelCubBezToCollection](../../com.aspose.diagram/relcubbeztocollection)
### getRelEllipticalArcToCol() {#getRelEllipticalArcToCol--}
```
public RelEllipticalArcToCollection getRelEllipticalArcToCol()
```


Содержит элементы, указывающие информацию об эллиптической дуге. Координаты задаются как относительные координаты.

**Returns:**
[RelEllipticalArcToCollection](../../com.aspose.diagram/relellipticalarctocollection)
### getRelLineToCol() {#getRelLineToCol--}
```
public RelLineToCollection getRelLineToCol()
```


Содержит координаты x и y конечной вершины отрезка прямой линии. Эти координаты находятся в элементах X и Y соответственно.Координаты указаны как относительные координаты.

**Returns:**
[RelLineToCollection](../../com.aspose.diagram/rellinetocollection)
### getRelMoveToCol() {#getRelMoveToCol--}
```
public RelMoveToCollection getRelMoveToCol()
```


Содержит координаты x и y первой вершины фигуры, либо координаты x и y первой вершины после разрыва в пути. Координаты задаются как относительные координаты.

**Returns:**
[RelMoveToCollection](../../com.aspose.diagram/relmovetocollection)
### getRelQuadBezToCol() {#getRelQuadBezToCol--}
```
public RelQuadBezToCollection getRelQuadBezToCol()
```


Содержит координаты x и y для точек RelQuadBezTo.Координаты указаны как относительные координаты.

**Returns:**
[RelQuadBezToCollection](../../com.aspose.diagram/relquadbeztocollection)
### getSplineKnotCol() {#getSplineKnotCol--}
```
public SplineKnotCollection getSplineKnotCol()
```


Содержит координаты x и y для контрольной точки сплайна и узла сплайна, представленные элементами X, Y и A соответственно.

**Returns:**
[SplineKnotCollection](../../com.aspose.diagram/splineknotcollection)
### getSplineStartCol() {#getSplineStartCol--}
```
public SplineStartCollection getSplineStartCol()
```


Содержит координаты x и y для второй контрольной точки сплайна, его второго узла, первого узла, последнего узла и степени сплайна. Эта информация содержится в элементах X, Y, A, B, C и D соответственно.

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
| Параметр | Тип | Описание |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
int
### isExist(int index) {#isExist-int-}
```
public boolean isExist(int index)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | int |  |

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


Удалить объект ArcTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [ArcTo](../../com.aspose.diagram/arcto) |  |

### remove(Coordinate item) {#remove-com.aspose.diagram.Coordinate-}
```
public void remove(Coordinate item)
```


Удалить объект Coordinate из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [Coordinate](../../com.aspose.diagram/coordinate) |  |

### remove(Ellipse item) {#remove-com.aspose.diagram.Ellipse-}
```
public void remove(Ellipse item)
```


Удалить объект Ellipse из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [Ellipse](../../com.aspose.diagram/ellipse) |  |

### remove(EllipticalArcTo item) {#remove-com.aspose.diagram.EllipticalArcTo-}
```
public void remove(EllipticalArcTo item)
```


Удалить объект EllipticalArcTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) |  |

### remove(InfiniteLine item) {#remove-com.aspose.diagram.InfiniteLine-}
```
public void remove(InfiniteLine item)
```


Удалить объект InfiniteLine из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [InfiniteLine](../../com.aspose.diagram/infiniteline) |  |

### remove(LineTo item) {#remove-com.aspose.diagram.LineTo-}
```
public void remove(LineTo item)
```


Удалить объект LineTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [LineTo](../../com.aspose.diagram/lineto) |  |

### remove(MoveTo item) {#remove-com.aspose.diagram.MoveTo-}
```
public void remove(MoveTo item)
```


Удалить объект MoveTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [MoveTo](../../com.aspose.diagram/moveto) |  |

### remove(NURBSTo item) {#remove-com.aspose.diagram.NURBSTo-}
```
public void remove(NURBSTo item)
```


Удалить объект NURBSTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [NURBSTo](../../com.aspose.diagram/nurbsto) |  |

### remove(PolylineTo item) {#remove-com.aspose.diagram.PolylineTo-}
```
public void remove(PolylineTo item)
```


Удалить объект PolylineTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [PolylineTo](../../com.aspose.diagram/polylineto) |  |

### remove(RelCubBezTo item) {#remove-com.aspose.diagram.RelCubBezTo-}
```
public void remove(RelCubBezTo item)
```


Удалить объект RelCubBezTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [RelCubBezTo](../../com.aspose.diagram/relcubbezto) |  |

### remove(RelEllipticalArcTo item) {#remove-com.aspose.diagram.RelEllipticalArcTo-}
```
public void remove(RelEllipticalArcTo item)
```


Удалить объект RelEllipticalArcTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [RelEllipticalArcTo](../../com.aspose.diagram/relellipticalarcto) |  |

### remove(RelLineTo item) {#remove-com.aspose.diagram.RelLineTo-}
```
public void remove(RelLineTo item)
```


Удалить объект RelLineTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [RelLineTo](../../com.aspose.diagram/rellineto) |  |

### remove(RelMoveTo item) {#remove-com.aspose.diagram.RelMoveTo-}
```
public void remove(RelMoveTo item)
```


Удалить объект RelMoveTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [RelMoveTo](../../com.aspose.diagram/relmoveto) |  |

### remove(RelQuadBezTo item) {#remove-com.aspose.diagram.RelQuadBezTo-}
```
public void remove(RelQuadBezTo item)
```


Удалить объект RelQuadBezTo из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [RelQuadBezTo](../../com.aspose.diagram/relquadbezto) |  |

### remove(SplineKnot item) {#remove-com.aspose.diagram.SplineKnot-}
```
public void remove(SplineKnot item)
```


Удалить объект SplineKnot из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [SplineKnot](../../com.aspose.diagram/splineknot) |  |

### remove(SplineStart item) {#remove-com.aspose.diagram.SplineStart-}
```
public void remove(SplineStart item)
```


Удалить объект SplineStart из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [SplineStart](../../com.aspose.diagram/splinestart) |  |

### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | int |  |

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
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

