# Interactor.cs — شرح الكود بالكامل

## 1. فكرة الـ Script (Script Overview)

الـ `Interactor` مسؤول عن نظام التفاعل مع العناصر الموجودة في اللعبة.

يعني لما اللاعب يبص ناحية باب أو عنصر قابل للجمع أو مكان اختباء ويضغط على زر `E`، الكلاس ده بيحدد:

1. هل فيه عنصر قابل للتفاعل قدام اللاعب؟
2. هل العنصر موجود داخل مدى التفاعل؟
3. هل العنصر يسمح بالتفاعل حاليًا؟
4. لو اللاعب ضغط `E`، هل ينفذ التفاعل؟

كمان الـ `Interactor` بيوفر معلومات عن العنصر اللي اللاعب بيبص عليه، علشان الـ `HUD` يعرض رسالة التفاعل المناسبة من غير ما يعمل بحث بنفسه داخل الـ Scene.

---

## 2. المكتبات والـ Namespace

```csharp
using Hollowmere.Interact;
using UnityEngine;
```

- `Hollowmere.Interact`: علشان نقدر نستخدم `IInteractable`، وهي Interface بتحدد العقد المشترك بين العناصر اللي اللاعب يقدر يتفاعل معاها.
- `UnityEngine`: المكتبة الأساسية في Unity، ومنها بنستخدم `MonoBehaviour`, `Ray`, `Physics`, `RaycastHit`, `LayerMask` وغيرها.

```csharp
namespace Hollowmere.Player
```

بيحدد إن الكلاس تابع لقسم Player داخل المشروع.

استخدام الـ Namespace بيساعدنا ننظم الكود ونفصل كل مجموعة Scripts عن التانية.

---

## 3. تعريف الكلاس

```csharp
public class Interactor : MonoBehaviour
```

- `public`: بيسمح لباقي الـ Scripts بالتعامل مع الكلاس.
- `class`: تعريف Class جديد.
- `Interactor`: اسم الكلاس.
- `MonoBehaviour`: بيخلي الكلاس Unity Component نقدر نضيفه على GameObject، ويقدر يستخدم Unity Lifecycle Methods زي `Awake()` و`Update()`.

---

## 4. إعدادات التفاعل (Interaction Settings)

```csharp
public float range = 2.6f;
public LayerMask mask = ~0;
```

### أولًا: range

```csharp
public float range = 2.6f;
```

دي أقصى مسافة يقدر اللاعب يكتشف ويتفاعل عندها مع العناصر.

القيمة الافتراضية `2.6f` Unity Units.

يعني لو العنصر أبعد من المسافة دي، مش هيتم اكتشافه عن طريق الـ Raycast.

### ثانيًا: mask

```csharp
public LayerMask mask = ~0;
```

دي بتحدد الـ Layers اللي الـ Raycast مسموح له يفحصها.

`LayerMask` عبارة عن Bitmask بتحدد مجموعة Layers بدل ما نحدد Layer واحدة فقط.

أما `~0` فمعناها إن كل الـ Layers مسموح بفحصها.

ليه استخدمنا `LayerMask`؟

علشان نقدر نتحكم في العناصر اللي نظام التفاعل بيبحث عنها، ونستبعد Layers معينة لو احتجنا.

مثلًا ممكن نخلي نظام التفاعل يتجاهل Layer خاصة بالـ Effects أو عناصر مش المفروض يحصل معاها Interaction.

**ملحوظة:** القيمة الحالية `~0` مش بتستبعد أي Layer بشكل افتراضي.

---

## 5. Properties — العنصر المستهدف وحالة التفاعل

```csharp
public IInteractable Current { get; private set; }
public bool CurrentIsAvailable { get; private set; }
```

### أولًا: Current

```csharp
public IInteractable Current { get; private set; }
```

دي بتحتفظ بمرجع العنصر اللي اللاعب بيبص عليه حاليًا.

نوع البيانات هنا `IInteractable` مش `GameObject`.

