# PlayerStatus.cs — شرح الكود بالكامل

## 1. فكرة الـ Script (Script Overview)

الـ `PlayerStatus` مسؤول عن إدارة الحالة الداخلية للاعب أثناء اللعبة.

بمعنى إنه بيتحكم في أربع قيم أساسية:

| النظام | الوظيفة |
|---|---|
| Stamina | طاقة اللاعب، وبتُستهلك أثناء الجري وبتتعوض مع الوقت. |
| Breath | النفس، وبيُستهلك لما اللاعب يحبس نفسه. |
| Fear | مستوى خوف اللاعب، وبيزيد في الظلام وعند اقتراب الكيان. |
| Illumination | تقدير مستوى الإضاءة الموجودة حول اللاعب. |

كمان مسؤول عن نظامين للصوت:

- **Heartbeat:** صوت ضربات القلب، وبيعلى مع زيادة الخوف.
- **Breathing:** صوت التنفس، وبيعلى مع الخوف، لكنه بيقل للصفر أثناء حبس النفس.

**ملحوظة مهمة:** الـ Fear مش Health Bar، يعني مش شريط صحة، ومش بيقتل اللاعب لو وصل إلى 100%. هو مقياس للضغط النفسي بيزود إحساس الرعب أثناء اللعب.

---

## 2. المكتبات والـ Namespace

```csharp
using System.Collections.Generic;
using Hollowmere.Gen;
using UnityEngine;
```

- `System.Collections.Generic`: مكتبة بتوفر أنواع Collections زي `List<T>` و`Dictionary<TKey, TValue>`، لكنها مش مستخدمة فعليًا في الكود الحالي، وبالتالي ممكن حذفها من غير ما يأثر على الوظيفة.
- `Hollowmere.Gen`: بتسمح باستخدام الكلاسات الموجودة داخل Generation System، وهنا بنحتاجها للوصول إلى `ProceduralAudio`.
- `UnityEngine`: المكتبة الأساسية في Unity، ومنها بنستخدم `MonoBehaviour`, `Light`, `AudioSource`, `Time`, `Vector3`, `Mathf` وغيرها.

```csharp
namespace Hollowmere.Player
```

ده بيحدد إن الكلاس تابع لقسم Player داخل المشروع.

استخدام الـ Namespace بيساعدنا ننظم الكود ونتجنب تعارض أسماء الكلاسات.

---

## 3. تعريف الكلاس

```csharp
public class PlayerStatus : MonoBehaviour
```

- `public`: بيسمح لباقي الـ Scripts إنها تتعامل مع الكلاس.
- `class`: معناها إننا بنعرّف Class جديد.
- `PlayerStatus`: اسم الكلاس.
- `MonoBehaviour`: بيخلي الكلاس Unity Component نقدر نضيفه إلى GameObject.

وبسبب وراثة الكلاس من `MonoBehaviour`، Unity بتقدر تنفذ Methods زي `Start()` و`Update()` تلقائيًا.

---

## 4. إعدادات الـ Stamina

```csharp
[Header("Stamina")]
public float staminaDrainPerSecond = 0.22f;
public float staminaRegenPerSecond = 0.14f;
public float staminaRegenDelay = 1.2f;
```

`[Header("Stamina")]` بيضيف عنوان داخل الـ Inspector علشان ينظم المتغيرات الخاصة بالطاقة.

### أولًا: staminaDrainPerSecond

معدل استهلاك الطاقة في الثانية.

قيمته `0.22f`، يعني اللاعب بيستهلك 22% تقريبًا من الطاقة الكاملة في الثانية أثناء استهلاك الـ Stamina.

### ثانيًا: staminaRegenPerSecond

معدل استعادة الطاقة في الثانية.

قيمته `0.14f`، يعني الطاقة بتزيد بمعدل 14% من الطاقة الكاملة في الثانية.

### ثالثًا: staminaRegenDelay

المدة اللي لازم اللاعب يستناها قبل ما الطاقة تبدأ تتعوض بعد آخر عملية استهلاك.

قيمته `1.2f` ثانية.

**مثال:** اللاعب كان بيجري ووقف، الطاقة مش هتبدأ تزيد فورًا، لازم يستنى 1.2 ثانية.

---

## 5. إعدادات الـ Breath

```csharp
[Header("Breath")]
public float breathDrainPerSecond = 0.30f;
public float breathRegenPerSecond = 0.45f;
```

الإعدادات دي مسؤولة عن مستوى النفس عند اللاعب.

### breathDrainPerSecond

معدل استهلاك النفس أثناء حبس النفس.

قيمته `0.30f`.

### breathRegenPerSecond

معدل استعادة النفس لما اللاعب يبطل يحبس نفسه.

قيمته `0.45f`.

لاحظ إن استعادة النفس أسرع من استهلاكه؛ لأن 0.45 أكبر من 0.30.

---

## 6. إعدادات الـ Fear

```csharp
[Header("Fear")]
public float fearRiseInDark = 0.055f;
public float fearFallInLight = 0.16f;
public float fearFromProximity = 0.42f;
```

دي الإعدادات المسؤولة عن نظام الخوف.

### fearRiseInDark

معدل زيادة الخوف لما اللاعب يكون في الظلام.

قيمته `0.055f`.

### fearFallInLight

معدل انخفاض الخوف لما اللاعب يكون في مكان مضاء.

قيمته `0.16f`.

### fearFromProximity

قوة تأثير اقتراب الكيان من اللاعب على مستوى الخوف.

قيمته `0.42f`.

كل ما الكيان يقرب من اللاعب، تأثيره على الخوف بيزيد.

---

## 7. Properties — القيم اللي بتمثل حالة اللاعب

```csharp
public float Stamina { get; private set; } = 1f;
public float Breath { get; private set; } = 1f;
public float Fear { get; private set; }
public float Illumination { get; private set; }
public bool IsHoldingBreath { get; private set; }
public bool IsHidden { get; set; }
```

هنا لازم نفهم الفرق بين `get` و`set`.

### Stamina

