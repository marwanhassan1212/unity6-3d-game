# Flashlight System – Hollowmere

## 1. Overview – نظرة عامة

نظام الـ Flashlight من الأنظمة الأساسية في لعبة Hollowmere، وهي لعبة رعب من منظور الشخص الأول (First-Person Horror Game).

الكشاف مش مجرد وسيلة للإضاءة، لكنه مورد أساسي داخل اللعبة؛ لأن البطارية محدودة، واللاعب لازم يفكر إمتى يستخدم الكشاف وإمتى يوفر الطاقة.

### أهم وظائف النظام

- تشغيل وإطفاء الكشاف.
- استهلاك البطارية أثناء تشغيل الكشاف فقط.
- إطفاء الكشاف تلقائيًا عند نفاد البطارية.
- تقطيع الإضاءة تدريجيًا لما البطارية تقل عن 25%.
- تقليل شدة ومدى الإضاءة مع انخفاض البطارية.
- تحريك الكشاف مع حركة الكاميرا.
- تشغيل صوت عند تشغيل أو إطفاء الكشاف.
- إضافة شحن للبطارية عند جمع بطاريات جديدة.
- إعادة ضبط الكشاف عند بداية محاولة جديدة.

---

## 2. Code Structure – هيكل الكود

الكلاس موجود داخل:

```csharp
namespace Hollowmere.Player
```

وبيستخدم المكتبات التالية:

```csharp
using Hollowmere.Gen;
using UnityEngine;
```

### UnityEngine

دي المكتبة الأساسية في Unity، ومنها بنستخدم:

- MonoBehaviour
- GameObject
- Transform
- Light
- AudioSource
- Mathf
- Random
- Time

### Hollowmere.Gen

دي Namespace خاصة بالمشروع، والكود بيستخدم منها:

```csharp
ProceduralAudio.Click
```

وده الصوت اللي بيتم تشغيله عند تغيير حالة الكشاف.

---

## 3. Class Declaration – تعريف الكلاس

```csharp
public class Flashlight : MonoBehaviour
{
```

- `public`: يسمح باستخدام الكلاس من أماكن أخرى.
- `class`: بنستخدمها لتعريف Class جديد.
- `Flashlight`: اسم الكلاس.
- `MonoBehaviour`: الكلاس بيرث منها عشان نقدر نربطه بـ GameObject داخل Unity ونستخدم دوال دورة حياة Unity زي Awake وUpdate وOnDestroy.

بالمصري:

إحنا بنعمل Class اسمه Flashlight، وخليناه يرث من MonoBehaviour عشان Unity تقدر تتعامل معاه كـ Component ونقدر نركبه على GameObject.

---

## 4. Singleton Pattern

```csharp
public static Flashlight Instance { get; private set; }
```

دي Property اسمها Instance.

شرح أجزائها:

| الجزء | الوظيفة |
|---|---|
| public | يمكن الوصول للـ Property من Classes أخرى |
| static | تابعة للكلاس نفسه |
| Flashlight | نوع البيانات |
| Instance | اسم الـ Property |
| private set | التعديل عليها مسموح من داخل الكلاس فقط |

الهدف منها توفير نقطة وصول مركزية لنسخة الكشاف.

مثال:

```csharp
float currentBattery = Flashlight.Instance.Battery;
```

هنا بنقدر نقرأ مستوى البطارية من نسخة الكشاف المسجلة في Instance.

الأسلوب ده اسمه Singleton Pattern.

**ملحوظة:** وجود Instance وحده مش ضمان إن فيه نسخة واحدة فقط من الكشاف. الكود الحالي بيسجل النسخة الحالية، لكن مش بيمنع إنشاء نسخ إضافية.

---

## 5. Battery Settings – إعدادات البطارية

```csharp
[Header("Battery")]
public float drainPerSecond = 0.0125f;
public float lowBatteryThreshold = 0.25f;
```

### Header

```csharp
[Header("Battery")]
```

دي Attribute في Unity بتضيف عنوان داخل Inspector لتنظيم المتغيرات.

### drainPerSecond

```csharp
public float drainPerSecond = 0.0125f;
```

ده معدل استهلاك البطارية في الثانية.

- `float`: نوع بيانات للأرقام العشرية.
- `drainPerSecond`: اسم المتغير.
- `0.0125f`: قيمة الاستهلاك في الثانية.

البطارية بتبدأ بقيمة 1، وبتفقد 0.0125 كل ثانية أثناء تشغيل الكشاف.

حساب مدة التشغيل المستمر:

```text
1 / 0.0125 = 80 seconds
```

يعني البطارية تكفي حوالي 80 ثانية من الإضاءة المستمرة.

### lowBatteryThreshold

```csharp
public float lowBatteryThreshold = 0.25f;
```