ليه؟

لأننا مهتمين بقدرة العنصر على تنفيذ التفاعل، مش بنوع الـ GameObject نفسه.

ممكن العنصر يكون باب أو Pickup أو مكان اختباء، وكلهم يقدروا يطبقوا نفس الـ Interface.

- `public`: باقي الـ Scripts تقدر تقرأ العنصر الحالي.
- `get`: يسمح بقراءة القيمة.
- `private set`: يمنع الـ Scripts الخارجية من تغيير العنصر المستهدف مباشرة.

لو مفيش عنصر مستهدف، قيمة `Current` بتكون `null`.

### ثانيًا: CurrentIsAvailable

```csharp
public bool CurrentIsAvailable { get; private set; }
```

بتحدد إذا كان العنصر الحالي متاح للتفاعل ولا لأ.

- `true`: العنصر موجود ويسمح بالتفاعل.
- `false`: مفيش عنصر مناسب أو العنصر مش متاح حاليًا.

الفرق بين `Current` و`CurrentIsAvailable`:

ممكن اللاعب يبص على عنصر موجود فعلًا، لكن العنصر مش متاح للتفاعل في اللحظة دي.

مثلًا باب ممكن يكون موجود قدام اللاعب، لكن التفاعل معاه غير مسموح حاليًا.

---

## 6. Private Fields — المتغيرات الداخلية

```csharp
PlayerController _player;
readonly RaycastHit[] _hits = new RaycastHit[8];
```

### أولًا: _player

```csharp
PlayerController _player;
```

ده Reference للـ `PlayerController` الخاص باللاعب.

هنحتاجه علشان:

- نجيب مكان واتجاه الكاميرا.
- نستخدم بيانات اللاعب أثناء التفاعل.
- نمرر اللاعب للـ `CanInteract()` و`Interact()`.

### ثانيًا: _hits

```csharp
readonly RaycastHit[] _hits = new RaycastHit[8];
```

ده Array بيحتفظ بنتائج الـ Raycast.

حجمه 8، يعني يقدر يحتفظ بحد أقصى 8 نتائج في عملية البحث الواحدة.

خلينا نفهم كل جزء:

- `RaycastHit`: Struct من Unity بيحتفظ بمعلومات عن نقطة اصطدام الـ Raycast، زي الـ Collider والمسافة ونقطة الاصطدام.
- `[]`: معناها إننا بنتعامل مع Array.
- `new RaycastHit[8]`: بننشئ Array فيها 8 أماكن.
- `readonly`: معناها إننا مش هنقدر نعيد إسناد Array جديدة للمتغير بعد تهيئته، لكن محتويات الـ Array نفسها ممكن تتغير.

ليه استخدمنا Array ثابتة؟

علشان نعيد استخدامها في كل Frame بدل ما ننشئ Array جديدة باستمرار، وده بيساعد على تقليل Garbage Collection Allocations.

---

## 7. Awake() — الحصول على PlayerController

```csharp
void Awake() => _player = GetComponent<PlayerController>();
```

الـ `Awake()` من Unity Lifecycle Methods، وUnity بتنفذها تلقائيًا عند تهيئة الـ Component.

هنا استخدمنا Expression-bodied Method بدل كتابة الأقواس بالشكل التقليدي.

الكود ده مكافئ لـ:

```csharp
void Awake()
{
    _player = GetComponent<PlayerController>();
}
```

### GetComponent

```csharp
GetComponent<PlayerController>()
```

بتبحث عن Component من نوع `PlayerController` موجود على نفس الـ GameObject اللي عليه `Interactor`.

وبعد كده بنخزن النتيجة في `_player`.

ليه بنستخدم `GetComponent`؟

علشان `Interactor` محتاج يتعامل مع الـ PlayerController ويستخدم الكاميرا الموجودة فيه.

**معلومة مهمة:** في `PlayerController.Create()` اللي بيبني اللاعب برمجيًا، الـ Interactor بيتضاف على نفس GameObject الخاص باللاعب، وبالتالي `GetComponent<PlayerController>()` يقدر يجيب الـ Component المطلوب.

