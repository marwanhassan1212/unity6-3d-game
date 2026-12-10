# PickupBase.cs — Collectible Items System

## 1. وظيفة الملف

الملف مسؤول عن العناصر القابلة للجمع داخل اللعبة.

حاليًا بيحتوي على ثلاثة Classes:

1. `PickupBase`: الكلاس الأساسي المشترك بين جميع العناصر.
2. `BatteryPickup`: العنصر المسؤول عن استعادة شحن الـ Flashlight.
3. `FusePickup`: العنصر المسؤول عن جمع الفيوزات المطلوبة لاستعادة الكهرباء.

كل العناصر دي بتشترك في:
- الحركة لأعلى ولأسفل بشكل مستمر (Bob).
- الدوران البطيء (Spin).
- إمكانية التفاعل باستخدام زر `E`.
- تشغيل صوت عند الجمع.
- اختفاء العنصر بعد جمعه.

---

# Part 1: PickupBase

## 2. المكتبات المستخدمة

```csharp
using Hollowmere.Core;
using Hollowmere.Gen;
using Hollowmere.Player;
using UnityEngine;
```

- `Hollowmere.Core`: للوصول إلى `GameManager`.
- `Hollowmere.Gen`: لإنشاء العناصر واستخدام الخامات.
- `Hollowmere.Player`: للوصول إلى أنظمة اللاعب.
- `UnityEngine`: لاستخدام مكونات Unity المختلفة.

## 3. تعريف PickupBase

```csharp
public abstract class PickupBase : MonoBehaviour, IInteractable
```

الكلاس بيستخدم ثلاث مفاهيم:

**MonoBehaviour**

بيخليه Component يقدر يشتغل داخل Unity ويستخدم `Start()` و`Update()`.

**IInteractable**

بيخليه متوافق مع نظام التفاعل الموحد في اللعبة.

**abstract**

معناها إن ده Base Class مش المفروض نعمل منه Object مباشر.

بدل كده بنستخدمه كأساس لكلاسات متخصصة زي `BatteryPickup` و`FusePickup`.

الهدف هو مشاركة الكود المشترك بدل تكراره.

---

## 4. Prompt

```csharp
public abstract string Prompt { get; }
```

دي Property مجردة (Abstract Property).

معناها إن `PickupBase` بيجبر أي Class يرث منه إنه يحدد النص اللي يظهر للاعب.

مثلًا:

في `BatteryPickup`:

```csharp
public override string Prompt => "Take battery";
```

وفي `FusePickup`:

```csharp
public override string Prompt => "Take fuse";
```

استخدمنا `override` لأننا بننفذ الـ Property اللي اتعرفت في الـ Base Class.

---

## 5. متغيرات الحركة

```csharp
protected float BobHeight = 0.12f;
protected float BobSpeed = 1.6f;
protected float SpinSpeed = 40f;
```

المتغيرات دي مسؤولة عن الشكل والحركة البصرية للعناصر.

**BobHeight**

أقصى ارتفاع يتحركه العنصر لأعلى وأسفل.

القيمة الافتراضية `0.12` وحدة.

**BobSpeed**

سرعة الحركة الرأسية.

القيمة الافتراضية `1.6`.

**SpinSpeed**

سرعة دوران العنصر بالدرجات في الثانية.

القيمة الافتراضية `40`.

استخدمنا `protected` عشان الكلاسات اللي بترث من `PickupBase` تقدر تعدل القيم دي.

مثلًا الـ Fuse بيستخدم حركة أسرع من البطارية.

---

## 6. المتغيرات الداخلية

```csharp
Vector3 _basePosition;
float _phase;
```

**_basePosition**

بيحتفظ بمكان العنصر الأصلي قبل بداية حركة الـ Bob.

بنحتاجه عشان العنصر يتحرك حول مكانه الأصلي بدل ما يستمر في الصعود أو الهبوط.

**_phase**

قيمة بتحدد نقطة البداية للحركة الدورية.

كل عنصر بياخد Phase مختلفة بشكل عشوائي، عشان العناصر الموجودة في المستوى متتحركش كلها بنفس التوقيت.

---

## 7. Start — تهيئة الحركة

