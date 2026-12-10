# HUD.cs — شرح الكود بالكامل

## 1. فكرة الـ Script (Script Overview)

الـ `HUD` اختصار لـ Heads-Up Display، وده الجزء المسؤول عن عرض معلومات اللعبة على الشاشة أثناء اللعب.

في مشروع Hollowmere، الـ HUD مصمم بشكل بسيط يناسب أجواء الرعب، ومش بيعرض كل المعلومات طول الوقت؛ لأن إظهار كل حاجة على الشاشة ممكن يقلل إحساس اللاعب بالخوف والاستكشاف.

الـ HUD مسؤول عن عرض:

1. **Reticle:** علامة صغيرة في منتصف الشاشة.
2. **Interaction Prompt:** رسالة التفاعل، زي `[E] Open Door`.
3. **Objective:** الهدف الحالي للاعب.
4. **Notification:** الإشعارات المؤقتة.
5. **Battery Bar:** مستوى بطارية الكشاف.
6. **Stamina Bar:** مستوى الطاقة.
7. **Breath Bar:** مستوى التنفس.
8. **Vignette:** تأثير تعتيم أطراف الشاشة مع زيادة الخوف.
9. **Damage Flash:** تأثير أحمر مؤقت عند تلقي الضرر.

الـ HUD هنا بيتبني بالكامل عن طريق C# Code بدل ما نعتمد على تصميم واجهة المستخدم يدويًا داخل Unity Editor.

---

## 2. المكتبات والـ Namespace

```csharp
using Hollowmere.Core;
using Hollowmere.Player;
using UnityEngine;
using UnityEngine.UI;
```

### Hollowmere.Core

علشان نقدر نتعامل مع أنظمة اللعبة الأساسية، وخصوصًا:

```csharp
GameManager.Instance
```

اللي بنستخدمه لمعرفة حالة اللعبة والهدف الحالي.

### Hollowmere.Player

علشان نقدر نستخدم Classes الخاصة باللاعب، زي:

- `PlayerController`
- `PlayerStatus`
- `Flashlight`
- `Interactor`

### UnityEngine

المكتبة الأساسية في Unity، ومنها بنستخدم:

- `MonoBehaviour`
- `GameObject`
- `Transform`
- `Vector2`
- `Vector3`
- `Color`
- `Mathf`
- `Time`
- `Texture2D`
- `Sprite`

### UnityEngine.UI

دي مكتبة الـ Unity UI التقليدية، ومنها بنستخدم:

- `Text`: لعرض النصوص.
- `Image`: لعرض الصور والأشكال والأشرطة.

---

## 3. تعريف الكلاس

```csharp
public class HUD : MonoBehaviour
```

- `public`: يسمح لباقي الـ Scripts بالتعامل مع الكلاس.
- `class`: تعريف Class.
- `HUD`: اسم الكلاس.
- `MonoBehaviour`: بيخلي الكلاس Unity Component، وبالتالي يقدر يستخدم Lifecycle Methods زي `Awake`, `Update`, و`LateUpdate`.

---

## 4. UI References — مراجع عناصر الواجهة

```csharp
Text _prompt;
Text _objective;
Text _notification;

Image _reticle;
Image _batteryFill;
Image _staminaFill;
Image _breathFill;
Image _vignette;
Image _damageFlash;
```

المتغيرات دي بتحتفظ بمراجع لعناصر الـ UI اللي هننشئها ونستخدمها أثناء تشغيل اللعبة.

### أولًا: Text Variables

النوع `Text` مسؤول عن عرض النصوص على الشاشة.

**1. _prompt**

```csharp
Text _prompt;
```

بيحتفظ بمرجع النص اللي بيظهر للاعب لما يبص على عنصر قابل للتفاعل.

مثال:

`[E] Open Door`

**2. _objective**

```csharp
Text _objective;
```

بيحتفظ بمرجع النص اللي بيعرض الهدف الحالي للاعب.

مثال:

`Find a way out of the building.`

**3. _notification**

```csharp
Text _notification;
```

بيحتفظ بمرجع النص الخاص بالإشعارات المؤقتة.

مثال:

`Battery collected`

### ثانيًا: Image Variables

النوع `Image` مسؤول عن عرض الصور والأشكال داخل الـ UI.

**1. _reticle**

علامة التصويب الصغيرة اللي بتظهر في منتصف الشاشة.

**2. _batteryFill**

الجزء المتحرك من شريط البطارية، وبيمثل نسبة الشحن المتبقية.

**3. _staminaFill**

الجزء المتحرك من شريط الـ Stamina.

**4. _breathFill**

الجزء المتحرك من شريط التنفس.

**5. _vignette**

صورة بتغطي الشاشة وتستخدم لإضافة تأثير التعتيم عند ارتفاع مستوى الخوف.

**6. _damageFlash**

صورة بتظهر بلون أحمر شفاف عند تلقي الضرر.

### ليه المتغيرات دي مش Public؟

لأنها تفاصيل داخلية خاصة ببناء وإدارة الـ HUD.

إحنا مش محتاجين نخلي أي Script خارجي يغير المراجع دي مباشرة.

---

## 5. Notification Timer

```csharp
float _notificationTimer;
```

ده متغير بيحتفظ بالوقت المتبقي لعرض الإشعار.

مثلًا لو الإشعار مدته 2.5 ثانية، المتغير بيبدأ بالقيمة دي، وبعد كده بيقل تدريجيًا لحد ما يوصل للصفر.

لما يوصل للصفر، النص بيتم مسحه.

---

# 6. Create() — إنشاء الـ HUD

```csharp
public static HUD Create(Transform parent)
{
    var go = new GameObject("HUD");
    go.transform.SetParent(parent, false);
    UIBuilder.Stretch(go);

    var hud = go.AddComponent<HUD>();
    hud.Build(go.transform);
    return hud;
}
```

الميثود دي مسؤولة عن إنشاء الـ HUD بالكامل برمجيًا.

### أولًا: تعريف الميثود

```csharp
public static HUD Create(Transform parent)
```

- `public`: باقي الـ Scripts تقدر تستدعيها.
- `static`: نقدر نستدعيها من اسم الكلاس مباشرة من غير ما نحتاج Object موجود مسبقًا.
- `HUD`: نوع القيمة اللي الميثود هترجعها.
- `Create`: اسم الميثود.
- `Transform parent`: الـ Parent اللي هيتحط تحته الـ HUD.

### ثانيًا: إنشاء GameObject

```csharp
var go = new GameObject("HUD");
```

بننشئ GameObject جديد اسمه `HUD`.

المتغير `go` بيحتفظ بمرجع الـ GameObject اللي اتعمل.

### ثالثًا: تحديد الـ Parent

```csharp
go.transform.SetParent(parent, false);
```

بنخلي الـ HUD Child للـ Transform اللي اتبعت للميثود.

`SetParent()` بتحدد الـ Parent الخاص بالـ Transform.

الـ Parameter الثاني:

```csharp
false
```

معناه إننا مش عايزين نحافظ على الـ World Position عند تغيير الـ Parent، لكن نستخدم الـ Local Transform بالنسبة للـ Parent الجديد.

وده مناسب لأن الـ UI هيتبني داخل الـ UI Hierarchy.

### رابعًا: تمديد الـ HUD

```csharp
UIBuilder.Stretch(go);
```

