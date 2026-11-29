---
title: "IPageSavingCallback"
second_title: "Aspose.Diagram for Java API Reference"
description: "पृष्ठ सहेजने की प्रक्रिया की प्रगति को नियंत्रित/संकेत करता है।"
type: docs
weight: 481
url: /hi/java/com.aspose.diagram/ipagesavingcallback/
---
```
public interface IPageSavingCallback
```

पृष्ठ सहेजने की प्रक्रिया की प्रगति को नियंत्रित/संकेत करता है।
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [pageEndSaving(PageEndSavingArgs args)](#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-) | नियंत्रण/संकेत करता है कि पृष्ठ आउटपुट के लिए समाप्त हो रहा है। |
| [pageStartSaving(PageStartSavingArgs args)](#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-) | नियंत्रण/संकेत करता है कि पृष्ठ आउटपुट के लिए शुरू हो रहा है। |
### pageEndSaving(PageEndSavingArgs args) {#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-}
```
public abstract void pageEndSaving(PageEndSavingArgs args)
```


नियंत्रण/संकेत करता है कि पृष्ठ आउटपुट के लिए समाप्त हो रहा है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| args | [PageEndSavingArgs](../../com.aspose.diagram/pageendsavingargs) | पृष्ठ के लिए जानकारी सहेजने की प्रक्रिया समाप्त करती है। |

### pageStartSaving(PageStartSavingArgs args) {#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-}
```
public abstract void pageStartSaving(PageStartSavingArgs args)
```


नियंत्रण/संकेत करता है कि पृष्ठ आउटपुट के लिए शुरू हो रहा है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| args | [PageStartSavingArgs](../../com.aspose.diagram/pagestartsavingargs) | पृष्ठ सहेजने की प्रक्रिया शुरू करने के लिए जानकारी। |