```csharp
protected virtual void Start()
{
    _basePosition = transform.position;
    _phase = Random.value * Mathf.PI * 2f;
}
```

دالة `Start()` بتتنفذ مرة واحدة عند بداية تشغيل الـ Component.

### حفظ المكان الأصلي

```csharp
_basePosition = transform.position;
```

بنحفظ مكان العنصر الحالي.

### تحديد بداية عشوائية للحركة

```csharp
_phase = Random.value * Mathf.PI * 2f;
```

- `Random.value`: بترجع قيمة عشوائية بين 0 و1.
- `Mathf.PI`: قيمة Pi الرياضية.
- `Mathf.PI * 2f`: دورة كاملة بالراديان.

بالتالي كل عنصر بياخد نقطة بداية عشوائية للحركة.

**virtual** معناها إن الكلاسات اللي بترث من `PickupBase` تقدر تعمل Override للدالة وتضيف سلوك خاص بيها، مع الاحتفاظ بتنفيذ الدالة الأصلية عن طريق `base.Start()`.

---

## 8. Update — حركة العناصر

```csharp
protected virtual void Update()
{
    float t = Time.time * BobSpeed + _phase;
    transform.position = _basePosition + Vector3.up * (Mathf.Sin(t) * BobHeight);
    transform.Rotate(Vector3.up, SpinSpeed * Time.deltaTime, Space.World);
}
```

الدالة دي بتتنفذ كل Frame، وبتتحكم في حركة العنصر.

### حساب الوقت

```csharp
float t = Time.time * BobSpeed + _phase;
```

- `Time.time`: الوقت اللي عدى من بداية اللعبة.
- `BobSpeed`: سرعة الحركة.
- `_phase`: نقطة البداية العشوائية.

بنجمعهم عشان نحدد المرحلة الحالية من الحركة.

### الحركة لأعلى وأسفل

```csharp
transform.position = _basePosition + Vector3.up * (Mathf.Sin(t) * BobHeight);
```

هنا بنستخدم دالة `Mathf.Sin()` لإنشاء حركة دورية ناعمة.

- `Mathf.Sin(t)`: بترجع قيمة بين -1 و1.
- `BobHeight`: بتحدد مقدار الحركة.
- `Vector3.up`: اتجاه الحركة الرأسي لأعلى.

بالتالي العنصر بيتحرك لأعلى وأسفل حول مكانه الأصلي.

**مثال:**

لو `BobHeight = 0.12`، العنصر بيتحرك تقريبًا 0.12 وحدة فوق وتحت مكانه الأساسي.

### دوران العنصر

```csharp
transform.Rotate(Vector3.up, SpinSpeed * Time.deltaTime, Space.World);
```

بنخلي العنصر يدور حول المحور الرأسي Y.

- `Vector3.up`: محور الدوران.
- `SpinSpeed`: سرعة الدوران.
- `Time.deltaTime`: الوقت المستغرق في الـ Frame الحالي.
- `Space.World`: الدوران بيكون بالنسبة لمحاور العالم، مش المحاور المحلية للعنصر.

استخدام `Time.deltaTime` بيخلي سرعة الدوران مرتبطة بالوقت بدل عدد الـ Frames، وبالتالي تكون أكثر ثباتًا مع اختلاف FPS.

---

## 9. CanInteract — السماح بالتفاعل

```csharp
public virtual bool CanInteract(PlayerController player) => true;
```

الدالة دي بتحدد هل اللاعب يقدر يجمع العنصر ولا لأ.

في الـ Base Class بنرجع `true` بشكل افتراضي.

يعني أي Pickup بيورث من الكلاس ده هيكون قابلًا للتفاعل، إلا لو الكلاس الابن عمل Override للدالة وغير السلوك.

مثال مهم: البطارية بتعمل Override للدالة عشان تمنع جمع بطارية جديدة لو الشحن ممتلئ تقريبًا.

---

## 10. Interact — تنفيذ عملية الجمع

```csharp
public abstract void Interact(PlayerController player);
```

دي Abstract Method.

معناها إن كل Class يرث من `PickupBase` لازم يحدد بنفسه إيه اللي يحصل لما اللاعب يجمع العنصر.

لأن طريقة جمع البطارية مختلفة عن طريقة جمع الفيوز.