بنستخدم Method من `UIBuilder` علشان نخلي الـ HUD يتمدد ويغطي المساحة المتاحة للـ Parent.

بدل ما نكرر كود إعداد الـ RectTransform هنا، بنستخدم Method جاهزة.

تفاصيل تنفيذ `Stretch()` نفسها موجودة في ملف `UIBuilder.cs`.

### خامسًا: إضافة HUD Component

```csharp
var hud = go.AddComponent<HUD>();
```

بنضيف Component من نوع `HUD` إلى الـ GameObject اللي أنشأناه.

`AddComponent<T>()` بتضيف Component من النوع المحدد إلى GameObject.

### سادسًا: بناء عناصر الواجهة

```csharp
hud.Build(go.transform);
```

بنستدعي `Build()` علشان ننشئ كل عناصر الـ HUD ونحدد أماكنها وألوانها.

### سابعًا: إرجاع HUD

```csharp
return hud;
```

بنرجع الـ HUD بعد ما خلصنا إنشاءه وتجهيزه.

وده يسمح للـ Script اللي استدعى `Create()` إنه يحتفظ بمرجع للـ HUD ويستخدمه بعد كده.

---

# 7. Build() — بناء عناصر واجهة المستخدم

```csharp
void Build(Transform root)
```

الميثود دي مسؤولة عن إنشاء كل عناصر الـ HUD.

الـ Parameter:

`root`

هو الـ Transform اللي هنضيف تحته عناصر الواجهة.

هنشرح كل عنصر بالترتيب.

## 7.1 Vignette

```csharp
_vignette = UIBuilder.MakePanel(root, "Vignette", new Color(0f, 0f, 0f, 0f));
```

بننشئ Panel اسمه `Vignette` باستخدام Method من `UIBuilder`.

الـ Parameters:

- `root`: الـ Parent.
- `"Vignette"`: اسم الـ GameObject.
- `new Color(0f, 0f, 0f, 0f)`: اللون الابتدائي.

الـ Color هنا بيتكون من أربع قيم:

`R, G, B, A`

- `R`: Red.
- `G`: Green.
- `B`: Blue.
- `A`: Alpha، وهي درجة الشفافية.

القيمة صفر في الأربع خانات معناها لون أسود بشفافية كاملة، وبالتالي العنصر غير ظاهر في البداية.

### تمديد العنصر

```csharp
UIBuilder.Stretch(_vignette.gameObject);
```

بنخلي الـ Vignette يغطي مساحة الشاشة.

### إنشاء الصورة الشعاعية

```csharp
_vignette.sprite = RadialSprite();
```

بننشئ Sprite باستخدام `RadialSprite()` ونحطه داخل الـ Image.

الصورة دي عبارة عن تدرج دائري أسود شفاف، بحيث الأطراف تكون أغمق والمنتصف أكثر شفافية.

### تحديد نوع عرض الصورة

```csharp
_vignette.type = Image.Type.Simple;
```

بنحدد إن الـ Image تعرض الصورة بشكل عادي من غير Slicing أو Tiling.

### تعطيل Raycast Target

```csharp
_vignette.raycastTarget = false;
```

ده معناه إن الـ Image مش هتستقبل UI Raycasts.

بالتالي مش هتعطل التفاعل مع عناصر UI الموجودة تحتها.

---

## 7.2 Damage Flash

```csharp
_damageFlash = UIBuilder.MakePanel(root, "DamageFlash", new Color(0.5f, 0f, 0f, 0f));
```

بننشئ Panel جديد اسمه `DamageFlash`.

اللون الابتدائي أحمر غامق بدرجة شفافية صفر.

يعني مش هيظهر في البداية.

```csharp
UIBuilder.Stretch(_damageFlash.gameObject);
```

بنخليه يغطي الشاشة بالكامل.

```csharp
_damageFlash.raycastTarget = false;
```

بنمنع الـ Panel من اعتراض UI Raycasts.

الهدف منه إنه يعرض تأثير أحمر مؤقت لما اللاعب يتلقى ضرر.

---

## 7.3 Reticle

```csharp
_reticle = UIBuilder.MakePanel(root, "Reticle", new Color(1f, 1f, 1f, 0.45f));
```

بننشئ عنصر اسمه `Reticle`.

لونه أبيض، ودرجة الشفافية `0.45`.

### تحديد مكانه وحجمه

```csharp
UIBuilder.Place(
    _reticle.gameObject,
    new Vector2(0.5f, 0.5f),
    new Vector2(0.5f, 0.5f),
    Vector2.zero,
    new Vector2(5f, 5f)
);
```

بنستخدم `Place()` لتحديد مكان وحجم العنصر.

الـ Parameters:

1. الـ GameObject اللي هنحدد مكانه.
2. Anchor Min.
3. Anchor Max.
4. Position Offset.
5. Size Delta.

### Anchor Min وAnchor Max

```csharp
new Vector2(0.5f, 0.5f)
```

القيمة دي معناها إن الـ Anchor موجود في منتصف الـ Parent.

استخدام نفس القيمة في Min وMax بيخلي نقطة التثبيت في المنتصف.

### Position Offset

```csharp
Vector2.zero
```

معناها إننا مش هنضيف أي إزاحة عن نقطة التثبيت.

### Size Delta

```csharp
new Vector2(5f, 5f)
```

العرض 5 والارتفاع 5.

يعني الـ Reticle عبارة عن مربع صغير في منتصف الشاشة.

```csharp
_reticle.raycastTarget = false;
```

منع استقبال UI Raycasts.

---

## 7.4 Interaction Prompt

```csharp
_prompt = UIBuilder.MakeLabel(root, "Prompt", "", 26, TextAnchor.MiddleCenter);
```

بننشئ Text اسمه `Prompt`.

الـ Parameters:

- `root`: الـ Parent.
- `"Prompt"`: اسم العنصر.
- `""`: النص الابتدائي الفارغ.
- `26`: حجم الخط.
- `TextAnchor.MiddleCenter`: محاذاة النص في المنتصف أفقيًا ورأسيًا.

### تحديد مكان وحجم النص

```csharp
UIBuilder.Place(
    _prompt.gameObject,
    new Vector2(0.5f, 0.5f),
    new Vector2(0.5f, 0.5f),
    new Vector2(0f, -70f),
    new Vector2(900f, 40f)
);
```

- الـ Anchor في منتصف الشاشة.
- الـ Position Offset هو `(0, -70)`، يعني أسفل منتصف الشاشة بمقدار 70 وحدة.
- الحجم 900 عرض و40 ارتفاع.

ليه حطيناه أسفل المنتصف؟

علشان رسالة التفاعل تظهر قريبة من نقطة التصويب، لكن من غير ما تغطي الـ Reticle نفسه.

---

## 7.5 Objective

```csharp
_objective = UIBuilder.MakeLabel(root, "Objective", "", 24, TextAnchor.UpperLeft, UIBuilder.Dim);
```

بننشئ Text لعرض الهدف الحالي.

الـ Parameters:

- اسم العنصر `Objective`.
- النص الابتدائي فارغ.
- حجم الخط 24.
- المحاذاة `UpperLeft`.
- اللون `UIBuilder.Dim`.

`UIBuilder.Dim` لون معرف داخل UIBuilder، وغالبًا بيستخدم للنصوص الثانوية الأقل بروزًا.

