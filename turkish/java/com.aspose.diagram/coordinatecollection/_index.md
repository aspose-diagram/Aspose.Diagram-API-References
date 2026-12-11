---
title: "CoordinateCollection"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Koordinat koleksiyonu."
type: docs
weight: 107
url: /tr/java/com.aspose.diagram/coordinatecollection/
---

**Inheritance:**
java.lang.Object, com.aspose.diagram.Collection
```
public class CoordinateCollection extends Collection<Coordinate>
```

Koordinat koleksiyonu.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [add(T o)](#add-T-) |  |
| [add(ArcTo item)](#add-com.aspose.diagram.ArcTo-) | Koleksiyona ArcTo nesnesini ekleyin. |
| [add(Coordinate item)](#add-com.aspose.diagram.Coordinate-) | Koleksiyona Coordinate nesnesini ekleyin. |
| [add(Ellipse item)](#add-com.aspose.diagram.Ellipse-) | Koleksiyona Ellipse nesnesini ekleyin. |
| [add(EllipticalArcTo item)](#add-com.aspose.diagram.EllipticalArcTo-) | Koleksiyona EllipticalArcTo nesnesini ekleyin. |
| [add(InfiniteLine item)](#add-com.aspose.diagram.InfiniteLine-) | Koleksiyona InfiniteLine nesnesini ekleyin. |
| [add(LineTo item)](#add-com.aspose.diagram.LineTo-) | Koleksiyona LineTo nesnesini ekleyin. |
| [add(MoveTo item)](#add-com.aspose.diagram.MoveTo-) | Koleksiyona MoveTo nesnesini ekleyin. |
| [add(NURBSTo item)](#add-com.aspose.diagram.NURBSTo-) | Koleksiyona NURBSTo nesnesini ekleyin. |
| [add(PolylineTo item)](#add-com.aspose.diagram.PolylineTo-) | Koleksiyona PolylineTo nesnesini ekleyin. |
| [add(RelCubBezTo item)](#add-com.aspose.diagram.RelCubBezTo-) | Koleksiyona RelCubBezTo nesnesini ekleyin. |
| [add(RelEllipticalArcTo item)](#add-com.aspose.diagram.RelEllipticalArcTo-) | Koleksiyona RelEllipticalArcTo nesnesini ekleyin. |
| [add(RelLineTo item)](#add-com.aspose.diagram.RelLineTo-) | Koleksiyona RelLineTo nesnesini ekleyin. |
| [add(RelMoveTo item)](#add-com.aspose.diagram.RelMoveTo-) | Koleksiyona RelMoveTo nesnesini ekleyin. |
| [add(RelQuadBezTo item)](#add-com.aspose.diagram.RelQuadBezTo-) | Koleksiyona RelQuadBezTo nesnesini ekleyin. |
| [add(SplineKnot item)](#add-com.aspose.diagram.SplineKnot-) | Koleksiyona SplineKnot nesnesini ekleyin. |
| [add(SplineStart item)](#add-com.aspose.diagram.SplineStart-) | Koleksiyona SplineStart nesnesini ekleyin. |
| [clear()](#clear--) |  |
| [contains(Object o)](#contains-java.lang.Object-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getArcToCol()](#getArcToCol--) | X, Y ve A öğeleri tarafından sırasıyla temsil edilen bir dairesel yay için x ve y koordinatlarını ve yay eğriliğini içerir. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) |  |
| [getEllipseCol()](#getEllipseCol--) | Elipsin merkez noktasının ve elips üzerindeki iki noktanın x ve y koordinatlarını belirten öğeleri içerir. |
| [getEllipticalArcToCol()](#getEllipticalArcToCol--) | Eliptik bir yay hakkında bilgi belirten öğeleri içerir. |
| [getInfiniteLineCol()](#getInfiniteLineCol--) | Sonsuz bir çizgideki iki noktanın x ve y koordinatlarını belirten öğeleri içerir. |
| [getInnerList()](#getInnerList--) |  |
| [getLineToCol()](#getLineToCol--) | Düz bir çizgi segmentinin son köşesinin x ve y koordinatlarını içerir. |
| [getMoveToCol()](#getMoveToCol--) | Bir şeklin ilk köşesinin x ve y koordinatlarını veya bir yol kesintisinden sonraki ilk köşenin x ve y koordinatlarını içerir. |
| [getNURBSToCol()](#getNURBSToCol--) | x ve y koordinatlarını, sondan ikinci düğümün konumunu, son ağırlığın konumunu, ilk düğümün konumunu, ilk ağırlığın konumunu ve düzensiz rasyonel B-spline (NURBS) formülünü içerir. |
| [getPolylineToCol()](#getPolylineToCol--) | Bir çoklu çizginin son noktasının x ve y koordinatlarını ve çoklu çizgi formülünü içerir. |
| [getRelCubBezToCol()](#getRelCubBezToCol--) | RelCubBezTo'nun noktaları için x ve y koordinatlarını içerir. Koordinatlar göreceli koordinatlar olarak belirtilir. |
| [getRelEllipticalArcToCol()](#getRelEllipticalArcToCol--) | Eliptik bir yay hakkında bilgi belirten öğeleri içerir. Koordinatlar göreceli koordinatlar olarak belirtilir. |
| [getRelLineToCol()](#getRelLineToCol--) | Düz bir çizgi segmentinin son köşesinin x ve y koordinatlarını içerir. |
| [getRelMoveToCol()](#getRelMoveToCol--) | Bir şeklin ilk köşesinin x ve y koordinatlarını veya bir yol kesintisinden sonraki ilk köşenin x ve y koordinatlarını içerir. Koordinatlar göreceli koordinatlar olarak belirtilir. |
| [getRelQuadBezToCol()](#getRelQuadBezToCol--) | RelQuadBezTo'nun noktaları için x ve y koordinatlarını içerir. Koordinatlar göreceli koordinatlar olarak belirtilir. |
| [getSplineKnotCol()](#getSplineKnotCol--) | Bir spline'ın kontrol noktası ve bir spline düğümü için X, Y ve A öğeleriyle temsil edilen x ve y koordinatlarını içerir. |
| [getSplineStartCol()](#getSplineStartCol--) | Bir spline'ın ikinci kontrol noktası, ikinci düğümü, birinci düğümü, son düğümü ve spline derecesi için x ve y koordinatlarını içerir. |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) |  |
| [isExist(int index)](#isExist-int-) |  |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(ArcTo item)](#remove-com.aspose.diagram.ArcTo-) | ArcTo nesnesini koleksiyondan kaldır. |
| [remove(Coordinate item)](#remove-com.aspose.diagram.Coordinate-) | Coordinate nesnesini koleksiyondan kaldır. |
| [remove(Ellipse item)](#remove-com.aspose.diagram.Ellipse-) | Ellipse nesnesini koleksiyondan kaldır. |
| [remove(EllipticalArcTo item)](#remove-com.aspose.diagram.EllipticalArcTo-) | EllipticalArcTo nesnesini koleksiyondan kaldır. |
| [remove(InfiniteLine item)](#remove-com.aspose.diagram.InfiniteLine-) | InfiniteLine nesnesini koleksiyondan kaldır. |
| [remove(LineTo item)](#remove-com.aspose.diagram.LineTo-) | LineTo nesnesini koleksiyondan kaldır. |
| [remove(MoveTo item)](#remove-com.aspose.diagram.MoveTo-) | MoveTo nesnesini koleksiyondan kaldır. |
| [remove(NURBSTo item)](#remove-com.aspose.diagram.NURBSTo-) | NURBSTo nesnesini koleksiyondan kaldır. |
| [remove(PolylineTo item)](#remove-com.aspose.diagram.PolylineTo-) | PolylineTo nesnesini koleksiyondan kaldır. |
| [remove(RelCubBezTo item)](#remove-com.aspose.diagram.RelCubBezTo-) | RelCubBezTo nesnesini koleksiyondan kaldır. |
| [remove(RelEllipticalArcTo item)](#remove-com.aspose.diagram.RelEllipticalArcTo-) | RelEllipticalArcTo nesnesini koleksiyondan kaldır. |
| [remove(RelLineTo item)](#remove-com.aspose.diagram.RelLineTo-) | RelLineTo nesnesini koleksiyondan kaldır. |
| [remove(RelMoveTo item)](#remove-com.aspose.diagram.RelMoveTo-) | RelMoveTo nesnesini koleksiyondan kaldır. |
| [remove(RelQuadBezTo item)](#remove-com.aspose.diagram.RelQuadBezTo-) | RelQuadBezTo nesnesini koleksiyondan kaldır. |
| [remove(SplineKnot item)](#remove-com.aspose.diagram.SplineKnot-) | SplineKnot nesnesini koleksiyondan kaldır. |
| [remove(SplineStart item)](#remove-com.aspose.diagram.SplineStart-) | SplineStart nesnesini koleksiyondan kaldır. |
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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| o | T |  |

**Returns:**
int
### add(ArcTo item) {#add-com.aspose.diagram.ArcTo-}
```
public int add(ArcTo item)
```


Koleksiyona ArcTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [ArcTo](../../com.aspose.diagram/arcto) |  |

**Returns:**
int -
### add(Coordinate item) {#add-com.aspose.diagram.Coordinate-}
```
public int add(Coordinate item)
```


Koleksiyona Coordinate nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [Coordinate](../../com.aspose.diagram/coordinate) |  |

**Returns:**
int
### add(Ellipse item) {#add-com.aspose.diagram.Ellipse-}
```
public int add(Ellipse item)
```


Koleksiyona Ellipse nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [Ellipse](../../com.aspose.diagram/ellipse) |  |

**Returns:**
int -
### add(EllipticalArcTo item) {#add-com.aspose.diagram.EllipticalArcTo-}
```
public int add(EllipticalArcTo item)
```


Koleksiyona EllipticalArcTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) |  |

**Returns:**
int -
### add(InfiniteLine item) {#add-com.aspose.diagram.InfiniteLine-}
```
public int add(InfiniteLine item)
```


Koleksiyona InfiniteLine nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [InfiniteLine](../../com.aspose.diagram/infiniteline) |  |

**Returns:**
int -
### add(LineTo item) {#add-com.aspose.diagram.LineTo-}
```
public int add(LineTo item)
```


Koleksiyona LineTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [LineTo](../../com.aspose.diagram/lineto) |  |

**Returns:**
int -
### add(MoveTo item) {#add-com.aspose.diagram.MoveTo-}
```
public int add(MoveTo item)
```


Koleksiyona MoveTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [MoveTo](../../com.aspose.diagram/moveto) |  |

**Returns:**
int -
### add(NURBSTo item) {#add-com.aspose.diagram.NURBSTo-}
```
public int add(NURBSTo item)
```


Koleksiyona NURBSTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [NURBSTo](../../com.aspose.diagram/nurbsto) |  |

**Returns:**
int -
### add(PolylineTo item) {#add-com.aspose.diagram.PolylineTo-}
```
public int add(PolylineTo item)
```


Koleksiyona PolylineTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [PolylineTo](../../com.aspose.diagram/polylineto) |  |

**Returns:**
int -
### add(RelCubBezTo item) {#add-com.aspose.diagram.RelCubBezTo-}
```
public int add(RelCubBezTo item)
```


Koleksiyona RelCubBezTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [RelCubBezTo](../../com.aspose.diagram/relcubbezto) |  |

**Returns:**
int -
### add(RelEllipticalArcTo item) {#add-com.aspose.diagram.RelEllipticalArcTo-}
```
public int add(RelEllipticalArcTo item)
```


Koleksiyona RelEllipticalArcTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [RelEllipticalArcTo](../../com.aspose.diagram/relellipticalarcto) |  |

**Returns:**
int -
### add(RelLineTo item) {#add-com.aspose.diagram.RelLineTo-}
```
public int add(RelLineTo item)
```


Koleksiyona RelLineTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [RelLineTo](../../com.aspose.diagram/rellineto) |  |

**Returns:**
int -
### add(RelMoveTo item) {#add-com.aspose.diagram.RelMoveTo-}
```
public int add(RelMoveTo item)
```


Koleksiyona RelMoveTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [RelMoveTo](../../com.aspose.diagram/relmoveto) |  |

**Returns:**
int -
### add(RelQuadBezTo item) {#add-com.aspose.diagram.RelQuadBezTo-}
```
public int add(RelQuadBezTo item)
```


Koleksiyona RelQuadBezTo nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [RelQuadBezTo](../../com.aspose.diagram/relquadbezto) |  |

**Returns:**
int -
### add(SplineKnot item) {#add-com.aspose.diagram.SplineKnot-}
```
public int add(SplineKnot item)
```


Koleksiyona SplineKnot nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [SplineKnot](../../com.aspose.diagram/splineknot) |  |

**Returns:**
int -
### add(SplineStart item) {#add-com.aspose.diagram.SplineStart-}
```
public int add(SplineStart item)
```


Koleksiyona SplineStart nesnesini ekleyin.

**Parameters:**
| Parametre | Tür | Açıklama |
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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public T get(int index)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int |  |

**Returns:**
T
### getArcToCol() {#getArcToCol--}
```
public ArcToCollection getArcToCol()
```


X, Y ve A öğeleri tarafından sırasıyla temsil edilen bir dairesel yay için x ve y koordinatlarını ve yay eğriliğini içerir.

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


Elipsin merkez noktasının ve elips üzerindeki iki noktanın x ve y koordinatlarını belirten öğeleri içerir.

**Returns:**
[EllipseCollection](../../com.aspose.diagram/ellipsecollection)
### getEllipticalArcToCol() {#getEllipticalArcToCol--}
```
public EllipticalArcToCollection getEllipticalArcToCol()
```


Eliptik bir yay hakkında bilgi belirten öğeleri içerir.

**Returns:**
[EllipticalArcToCollection](../../com.aspose.diagram/ellipticalarctocollection)
### getInfiniteLineCol() {#getInfiniteLineCol--}
```
public InfiniteLineCollection getInfiniteLineCol()
```


Sonsuz bir çizgideki iki noktanın x ve y koordinatlarını belirten öğeleri içerir. X ve Y öğeleri ilk noktanın x ve y koordinatlarını, A ve B öğeleri ise ikinci noktanın x ve y koordinatlarını belirtir.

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


Düz bir çizgi segmentinin bitiş köşesinin x ve y koordinatlarını içerir. Bu koordinatlar sırasıyla X ve Y öğelerinde bulunur.

**Returns:**
[LineToCollection](../../com.aspose.diagram/linetocollection)
### getMoveToCol() {#getMoveToCol--}
```
public MoveToCollection getMoveToCol()
```


Bir şeklin ilk köşesinin x ve y koordinatlarını veya bir yol kesintisinden sonraki ilk köşenin x ve y koordinatlarını içerir.

**Returns:**
[MoveToCollection](../../com.aspose.diagram/movetocollection)
### getNURBSToCol() {#getNURBSToCol--}
```
public NURBSToCollection getNURBSToCol()
```


x ve y koordinatlarını, ikinci son düğüm konumunu, son ağırlık konumunu, ilk düğüm konumunu, ilk ağırlık konumunu ve bir nonuniform rational B-spline (NURBS) formülünü içerir. Bu bilgiler sırasıyla X, Y, A, B, C, D ve E öğelerinde belirtilir.

**Returns:**
[NURBSToCollection](../../com.aspose.diagram/nurbstocollection)
### getPolylineToCol() {#getPolylineToCol--}
```
public PolylineToCollection getPolylineToCol()
```


Bir çoklu çizginin son noktasının x ve y koordinatlarını ve çoklu çizgi formülünü içerir. Koordinatlar X ve Y öğelerinde, formül ise A öğesinde belirtilir.

**Returns:**
[PolylineToCollection](../../com.aspose.diagram/polylinetocollection)
### getRelCubBezToCol() {#getRelCubBezToCol--}
```
public RelCubBezToCollection getRelCubBezToCol()
```


RelCubBezTo'nun noktaları için x ve y koordinatlarını içerir. Koordinatlar göreceli koordinatlar olarak belirtilir.

**Returns:**
[RelCubBezToCollection](../../com.aspose.diagram/relcubbeztocollection)
### getRelEllipticalArcToCol() {#getRelEllipticalArcToCol--}
```
public RelEllipticalArcToCollection getRelEllipticalArcToCol()
```


Eliptik bir yay hakkında bilgi belirten öğeleri içerir. Koordinatlar göreceli koordinatlar olarak belirtilir.

**Returns:**
[RelEllipticalArcToCollection](../../com.aspose.diagram/relellipticalarctocollection)
### getRelLineToCol() {#getRelLineToCol--}
```
public RelLineToCollection getRelLineToCol()
```


Düz bir çizgi segmentinin bitiş köşesinin x ve y koordinatlarını içerir. Bu koordinatlar sırasıyla X ve Y öğelerinde bulunur. Koordinatlar göreceli koordinatlar olarak belirtilir.

**Returns:**
[RelLineToCollection](../../com.aspose.diagram/rellinetocollection)
### getRelMoveToCol() {#getRelMoveToCol--}
```
public RelMoveToCollection getRelMoveToCol()
```


Bir şeklin ilk köşesinin x ve y koordinatlarını veya bir yol kesintisinden sonraki ilk köşenin x ve y koordinatlarını içerir. Koordinatlar göreceli koordinatlar olarak belirtilir.

**Returns:**
[RelMoveToCollection](../../com.aspose.diagram/relmovetocollection)
### getRelQuadBezToCol() {#getRelQuadBezToCol--}
```
public RelQuadBezToCollection getRelQuadBezToCol()
```


RelQuadBezTo'nun noktaları için x ve y koordinatlarını içerir. Koordinatlar göreceli koordinatlar olarak belirtilir.

**Returns:**
[RelQuadBezToCollection](../../com.aspose.diagram/relquadbeztocollection)
### getSplineKnotCol() {#getSplineKnotCol--}
```
public SplineKnotCollection getSplineKnotCol()
```


Bir spline'ın kontrol noktası ve bir spline düğümü için X, Y ve A öğeleriyle temsil edilen x ve y koordinatlarını içerir.

**Returns:**
[SplineKnotCollection](../../com.aspose.diagram/splineknotcollection)
### getSplineStartCol() {#getSplineStartCol--}
```
public SplineStartCollection getSplineStartCol()
```


Bir spline'ın ikinci kontrol noktası, ikinci düğümü, birinci düğümü, son düğümü ve spline derecesi için x ve y koordinatlarını içerir. Bu bilgiler sırasıyla X, Y, A, B, C ve D öğelerinde bulunur.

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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
int
### isExist(int index) {#isExist-int-}
```
public boolean isExist(int index)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int |  |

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


ArcTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [ArcTo](../../com.aspose.diagram/arcto) |  |

### remove(Coordinate item) {#remove-com.aspose.diagram.Coordinate-}
```
public void remove(Coordinate item)
```


Coordinate nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [Coordinate](../../com.aspose.diagram/coordinate) |  |

### remove(Ellipse item) {#remove-com.aspose.diagram.Ellipse-}
```
public void remove(Ellipse item)
```


Ellipse nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [Ellipse](../../com.aspose.diagram/ellipse) |  |

### remove(EllipticalArcTo item) {#remove-com.aspose.diagram.EllipticalArcTo-}
```
public void remove(EllipticalArcTo item)
```


EllipticalArcTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) |  |

### remove(InfiniteLine item) {#remove-com.aspose.diagram.InfiniteLine-}
```
public void remove(InfiniteLine item)
```


InfiniteLine nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [InfiniteLine](../../com.aspose.diagram/infiniteline) |  |

### remove(LineTo item) {#remove-com.aspose.diagram.LineTo-}
```
public void remove(LineTo item)
```


LineTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [LineTo](../../com.aspose.diagram/lineto) |  |

### remove(MoveTo item) {#remove-com.aspose.diagram.MoveTo-}
```
public void remove(MoveTo item)
```


MoveTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [MoveTo](../../com.aspose.diagram/moveto) |  |

### remove(NURBSTo item) {#remove-com.aspose.diagram.NURBSTo-}
```
public void remove(NURBSTo item)
```


NURBSTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [NURBSTo](../../com.aspose.diagram/nurbsto) |  |

### remove(PolylineTo item) {#remove-com.aspose.diagram.PolylineTo-}
```
public void remove(PolylineTo item)
```


PolylineTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [PolylineTo](../../com.aspose.diagram/polylineto) |  |

### remove(RelCubBezTo item) {#remove-com.aspose.diagram.RelCubBezTo-}
```
public void remove(RelCubBezTo item)
```


RelCubBezTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [RelCubBezTo](../../com.aspose.diagram/relcubbezto) |  |

### remove(RelEllipticalArcTo item) {#remove-com.aspose.diagram.RelEllipticalArcTo-}
```
public void remove(RelEllipticalArcTo item)
```


RelEllipticalArcTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [RelEllipticalArcTo](../../com.aspose.diagram/relellipticalarcto) |  |

### remove(RelLineTo item) {#remove-com.aspose.diagram.RelLineTo-}
```
public void remove(RelLineTo item)
```


RelLineTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [RelLineTo](../../com.aspose.diagram/rellineto) |  |

### remove(RelMoveTo item) {#remove-com.aspose.diagram.RelMoveTo-}
```
public void remove(RelMoveTo item)
```


RelMoveTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [RelMoveTo](../../com.aspose.diagram/relmoveto) |  |

### remove(RelQuadBezTo item) {#remove-com.aspose.diagram.RelQuadBezTo-}
```
public void remove(RelQuadBezTo item)
```


RelQuadBezTo nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [RelQuadBezTo](../../com.aspose.diagram/relquadbezto) |  |

### remove(SplineKnot item) {#remove-com.aspose.diagram.SplineKnot-}
```
public void remove(SplineKnot item)
```


SplineKnot nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [SplineKnot](../../com.aspose.diagram/splineknot) |  |

### remove(SplineStart item) {#remove-com.aspose.diagram.SplineStart-}
```
public void remove(SplineStart item)
```


SplineStart nesnesini koleksiyondan kaldır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| item | [SplineStart](../../com.aspose.diagram/splinestart) |  |

### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int |  |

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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