---

## 11. Consume — استهلاك العنصر وإزالته

```csharp
protected void Consume()
{
    AudioSource.PlayClipAtPoint(ProceduralAudio.Pickup, transform.position, 0.7f);
    Destroy(gameObject);
}
```

دي دالة مشتركة بتنفذ الخطوات النهائية بعد جمع العنصر.

### تشغيل صوت الجمع

```csharp
AudioSource.PlayClipAtPoint(ProceduralAudio.Pickup, transform.position, 0.7f);
```

بتشغل صوت الجمع عند مكان العنصر.

### حذف العنصر

```csharp
Destroy(gameObject);
```

بتطلب من Unity حذف الـ GameObject بالكامل.

استخدمنا `protected` عشان الكلاسات اللي بترث من `PickupBase` تقدر تستدعي الدالة.

وبالتالي مش محتاجين نكرر تشغيل الصوت وحذف العنصر في كل Pickup.

---

## 12. BuildBody — إنشاء جسم العنصر

```csharp
protected static GameObject BuildBody(
    string name,
    Vector3 position,
    Vector3 size,
    Material material,
    Transform parent)
{
    var go = LevelGenerator.MakeBox(parent, name, position, size, material);

    var collider = go.GetComponent<Collider>();
    if (collider != null) collider.isTrigger = true;

    return go;
}
```

دي Static Helper Method مسؤولة عن إنشاء الجسم الأساسي لأي Pickup.

### Parameters

- `name`: اسم العنصر.
- `position`: مكانه في العالم.
- `size`: أبعاده.
- `material`: الخامة المستخدمة.
- `parent`: العنصر الأب في الـ Hierarchy.

### إنشاء الجسم

```csharp
var go = LevelGenerator.MakeBox(parent, name, position, size, material);
```

بنستخدم `MakeBox()` لإنشاء GameObject على شكل Box.

### الحصول على Collider

```csharp
var collider = go.GetComponent<Collider>();
```

بنجيب الـ Collider الموجود على الجسم.

### تحويله إلى Trigger

```csharp
if (collider != null) collider.isTrigger = true;
```

بنخلي الـ Collider من نوع Trigger.

الهدف إن اللاعب يقدر يمشي من خلال العنصر من غير ما يصطدم بيه كأنه جسم صلب.

وفي نفس الوقت يفضل ممكن نظام التفاعل يكتشفه عن طريق Raycast، لأن Trigger Colliders ممكن يتم اكتشافها بالـ Raycast حسب إعدادات الاستعلام.

### إرجاع العنصر

```csharp
return go;
```

بنرجع الـ GameObject اللي اتعمل عشان الكلاس المتخصص يقدر يضيف عليه Component الخاص بيه.

---

# Part 2: BatteryPickup

## 13. وظيفة BatteryPickup

```csharp
public class BatteryPickup : PickupBase
```

ده الكلاس المسؤول عن البطاريات اللي اللاعب بيجمعها عشان يستعيد شحن الـ Flashlight.

بيورث من `PickupBase`، وبالتالي بيحصل تلقائيًا على:
- حركة Bob.
- الدوران.
- صوت الجمع.
- حذف العنصر.
- نظام التفاعل الأساسي.

## 14. قيمة الشحن

```csharp
public float charge = 0.45f;
```

دي كمية الشحن اللي البطارية بتضيفها للـ Flashlight.

القيمة `0.45` معناها زيادة بنسبة 45% لو `AddBattery()` بتتعامل مع الشحن كقيمة من 0 إلى 1، وده متسق مع طريقة فحص `Battery` في الكود.

واستخدام `public` بيخلي القيمة قابلة للتعديل من Inspector داخل Unity.

---

## 15. Prompt

```csharp
public override string Prompt => "Take battery";
```

بنحدد النص اللي يظهر للاعب:

`Take battery`

استخدمنا `override` لتنفيذ الـ Abstract Property الموجودة في `PickupBase`.

---

## 16. CanInteract

```csharp
public override bool CanInteract(PlayerController player) =>
    Flashlight.Instance != null && Flashlight.Instance.Battery < 0.999f;
```

هنا بنعمل Override لدالة `CanInteract()` عشان نحدد شروط جمع البطارية.