---

## 8. Update() — تحديث نظام التفاعل كل Frame

```csharp
void Update()
{
    Current = FindTarget();
    CurrentIsAvailable = Current != null && Current.CanInteract(_player);

    if (Current != null && CurrentIsAvailable && PlayerInput.InteractPressed)
    {
        Current.Interact(_player);
    }
}
```

الميثود دي بتتنفذ مرة كل Frame، وهي المسؤولة عن تشغيل نظام التفاعل بالكامل.

### أول سطر

```csharp
Current = FindTarget();
```

بنستدعي `FindTarget()` علشان نحدد العنصر اللي اللاعب بيبص عليه حاليًا.

الميثود بترجع `IInteractable` أو `null` لو مفيش عنصر مناسب.

بعد كده بنخزن النتيجة في `Current`.

### ثاني سطر

```csharp
CurrentIsAvailable = Current != null && Current.CanInteract(_player);
```

هنا بنحدد إذا كان العنصر الحالي متاح للتفاعل.

خلينا نقسم الشرط:

**أول جزء:**

```csharp
Current != null
```

بنتأكد إن فيه عنصر مستهدف فعلًا.

**ثاني جزء:**

```csharp
Current.CanInteract(_player)
```

بنطلب من العنصر نفسه يحدد إذا كان التفاعل مسموح حاليًا ولا لأ.

بنمرر `_player` علشان العنصر يقدر يفحص حالة اللاعب لو محتاج.

استخدمنا `&&` بمعنى AND، يعني الشرطين لازم يكونوا متحققين.

وفي C# فيه حاجة اسمها Short-circuit Evaluation، بمعنى إن لو الشرط الأول طلع `false` مش هيتم تنفيذ الشرط التاني.

وده مهم هنا علشان نتجنب استدعاء `CanInteract()` على قيمة `null`.

### ثالث جزء: تنفيذ التفاعل

```csharp
if (Current != null && CurrentIsAvailable && PlayerInput.InteractPressed)
```

قبل تنفيذ التفاعل، بنتأكد من 3 شروط:

1. فيه عنصر مستهدف.
2. العنصر متاح للتفاعل.
3. اللاعب ضغط زر التفاعل.

### تنفيذ التفاعل

```csharp
Current.Interact(_player);
```

لو الشروط كلها اتحققت، بنستدعي `Interact()` الموجودة في الـ Interface، وبنمرر اللاعب كـ Parameter.

هنا العنصر نفسه هو اللي بينفذ السلوك الخاص بيه.

مثلًا:

- الباب ينفذ منطق فتحه.
- الـ Pickup ينفذ منطق جمعه.
- مكان الاختباء ينفذ منطق دخول اللاعب أو خروجه.

**الفكرة المهمة:** الـ `Interactor` مش محتاج يعرف تفاصيل تنفيذ كل نوع من العناصر؛ هو بس بيحدد العنصر المناسب ويطلب منه تنفيذ التفاعل.

---

## 9. FindTarget() — البحث عن العنصر اللي اللاعب بيبص عليه

```csharp
IInteractable FindTarget()
{
    if (_player == null || _player.Cam == null) return null;

    var ray = new Ray(_player.Cam.transform.position, _player.Cam.transform.forward);

    int count = Physics.RaycastNonAlloc(ray, _hits, range, mask, QueryTriggerInteraction.Collide);
    if (count == 0) return null;

    IInteractable best = null;
    float bestDistance = float.MaxValue;

    for (int i = 0; i < count; i++)
    {
        var candidate = _hits[i].collider.GetComponentInParent<IInteractable>();
        if (candidate == null) continue;
        if (_hits[i].distance >= bestDistance) continue;

        best = candidate;
        bestDistance = _hits[i].distance;
    }

    return best;
}
```

