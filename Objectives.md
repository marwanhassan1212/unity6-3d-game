# FuseBox.cs — Fuse Installation & Exit Door System

## 1. وظيفة الملف

الملف بيحتوي على Classين مسؤولين عن جزء أساسي من أهداف اللعبة:

- `FuseBox`: مسؤول عن تركيب الفيوزات واستعادة الكهرباء.
- `ExitDoor`: مسؤول عن السماح للاعب بالخروج بعد استعادة الكهرباء.

الاتنين بيطبقوا `IInteractable`، وبالتالي اللاعب يقدر يتفاعل معاهم باستخدام نفس نظام التفاعل الموجود في اللعبة.

---

# Part 1: FuseBox

## 2. المكتبات المستخدمة

```csharp
using Hollowmere.Core;
using Hollowmere.Gen;
using Hollowmere.Player;
using UnityEngine;
```

- `Hollowmere.Core`: للوصول إلى `GameManager` وإدارة حالة الأهداف.
- `Hollowmere.Gen`: لاستخدام `LevelGenerator` و`ProceduralMaterials` في إنشاء الصندوق ومظهره.
- `Hollowmere.Player`: للوصول إلى `PlayerController`.
- `UnityEngine`: لاستخدام مكونات Unity مثل `MonoBehaviour` و`Renderer` و`Material`.

## 3. تعريف FuseBox

```csharp
public class FuseBox : MonoBehaviour, IInteractable
```

الكلاس بيورث من `MonoBehaviour` عشان يشتغل كـ Component داخل Unity.

وكمان بيطبق `IInteractable`، وبالتالي لازم يوفر:

- `Prompt`
- `CanInteract()`
- `Interact()`

## 4. المتغيرات

```csharp
public float installNoiseRadius = 26f;

Material _panelMaterial;
Renderer _indicator;
```

### installNoiseRadius

بيحدد نطاق الصوت الناتج عن تركيب الفيوز.

القيمة الافتراضية `26` وحدة.

يعني لما اللاعب يركب Fuse، النظام بيصدر صوت ممكن الوحش يسمعه لو كان داخل النطاق ده.

### _panelMaterial

متغير من نوع `Material`، لكن في الكود الحالي مش مستخدم بعد تعريفه.

### _indicator

متغير من نوع `Renderer` بيحتفظ بالـ Renderer الخاص باللمبة الصغيرة الموجودة على صندوق الفيوزات.

بنستخدمه لتغيير لون اللمبة حسب حالة الكهرباء.

---

## 5. Prompt — تحديد النص الظاهر للاعب

```csharp
public string Prompt
{
    get
    {
        var gm = GameManager.Instance;
        if (gm == null) return "Fuse box";
        if (gm.PowerRestored) return "Power restored";
        if (gm.FusesCarried <= 0) return $"Fuse box ({gm.FusesInstalled}/{gm.FusesRequired}) - no fuse";
        return $"Install fuse ({gm.FusesInstalled}/{gm.FusesRequired})";
    }
}
```

دي Property بتحدد النص اللي يظهر للاعب لما يبص على FuseBox.

أول حاجة:

```csharp
var gm = GameManager.Instance;
```

بنجيب نسخة الـ GameManager عشان نقدر نعرف حالة الأهداف والكهرباء والفيوزات.

### الحالة الأولى: GameManager مش موجود

```csharp
if (gm == null) return "Fuse box";
```

لو مفيش GameManager متاح، بنعرض اسم الصندوق فقط.

### الحالة الثانية: الكهرباء رجعت

```csharp
if (gm.PowerRestored) return "Power restored";
```

لو كل الفيوزات المطلوبة اتركبت والكهرباء رجعت، يظهر:

`Power restored`

### الحالة الثالثة: اللاعب مش معاه Fuse

```csharp
if (gm.FusesCarried <= 0)
    return $"Fuse box ({gm.FusesInstalled}/{gm.FusesRequired}) - no fuse";
```

هنا بنستخدم String Interpolation عن طريق `$`.

مثلاً لو:
- `FusesInstalled = 2`
- `FusesRequired = 4`

النص هيكون:

`Fuse box (2/4) - no fuse`

### الحالة الرابعة: اللاعب معاه Fuse

```csharp
return $"Install fuse ({gm.FusesInstalled}/{gm.FusesRequired})";
```

بيظهر للاعب إنه يقدر يركب Fuse، مع عرض التقدم الحالي.