### تحديد مكانه

```csharp
UIBuilder.Place(
    _objective.gameObject,
    new Vector2(0f, 1f),
    new Vector2(0f, 1f),
    new Vector2(40f, -40f),
    new Vector2(700f, 90f)
);
```

- الـ Anchor عند أعلى يسار الشاشة.
- الإزاحة `(40, -40)` علشان نبعد النص عن حواف الشاشة.
- العرض 700.
- الارتفاع 90.

---

## 7.6 Notification

```csharp
_notification = UIBuilder.MakeLabel(root, "Notification", "", 26, TextAnchor.UpperCenter, UIBuilder.Accent);
```

بننشئ Text مخصص للإشعارات.

- النص الابتدائي فارغ.
- حجم الخط 26.
- المحاذاة أعلى المنتصف.
- اللون `UIBuilder.Accent`.

### تحديد مكانه

```csharp
UIBuilder.Place(
    _notification.gameObject,
    new Vector2(0.5f, 1f),
    new Vector2(0.5f, 1f),
    new Vector2(0f, -120f),
    new Vector2(900f, 40f)
);
```

- الـ Anchor في منتصف أعلى الشاشة.
- الإزاحة لأسفل بمقدار 120.
- العرض 900.
- الارتفاع 40.

---

## 7.7 Battery Bar

```csharp
_batteryFill = UIBuilder.MakeBar(
    root,
    "Battery",
    new Vector2(40f, 46f),
    new Vector2(260f, 16f),
    new Color(0.95f, 0.78f, 0.30f),
    new Vector2(0f, 0f),
    new Vector2(0f, 0f)
);
```

بننشئ شريط البطارية.

الـ Parameters:

1. `root`: الـ Parent.
2. `"Battery"`: اسم العنصر.
3. `(40, 46)`: Position.
4. `(260, 16)`: Size.
5. اللون الأصفر.
6. Anchor Min.
7. Anchor Max.

اللون الأصفر مناسب لتمثيل طاقة الكشاف.

الشريط عرضه 260 وارتفاعه 16.

---

## 7.8 Stamina Bar

```csharp
_staminaFill = UIBuilder.MakeBar(
    root,
    "Stamina",
    new Vector2(40f, 22f),
    new Vector2(260f, 10f),
    new Color(0.55f, 0.75f, 0.95f),
    new Vector2(0f, 0f),
    new Vector2(0f, 0f)
);
```

بننشئ شريط الـ Stamina.

- اسمه `Stamina`.
- موقعه `(40, 22)`.
- حجمه 260 × 10.
- لونه أزرق فاتح.

---

## 7.9 Breath Bar

```csharp
_breathFill = UIBuilder.MakeBar(
    root,
    "Breath",
    new Vector2(40f, 8f),
    new Vector2(260f, 6f),
    new Color(0.75f, 0.85f, 0.80f),
    new Vector2(0f, 0f),
    new Vector2(0f, 0f)
);
```

بننشئ شريط التنفس.

- اسمه `Breath`.
- موقعه `(40, 8)`.
- حجمه 260 × 6.
- لونه أخضر فاتح مائل للرمادي.

الشريط ده بيوضح مستوى التنفس المتبقي للاعب.

---

## 7.10 Battery Label

```csharp
var torchLabel = UIBuilder.MakeLabel(
    root,
    "BatteryLabel",
    "TORCH",
    15,
    TextAnchor.LowerLeft,
    UIBuilder.Dim
);
```

بننشئ Label مكتوب فيه `TORCH` علشان يوضح إن الشريط اللي تحته خاص بالكشاف.

### تحديد مكانه

```csharp
UIBuilder.Place(
    torchLabel.gameObject,
    Vector2.zero,
    Vector2.zero,
    new Vector2(40f, 66f),
    new Vector2(200f, 20f)
);
```

- `Vector2.zero` في الـ Anchor Min وMax معناها التثبيت من أسفل يسار الـ Parent.
- الإزاحة `(40, 66)`.
- الحجم 200 × 20.

---

# 8. LateUpdate() — تحديث واجهة اللعبة

```csharp
void LateUpdate()
{
    var player = PlayerController.Instance;
    var gm = GameManager.Instance;
    bool playing = gm != null && gm.IsPlaying && player != null;

    SetVisible(playing);
    if (!playing) return;

    UpdatePrompt(player);
    UpdateMeters(player);
    UpdateVignette(player);
    UpdateNotification();

    if (_objective != null) _objective.text = gm.ObjectiveText;
}
```

دي من أهم الميثودز في الكلاس.

`LateUpdate()` هي Unity Lifecycle Method بتتنفذ بعد انتهاء `Update()` في الـ Frame الحالي.

استخدامها هنا مناسب لأن الـ HUD بيقرأ حالة اللاعب واللعبة بعد تحديث الأنظمة الأساسية.

### أولًا: الحصول على Player

```csharp
var player = PlayerController.Instance;
```

بنجيب النسخة الحالية من اللاعب باستخدام Singleton-like Instance الموجودة في `PlayerController`.

### ثانيًا: الحصول على GameManager

```csharp
var gm = GameManager.Instance;
```

بنجيب النسخة الحالية من `GameManager`.

### ثالثًا: تحديد حالة اللعب

```csharp
bool playing = gm != null && gm.IsPlaying && player != null;
```

بنحدد إذا كانت اللعبة في حالة تسمح بعرض الـ HUD.

الشروط:

1. `gm != null`: الـ GameManager موجود.
2. `gm.IsPlaying`: اللعبة في حالة Playing.
3. `player != null`: اللاعب موجود.

استخدمنا `&&` لأن كل الشروط لازم تتحقق.

### رابعًا: إظهار أو إخفاء الواجهة

```csharp
SetVisible(playing);
```

لو اللعبة شغالة، بنظهر عناصر الـ HUD.

لو اللعبة مش شغالة، بنخفيها.

### خامسًا: إيقاف التحديث عند عدم اللعب

```csharp
if (!playing) return;
```

`!` معناها NOT.

لو `playing` تساوي false، بنخرج من الميثود ومش بنكمل تحديث عناصر الواجهة.

### سادسًا: تحديث عناصر الـ HUD

```csharp
UpdatePrompt(player);
UpdateMeters(player);
UpdateVignette(player);
UpdateNotification();
```

كل Method مسؤولة عن جزء معين:

- `UpdatePrompt`: تحديث رسالة التفاعل.
- `UpdateMeters`: تحديث أشرطة البطارية والطاقة والتنفس.
- `UpdateVignette`: تحديث تأثير الخوف.
- `UpdateNotification`: تحديث الإشعارات واختفائها.

### سابعًا: تحديث الهدف

```csharp
if (_objective != null) _objective.text = gm.ObjectiveText;
```

بنتأكد إن عنصر الهدف موجود.

بعدها بنحدث النص باستخدام:

```csharp
gm.ObjectiveText
```

يعني الـ HUD مش بيحدد الهدف بنفسه، لكنه بيقرأ الهدف من `GameManager` ويعرضه.

---

# 9. SetVisible() — إظهار وإخفاء عناصر الواجهة