دي أهم Method في الكلاس؛ لأنها مسؤولة عن اكتشاف العناصر الموجودة قدام اللاعب.

هنقسمها خطوة خطوة.

### أولًا: التأكد من وجود اللاعب والكاميرا

```csharp
if (_player == null || _player.Cam == null) return null;
```

بنتأكد من حاجتين:

- `_player != null`: اللاعب موجود.
- `_player.Cam != null`: الكاميرا موجودة.

استخدمنا `||` بمعنى OR، يعني لو أي حاجة منهم مش موجودة، هنرجع `null`.

ليه؟

علشان منعملش عملية Raycast باستخدام كاميرا غير موجودة، ونتجنب Null Reference Errors.

### ثانيًا: إنشاء Ray

```csharp
var ray = new Ray(
    _player.Cam.transform.position,
    _player.Cam.transform.forward
);
```

هنا بننشئ Ray خارج من الكاميرا وفي اتجاه نظر اللاعب.

الـ `Ray` عبارة عن خط افتراضي بيبدأ من نقطة ويمتد في اتجاه معين.

بيستقبل قيمتين:

**Origin:**

```csharp
_player.Cam.transform.position
```

دي نقطة بداية الـ Ray، وهي مكان الكاميرا في العالم.

**Direction:**

```csharp
_player.Cam.transform.forward
```

ده اتجاه الـ Ray، وهو اتجاه الأمام بالنسبة للكاميرا.

يعني لما اللاعب يبص ناحية باب، الـ Ray هيخرج من الكاميرا في نفس اتجاه النظر.

### ثالثًا: تنفيذ RaycastNonAlloc

```csharp
int count = Physics.RaycastNonAlloc(
    ray,
    _hits,
    range,
    mask,
    QueryTriggerInteraction.Collide
);
```

دي العملية الأساسية اللي بتبحث عن الـ Colliders الموجودة على مسار الـ Ray.

خلينا نفهم الـ Parameters:

**1. ray**

الـ Ray اللي أنشأناه من الكاميرا.

**2. _hits**

الـ Array اللي Unity هتحط فيها نتائج الاصطدام.

**3. range**

أقصى مسافة للبحث.

**4. mask**

الـ Layers اللي مسموح للـ Raycast يفحصها.

**5. QueryTriggerInteraction.Collide**

بيحدد طريقة التعامل مع Trigger Colliders.

القيمة `Collide` معناها إن الـ Raycast يسمح باكتشاف الـ Trigger Colliders كمان.

ليه ده مهم؟

لأن بعض العناصر التفاعلية ممكن تستخدم Trigger Colliders، وإحنا عايزين نقدر نكتشفها.

### ليه استخدمنا RaycastNonAlloc بدل Raycast العادي؟

`RaycastNonAlloc` بيستخدم Array موجودة مسبقًا لتخزين النتائج بدل إنشاء Array جديدة مع كل عملية بحث.

ده بيساعد على تقليل الـ Garbage Collection Allocations، خصوصًا إن العملية دي بتتنفذ كل Frame.

كمان الكود بيجمع أكتر من نتيجة، بدل ما يعتمد على أول Collider يصطدم بيه فقط.

**ملحوظة مهمة:** حجم `_hits` هو 8، وبالتالي لو فيه نتائج أكتر من 8، مش كل النتائج هتتخزن. كمان ترتيب النتائج مش مضمون إنه يكون حسب المسافة، وعلشان كده الكود بيعمل مقارنة بنفسه.

### رابعًا: التأكد من وجود نتائج

```csharp
if (count == 0) return null;
```

`count` هو عدد نتائج الاصطدام اللي رجعها RaycastNonAlloc.

لو العدد صفر، يبقى مفيش أي Collider اتكتشف، فبنرجع `null`.

---

## 10. اختيار أقرب عنصر قابل للتفاعل

بعد ما جمعنا نتائج الـ Raycast، لازم نحدد أنهي نتيجة تمثل أقرب عنصر قابل للتفاعل.