مثال:

`Install fuse (2/4)`

---

## 6. CanInteract — التحقق من إمكانية تركيب Fuse

```csharp
public bool CanInteract(PlayerController player)
{
    var gm = GameManager.Instance;
    return gm != null && !gm.PowerRestored && gm.FusesCarried > 0;
}
```

الدالة دي بتحدد هل اللاعب يقدر يتفاعل مع صندوق الفيوزات حاليًا.

عندنا ثلاثة شروط:

1. `gm != null`: لازم GameManager يكون موجود.
2. `!gm.PowerRestored`: الكهرباء لسه مرجعتش.
3. `gm.FusesCarried > 0`: اللاعب لازم يكون معاه Fuse واحد على الأقل.

استخدمنا `&&` بمعنى AND، يعني لازم الشروط الثلاثة كلها تتحقق.

**مثال:**

| حالة اللاعب | النتيجة |
|---|---|
| معاه Fuse والكهرباء مقطوعة | يقدر يتفاعل |
| مش معاه Fuse | مش هيقدر يتفاعل |
| الكهرباء رجعت | مش هيقدر يتفاعل |
| GameManager غير موجود | مش هيقدر يتفاعل |

---

## 7. Interact — تركيب الفيوز

```csharp
public void Interact(PlayerController player)
{
    var gm = GameManager.Instance;
    if (gm == null) return;

    gm.InstallFuse();
    AudioSource.PlayClipAtPoint(ProceduralAudio.PowerUp, transform.position, 0.8f);

    Horror.NoiseSystem.Emit(transform.position, installNoiseRadius);
    RefreshIndicator();
}
```

دي الدالة اللي بتتنفذ لما اللاعب يتفاعل مع صندوق الفيوزات.

### أولًا: الحصول على GameManager

```csharp
var gm = GameManager.Instance;
if (gm == null) return;
```

بنجيب الـ GameManager، ولو مش موجود بنوقف العملية.

### ثانيًا: تركيب الفيوز

```csharp
gm.InstallFuse();
```

بنستدعي الدالة المسؤولة عن عملية تركيب الفيوز داخل `GameManager`.

هي المسؤولة عن تحديث حالة الفيوزات والتقدم في الهدف.

**ملحوظة:** التفاصيل الداخلية لعملية `InstallFuse()` موجودة في `GameManager.cs`، مش في الملف الحالي.

### ثالثًا: تشغيل الصوت

```csharp
AudioSource.PlayClipAtPoint(ProceduralAudio.PowerUp, transform.position, 0.8f);
```

بيشغل صوت متعلق بعملية تركيب الفيوز أو تشغيل الكهرباء.

- `ProceduralAudio.PowerUp`: الصوت المستخدم.
- `transform.position`: مكان تشغيل الصوت.
- `0.8f`: مستوى الصوت.

### رابعًا: إصدار صوت يجذب الوحش

```csharp
Horror.NoiseSystem.Emit(transform.position, installNoiseRadius);
```

دي من أهم أجزاء الملف.

بنستخدم `NoiseSystem.Emit()` عشان نسجل صوت جديد في عالم اللعبة.

- مكان الصوت هو مكان الـ FuseBox.
- مدى الصوت هو `installNoiseRadius` وقيمته الافتراضية 26.

بعد كده الوحش يقدر يكتشف الصوت عن طريق `NoiseSystem.TryGetLoudest()` ويتحرك ناحية مصدره.

وده بيخلي تركيب الفيوزات عملية خطيرة؛ لأن اللاعب بيحقق تقدم في الهدف، لكنه في نفس الوقت ممكن يكشف مكانه للوحش.

### خامسًا: تحديث اللمبة

```csharp
RefreshIndicator();
```

بنحدث لون مؤشر الكهرباء بعد محاولة تركيب الفيوز.

---

## 8. Start — تهيئة مؤشر الكهرباء

```csharp
void Start() => RefreshIndicator();
```

دالة `Start()` بتتنفذ مرة واحدة عند بداية تشغيل الـ Component.

بنستخدمها عشان نضبط لون اللمبة حسب حالة الكهرباء الحالية عند بداية اللعبة.

---

## 9. RefreshIndicator — تحديث لون اللمبة

```csharp
void RefreshIndicator()
{
    if (_indicator == null) return;

    var gm = GameManager.Instance;
    bool done = gm != null && gm.PowerRestored;

    _indicator.sharedMaterial = ProceduralMaterials.Emissive(
        done ? new Color(0.3f, 1f, 0.4f) : new Color(1f, 0.25f, 0.2f), 2.2f);
}
```

