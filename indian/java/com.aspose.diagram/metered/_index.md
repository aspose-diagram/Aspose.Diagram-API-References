---
title: "मापी गई"
second_title: "Aspose.Diagram for Java API Reference"
description: "मीटरयुक्त कुंजी सेट करने के लिए विधियाँ प्रदान करता है।"
type: docs
weight: 263
url: /hi/java/com.aspose.diagram/metered/
---

**Inheritance:**
java.lang.Object
```
public class Metered
```

मीटरयुक्त कुंजी सेट करने के लिए विधियाँ प्रदान करता है।
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [Metered()](#Metered--) | इस वर्ग की नई इंस्टेंस को प्रारंभ करता है। |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getConsumptionCredit()](#getConsumptionCredit--) | उपभोग क्रेडिट प्राप्त करता है |
| [getConsumptionQuantity()](#getConsumptionQuantity--) | उपभोग फ़ाइल आकार प्राप्त करता है |
| [getProductName()](#getProductName--) | उत्पाद नाम प्राप्त करता है |
| [hashCode()](#hashCode--) |  |
| [isMeteredLicensed()](#isMeteredLicensed--) | जाँचें कि मापी गई लाइसेंस प्राप्त है या नहीं |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setMeteredKey(String publicKey, String privateKey)](#setMeteredKey-java.lang.String-java.lang.String-) | मापी गई सार्वजनिक और निजी कुंजी सेट करता है। |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Metered() {#Metered--}
```
public Metered()
```


इस वर्ग की नई इंस्टेंस को प्रारंभ करता है।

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
### getConsumptionCredit() {#getConsumptionCredit--}
```
public static double getConsumptionCredit()
```


उपभोग क्रेडिट प्राप्त करता है

**Returns:**
double - उपभोग मात्रा
### getConsumptionQuantity() {#getConsumptionQuantity--}
```
public static double getConsumptionQuantity()
```


उपभोग फ़ाइल आकार प्राप्त करता है

**Returns:**
double - उपभोग मात्रा
### getProductName() {#getProductName--}
```
public String getProductName()
```


उत्पाद नाम प्राप्त करता है

**Returns:**
java.lang.String - उत्पाद नाम
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isMeteredLicensed() {#isMeteredLicensed--}
```
public static boolean isMeteredLicensed()
```


जाँचें कि मापी गई लाइसेंस प्राप्त है या नहीं

**Returns:**
boolean - सत्य या असत्य
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setMeteredKey(String publicKey, String privateKey) {#setMeteredKey-java.lang.String-java.lang.String-}
```
public void setMeteredKey(String publicKey, String privateKey)
```


मापी गई सार्वजनिक और निजी कुंजी सेट करता है। यदि आप मेटर्ड लाइसेंस खरीदते हैं, तो एप्लिकेशन शुरू करने पर इस API को कॉल किया जाना चाहिए, सामान्यतः यह पर्याप्त है। हालांकि, यदि उपभोग डेटा अपलोड करने में लगातार विफलता होती है और 24 घंटे से अधिक हो जाता है, तो लाइसेंस को मूल्यांकन स्थिति में सेट कर दिया जाएगा। ऐसे मामले से बचने के लिए, आपको नियमित रूप से लाइसेंस स्थिति की जाँच करनी चाहिए, यदि यह मूल्यांकन स्थिति में है, तो इस API को फिर से कॉल करें।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| publicKey | java.lang.String | सार्वजनिक कुंजी |
| privateKey | java.lang.String | निजी कुंजी |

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