```csharp
public float Stamina { get; private set; } = 1f;
```

- `public`: باقي الـ Scripts تقدر تقرأ القيمة.
- `get`: بيسمح بقراءة القيمة.
- `private set`: بيمنع الـ Scripts الخارجية من تغيير القيمة مباشرة.
- `= 1f`: الطاقة بتبدأ كاملة، يعني 100%.

ليه استخدمنا `private set`؟

علشان نخلي `PlayerStatus` هو المسؤول عن تعديل الطاقة، بدل ما أي Script يغيرها بشكل مباشر.

مثلًا `PlayerController` يقدر يقرأ الـ Stamina ويطلب استهلاكها عن طريق Method مخصصة.

### Breath

```csharp
public float Breath { get; private set; } = 1f;
```

نفس فكرة Stamina، لكن دي بتمثل مستوى النفس.

بتبدأ بقيمة 1، يعني النفس كامل.

### Fear

```csharp
public float Fear { get; private set; }
```

بتمثل مستوى الخوف.

مش محددين لها قيمة ابتدائية، وبالتالي قيمة `float` الافتراضية بتكون 0.

### Illumination

```csharp
public float Illumination { get; private set; }
```

بتمثل مستوى الإضاءة المحسوب حول اللاعب.

بتبدأ بصفر، وبعد كده بتتحدث بناءً على مصادر الإضاءة الموجودة في الـ Scene.

### IsHoldingBreath

```csharp
public bool IsHoldingBreath { get; private set; }
```

بتحدد إذا كان اللاعب بيحبس نفسه حاليًا ولا لأ.

- `true`: اللاعب بيحبس نفسه.
- `false`: اللاعب مش بيحبس نفسه.

### IsHidden

```csharp
public bool IsHidden { get; set; }
```

بتحدد إذا كان اللاعب مختبئًا ولا لأ.

هنا الـ `set` عامة، بعكس باقي الـ Properties، وبالتالي باقي الـ Scripts تقدر تقرأ وتغير القيمة.

**مثال:**

```csharp
playerStatus.IsHidden = true;
```

معناه إن اللاعب دخل حالة الاختباء.

```csharp
playerStatus.IsHidden = false;
```

معناه إنه خرج من الاختباء.

---

## 8. Private Fields — المتغيرات الداخلية

```csharp
float _staminaCooldown;
Light[] _sceneLights;
float _lightRefreshTimer;

AudioSource _heartbeat;
AudioSource _breathing;
```

دي متغيرات داخلية الكلاس بيستخدمها لتنفيذ وظائفه.

### _staminaCooldown

بيخزن الوقت المتبقي قبل ما الـ Stamina تبدأ تتعوض.

### _sceneLights

```csharp
Light[] _sceneLights;
```

ده Array بيخزن كل الـ Light Components اللي تم العثور عليها في الـ Scene.

ليه Array؟

علشان نقدر نمر على مصادر الإضاءة المختلفة ونحسب تأثيرها على اللاعب.

### _lightRefreshTimer

مؤقت بيحدد إمتى نعمل تحديث جديد لقائمة الإضاءات الموجودة في الـ Scene.

### _heartbeat

بيخزن الـ AudioSource المسؤول عن صوت ضربات القلب.

### _breathing

بيخزن الـ AudioSource المسؤول عن صوت التنفس.

استخدمنا `private` ضمنيًا لأننا ما كتبناش Access Modifier، والـ Fields داخل الـ Class بتكون `private` افتراضيًا.

---

## 9. Start() — تهيئة الأنظمة

```csharp
void Start()
{
    _heartbeat = CreateLoop(ProceduralAudio.Heartbeat, 0f);
    _breathing = CreateLoop(ProceduralAudio.Breath, 0f);
    RefreshLights();
}
```

الـ `Start()` من Unity Lifecycle Methods، وUnity بتنفذها تلقائيًا عند بداية تشغيل الـ Component، بشرط يكون Active.

### السطر الأول

```csharp
_heartbeat = CreateLoop(ProceduralAudio.Heartbeat, 0f);
```

بينشئ AudioSource لتشغيل صوت ضربات القلب.

- `ProceduralAudio.Heartbeat`: الـ AudioClip الخاص بضربات القلب.
- `0f`: مستوى الصوت الابتدائي، يعني الصوت يبدأ صامت.

وبعد إنشاء الـ AudioSource، بنخزن المرجع بتاعه في `_heartbeat`.

### السطر الثاني

```csharp
_breathing = CreateLoop(ProceduralAudio.Breath, 0f);
```

نفس الفكرة، لكن لإنشاء صوت التنفس.

### السطر الثالث

```csharp
RefreshLights();
```

بيجيب قائمة الإضاءات الموجودة حاليًا في الـ Scene.

**ليه بنعمل الكلام ده في Start؟**

علشان نجهز مصادر الصوت والإضاءة مرة واحدة عند بداية تشغيل اللاعب بدل ما ننشئها كل Frame.

---

## 10. CreateLoop() — إنشاء صوت مستمر

```csharp
AudioSource CreateLoop(AudioClip clip, float volume)
{
    var src = gameObject.AddComponent<AudioSource>();
    src.clip = clip;
    src.loop = true;
    src.volume = volume;
    src.spatialBlend = 0f;
    src.playOnAwake = false;
    src.Play();
    return src;
}
```

الميثود دي مسؤولة عن إنشاء AudioSource وتشغيله بشكل مستمر.

### Parameters

```csharp
AudioClip clip, float volume
```

الميثود بتستقبل قيمتين:

- `clip`: ملف الصوت اللي عايزين نشغله.
- `volume`: مستوى الصوت الابتدائي.

### أول سطر

```csharp
var src = gameObject.AddComponent<AudioSource>();
```

بيضيف AudioSource Component على نفس الـ GameObject اللي موجود عليه `PlayerStatus`.

- `gameObject`: الـ GameObject الحالي.
- `AddComponent<AudioSource>()`: بيضيف AudioSource جديد.
- `var`: بيخلي C# تستنتج نوع المتغير تلقائيًا.

### ثاني سطر