```csharp
IInteractable best = null;
float bestDistance = float.MaxValue;
```

### best

ده متغير بيحتفظ بأفضل عنصر لقيناه لحد دلوقتي.

نوعه `IInteractable` لأنه بيحتفظ بمرجع لأي عنصر بيطبق الـ Interface.

بنبدأ بـ `null` لأننا لسه ما لقيناش أي عنصر.

### bestDistance

ده بيحتفظ بأقصر مسافة وصلنا لها.

```csharp
float.MaxValue
```

دي قيمة كبيرة جدًا من نوع `float`.

استخدمناها كبداية علشان أي مسافة حقيقية تقريبًا هتكون أصغر منها.

---

## 11. المرور على نتائج الـ Raycast

```csharp
for (int i = 0; i < count; i++)
{
    var candidate = _hits[i].collider.GetComponentInParent<IInteractable>();

    if (candidate == null) continue;
    if (_hits[i].distance >= bestDistance) continue;

    best = candidate;
    bestDistance = _hits[i].distance;
}
```

### بداية الـ Loop

```csharp
for (int i = 0; i < count; i++)
```

بنمر على كل نتائج الـ Raycast اللي رجعت من العملية السابقة.

- `int i = 0`: بنبدأ من أول نتيجة.
- `i < count`: نستمر لحد آخر نتيجة.
- `i++`: ننتقل للنتيجة اللي بعدها.

### استخراج العنصر القابل للتفاعل

```csharp
var candidate = _hits[i].collider.GetComponentInParent<IInteractable>();
```

هنا بنجيب الـ Collider الموجود في نتيجة الـ Raycast.

بعد كده بنستخدم:

```csharp
GetComponentInParent<IInteractable>()
```

علشان ندور على Component بيطبق `IInteractable`، سواء على نفس الـ GameObject أو على أي Parent فوقه.

ليه استخدمنا `GetComponentInParent`؟

لأن أحيانًا الـ Collider بيكون موجود على Child GameObject، بينما الـ Script المسؤول عن التفاعل موجود على Parent GameObject.

بدل ما نشترط إن الـ Collider والـ Interactable يكونوا على نفس الـ GameObject، بنبحث في الـ Parent Hierarchy كمان.

### استبعاد العناصر غير القابلة للتفاعل

```csharp
if (candidate == null) continue;
```

لو الـ Collider اللي اصطدم بيه الـ Ray مفيهوش أي Component بيطبق `IInteractable` على نفس المستوى أو في الـ Parents، بنتجاهله.

`continue` معناها نسيب النتيجة الحالية وننتقل للنتيجة التالية.

### مقارنة المسافة

```csharp
if (_hits[i].distance >= bestDistance) continue;
```

هنا بنقارن مسافة النتيجة الحالية بأقرب مسافة لقيناها.

لو المسافة الحالية أكبر من أو تساوي `bestDistance`، بنتجاهلها.

ليه؟

لأننا عايزين أقرب عنصر قابل للتفاعل، مش أي عنصر موجود في مدى النظر.

### تحديث أفضل نتيجة

```csharp
best = candidate;
bestDistance = _hits[i].distance;
```

لو لقينا عنصر صالح وأقرب من العنصر السابق:

- بنحفظ العنصر في `best`.
- بنحدث أقصر مسافة في `bestDistance`.

وبعد انتهاء الـ Loop، هيكون عندنا أقرب عنصر قابل للتفاعل من النتائج اللي تم فحصها.

---

## 12. إرجاع العنصر المستهدف

```csharp
return best;
```

بعد ما نخلص المرور على كل النتائج، بنرجع أقرب عنصر قابل للتفاعل.

لو مفيش أي نتيجة مناسبة، `best` هيفضل `null`.

وبالتالي `Update()` هتحدث قيمة `Current` بناءً على النتيجة دي.

---

# 13. مثال عملي لطريقة عمل Interactor

تخيل إن اللاعب واقف قدام باب، وفي نفس الوقت فيه Trigger Collider قريب منه.

