---
title: "Diagram.AddShape"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Diagram-methode. Voegt shape toe die door master is gemaakt aan een specifieke pagina"
type: docs
url: /nl/net/aspose.diagram/diagram/addshape/
---
## AddShape(Shape, string, int) {#addshape}

Voegt een vorm, gemaakt door een master, toe aan een specifieke pagina.

```csharp
public long AddShape(Shape newShape, string masterName, int pageNumber)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| newShape | Shape | Nieuw vormobject[`Shape`](../../shape/). |
| masterName | String | Naam van de master. |
| pageNumber | Int32 | Index van pagina. |

### Retourwaarde

De unieke ID van de vorm binnen de vormverzameling op de opgegeven pagina.

### Zie ook

* class [Shape](../../shape/)
* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, string, int) {#addshape_2}

Voegt een vorm, gemaakt door een master, toe aan een pagina met gedefinieerde PinX en PinY.

```csharp
public long AddShape(double pinX, double pinY, string masterName, int pageNumber)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pinX | Double | Geeft de x-coördinaat van de pin van de vorm (rotatiecentrum) ten opzichte van de pagina aan. |
| pinY | Double | Geeft de y-coördinaat van de pin van de vorm (rotatiecentrum) ten opzichte van de pagina aan. |
| masterName | String | Naam van de master. |
| pageNumber | Int32 | Index van pagina. |

### Retourwaarde

De unieke ID van de vorm binnen de vormverzameling op de opgegeven pagina.

### Zie ook

* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, double, double, string, int) {#addshape_1}

Voegt een vorm, gemaakt door een master, toe aan een pagina met gedefinieerde PinX, PinY, Breedte en Hoogte.

```csharp
public long AddShape(double pinX, double pinY, double width, double height, string masterName, 
    int pageNumber)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pinX | Double | Geeft de x-coördinaat van de pin van de vorm (rotatiecentrum) ten opzichte van de pagina aan. |
| pinY | Double | Geeft de y-coördinaat van de pin van de vorm (rotatiecentrum) ten opzichte van de pagina aan. |
| width | Double | Specificeert de breedte van de vorm in inches. |
| height | Double | Specificeert de hoogte van de vorm in inches. |
| masterName | String | Naam van de master. |
| pageNumber | Int32 | Index van pagina. |

### Retourwaarde

De unieke ID van de vorm binnen de vormverzameling op de opgegeven pagina.

### Zie ook

* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)