```csharp
src.clip = clip;
```

بيحدد ملف الصوت اللي الـ AudioSource هيشغله.

### ثالث سطر

```csharp
src.loop = true;
```

بيخلي الصوت يتكرر باستمرار بدل ما يقف بعد انتهاء الـ AudioClip.

### رابع سطر

```csharp
src.volume = volume;
```

بيحدد مستوى الصوت الابتدائي.

القيمة 0 معناها إن الصوت صامت في البداية.

### خامس سطر

```csharp
src.spatialBlend = 0f;
```

بيحدد نوع الصوت من ناحية المساحة.

- `0`: صوت 2D، مش مرتبط بالمسافة والاتجاه في العالم.
- `1`: صوت 3D، بيتأثر بمكان اللاعب ومصدر الصوت.

استخدمنا 0 لأن صوت القلب والتنفس المفروض يكونوا جزء من تجربة اللاعب نفسه.

### سادس سطر

```csharp
src.playOnAwake = false;
```

بيمنع Unity من تشغيل الصوت تلقائيًا عند إنشاء الـ AudioSource.

### سابع سطر

```csharp
src.Play();
```

بيبدأ تشغيل الصوت.

حتى لو مستوى الصوت صفر، الـ AudioSource بيكون شغال، وبعد كده `UpdateAudio()` بيتحكم في مستوى الصوت.

### آخر سطر

```csharp
return src;
```

بيرجع الـ AudioSource اللي اتعمل علشان نقدر نحتفظ بمرجع ليه ونعدل خصائصه بعد كده.

---

## 11. Update() — تحديث حالة اللاعب كل Frame

```csharp
void Update()
{
    float dt = Time.deltaTime;
    UpdateStamina(dt);
    UpdateBreath(dt);
    UpdateIllumination(dt);
    UpdateFear(dt);
    UpdateAudio();
}
```

الـ `Update()` واحدة من Unity Lifecycle Methods، وبتتنفذ مرة كل Frame.

### أول سطر

```csharp
float dt = Time.deltaTime;
```

بيخزن الوقت اللي عدى من آخر Frame.

استخدام `Time.deltaTime` مهم علشان الحسابات تعتمد على الوقت مش عدد الـ Frames.

مثلًا استهلاك الطاقة المفروض يكون متساوي سواء اللعبة شغالة على 30 FPS أو 120 FPS.

### ثاني سطر

```csharp
UpdateStamina(dt);
```

بيحدث مستوى الطاقة.

### ثالث سطر

```csharp
UpdateBreath(dt);
```

بيحدث مستوى النفس.

### رابع سطر

```csharp
UpdateIllumination(dt);
```

بيحسب مستوى الإضاءة المحيطة باللاعب.

### خامس سطر

```csharp
UpdateFear(dt);
```

بيحدث مستوى الخوف بناءً على الإضاءة وقرب الكيان والاختباء.

### سادس سطر

```csharp
UpdateAudio();
```

بيحدث أصوات ضربات القلب والتنفس حسب الحالة الحالية للاعب.

**ترتيب التنفيذ هنا مهم:** بنحدث الـ Stamina والـ Breath والإضاءة والخوف الأول، وبعد كده بنحدث الصوت بناءً على القيم الجديدة.

---

# 12. UpdateStamina() — استعادة الطاقة

```csharp
void UpdateStamina(float dt)
{
    if (_staminaCooldown > 0f)
    {
        _staminaCooldown -= dt;
        return;
    }
    Stamina = Mathf.Clamp01(Stamina + staminaRegenPerSecond * dt);
}
```

الميثود دي مسؤولة عن استعادة الـ Stamina بعد التوقف عن استهلاكها.

### Parameter

`dt`: الوقت اللي عدى من آخر Frame.

### الشرط الأول

```csharp
if (_staminaCooldown > 0f)
```

بيتحقق إذا كان لسه فيه وقت متبقي قبل استعادة الطاقة.

### داخل الشرط

```csharp
_staminaCooldown -= dt;
```

بيقلل الوقت المتبقي بمقدار الوقت اللي عدى.

```csharp
return;
```

بيوقف تنفيذ الميثود الحالية، وبالتالي مش هيتم تجديد الطاقة في نفس الـ Frame.

### استعادة الطاقة

```csharp
Stamina = Mathf.Clamp01(Stamina + staminaRegenPerSecond * dt);
```

بنحسب الطاقة الجديدة عن طريق:

- الطاقة الحالية.
- زائد معدل الاستعادة.
- مضروب في الوقت اللي عدى.

استخدمنا `Mathf.Clamp01()` علشان نحصر القيمة بين 0 و1.

يعني الطاقة مش هتقل عن صفر ومش هتزيد عن 1.

**مثال:** لو الطاقة 0.5 ومعدل الاستعادة 0.14 والوقت 1 ثانية، الطاقة هتبقى 0.64.

---

## 13. TrySpendStamina() — استهلاك الطاقة

```csharp
public bool TrySpendStamina(float dt)
{
    if (Stamina <= 0f) return false;

    Stamina = Mathf.Clamp01(Stamina - staminaDrainPerSecond * dt);
    _staminaCooldown = staminaRegenDelay;

    return true;
}
```

الميثود دي مسؤولة عن محاولة استهلاك الطاقة أثناء الجري.

وهي `public` علشان باقي الـ Scripts تقدر تستدعيها.

### ليه نوع الإرجاع bool؟

لأن الميثود بترجع نتيجتين محتملتين:

- `true`: فيه طاقة متاحة وتم السماح بعملية الاستهلاك.
- `false`: الطاقة خلصت ومينفعش نكمل الاستهلاك.

### أول شرط

```csharp
if (Stamina <= 0f) return false;
```

لو الطاقة وصلت للصفر أو أقل، الميثود بترجع `false` فورًا.

وبالتالي مش هنخصم طاقة إضافية.

### استهلاك الطاقة

```csharp
Stamina = Mathf.Clamp01(Stamina - staminaDrainPerSecond * dt);
```