```csharp
void SetVisible(bool visible)
{
    if (_reticle != null) _reticle.enabled = visible;
    if (_prompt != null) _prompt.enabled = visible;
    if (_objective != null) _objective.enabled = visible;
    if (_notification != null) _notification.enabled = visible;
    if (_vignette != null) _vignette.enabled = visible;

    foreach (var bar in new[] { _batteryFill, _staminaFill, _breathFill })
    {
        if (bar == null) continue;
        bar.transform.parent.gameObject.SetActive(visible);
    }
}
```

الميثود دي مسؤولة عن إظهار وإخفاء عناصر الـ HUD.

### أولًا: الـ Text والـ Images

```csharp
if (_reticle != null) _reticle.enabled = visible;
```

بنتأكد إن العنصر موجود، وبعدها بنحدد إذا كان Enabled ولا Disabled.

نفس الفكرة بتتكرر مع:

- `_prompt`
- `_objective`
- `_notification`
- `_vignette`

### الفرق بين enabled وSetActive

`enabled` بيوقف أو يشغل الـ Component نفسه.

أما `SetActive()` فبتوقف أو تشغل الـ GameObject بالكامل.

### ثانيًا: تحديث الـ Bars

```csharp
foreach (var bar in new[] { _batteryFill, _staminaFill, _breathFill })
```

هنا بنستخدم `foreach` علشان نمر على أشرطة البطارية والطاقة والتنفس بدل ما نكرر نفس الكود ثلاث مرات.

```csharp
if (bar == null) continue;
```

لو أي Bar مش موجود، بنتجاهله ونكمل على اللي بعده.

```csharp
bar.transform.parent.gameObject.SetActive(visible);
```

بنجيب الـ Parent الخاص بالـ Bar، وبعدها بنشغل أو نوقف الـ GameObject الخاص بالـ Parent.

الكود هنا بيفترض إن `UIBuilder.MakeBar()` بتنظم الـ Bar داخل Parent يحتوي على الخلفية والـ Fill.

ليه بنوقف الـ Parent بدل الـ Image نفسها؟

علشان نخفي مجموعة عناصر الشريط مع بعض، مش الجزء الملون فقط.

---

# 10. UpdatePrompt() — تحديث رسالة التفاعل

```csharp
void UpdatePrompt(PlayerController player)
{
    if (_prompt == null) return;

    var interactor = player.GetComponent<Interactor>();
    if (interactor == null || interactor.Current == null)
    {
        _prompt.text = "";
        return;
    }

    _prompt.text = "[E] " + interactor.Current.Prompt;
    _prompt.color = interactor.CurrentIsAvailable ? UIBuilder.Ink : UIBuilder.Dim;
}
```

الميثود دي بتعرض رسالة التفاعل المناسبة حسب العنصر اللي اللاعب بيبص عليه.

### أولًا: التأكد من وجود Prompt

```csharp
if (_prompt == null) return;
```

لو عنصر النص مش موجود، بنخرج من الميثود.

### ثانيًا: الحصول على Interactor

```csharp
var interactor = player.GetComponent<Interactor>();
```

بنجيب Component الـ `Interactor` من نفس GameObject الخاص باللاعب.

الـ Interactor هو المسؤول عن اكتشاف العنصر اللي اللاعب بيبص عليه.

### ثالثًا: التأكد من وجود عنصر مستهدف

```csharp
if (interactor == null || interactor.Current == null)
{
    _prompt.text = "";
    return;
}
```

بنتأكد من حاجتين:

- الـ Interactor موجود.
- فيه عنصر مستهدف حاليًا.

لو أي شرط مش متحقق، بنمسح النص ونخرج.

### رابعًا: عرض رسالة التفاعل

```csharp
_prompt.text = "[E] " + interactor.Current.Prompt;
```

بنضيف `[E]` قبل الرسالة اللي العنصر نفسه بيوفرها من خلال `Prompt`.

مثال:

لو:

```csharp
interactor.Current.Prompt = "Open Door";
```

النتيجة على الشاشة:

`[E] Open Door`

### خامسًا: تغيير لون الرسالة حسب حالة العنصر

```csharp
_prompt.color = interactor.CurrentIsAvailable ? UIBuilder.Ink : UIBuilder.Dim;
```

هنا بنستخدم Conditional Operator أو Ternary Operator.

الصيغة:

`condition ? valueIfTrue : valueIfFalse`

يعني:

- لو `CurrentIsAvailable` تساوي true، استخدم `UIBuilder.Ink`.
- لو false، استخدم `UIBuilder.Dim`.

بالتالي اللاعب يقدر يميز بصريًا بين التفاعل المتاح والتفاعل غير المتاح.

---

# 11. UpdateMeters() — تحديث أشرطة الطاقة

```csharp
void UpdateMeters(PlayerController player)
{
    var status = player.GetComponent<PlayerStatus>();

    if (_batteryFill != null && Flashlight.Instance != null)
    {
        float battery = Flashlight.Instance.Battery;
        _batteryFill.fillAmount = battery;

        _batteryFill.color = battery < 0.25f
            ? Color.Lerp(UIBuilder.Danger, new Color(0.95f, 0.78f, 0.30f), battery / 0.25f)
            : new Color(0.95f, 0.78f, 0.30f);
    }

    if (status == null) return;
    if (_staminaFill != null) _staminaFill.fillAmount = status.Stamina;

    if (_breathFill != null)
    {
        _breathFill.fillAmount = status.Breath;
        _breathFill.color = status.IsHoldingBreath
            ? new Color(0.95f, 0.55f, 0.35f)
            : new Color(0.75f, 0.85f, 0.80f);
    }
}
```

الميثود دي مسؤولة عن تحديث أشرطة البطارية والـ Stamina والتنفس.

### أولًا: الحصول على PlayerStatus

```csharp
var status = player.GetComponent<PlayerStatus>();
```

بنجيب `PlayerStatus` من GameObject الخاص باللاعب.

الكلاس ده مسؤول عن بيانات الحالة زي:

- Stamina.
- Breath.
- Fear.
- IsHoldingBreath.

### ثانيًا: تحديث البطارية

```csharp
if (_batteryFill != null && Flashlight.Instance != null)
```

بنتأكد إن عنصر شريط البطارية موجود، وإن نسخة الكشاف موجودة.

```csharp
float battery = Flashlight.Instance.Battery;
```

بنقرأ مستوى البطارية من `Flashlight`.

القيمة بتكون بين 0 و1.

مثلًا:

- `1.0`: البطارية 100%.
- `0.5`: البطارية 50%.
- `0.25`: البطارية 25%.
- `0.0`: البطارية فارغة.

### ثالثًا: تحديث طول الشريط

```csharp
_batteryFill.fillAmount = battery;
```

`fillAmount` بتحدد نسبة الجزء الممتلئ من الـ Image.

قيمتها من 0 إلى 1.

لو البطارية 50%، الشريط هيظهر ممتلئ بنسبة 50%.

وده بيعتمد على إعداد Image Type المناسب، وغالبًا Filled.

### رابعًا: تغيير لون البطارية

```csharp
_batteryFill.color = battery < 0.25f
    ? Color.Lerp(UIBuilder.Danger, new Color(0.95f, 0.78f, 0.30f), battery / 0.25f)
    : new Color(0.95f, 0.78f, 0.30f);
```

هنا بنستخدم Ternary Operator.

لو البطارية أقل من 25%، بنبدأ نحول اللون بين لون التحذير `Danger` واللون الأصفر الأصلي.

أما لو البطارية 25% أو أكثر، بنستخدم اللون الأصفر الطبيعي.

