---
title: "IPageSavingCallback"
second_title: "Aspose.Diagram για Java API Reference"
description: "Έλεγχος/Ένδειξη προόδου της διαδικασίας αποθήκευσης σελίδας."
type: docs
weight: 481
url: /el/java/com.aspose.diagram/ipagesavingcallback/
---
```
public interface IPageSavingCallback
```

Έλεγχος/Ένδειξη προόδου της διαδικασίας αποθήκευσης σελίδας.
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [pageEndSaving(PageEndSavingArgs args)](#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-) | Έλεγχος/Δείξτε ότι η σελίδα τελειώνει για έξοδο. |
| [pageStartSaving(PageStartSavingArgs args)](#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-) | Έλεγχος/Δείξτε ότι η σελίδα αρχίζει για έξοδο. |
### pageEndSaving(PageEndSavingArgs args) {#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-}
```
public abstract void pageEndSaving(PageEndSavingArgs args)
```


Έλεγχος/Δείξτε ότι η σελίδα τελειώνει για έξοδο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| args | [PageEndSavingArgs](../../com.aspose.diagram/pageendsavingargs) | Πληροφορίες για το τέλος της διαδικασίας αποθήκευσης μιας σελίδας. |

### pageStartSaving(PageStartSavingArgs args) {#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-}
```
public abstract void pageStartSaving(PageStartSavingArgs args)
```


Έλεγχος/Δείξτε ότι η σελίδα αρχίζει για έξοδο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| args | [PageStartSavingArgs](../../com.aspose.diagram/pagestartsavingargs) | Πληροφορίες για την έναρξη της διαδικασίας αποθήκευσης μιας σελίδας. |

