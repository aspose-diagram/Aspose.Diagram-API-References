---
title: "الفئة Protection"
second_title: "Aspose.Diagram لـ .NET مرجع API"
description: "الفئة Aspose.Diagram.Protection. يساعد القفل على منع التغييرات غير المقصودة في الشكل لكنه لا يمنع Microsoft Visio من إعادة تعيين القيم في ظروف أخرى. كما أنه لا يحمي من التغييرات التي تُجرى في نافذة ShapeSheet"
type: docs
url: /ar/net/aspose.diagram/protection/
---
## Protection class

يساعد القفل على منع التغييرات غير المقصودة على الشكل لكنه لا يمنع Microsoft Visio من إعادة تعيين القيم في ظروف أخرى. كما أنه لا يحمي من التغييرات التي تُجرى في نافذة ShapeSheet.

```csharp
public class Protection
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Del](../../aspose.diagram/protection/del/) { get; set; } | علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. القيمة 1 تشير إلى أن العنصر تم حذفه محليًا. |
| [LockAspect](../../aspose.diagram/protection/lockaspect/) { get; } | يحدد ما إذا كان نسبة أبعاد الشكل مقفلة. إذا كانت مقفلة، لا يمكن تغيير حجم الشكل إلا بشكل متناسب؛ ولا يمكن تغييره في بُعد واحد. |
| [LockBegin](../../aspose.diagram/protection/lockbegin/) { get; } | يحدد ما إذا كانت نقطة البداية لشكل أحادي البعد مقفلة في موقع محدد. |
| [LockCalcWH](../../aspose.diagram/protection/lockcalcwh/) { get; } | يحدد ما إذا كان مستطيل اختيار الشكل مقفلاً بحيث لا يمكن إعادة حسابه عندما يتم تعديل رأس أو تغيير نوع العنصر في عنصر Geom. |
| [LockCrop](../../aspose.diagram/protection/lockcrop/) { get; } | يحدد ما إذا كان الكائن الأجنبي مقفلاً ضد القص باستخدام أداة القص في Microsoft Visio. |
| [LockCustProp](../../aspose.diagram/protection/lockcustprop/) { get; } | يحدد ما إذا كان المستخدم يمكنه إضافة أو حذف أو تعديل الخصائص المخصصة في واجهة المستخدم (UI) باستخدام مربع حوار تعريف الخصائص المخصصة. |
| [LockDelete](../../aspose.diagram/protection/lockdelete/) { get; } | يحدد ما إذا كان الشكل مقفلاً من الحذف. |
| [LockEnd](../../aspose.diagram/protection/lockend/) { get; } | يحدد ما إذا كانت نقطة النهاية لشكل أحادي البعد مقفلة في موقع محدد. |
| [LockFormat](../../aspose.diagram/protection/lockformat/) { get; } | يحدد ما إذا كان تنسيق الشكل مقفلاً بحيث لا يمكن تغييره. على وجه التحديد، يحمي هذا العنصر من تغيير تنسيق النص أو الخط أو التعبئة، أو تغيير عنصر النمط الذي يرثه الشكل. |
| [LockFromGroupFormat](../../aspose.diagram/protection/lockfromgroupformat/) { get; } | يسمح للشكل الفرعي بحجب تغييرات التنسيق التي تُطبق على شكل مجموعة أصلية في واجهة مستخدم Visio والتي كانت ستنتقل إلى أشكال المجموعة الفردية. |
| [LockGroup](../../aspose.diagram/protection/lockgroup/) { get; } | يحدد ما إذا كانت المجموعة مقفلة بحيث لا يمكن فك تجميعها. |
| [LockHeight](../../aspose.diagram/protection/lockheight/) { get; } | يحدد ما إذا كان ارتفاع الشكل مقفلاً. إذا كان مقفلاً، يبقى ارتفاعه دون تغيير عند تغيير حجم الشكل. |
| [LockMoveX](../../aspose.diagram/protection/lockmovex/) { get; } | يحدد ما إذا كان الموقع الأفقي للشكل مقفلاً بحيث لا يمكن تحريكه أفقياً. |
| [LockMoveY](../../aspose.diagram/protection/lockmovey/) { get; } | يحدد ما إذا كان الموقع الرأسي للشكل مقفلاً بحيث لا يمكن تحريكه رأسياً. |
| [LockRotate](../../aspose.diagram/protection/lockrotate/) { get; } | يحدد ما إذا كان الشكل مقفلاً من الدوران باستخدام أداة الدوران أو أوامر تدوير لليسار أو تدوير لليمين في Microsoft Visio. |
| [LockSelect](../../aspose.diagram/protection/lockselect/) { get; } | يحدد ما إذا كان مستطيل اختيار الشكل مقفلاً بحيث لا يمكن إعادة حسابه عندما يتم تعديل رأس أو تغيير نوع العنصر في عنصر Geom. |
| [LockTextEdit](../../aspose.diagram/protection/locktextedit/) { get; } | يحدد ما إذا كان نص الشكل مقفلاً بحيث لا يمكن تحريره. ومع ذلك، لا يزال بإمكان تنسيق النص بتطبيق نمط، باستخدام خيارات النمط في علامة تبويب الخط بمربع حوار النص. |
| [LockThemeColors](../../aspose.diagram/protection/lockthemecolors/) { get; } | يمنع المستخدمين من تطبيق ألوان السمة على الشكل. |
| [LockThemeEffects](../../aspose.diagram/protection/lockthemeeffects/) { get; } | يمنع المستخدمين من تطبيق تأثيرات السمة على الشكل. |
| [LockVtxEdit](../../aspose.diagram/protection/lockvtxedit/) { get; } | يحدد ما إذا كانت رؤوس الشكل مقفلة بحيث لا يمكن تحريرها بأي من الأدوات الموجودة على شريط الأدوات. |
| [LockWidth](../../aspose.diagram/protection/lockwidth/) { get; } | يحدد ما إذا كان عرض الشكل مقفلاً بحيث يبقى دون تغيير عند تغيير حجم الشكل. |

### انظر أيضًا

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