الدالة دي مسؤولة عن تغيير لون مؤشر الكهرباء.

### التحقق من وجود Renderer

```csharp
if (_indicator == null) return;
```

لو مفيش Renderer، بنخرج من الدالة عشان نتجنب Null Reference Exception.

### تحديد حالة الكهرباء

```csharp
var gm = GameManager.Instance;
bool done = gm != null && gm.PowerRestored;
```

بنحدد هل الكهرباء رجعت بالفعل ولا لأ.

### تغيير لون اللمبة

```csharp
_indicator.sharedMaterial = ProceduralMaterials.Emissive(
    done ? new Color(0.3f, 1f, 0.4f) : new Color(1f, 0.25f, 0.2f), 2.2f);
```

بنستخدم `ProceduralMaterials.Emissive()` لإنشاء أو الحصول على Material مضيء.

عندنا لونين:

**الأخضر:**

```csharp
new Color(0.3f, 1f, 0.4f)
```

بيظهر لما الكهرباء ترجع.

**الأحمر:**

```csharp
new Color(1f, 0.25f, 0.2f)
```

بيظهر لما الكهرباء لسه مقطوعة.

والقيمة `2.2f` بتحدد قوة الـ Emission.

استخدمنا `sharedMaterial` لتعيين الخامة المشتركة بدل إنشاء نسخة Material منفصلة لكل Renderer.

---

## 10. Spawn — إنشاء FuseBox

```csharp
public static FuseBox Spawn(Vector3 groundPosition, Transform parent)
{
    var body = LevelGenerator.MakeBox(parent, "FuseBox",
        groundPosition + Vector3.up * 1.3f, new Vector3(1.0f, 1.4f, 0.35f),
        ProceduralMaterials.Locker);

    var box = body.AddComponent<FuseBox>();

    var lamp = LevelGenerator.MakeBox(body.transform, "Indicator",
        groundPosition + new Vector3(0f, 1.85f, -0.25f), new Vector3(0.16f, 0.16f, 0.08f),
        ProceduralMaterials.Emissive(new Color(1f, 0.25f, 0.2f), 2.2f));

    Destroy(lamp.GetComponent<Collider>());
    box._indicator = lamp.GetComponent<Renderer>();

    return box;
}
```

الدالة دي مسؤولة عن إنشاء صندوق الفيوزات أثناء توليد المستوى.

### إنشاء جسم الصندوق

```csharp
var body = LevelGenerator.MakeBox(parent, "FuseBox",
    groundPosition + Vector3.up * 1.3f, new Vector3(1.0f, 1.4f, 0.35f),
    ProceduralMaterials.Locker);
```

بنستخدم `LevelGenerator.MakeBox()` لإنشاء جسم الصندوق.

المعاملات:

- `parent`: العنصر الأب في الـ Hierarchy.
- `"FuseBox"`: اسم الـ GameObject.
- `groundPosition + Vector3.up * 1.3f`: مكان الصندوق، مرفوع 1.3 وحدة عن الأرض.
- `new Vector3(1.0f, 1.4f, 0.35f)`: أبعاد الصندوق.
- `ProceduralMaterials.Locker`: الخامة المستخدمة.

### إضافة FuseBox Component

```csharp
var box = body.AddComponent<FuseBox>();
```

بنضيف كلاس `FuseBox` على جسم الصندوق عشان يبقى قابل للتفاعل.

### إنشاء مؤشر الكهرباء

```csharp
var lamp = LevelGenerator.MakeBox(body.transform, "Indicator",
    groundPosition + new Vector3(0f, 1.85f, -0.25f), new Vector3(0.16f, 0.16f, 0.08f),
    ProceduralMaterials.Emissive(new Color(1f, 0.25f, 0.2f), 2.2f));
```

بننشئ صندوقًا صغيرًا يمثل لمبة المؤشر.

- `body.transform`: بيخلي المؤشر تابعًا لجسم الـ FuseBox في الـ Hierarchy.
- `"Indicator"`: اسم المؤشر.
- `groundPosition + new Vector3(0f, 1.85f, -0.25f)`: مكانه.
- `new Vector3(0.16f, 0.16f, 0.08f)`: أبعاده.
- `ProceduralMaterials.Emissive(...)`: خامة حمراء مضيئة.