بيخصم الطاقة حسب معدل الاستهلاك والوقت اللي عدى.

استخدمنا `Clamp01` علشان القيمة تفضل بين 0 و1.

### ضبط وقت الانتظار

```csharp
_staminaCooldown = staminaRegenDelay;
```

بعد استهلاك الطاقة، بنبدأ فترة الانتظار قبل ما الطاقة ترجع تتعوض.

### إرجاع النتيجة

```csharp
return true;
```

معناه إن عملية استهلاك الطاقة تمت بنجاح.

**علاقة الميثود بـ PlayerController:**

الـ `PlayerController` بيستدعي `TrySpendStamina()` أثناء الجري علشان يعرف إذا كان اللاعب لسه عنده طاقة تسمح له يكمل Sprint ولا لأ.

يعني `PlayerStatus` مسؤول عن الطاقة، و`PlayerController` مسؤول عن الحركة.

---

## 14. UpdateBreath() — تحديث النفس

```csharp
void UpdateBreath(float dt)
{
    IsHoldingBreath = PlayerInput.HoldBreathHeld && Breath > 0f;

    if (IsHoldingBreath) Breath = Mathf.Clamp01(Breath - breathDrainPerSecond * dt);
    else Breath = Mathf.Clamp01(Breath + breathRegenPerSecond * dt);
}
```

الميثود دي مسؤولة عن استهلاك واستعادة النفس.

### تحديد حالة حبس النفس

```csharp
IsHoldingBreath = PlayerInput.HoldBreathHeld && Breath > 0f;
```

هنا بنستخدم قيمة `PlayerInput.HoldBreathHeld`.

الشرطين هما:

1. اللاعب ضاغط على زر حبس النفس.
2. مستوى النفس أكبر من صفر.

استخدمنا `&&`، ومعناها إن الشرطين لازم يكونوا متحققين مع بعض.

لو اللاعب مش ضاغط، أو النفس خلص، قيمة `IsHoldingBreath` هتبقى `false`.

### استهلاك النفس

```csharp
if (IsHoldingBreath)
    Breath = Mathf.Clamp01(Breath - breathDrainPerSecond * dt);
```

لو اللاعب بيحبس نفسه، بنخصم من مستوى النفس حسب معدل الاستهلاك والوقت.

### استعادة النفس

```csharp
else
    Breath = Mathf.Clamp01(Breath + breathRegenPerSecond * dt);
```

لو اللاعب مش بيحبس نفسه، النفس بيبدأ يتعوض.

استخدمنا `Clamp01` في الحالتين علشان نحافظ على القيمة بين صفر وواحد.

**مثال عملي:**

اللاعب ضغط Right Mouse Button، فالنفس يبدأ يقل.

لما يرفع إيده عن الزر، النفس يبدأ يزيد تاني.

---

## 15. UpdateIllumination() — حساب الإضاءة المحيطة

```csharp
void UpdateIllumination(float dt)
{
    _lightRefreshTimer -= dt;

    if (_lightRefreshTimer <= 0f)
    {
        _lightRefreshTimer = 5f;
        RefreshLights();
    }

    float total = 0f;
    var pos = transform.position + Vector3.up * 1.4f;

    for (int i = 0; i < _sceneLights.Length; i++)
    {
        var light = _sceneLights[i];

        if (light == null || !light.isActiveAndEnabled || light.intensity <= 0.01f)
            continue;

        float distance = Vector3.Distance(pos, light.transform.position);

        if (distance > light.range) continue;

        float falloff = 1f - Mathf.Clamp01(distance / Mathf.Max(0.01f, light.range));

        total += light.intensity * falloff * falloff;
    }

    Illumination = Mathf.Lerp(Illumination, Mathf.Clamp01(total), dt * 5f);
}
```

دي من أهم الميثودز في الكلاس؛ لأنها مسؤولة عن تقدير إذا كان اللاعب واقف في مكان مضيء ولا مظلم.

بدل ما نستخدم كاميرا إضافية لقياس الإضاءة، بنحسب تأثير مصادر الضوء القريبة باستخدام معادلة رياضية بسيطة.

### أول سطر

```csharp
_lightRefreshTimer -= dt;
```

بنقلل المؤقت الخاص بتحديث قائمة الإضاءات.

### الشرط

```csharp
if (_lightRefreshTimer <= 0f)
```

لو المؤقت وصل للصفر، يبقى لازم نحدث قائمة الإضاءات.

### إعادة ضبط المؤقت

```csharp
_lightRefreshTimer = 5f;
```

بنخلي التحديث القادم بعد 5 ثوانٍ.

### تحديث الإضاءات

```csharp
RefreshLights();
```

بتجيب مصادر الإضاءة الموجودة حاليًا في الـ Scene.

**ليه مش بنعمل RefreshLights كل Frame؟**

لأن البحث عن كل مصادر الإضاءة في الـ Scene بشكل متكرر ممكن يسبب تكلفة أداء غير ضرورية. فبدل كده بنحدث القائمة كل 5 ثوانٍ.

### متغير total

```csharp
float total = 0f;
```

ده بيجمع التأثير الكلي للإضاءات اللي بتأثر على اللاعب.

بنبدأ من صفر لأن لسه ما حسبناش أي مصدر إضاءة.

### تحديد نقطة قياس الإضاءة

```csharp
var pos = transform.position + Vector3.up * 1.4f;
```

هنا بنحدد نقطة أعلى من مكان اللاعب بمقدار 1.4 وحدة على محور Y.

- `transform.position`: مكان اللاعب.
- `Vector3.up`: اتجاه الأعلى، يعني محور Y الموجب.
- `1.4f`: ارتفاع نقطة القياس.

ليه بنعمل كده؟

علشان نحسب الإضاءة عند مستوى جسم اللاعب تقريبًا بدل ما نحسبها عند مستوى الأرض.

### المرور على مصادر الإضاءة

```csharp
for (int i = 0; i < _sceneLights.Length; i++)
```

بنستخدم `for loop` علشان نمر على كل عناصر الـ Array اللي فيها مصادر الإضاءة.