1. الكاميرا بتحدد اتجاه نظر اللاعب.
2. `FindTarget()` بتنشيء Ray خارج من الكاميرا.
3. `RaycastNonAlloc()` بتبحث عن الـ Colliders الموجودة على مسار الـ Ray.
4. النتائج بتتحط في `_hits`.
5. الكود بيفحص كل نتيجة.
6. بيحاول يلاقي `IInteractable` على الـ Collider أو أحد الـ Parents.
7. بيختار أقرب عنصر صالح.
8. `Current` بتحتفظ بالعنصر.
9. `CanInteract()` بتحدد إذا كان التفاعل متاح.
10. لو اللاعب ضغط E، بيتم استدعاء `Interact()`.

---

# 14. العلاقة بين Interactor وباقي Scripts

### PlayerController

الـ `Interactor` بيستخدم `PlayerController` علشان يوصل للكاميرا عن طريق:

```csharp
_player.Cam
```

وكمان بيمرر اللاعب نفسه إلى العناصر اللي هيتفاعل معاها.

### PlayerInput

بيستخدم:

```csharp
PlayerInput.InteractPressed
```

علشان يعرف إذا كان اللاعب ضغط زر `E` في الـ Frame الحالي.

### IInteractable

دي أهم علاقة في الكلاس.

`Interactor` بيتعامل مع أي عنصر بيطبق `IInteractable`، من غير ما يحتاج يعرف تفاصيل كل عنصر.

وبيستخدم منها:

```csharp
CanInteract(_player)
Interact(_player)
```

### HUD

الـ HUD يقدر يقرأ:

```csharp
Current
CurrentIsAvailable
```

علشان يعرض Prompt التفاعل المناسب.

وبكده الـ HUD مش محتاج يعمل Raycast أو يبحث بنفسه عن العناصر الموجودة في الـ Scene.

### HidingSpot وPickups وObjectives

دي أمثلة لأنظمة ممكن تطبق `IInteractable`، لكن لازم نراجع كود كل Script علشان نحدد طريقة تنفيذه الفعلية.

---

# 15. Important Technical Notes

### 1. الفرق بين Ray وRaycast

- `Ray`: خط افتراضي له نقطة بداية واتجاه.
- `Raycast`: عملية فحص بتستخدم الـ Ray علشان تعرف إذا كان بيصطدم بعناصر في العالم.

### 2. ليه بنستخدم Raycast من الكاميرا؟

علشان التفاعل يعتمد على اتجاه نظر اللاعب، مش مجرد قربه من العنصر.

### 3. ليه استخدمنا RaycastNonAlloc؟

علشان نعيد استخدام Array موجودة مسبقًا ونقلل عمليات إنشاء Arrays جديدة أثناء اللعب.

### 4. ليه بنفحص أكتر من نتيجة؟

علشان نختار أقرب عنصر قابل للتفاعل، بدل الاعتماد على أول Collider يتم اكتشافه.

### 5. ليه استخدمنا GetComponentInParent؟

لأن الـ Collider ممكن يكون موجود على Child والـ Interactable موجود على Parent.

### 6. هل Current معناها إن العنصر متاح للتفاعل؟

مش بالضرورة.

`Current` معناها إن فيه عنصر مستهدف، لكن `CurrentIsAvailable` هي اللي بتحدد إذا كان مسموح بالتفاعل معاه حاليًا.

### 7. هل الـ HUD بيعمل Raycast؟

حسب تصميم الكلاس والـ XML documentation الموجود في الكود، الـ HUD بيقرأ نتيجة البحث من `Interactor` بدل ما يعمل Scene Queries بنفسه.

### 8. هل الـ Interactor مسؤول عن فتح الأبواب وجمع العناصر؟

لا.

هو مسؤول عن اكتشاف العنصر واستدعاء التفاعل فقط. تنفيذ السلوك نفسه بيكون داخل الكلاس الخاص بالعنصر.