### Color.Lerp

```csharp
Color.Lerp(A, B, t)
```

دي Method بتعمل Interpolation بين لونين.

- `A`: اللون الأول.
- `B`: اللون الثاني.
- `t`: نسبة الانتقال.

في الكود:

```csharp
battery / 0.25f
```

بنحول نسبة البطارية إلى قيمة انتقال مناسبة بين اللونين.

مثال:

لو البطارية 12.5%:

`0.125 / 0.25 = 0.5`

يعني اللون هيكون في منتصف الانتقال بين اللونين.

الفكرة إن اللاعب ياخد تحذير بصري قبل ما البطارية تخلص تمامًا.

### خامسًا: التأكد من وجود PlayerStatus

```csharp
if (status == null) return;
```

لو مفيش PlayerStatus، بنوقف تحديث أشرطة الـ Stamina والتنفس.

### سادسًا: تحديث Stamina

```csharp
if (_staminaFill != null)
    _staminaFill.fillAmount = status.Stamina;
```

بنقرأ قيمة الـ Stamina ونستخدمها لتحديد نسبة امتلاء الشريط.

### سابعًا: تحديث Breath

```csharp
if (_breathFill != null)
```

بنتأكد إن شريط التنفس موجود.

```csharp
_breathFill.fillAmount = status.Breath;
```

بنحدث نسبة امتلاء الشريط حسب قيمة Breath.

### ثامنًا: تغيير لون شريط التنفس

```csharp
_breathFill.color = status.IsHoldingBreath
    ? new Color(0.95f, 0.55f, 0.35f)
    : new Color(0.75f, 0.85f, 0.80f);
```

لو اللاعب بيحبس نفسه:

- الشريط يتحول للون برتقالي مائل للأحمر.

لو مش بيحبس نفسه:

- الشريط يرجع للون الأخضر الفاتح.

وده بيدي اللاعب Feedback بصري عن حالة التنفس.

---

# 12. UpdateVignette() — تأثير الخوف على الشاشة

```csharp
void UpdateVignette(PlayerController player)
{
    if (_vignette == null) return;

    var status = player.GetComponent<PlayerStatus>();
    float fear = status != null ? status.Fear : 0f;

    float pulse = 1f + Mathf.Sin(Time.time * Mathf.Lerp(1.2f, 5f, fear)) * 0.08f * fear;
    float alpha = Mathf.Clamp01(fear * 0.85f * pulse);

    _vignette.color = new Color(0f, 0f, 0f, alpha);
}
```

الميثود دي مسؤولة عن تأثير الـ Vignette اللي بيخلي أطراف الشاشة أغمق كل ما مستوى الخوف يزيد.

### أولًا: التأكد من وجود Vignette

```csharp
if (_vignette == null) return;
```

لو العنصر مش موجود، بنخرج من الميثود.

### ثانيًا: الحصول على PlayerStatus

```csharp
var status = player.GetComponent<PlayerStatus>();
```

بنجيب بيانات حالة اللاعب.

### ثالثًا: قراءة Fear

```csharp
float fear = status != null ? status.Fear : 0f;
```

لو PlayerStatus موجود، بنقرأ مستوى الخوف.

لو مش موجود، بنستخدم صفر.

القيمة `Fear` بتكون بين 0 و1.

### رابعًا: حساب Pulse

```csharp
float pulse = 1f + Mathf.Sin(
    Time.time * Mathf.Lerp(1.2f, 5f, fear)
) * 0.08f * fear;
```

السطر ده بيعمل تأثير نبض متغير في شدة الـ Vignette.

خلينا نفهمه:

**Time.time**

الوقت اللي مر من بداية تشغيل اللعبة، بالثواني تقريبًا.

**Mathf.Lerp**

```csharp
Mathf.Lerp(1.2f, 5f, fear)
```

بتحسب سرعة النبض حسب مستوى الخوف.

- لو الخوف صفر، القيمة 1.2.
- لو الخوف واحد، القيمة 5.
- لو الخوف في المنتصف، القيمة بين الاتنين.

**Mathf.Sin**

```csharp
Mathf.Sin(...)
```

بتنتج قيمة متذبذبة بين -1 و1.

استخدمناها علشان نعمل تأثير النبض بدل ما يكون التعتيم ثابت.

**0.08f**

بتحدد قوة التذبذب.

**fear**

بنضرب في مستوى الخوف علشان تأثير النبض يزيد مع زيادة الخوف.

### خامسًا: حساب Alpha

```csharp
float alpha = Mathf.Clamp01(fear * 0.85f * pulse);
```

بنحسب درجة شفافية الـ Vignette.

`Mathf.Clamp01()` بتحصر النتيجة بين 0 و1.

يعني:

- 0: شفاف تمامًا.
- 1: معتم بالكامل.

ضرب الخوف في `0.85f` بيحدد أقصى مساهمة أساسية للخوف في التعتيم، قبل تأثير النبض والـ Clamp.

### سادسًا: تطبيق اللون

```csharp
_vignette.color = new Color(0f, 0f, 0f, alpha);
```

بنحدد اللون أسود، ودرجة الشفافية حسب قيمة `alpha`.

بالتالي أطراف الشاشة بتظهر أغمق مع زيادة الخوف.

---

# 13. UpdateNotification() — إدارة الإشعارات

```csharp
void UpdateNotification()
{
    if (_notification == null) return;

    if (_notificationTimer > 0f)
    {
        _notificationTimer -= Time.deltaTime;
        var c = _notification.color;
        _notification.color = new Color(c.r, c.g, c.b, Mathf.Clamp01(_notificationTimer));
    }
    else
    {
        _notification.text = "";
    }
}
```

الميثود دي مسؤولة عن تقليل مدة الإشعار وإخفائه بعد انتهاء الوقت المحدد.

### أولًا: التأكد من وجود العنصر

```csharp
if (_notification == null) return;
```

لو عنصر الإشعار مش موجود، بنخرج.

### ثانيًا: فحص الوقت المتبقي

```csharp
if (_notificationTimer > 0f)
```

لو الوقت المتبقي أكبر من صفر، يبقى الإشعار لسه في فترة العرض.

### ثالثًا: تقليل الوقت

```csharp
_notificationTimer -= Time.deltaTime;
```

بنقلل المؤقت بمقدار الوقت اللي مر بين آخر Frame والـ Frame الحالي.

استخدام `Time.deltaTime` بيخلي التوقيت معتمد على الزمن مش عدد الـ Frames.

### رابعًا: الحصول على اللون الحالي

```csharp
var c = _notification.color;
```

بنحفظ اللون الحالي في متغير `c`.

### خامسًا: تقليل الشفافية

```csharp
_notification.color = new Color(
    c.r,
    c.g,
    c.b,
    Mathf.Clamp01(_notificationTimer)
);
```

بنحافظ على نفس قيم RGB.

لكن بنغير Alpha حسب الوقت المتبقي.

`Mathf.Clamp01` بتضمن إن Alpha تفضل بين 0 و1.

**ملحوظة مهمة:** لأن المؤقت ممكن يبدأ بـ 2.5 ثانية، الشفافية هتفضل 1 خلال أول جزء من المدة، وبعد ما المؤقت ينزل لأقل من ثانية هتبدأ تقل تدريجيًا.

### سادسًا: مسح النص