عندنا شرطين:

1. `Flashlight.Instance != null`: لازم يكون فيه Flashlight موجود.
2. `Flashlight.Instance.Battery < 0.999f`: لازم الشحن يكون أقل من 99.9%.

لو الشحن ممتلئ تقريبًا، اللاعب مش هيقدر يجمع البطارية.

الهدف هو منع اللاعب من إهدار البطاريات وهو مش محتاجها.

---

## 17. Interact

```csharp
public override void Interact(PlayerController player)
{
    if (Flashlight.Instance == null) return;
    if (!Flashlight.Instance.AddBattery(charge)) return;

    GameManager.Instance?.Notify("Battery collected");
    Consume();
}
```

دي الدالة المسؤولة عن جمع البطارية فعليًا.

### التأكد من وجود Flashlight

```csharp
if (Flashlight.Instance == null) return;
```

لو مفيش Flashlight، العملية بتتوقف.

### إضافة الشحن

```csharp
if (!Flashlight.Instance.AddBattery(charge)) return;
```

بنستدعي `AddBattery()` ونبعت لها كمية الشحن.

الدالة بترجع `bool` حسب نجاح العملية.

استخدام `!` معناه إننا بنفحص حالة الفشل.

لو إضافة الشحن فشلت، بنخرج من الدالة ومبنحذفش البطارية.

### إظهار إشعار

```csharp
GameManager.Instance?.Notify("Battery collected");
```

لو GameManager موجود، بنعرض إشعار إن اللاعب جمع بطارية.

### استهلاك العنصر

```csharp
Consume();
```

بنستدعي الدالة المشتركة اللي بتشغل صوت الجمع وتحذف البطارية.

---

## 18. Spawn — إنشاء البطارية

```csharp
public static BatteryPickup Spawn(Vector3 groundPosition, Transform parent)
{
    var body = BuildBody("Battery", groundPosition + Vector3.up * 0.5f,
        new Vector3(0.16f, 0.34f, 0.16f),
        ProceduralMaterials.Emissive(new Color(0.35f, 0.85f, 0.45f), 1.1f), parent);

    return body.AddComponent<BatteryPickup>();
}
```

الدالة دي بتنشئ البطارية داخل المستوى.

### إنشاء الجسم

بنستخدم `BuildBody()` لإنشاء Box.

- الاسم: `Battery`.
- المكان: نصف وحدة فوق الأرض.
- الأبعاد: `0.16 × 0.34 × 0.16`.
- الخامة: خضراء مضيئة.

### الخامة المضيئة

```csharp
ProceduralMaterials.Emissive(new Color(0.35f, 0.85f, 0.45f), 1.1f)
```

بتدي البطارية لونًا أخضر مع Emission بسيط عشان تكون واضحة في البيئة المظلمة.

### إضافة Component

```csharp
return body.AddComponent<BatteryPickup>();
```

بنضيف `BatteryPickup` على الجسم ونرجع الـ Component الناتج.

---

# Part 3: FusePickup

## 19. وظيفة FusePickup

```csharp
public class FusePickup : PickupBase
```

ده الكلاس المسؤول عن الفيوزات اللي اللاعب بيجمعها عشان يقدر يرجع الكهرباء ويفتح باب الخروج.

بيورث من `PickupBase`، وبالتالي بيستخدم نفس نظام الحركة والجمع والحذف.

---

## 20. Prompt

```csharp
public override string Prompt => "Take fuse";
```

النص اللي يظهر للاعب عند النظر للفيوز:

`Take fuse`

---

## 21. Start — تخصيص حركة الفيوز

```csharp
protected override void Start()
{
    base.Start();
    BobHeight = 0.16f;
    SpinSpeed = 60f;
}
```

هنا بنعمل Override لدالة `Start()` الموجودة في `PickupBase`.

### استدعاء Base.Start()

```csharp
base.Start();
```

دي نقطة مهمة جدًا.

بنستدعي تنفيذ الدالة الأصلية عشان:
- نحفظ مكان الفيوز الأساسي.
- نحدد Phase عشوائية لحركته.

لو نسينا السطر ده، القيم الافتراضية لـ `_basePosition` و`_phase` مش هتتجهز بالطريقة المطلوبة.