ده الحد الأدنى اللي عنده يبدأ تأثير ضعف البطارية.

القيمة 0.25 معناها 25%.

لما البطارية تقل عن 25%، الكشاف يبدأ يعمل Flickering.

---

## 6. Beam Settings – إعدادات شعاع الضوء

```csharp
[Header("Beam")]
public float spotAngle = 55f;
public float range = 26f;
public float intensity = 3.2f;
```

المتغيرات دي مسؤولة عن إعدادات شعاع الضوء.

| Variable | Function | Value |
|---|---|---:|
| spotAngle | زاوية انتشار الضوء | 55 |
| range | مدى وصول الضوء | 26 |
| intensity | شدة الإضاءة | 3.2 |

### spotAngle

بتحدد زاوية انتشار شعاع الـ Spot Light.

كل ما الزاوية تكبر، مساحة انتشار الضوء تبقى أوسع.

### range

بتحدد أقصى مدى لوصول الضوء.

### intensity

بتحدد قوة الإضاءة.

كل ما القيمة تزيد، الإضاءة تبقى أقوى.

---

## 7. Battery and Flashlight State

```csharp
public float Battery { get; private set; } = 1f;
public bool IsOn { get; private set; }
```

### Battery

دي Property بتخزن مستوى البطارية.

- `public`: باقي الكلاسات تقدر تقرأ القيمة.
- `float`: القيمة رقم عشري.
- `private set`: باقي الكلاسات مش مسموح لها تغير القيمة مباشرة.
- `= 1f`: البطارية تبدأ ممتلئة بنسبة 100%.

مثال قراءة البطارية:

```csharp
float currentBattery = Flashlight.Instance.Battery;
```

لكن مش مسموح لكلاس خارجي يعمل:

```csharp
Flashlight.Instance.Battery = 0.5f;
```

لأن الـ Setter خاص بالكلاس نفسه.

### IsOn

```csharp
public bool IsOn { get; private set; }
```

دي Property بتحدد حالة الكشاف.

- `true`: الكشاف شغال.
- `false`: الكشاف مطفي.

القيمة الافتراضية للـ bool هي false، وبالتالي الكشاف بيبدأ مطفي.

---

## 8. Private Fields – المتغيرات الداخلية

```csharp
Light _light;
AudioSource _click;
float _flickerTimer;
float _swayX, _swayY;
Transform _followTarget;
```

المتغيرات دي بتستخدم داخليًا داخل الكلاس.

| Variable | Description |
|---|---|
| _light | بيحتفظ بمرجع للـ Light Component |
| _click | بيحتفظ بمرجع للـ AudioSource |
| _flickerTimer | مسؤول عن توقيت تقطيع الإضاءة |
| _swayX | مسؤول عن حركة الكشاف في اتجاه X |
| _swayY | مسؤول عن حركة الكشاف في اتجاه Y |
| _followTarget | بيحتفظ بالـ Transform اللي الكشاف بيتبعه |

الشرطة السفلية `_` في بداية الاسم أسلوب تسمية شائع للمتغيرات الداخلية، وليست قاعدة إجبارية في C#.

---

## 9. Attach Method – إنشاء الكشاف وربطه بالكاميرا

```csharp
public static Flashlight Attach(PlayerController player)
{
    var go = new GameObject("Flashlight");
    go.transform.SetParent(player.Cam.transform, false);

    var flashlight = go.AddComponent<Flashlight>();
    flashlight._followTarget = player.Cam.transform;
    return flashlight;
}
```

الدالة دي مسؤولة عن إنشاء GameObject جديد للكشاف وربطه بكاميرا اللاعب.

### Method Declaration

```csharp
public static Flashlight Attach(PlayerController player)
```

- `public`: يمكن استدعاء الدالة من Classes أخرى.
- `static`: يمكن استدعاؤها من اسم الكلاس مباشرة.
- `Flashlight`: نوع القيمة اللي الدالة بترجعها.
- `Attach`: اسم الدالة.
- `PlayerController player`: الدالة بتستقبل اللاعب عشان تقدر توصل للكاميرا بتاعته.

### إنشاء GameObject

```csharp
var go = new GameObject("Flashlight");
```

بننشئ GameObject جديد اسمه Flashlight.

كلمة `var` بتخلي C# تستنتج نوع المتغير تلقائيًا، وهنا نوعه GameObject.

### ربط الكشاف بالكاميرا

```csharp
go.transform.SetParent(player.Cam.transform, false);
```

بنخلي الكاميرا هي Parent للكشاف.

ده معناه إن الكشاف هيتبع حركة الكاميرا.

شرح الأجزاء:

- `go.transform`: الـ Transform الخاص بالكشاف.
- `SetParent`: بتحدد العنصر الأب.
- `player.Cam.transform`: الـ Transform الخاص بكاميرا اللاعب.
- `false`: معناها عدم الحفاظ على World Position وWorld Rotation الحاليين عند تغيير الـ Parent، واستخدام Local Transform بالنسبة للأب.