### إزالة Collider الخاص باللمبة

```csharp
Destroy(lamp.GetComponent<Collider>());
```

بنحذف الـ Collider من اللمبة الصغيرة.

السبب إننا مش محتاجين اللاعب يتفاعل مع المؤشر نفسه؛ التفاعل بيكون مع صندوق الفيوزات.

### حفظ Renderer

```csharp
box._indicator = lamp.GetComponent<Renderer>();
```

بنحفظ الـ Renderer في متغير `_indicator` عشان نقدر نغير لون اللمبة بعد كده.

### إرجاع الصندوق

```csharp
return box;
```

بنرجع الـ FuseBox اللي اتعمل.

---

# Part 2: ExitDoor

## 11. وظيفة ExitDoor

```csharp
public class ExitDoor : MonoBehaviour, IInteractable
```

ده الكلاس المسؤول عن باب الخروج النهائي من المستوى.

الباب بيكون غير قابل للفتح في البداية، وبيسمح للاعب بالخروج بعد استعادة الكهرباء عن طريق تركيب كل الفيوزات المطلوبة.

## 12. المتغيرات

```csharp
Renderer _renderer;
```

متغير بيحتفظ بالـ Renderer الخاص بالباب.

بنستخدمه لتغيير مظهر الباب حسب حالة الكهرباء.

---

## 13. Prompt — النص الظاهر عند باب الخروج

```csharp
public string Prompt
{
    get
    {
        var gm = GameManager.Instance;
        if (gm != null && gm.PowerRestored) return "Open the door";
        return "Sealed - the door has no power";
    }
}
```

بنحدد النص بناءً على حالة الكهرباء.

لو الكهرباء رجعت:

`Open the door`

لو الكهرباء لسه مقطوعة:

`Sealed - the door has no power`

وده بيوضح للاعب ليه مش قادر يخرج.

---

## 14. CanInteract — التحقق من إمكانية فتح الباب

```csharp
public bool CanInteract(PlayerController player) =>
    GameManager.Instance != null && GameManager.Instance.PowerRestored;
```

الدالة بترجع `true` فقط لو:

1. `GameManager.Instance` موجود.
2. `PowerRestored` قيمتها `true`.

يعني اللاعب مش هيقدر يتفاعل مع باب الخروج قبل استعادة الكهرباء.

---

## 15. Interact — تنفيذ الخروج

```csharp
public void Interact(PlayerController player)
{
    AudioSource.PlayClipAtPoint(ProceduralAudio.DoorCreak, transform.position, 0.9f);
    GameManager.Instance?.OnEscaped();
}
```

لما اللاعب يتفاعل مع الباب:

### تشغيل صوت الباب

```csharp
AudioSource.PlayClipAtPoint(ProceduralAudio.DoorCreak, transform.position, 0.9f);
```

بيشغل صوت فتح الباب عند مكانه بمستوى صوت `0.9`.

### تسجيل نجاح الهروب

```csharp
GameManager.Instance?.OnEscaped();
```

بنستدعي `OnEscaped()` من `GameManager`.

الدالة دي مسؤولة عن التعامل مع حالة نجاح اللاعب في الهروب وإنهاء الجولة.

---

## 16. Update — تغيير مظهر باب الخروج

```csharp
void Update()
{
    if (_renderer == null) return;

    bool powered = GameManager.Instance != null && GameManager.Instance.PowerRestored;

    _renderer.sharedMaterial = powered
        ? ProceduralMaterials.Emissive(new Color(0.35f, 0.9f, 0.5f), 1.4f)
        : ProceduralMaterials.RustMetal;
}
```

الدالة دي بتشتغل باستمرار أثناء اللعب عشان تحافظ على مظهر الباب متوافقًا مع حالة الكهرباء.

### التحقق من Renderer

```csharp
if (_renderer == null) return;
```

لو مفيش Renderer، مش هنقدر نغير الخامة.

### تحديد حالة الكهرباء

```csharp
bool powered = GameManager.Instance != null && GameManager.Instance.PowerRestored;
```

بنحدد هل الكهرباء رجعت.

### اختيار الخامة

```csharp
_renderer.sharedMaterial = powered
    ? ProceduralMaterials.Emissive(new Color(0.35f, 0.9f, 0.5f), 1.4f)
    : ProceduralMaterials.RustMetal;
```

لو الكهرباء رجعت:
- الباب يحصل على خامة خضراء مضيئة.
- ده بيساعد اللاعب يعرف مكان الخروج من مسافة.

