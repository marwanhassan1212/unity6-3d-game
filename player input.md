# PlayerInput.cs — Complete Code Explanation

## 1. Overview — نظرة عامة

ملف `PlayerInput.cs` مسؤول عن قراءة إدخالات اللاعب من لوحة المفاتيح والماوس (Keyboard & Mouse)، وتوفيرها لباقي أنظمة اللعبة بطريقة موحدة.

بدل ما كل Script يقرأ الأزرار بنفسه باستخدام `Input.GetKey` أو `Input.GetAxisRaw`، بنخلي كل عمليات قراءة الإدخال موجودة في مكان واحد.

الأنظمة الأخرى بتطلب البيانات من `PlayerInput` مباشرة.

مثلًا:

```csharp
var input = PlayerInput.Move;
```

أو:

```csharp
if (PlayerInput.SprintHeld)
{
    // Sprint logic
}
```

**أهم أهداف التصميم:**

1. توحيد قراءة الـ Input في مكان واحد.
2. تسهيل تعديل أزرار التحكم مستقبلًا.
3. منع تحكم اللاعب أثناء فتح القوائم.
4. فصل قراءة الإدخال عن منطق حركة اللاعب.
5. تسهيل الانتقال إلى Unity New Input System مستقبلًا عن طريق تعديل هذا الملف بدل تعديل كل Scripts اللعبة.

---

## 2. Using Statement

```csharp
using UnityEngine;
```

بنستدعي مكتبة Unity الأساسية.

بنحتاجها لاستخدام:

- `Vector2`
- `Input`
- `KeyCode`

وغيرها من أنواع ووظائف Unity.

---

## 3. Namespace

```csharp
namespace Hollowmere.Player
{
```

الـ Namespace هو `Hollowmere.Player`.

وده بيحط `PlayerInput` ضمن مجموعة الكلاسات المسؤولة عن اللاعب.

---

## 4. Class Declaration

```csharp
public static class PlayerInput
```

هنا عندنا نقطة مهمة جدًا: الكلاس Static.

### What is a Static Class?

الـ Static Class هو كلاس بنستخدمه مباشرة من غير ما ننشئ منه Object.

يعني مش محتاجين نعمل:

```csharp
PlayerInput playerInput = new PlayerInput();
```

لكن بنستخدمه مباشرة:

```csharp
PlayerInput.Move;
```

### ليه استخدمنا Static Class؟

لأن قراءة الإدخال وظيفة عامة محتاجين نوصل لها من أجزاء مختلفة في اللعبة.

مثلًا:

- `PlayerController` محتاج يقرأ الحركة والنظر.
- `Flashlight` محتاج يعرف هل اللاعب ضغط زر الكشاف.
- `Interactor` محتاج يعرف هل اللاعب ضغط زر التفاعل.
- `PlayerStatus` ممكن يحتاج يعرف هل اللاعب بيحبس نفسه.

بدل ما كل Script يعمل نظام قراءة Input منفصل، بنستخدم مصدر واحد.

**ملحوظة:** الـ Static Class مش Component، وبالتالي مش بنضيفه على GameObject باستخدام `AddComponent`.

---

# 5. Suspended — إيقاف استقبال إدخالات اللعب

```csharp
public static bool Suspended { get; set; }
```

دي Property من النوع Boolean.

يعني قيمتها إما:

- `true`
- `false`

### معنى Suspended

بتحدد هل إدخالات اللعب متوقفة مؤقتًا أم لا.

- `false`: اللاعب يقدر يستخدم أزرار التحكم بشكل طبيعي.
- `true`: معظم إدخالات اللعب بترجع قيم محايدة أو false.

### get

بتسمح بقراءة قيمة الخاصية.

### set

بتسمح بتغيير قيمتها.

مثال:

```csharp
PlayerInput.Suspended = true;
```

ده بيوقف استقبال إدخالات اللعب اللي بتتحقق من Suspended.

ولإعادة التحكم:

```csharp
PlayerInput.Suspended = false;
```

**مثال عملي:**

لما اللاعب يفتح قائمة الإعدادات أو قائمة الإيقاف المؤقت، ممكن النظام يغير Suspended إلى true علشان حركة اللاعب والتفاعل والكشاف مايتأثروش بضغطات اللاعب داخل القائمة.

---

# 6. Move — قراءة حركة اللاعب