### 9. هل RaycastNonAlloc بيرتب النتائج حسب المسافة؟

لا، ترتيب النتائج مش مضمون. علشان كده الكود بيقارن المسافات يدويًا ويختار الأقرب.

### 10. هل حجم الـ Array ممكن يأثر على النتائج؟

أيوه. حجمها 8، وبالتالي أقصى عدد نتائج ممكن تخزينه في العملية الواحدة هو 8. لو فيه نتائج أكتر، ممكن بعض النتائج متتوفرش للكود.

---

# 16. Viva Questions — أسئلة المناقشة المتوقعة

**Q1: What is the main responsibility of Interactor?**

مسؤول عن اكتشاف العناصر اللي اللاعب بيبص عليها، والتحقق من إمكانية التفاعل، وتنفيذ التفاعل عند الضغط على E.

**Q2: What is Raycasting?**

تقنية بنستخدمها لإرسال Ray من نقطة معينة في اتجاه محدد علشان نكتشف الـ Colliders الموجودة في مساره.

**Q3: Why do we cast the Ray from the camera?**

علشان نخلي التفاعل يعتمد على اتجاه نظر اللاعب.

**Q4: What is the difference between Raycast and RaycastNonAlloc?**

`RaycastNonAlloc` بتسمح بتخزين نتائج الاصطدام في Array موجودة مسبقًا، وده بيساعد على تقليل الـ Garbage Collection Allocations.

**Q5: What is LayerMask?**

طريقة لتحديد الـ Layers اللي عملية الـ Raycast مسموح لها تفحصها.

**Q6: What does QueryTriggerInteraction.Collide mean?**

معناها إن الـ Raycast يسمح باكتشاف Trigger Colliders كمان.

**Q7: Why do we use GetComponentInParent?**

علشان نقدر نوصل للـ Interactable Component حتى لو كان موجود على Parent GameObject بدل الـ GameObject اللي عليه الـ Collider.

**Q8: Why do we compare distances manually?**

علشان نختار أقرب عنصر قابل للتفاعل من بين نتائج الـ Raycast.

**Q9: What is the purpose of IInteractable?**

بتوفر Interface مشتركة للعناصر القابلة للتفاعل، بحيث الـ Interactor يقدر يتعامل مع أنواع مختلفة من العناصر بنفس الطريقة.

**Q10: What is the difference between Current and CurrentIsAvailable?**

`Current` بتحدد العنصر المستهدف، أما `CurrentIsAvailable` فبتحدد إذا كان التفاعل معاه مسموح حاليًا.

**Q11: Why does Interactor pass PlayerController to Interact?**

علشان العنصر يقدر يستقبل بيانات اللاعب ويستخدمها أثناء تنفيذ التفاعل لو محتاج.

**Q12: Does Interactor implement the interaction behavior itself?**

لا، هو بيكتشف العنصر ويستدعي `Interact()`، لكن كل عنصر مسؤول عن تنفيذ السلوك الخاص بيه.

---

# 17. Final Summary

الـ `Interactor` هو حلقة الوصل بين اللاعب والعناصر التفاعلية في Hollowmere.

مسؤول عن:

- إرسال Ray من الكاميرا في اتجاه نظر اللاعب.
- اكتشاف الـ Colliders باستخدام `RaycastNonAlloc`.
- تحديد العناصر اللي بتطبق `IInteractable`.
- اختيار أقرب عنصر قابل للتفاعل.
- التحقق من إمكانية التفاعل عن طريق `CanInteract()`.
- تنفيذ التفاعل عند الضغط على E عن طريق `Interact()`.
- توفير معلومات العنصر المستهدف للـ HUD.

**الفكرة الأساسية:** بدل ما كل عنصر في اللعبة يتعامل بشكل منفصل مع إدخال اللاعب، عندنا Interactor مركزي بيكتشف العناصر ويتعامل معاها من خلال Interface موحدة، وده بيخلي نظام التفاعل منظم وقابل للتوسعة.