### إضافة Script

```csharp
var flashlight = go.AddComponent<Flashlight>();
```

بنضيف Component من نوع Flashlight على GameObject اللي أنشأناه.

`AddComponent` هي Method من Unity بتضيف Component إلى GameObject.

### تخزين الكاميرا

```csharp
flashlight._followTarget = player.Cam.transform;
```

بنخزن Transform الكاميرا داخل `_followTarget` عشان نستخدمه بعد كده في حركة الكشاف.

### إرجاع الكشاف

```csharp
return flashlight;
```

بنرجع النسخة اللي اتعملت من الكشاف.

**الخلاصة:** Attach بتنشيء GameObject للكشاف، وتربطه بالكاميرا، وتضيف عليه Flashlight Component، وترجع النسخة الجديدة.

---

## 10. Awake Method – تهيئة الكشاف

```csharp
void Awake()
{
    Instance = this;

    _light = gameObject.AddComponent<Light>();
    _light.type = LightType.Spot;
    _light.spotAngle = spotAngle;
    _light.innerSpotAngle = spotAngle * 0.45f;
    _light.range = range;
    _light.intensity = 0f;
    _light.color = new Color(0.96f, 0.95f, 0.86f);
    _light.shadows = LightShadows.Hard;
    _light.shadowStrength = 0.9f;
    _light.enabled = false;

    _click = gameObject.AddComponent<AudioSource>();
    _click.spatialBlend = 0f;
    _click.playOnAwake = false;
    _click.volume = 0.5f;
}
```

### يعني إيه Awake؟

Awake واحدة من Unity Lifecycle Methods.

Unity بتستدعيها عند تهيئة الـ Component، قبل Start وقبل أول Update.

في الكود ده بنستخدمها لتجهيز الإضاءة والصوت.

### تسجيل Instance

```csharp
Instance = this;
```

بنخزن النسخة الحالية في Instance.

`this` معناها الـ Object الحالي اللي الكود شغال جواه.

### إضافة Light Component

```csharp
_light = gameObject.AddComponent<Light>();
```

بنضيف Component اسمه Light على نفس GameObject بتاع الكشاف.

### تحديد نوع الإضاءة

```csharp
_light.type = LightType.Spot;
```

بنحدد نوع الإضاءة إنه Spot Light، وده بيطلع الضوء في شكل مخروط زي الكشاف.

### تحديد زاوية الانتشار

```csharp
_light.spotAngle = spotAngle;
```

بنحدد زاوية انتشار الضوء، وقيمتها 55 درجة.

### تحديد الزاوية الداخلية

```csharp
_light.innerSpotAngle = spotAngle * 0.45f;
```

بنحدد زاوية الجزء الداخلي من مخروط الضوء.

الحساب:

```text
55 × 0.45 = 24.75 degrees
```

### تحديد مدى الضوء

```csharp
_light.range = range;
```

بنحدد مدى الضوء بقيمة 26.

### تحديد شدة الضوء

```csharp
_light.intensity = 0f;
```

بنبدأ شدة الإضاءة بصفر.

### تحديد لون الضوء

```csharp
_light.color = new Color(0.96f, 0.95f, 0.86f);
```

بنحدد لون الإضاءة باستخدام قيم RGB.

اللون الناتج قريب من الأبيض الدافئ.

### تفعيل الظلال

```csharp
_light.shadows = LightShadows.Hard;
```

بنحدد إن الضوء يستخدم Hard Shadows.

### قوة الظلال

```csharp
_light.shadowStrength = 0.9f;
```

بنحدد قوة الظلال بقيمة 0.9.

### تعطيل الضوء في البداية

```csharp
_light.enabled = false;
```

بنخلي الـ Light Component متعطل في بداية التشغيل.

### إضافة AudioSource

```csharp
_click = gameObject.AddComponent<AudioSource>();
```

بنضيف AudioSource لتشغيل صوت الكليك.

### إعداد الصوت

```csharp
_click.spatialBlend = 0f;
```

القيمة صفر معناها إن الصوت 2D.

القيمة 1 معناها إن الصوت 3D.

```csharp
_click.playOnAwake = false;
```

معناها إن الصوت مش هيشتغل تلقائيًا عند بداية التشغيل.

```csharp
_click.volume = 0.5f;
```

بنحدد مستوى الصوت بـ 50%.

**الخلاصة:** Awake مسؤولة عن تجهيز الكشاف والإضاءة والصوت وتسجيل Instance.

---

## 11. OnDestroy Method – تنظيف Instance

```csharp
void OnDestroy()
{
    if (Instance == this) Instance = null;
}
```