```csharp
public static Vector2 Move
{
    get
    {
        if (Suspended) return Vector2.zero;
        return new Vector2(Input.GetAxisRaw("Horizontal"), Input.GetAxisRaw("Vertical"));
    }
}
```

دي Property بترجع Vector2 يمثل اتجاه حركة اللاعب.

## Why Vector2?

لأن الحركة الأرضية في منظور الشخص الأول بتحتاج محورين أساسيين:

- X: يمين وشمال.
- Y: أمام وخلف.

## Step 1 — فحص Suspended

```csharp
if (Suspended) return Vector2.zero;
```

لو الإدخال متوقف، بنرجع Vector2.zero.

`Vector2.zero` معناها:

```csharp
new Vector2(0f, 0f)
```

يعني مفيش حركة في أي اتجاه.

## Step 2 — قراءة Horizontal وVertical

```csharp
return new Vector2(
    Input.GetAxisRaw("Horizontal"),
    Input.GetAxisRaw("Vertical")
);
```

### Input.GetAxisRaw("Horizontal")

بتقرأ الإدخال الأفقي من إعدادات Input Manager القديمة في Unity.

عادةً بيكون مرتبط بـ:

- A للحركة شمال.
- D للحركة يمين.
- Left Arrow.
- Right Arrow.

### Input.GetAxisRaw("Vertical")

بتقرأ الإدخال الرأسي.

عادةً بيكون مرتبط بـ:

- W للحركة للأمام.
- S للحركة للخلف.
- Up Arrow.
- Down Arrow.

### What is GetAxisRaw?

دي Method من نظام Legacy Input Manager.

بترجع قيمة الإدخال الخام من غير التدرج الناعم اللي بيحصل مع `Input.GetAxis`.

غالبًا القيم بتكون:

- -1
- 0
- 1

وده مناسب لنظام حركة عايز يستقبل ضغطات الاتجاهات مباشرة.

### مثال

لو اللاعب ضغط W:

```csharp
Move = new Vector2(0f, 1f);
```

لو ضغط D:

```csharp
Move = new Vector2(1f, 0f);
```

لو ضغط W وD مع بعض:

```csharp
Move = new Vector2(1f, 1f);
```

وبعد كده `PlayerController` بيتعامل مع الحركة وبيعمل Normalize للـ Input لو طوله أكبر من 1، علشان الحركة القطرية ماتكونش أسرع.

---

# 7. Look — قراءة حركة الماوس

```csharp
public static Vector2 Look
{
    get
    {
        if (Suspended) return Vector2.zero;
        return new Vector2(Input.GetAxisRaw("Mouse X"), Input.GetAxisRaw("Mouse Y"));
    }
}
```

الـ Property دي مسؤولة عن قراءة حركة الماوس للتحكم في اتجاه النظر.

### Mouse X

حركة الماوس أفقيًا.

بتستخدم في لف اللاعب يمين وشمال.

### Mouse Y

حركة الماوس رأسيًا.

بتستخدم في النظر لأعلى وأسفل.

### ليه بنرجع Vector2؟

علشان نجمع اتجاهي الحركة في قيمة واحدة:

- X لحركة الماوس الأفقية.
- Y لحركة الماوس الرأسية.

### علاقة Look بـ PlayerController

داخل `PlayerController.HandleLook()` بنستخدم:

```csharp
var look = PlayerInput.Look * GameSettings.Current.mouseSensitivity;
```

يعني:

1. بنقرأ حركة الماوس.
2. بنضربها في Mouse Sensitivity.
3. بنطبق اتجاه النظر على جسم اللاعب والكاميرا.

ولو `Suspended` تساوي true، قيمة Look هتكون Vector2.zero، وبالتالي مش هيتم استقبال حركة النظر من الماوس.

---

# 8. SprintHeld — زر الجري

```csharp
public static bool SprintHeld =>
    !Suspended && (
        Input.GetKey(KeyCode.LeftShift) ||
        Input.GetKey(KeyCode.RightShift)
    );
```

دي Property مختصرة باستخدام Expression-Bodied Property.

### Input.GetKey

بتتحقق هل الزر مضغوط حاليًا أم لا.

على عكس `GetKeyDown` اللي بتكون true عند لحظة الضغط فقط، `GetKey` بتفضل true طول ما اللاعب مستمر في الضغط على الزر.

### LeftShift

زر Shift الشمال.

### RightShift

