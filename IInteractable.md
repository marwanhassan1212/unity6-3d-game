# IInteractable.cs — Interaction Interface

## 1. وظيفة الملف

الملف بيحدد القواعد الأساسية لأي Object اللاعب يقدر يبص عليه ويتفاعل معاه باستخدام زر `E`.

بدل ما نكتب نظام تفاعل مختلف لكل عنصر في اللعبة، بنستخدم Interface موحد يخلي كل العناصر تتعامل بنفس الطريقة.

أي Class بيطبق `IInteractable` لازم يوفر:

1. `Prompt`: النص اللي يظهر للاعب.
2. `CanInteract()`: هل التفاعل مسموح حاليًا؟
3. `Interact()`: تنفيذ عملية التفاعل.

## 2. المكتبات المستخدمة

```csharp
using Hollowmere.Player;
```

بنستخدم الـ Namespace ده عشان نقدر نحدد `PlayerController` كـ Parameter في الدوال الموجودة داخل الـ Interface.

## 3. Namespace

```csharp
namespace Hollowmere.Interact
```

بيجمع الملفات المتعلقة بنظام التفاعل داخل اللعبة.

## 4. تعريف Interface

```csharp
public interface IInteractable
```

كلمة `interface` معناها إننا بنحدد مجموعة من الخصائص والدوال اللي أي Class يطبق الـ Interface ده لازم يوفر تنفيذها.

**الفرق بين Class و Interface:**

- `Class`: بيقدر يحتوي على بيانات وتنفيذ فعلي للدوال.
- `Interface`: بيحدد العقد أو القواعد اللي الكلاسات لازم تلتزم بيها.

مثال:

```csharp
public class HidingSpot : MonoBehaviour, IInteractable
```

هنا `HidingSpot` بيطبق الـ Interface، وبالتالي لازم يوفر الأعضاء المطلوبة منه.

---

## 5. Prompt — نص التفاعل

```csharp
string Prompt { get; }
```

دي Property بترجع النص اللي يظهر للاعب في الـ Reticle Prompt.

أمثلة:
- `Take battery`
- `Open door`
- `Hide`
- `Get out`

**get فقط** معناها إن نظام التفاعل يقدر يقرأ النص، لكن مش يغيره من خلال الـ Interface.

كل Class بيحدد النص المناسب حسب وظيفته وحالته.

مثلاً في `HidingSpot`:

```csharp
public string Prompt => Occupied == this ? "Get out" : "Hide";
```

يعني النص بيتغير حسب إذا كان اللاعب مستخبي بالفعل ولا لأ.

## 6. CanInteract — التحقق من إمكانية التفاعل

```csharp
bool CanInteract(PlayerController player);
```

دي Function بترجع قيمة من نوع `bool`:

- `true`: التفاعل مسموح.
- `false`: التفاعل غير مسموح.

بتستقبل `PlayerController` عشان العنصر يقدر يحدد إمكانية التفاعل بناءً على حالة اللاعب.

مثلاً:
- باب مقفول: ممكن يرجع `false`.
- بطارية كاملة بالفعل: ممكن يرجع `false`.
- مكان اختباء مشغول بلاعب آخر: ممكن يرجع `false`.

التعليق في الكود بيوضح إن القيمة `false` بتخلي الـ Prompt يظهر بلون رمادي بدل ما يظهر كأنه قابل للتفاعل.

**مهم:** الـ Interface نفسه مش بينفذ التحقق؛ هو بس بيفرض وجود الدالة. كل Class بيكتب شروطه بنفسه.

## 7. Interact — تنفيذ التفاعل

```csharp
void Interact(PlayerController player);
```

دي الدالة المسؤولة عن تنفيذ التفاعل الفعلي.

بتستقبل `PlayerController` عشان العنصر يقدر يتعامل مع اللاعب أثناء تنفيذ العملية.

أمثلة:
- الباب ينفتح.
- اللاعب ياخد البطارية.
- اللاعب يدخل الـ Locker.
- اللاعب يركب Fuse.

على عكس `CanInteract()`، الدالة دي مش بترجع قيمة؛ هي بتنّفذ العملية نفسها.

---

## 8. إزاي العناصر المختلفة بتستخدم نفس الـ Interface؟

تخيل إن عندنا ثلاثة Objects:

| العنصر | Prompt | CanInteract | Interact |
|---|---|---|---|
| Battery | Take battery | هل اللاعب يقدر ياخدها؟ | إضافة البطارية للاعب |
| Door | Open door | هل الباب مسموح بفتحه؟ | فتح الباب |
| Locker | Hide / Get out | هل مكان الاختباء متاح؟ | إدخال اللاعب أو إخراجه |

رغم إن كل عنصر بيعمل وظيفة مختلفة، نظام التفاعل يقدر يتعامل معاهم بنفس الطريقة لأنهم جميعًا بيطبقوا `IInteractable`.

## 9. ليه استخدمنا Interface؟

أهم فائدة هي **Abstraction و Polymorphism**.

بدل ما نظام التفاعل يحتاج يعرف كل نوع Object بالتفصيل، يقدر يتعامل مع أي عنصر من خلال `IInteractable`.

مثال توضيحي:

```csharp
IInteractable interactable = hit.collider.GetComponent<IInteractable>();

if (interactable != null && interactable.CanInteract(player))
{
    interactable.Interact(player);
}
```

الفكرة هنا إننا بنبحث عن أي Component بيطبق `IInteractable`.

لو لقيناه:
1. بنتحقق هل التفاعل مسموح.
2. لو مسموح، بننفذ التفاعل.

وبكده مش محتاجين نكتب شرط منفصل لكل نوع من العناصر.

**ملحوظة:** المثال لتوضيح طريقة استخدام الـ Interface، مش تأكيد إن نظام التفاعل في المشروع مكتوب بنفس الأسطر دي حرفيًا.

---

## الخلاصة

`IInteractable.cs` هو العقد الأساسي لنظام التفاعل في Hollowmere.

بيحدد ثلاث حاجات لازم كل عنصر قابل للتفاعل يوفرها:

- `Prompt`: يعرض للاعب هيعمل إيه.
- `CanInteract()`: يحدد هل العملية مسموحة.
- `Interact()`: ينفذ العملية.

**أهم نقطة للمناقشة:** استخدام Interface موحد بيسمح لنظام التفاعل بالتعامل مع أنواع مختلفة من العناصر دون الحاجة لمعرفة تفاصيل تنفيذ كل عنصر، وده بيخلي الكود أكثر تنظيمًا وقابلية للتوسع.
