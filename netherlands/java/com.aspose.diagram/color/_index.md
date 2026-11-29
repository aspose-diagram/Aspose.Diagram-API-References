---
title: "Color"
second_title: "Aspose.Diagram voor Java API-referentie"
description: "Stelt een ARGB alfa rood groen blauw kleur voor."
type: docs
weight: 53
url: /nl/java/com.aspose.diagram/color/
---

**Inheritance:**
java.lang.Object
```
public class Color
```

Stelt een ARGB (alpha, rood, groen, blauw) kleur voor.
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [Color()](#Color--) | constructorfunctie |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [equals(Object obj)](#equals-java.lang.Object-) | Test of het opgegeven object een Color-object is en gelijk is aan dit object. |
| [fromArgb(int argb)](#fromArgb-int-) | Maakt een Color-object aan vanuit een 32-bits ARGB-waarde. |
| [fromArgb(int red, int green, int blue)](#fromArgb-int-int-int-) | Maakt een Color-object aan vanuit de opgegeven 8-bits kleurwaarden (rood, groen en blauw). |
| [fromArgb(int alpha, int red, int green, int blue)](#fromArgb-int-int-int-int-) | Maakt een Color-object aan vanuit de vier ARGB-componentwaarden (alfa, rood, groen en blauw). |
| [getA()](#getA--) | Haalt de alfa-componentwaarde op van dit Color-object. |
| [getAliceBlue()](#getAliceBlue--) | Haal een systeembedefinieerde kleur op. |
| [getAntiqueWhite()](#getAntiqueWhite--) | Haal een systeembedefinieerde kleur op. |
| [getAqua()](#getAqua--) | Haal een systeembedefinieerde kleur op. |
| [getAquamarine()](#getAquamarine--) | Haal een systeembedefinieerde kleur op. |
| [getAzure()](#getAzure--) | Haal een systeembedefinieerde kleur op. |
| [getB()](#getB--) | Haalt de blauwe componentwaarde op van dit Color-object. |
| [getBeige()](#getBeige--) | Haal een systeembedefinieerde kleur op. |
| [getBisque()](#getBisque--) | Haal een systeembedefinieerde kleur op. |
| [getBlack()](#getBlack--) | Haal een systeembedefinieerde kleur op. |
| [getBlanchedAlmond()](#getBlanchedAlmond--) | Haal een systeembedefinieerde kleur op. |
| [getBlue()](#getBlue--) | Haal een systeembedefinieerde kleur op. |
| [getBlueViolet()](#getBlueViolet--) | Haal een systeembedefinieerde kleur op. |
| [getBrown()](#getBrown--) | Haal een systeembedefinieerde kleur op. |
| [getBurlyWood()](#getBurlyWood--) | Haal een systeembedefinieerde kleur op. |
| [getCadetBlue()](#getCadetBlue--) | Haal een systeembedefinieerde kleur op. |
| [getChartreuse()](#getChartreuse--) | Haal een systeembedefinieerde kleur op. |
| [getChocolate()](#getChocolate--) | Haal een systeembedefinieerde kleur op. |
| [getClass()](#getClass--) |  |
| [getCoral()](#getCoral--) | Haal een systeembedefinieerde kleur op. |
| [getCornflowerBlue()](#getCornflowerBlue--) | Haal een systeembedefinieerde kleur op. |
| [getCornsilk()](#getCornsilk--) | Haal een systeembedefinieerde kleur op. |
| [getCrimson()](#getCrimson--) | Haal een systeembedefinieerde kleur op. |
| [getCyan()](#getCyan--) | Haal een systeembedefinieerde kleur op. |
| [getDarkBlue()](#getDarkBlue--) | Haal een systeembedefinieerde kleur op. |
| [getDarkCyan()](#getDarkCyan--) | Haal een systeembedefinieerde kleur op. |
| [getDarkGoldenrod()](#getDarkGoldenrod--) | Haal een systeembedefinieerde kleur op. |
| [getDarkGray()](#getDarkGray--) | Haal een systeembedefinieerde kleur op. |
| [getDarkGreen()](#getDarkGreen--) | Haal een systeembedefinieerde kleur op. |
| [getDarkKhaki()](#getDarkKhaki--) | Haal een systeembedefinieerde kleur op. |
| [getDarkMagenta()](#getDarkMagenta--) | Haal een systeembedefinieerde kleur op. |
| [getDarkOliveGreen()](#getDarkOliveGreen--) | Haal een systeembedefinieerde kleur op. |
| [getDarkOrange()](#getDarkOrange--) | Haal een systeembedefinieerde kleur op. |
| [getDarkOrchid()](#getDarkOrchid--) | Haal een systeembedefinieerde kleur op. |
| [getDarkRed()](#getDarkRed--) | Haal een systeembedefinieerde kleur op. |
| [getDarkSalmon()](#getDarkSalmon--) | Haal een systeembedefinieerde kleur op. |
| [getDarkSeaGreen()](#getDarkSeaGreen--) | Haal een systeembedefinieerde kleur op. |
| [getDarkSlateBlue()](#getDarkSlateBlue--) | Haal een systeembedefinieerde kleur op. |
| [getDarkSlateGray()](#getDarkSlateGray--) | Haal een systeembedefinieerde kleur op. |
| [getDarkTurquoise()](#getDarkTurquoise--) | Haal een systeembedefinieerde kleur op. |
| [getDarkViolet()](#getDarkViolet--) | Haal een systeembedefinieerde kleur op. |
| [getDeepPink()](#getDeepPink--) | Haal een systeembedefinieerde kleur op. |
| [getDeepSkyBlue()](#getDeepSkyBlue--) | Haal een systeembedefinieerde kleur op. |
| [getDimGray()](#getDimGray--) | Haal een systeembedefinieerde kleur op. |
| [getDodgerBlue()](#getDodgerBlue--) | Haal een systeembedefinieerde kleur op. |
| [getEmpty()](#getEmpty--) | Haal een systeembedefinieerde lege kleur op. |
| [getFirebrick()](#getFirebrick--) | Haal een systeembedefinieerde kleur op. |
| [getFloralWhite()](#getFloralWhite--) | Haal een systeembedefinieerde kleur op. |
| [getForestGreen()](#getForestGreen--) | Haal een systeembedefinieerde kleur op. |
| [getFuchsia()](#getFuchsia--) | Haal een systeembedefinieerde kleur op. |
| [getG()](#getG--) | Haalt de groene componentwaarde op van dit Color-object. |
| [getGainsboro()](#getGainsboro--) | Haal een systeembedefinieerde kleur op. |
| [getGhostWhite()](#getGhostWhite--) | Haal een systeembedefinieerde kleur op. |
| [getGold()](#getGold--) | Haal een systeembedefinieerde kleur op. |
| [getGoldenrod()](#getGoldenrod--) | Haal een systeembedefinieerde kleur op. |
| [getGray()](#getGray--) | Haal een systeembedefinieerde kleur op. |
| [getGreen()](#getGreen--) | Haal een systeembedefinieerde kleur op. |
| [getGreenYellow()](#getGreenYellow--) | Haal een systeembedefinieerde kleur op. |
| [getHoneydew()](#getHoneydew--) | Haal een systeembedefinieerde kleur op. |
| [getHotPink()](#getHotPink--) | Haal een systeembedefinieerde kleur op. |
| [getIndianRed()](#getIndianRed--) | Haal een systeembedefinieerde kleur op. |
| [getIndigo()](#getIndigo--) | Haal een systeembedefinieerde kleur op. |
| [getIvory()](#getIvory--) | Haal een systeembedefinieerde kleur op. |
| [getKhaki()](#getKhaki--) | Haal een systeembedefinieerde kleur op. |
| [getLavender()](#getLavender--) | Haal een systeembedefinieerde kleur op. |
| [getLavenderBlush()](#getLavenderBlush--) | Haal een systeembedefinieerde kleur op. |
| [getLawnGreen()](#getLawnGreen--) | Haal een systeembedefinieerde kleur op. |
| [getLemonChiffon()](#getLemonChiffon--) | Haal een systeembedefinieerde kleur op. |
| [getLightBlue()](#getLightBlue--) | Haal een systeembedefinieerde kleur op. |
| [getLightCoral()](#getLightCoral--) | Haal een systeembedefinieerde kleur op. |
| [getLightCyan()](#getLightCyan--) | Haal een systeembedefinieerde kleur op. |
| [getLightGoldenrodYellow()](#getLightGoldenrodYellow--) | Haal een systeembedefinieerde kleur op. |
| [getLightGray()](#getLightGray--) | Haal een systeembedefinieerde kleur op. |
| [getLightGreen()](#getLightGreen--) | Haal een systeembedefinieerde kleur op. |
| [getLightPink()](#getLightPink--) | Haal een systeembedefinieerde kleur op. |
| [getLightSalmon()](#getLightSalmon--) | Haal een systeembedefinieerde kleur op. |
| [getLightSeaGreen()](#getLightSeaGreen--) | Haal een systeembedefinieerde kleur op. |
| [getLightSkyBlue()](#getLightSkyBlue--) | Haal een systeembedefinieerde kleur op. |
| [getLightSlateGray()](#getLightSlateGray--) | Haal een systeembedefinieerde kleur op. |
| [getLightSteelBlue()](#getLightSteelBlue--) | Haal een systeembedefinieerde kleur op. |
| [getLightYellow()](#getLightYellow--) | Haal een systeembedefinieerde kleur op. |
| [getLime()](#getLime--) | Haal een systeembedefinieerde kleur op. |
| [getLimeGreen()](#getLimeGreen--) | Haal een systeembedefinieerde kleur op. |
| [getLinen()](#getLinen--) | Haal een systeembedefinieerde kleur op. |
| [getMagenta()](#getMagenta--) | Haal een systeembedefinieerde kleur op. |
| [getMaroon()](#getMaroon--) | Haal een systeembedefinieerde kleur op. |
| [getMediumAquamarine()](#getMediumAquamarine--) | Haal een systeembedefinieerde kleur op. |
| [getMediumBlue()](#getMediumBlue--) | Haal een systeembedefinieerde kleur op. |
| [getMediumOrchid()](#getMediumOrchid--) | Haal een systeembedefinieerde kleur op. |
| [getMediumPurple()](#getMediumPurple--) | Haal een systeembedefinieerde kleur op. |
| [getMediumSeaGreen()](#getMediumSeaGreen--) | Haal een systeembedefinieerde kleur op. |
| [getMediumSlateBlue()](#getMediumSlateBlue--) | Haal een systeembedefinieerde kleur op. |
| [getMediumSpringGreen()](#getMediumSpringGreen--) | Haal een systeembedefinieerde kleur op. |
| [getMediumTurquoise()](#getMediumTurquoise--) | Haal een systeembedefinieerde kleur op. |
| [getMediumVioletRed()](#getMediumVioletRed--) | Haal een systeembedefinieerde kleur op. |
| [getMidnightBlue()](#getMidnightBlue--) | Haal een systeembedefinieerde kleur op. |
| [getMintCream()](#getMintCream--) | Haal een systeembedefinieerde kleur op. |
| [getMistyRose()](#getMistyRose--) | Haal een systeembedefinieerde kleur op. |
| [getMoccasin()](#getMoccasin--) | Haal een systeembedefinieerde kleur op. |
| [getNavajoWhite()](#getNavajoWhite--) | Haal een systeembedefinieerde kleur op. |
| [getNavy()](#getNavy--) | Haal een systeembedefinieerde kleur op. |
| [getOldLace()](#getOldLace--) | Haal een systeembedefinieerde kleur op. |
| [getOlive()](#getOlive--) | Haal een systeembedefinieerde kleur op. |
| [getOliveDrab()](#getOliveDrab--) | Haal een systeembedefinieerde kleur op. |
| [getOrange()](#getOrange--) | Haal een systeembedefinieerde kleur op. |
| [getOrangeRed()](#getOrangeRed--) | Haal een systeembedefinieerde kleur op. |
| [getOrchid()](#getOrchid--) | Haal een systeembedefinieerde kleur op. |
| [getPaleGoldenrod()](#getPaleGoldenrod--) | Haal een systeembedefinieerde kleur op. |
| [getPaleGreen()](#getPaleGreen--) | Haal een systeembedefinieerde kleur op. |
| [getPaleTurquoise()](#getPaleTurquoise--) | Haal een systeembedefinieerde kleur op. |
| [getPaleVioletRed()](#getPaleVioletRed--) | Haal een systeembedefinieerde kleur op. |
| [getPapayaWhip()](#getPapayaWhip--) | Haal een systeembedefinieerde kleur op. |
| [getPeachPuff()](#getPeachPuff--) | Haal een systeembedefinieerde kleur op. |
| [getPeru()](#getPeru--) | Haal een systeembedefinieerde kleur op. |
| [getPink()](#getPink--) | Haal een systeembedefinieerde kleur op. |
| [getPlum()](#getPlum--) | Haal een systeembedefinieerde kleur op. |
| [getPowderBlue()](#getPowderBlue--) | Haal een systeembedefinieerde kleur op. |
| [getPurple()](#getPurple--) | Haal een systeembedefinieerde kleur op. |
| [getR()](#getR--) | Haalt de rode componentwaarde op van dit Color-object. |
| [getRed()](#getRed--) | Haal een systeembedefinieerde kleur op. |
| [getRosyBrown()](#getRosyBrown--) | Haal een systeembedefinieerde kleur op. |
| [getRoyalBlue()](#getRoyalBlue--) | Haal een systeembedefinieerde kleur op. |
| [getSaddleBrown()](#getSaddleBrown--) | Haal een systeembedefinieerde kleur op. |
| [getSalmon()](#getSalmon--) | Haal een systeembedefinieerde kleur op. |
| [getSandyBrown()](#getSandyBrown--) | Haal een systeembedefinieerde kleur op. |
| [getSeaGreen()](#getSeaGreen--) | Haal een systeembedefinieerde kleur op. |
| [getSeaShell()](#getSeaShell--) | Haal een systeembedefinieerde kleur op. |
| [getSienna()](#getSienna--) | Haal een systeembedefinieerde kleur op. |
| [getSilver()](#getSilver--) | Haal een systeembedefinieerde kleur op. |
| [getSkyBlue()](#getSkyBlue--) | Haal een systeembedefinieerde kleur op. |
| [getSlateBlue()](#getSlateBlue--) | Haal een systeembedefinieerde kleur op. |
| [getSlateGray()](#getSlateGray--) | Haal een systeembedefinieerde kleur op. |
| [getSnow()](#getSnow--) | Haal een systeembedefinieerde kleur op. |
| [getSpringGreen()](#getSpringGreen--) | Haal een systeembedefinieerde kleur op. |
| [getSteelBlue()](#getSteelBlue--) | Haal een systeembedefinieerde kleur op. |
| [getTan()](#getTan--) | Haal een systeembedefinieerde kleur op. |
| [getTeal()](#getTeal--) | Haal een systeembedefinieerde kleur op. |
| [getThistle()](#getThistle--) | Haal een systeembedefinieerde kleur op. |
| [getTomato()](#getTomato--) | Haal een systeembedefinieerde kleur op. |
| [getTransparent()](#getTransparent--) | Haal een systeembedefinieerde kleur op. |
| [getTurquoise()](#getTurquoise--) | Haal een systeembedefinieerde kleur op. |
| [getViolet()](#getViolet--) | Haal een systeembedefinieerde kleur op. |
| [getWheat()](#getWheat--) | Haal een systeembedefinieerde kleur op. |
| [getWhite()](#getWhite--) | Haal een systeembedefinieerde kleur op. |
| [getWhiteSmoke()](#getWhiteSmoke--) | Haal een systeembedefinieerde kleur op. |
| [getYellow()](#getYellow--) | Haal een systeembedefinieerde kleur op. |
| [getYellowGreen()](#getYellowGreen--) | Haal een systeembedefinieerde kleur op. |
| [hashCode()](#hashCode--) | Retourneert een hashcode voor dit Color-object. |
| [isEmpty()](#isEmpty--) | Specificeert of dit Color-object niet is geïnitialiseerd. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toArgb()](#toArgb--) | Haalt de 32-bits ARGB-waarde op van dit Color-object. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Color() {#Color--}
```
public Color()
```


constructorfunctie

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Test of het opgegeven object een Color-object is en gelijk is aan dit object.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| obj | java.lang.Object | Het object om te testen. |

**Returns:**
boolean - true als obj een Color-object is en gelijk aan dit Color-object; anders false.
### fromArgb(int argb) {#fromArgb-int-}
```
public static Color fromArgb(int argb)
```


Maakt een Color-object aan vanuit een 32-bits ARGB-waarde.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| argb | int | Een waarde die de 32-bits ARGB-waarde specificeert. |

**Returns:**
[Color](../../com.aspose.diagram/color) - The Color object that this method creates.
### fromArgb(int red, int green, int blue) {#fromArgb-int-int-int-}
```
public static Color fromArgb(int red, int green, int blue)
```


Maakt een Color-object aan vanuit de opgegeven 8-bits kleurwaarden (rood, groen en blauw). De alpha-waarde is impliciet 255 (volledig ondoorzichtig). Hoewel deze methode toestaat dat een 32-bits waarde wordt doorgegeven voor elke kleurcomponent, is de waarde van elke component beperkt tot 8 bits.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rood | int | De rode componentwaarde voor het nieuwe Color-object. Geldige waarden zijn 0 tot en met 255. |
| groen | int | De groene componentwaarde voor het nieuwe Color-object. Geldige waarden zijn 0 tot en met 255. |
| blauw | int | De blauwe componentwaarde voor het nieuwe Color-object. Geldige waarden zijn 0 tot en met 255. |

**Returns:**
[Color](../../com.aspose.diagram/color) - The Color object that this method creates.
### fromArgb(int alpha, int red, int green, int blue) {#fromArgb-int-int-int-int-}
```
public static Color fromArgb(int alpha, int red, int green, int blue)
```


Maakt een Color-object aan op basis van de vier ARGB-componenten (alpha, rood, groen en blauw) waarden. Hoewel deze methode een 32-bit waarde voor elke component toestaat, is de waarde van elke component beperkt tot 8 bits.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| alpha | int | De alfacomponent. Geldige waarden zijn 0 tot en met 255. |
| rood | int | De rode component. Geldige waarden zijn 0 tot en met 255. |
| groen | int | De groene component. Geldige waarden zijn 0 tot en met 255. |
| blauw | int | De blauwe component. Geldige waarden zijn 0 tot en met 255. |

**Returns:**
[Color](../../com.aspose.diagram/color) - The Color object that this method creates.
### getA() {#getA--}
```
public byte getA()
```


Haalt de alfa-componentwaarde op van dit Color-object.

**Returns:**
byte - De alfacomponentwaarde van dit Color-object.
### getAliceBlue() {#getAliceBlue--}
```
public static Color getAliceBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getAntiqueWhite() {#getAntiqueWhite--}
```
public static Color getAntiqueWhite()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getAqua() {#getAqua--}
```
public static Color getAqua()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getAquamarine() {#getAquamarine--}
```
public static Color getAquamarine()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getAzure() {#getAzure--}
```
public static Color getAzure()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getB() {#getB--}
```
public byte getB()
```


Haalt de blauwe componentwaarde op van dit Color-object.

**Returns:**
byte - De blauwe componentwaarde van dit Color-object.
### getBeige() {#getBeige--}
```
public static Color getBeige()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getBisque() {#getBisque--}
```
public static Color getBisque()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getBlack() {#getBlack--}
```
public static Color getBlack()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getBlanchedAlmond() {#getBlanchedAlmond--}
```
public static Color getBlanchedAlmond()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getBlue() {#getBlue--}
```
public static Color getBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getBlueViolet() {#getBlueViolet--}
```
public static Color getBlueViolet()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getBrown() {#getBrown--}
```
public static Color getBrown()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getBurlyWood() {#getBurlyWood--}
```
public static Color getBurlyWood()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getCadetBlue() {#getCadetBlue--}
```
public static Color getCadetBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getChartreuse() {#getChartreuse--}
```
public static Color getChartreuse()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getChocolate() {#getChocolate--}
```
public static Color getChocolate()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCoral() {#getCoral--}
```
public static Color getCoral()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getCornflowerBlue() {#getCornflowerBlue--}
```
public static Color getCornflowerBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getCornsilk() {#getCornsilk--}
```
public static Color getCornsilk()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getCrimson() {#getCrimson--}
```
public static Color getCrimson()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getCyan() {#getCyan--}
```
public static Color getCyan()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkBlue() {#getDarkBlue--}
```
public static Color getDarkBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkCyan() {#getDarkCyan--}
```
public static Color getDarkCyan()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkGoldenrod() {#getDarkGoldenrod--}
```
public static Color getDarkGoldenrod()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkGray() {#getDarkGray--}
```
public static Color getDarkGray()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkGreen() {#getDarkGreen--}
```
public static Color getDarkGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkKhaki() {#getDarkKhaki--}
```
public static Color getDarkKhaki()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkMagenta() {#getDarkMagenta--}
```
public static Color getDarkMagenta()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkOliveGreen() {#getDarkOliveGreen--}
```
public static Color getDarkOliveGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkOrange() {#getDarkOrange--}
```
public static Color getDarkOrange()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkOrchid() {#getDarkOrchid--}
```
public static Color getDarkOrchid()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkRed() {#getDarkRed--}
```
public static Color getDarkRed()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkSalmon() {#getDarkSalmon--}
```
public static Color getDarkSalmon()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkSeaGreen() {#getDarkSeaGreen--}
```
public static Color getDarkSeaGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkSlateBlue() {#getDarkSlateBlue--}
```
public static Color getDarkSlateBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkSlateGray() {#getDarkSlateGray--}
```
public static Color getDarkSlateGray()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkTurquoise() {#getDarkTurquoise--}
```
public static Color getDarkTurquoise()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDarkViolet() {#getDarkViolet--}
```
public static Color getDarkViolet()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDeepPink() {#getDeepPink--}
```
public static Color getDeepPink()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDeepSkyBlue() {#getDeepSkyBlue--}
```
public static Color getDeepSkyBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDimGray() {#getDimGray--}
```
public static Color getDimGray()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getDodgerBlue() {#getDodgerBlue--}
```
public static Color getDodgerBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getEmpty() {#getEmpty--}
```
public static Color getEmpty()
```


Haal een systeembedefinieerde lege kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getFirebrick() {#getFirebrick--}
```
public static Color getFirebrick()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getFloralWhite() {#getFloralWhite--}
```
public static Color getFloralWhite()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getForestGreen() {#getForestGreen--}
```
public static Color getForestGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getFuchsia() {#getFuchsia--}
```
public static Color getFuchsia()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getG() {#getG--}
```
public byte getG()
```


Haalt de groene componentwaarde op van dit Color-object.

**Returns:**
byte - De groene componentwaarde van dit Color-object.
### getGainsboro() {#getGainsboro--}
```
public static Color getGainsboro()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getGhostWhite() {#getGhostWhite--}
```
public static Color getGhostWhite()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getGold() {#getGold--}
```
public static Color getGold()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getGoldenrod() {#getGoldenrod--}
```
public static Color getGoldenrod()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getGray() {#getGray--}
```
public static Color getGray()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getGreen() {#getGreen--}
```
public static Color getGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getGreenYellow() {#getGreenYellow--}
```
public static Color getGreenYellow()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getHoneydew() {#getHoneydew--}
```
public static Color getHoneydew()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getHotPink() {#getHotPink--}
```
public static Color getHotPink()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getIndianRed() {#getIndianRed--}
```
public static Color getIndianRed()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getIndigo() {#getIndigo--}
```
public static Color getIndigo()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getIvory() {#getIvory--}
```
public static Color getIvory()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getKhaki() {#getKhaki--}
```
public static Color getKhaki()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLavender() {#getLavender--}
```
public static Color getLavender()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLavenderBlush() {#getLavenderBlush--}
```
public static Color getLavenderBlush()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLawnGreen() {#getLawnGreen--}
```
public static Color getLawnGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLemonChiffon() {#getLemonChiffon--}
```
public static Color getLemonChiffon()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightBlue() {#getLightBlue--}
```
public static Color getLightBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightCoral() {#getLightCoral--}
```
public static Color getLightCoral()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightCyan() {#getLightCyan--}
```
public static Color getLightCyan()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightGoldenrodYellow() {#getLightGoldenrodYellow--}
```
public static Color getLightGoldenrodYellow()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightGray() {#getLightGray--}
```
public static Color getLightGray()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightGreen() {#getLightGreen--}
```
public static Color getLightGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightPink() {#getLightPink--}
```
public static Color getLightPink()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightSalmon() {#getLightSalmon--}
```
public static Color getLightSalmon()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightSeaGreen() {#getLightSeaGreen--}
```
public static Color getLightSeaGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightSkyBlue() {#getLightSkyBlue--}
```
public static Color getLightSkyBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightSlateGray() {#getLightSlateGray--}
```
public static Color getLightSlateGray()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightSteelBlue() {#getLightSteelBlue--}
```
public static Color getLightSteelBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLightYellow() {#getLightYellow--}
```
public static Color getLightYellow()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLime() {#getLime--}
```
public static Color getLime()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLimeGreen() {#getLimeGreen--}
```
public static Color getLimeGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getLinen() {#getLinen--}
```
public static Color getLinen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMagenta() {#getMagenta--}
```
public static Color getMagenta()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMaroon() {#getMaroon--}
```
public static Color getMaroon()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMediumAquamarine() {#getMediumAquamarine--}
```
public static Color getMediumAquamarine()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMediumBlue() {#getMediumBlue--}
```
public static Color getMediumBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMediumOrchid() {#getMediumOrchid--}
```
public static Color getMediumOrchid()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMediumPurple() {#getMediumPurple--}
```
public static Color getMediumPurple()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMediumSeaGreen() {#getMediumSeaGreen--}
```
public static Color getMediumSeaGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMediumSlateBlue() {#getMediumSlateBlue--}
```
public static Color getMediumSlateBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMediumSpringGreen() {#getMediumSpringGreen--}
```
public static Color getMediumSpringGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMediumTurquoise() {#getMediumTurquoise--}
```
public static Color getMediumTurquoise()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMediumVioletRed() {#getMediumVioletRed--}
```
public static Color getMediumVioletRed()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMidnightBlue() {#getMidnightBlue--}
```
public static Color getMidnightBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMintCream() {#getMintCream--}
```
public static Color getMintCream()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMistyRose() {#getMistyRose--}
```
public static Color getMistyRose()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getMoccasin() {#getMoccasin--}
```
public static Color getMoccasin()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getNavajoWhite() {#getNavajoWhite--}
```
public static Color getNavajoWhite()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getNavy() {#getNavy--}
```
public static Color getNavy()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getOldLace() {#getOldLace--}
```
public static Color getOldLace()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getOlive() {#getOlive--}
```
public static Color getOlive()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getOliveDrab() {#getOliveDrab--}
```
public static Color getOliveDrab()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getOrange() {#getOrange--}
```
public static Color getOrange()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getOrangeRed() {#getOrangeRed--}
```
public static Color getOrangeRed()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getOrchid() {#getOrchid--}
```
public static Color getOrchid()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPaleGoldenrod() {#getPaleGoldenrod--}
```
public static Color getPaleGoldenrod()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPaleGreen() {#getPaleGreen--}
```
public static Color getPaleGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPaleTurquoise() {#getPaleTurquoise--}
```
public static Color getPaleTurquoise()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPaleVioletRed() {#getPaleVioletRed--}
```
public static Color getPaleVioletRed()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPapayaWhip() {#getPapayaWhip--}
```
public static Color getPapayaWhip()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPeachPuff() {#getPeachPuff--}
```
public static Color getPeachPuff()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPeru() {#getPeru--}
```
public static Color getPeru()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPink() {#getPink--}
```
public static Color getPink()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPlum() {#getPlum--}
```
public static Color getPlum()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPowderBlue() {#getPowderBlue--}
```
public static Color getPowderBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getPurple() {#getPurple--}
```
public static Color getPurple()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getR() {#getR--}
```
public byte getR()
```


Haalt de rode componentwaarde op van dit Color-object.

**Returns:**
byte - De rode componentwaarde van dit Color-object.
### getRed() {#getRed--}
```
public static Color getRed()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getRosyBrown() {#getRosyBrown--}
```
public static Color getRosyBrown()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getRoyalBlue() {#getRoyalBlue--}
```
public static Color getRoyalBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSaddleBrown() {#getSaddleBrown--}
```
public static Color getSaddleBrown()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSalmon() {#getSalmon--}
```
public static Color getSalmon()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSandyBrown() {#getSandyBrown--}
```
public static Color getSandyBrown()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSeaGreen() {#getSeaGreen--}
```
public static Color getSeaGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSeaShell() {#getSeaShell--}
```
public static Color getSeaShell()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSienna() {#getSienna--}
```
public static Color getSienna()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSilver() {#getSilver--}
```
public static Color getSilver()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSkyBlue() {#getSkyBlue--}
```
public static Color getSkyBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSlateBlue() {#getSlateBlue--}
```
public static Color getSlateBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSlateGray() {#getSlateGray--}
```
public static Color getSlateGray()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSnow() {#getSnow--}
```
public static Color getSnow()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSpringGreen() {#getSpringGreen--}
```
public static Color getSpringGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getSteelBlue() {#getSteelBlue--}
```
public static Color getSteelBlue()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getTan() {#getTan--}
```
public static Color getTan()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getTeal() {#getTeal--}
```
public static Color getTeal()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getThistle() {#getThistle--}
```
public static Color getThistle()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getTomato() {#getTomato--}
```
public static Color getTomato()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getTransparent() {#getTransparent--}
```
public static Color getTransparent()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getTurquoise() {#getTurquoise--}
```
public static Color getTurquoise()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getViolet() {#getViolet--}
```
public static Color getViolet()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getWheat() {#getWheat--}
```
public static Color getWheat()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getWhite() {#getWhite--}
```
public static Color getWhite()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getWhiteSmoke() {#getWhiteSmoke--}
```
public static Color getWhiteSmoke()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getYellow() {#getYellow--}
```
public static Color getYellow()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### getYellowGreen() {#getYellowGreen--}
```
public static Color getYellowGreen()
```


Haal een systeembedefinieerde kleur op.

**Returns:**
[Color](../../com.aspose.diagram/color) - A Color object representing a system-defined color.
### hashCode() {#hashCode--}
```
public int hashCode()
```


Retourneert een hashcode voor dit Color-object.

**Returns:**
int - Een geheel getal dat de hashcode voor dit Color-object specificeert.
### isEmpty() {#isEmpty--}
```
public boolean isEmpty()
```


Specificeert of dit Color-object niet is geïnitialiseerd.

**Returns:**
boolean - Deze eigenschap retourneert true als deze kleur niet is geïnitialiseerd; anders false.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### toArgb() {#toArgb--}
```
public int toArgb()
```


Haalt de 32-bits ARGB-waarde op van dit Color-object.

**Returns:**
int - De 32-bit ARGB-waarde van dit Color-object.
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
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