زر Shift اليمين.

### OR Operator

```csharp
||
```

معناه إن واحد من الشرطين يكفي.

يعني اللاعب يقدر يجري باستخدام Shift الشمال أو اليمين.

### !Suspended

معناها إن الجري مش متاح أثناء إيقاف الإدخال.

### علاقة SprintHeld بـ PlayerController

داخل `HandleMovement()`:

```csharp
bool wantsSprint =
    PlayerInput.SprintHeld &&
    !IsCrouching &&
    input.y > 0.1f;
```

يعني ضغط Shift وحده مش كفاية.

لازم اللاعب يكون:

- ضاغط Shift.
- مش منحني.
- بيتحرك للأمام.

وبعد كده PlayerController بيطلب من PlayerStatus خصم Stamina.

---

# 9. CrouchHeld — زر الانحناء

```csharp
public static bool CrouchHeld =>
    !Suspended &&
    (
        Input.GetKey(KeyCode.LeftControl) ||
        Input.GetKey(KeyCode.C)
    );
```

دي Property بتحدد هل اللاعب ضاغط زر الانحناء.

الأزرار المتاحة:

- Left Control.
- C.

استخدمنا `GetKey`، وده معناه إن الانحناء بيستمر طول فترة الضغط على الزر.

### علاقتها بـ PlayerController

داخل:

```csharp
bool wantsCrouch = PlayerInput.CrouchHeld;
```

بيقرأ PlayerController حالة الزر، وبعدها بيغير ارتفاع جسم اللاعب والكاميرا.

---

# 10. InteractPressed — زر التفاعل

```csharp
public static bool InteractPressed =>
    !Suspended && Input.GetKeyDown(KeyCode.E);
```

دي Property مسؤولة عن قراءة زر التفاعل E.

### Input.GetKeyDown

بتكون true في الـ Frame اللي اللاعب ضغط فيه الزر لأول مرة.

يعني مش بتفضل true طول ما اللاعب ضاغط عليه.

### ليه GetKeyDown بدل GetKey؟

لأن التفاعل غالبًا محتاج يتنفذ مرة واحدة عند الضغط، مش كل Frame طول فترة الضغط.

### علاقة InteractPressed بـ Interactor

الـ Interactor يقدر يستخدم:

```csharp
if (PlayerInput.InteractPressed)
{
    // Perform interaction
}
```

وبكده يقدر يعرف إن اللاعب طلب التفاعل.

التفاصيل الفعلية لطريقة استخدام الخاصية لازم نراجعها داخل `Interactor.cs`.

---

# 11. FlashlightPressed — زر الكشاف

```csharp
public static bool FlashlightPressed =>
    !Suspended && Input.GetKeyDown(KeyCode.F);
```

دي Property مسؤولة عن قراءة زر F.

عند الضغط عليه، بترجع true في Frame الضغط فقط.

### علاقتها بـ Flashlight

داخل Flashlight.Update():

```csharp
if (PlayerInput.FlashlightPressed)
    Toggle();
```

يعني:

1. Flashlight بيقرأ هل اللاعب ضغط F.
2. لو ضغطه، بيستدعي Toggle().
3. Toggle بتغير حالة الكشاف بين التشغيل والإيقاف، بشرط وجود بطارية.

---

# 12. HoldBreathHeld — حبس النفس

```csharp
public static bool HoldBreathHeld =>
    !Suspended && Input.GetMouseButton(1);
```

دي Property بتحدد هل اللاعب ضاغط زر الماوس الأيمن.

### Input.GetMouseButton(1)

بتقرأ حالة زر الماوس الأيمن.

في Unity:

- 0 = Left Mouse Button.
- 1 = Right Mouse Button.
- 2 = Middle Mouse Button.

استخدمنا `GetMouseButton` علشان تفضل true طول فترة الضغط.

### علاقتها بـ PlayerStatus

PlayerStatus يقدر يستخدم القيمة دي علشان يحدد هل اللاعب بيحبس نفسه.

وده مرتبط بنظام التنفس والـ Breath Meter.

**مهم:** الكود ده بيقرأ الإدخال فقط؛ استهلاك Breath Meter وتحديد مدة حبس النفس مش مسؤولية PlayerInput، ودي تفاصيل لازم نراجعها في PlayerStatus.cs.

---

# 13. PausePressed — زر الإيقاف المؤقت

