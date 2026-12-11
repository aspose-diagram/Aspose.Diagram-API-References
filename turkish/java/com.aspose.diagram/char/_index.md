---
title: "Char"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Şekil metninin biçimlendirme özelliklerini, örneğin yazı tipi rengi, metin stili, büyük/küçük harf, temel çizgiye göre konum ve punto boyutu gibi, içerir."
type: docs
weight: 47
url: /tr/java/com.aspose.diagram/char/
---

**Inheritance:**
java.lang.Object
```
public class Char
```

Şeklin metni için yazı tipi, renk, metin stili, büyük/küçük harf, temel çizgiye göre konum ve punto gibi biçimlendirme özelliklerini içerir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Char()](#Char--) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAsianFont()](#getAsianFont--) | Asya karakterleri içeren metni biçimlendirmek için kullanılan yazı tipinin kimlik numarasını belirtir. |
| [getAsianFontName()](#getAsianFontName--) | Metni biçimlendirmek için kullanılan yazı tipinin Asya yazı tipi adını belirtir. Visio 2013 için kullanılır. |
| [getCase()](#getCase--) | Bir şeklin metninin büyük/küçük harf durumunu belirler. |
| [getClass()](#getClass--) |  |
| [getColor()](#getColor--) | Bir Char öğesinde bulunduğunda, Color öğesidir. |
| [getColorTrans()](#getColorTrans--) | Bir katmanın veya şeklin metin renginin şeffaflık derecesini belirler; 0 (tamamen opak) ile 1 (tamamen şeffaf) arasında. |
| [getComplexScriptFont()](#getComplexScriptFont--) | Karmaşık betik karakterlerinden oluşan metni biçimlendirmek için kullanılan yazı tipinin numarasını içerir. |
| [getComplexScriptFontName()](#getComplexScriptFontName--) | It specified the ComplexScript font name of the font used to format the text. Visio 2013 için kullanılmaktadır. |
| [getComplexScriptSize()](#getComplexScriptSize--) | The size of the font used to format text composed of complex script characters. |
| [getDblUnderline()](#getDblUnderline--) | Specifies whether the range of text has a double underline below it. |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getDoubleStrikethrough()](#getDoubleStrikethrough--) | Determines whether text is formatted as double strikethrough. |
| [getFont()](#getFont--) | Specifies the ID number of the font used to format the text. |
| [getFontName()](#getFontName--) | It specified the font name of the font used to format the text. Visio 2013 için kullanılmaktadır. |
| [getFontScale()](#getFontScale--) | Specifies the font width. |
| [getHighlight()](#getHighlight--) | It specified highlight. |
| [getIX()](#getIX--) | Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi. |
| [getLangID()](#getLangID--) | Hücre formülü, metin, özel özellik veya yorumun girildiği dilin yerel kimliğini (LCID) gösterir. |
| [getLetterspace()](#getLetterspace--) | Specifies the amount of space between two or more characters. |
| [getLocale()](#getLocale--) | It specified the locale of the text run for spell-checking purposes. |
| [getLocalizeFont()](#getLocalizeFont--) | Şekil metninin yerelleştirilip (başka bir dile çevrilip) çevrilip çevrilmeyeceğini belirtir. |
| [getOverline()](#getOverline--) | Specifies whether the text has a line above it. |
| [getPerpendicular()](#getPerpendicular--) | It specified whether a text field appears perpendicular to the other text in a text block. |
| [getPos()](#getPos--) | Şeklin metninin taban çizgisine göre konumunu belirtir. |
| [getRTLText()](#getRTLText--) | Determines if the text direction of the current character run is left to right or right to left. |
| [getSize()](#getSize--) | Specifies the size of the text in the shape's text block. |
| [getStrikethru()](#getStrikethru--) | Specifies whether the text is formatted as strikethrough. |
| [getStyle()](#getStyle--) | Şeklin metin bloğundaki bir metin aralığına uygulanan karakter biçimlendirmesini belirtir. |
| [getUseVertical()](#getUseVertical--) | Determines whether the character run is vertical or horizontal. |
| [hashCode()](#hashCode--) |  |
| [isBold()](#isBold--) | Indicating whether the font is bold. |
| [isDoubleStrikethrough()](#isDoubleStrikethrough--) | Indicating whether the font is doubleStrikethrough. |
| [isDoubleUnderline()](#isDoubleUnderline--) | Indicating whether the font is double underline. |
| [isItalic()](#isItalic--) | Indicating whether the font is italic. |
| [isStrikethrough()](#isStrikethrough--) | Indicating whether the font is strikethrough. |
| [isSubscript()](#isSubscript--) | Indicating whether the font is subscript. |
| [isSuperscript()](#isSuperscript--) | Indicating whether the font is superscript. |
| [isUnderline()](#isUnderline--) | Indicating whether the font is underline. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAsianFont(IntValue value)](#setAsianFont-com.aspose.diagram.IntValue-) | For the description of this property, please see [getAsianFont()](../../com.aspose.diagram/char\#getAsianFont--) |
| [setAsianFontName(StrValue value)](#setAsianFontName-com.aspose.diagram.StrValue-) | Bu özelliğin açıklaması için lütfen [getAsianFontName()](../../com.aspose.diagram/char\#getAsianFontName--) adresine bakın. |
| [setCase(Case value)](#setCase-com.aspose.diagram.Case-) | Bu özelliğin açıklaması için lütfen [getCase()](../../com.aspose.diagram/char\#getCase--) adresine bakın. |
| [setColor(ColorValue value)](#setColor-com.aspose.diagram.ColorValue-) | Bu özelliğin açıklaması için lütfen [getColor()](../../com.aspose.diagram/char\#getColor--) adresine bakın. |
| [setColorTrans(DoubleValue value)](#setColorTrans-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getColorTrans()](../../com.aspose.diagram/char\#getColorTrans--) adresine bakın. |
| [setComplexScriptFont(IntValue value)](#setComplexScriptFont-com.aspose.diagram.IntValue-) | Bu özelliğin açıklaması için lütfen [getComplexScriptFont()](../../com.aspose.diagram/char\#getComplexScriptFont--) adresine bakın. |
| [setComplexScriptFontName(StrValue value)](#setComplexScriptFontName-com.aspose.diagram.StrValue-) | Bu özelliğin açıklaması için lütfen [getComplexScriptFontName()](../../com.aspose.diagram/char\#getComplexScriptFontName--) adresine bakın. |
| [setComplexScriptSize(DoubleValue value)](#setComplexScriptSize-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getComplexScriptSize()](../../com.aspose.diagram/char\#getComplexScriptSize--) adresine bakın. |
| [setDblUnderline(BoolValue value)](#setDblUnderline-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getDblUnderline()](../../com.aspose.diagram/char\#getDblUnderline--) adresine bakın. |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/char\#getDel--) adresine bakın. |
| [setDoubleStrikethrough(BoolValue value)](#setDoubleStrikethrough-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getDoubleStrikethrough()](../../com.aspose.diagram/char\#getDoubleStrikethrough--) adresine bakın. |
| [setFont(IntValue value)](#setFont-com.aspose.diagram.IntValue-) | Bu özelliğin açıklaması için lütfen [getFont()](../../com.aspose.diagram/char\#getFont--) adresine bakın. |
| [setFontName(StrValue value)](#setFontName-com.aspose.diagram.StrValue-) | Bu özelliğin açıklaması için lütfen [getFontName()](../../com.aspose.diagram/char\#getFontName--) adresine bakın. |
| [setFontScale(DoubleValue value)](#setFontScale-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getFontScale()](../../com.aspose.diagram/char\#getFontScale--) adresine bakın. |
| [setHighlight(BoolValue value)](#setHighlight-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getHighlight()](../../com.aspose.diagram/char\#getHighlight--) adresine bakın. |
| [setIX(int value)](#setIX-int-) | Bu özelliğin açıklaması için lütfen [getIX()](../../com.aspose.diagram/char\#getIX--) adresine bakın. |
| [setLangID(IntValue value)](#setLangID-com.aspose.diagram.IntValue-) | Bu özelliğin açıklaması için lütfen [getLangID()](../../com.aspose.diagram/char\#getLangID--) adresine bakın. |
| [setLetterspace(DoubleValue value)](#setLetterspace-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getLetterspace()](../../com.aspose.diagram/char\#getLetterspace--) adresine bakın. |
| [setLocale(StrValue value)](#setLocale-com.aspose.diagram.StrValue-) | Bu özelliğin açıklaması için lütfen [getLocale()](../../com.aspose.diagram/char\#getLocale--) adresine bakın. |
| [setLocalizeFont(LocalizeFont value)](#setLocalizeFont-com.aspose.diagram.LocalizeFont-) | Bu özelliğin açıklaması için lütfen [getLocalizeFont()](../../com.aspose.diagram/char\#getLocalizeFont--) adresine bakın. |
| [setOverline(BoolValue value)](#setOverline-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getOverline()](../../com.aspose.diagram/char\#getOverline--) adresine bakın. |
| [setPerpendicular(StrValue value)](#setPerpendicular-com.aspose.diagram.StrValue-) | Bu özelliğin açıklaması için lütfen [getPerpendicular()](../../com.aspose.diagram/char\#getPerpendicular--) adresine bakın. |
| [setPos(Pos value)](#setPos-com.aspose.diagram.Pos-) | Bu özelliğin açıklaması için lütfen [getPos()](../../com.aspose.diagram/char\#getPos--) adresine bakın. |
| [setRTLText(BoolValue value)](#setRTLText-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getRTLText()](../../com.aspose.diagram/char\#getRTLText--) adresine bakın. |
| [setSize(DoubleValue value)](#setSize-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getSize()](../../com.aspose.diagram/char\#getSize--) adresine bakın. |
| [setStrikethru(BoolValue value)](#setStrikethru-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getStrikethru()](../../com.aspose.diagram/char\#getStrikethru--) adresine bakın. |
| [setStyle(Style value)](#setStyle-com.aspose.diagram.Style-) | Bu özelliğin açıklaması için lütfen [getStyle()](../../com.aspose.diagram/char\#getStyle--) adresine bakın |
| [setUseVertical(BoolValue value)](#setUseVertical-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getUseVertical()](../../com.aspose.diagram/char\#getUseVertical--) adresine bakın |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Char() {#Char--}
```
public Char()
```


Yapıcı.

### deepClone() {#deepClone--}
```
public Object deepClone()
```


Bu örneğin derin bir kopyasını oluşturur.

**Returns:**
java.lang.Object -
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
### getAsianFont() {#getAsianFont--}
```
public IntValue getAsianFont()
```


Asya karakterleri içeren metni biçimlendirmek için kullanılan yazı tipinin kimlik numarasını belirtir.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getAsianFontName() {#getAsianFontName--}
```
public StrValue getAsianFontName()
```


Metni biçimlendirmek için kullanılan yazı tipinin Asya yazı tipi adını belirtir. Visio 2013 için kullanılır.

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getCase() {#getCase--}
```
public Case getCase()
```


Bir şeklin metninin büyük/küçük harf durumunu belirler.

**Returns:**
[Case](../../com.aspose.diagram/case)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColor() {#getColor--}
```
public ColorValue getColor()
```


Bir Char öğesinde bulunduğunda, Color öğesidir.

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getColorTrans() {#getColorTrans--}
```
public DoubleValue getColorTrans()
```


Bir katmanın veya şeklin metin renginin şeffaflık derecesini belirler; 0 (tamamen opak) ile 1 (tamamen şeffaf) arasında.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getComplexScriptFont() {#getComplexScriptFont--}
```
public IntValue getComplexScriptFont()
```


Karmaşık betik karakterlerinden oluşan metni biçimlendirmek için kullanılan yazı tipinin numarasını içerir. Karmaşık betikler, karakterlerinin bağlama veya şekillendirme gerektirdiği diller olup, sağdan sola diller (Arapça, Farsça, İbranice ve Urduca) ve çeşitli Güney Asya dillerini içerir.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getComplexScriptFontName() {#getComplexScriptFontName--}
```
public StrValue getComplexScriptFontName()
```


It specified the ComplexScript font name of the font used to format the text. Visio 2013 için kullanılmaktadır.

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getComplexScriptSize() {#getComplexScriptSize--}
```
public DoubleValue getComplexScriptSize()
```


Karmaşık betik karakterlerinden oluşan metni biçimlendirmek için kullanılan yazı tipinin boyutudur. Karmaşık betikler, karakterlerinin bağlama veya şekillendirme gerektirdiği diller olup, sağdan sola diller (Arapça, Farsça, İbranice ve Urduca) ve çeşitli Güney Asya dillerini içerir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDblUnderline() {#getDblUnderline--}
```
public BoolValue getDblUnderline()
```


Specifies whether the range of text has a double underline below it.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getDel() {#getDel--}
```
public int getDel()
```


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getDoubleStrikethrough() {#getDoubleStrikethrough--}
```
public BoolValue getDoubleStrikethrough()
```


Determines whether text is formatted as double strikethrough.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getFont() {#getFont--}
```
public IntValue getFont()
```


Specifies the ID number of the font used to format the text.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getFontName() {#getFontName--}
```
public StrValue getFontName()
```


It specified the font name of the font used to format the text. Visio 2013 için kullanılmaktadır.

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getFontScale() {#getFontScale--}
```
public DoubleValue getFontScale()
```


Specifies the font width.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getHighlight() {#getHighlight--}
```
public BoolValue getHighlight()
```


It specified highlight.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getIX() {#getIX--}
```
public int getIX()
```


Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi.

**Returns:**
int
### getLangID() {#getLangID--}
```
public IntValue getLangID()
```


Hücre formülünün, metnin, özel özelliğin veya yorumun girildiği dilin yerel kimliğini (LCID) gösterir. Microsoft Office uygulamaları tarafından desteklenen dillerin ve ilgili dil kimliklerinin listesi için DocLangID öğesine bakın.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getLetterspace() {#getLetterspace--}
```
public DoubleValue getLetterspace()
```


İki veya daha fazla karakter arasındaki boşluk miktarını belirtir. Boşluk, 1/20 puanlık artışlarla eklenebilir veya çıkarılabilir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLocale() {#getLocale--}
```
public StrValue getLocale()
```


It specified the locale of the text run for spell-checking purposes.

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getLocalizeFont() {#getLocalizeFont--}
```
public LocalizeFont getLocalizeFont()
```


Şekil metninin yerelleştirilip (başka bir dile çevrilip) çevrilip çevrilmeyeceğini belirtir.

**Returns:**
[LocalizeFont](../../com.aspose.diagram/localizefont)
### getOverline() {#getOverline--}
```
public BoolValue getOverline()
```


Specifies whether the text has a line above it.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPerpendicular() {#getPerpendicular--}
```
public StrValue getPerpendicular()
```


It specified whether a text field appears perpendicular to the other text in a text block.

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getPos() {#getPos--}
```
public Pos getPos()
```


Şeklin metninin taban çizgisine göre konumunu belirtir.

**Returns:**
[Pos](../../com.aspose.diagram/pos)
### getRTLText() {#getRTLText--}
```
public BoolValue getRTLText()
```


Determines if the text direction of the current character run is left to right or right to left.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getSize() {#getSize--}
```
public DoubleValue getSize()
```


Specifies the size of the text in the shape's text block.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getStrikethru() {#getStrikethru--}
```
public BoolValue getStrikethru()
```


Specifies whether the text is formatted as strikethrough.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getStyle() {#getStyle--}
```
public Style getStyle()
```


Şeklin metin bloğundaki bir metin aralığına uygulanan karakter biçimlendirmesini belirtir.

**Returns:**
[Style](../../com.aspose.diagram/style)
### getUseVertical() {#getUseVertical--}
```
public BoolValue getUseVertical()
```


Determines whether the character run is vertical or horizontal.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isBold() {#isBold--}
```
public boolean isBold()
```


Indicating whether the font is bold.

**Returns:**
boolean
### isDoubleStrikethrough() {#isDoubleStrikethrough--}
```
public boolean isDoubleStrikethrough()
```


Indicating whether the font is doubleStrikethrough.

**Returns:**
boolean
### isDoubleUnderline() {#isDoubleUnderline--}
```
public boolean isDoubleUnderline()
```


Indicating whether the font is double underline.

**Returns:**
boolean
### isItalic() {#isItalic--}
```
public boolean isItalic()
```


Indicating whether the font is italic.

**Returns:**
boolean
### isStrikethrough() {#isStrikethrough--}
```
public boolean isStrikethrough()
```


Indicating whether the font is strikethrough.

**Returns:**
boolean
### isSubscript() {#isSubscript--}
```
public boolean isSubscript()
```


Indicating whether the font is subscript.

**Returns:**
boolean
### isSuperscript() {#isSuperscript--}
```
public boolean isSuperscript()
```


Indicating whether the font is superscript.

**Returns:**
boolean
### isUnderline() {#isUnderline--}
```
public boolean isUnderline()
```


Indicating whether the font is underline.

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAsianFont(IntValue value) {#setAsianFont-com.aspose.diagram.IntValue-}
```
public void setAsianFont(IntValue value)
```


For the description of this property, please see [getAsianFont()](../../com.aspose.diagram/char\#getAsianFont--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setAsianFontName(StrValue value) {#setAsianFontName-com.aspose.diagram.StrValue-}
```
public void setAsianFontName(StrValue value)
```


Bu özelliğin açıklaması için lütfen [getAsianFontName()](../../com.aspose.diagram/char\#getAsianFontName--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StrValue](../../com.aspose.diagram/strvalue) |  |

### setCase(Case value) {#setCase-com.aspose.diagram.Case-}
```
public void setCase(Case value)
```


Bu özelliğin açıklaması için lütfen [getCase()](../../com.aspose.diagram/char\#getCase--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Case](../../com.aspose.diagram/case) |  |

### setColor(ColorValue value) {#setColor-com.aspose.diagram.ColorValue-}
```
public void setColor(ColorValue value)
```


Bu özelliğin açıklaması için lütfen [getColor()](../../com.aspose.diagram/char\#getColor--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ColorValue](../../com.aspose.diagram/colorvalue) |  |

### setColorTrans(DoubleValue value) {#setColorTrans-com.aspose.diagram.DoubleValue-}
```
public void setColorTrans(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getColorTrans()](../../com.aspose.diagram/char\#getColorTrans--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setComplexScriptFont(IntValue value) {#setComplexScriptFont-com.aspose.diagram.IntValue-}
```
public void setComplexScriptFont(IntValue value)
```


Bu özelliğin açıklaması için lütfen [getComplexScriptFont()](../../com.aspose.diagram/char\#getComplexScriptFont--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setComplexScriptFontName(StrValue value) {#setComplexScriptFontName-com.aspose.diagram.StrValue-}
```
public void setComplexScriptFontName(StrValue value)
```


Bu özelliğin açıklaması için lütfen [getComplexScriptFontName()](../../com.aspose.diagram/char\#getComplexScriptFontName--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StrValue](../../com.aspose.diagram/strvalue) |  |

### setComplexScriptSize(DoubleValue value) {#setComplexScriptSize-com.aspose.diagram.DoubleValue-}
```
public void setComplexScriptSize(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getComplexScriptSize()](../../com.aspose.diagram/char\#getComplexScriptSize--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setDblUnderline(BoolValue value) {#setDblUnderline-com.aspose.diagram.BoolValue-}
```
public void setDblUnderline(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getDblUnderline()](../../com.aspose.diagram/char\#getDblUnderline--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/char\#getDel--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setDoubleStrikethrough(BoolValue value) {#setDoubleStrikethrough-com.aspose.diagram.BoolValue-}
```
public void setDoubleStrikethrough(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getDoubleStrikethrough()](../../com.aspose.diagram/char\#getDoubleStrikethrough--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setFont(IntValue value) {#setFont-com.aspose.diagram.IntValue-}
```
public void setFont(IntValue value)
```


Bu özelliğin açıklaması için lütfen [getFont()](../../com.aspose.diagram/char\#getFont--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setFontName(StrValue value) {#setFontName-com.aspose.diagram.StrValue-}
```
public void setFontName(StrValue value)
```


Bu özelliğin açıklaması için lütfen [getFontName()](../../com.aspose.diagram/char\#getFontName--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StrValue](../../com.aspose.diagram/strvalue) |  |

### setFontScale(DoubleValue value) {#setFontScale-com.aspose.diagram.DoubleValue-}
```
public void setFontScale(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getFontScale()](../../com.aspose.diagram/char\#getFontScale--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setHighlight(BoolValue value) {#setHighlight-com.aspose.diagram.BoolValue-}
```
public void setHighlight(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getHighlight()](../../com.aspose.diagram/char\#getHighlight--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


Bu özelliğin açıklaması için lütfen [getIX()](../../com.aspose.diagram/char\#getIX--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setLangID(IntValue value) {#setLangID-com.aspose.diagram.IntValue-}
```
public void setLangID(IntValue value)
```


Bu özelliğin açıklaması için lütfen [getLangID()](../../com.aspose.diagram/char\#getLangID--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setLetterspace(DoubleValue value) {#setLetterspace-com.aspose.diagram.DoubleValue-}
```
public void setLetterspace(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getLetterspace()](../../com.aspose.diagram/char\#getLetterspace--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setLocale(StrValue value) {#setLocale-com.aspose.diagram.StrValue-}
```
public void setLocale(StrValue value)
```


Bu özelliğin açıklaması için lütfen [getLocale()](../../com.aspose.diagram/char\#getLocale--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StrValue](../../com.aspose.diagram/strvalue) |  |

### setLocalizeFont(LocalizeFont value) {#setLocalizeFont-com.aspose.diagram.LocalizeFont-}
```
public void setLocalizeFont(LocalizeFont value)
```


Bu özelliğin açıklaması için lütfen [getLocalizeFont()](../../com.aspose.diagram/char\#getLocalizeFont--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [LocalizeFont](../../com.aspose.diagram/localizefont) |  |

### setOverline(BoolValue value) {#setOverline-com.aspose.diagram.BoolValue-}
```
public void setOverline(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getOverline()](../../com.aspose.diagram/char\#getOverline--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setPerpendicular(StrValue value) {#setPerpendicular-com.aspose.diagram.StrValue-}
```
public void setPerpendicular(StrValue value)
```


Bu özelliğin açıklaması için lütfen [getPerpendicular()](../../com.aspose.diagram/char\#getPerpendicular--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StrValue](../../com.aspose.diagram/strvalue) |  |

### setPos(Pos value) {#setPos-com.aspose.diagram.Pos-}
```
public void setPos(Pos value)
```


Bu özelliğin açıklaması için lütfen [getPos()](../../com.aspose.diagram/char\#getPos--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Pos](../../com.aspose.diagram/pos) |  |

### setRTLText(BoolValue value) {#setRTLText-com.aspose.diagram.BoolValue-}
```
public void setRTLText(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getRTLText()](../../com.aspose.diagram/char\#getRTLText--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setSize(DoubleValue value) {#setSize-com.aspose.diagram.DoubleValue-}
```
public void setSize(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getSize()](../../com.aspose.diagram/char\#getSize--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setStrikethru(BoolValue value) {#setStrikethru-com.aspose.diagram.BoolValue-}
```
public void setStrikethru(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getStrikethru()](../../com.aspose.diagram/char\#getStrikethru--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setStyle(Style value) {#setStyle-com.aspose.diagram.Style-}
```
public void setStyle(Style value)
```


Bu özelliğin açıklaması için lütfen [getStyle()](../../com.aspose.diagram/char\#getStyle--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Style](../../com.aspose.diagram/style) |  |

### setUseVertical(BoolValue value) {#setUseVertical-com.aspose.diagram.BoolValue-}
```
public void setUseVertical(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getUseVertical()](../../com.aspose.diagram/char\#getUseVertical--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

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

