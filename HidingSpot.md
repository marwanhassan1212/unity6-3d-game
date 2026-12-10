# HidingSpot.cs — نظام الاختباء (Hiding System)

## 1. وظيفة الملف

الملف مسؤول عن إنشاء وإدارة أماكن الاختباء داخل اللعبة.

اللاعب يقدر:
- يدخل الـ Locker ويستخبى جواه.
- يخرج منه باستخدام زر التفاعل `E`.
- يختفي عن رؤية الوحش أثناء الاختباء.
- يتوقف عن الحركة أثناء وجوده داخل الـ Locker.

لكن الاختباء مش حماية مطلقة؛ لأن الوحش ممكن يكون شاف اللاعب وهو بيدخل، وبالتالي يقدر يتوجه لمكانه.

---

## 2. المكتبات المستخدمة

```csharp
using Hollowmere.Core;
using Hollowmere.Gen;
using Hollowmere.Player;
using UnityEngine;
```

- `Hollowmere.Core`: للوصول إلى `GameManager` المسؤول عن إدارة اللعبة والإشعارات.
- `Hollowmere.Gen`: للوصول إلى `LevelGenerator` و`ProceduralMaterials` المسؤولين عن إنشاء الـ Locker ومظهره.
- `Hollowmere.Player`: للوصول إلى `PlayerController` و`PlayerInput` و`PlayerStatus`.
- `UnityEngine`: لاستخدام مكونات Unity مثل `MonoBehaviour` و`Vector3` و`CharacterController`.

## 3. تعريف الكلاس

```csharp
public class HidingSpot : MonoBehaviour, IInteractable
```

الكلاس بيستخدم حاجتين:

**MonoBehaviour**

معناها إن الكلاس يقدر يشتغل كمكون داخل Unity GameObject، ويستخدم Unity Events زي `Update()`.

**IInteractable**

ده Interface بيخلي الـ HidingSpot يطبق نظام التفاعل الموجود في اللعبة.

وبالتالي لازم يوفر الدوال والخصائص المطلوبة منه، زي:
- `Prompt`
- `CanInteract()`
- `Interact()`

---

## 4. المتغيرات والخصائص

### Occupied

```csharp
public static HidingSpot Occupied { get; private set; }
```

ده أهم متغير في نظام الاختباء.

بيحدد مكان الاختباء اللي اللاعب موجود جواه حاليًا.

- `static`: فيه قيمة مشتركة بين كل أماكن الاختباء.
- `public`: باقي الكلاسات تقدر تقرأ قيمته.
- `private set`: باقي الكلاسات مينفعش تغير قيمته مباشرة.

مثال:

```csharp
if (HidingSpot.Occupied != null)
{
    // Player is inside a hiding spot.
}
```

لو القيمة `null`، اللاعب مش مستخبي في أي Locker.

لو فيها Reference لأحد كائنات `HidingSpot`، يبقى اللاعب مستخبي جواه.

استخدام متغير واحد بالشكل ده بيضمن إن النظام يتعامل مع مكان اختباء مشغول واحد في نفس الوقت.

### Prompt

```csharp
public string Prompt => Occupied == this ? "Get out" : "Hide";
```

دي Property بتحدد النص اللي يظهر للاعب عند التفاعل.

استخدمنا هنا `Ternary Operator`:

```csharp
condition ? valueIfTrue : valueIfFalse
```

يعني:
- لو مكان الاختباء الحالي هو المكان اللي اللاعب موجود فيه، تظهر `Get out`.
- غير كده تظهر `Hide`.

### CanInteract

```csharp
public bool CanInteract(PlayerController player) => Occupied == null || Occupied == this;
```

بتحدد هل اللاعب مسموح له يتفاعل مع مكان الاختباء ده ولا لأ.

الشرط الأول:

```csharp
Occupied == null
```

معناه إن مفيش مكان اختباء مشغول حاليًا.

الشرط الثاني:

```csharp
Occupied == this
```

معناه إن اللاعب موجود بالفعل في نفس مكان الاختباء، وبالتالي مسموح له يخرج منه.

استخدمنا `||` بمعنى OR، يعني يكفي تحقق شرط واحد.

**مثال:**

لو اللاعب مستخبي في Locker رقم 1، مش هيقدر يدخل Locker رقم 2، لكنه يقدر يتفاعل مع Locker رقم 1 عشان يخرج.

### المتغيرات الداخلية

```csharp
Vector3 _interiorPosition;
Vector3 _exitPosition;
int _lastToggleFrame = -1;
```

**_interiorPosition**

المكان اللي اللاعب هيتنقل إليه داخل الـ Locker عند الاختباء.