```csharp
public static bool PausePressed =>
    Input.GetKeyDown(KeyCode.Escape);
```

دي Property بتقرأ زر Escape.

### ليه مختلفة عن باقي Properties؟

لاحظ إنها مش بتحتوي على:

```csharp
!Suspended
```

يعني حتى لو:

```csharp
PlayerInput.Suspended = true;
```

لسه ممكن نقرأ ضغط Escape.

وده مقصود علشان نقدر نستخدم Escape لإغلاق القائمة وإعادة الإدخال.

### مثال

لو القائمة مفتوحة والإدخال متوقف:

- الضغط على W مش هيحرك اللاعب.
- الضغط على F مش هيشغل الكشاف.
- الضغط على E مش هيعمل تفاعل.
- الضغط على Escape يفضل متاح علشان نقدر نتعامل مع القائمة.

وده سبب التعليق الموجود فوق الخاصية.

---

# 14. Difference Between GetKey, GetKeyDown and GetMouseButton

من أهم الحاجات اللي لازم تكون فاهمها في المناقشة:

| Method | Behavior | Example |
|---|---|---|
| GetKey | true طول ما الزر مضغوط | Sprint |
| GetKeyDown | true في لحظة الضغط الأولى | Interact |
| GetMouseButton | true طول ما زر الماوس مضغوط | Hold Breath |
| GetAxisRaw | يقرأ قيمة محور الإدخال | Movement & Look |

### مثال عملي

لو اللاعب ضغط زر F واستمر ضاغط عليه:

- `GetKeyDown` هترجع true في Frame الضغط الأول فقط.
- `GetKey` هتفضل true طول فترة الضغط.

وده بيفرق جدًا في تصميم أنظمة التحكم.

---

# 15. Why Use Legacy Input Manager?

التعليق الموجود أعلى الكلاس بيشرح قرار التصميم:

```csharp
/// Single choke point for input. Uses the legacy Input manager so the project works
/// on a fresh Unity install with no package or Active Input Handling changes; swapping
/// to the new Input System later means rewriting only this file.
```

المشروع بيستخدم **Legacy Input Manager** بدل Unity New Input System.

### ليه؟

الهدف إن المشروع يشتغل على تثبيت Unity عادي من غير الحاجة لتثبيت Package إضافية أو تغيير إعداد Active Input Handling.

### إيه ميزة Single Choke Point؟

كل عمليات قراءة الإدخال متجمعة في ملف واحد.

لو قررنا مستقبلًا نستخدم New Input System، نقدر نعدل طريقة قراءة الإدخال داخل `PlayerInput` ونحافظ على أسماء الـ Properties قدر الإمكان.

مثلًا يفضل باقي الكود يستخدم:

```csharp
PlayerInput.Move
PlayerInput.Look
PlayerInput.SprintHeld
```

بدل ما نعدل كل Script بيقرأ Input.

**ملحوظة:** الانتقال للنظام الجديد مش بالضرورة هيكون مجرد تغيير سطر أو سطرين؛ لكن عزل الإدخال في ملف واحد بيقلل حجم التعديلات المطلوبة جدًا.

---

# 16. Complete Input Flow — تسلسل عمل نظام الإدخال

لما اللاعب يضغط أي زر:

1. `PlayerInput` بيقرأ حالة الزر من Unity Input Manager.
2. بيتأكد إن الإدخال مش Suspended، باستثناء PausePressed.
3. بيرجع القيمة المناسبة لباقي الأنظمة.
4. الـ Script المسؤول بيستخدم القيمة وينفذ السلوك المطلوب.

### أمثلة

| Input | Consumer | Result |
|---|---|---|
| Move | PlayerController | حركة اللاعب |
| Look | PlayerController | دوران اللاعب والكاميرا |
| SprintHeld | PlayerController | طلب الجري |
| CrouchHeld | PlayerController | الانحناء |
| InteractPressed | Interactor | طلب التفاعل |
| FlashlightPressed | Flashlight | تشغيل أو إطفاء الكشاف |
| HoldBreathHeld | PlayerStatus | طلب حبس النفس |
| PausePressed | Menu / Game Management | التعامل مع Pause |

الـ Consumers الموضحين هم الأنظمة المرتبطة بهذه المدخلات حسب تصميم الكود؛ التأكد من الاستدعاءات الفعلية يتم بمراجعة كل Script مرتبط.

---