```csharp
else
{
    _notification.text = "";
}
```

لو المؤقت وصل للصفر أو أقل، بنمسح نص الإشعار.

---

# 14. Notify() — إرسال إشعار جديد

```csharp
public void Notify(string message, float duration = 2.5f)
{
    if (_notification == null) return;

    _notification.text = message;
    _notification.color = UIBuilder.Accent;
    _notificationTimer = duration;
}
```

الميثود دي بتسمح لأي Script تاني يطلب عرض إشعار على الشاشة.

### Parameters

**message**

```csharp
string message
```

النص اللي عايزين نعرضه.

**duration**

```csharp
float duration = 2.5f
```

مدة عرض الإشعار بالثواني.

القيمة الافتراضية 2.5 ثانية.

معنى إن فيه Default Value إننا نقدر نستدعي الميثود من غير ما نحدد المدة.

مثال:

```csharp
hud.Notify("Battery collected");
```

هيستخدم 2.5 ثانية تلقائيًا.

وممكن نحدد مدة مختلفة:

```csharp
hud.Notify("New objective", 4f);
```

هنا الإشعار مدته 4 ثوانٍ.

### تنفيذ الميثود

```csharp
if (_notification == null) return;
```

نتأكد إن عنصر الإشعار موجود.

```csharp
_notification.text = message;
```

نحدد النص الجديد.

```csharp
_notification.color = UIBuilder.Accent;
```

نرجع اللون للون الأساسي الخاص بالإشعارات.

```csharp
_notificationTimer = duration;
```

نبدأ العد التنازلي للمدة الجديدة.

---

# 15. FlashDamage() — إظهار تأثير الضرر

```csharp
public void FlashDamage()
{
    if (_damageFlash == null) return;

    _damageFlash.color = new Color(0.5f, 0f, 0f, 0.75f);
}
```

الميثود دي بتستخدم لإظهار تأثير أحمر على الشاشة عند تعرض اللاعب للضرر.

### أولًا: التأكد من وجود العنصر

```csharp
if (_damageFlash == null) return;
```

لو مفيش Damage Flash، بنخرج.

### ثانيًا: تغيير اللون

```csharp
_damageFlash.color = new Color(0.5f, 0f, 0f, 0.75f);
```

بنحدد اللون:

- Red = 0.5
- Green = 0
- Blue = 0
- Alpha = 0.75

يعني لون أحمر غامق بشفافية 75%.

بعد كده `Update()` هتبدأ تقلل الشفافية تدريجيًا لحد ما التأثير يختفي.

---

# 16. Update() — اختفاء تأثير الضرر تدريجيًا

```csharp
void Update()
{
    if (_damageFlash == null) return;

    var c = _damageFlash.color;

    if (c.a > 0f)
    {
        _damageFlash.color = new Color(
            c.r,
            c.g,
            c.b,
            Mathf.MoveTowards(c.a, 0f, Time.unscaledDeltaTime)
        );
    }
}
```

الميثود دي بتشتغل كل Frame.

وظيفتها تقليل شفافية الـ Damage Flash تدريجيًا.

### أولًا: التأكد من وجود العنصر

```csharp
if (_damageFlash == null) return;
```

لو العنصر مش موجود، بنخرج.

### ثانيًا: الحصول على اللون الحالي

```csharp
var c = _damageFlash.color;
```

بنحتفظ باللون الحالي.

### ثالثًا: التأكد من وجود شفافية

```csharp
if (c.a > 0f)
```

لو Alpha أكبر من صفر، يبقى فيه تأثير ظاهر ولسه محتاج يختفي.

### رابعًا: MoveTowards

```csharp
Mathf.MoveTowards(c.a, 0f, Time.unscaledDeltaTime)
```

دي Method بتحرك قيمة من نقطة البداية ناحية قيمة الهدف بمقدار محدد في كل Frame.

الـ Parameters:

1. `c.a`: قيمة الشفافية الحالية.
2. `0f`: قيمة الشفافية المستهدفة.
3. `Time.unscaledDeltaTime`: أقصى مقدار للتغيير في الـ Frame الحالي.

استخدمنا `unscaledDeltaTime` بدل `deltaTime` علشان تأثير الضرر يختفي حتى لو اللعبة متوقفة مؤقتًا باستخدام Time Scale يساوي صفر.

### خامسًا: تطبيق اللون الجديد

```csharp
_damageFlash.color = new Color(c.r, c.g, c.b, ...);
```

بنحافظ على قيم RGB ونحدث Alpha فقط.

بالتالي اللون الأحمر بيختفي تدريجيًا.

---

# 17. RadialSprite() — إنشاء صورة الـ Vignette

```csharp
static Sprite RadialSprite()
{
    const int size = 256;
    var tex = new Texture2D(size, size, TextureFormat.RGBA32, false);
    tex.wrapMode = TextureWrapMode.Clamp;

    var pixels = new Color32[size * size];
    var centre = new Vector2(size * 0.5f, size * 0.5f);
    float maxDistance = size * 0.5f;

    for (int y = 0; y < size; y++)
    {
        for (int x = 0; x < size; x++)
        {
            float d = Vector2.Distance(new Vector2(x, y), centre) / maxDistance;

            float a = Mathf.Clamp01((d - 0.35f) / 0.65f);
            a = a * a;

            pixels[y * size + x] = new Color32(0, 0, 0, (byte)(a * 255f));
        }
    }

    tex.SetPixels32(pixels);
    tex.Apply();

    return Sprite.Create(
        tex,
        new Rect(0, 0, size, size),
        new Vector2(0.5f, 0.5f)
    );
}
```

دي من أهم الأجزاء التقنية في الملف.

بدل ما نحتاج صورة جاهزة للـ Vignette، الكود بيولد صورة بنفسه باستخدام `Texture2D`، وبعدها بيحولها إلى `Sprite`.

### أولًا: تعريف الميثود

```csharp
static Sprite RadialSprite()
```

- `static`: نقدر نستدعي الميثود من غير إنشاء Object من HUD.
- `Sprite`: نوع القيمة اللي الميثود بترجعها.
- `RadialSprite`: اسم الميثود.

### ثانيًا: تحديد حجم الصورة

```csharp
const int size = 256;
```

بنحدد عرض وارتفاع الصورة بـ 256 Pixel.

`const` معناها إن القيمة ثابتة ومش هتتغير أثناء التشغيل.

### ثالثًا: إنشاء Texture2D

```csharp
var tex = new Texture2D(
    size,
    size,
    TextureFormat.RGBA32,
    false
);
```

بننشئ Texture جديدة.

الـ Parameters:

**1. Width**

```csharp
size
```

عرض الصورة 256 Pixel.

**2. Height**

```csharp
size
```

ارتفاع الصورة 256 Pixel.

**3. TextureFormat.RGBA32**

بيحدد طريقة تخزين ألوان الصورة.

`RGBA32` معناها إن كل Pixel بيحتفظ بأربع قنوات:

- Red
- Green
- Blue
- Alpha

كل قناة 8 Bits، يعني إجمالي 32 Bits لكل Pixel.

استخدام Alpha مهم علشان نقدر نعمل مناطق شفافة ومناطق معتمة.

**4. Mip Chain**

```csharp
false
```

معناها إننا مش هننشئ Mipmaps للصورة.

