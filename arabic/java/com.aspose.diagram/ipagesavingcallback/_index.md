---
title: "IPageSavingCallback"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "التحكم/الإشارة إلى تقدم عملية حفظ الصفحة."
type: docs
weight: 481
url: /ar/java/com.aspose.diagram/ipagesavingcallback/
---
```
public interface IPageSavingCallback
```

التحكم/الإشارة إلى تقدم عملية حفظ الصفحة.
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [pageEndSaving(PageEndSavingArgs args)](#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-) | تحكم/تشير إلى انتهاء الصفحة ليتم إخراجها. |
| [pageStartSaving(PageStartSavingArgs args)](#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-) | تحكم/تشير إلى بدء الصفحة ليتم إخراجها. |
### pageEndSaving(PageEndSavingArgs args) {#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-}
```
public abstract void pageEndSaving(PageEndSavingArgs args)
```


تحكم/تشير إلى انتهاء الصفحة ليتم إخراجها.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| args | [PageEndSavingArgs](../../com.aspose.diagram/pageendsavingargs) | معلومات لصفحة تنهي عملية الحفظ. |

### pageStartSaving(PageStartSavingArgs args) {#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-}
```
public abstract void pageStartSaving(PageStartSavingArgs args)
```


تحكم/تشير إلى بدء الصفحة ليتم إخراجها.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| args | [PageStartSavingArgs](../../com.aspose.diagram/pagestartsavingargs) | معلومات لصفحة تبدأ عملية الحفظ. |