# 17. Important Technical Notes — ملاحظات مهمة

1. `PlayerInput` Static Class، وبالتالي مش محتاجين نضيفه على Player GameObject.

2. كل الـ Properties هنا بتقرأ الإدخال وقت الوصول إليها، مش بتخزن Snapshot ثابت لحالة الأزرار.

3. `Suspended` بيمنع معظم إدخالات اللعب، لكن PausePressed متاح حتى أثناء Suspension.

4. `GetKeyDown` مناسب للأحداث اللي محتاجة تتنفذ مرة واحدة عند الضغط.

5. `GetKey` و`GetMouseButton` مناسبين للأفعال اللي تستمر طول الضغط.

6. `GetAxisRaw` بيقرأ المحاور من Legacy Input Manager، وبالتالي أسماء Horizontal وVertical وMouse X وMouse Y لازم تكون متاحة في إعدادات المشروع.

7. استخدام Legacy Input Manager يعني إن المشروع بيعتمد على إعداد Active Input Handling المتوافق مع النظام القديم أو Both.

8. `PlayerInput` مش مسؤول عن تنفيذ الحركة أو التفاعل أو تشغيل الكشاف؛ هو مسؤول عن قراءة الإدخال وتوفير قيمته فقط.

9. لو `Suspended` اتغيرت إلى true، ده مش معناه إن كل الأنظمة في اللعبة اتوقفت؛ ده بيأثر فقط على الإدخالات اللي بتتحقق من الخاصية دي.

10. PausePressed متاح دائمًا حسب الكود الحالي، فلازم نظام القوائم يتعامل مع الضغط عليه بطريقة تمنع فتح وإغلاق القوائم بشكل غير مقصود.

---

# 18. Viva Questions — أسئلة متوقعة في المناقشة

### Q1: What is the main responsibility of PlayerInput?

**Answer:**

It centralizes keyboard and mouse input handling and provides input values to the other gameplay systems.

### Q2: Why did you make PlayerInput a static class?

**Answer:**

Because input handling is a shared service that multiple gameplay scripts need to access without creating separate instances.

### Q3: What is the purpose of Suspended?

**Answer:**

It prevents gameplay input from being processed while a menu or another interface owns the input.

### Q4: Why does PausePressed ignore Suspended?

**Answer:**

Because Escape must remain available to interact with the pause menu and restore gameplay input.

### Q5: What is the difference between GetKey and GetKeyDown?

**Answer:**

GetKey stays true while the key is held, while GetKeyDown is true only during the frame in which the key is initially pressed.

### Q6: Why do you use GetAxisRaw?

**Answer:**

It reads raw axis input without the smoothing behavior of GetAxis, providing direct movement and mouse input values.

### Q7: Why does Move return Vector2?

**Answer:**

Because horizontal movement is represented using two axes: X for left and right, and Y for forward and backward.

### Q8: How does PlayerInput communicate with PlayerController?

**Answer:**

PlayerController reads the public static properties, such as Move, Look, SprintHeld, and CrouchHeld.

### Q9: Why did you centralize input handling in one file?

**Answer:**

To avoid duplicated input-reading logic and make it easier to change the input backend in the future.

### Q10: Which input system does the project use?

**Answer:**

It currently uses Unity's Legacy Input Manager.

### Q11: Does PlayerInput perform the actual gameplay actions?

**Answer:**

No. It only reads and exposes input states. Other components execute the corresponding gameplay logic.

### Q12: Why is HoldBreathHeld different from InteractPressed?

**Answer:**

Holding breath is a continuous action, so it uses GetMouseButton. Interaction is a one-time action, so it uses GetKeyDown.

---

# 19. Final Summary

`PlayerInput.cs` هو نقطة الاتصال الموحدة بين اللاعب وأجهزة الإدخال.

الكلاس بيقرأ أزرار لوحة المفاتيح وحركة الماوس، وبعد كده بيوفر القيم لباقي أنظمة اللعبة.

أهم مميزاته:

- Centralized Input Handling.
- Static Access.
- Input Suspension.
- Separate Continuous and One-Time Inputs.
- Easy Future Input System Migration.

**الفكرة الأساسية:**

PlayerInput مسؤول عن معرفة اللاعب ضغط إيه، أما PlayerController وFlashlight وInteractor وPlayerStatus فهم المسؤولين عن تنفيذ السلوك الناتج عن الضغط.