لو الكهرباء مقطوعة:
- الباب يستخدم خامة RustMetal.
- بيظهر كأنه باب معدني قديم وغير نشط.

استخدام `sharedMaterial` هنا بيسمح بمشاركة الخامة بدل إنشاء نسخة مستقلة لكل Renderer.

---

## 17. Spawn — إنشاء ExitDoor

```csharp
public static ExitDoor Spawn(Vector3 groundPosition, Transform parent)
{
    var body = LevelGenerator.MakeBox(parent, "ExitDoor",
        groundPosition + Vector3.up * 1.4f, new Vector3(1.6f, 2.8f, 0.3f),
        ProceduralMaterials.RustMetal);

    var door = body.AddComponent<ExitDoor>();
    door._renderer = body.GetComponent<Renderer>();
    return door;
}
```

الدالة دي مسؤولة عن إنشاء باب الخروج أثناء توليد المستوى.

### إنشاء جسم الباب

```csharp
var body = LevelGenerator.MakeBox(parent, "ExitDoor",
    groundPosition + Vector3.up * 1.4f, new Vector3(1.6f, 2.8f, 0.3f),
    ProceduralMaterials.RustMetal);
```

بننشئ صندوقًا يمثل الباب باستخدام `MakeBox()`.

الأبعاد:
- العرض: 1.6.
- الارتفاع: 2.8.
- العمق: 0.3.

والخامة الافتراضية هي `RustMetal`.

### إضافة ExitDoor Component

```csharp
var door = body.AddComponent<ExitDoor>();
```

بنضيف كلاس `ExitDoor` عشان الباب يبقى قابلًا للتفاعل.

### حفظ Renderer

```csharp
door._renderer = body.GetComponent<Renderer>();
```

بنحفظ Renderer الخاص بالباب عشان نقدر نغير خامته عند رجوع الكهرباء.

### إرجاع الباب

```csharp
return door;
```

بنرجع الـ ExitDoor اللي تم إنشاؤه.

---

# 18. العلاقة بين FuseBox و ExitDoor

الاتنين مرتبطين ببعض عن طريق `GameManager`.

تسلسل الهدف:

1. اللاعب يجمع الفيوزات المطلوبة.
2. يذهب إلى FuseBox.
3. يركب الفيوزات.
4. كل عملية تركيب تصدر صوتًا قد يسمعه الوحش.
5. عند اكتمال الفيوزات، `GameManager` يحدّث حالة `PowerRestored`.
6. لمبة FuseBox تتغير إلى اللون الأخضر.
7. باب الخروج يتحول إلى مظهر مضيء.
8. اللاعب يقدر يتفاعل مع ExitDoor.
9. يتم استدعاء `OnEscaped()` لتسجيل نجاح الهروب.

## 19. الفرق بين الكلاسين

| المقارنة | FuseBox | ExitDoor |
|---|---|---|
| الوظيفة | تركيب الفيوزات | الخروج من المستوى |
| شرط التفاعل | اللاعب معاه Fuse والكهرباء مقطوعة | الكهرباء رجعت |
| الصوت | PowerUp وصوت Noise Event | DoorCreak |
| التأثير على الوحش | يصدر صوتًا يستكشفه الوحش | لا يسجل Noise Event في الكود |
| المظهر | مؤشر أحمر أو أخضر | معدن صدئ أو باب مضيء |
| النتيجة | التقدم في استعادة الكهرباء | إنهاء الجولة بالهروب |

---

## الخلاصة

الملف بيطبق جزءًا أساسيًا من نظام الأهداف في Hollowmere:

**FuseBox** بيخلي اللاعب يستعيد الكهرباء، لكن تركيب الفيوزات بيصدر أصواتًا ممكن تكشف مكانه للوحش.

**ExitDoor** بيكون مقفولًا وظيفيًا لحد ما الكهرباء ترجع، وبعدها يسمح للاعب بالهروب وإنهاء الجولة.

أهم المفاهيم المستخدمة:
- `IInteractable`: توحيد نظام التفاعل.
- `GameManager`: إدارة حالة الأهداف والكهرباء.
- `NoiseSystem`: تسجيل الأصوات اللي ممكن الوحش يسمعها.
- `ProceduralMaterials`: تغيير مظهر العناصر أثناء اللعب.
- `LevelGenerator`: إنشاء العناصر داخل المستوى.
