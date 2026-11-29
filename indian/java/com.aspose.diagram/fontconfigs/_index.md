---
title: "FontConfigs"
second_title: "Aspose.Diagram for Java API Reference"
description: "फ़ॉन्ट सेटिंग्स निर्दिष्ट करता है"
type: docs
weight: 170
url: /hi/java/com.aspose.diagram/fontconfigs/
---

**Inheritance:**
java.lang.Object
```
public class FontConfigs
```

फ़ॉन्ट सेटिंग्स निर्दिष्ट करता है
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [FontConfigs()](#FontConfigs--) |  |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefaultFontName()](#getDefaultFontName--) | डिफ़ॉल्ट फ़ॉन्ट नाम। |
| [getFontSources()](#getFontSources--) | स्रोतों की सूची वाली सरणी की एक प्रति प्राप्त करता है |
| [getFontSubstitutes(String originalFontName)](#getFontSubstitutes-java.lang.String-) | यदि मूल फ़ॉन्ट उपलब्ध नहीं है तो उपयोग किए जाने वाले फ़ॉन्ट प्रतिस्थापन नामों वाली सरणी लौटाता है। |
| [getPreferSystemFontSubstitutes()](#getPreferSystemFontSubstitutes--) | जब फ़ॉन्ट उपलब्ध नहीं हो और इस फ़ॉन्ट का प्रतिस्थापन सेट न हो, तो सिस्टम फ़ॉन्ट प्रतिस्थापन को पहले उपयोग करना है या नहीं, यह दर्शाता है। |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDefaultFontName(String value)](#setDefaultFontName-java.lang.String-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getDefaultFontName()](../../com.aspose.diagram/fontconfigs\#getDefaultFontName--) |
| [setFontFolder(String fontFolder, boolean recursive)](#setFontFolder-java.lang.String-boolean-) | फ़ॉन्ट फ़ोल्डर सेट करता है |
| [setFontFolders(String[] fontFolders, boolean recursive)](#setFontFolders-java.lang.String---boolean-) | फ़ॉन्ट फ़ोल्डरों को सेट करता है |
| [setFontSources(FontSourceBase[] sources)](#setFontSources-com.aspose.diagram.FontSourceBase---) | फ़ॉन्ट स्रोतों को सेट करता है। |
| [setFontSubstitutes(String originalFontName, String[] substituteFontNames)](#setFontSubstitutes-java.lang.String-java.lang.String---) | दिए गए मूल फ़ॉन्ट नाम के लिए फ़ॉन्ट प्रतिस्थापन नाम। |
| [setPreferSystemFontSubstitutes(boolean value)](#setPreferSystemFontSubstitutes-boolean-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getPreferSystemFontSubstitutes()](../../com.aspose.diagram/fontconfigs\#getPreferSystemFontSubstitutes--) |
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
| पैरामीटर | टाइप | विवरण |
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


डिफ़ॉल्ट फ़ॉन्ट नाम।

**Returns:**
java.lang.String
### getFontSources() {#getFontSources--}
```
public static FontSourceBase[] getFontSources()
```


स्रोतों की सूची वाली सरणी की एक प्रति प्राप्त करता है

**Returns:**
com.aspose.diagram.FontSourceBase[] -
### getFontSubstitutes(String originalFontName) {#getFontSubstitutes-java.lang.String-}
```
public static String[] getFontSubstitutes(String originalFontName)
```


यदि मूल फ़ॉन्ट उपलब्ध नहीं है तो उपयोग किए जाने वाले फ़ॉन्ट प्रतिस्थापन नामों वाली सरणी लौटाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| originalFontName | java.lang.String | originalFontName |

**Returns:**
java.lang.String[] - एक सरणी जिसमें फ़ॉन्ट प्रतिस्थापन नाम होते हैं जो मूल फ़ॉन्ट उपलब्ध न होने पर उपयोग किए जाते हैं।
### getPreferSystemFontSubstitutes() {#getPreferSystemFontSubstitutes--}
```
public static boolean getPreferSystemFontSubstitutes()
```


जब फ़ॉन्ट उपलब्ध न हो और उसके प्रतिस्थापन सेट न हो, तो सिस्टम फ़ॉन्ट प्रतिस्थापनों को पहले उपयोग करना है या नहीं, यह दर्शाएँ। उदाहरण के लिए, Ubuntu पर "Arial" फ़ॉन्ट आमतौर पर "Liberation Sans" द्वारा प्रतिस्थापित किया जाता है। डिफ़ॉल्ट मान false है।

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


इस गुण का विवरण देखने के लिए, कृपया देखें [getDefaultFontName()](../../com.aspose.diagram/fontconfigs\#getDefaultFontName--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setFontFolder(String fontFolder, boolean recursive) {#setFontFolder-java.lang.String-boolean-}
```
public static void setFontFolder(String fontFolder, boolean recursive)
```


फ़ॉन्ट फ़ोल्डर सेट करता है

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| fontFolder | java.lang.String | TrueType फ़ॉन्ट्स को समाहित करने वाला फ़ोल्डर। |
| recursive | boolean | निर्धारित करता है कि उपफ़ोल्डर स्कैन किए जाएँ या नहीं। |

### setFontFolders(String[] fontFolders, boolean recursive) {#setFontFolders-java.lang.String---boolean-}
```
public static void setFontFolders(String[] fontFolders, boolean recursive)
```


फ़ॉन्ट फ़ोल्डरों को सेट करता है

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| fontFolders | java.lang.String[] | TrueType फ़ॉन्ट्स को समाहित करने वाले फ़ोल्डर। |
| recursive | boolean | निर्धारित करता है कि उपफ़ोल्डर स्कैन किए जाएँ या नहीं। |

### setFontSources(FontSourceBase[] sources) {#setFontSources-com.aspose.diagram.FontSourceBase---}
```
public static void setFontSources(FontSourceBase[] sources)
```


फ़ॉन्ट स्रोतों को सेट करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| sources | [FontSourceBase\[\]](../../com.aspose.diagram/fontsourcebase) | TrueType फ़ॉन्ट्स को समाहित करने वाले स्रोतों की एक सरणी। |

### setFontSubstitutes(String originalFontName, String[] substituteFontNames) {#setFontSubstitutes-java.lang.String-java.lang.String---}
```
public static void setFontSubstitutes(String originalFontName, String[] substituteFontNames)
```


दिए गए मूल फ़ॉन्ट नाम के लिए फ़ॉन्ट प्रतिस्थापन नाम।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| originalFontName | java.lang.String | मूल फ़ॉन्ट नाम। |
| substituteFontNames | java.lang.String[] | मूल फ़ॉन्ट उपलब्ध न होने पर उपयोग किए जाने वाले फ़ॉन्ट प्रतिस्थापन नामों की सूची। |

### setPreferSystemFontSubstitutes(boolean value) {#setPreferSystemFontSubstitutes-boolean-}
```
public static void setPreferSystemFontSubstitutes(boolean value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getPreferSystemFontSubstitutes()](../../com.aspose.diagram/fontconfigs\#getPreferSystemFontSubstitutes--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | boolean |  |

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
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