Mipmaps عبارة عن نسخ بأحجام أصغر من Texture بتستخدم لتحسين العرض عند تصغير الصور.

هنا مش محتاجينها لأن الصورة عبارة عن Overlay ثابت على الشاشة.

### رابعًا: Wrap Mode

```csharp
tex.wrapMode = TextureWrapMode.Clamp;
```

بنحدد طريقة التعامل مع إحداثيات Texture اللي بتخرج عن حدودها.

`Clamp` معناها إن Unity تستخدم قيمة آخر Pixel على الحواف بدل تكرار الصورة.

### خامسًا: إنشاء Pixel Array

```csharp
var pixels = new Color32[size * size];
```

بننشئ Array فيها عدد Pixels يساوي:

`256 × 256 = 65,536`

كل عنصر من النوع `Color32`، وده بيمثل لون Pixel باستخدام أربع قيم من 0 إلى 255.

### سادسًا: تحديد مركز الصورة

```csharp
var centre = new Vector2(size * 0.5f, size * 0.5f);
```

بنحدد مركز الصورة.

بما إن الحجم 256، المركز هيكون:

`(128, 128)`

### سابعًا: تحديد أقصى مسافة

```csharp
float maxDistance = size * 0.5f;
```

القيمة هنا 128.

بنستخدمها علشان نحول المسافة من مركز الصورة إلى نسبة مناسبة.

### ثامنًا: المرور على كل Pixels

```csharp
for (int y = 0; y < size; y++)
{
    for (int x = 0; x < size; x++)
```

عندنا Loop داخل Loop.

الـ Outer Loop بتتحرك على محور Y.

الـ Inner Loop بتتحرك على محور X.

بالتالي بنمر على كل Pixel في الصورة.

### تاسعًا: حساب المسافة من المركز

```csharp
float d = Vector2.Distance(
    new Vector2(x, y),
    centre
) / maxDistance;
```

بنحسب المسافة بين الـ Pixel الحالي ومركز الصورة.

`Vector2.Distance()` بتحسب المسافة بين نقطتين في 2D Space.

بعد كده بنقسم المسافة على `maxDistance` علشان نحصل على قيمة نسبية.

القيمة دي بتستخدم لتحديد شفافية كل Pixel حسب مكانه بالنسبة للمركز.

### عاشرًا: حساب Alpha

```csharp
float a = Mathf.Clamp01((d - 0.35f) / 0.65f);
```

السطر ده بيحدد شفافية الـ Pixel.

- عند المركز، المسافة صغيرة، وبالتالي الشفافية قريبة من صفر.
- كل ما نبعد عن المركز، الشفافية تزيد.
- عند الأطراف، الشفافية تقترب من واحد.

القيمة `0.35f` بتحدد بداية منطقة التدرج.

والقيمة `0.65f` بتحدد نطاق الانتقال المتبقي.

استخدمنا `Clamp01` علشان نضمن إن Alpha بين صفر وواحد.

### الحادي عشر: تربيع Alpha

```csharp
a = a * a;
```

بنربع قيمة الشفافية.

ليه؟

علشان نخلي التدرج غير خطي، ويكون انتقال الشفافية بشكل أنعم، مع تركيز التعتيم في الأطراف.

### الثاني عشر: تخزين لون الـ Pixel

```csharp
pixels[y * size + x] = new Color32(
    0,
    0,
    0,
    (byte)(a * 255f)
);
```

بنحدد لون الـ Pixel الحالي.

- Red = 0
- Green = 0
- Blue = 0
- Alpha = النسبة المحسوبة مضروبة في 255.

ليه ضربنا في 255؟

لأن `Color32` بتستخدم أرقام من 0 إلى 255 بدل القيم من 0 إلى 1 المستخدمة في `Color`.

واستخدمنا:

```csharp
(byte)
```

علشان نحول القيمة إلى نوع بيانات Byte.

### الثالث عشر: إرسال Pixels إلى Texture

```csharp
tex.SetPixels32(pixels);
```

بننقل بيانات الـ Pixels اللي أنشأناها إلى الـ Texture.

### الرابع عشر: تطبيق التغييرات

```csharp
tex.Apply();
```

بنطلب من Unity تطبيق بيانات الـ Texture وتجهيزها للاستخدام.

من غير `Apply()`، التعديلات اللي عملناها على الـ Pixel Array مش هتكون مطبقة على الـ Texture بالشكل المطلوب.

### الخامس عشر: تحويل Texture إلى Sprite

```csharp
return Sprite.Create(
    tex,
    new Rect(0, 0, size, size),
    new Vector2(0.5f, 0.5f)
);
```

بنحول الـ Texture إلى Sprite علشان نقدر نستخدمها في UI Image.

الـ Parameters:

**1. tex**

الـ Texture اللي أنشأناها.

**2. Rect**

```csharp
new Rect(0, 0, size, size)
```

بتحدد الجزء اللي هنستخدمه من الصورة.

- X = 0
- Y = 0
- Width = 256
- Height = 256

يعني هنستخدم الصورة بالكامل.

**3. Pivot**

```csharp
new Vector2(0.5f, 0.5f)
```

بيحدد نقطة الارتكاز الخاصة بالـ Sprite.

القيمة `(0.5, 0.5)` معناها منتصف الصورة.

وبكده الميثود بترجع Sprite جاهز للاستخدام في الـ Vignette.

---

# 18. العلاقات بين HUD وباقي Scripts

## PlayerController

الـ HUD بيستخدم:

```csharp
PlayerController.Instance
```

علشان يجيب اللاعب الحالي.

وكمان بيستخدم `GetComponent()` للوصول إلى Components الموجودة على اللاعب.

## PlayerStatus

بيقرأ منه:

- `Stamina`
- `Breath`
- `IsHoldingBreath`
- `Fear`

وبالتالي بيعرض حالة اللاعب على الشاشة.

## Flashlight

بيقرأ:

```csharp
Flashlight.Instance.Battery
```

علشان يحدث شريط البطارية.

## Interactor

بيقرأ:

- `Current`
- `CurrentIsAvailable`

علشان يعرض رسالة التفاعل ولونها المناسب.

## IInteractable

من خلال `interactor.Current`، الـ HUD بيقرأ:

```csharp
interactor.Current.Prompt
```

وبالتالي العنصر نفسه بيحدد النص اللي يظهر للاعب.

## GameManager

بيستخدم:

```csharp
GameManager.Instance
```

علشان يقرأ:

- `IsPlaying`
- `ObjectiveText`

وبالتالي الـ GameManager هو مصدر حالة اللعبة والهدف، والـ HUD مسؤول عن عرضهم.

## UIBuilder

ده مسؤول عن توفير Methods جاهزة لبناء وترتيب عناصر الواجهة، زي:

- `Stretch()`
- `Place()`
- `MakePanel()`
- `MakeLabel()`
- `MakeBar()`

وكمان بيوفر ألوان جاهزة زي:

- `Dim`
- `Accent`
- `Ink`
- `Danger`

تفاصيل تنفيذ الـ Methods دي هنراجعها في `UIBuilder.cs`.

---

# 19. Important Technical Notes

### 1. ليه استخدمنا LateUpdate بدل Update لتحديث الـ HUD؟

علشان نحدث الواجهة بعد تنفيذ تحديثات الأنظمة الأساسية خلال الـ Frame.

### 2. ليه الـ HUD مش مسؤول عن حساب الخوف؟