### تعديل حركة الفيوز

```csharp
BobHeight = 0.16f;
SpinSpeed = 60f;
```

بنخلي الفيوز يتحرك ويدور بشكل مختلف عن البطارية.

| الخاصية | PickupBase | FusePickup |
|---|---:|---:|
| BobHeight | 0.12 | 0.16 |
| SpinSpeed | 40 | 60 |

يعني الفيوز حركته الرأسية أكبر ودورانه أسرع.

---

## 22. Interact — جمع الفيوز

```csharp
public override void Interact(PlayerController player)
{
    GameManager.Instance?.CollectFuse();
    Consume();
}
```

لما اللاعب يتفاعل مع الفيوز:

### تحديث عدد الفيوزات

```csharp
GameManager.Instance?.CollectFuse();
```

بنستدعي `CollectFuse()` من `GameManager` عشان نسجل إن اللاعب جمع Fuse جديد.

استخدام `?.` معناه إن الدالة مش هتتنفذ لو `GameManager.Instance` تساوي `null`.

### حذف الفيوز

```csharp
Consume();
```

بنستدعي الدالة المشتركة لتشغيل صوت الجمع وحذف العنصر.

---

## 23. Spawn — إنشاء الفيوز

```csharp
public static FusePickup Spawn(Vector3 groundPosition, Transform parent)
{
    var body = BuildBody("Fuse", groundPosition + Vector3.up * 0.6f,
        new Vector3(0.22f, 0.3f, 0.22f),
        ProceduralMaterials.Emissive(new Color(1f, 0.72f, 0.2f), 2.0f), parent);

    return body.AddComponent<FusePickup>();
}
```

الدالة دي مسؤولة عن إنشاء الفيوز داخل المستوى.

### إنشاء الجسم

- الاسم: `Fuse`.
- المكان: 0.6 وحدة فوق الأرض.
- الأبعاد: `0.22 × 0.3 × 0.22`.
- الخامة: برتقالية مائلة للأصفر ومضيئة.

### إضافة Component

```csharp
return body.AddComponent<FusePickup>();
```

بنضيف `FusePickup` على الجسم ونرجع الـ Component.

---

# 24. الفرق بين BatteryPickup و FusePickup

| المقارنة | BatteryPickup | FusePickup |
|---|---|---|
| الوظيفة | استعادة شحن الكشاف | جمع الفيوزات |
| Prompt | Take battery | Take fuse |
| CanInteract | يتحقق من شحن الكشاف | يستخدم السماح الافتراضي |
| Interact | AddBattery | CollectFuse |
| الحركة | القيم الافتراضية | حركة ودوران أسرع |
| اللون | أخضر | أصفر/برتقالي |

# 25. المفاهيم البرمجية المهمة في الملف

**Inheritance**

استخدام `PickupBase` ككلاس أساسي، ووراثة `BatteryPickup` و`FusePickup` منه.

**Abstraction**

استخدام `abstract` لإجبار الكلاسات المشتقة على تحديد `Prompt` و`Interact()`.

**Polymorphism**

استخدام `override` عشان كل نوع Pickup ينفذ نفس الدالة بطريقة مختلفة.

**Encapsulation**

استخدام `protected` للسماح للكلاسات المشتقة بالوصول للمتغيرات والدوال المشتركة، مع الاحتفاظ ببعض البيانات داخل الكلاس الأساسي.

**Code Reusability**

تجميع الحركة والدوران والصوت والحذف وإنشاء الجسم في مكان واحد بدل تكرارهم في كل Class.

---

## الخلاصة

`PickupBase.cs` هو الأساس المشترك لنظام العناصر القابلة للجمع في Hollowmere.

- `PickupBase`: مسؤول عن السلوك المشترك والحركة والشكل العام.
- `BatteryPickup`: مسؤول عن استعادة شحن الـ Flashlight.
- `FusePickup`: مسؤول عن جمع الفيوزات المطلوبة لاستعادة الكهرباء.

أهم فكرة في التصميم هي إننا استخدمنا **Inheritance وPolymorphism** لتقليل تكرار الكود، مع الاحتفاظ بسلوك مستقل لكل نوع من العناصر.