**_exitPosition**

المكان اللي اللاعب كان واقف فيه قبل ما يدخل، وده المكان اللي هيرجع إليه عند الخروج.

**_lastToggleFrame**

بيسجل رقم آخر Frame حصل فيه تغيير لحالة الاختباء.

قيمته الابتدائية `-1` عشان نضمن إنه مش متساوي مع رقم الـ Frame الحالي في البداية.

---

## 5. Interact — تنفيذ التفاعل

```csharp
public void Interact(PlayerController player)
{
    if (Time.frameCount == _lastToggleFrame) return;
    _lastToggleFrame = Time.frameCount;

    if (Occupied == this) Exit(player);
    else Enter(player);
}
```

دي الدالة اللي بيستدعيها نظام التفاعل لما اللاعب يضغط زر التفاعل على الـ Locker.

### منع التفاعل مرتين في نفس Frame

```csharp
if (Time.frameCount == _lastToggleFrame) return;
_lastToggleFrame = Time.frameCount;
```

- `Time.frameCount`: رقم الـ Frame الحالي منذ بداية تشغيل اللعبة.
- لو نفس الـ Frame اتسجل قبل كده، الدالة بتخرج باستخدام `return`.
- غير كده بنسجل رقم الـ Frame الحالي.

الهدف هو منع تنفيذ الدخول أو الخروج مرتين بسبب وصول أكثر من استدعاء في نفس الـ Frame.

### تحديد العملية المطلوبة

```csharp
if (Occupied == this) Exit(player);
else Enter(player);
```

لو اللاعب موجود بالفعل في الـ Locker ده، ينفذ `Exit()`.

لو مش موجود فيه، ينفذ `Enter()`.

---

## 6. Update — الخروج أثناء الاختباء

```csharp
void Update()
{
    if (Occupied != this) return;
    if (!PlayerInput.InteractPressed) return;
    if (Time.frameCount == _lastToggleFrame) return;

    _lastToggleFrame = Time.frameCount;
    Exit(PlayerController.Instance);
}
```

ليه محتاجين `Update()` هنا؟

لما اللاعب يدخل الـ Locker، ممكن يبقى مش شايف أي Collider يقدر يعمل عليه Raycast عشان يتفاعل معاه.

بالتالي مش هيقدر يعتمد على نظام التفاعل الطبيعي للخروج.

الحل إننا نراقب زر التفاعل مباشرة طالما اللاعب مستخبي.

**شرح الشروط:**

1. لو اللاعب مش موجود في الـ Locker الحالي، نخرج من الدالة.
2. لو زر التفاعل مش مضغوط، نخرج من الدالة.
3. لو التفاعل حصل بالفعل في نفس الـ Frame، نمنع تكراره.
4. نسجل رقم الـ Frame.
5. نستدعي `Exit()` لإخراج اللاعب.

```csharp
Exit(PlayerController.Instance);
```

هنا بنستخدم `Instance` للوصول إلى نسخة الـ PlayerController الموجودة في اللعبة.

---

## 7. Enter — دخول مكان الاختباء

```csharp
void Enter(PlayerController player)
{
    if (player == null || Occupied != null) return;

    Occupied = this;
    _exitPosition = player.transform.position;

    Teleport(player, _interiorPosition);
    player.Frozen = true;

    var status = player.GetComponent<PlayerStatus>();
    if (status != null) status.IsHidden = true;

    AudioSource.PlayClipAtPoint(ProceduralAudio.DoorCreak, transform.position, 0.4f);
    GameManager.Instance?.Notify("Hidden - E to get out");
}
```

دي الدالة المسؤولة عن إدخال اللاعب داخل الـ Locker.

### أولًا: التحقق من إمكانية الدخول

```csharp
if (player == null || Occupied != null) return;
```

بنمنع الدخول لو:
- مفيش PlayerController صالح.
- فيه مكان اختباء تاني مشغول بالفعل.

### ثانيًا: تسجيل مكان الاختباء

```csharp
Occupied = this;
_exitPosition = player.transform.position;
```

- `Occupied = this`: بنحدد إن الـ Locker الحالي أصبح مشغولًا.
- `_exitPosition`: بنحفظ مكان اللاعب الأصلي قبل نقله.

### ثالثًا: نقل اللاعب

```csharp
Teleport(player, _interiorPosition);
```

بننقل اللاعب إلى المكان الداخلي المحدد للـ Locker.

### رابعًا: تجميد الحركة

```csharp
player.Frozen = true;
```

بنمنع اللاعب من الحركة أثناء الاختباء.

