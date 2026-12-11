---
title: "FontConfigs"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Yazı tipi ayarlarını belirtir."
type: docs
weight: 170
url: /tr/java/com.aspose.diagram/fontconfigs/
---

**Inheritance:**
java.lang.Object
```
public class FontConfigs
```

Yazı tipi ayarlarını belirtir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [FontConfigs()](#FontConfigs--) |  |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefaultFontName()](#getDefaultFontName--) | öntanımlı yazı tipi adı. |
| [getFontSources()](#getFontSources--) | Kaynakların listesini içeren dizinin bir kopyasını alır |
| [getFontSubstitutes(String originalFontName)](#getFontSubstitutes-java.lang.String-) | Orijinal yazı tipi mevcut değilse kullanılacak yazı tipi ikame adlarını içeren diziyi döndürür. |
| [getPreferSystemFontSubstitutes()](#getPreferSystemFontSubstitutes--) | Bir yazı tipi mevcut olmadığında ve bu yazı tipinin ikamesi ayarlanmamışsa, sistem yazı tipi ikamelerinin önce kullanılıp kullanılmayacağını belirtir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDefaultFontName(String value)](#setDefaultFontName-java.lang.String-) | Bu özelliğin açıklaması için, lütfen [getDefaultFontName()](../../com.aspose.diagram/fontconfigs\#getDefaultFontName--) |
| [setFontFolder(String fontFolder, boolean recursive)](#setFontFolder-java.lang.String-boolean-) | Yazı tipleri klasörünü ayarlar |
| [setFontFolders(String[] fontFolders, boolean recursive)](#setFontFolders-java.lang.String---boolean-) | Yazı tipleri klasörlerini ayarlar |
| [setFontSources(FontSourceBase[] sources)](#setFontSources-com.aspose.diagram.FontSourceBase---) | Yazı tipi kaynaklarını ayarlar. |
| [setFontSubstitutes(String originalFontName, String[] substituteFontNames)](#setFontSubstitutes-java.lang.String-java.lang.String---) | Verilen orijinal yazı tipi adı için ikame yazı tipi adları. |
| [setPreferSystemFontSubstitutes(boolean value)](#setPreferSystemFontSubstitutes-boolean-) | Bu özelliğin açıklaması için, lütfen [getPreferSystemFontSubstitutes()](../../com.aspose.diagram/fontconfigs\#getPreferSystemFontSubstitutes--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FontConfigs() {#FontConfigs--}
```
public FontConfigs()
```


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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefaultFontName() {#getDefaultFontName--}
```
public static String getDefaultFontName()
```


öntanımlı yazı tipi adı.

**Returns:**
java.lang.String
### getFontSources() {#getFontSources--}
```
public static FontSourceBase[] getFontSources()
```


Kaynakların listesini içeren dizinin bir kopyasını alır

**Returns:**
com.aspose.diagram.FontSourceBase[] -
### getFontSubstitutes(String originalFontName) {#getFontSubstitutes-java.lang.String-}
```
public static String[] getFontSubstitutes(String originalFontName)
```


Orijinal yazı tipi mevcut değilse kullanılacak yazı tipi ikame adlarını içeren diziyi döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| originalFontName | java.lang.String | originalFontName |

**Returns:**
java.lang.String[] - Orijinal font mevcut değilse kullanılacak font ikame adlarını içeren bir dizi.
### getPreferSystemFontSubstitutes() {#getPreferSystemFontSubstitutes--}
```
public static boolean getPreferSystemFontSubstitutes()
```


Bir font mevcut olmadığında ve bu fontun ikamesi ayarlanmamış olduğunda sistem font ikamelerini önce kullanıp kullanmayacağınızı belirtin. Örneğin Ubuntu'da "Arial" fontu genellikle "Liberation Sans" ile ikame edilir. Varsayılan değer false'tur.

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDefaultFontName(String value) {#setDefaultFontName-java.lang.String-}
```
public static void setDefaultFontName(String value)
```


Bu özelliğin açıklaması için, lütfen [getDefaultFontName()](../../com.aspose.diagram/fontconfigs\#getDefaultFontName--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setFontFolder(String fontFolder, boolean recursive) {#setFontFolder-java.lang.String-boolean-}
```
public static void setFontFolder(String fontFolder, boolean recursive)
```


Yazı tipleri klasörünü ayarlar

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontFolder | java.lang.String | TrueType fontlarını içeren klasör. |
| recursive | boolean | Alt klasörlerin taranıp taranmayacağını belirler. |

### setFontFolders(String[] fontFolders, boolean recursive) {#setFontFolders-java.lang.String---boolean-}
```
public static void setFontFolders(String[] fontFolders, boolean recursive)
```


Yazı tipleri klasörlerini ayarlar

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontFolders | java.lang.String[] | TrueType fontlarını içeren klasörler. |
| recursive | boolean | Alt klasörlerin taranıp taranmayacağını belirler. |

### setFontSources(FontSourceBase[] sources) {#setFontSources-com.aspose.diagram.FontSourceBase---}
```
public static void setFontSources(FontSourceBase[] sources)
```


Yazı tipi kaynaklarını ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sources | [FontSourceBase\[\]](../../com.aspose.diagram/fontsourcebase) | TrueType fontlarını içeren kaynakların bir dizisi. |

### setFontSubstitutes(String originalFontName, String[] substituteFontNames) {#setFontSubstitutes-java.lang.String-java.lang.String---}
```
public static void setFontSubstitutes(String originalFontName, String[] substituteFontNames)
```


Verilen orijinal yazı tipi adı için ikame yazı tipi adları.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| originalFontName | java.lang.String | Orijinal font adı. |
| substituteFontNames | java.lang.String[] | Orijinal font mevcut değilse kullanılacak font ikame adlarının listesi. |

### setPreferSystemFontSubstitutes(boolean value) {#setPreferSystemFontSubstitutes-boolean-}
```
public static void setPreferSystemFontSubstitutes(boolean value)
```


Bu özelliğin açıklaması için, lütfen [getPreferSystemFontSubstitutes()](../../com.aspose.diagram/fontconfigs\#getPreferSystemFontSubstitutes--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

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