دي Method من Unity Lifecycle وبتتنفذ لما الـ Component أو الـ GameObject يتدمر.

### الشرط

```csharp
if (Instance == this)
```

بنتأكد إن النسخة المسجلة في Instance هي نفس النسخة الحالية.

### مسح المرجع

```csharp
Instance = null;
```

بنفضي Instance عشان باقي الكلاسات متحاولش تستخدم مرجع لنسخة تم تدميرها.

---

## 12. Update Method – تحديث الكشاف باستمرار

```csharp
void Update()
{
    if (PlayerInput.FlashlightPressed) Toggle();

    if (IsOn)
    {
        Battery = Mathf.Clamp01(Battery - drainPerSecond * Time.deltaTime);
        if (Battery <= 0f) SetOn(false);
    }

    UpdateBeam();
    UpdateSway();
}
```

### يعني إيه Update؟

Unity بتنفذ Update مرة في كل Frame أثناء تشغيل الـ Component.

يعني الدالة دي مسؤولة عن متابعة الكشاف باستمرار.

### قراءة زر الكشاف

```csharp
if (PlayerInput.FlashlightPressed) Toggle();
```

بنفحص هل اللاعب ضغط زر الكشاف.

لو ضغط، بنستدعي Toggle لتغيير حالة الكشاف.

لازم نراجع PlayerInput عشان نعرف الزر المستخدم وطريقة تحديد FlashlightPressed.

### استهلاك البطارية

```csharp
if (IsOn)
{
    Battery = Mathf.Clamp01(Battery - drainPerSecond * Time.deltaTime);
}
```

لو الكشاف شغال، البطارية تبدأ تقل.

المعادلة:

```text
Battery - drainPerSecond × Time.deltaTime
```

- Battery: مستوى البطارية الحالي.
- drainPerSecond: معدل الاستهلاك في الثانية.
- Time.deltaTime: الوقت اللي مر بين آخر Frame والـ Frame الحالي.
- Mathf.Clamp01: بتحصر القيمة بين صفر وواحد.

### ليه Time.deltaTime؟

عشان استهلاك البطارية يعتمد على الوقت مش عدد الـ Frames.

بالتالي معدل الاستهلاك يفضل تقريبًا ثابت حتى لو الـ FPS اختلف.

مثال:

```text
0.0125 × 0.02 = 0.00025
```

في المثال ده البطارية هتقل بمقدار 0.00025 في الـ Frame الحالي.

### إطفاء الكشاف عند نفاد البطارية

```csharp
if (Battery <= 0f) SetOn(false);
```

لو البطارية وصلت للصفر، بنطفي الكشاف.

### تحديث الإضاءة والحركة

```csharp
UpdateBeam();
UpdateSway();
```

بنستدعي دالتين:

- UpdateBeam: مسؤولة عن شدة الضوء ومداه وتقطيعه.
- UpdateSway: مسؤولة عن حركة الكشاف مع حركة الكاميرا.

---

## 13. Toggle and SetOn – تشغيل وإطفاء الكشاف

### Toggle

```csharp
public void Toggle() => SetOn(!IsOn && Battery > 0f);
```

دي طريقة مختصرة لكتابة Method بتنّفذ تعبير واحد.

العلامة `=>` هنا اسمها Expression-bodied member.

التعبير:

```csharp
!IsOn && Battery > 0f
```

- `!IsOn`: عكس حالة الكشاف الحالية.
- `&&`: معناها AND، لازم الشرطين يكونوا صح.
- `Battery > 0f`: لازم البطارية تكون أكبر من صفر.

أمثلة:

| Current State | Battery | Result |
|---|---:|---|
| Off | 100% | Turns On |
| On | 100% | Turns Off |
| Off | 0% | Remains Off |

### SetOn

```csharp
public void SetOn(bool on)
{
    if (on == IsOn) return;
    IsOn = on && Battery > 0f;

    _light.enabled = IsOn;
    if (_click != null) _click.PlayOneShot(ProceduralAudio.Click);
}
```

دي Method مسؤولة عن تغيير حالة الكشاف.

### منع تكرار نفس الحالة

```csharp
if (on == IsOn) return;
```

لو الحالة المطلوبة هي نفس الحالة الحالية، بنخرج من الدالة بدون تنفيذ باقي الأوامر.

### تحديد حالة الكشاف

```csharp
IsOn = on && Battery > 0f;
```

الكشاف مش هيشتغل إلا لو:

1. المطلوب تشغيله.
2. البطارية أكبر من صفر.

### تشغيل أو إيقاف الضوء

```csharp
_light.enabled = IsOn;
```

بنربط حالة Light Component بحالة الكشاف.

### تشغيل صوت الكليك

```csharp
if (_click != null) _click.PlayOneShot(ProceduralAudio.Click);
```

بنتأكد إن AudioSource موجود، وبعدها
