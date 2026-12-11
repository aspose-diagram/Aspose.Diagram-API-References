---
title: "IPageSavingCallback"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Sayfa kaydetme sürecinin ilerlemesini kontrol eder/gösterir."
type: docs
weight: 481
url: /tr/java/com.aspose.diagram/ipagesavingcallback/
---
```
public interface IPageSavingCallback
```

Sayfa kaydetme sürecinin ilerlemesini kontrol eder/gösterir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [pageEndSaving(PageEndSavingArgs args)](#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-) | Kontrol/Çıktıya bir sayfanın bittiğini göster. |
| [pageStartSaving(PageStartSavingArgs args)](#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-) | Kontrol/Çıktıya bir sayfanın başladığını göster. |
### pageEndSaving(PageEndSavingArgs args) {#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-}
```
public abstract void pageEndSaving(PageEndSavingArgs args)
```


Kontrol/Çıktıya bir sayfanın bittiğini göster.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| args | [PageEndSavingArgs](../../com.aspose.diagram/pageendsavingargs) | Bir sayfa için bilgi kaydetme sürecini sonlandırır. |

### pageStartSaving(PageStartSavingArgs args) {#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-}
```
public abstract void pageStartSaving(PageStartSavingArgs args)
```


Kontrol/Çıktıya bir sayfanın başladığını göster.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| args | [PageStartSavingArgs](../../com.aspose.diagram/pagestartsavingargs) | Sayfa için bilgi kaydetme sürecini başlatır. |