لأن حساب الخوف موجود في `PlayerStatus`، والـ HUD بياخد القيمة الجاهزة ويحولها لتأثير بصري.

### 3. ليه الـ HUD مش بيعمل Raycast بنفسه؟

علشان نظام اكتشاف العناصر موجود في `Interactor`، والـ HUD بيقرأ النتيجة منه. ده بيفصل مسؤوليات اكتشاف العناصر عن مسؤولية عرض المعلومات.

### 4. الفرق بين Image.fillAmount وImage.color؟

- `fillAmount`: بتحدد نسبة امتلاء الصورة.
- `color`: بتحدد اللون والشفافية.

### 5. الفرق بين Time.deltaTime وTime.unscaledDeltaTime؟

- `Time.deltaTime`: بيتأثر بالـ Time Scale.
- `Time.unscaledDeltaTime`: مش بيتأثر بالـ Time Scale.

استخدمنا `unscaledDeltaTime` في اختفاء تأثير الضرر علشان يفضل شغال حتى أثناء Pause.

### 6. ليه استخدمنا Texture2D؟

علشان نولد صورة الـ Vignette برمجيًا بدل الاعتماد على صورة خارجية جاهزة.

### 7. هل الـ HUD بيظهر طول الوقت؟

لا، بيظهر لما الـ GameManager يكون في حالة Playing واللاعب موجود.

### 8. هل الـ Notification بتفضل ظاهرة؟

لا، ليها Timer بيقل لحد ما النص يتم مسحه.

### 9. هل Damage Flash بيغير لون الشاشة بشكل دائم؟

لا، بيظهر بشفافية معينة وبعدها بيختفي تدريجيًا.

### 10. هل كل عناصر الـ HUD بتتحدث بنفس الطريقة؟

لا، كل جزء له Method مستقلة مسؤولة عن تحديثه.

### 11. ملاحظة أداء مهمة

في `SetVisible()` بننشئ Array جديدة باستخدام:

```csharp
new[] { _batteryFill, _staminaFill, _breathFill }
```

والميثود دي بتتنفذ من `LateUpdate()` كل Frame.

ده معناه إن فيه Array صغيرة بتتعمل باستمرار، وده ممكن يتجنب بتحسين الكود واستخدام Array محفوظة أو تحديث العناصر بشكل مباشر.

لكن ده تحسين أداء، مش تغيير في وظيفة الـ HUD.

### 12. ملاحظة عن DamageFlash

الميثود `SetVisible()` مش بتغير حالة `_damageFlash`، بعكس باقي عناصر الواجهة.

يعني إخفاء الـ HUD عن طريق `SetVisible(false)` مش بيخفي الـ DamageFlash نفسه. ظهوره مرتبط بلونه وشفافيته.

### 13. ملاحظة عن RadialSprite

الميثود بتنشئ `Texture2D` و`Sprite` أثناء بناء الـ HUD.

وده معناه إن فيه موارد رسومية تم إنشاؤها برمجيًا، ومن الأفضل الاهتمام بتحريرها عند تدمير الـ HUD لو المشروع هيعيد إنشاء الواجهة عدة مرات أثناء نفس التشغيل.

---

# 20. Viva Questions — أسئلة المناقشة المتوقعة

**Q1: What is the main responsibility of the HUD?**

عرض معلومات اللعبة المهمة للاعب أثناء اللعب، زي البطارية والـ Stamina والهدف ورسائل التفاعل وتأثيرات الخوف والضرر.

**Q2: What does HUD stand for?**

Heads-Up Display.

**Q3: Why is the HUD created programmatically?**

علشان عناصر الواجهة تتبني من خلال C# Code بدل الاعتماد على تصميم كل عنصر يدويًا داخل Unity Editor.

**Q4: What is the purpose of LateUpdate?**

بتتنفذ بعد Update، وبتسمح بتحديث الواجهة بعد تحديث أنظمة اللاعب واللعبة.

**Q5: What is the difference between Text and Image in Unity UI?**

`Text` لعرض النصوص، أما `Image` لعرض الصور والأشكال والعناصر المرئية.

**Q6: What is fillAmount?**

Property بتحدد نسبة امتلاء الـ Image، وقيمتها عادة بين 0 و1 عند استخدام Image Type = Filled.

**Q7: What is Color.Lerp?**

Method بتعمل انتقال تدريجي بين لونين حسب قيمة interpolation parameter.

**Q8: Why do we use Clamp01?**

علشان نحصر قيمة بين صفر وواحد، وده مناسب لقيم زي Alpha وFill Amount.

**Q9: What is a Vignette Effect?**

تأثير بصري بيخلي أطراف الشاشة أغمق من المنتصف، وبيستخدم هنا للتعبير عن زيادة خوف اللاعب.

**Q10: Why do we use Mathf.Sin in the Vignette calculation?**

علشان نعمل تذبذب دوري في شدة التعتيم، فيظهر التأثير كأنه نبض.

**Q11: Why do we generate the Vignette Sprite using Texture2D?**

علشان ننشئ الصورة برمجيًا باستخدام Pixel Data بدل تحميل صورة خارجية.

**Q12: What is the purpose of Notify()?**

السماح للـ Scripts الأخرى بإرسال رسالة مؤقتة تظهر على شاشة اللاعب.

**Q13: What is the difference between Time.deltaTime and Time.unscaledDeltaTime?**

`deltaTime` بيتأثر بسرعة اللعبة والـ Time Scale، بينما `unscaledDeltaTime` بيحسب الوقت من غير التأثر بالـ Time Scale.

**Q14: Why does HUD use PlayerStatus?**

علشان يقرأ بيانات حالة اللاعب ويعرضها بصريًا، بدل ما يعيد حسابها بنفسه.

**Q15: Why does HUD use Interactor?**

علشان يعرف العنصر اللي اللاعب بيبص عليه ويعرض رسالة التفاعل الخاصة بيه.

**Q16: What is the purpose of SetVisible()?**

التحكم في ظهور واختفاء عناصر الـ HUD حسب حالة اللعبة.

**Q17: Does HUD control the gameplay logic?**

لا، هو مسؤول عن عرض المعلومات والتأثيرات البصرية، بينما منطق اللعبة موجود في الأنظمة والـ Scripts المسؤولة عنه.

---

# 21. Final Summary

الـ `HUD` هو نظام واجهة المستخدم أثناء اللعب في Hollowmere.

مسؤول عن:

- إنشاء عناصر الواجهة برمجيًا.
- عرض مؤشر التصويب.
- عرض رسائل التفاعل.
- عرض الهدف الحالي.
- عرض الإشعارات المؤقتة.
- متابعة بطارية الكشاف.
- متابعة الـ Stamina والتنفس.
- إظهار تأثير الخوف عن طريق Vignette.
- إظهار تأثير الضرر عن طريق Damage Flash.
- التحكم في ظهور الواجهة حسب حالة اللعبة.

**الفكرة الأساسية:** الـ HUD لا يحسب حالة اللاعب أو يقرر أهداف اللعبة، لكنه يستقبل البيانات من الأنظمة المسؤولة عنها ويحولها إلى معلومات وتأثيرات مرئية تساعد اللاعب أثناء اللعب.

وبكده نكون شرحنا ملف `HUD.cs` بالكامل من أول الـ Imports لحد آخر Method.