- `int i = 0`: بنبدأ من أول عنصر.
- `i < _sceneLights.Length`: نستمر طول ما رقم العنصر أقل من عدد العناصر.
- `i++`: ننتقل للعنصر التالي.

### الحصول على مصدر الإضاءة

```csharp
var light = _sceneLights[i];
```

بنجيب الـ Light Component الحالي من الـ Array.

### التحقق من صلاحية الإضاءة

```csharp
if (light == null || !light.isActiveAndEnabled || light.intensity <= 0.01f)
    continue;
```

هنا بنستبعد مصادر الإضاءة غير الصالحة أو غير المؤثرة.

- `light == null`: لو مصدر الإضاءة مش موجود.
- `!light.isActiveAndEnabled`: لو الـ Light مش Active أو Component نفسه مش Enabled.
- `light.intensity <= 0.01f`: لو شدة الإضاءة ضعيفة جدًا.

استخدمنا `||` بمعنى OR، يعني لو أي شرط من دول اتحقق، هنستبعد مصدر الإضاءة.

أما `continue` فمعناها تجاهل العنصر الحالي والانتقال للعنصر اللي بعده في الـ Loop.

### حساب المسافة

```csharp
float distance = Vector3.Distance(pos, light.transform.position);
```

بنحسب المسافة بين نقطة قياس اللاعب ومصدر الإضاءة.

`Vector3.Distance()` بتستقبل نقطتين في العالم وترجع المسافة بينهم.

### التحقق من مدى الإضاءة

```csharp
if (distance > light.range) continue;
```

لو اللاعب خارج مدى تأثير الضوء، بنتجاهل مصدر الإضاءة ده.

`light.range` بتمثل مدى الإضاءة.

### حساب Falloff

```csharp
float falloff = 1f - Mathf.Clamp01(distance / Mathf.Max(0.01f, light.range));
```

ده الجزء المسؤول عن تقليل تأثير الضوء كل ما المسافة تزيد.

خلينا نقسمه:

**أولًا:**

```csharp
Mathf.Max(0.01f, light.range)
```

بتضمن إن قيمة الـ Range مش أقل من 0.01، وده لتجنب القسمة على صفر.

**ثانيًا:**

```csharp
distance / Mathf.Max(0.01f, light.range)
```

بنحسب نسبة المسافة إلى مدى الضوء.

**ثالثًا:**

```csharp
Mathf.Clamp01(...)
```

بنحصر النسبة بين صفر وواحد.

**رابعًا:**

```csharp
1f - ...
```

بنطرح النسبة من واحد علشان نحصل على قيمة التأثير المتبقي.

النتيجة:

- كل ما اللاعب يكون قريب من الضوء، قيمة Falloff بتكون أكبر.
- كل ما يبعد، قيمة Falloff بتقل.
- عند حدود مدى الضوء، التأثير بيكون صفر تقريبًا.

### جمع تأثير الضوء

```csharp
total += light.intensity * falloff * falloff;
```

بنضيف تأثير مصدر الضوء الحالي إلى إجمالي الإضاءة.

استخدمنا `falloff * falloff` علشان تأثير الضوء يقل بشكل أسرع مع زيادة المسافة.

يعني مش مجرد تقليل خطي بسيط.

### تحديث Illumination

```csharp
Illumination = Mathf.Lerp(Illumination, Mathf.Clamp01(total), dt * 5f);
```

هنا بنحدث مستوى الإضاءة النهائي.

- `Illumination`: قيمة الإضاءة الحالية.
- `Mathf.Clamp01(total)`: قيمة الإضاءة المستهدفة بعد حصرها بين صفر وواحد.
- `dt * 5f`: سرعة الانتقال بين القيمة الحالية والقيمة المستهدفة.

`Mathf.Lerp()` بتعمل انتقال تدريجي بين قيمتين.

ليه استخدمناها؟

علشان قيمة الإضاءة ما تتغيرش بشكل مفاجئ، وده يخلي انتقال الخوف بين الظلام والنور أكثر سلاسة.

**ملحوظة تقنية:** الحساب هنا تقديري، مش قياس حقيقي لشدة الضوء اللي بتوصل للكاميرا. الكود بيجمع تأثير مصادر الإضاءة حسب شدتها والمسافة ومدى الضوء، لكنه مش بيحسب الظلال أو اتجاه الـ Spot Light أو خصائص الـ Rendering.

---

## 16. RefreshLights() — تحديث قائمة الإضاءات

```csharp
void RefreshLights()
{
    _sceneLights = Object.FindObjectsByType<Light>(FindObjectsInactive.Exclude);
}
```

الميثود دي بتبحث عن كل الـ Light Components الموجودة في الـ Scene وتحفظها داخل `_sceneLights`.

### Object.FindObjectsByType

دي Unity API بتبحث عن Components من نوع معين.

في حالتنا:

```csharp
Object.FindObjectsByType<Light>(FindObjectsInactive.Exclude);
```

- `Light`: نوع الـ Component اللي بندور عليه.
- `FindObjectsInactive.Exclude`: معناها استبعاد الـ GameObjects غير النشطة من نتائج البحث.

وبنخزن النتيجة في `_sceneLights`.

الميثود دي بتتنفذ عند بداية اللعبة، وبعد كده كل 5 ثوانٍ من خلال `UpdateIllumination()`.

---

## 17. UpdateFear() — حساب مستوى الخوف

```csharp
void UpdateFear(float dt)
{
    float lightFactor = Mathf.Clamp01(Illumination * 2.2f);
    float delta = Mathf.Lerp(fearRiseInDark, -fearFallInLight, lightFactor);

    var entity = Horror.Entity.Instance;

    if (entity != null)
    {
        float distance = Vector3.Distance(transform.position, entity.transform.position);
        float proximity = 1f - Mathf.Clamp01(distance / 22f);

        if (entity.IsChasing)
            proximity = Mathf.Max(proximity, 0.85f);

        delta += proximity * proximity * fearFromProximity;
    }

    if (IsHidden)
        delta -= 0.10f;

    Fear = Mathf.Clamp01(Fear + delta * dt);
}
```