الهدف إن اللاعب ميتحركش خارج مكانه وهو مستخبي.

### خامسًا: تحديث حالة اللاعب

```csharp
var status = player.GetComponent<PlayerStatus>();
if (status != null) status.IsHidden = true;
```

بنجيب مكون `PlayerStatus` الموجود على اللاعب.

- `GetComponent<PlayerStatus>()`: بيبحث عن المكون على نفس GameObject.
- `status != null`: بيتأكد إن المكون موجود قبل استخدامه.
- `IsHidden = true`: بيبلغ باقي أنظمة اللعبة إن اللاعب مستخبي.

ودي نقطة مهمة لأن نظام رؤية الوحش `Entity` بيستخدم حالة الاختباء في تحديد إذا كان يقدر يشوف اللاعب ولا لأ.

### سادسًا: تشغيل الصوت

```csharp
AudioSource.PlayClipAtPoint(ProceduralAudio.DoorCreak, transform.position, 0.4f);
```

بيشغل صوت صرير الباب عند مكان الـ Locker.

- `ProceduralAudio.DoorCreak`: الصوت المستخدم.
- `transform.position`: مكان تشغيل الصوت.
- `0.4f`: مستوى الصوت.

### سابعًا: إظهار إشعار

```csharp
GameManager.Instance?.Notify("Hidden - E to get out");
```

بيظهر إشعار للاعب إنه أصبح مستخبي، وإنه يقدر يخرج باستخدام زر `E`.

استخدمنا `?.` عشان نستدعي `Notify()` فقط لو `GameManager.Instance` مش `null`.

---

## 8. Exit — الخروج من مكان الاختباء

```csharp
void Exit(PlayerController player)
{
    if (player == null) return;

    Occupied = null;
    Teleport(player, _exitPosition);
    player.Frozen = false;

    var status = player.GetComponent<PlayerStatus>();
    if (status != null) status.IsHidden = false;

    AudioSource.PlayClipAtPoint(ProceduralAudio.DoorCreak, transform.position, 0.4f);
}
```

دي عكس عملية `Enter()`.

### التحقق من اللاعب

```csharp
if (player == null) return;
```

لو اللاعب مش موجود، مننفذش عملية الخروج.

### تحرير مكان الاختباء

```csharp
Occupied = null;
```

بنعلن إن مكان الاختباء مبقاش مشغول، وبالتالي اللاعب يقدر يستخدم مكان اختباء تاني.

### إعادة اللاعب لمكانه

```csharp
Teleport(player, _exitPosition);
```

بنرجع اللاعب للمكان اللي سجلناه قبل دخوله.

### السماح بالحركة

```csharp
player.Frozen = false;
```

بنلغي تجميد الحركة.

### تحديث PlayerStatus

```csharp
var status = player.GetComponent<PlayerStatus>();
if (status != null) status.IsHidden = false;
```

بنبلغ نظام اللاعب إنه لم يعد مختبئًا.

### تشغيل صوت الباب

بنستخدم نفس صوت صرير الباب اللي اشتغل أثناء الدخول.

---

## 9. Teleport — نقل اللاعب

```csharp
static void Teleport(PlayerController player, Vector3 position)
{
    var cc = player.GetComponent<CharacterController>();
    if (cc != null) cc.enabled = false;

    player.transform.position = position;

    if (cc != null) cc.enabled = true;
}
```

دي دالة مساعدة مسؤولة عن نقل اللاعب لمكان معين.

### ليه بنوقف CharacterController؟

```csharp
var cc = player.GetComponent<CharacterController>();
if (cc != null) cc.enabled = false;
```

لأن `CharacterController` ممكن يتدخل في حركة اللاعب وموقعه أثناء عمله.

عشان كده بنعطله مؤقتًا قبل تغيير مكان اللاعب.

### نقل اللاعب

```csharp
player.transform.position = position;
```

بنغير موقع اللاعب إلى المكان المطلوب.

### إعادة تشغيل CharacterController

```csharp
if (cc != null) cc.enabled = true;
```

بعد النقل بنرجع تفعيله عشان يقدر يتعامل مع البيئة ويتحرك بشكل طبيعي بعد الخروج.

---

## 10. ClearOccupant — إعادة ضبط مكان الاختباء

```csharp
public static void ClearOccupant()
{
    Occupied = null;
}
```

دالة Static بتمسح حالة المكان المشغول.

يعني بتخلي النظام يعتبر إن مفيش لاعب مستخبي حاليًا.

ممكن استخدامها أثناء إعادة ضبط اللعبة أو بدء Run جديدة.

