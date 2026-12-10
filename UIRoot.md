# UIRoot.cs — شرح السكريبت

## 1. وظيفة السكريبت

السكريبت `UIRoot` مسؤول عن إنشاء وإدارة واجهة المستخدم (UI) في Hollowmere.

بيتحكم في:
- Main Menu
- Pause Menu
- Settings Menu
- End Screen
- HUD

كل الشاشات بتتعمل داخل Canvas واحدة، وبيتم إظهار الشاشة المطلوبة وإخفاء الباقي حسب حالة اللعبة.

## 2. المتغيرات الأساسية

```csharp
public static UIRoot Instance { get; private set; }
public HUD Hud { get; private set; }
```

- `Instance`: مرجع للنسخة الحالية من UIRoot للوصول إليها من باقي السكريبتات.
- `Hud`: مرجع لواجهة المعلومات أثناء اللعب.

أما متغيرات `GameObject` فبتحتفظ بمراجع القوائم المختلفة، و`_endTitle` و`_endBody` مسؤولين عن نصوص شاشة النهاية، و`_returnTo` بيحدد القائمة اللي نرجع لها بعد إغلاق Settings.

## 3. Create() و Build()

`Create()` مسؤولة عن إنشاء واجهة المستخدم:

1. إنشاء Canvas باستخدام `UIBuilder`.
2. إضافة `UIRoot` للـ Canvas.
3. التأكد من وجود `EventSystem` لاستقبال ضغطات المستخدم.
4. استدعاء `Build()` لإنشاء الشاشات.

`Build()` بتنشيء الـ HUD والقوائم الأربعة، وبعدها بتستدعي `HideAll()` لإخفائها في البداية.

## 4. Awake() و OnDestroy()

- `Awake()`: بتحدد النسخة الحالية في `Instance`.
- `OnDestroy()`: بتصفر `Instance` لو النسخة اللي بتتدمر هي نفسها النسخة المسجلة.

الهدف هو الحفاظ على مرجع صحيح للـ UIRoot.

## 5. إنشاء الشاشات

### BuildScreen()

بتنشئ GameObject لكل شاشة، وبتضيف Background داكن باستخدام `UIBuilder.MakePanel()`.

### BuildMainMenu()

بتنشئ القائمة الرئيسية، وبتحتوي على:
- عنوان اللعبة HOLLOWMERE.
- وصف مختصر للعبة.
- New Run لبدء اللعب.
- Settings لفتح الإعدادات.
- Quit للخروج من اللعبة.
- تعليمات التحكم.

### BuildPauseMenu()

بتنشئ قائمة الإيقاف المؤقت، وبتوفر:
- Resume لاستكمال اللعب.
- Settings لفتح الإعدادات.
- Abandon Run للخروج للقائمة الرئيسية.

### BuildSettingsMenu()

بتنشئ قائمة الإعدادات، وبتقرأ القيم الحالية من `GameSettings.Current`.

بتسمح بتعديل:
- Mouse Sensitivity.
- Field of View.
- Master Volume.
- Brightness.
- Invert Y.
- Head Bob.
- Fullscreen.

كل تغيير بيحدث القيمة في `GameSettings` وبيستدعي `GameSettings.Save()` لحفظ الإعدادات.

### BuildEndScreen()

بتنشئ شاشة نهاية اللعبة، وبتعرض:
- ESCAPED لو اللاعب نجح في الهروب.
- TAKEN لو تم الإمساك باللاعب.
- رسالة توضيحية.
- Try Again لإعادة اللعب.
- Main Menu للرجوع للقائمة الرئيسية.

## 6. AddSlider() و AddToggle()

دالتان مساعدتان لإنشاء عناصر الإعدادات.

**AddSlider():**
- بتنشيء Label وSlider.
- بتعرض القيمة الحالية.
- عند تغيير Slider، بتحدث النص وبتنفذ `onChanged`.

**AddToggle():**
- بتنشيء زر ON/OFF.
- عند الضغط عليه، بتعكس القيمة الحالية.
- بتحدث حالة الإعداد والنص المعروض.

أما `Format()` فبتنسق الأرقام المعروضة حسب قيمتها باستخدام `F0` أو `F2`.

## 7. Navigation — التنقل بين الشاشات

الدوال دي مسؤولة عن التحكم في الشاشة الظاهرة:

| Method | الوظيفة |
|---|---|
| `HideAll()` | إخفاء كل القوائم |
| `ShowMainMenu()` | عرض القائمة الرئيسية |
| `ShowPause()` | عرض قائمة الإيقاف |
| `ShowGameplay()` | إخفاء القوائم أثناء اللعب |
| `ShowEnd()` | عرض شاشة النهاية |
| `ShowSettings()` | فتح الإعدادات مع حفظ الشاشة السابقة |
| `CloseSettings()` | إغلاق الإعدادات والعودة للشاشة السابقة |

`ShowEnd()` كمان بتغير عنوان ولون شاشة النهاية حسب نتيجة اللعب.

## 8. علاقة السكريبت بباقي المشروع

- `GameManager`: بيتحكم في عرض القوائم وبدء اللعب وإنهائه.
- `GameSettings`: مسؤول عن قراءة الإعدادات وحفظها.
- `HUD`: مسؤول عن عرض معلومات اللعب.
- `UIBuilder`: بيساعد في إنشاء عناصر الواجهة زي الأزرار والنصوص والـ Sliders.
- `EventSystem`: مسؤول عن استقبال تفاعل المستخدم مع الواجهة.

## 9. أسئلة المناقشة (Viva Questions)

**Q: What is the main responsibility of UIRoot?**

ج: إدارة واجهة المستخدم وإنشاء القوائم والتحكم في ظهورها واختفائها.

**Q: Why did you use one Canvas for all menus?**

ج: لتجميع الشاشات في مكان واحد وتسهيل إدارتها بدل إنشاء Scene منفصلة لكل قائمة.

**Q: What is EventSystem?**

ج: نظام مسؤول عن استقبال ومعالجة تفاعلات المستخدم مع عناصر الـ UI.

**Q: What is the purpose of HideAll()?**

ج: إخفاء كل الشاشات قبل عرض الشاشة المطلوبة، لضمان عدم ظهور أكثر من قائمة في نفس الوقت.

**Q: How are settings saved?**

ج: عند تغيير أي إعداد، بيتم تحديث قيمته داخل `GameSettings.Current` ثم استدعاء `GameSettings.Save()`.

**Q: What is the purpose of _returnTo?**

ج: الاحتفاظ بالشاشة السابقة عشان نرجع لها بعد إغلاق قائمة Settings.

## الخلاصة

`UIRoot` هو المدير الرئيسي لواجهة Hollowmere، مسؤول عن إنشاء القوائم والـ HUD وإدارة التنقل بينها، مع ربط عناصر الإعدادات بنظام الحفظ والتحكم في اللعبة.