دي أهم Method في نظام الـ Fear؛ لأنها بتجمع تأثير الإضاءة وقرب الكيان وحالة الاختباء.

### أولًا: حساب تأثير الإضاءة

```csharp
float lightFactor = Mathf.Clamp01(Illumination * 2.2f);
```

بنضرب مستوى الإضاءة في 2.2، وبعدها بنحصر الناتج بين صفر وواحد.

القيمة الناتجة بتحدد مدى تأثير الإضاءة على الخوف.

### ثانيًا: تحديد اتجاه تغير الخوف

```csharp
float delta = Mathf.Lerp(fearRiseInDark, -fearFallInLight, lightFactor);
```

بنستخدم `Mathf.Lerp()` للاختيار التدريجي بين معدلين:

- `fearRiseInDark`: معدل زيادة الخوف في الظلام.
- `-fearFallInLight`: معدل انخفاض الخوف في النور.

ليه استخدمنا علامة السالب؟

لأننا عايزين الخوف يقل في الإضاءة، مش يزيد.

كل ما `lightFactor` تزيد، قيمة `delta` تتحول تدريجيًا من زيادة الخوف إلى انخفاضه.

### ثالثًا: الوصول إلى الكيان

```csharp
var entity = Horror.Entity.Instance;
```

بنحاول نجيب النسخة الحالية من كيان الرعب عن طريق `Instance`.

ده بيعتمد على إن `Entity` عنده Singleton-like Instance متاحة.

### رابعًا: التأكد من وجود الكيان

```csharp
if (entity != null)
```

لو الكيان موجود، نبدأ نحسب تأثير قربه من اللاعب.

لو مش موجود، بنتخطى حساب المسافة.

### خامسًا: حساب المسافة

```csharp
float distance = Vector3.Distance(transform.position, entity.transform.position);
```

بنحسب المسافة بين اللاعب والكيان.

- `transform.position`: مكان اللاعب.
- `entity.transform.position`: مكان الكيان.

### سادسًا: حساب Proximity

```csharp
float proximity = 1f - Mathf.Clamp01(distance / 22f);
```

بنحسب مدى قرب الكيان من اللاعب.

استخدمنا 22 وحدة كمسافة مرجعية.

النتيجة:

- لو الكيان بعيد بمقدار 22 وحدة أو أكثر، `proximity` تساوي صفر.
- لو الكيان قريب جدًا، القيمة بتقرب من واحد.
- كل ما المسافة تقل، تأثير القرب يزيد.

### سابعًا: لو الكيان بيطارد اللاعب

```csharp
if (entity.IsChasing)
    proximity = Mathf.Max(proximity, 0.85f);
```

لو الكيان في حالة مطاردة، بنضمن إن قيمة القرب متقلش عن 0.85.

`Mathf.Max()` بترجع أكبر قيمة بين القيمتين.

يعني حتى لو الكيان بعيد نسبيًا لكنه بيطارد اللاعب، الخوف الناتج عن المطاردة هيفضل قوي.

### ثامنًا: إضافة تأثير قرب الكيان

```csharp
delta += proximity * proximity * fearFromProximity;
```

بنضيف تأثير القرب إلى معدل تغير الخوف.

استخدمنا `proximity * proximity` علشان تأثير القرب يزيد بشكل غير خطي.

يعني الاقتراب الشديد من الكيان بيكون تأثيره أكبر بوضوح.

### تاسعًا: تأثير الاختباء

```csharp
if (IsHidden)
    delta -= 0.10f;
```

لو اللاعب مختبئ، بنقلل معدل زيادة الخوف بمقدار 0.10.

الفكرة إن الاختباء يدي اللاعب إحساس بالهدوء، لكن مش معناه إن الخوف يختفي تمامًا.

### عاشرًا: تحديث الخوف النهائي

```csharp
Fear = Mathf.Clamp01(Fear + delta * dt);
```

بنحسب قيمة الخوف الجديدة:

- `Fear`: الخوف الحالي.
- `delta`: معدل التغير في الخوف.
- `dt`: الوقت اللي عدى.

وبنستخدم `Clamp01` علشان الخوف يفضل بين صفر وواحد.

**مثال عملي:**

- اللاعب في الظلام: الخوف يزيد.
- اللاعب دخل مكان مضيء: الخوف يبدأ يقل.
- الكيان قرب منه: الخوف يزيد بشكل أكبر.
- الكيان بيطارده: تأثير المطاردة يفضل قوي.
- اللاعب اختبأ: معدل الخوف يقل.

كل العوامل دي بتتجمع في نفس الحساب.

---

## 18. UpdateAudio() — التحكم في أصوات اللاعب

```csharp
void UpdateAudio()
{
    if (_heartbeat != null)
    {
        _heartbeat.volume = Mathf.Lerp(_heartbeat.volume, Mathf.Clamp01(Fear - 0.25f) * 0.85f, Time.deltaTime * 3f);
        _heartbeat.pitch = Mathf.Lerp(0.85f, 1.6f, Fear);
    }

    if (_breathing != null)
    {
        float target = IsHoldingBreath ? 0f : Mathf.Clamp01(Fear - 0.15f) * 0.5f;

        _breathing.volume = Mathf.Lerp(_breathing.volume, target, Time.deltaTime * 4f);
        _breathing.pitch = Mathf.Lerp(0.9f, 1.45f, Fear);
    }
}
```

الميثود دي مسؤولة عن ربط الحالة النفسية للاعب بالأصوات.

### أولًا: التحقق من وجود Heartbeat

```csharp
if (_heartbeat != null)
```

بنتأكد إن AudioSource موجود قبل ما نغير خصائصه.

ده بيمنع محاولة التعامل مع Reference مش موجود.

### التحكم في مستوى صوت القلب

```csharp
_heartbeat.volume = Mathf.Lerp(
    _heartbeat.volume,
    Mathf.Clamp01(Fear - 0.25f) * 0.85f,
    Time.deltaTime * 3f
);
```