ملحوظة: الدالة دي بتصفر الـ Occupied فقط، ومش بتنقل اللاعب أو تعيد ضبط `Frozen` و`IsHidden` بنفسها.

---

## 11. Spawn — إنشاء Locker داخل اللعبة

```csharp
public static HidingSpot Spawn(Vector3 groundPosition, Transform parent)
{
    var body = LevelGenerator.MakeBox(parent, "Locker",
        groundPosition + Vector3.up * 1.0f, new Vector3(0.9f, 2.0f, 0.75f),
        ProceduralMaterials.Locker);

    var spot = body.AddComponent<HidingSpot>();
    spot._interiorPosition = groundPosition + Vector3.up * 0.05f;
    return spot;
}
```

الدالة دي مسؤولة عن إنشاء مكان الاختباء نفسه أثناء توليد الـ Level.

### Parameters

- `groundPosition`: مكان إنشاء الـ Locker على الأرض.
- `parent`: الـ Transform الأب اللي هيتحط تحته الـ Locker داخل Hierarchy.

### إنشاء جسم الـ Locker

```csharp
var body = LevelGenerator.MakeBox(parent, "Locker",
    groundPosition + Vector3.up * 1.0f, new Vector3(0.9f, 2.0f, 0.75f),
    ProceduralMaterials.Locker);
```

بنستخدم `MakeBox()` من `LevelGenerator` لإنشاء صندوق يمثل جسم الـ Locker.

**المعاملات:**

- `parent`: الأب الخاص بالـ GameObject.
- `"Locker"`: اسم الـ GameObject.
- `groundPosition + Vector3.up * 1.0f`: مكانه في العالم، مع رفعه متر واحد عن الأرض.
- `new Vector3(0.9f, 2.0f, 0.75f)`: أبعاد الـ Locker.
  - العرض: 0.9.
  - الارتفاع: 2.0.
  - العمق: 0.75.
- `ProceduralMaterials.Locker`: الخامة المستخدمة في مظهر الـ Locker.

### إضافة نظام الاختباء

```csharp
var spot = body.AddComponent<HidingSpot>();
```

بنضيف Component من نوع `HidingSpot` على الـ GameObject اللي اتعمل.

وبكده الـ Locker أصبح قابلًا للتفاعل والاختباء بداخله.

### تحديد مكان اللاعب الداخلي

```csharp
spot._interiorPosition = groundPosition + Vector3.up * 0.05f;
```

بنحدد مكان اللاعب داخل الـ Locker، على ارتفاع بسيط جدًا فوق الأرض.

التعليق في الكود بيوضح إن الهدف إن منظور اللاعب يظهر كأنه قاعد أو منخفض داخل الـ Locker.

### إرجاع النتيجة

```csharp
return spot;
```

بنرجع الـ HidingSpot اللي اتعمل، عشان الجزء المسؤول عن توليد المستوى يقدر يحتفظ بالـ Reference بتاعه.

---

## 12. علاقة HidingSpot بباقي أنظمة اللعبة

| النظام | علاقته بالاختباء |
|---|---|
| `IInteractable` | بيوفر واجهة التفاعل مع الـ Locker. |
| `PlayerController` | مسؤول عن حركة اللاعب وتجميدها. |
| `PlayerInput` | بيسمح بالخروج باستخدام زر التفاعل. |
| `PlayerStatus` | بيحتفظ بحالة اللاعب IsHidden. |
| `Entity` | بيستخدم حالة الاختباء أثناء تحديد رؤية اللاعب. |
| `GameManager` | بيعرض إشعار دخول مكان الاختباء. |
| `LevelGenerator` | بينشئ جسم الـ Locker. |
| `ProceduralMaterials` | بيوفر الخامة المستخدمة في الـ Locker. |
| `ProceduralAudio` | بيوفر صوت صرير الباب. |

## الخلاصة

`HidingSpot.cs` مسؤول عن نظام الاختباء بالكامل من ناحية دخول اللاعب وخروجه.

أهم الوظائف:
- إنشاء أماكن الاختباء.
- منع استخدام أكثر من مكان في نفس الوقت.
- حفظ مكان اللاعب قبل الاختباء.
- نقل اللاعب داخل وخارج الـ Locker.
- تجميد الحركة أثناء الاختباء.
- تحديث `PlayerStatus.IsHidden`.
- السماح بالخروج باستخدام زر `E`.

**أهم فكرة في التصميم:** الاختباء بيقلل قدرة الوحش على رؤية اللاعب، لكنه مش بيضمن الأمان؛ وده بيخلي الاختباء جزءًا من استراتيجية النجاة بدل ما يكون وسيلة مضمونة للهروب من الوحش.