بنحسب مستوى الصوت المستهدف بناءً على الخوف.

- `Fear - 0.25f`: الصوت يبدأ يزيد بعد ما الخوف يتجاوز 0.25.
- `Mathf.Clamp01()`: بيحصر القيمة بين صفر وواحد.
- `* 0.85f`: بيحدد الحد الأقصى المستهدف لمستوى الصوت عند 0.85.
- `Mathf.Lerp()`: بيخلي مستوى الصوت يتغير تدريجيًا.
- `Time.deltaTime * 3f`: سرعة الانتقال.

### التحكم في سرعة صوت القلب

```csharp
_heartbeat.pitch = Mathf.Lerp(0.85f, 1.6f, Fear);
```

الـ `pitch` بتتحكم في درجة وسرعة الصوت.

- عند Fear = 0، القيمة 0.85.
- عند Fear = 1، القيمة 1.6.

يعني كل ما الخوف يزيد، صوت ضربات القلب يبقى أسرع وأعلى في الدرجة الصوتية.

### ثانيًا: التحقق من صوت التنفس

```csharp
if (_breathing != null)
```

بنتأكد إن AudioSource الخاص بالتنفس موجود.

### تحديد مستوى الصوت المستهدف

```csharp
float target = IsHoldingBreath ? 0f : Mathf.Clamp01(Fear - 0.15f) * 0.5f;
```

هنا استخدمنا Ternary Operator.

شكله:

```csharp
condition ? valueIfTrue : valueIfFalse;
```

معناه:

- لو اللاعب بيحبس نفسه، مستوى صوت التنفس المستهدف يساوي صفر.
- لو مش بيحبس نفسه، مستوى الصوت بيتحدد بناءً على الخوف.

`Fear - 0.15f` معناها إن صوت التنفس يبدأ يزيد بعد ما الخوف يتجاوز 0.15.

`* 0.5f` بتحدد الحد الأقصى المستهدف لمستوى الصوت عند 0.5.

### تحديث مستوى صوت التنفس

```csharp
_breathing.volume = Mathf.Lerp(_breathing.volume, target, Time.deltaTime * 4f);
```

بنغير مستوى الصوت تدريجيًا للوصول إلى القيمة المستهدفة.

استخدمنا سرعة انتقال 4 بدل 3، وبالتالي صوت التنفس بيتغير بسرعة انتقال أعلى من صوت القلب.

### تحديث Pitch التنفس

```csharp
_breathing.pitch = Mathf.Lerp(0.9f, 1.45f, Fear);
```

بنغير درجة الصوت بناءً على مستوى الخوف.

كل ما الخوف يزيد، صوت التنفس يبقى أسرع وأعلى في الدرجة الصوتية.

---

## 19. ResetForNewRun() — إعادة ضبط حالة اللاعب

```csharp
public void ResetForNewRun()
{
    Stamina = 1f;
    Breath = 1f;
    Fear = 0f;
    IsHidden = false;
    _staminaCooldown = 0f;
    RefreshLights();
}
```

الميثود دي مسؤولة عن إعادة قيم اللاعب لحالتها الابتدائية عند بدء Run جديدة.

### إعادة الطاقة

```csharp
Stamina = 1f;
```

بنرجع الطاقة إلى 100%.

### إعادة النفس

```csharp
Breath = 1f;
```

بنرجع النفس إلى قيمته الكاملة.

### إعادة الخوف

```csharp
Fear = 0f;
```

بنخلي مستوى الخوف صفر.

### إلغاء الاختباء

```csharp
IsHidden = false;
```

بنضمن إن اللاعب مش محسوب على إنه مختبئ في بداية الجولة الجديدة.

### إعادة ضبط Stamina Cooldown

```csharp
_staminaCooldown = 0f;
```

بنلغي أي وقت انتظار متبقي لاستعادة الطاقة.

### تحديث الإضاءات

```csharp
RefreshLights();
```

بنعمل بحث جديد عن مصادر الإضاءة الموجودة في الـ Scene.

**ملحوظة:** الميثود مش بتعيد تعيين `Illumination` أو `IsHoldingBreath` مباشرة، لكنها بتسيب تحديثهم للـ `Update()` التالي. وكمان مش بتعيد إنشاء أو تشغيل أصوات جديدة.

---

# 20. العلاقة بين PlayerStatus وباقي Scripts

الـ `PlayerStatus` مش شغال بمعزل عن باقي المشروع؛ هو جزء من نظام متكامل.

### PlayerController

الـ `PlayerController` بيستخدم:

- `Stamina`: علشان يعرف الطاقة المتاحة للجري.
- `TrySpendStamina()`: علشان يحاول يستهلك الطاقة أثناء Sprint.
- `IsHoldingBreath`: علشان يقلل قيمة الـ Noise اللي بيصدرها اللاعب أثناء حبس النفس.

### PlayerInput

الـ `PlayerStatus` بيقرأ:

```csharp
PlayerInput.HoldBreathHeld
```

علشان يعرف إذا كان اللاعب ضاغط زر حبس النفس ولا لأ.

### Entity

الـ `PlayerStatus` بيقرأ:

```csharp
Horror.Entity.Instance
```

علشان يجيب الكيان ويحسب المسافة بينه وبين اللاعب.

كمان بيقرأ:

```csharp
entity.IsChasing
```

علشان يعرف إذا كان الكيان بيطارد اللاعب ويزود تأثير الخوف.

### ProceduralAudio

بيستخدم:

```csharp
ProceduralAudio.Heartbeat
ProceduralAudio.Breath
```

علشان يجيب ملفات الصوت الخاصة بضربات القلب والتنفس.

### HidingSpot

حالة الاختباء ممثلة في:

```csharp
IsHidden
```

وأي Script مسؤول عن الاختباء يقدر يغير القيمة دي. لازم نراجع كود `HidingSpot` للتأكد من مكان وطريقة تحديثها الفعلية.

---

# 21. Important Technical Notes

في شوية نقاط مهمة لازم تكون فاهمها كويس:

### 1. الفرق بين Field وProperty

الـ Fields زي:

```csharp
float _staminaCooldown;
```

بتخزن البيانات الداخلية.

أما الـ Properties زي:

```csharp
public float Stamina { get; private set; }
```

فبتوفر طريقة منظمة لقراءة البيانات والتحكم في مين يقدر يعدلها.

### 2. ليه استخدمنا Time.deltaTime؟

علشان استهلاك واستعادة الطاقة والنفس والخوف يعتمدوا على الوقت الحقيقي، مش عدد الـ Frames.

### 3. ليه استخدمنا Mathf.Clamp01؟

علشان نحصر قيم الـ Meters بين 0 و1.

### 4. ليه استخدمنا Mathf.Lerp؟

علشان نعمل انتقال تدريجي بدل التغيير المفاجئ، سواء في الإضاءة أو مستوى الصوت.

### 5. هل Illumination قياس حقيقي للإضاءة؟

لا. ده تقدير رياضي مبسط بيعتمد على المسافة وشدة الإضاءة والـ Range.

مش بيحسب الظلال أو اتجاه الضوء أو تأثيرات الـ Rendering.

### 6. هل Fear ممكن يقتل اللاعب؟

لا. الـ Fear مجرد مقياس ضغط نفسي، ومش بيعمل Damage أو يقتل اللاعب مباشرة.

### 7. هل اللاعب يقدر يستمر في حبس نفسه بعد ما النفس يخلص؟

لا. لأن `IsHoldingBreath` مش هتبقى True لما `Breath` توصل للصفر.

### 8. هل مصادر الإضاءة بتتحدث كل Frame؟

لا. بيتم تحديث القائمة كل 5 ثوانٍ، بالإضافة إلى التحديث عند بداية التشغيل وإعادة الجولة.

### 9. هل ResetForNewRun بيعيد كل شيء حرفيًا؟

لا. هو بيرجع الـ Stamina والـ Breath والـ Fear وحالة الاختباء والـ Cooldown، وبيحدث قائمة الإضاءات. لكنه لا يعيد تعيين كل المتغيرات الداخلية الأخرى بشكل مباشر.

### 10. ملاحظة عن حساب Stamina

`TrySpendStamina()` بتتحقق من الطاقة قبل الخصم، لكن ممكن آخر عملية استهلاك تخلي الطاقة توصل للصفر وترجع `true`، لأن التحقق حصل قبل الخصم. المحاولة التالية هي اللي هترجع `false`.

---

# 22. Viva Questions — أسئلة المناقشة المتوقعة

**Q1: What is the main responsibility of PlayerStatus?**

هو المسؤول عن إدارة حالة اللاعب، زي الطاقة والنفس والخوف والإضاءة المحيطة، وكمان التحكم في أصوات القلب والتنفس.

**Q2: Why does PlayerStatus inherit from MonoBehaviour?**

علشان نقدر نضيفه كـ Component على GameObject ويستخدم Unity Lifecycle Methods زي Start وUpdate.

**Q3: What is the difference between get and private set?**

`get` بتسمح بقراءة القيمة، و`private set` بتخلي تعديلها مقتصر على نفس الكلاس.

**Q4: Why do we use Time.deltaTime?**

علشان الحسابات تعتمد على الوقت وتفضل متقاربة بغض النظر عن Frame Rate.

**Q5: What happens when stamina reaches zero?**

`TrySpendStamina()` بترجع false، وبالتالي الـ PlayerController يقدر يوقف الـ Sprint.

**Q6: What happens when the player holds their breath?**

مستوى النفس بيقل تدريجيًا، وصوت التنفس بيتم خفضه للصفر.

**Q7: How does the game calculate illumination?**

بتجمع تأثير مصادر الإضاءة القريبة بناءً على الـ Intensity والمسافة والـ Range، وبعد كده بتحصر النتيجة بين صفر وواحد.

**Q8: Why do we use Mathf.Lerp?**

علشان نعمل انتقال تدريجي بين قيمتين، ونتجنب التغييرات المفاجئة في الإضاءة والصوت.

**Q9: What increases the player's fear?**

الظلام واقتراب الكيان، وكمان حالة المطاردة بتزود تأثير الخوف.

**Q10: What happens when the player hides?**

معدل زيادة الخوف بيقل بمقدار 0.10، لكن الاختباء مش بيمسح الخوف بالكامل.

**Q11: Why is Fear not considered a health bar?**

لأنها بتعبر عن الضغط النفسي ومش بتسبب موت اللاعب بشكل مباشر.

**Q12: Why do we refresh the scene lights every five seconds?**

علشان نحدث قائمة مصادر الإضاءة لو حصل تغيير في الـ Scene، من غير ما نعمل بحث مكلف كل Frame.

**Q13: What is the purpose of AudioSource.loop?**

بيخلي الصوت يتكرر باستمرار بدل ما يقف بعد انتهاء ملف الصوت.

**Q14: What does AudioSource.spatialBlend = 0 mean?**

معناه إن الصوت 2D، ومش بيتأثر بمكان مصدر الصوت بالنسبة للاعب.

**Q15: What is the purpose of ResetForNewRun()?**

بترجع أهم قيم حالة اللاعب إلى القيم الابتدائية علشان يبدأ جولة جديدة بحالة سليمة.

---

# 23. Final Summary

`PlayerStatus` هو المسؤول عن إدارة الحالة النفسية والبدنية للاعب في Hollowmere.

بيتحكم في:

- استهلاك واستعادة Stamina.
- استهلاك واستعادة Breath.
- حساب Illumination المحيطة باللاعب.
- حساب Fear بناءً على الظلام وقرب الكيان والاختباء.
- التحكم في Heartbeat وBreathing حسب حالة اللاعب.
- إعادة ضبط حالة اللاعب عند بداية Run جديدة.

**الفكرة الأساسية:** الكلاس ده بيربط بين حالة اللاعب والبيئة المحيطة بيه، وبيخلي أجواء الرعب تتفاعل مع تصرفات اللاعب ومكانه بدل ما تكون مجرد مؤثرات صوتية وبصرية ثابتة.
