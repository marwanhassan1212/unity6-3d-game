# FlickerLight.cs — شرح السكريبت

## 1. وظيفة السكريبت

السكريبت `FlickerLight` مسؤول عن التحكم في إضاءة المصابيح داخل لعبة Hollowmere، بحيث تظهر بشكل واقعي ومناسب لأجواء الرعب.

بدل ما الإضاءة تفضل ثابتة أو تومض بنمط منتظم زي `Sine Wave`، السكريبت بيستخدم `Perlin Noise` عشان ينتج تغيرات غير منتظمة في شدة الإضاءة.

كمان بيدعم نوعين من الإضاءة:
- **Normal Light:** إضاءة بتتغير بشكل بسيط ومستمر.
- **Broken Light:** إضاءة أغلب الوقت مطفية، وبتشتغل فجأة على هيئة ومضات قصيرة وغير منتظمة.

## 2. شرح الكود

### Class Attributes

```csharp
[RequireComponent(typeof(Light))]
public class FlickerLight : MonoBehaviour
```

- `RequireComponent`: بيضمن إن أي GameObject عليه السكريبت ده يكون عليه Component من نوع `Light`.
- `MonoBehaviour`: بيسمح للسكريبت باستخدام Unity Lifecycle Methods زي `Awake` و`Update`.

### Variables

```csharp
Light _light;
float _baseIntensity = 1f;
float _phase;
bool _broken;
float _nextStutter;
```

- `_light`: مرجع للـ Light Component اللي السكريبت بيتحكم فيه.
- `_baseIntensity`: شدة الإضاءة الأساسية قبل تطبيق تأثير الـ Flickering.
- `_phase`: قيمة إضافية للوقت، بتساعد إن كل لمبة يكون ليها نمط مختلف في الوميض.
- `_broken`: بتحدد إذا كانت اللمبة عادية أو معطلة.
- `_nextStutter`: الوقت اللي عنده اللمبة المعطلة هتبدأ الومضة التالية.

### Awake()

```csharp
void Awake()
{
    _light = GetComponent<Light>();
    if (_baseIntensity <= 0f) _baseIntensity = _light.intensity;
}
```

الدالة دي بتتنفذ لما الـ Component يبدأ يشتغل.

1. `GetComponent<Light>()`: بتحصل على الـ Light Component الموجود على نفس الـ GameObject.
2. بنخزن المرجع في `_light` عشان نقدر نتحكم في الإضاءة بعد كده.
3. بنتأكد إن `_baseIntensity` أكبر من صفر، ولو مش كده بناخد شدة الإضاءة الحالية من الـ Light.

ملحوظة: في الكود الحالي `_baseIntensity` قيمتها الافتراضية `1f`، وبالتالي الشرط الأخير مش هيتحقق إلا لو القيمة اتغيرت لصفر أو قيمة سالبة قبل تنفيذه.

### Configure()

```csharp
public void Configure(float baseIntensity, float phase, bool broken)
{
    _baseIntensity = baseIntensity;
    _phase = phase;
    _broken = broken;
    if (_light != null) _light.intensity = baseIntensity;
}
```

دي دالة عامة `Public Method` بتسمح لسكريبت تاني يحدد إعدادات اللمبة.

بتستقبل 3 Parameters:

- `baseIntensity`: شدة الإضاءة الأساسية.
- `phase`: اختلاف التوقيت بين اللمبات.
- `broken`: هل اللمبة معطلة ولا لأ.

بعد كده بتحفظ القيم، وبتضبط شدة الإضاءة لو مرجع الـ Light موجود.

### Update()

```csharp
void Update()
{
    if (_light == null) return;
    float t = Time.time + _phase;
```

`Update()` بتتنفذ كل Frame.

أول حاجة بنتأكد إن `_light` مش `null`، ولو مش موجود بنخرج من الدالة باستخدام `return`.

بعد كده:

- `Time.time`: الوقت اللي عدى من بداية تشغيل اللعبة.
- `_phase`: قيمة إضافية بتغير توقيت تأثير الوميض.

وبنجمعهم في `t` عشان نستخدمه في حساب حركة الإضاءة.

### أولًا: Broken Light

```csharp
if (_broken)
{
    if (t > _nextStutter)
    {
        _nextStutter = t + Random.Range(0.4f, 4.5f);
        _light.intensity = _baseIntensity * Random.Range(0.8f, 1.6f);
    }
    else
    {
        _light.intensity = Mathf.Lerp(
            _light.intensity,
            _baseIntensity * 0.04f,
            Time.deltaTime * 14f
        );
    }
    return;
}
```

الجزء ده مسؤول عن اللمبات المعطلة.

**لو وقت الومضة التالية وصل:**

- `Random.Range(0.4f, 4.5f)`: بيحدد فترة عشوائية قبل الومضة التالية.
- `Random.Range(0.8f, 1.6f)`: بيحدد شدة الومضة بشكل عشوائي.
- بنضرب النتيجة في `_baseIntensity` عشان نحافظ على شدة الإضاءة الأساسية كمرجع.

**لو لسه وقت الومضة موصلش:**

بنستخدم `Mathf.Lerp` لتقليل شدة الإضاءة تدريجيًا لحد 4% من شدتها الأساسية.

`Lerp` معناها Linear Interpolation، وبتعمل انتقال تدريجي بين قيمتين بدل التغيير المفاجئ.

أما `Time.deltaTime * 14f` فبيحدد سرعة الانتقال، وبيخلي التأثير مرتبط بالوقت بدل عدد الـ Frames.

وفي النهاية `return` بتمنع تنفيذ كود الإضاءة العادية على اللمبة المعطلة.

### ثانيًا: Normal Light

```csharp
float slow = Mathf.PerlinNoise(t * 0.7f, 0f);
float fast = Mathf.PerlinNoise(t * 11f, 3.3f);
```

هنا بنستخدم `Mathf.PerlinNoise` لإنتاج قيم Noise سلسة بتتغير مع الوقت.

- `slow`: تغير بطيء في الإضاءة.
- `fast`: تغير أسرع بيدي إحساس بالتذبذب البسيط.

استخدام قيم مختلفة للسرعة والإحداثيات بيخلي النمط الناتج أقل انتظامًا.

بعد كده:

```csharp
float amount = Mathf.Lerp(
    0.86f,
    1.06f,
    slow * 0.65f + fast * 0.35f
);
```

بنمزج تأثير الـ Noise البطيء والسريع:

- `slow * 0.65f`: بيدي 65% من التأثير للـ Noise البطيء.
- `fast * 0.35f`: بيدي 35% من التأثير للـ Noise السريع.

بعد كده `Mathf.Lerp` بتحول النتيجة لمعامل شدة إضاءة بين `0.86` و`1.06`.

يعني الإضاءة بتتغير تقريبًا بين 86% و106% من شدتها الأساسية.

```csharp
_light.intensity = _baseIntensity * amount;
```

السطر الأخير بيطبق معامل التغيير على شدة الإضاءة الأساسية.

وبكده اللمبة بتفضل منورة، لكن شدتها بتتغير بشكل بسيط وغير منتظم.

## 3. أهم المفاهيم المستخدمة

| المفهوم | وظيفته |
|---|---|
| `GetComponent` | الوصول إلى Light Component |
| `Time.time` | الوقت منذ بداية تشغيل اللعبة |
| `Time.deltaTime` | الوقت بين آخر Frame والـ Frame الحالي |
| `Random.Range` | توليد قيمة عشوائية داخل نطاق محدد |
| `Mathf.Lerp` | الانتقال التدريجي بين قيمتين |
| `Mathf.PerlinNoise` | توليد Noise سلس ومتغير |
| `Light.intensity` | التحكم في شدة الإضاءة |
| `return` | إنهاء تنفيذ الدالة الحالية |

## 4. علاقة السكريبت بباقي المشروع

السكريبت بيتكامل مع `LevelGenerator`، لأن نظام توليد المستوى بيقدر ينشئ مصابيح ويضيف لها `FlickerLight`، وبعدها يحدد إعداداتها باستخدام `Configure()`.

وبالتالي `LevelGenerator` مسؤول عن إنشاء المصابيح وتحديد خصائصها، بينما `FlickerLight` مسؤول عن التأثير البصري المتغير أثناء اللعب.

## 5. أسئلة متوقعة في المناقشة (Viva Questions)

**س: What is the main purpose of FlickerLight?**

ج: التحكم في شدة الإضاءة لإنتاج تأثير Flickering واقعي يناسب أجواء الرعب في اللعبة.

**س: Why did you use Perlin Noise instead of a Sine Wave?**

ج: لأن `Perlin Noise` بيوفر تغيرات سلسة وغير منتظمة، بينما `Sine Wave` بيكرر نفس نمط الحركة بشكل دوري.

**س: What is the difference between Normal and Broken Lights?**

ج: الـ Normal Light بتتغير شدتها بشكل بسيط ومستمر، أما الـ Broken Light فبتفضل أغلب الوقت شبه مطفية وبتشتغل في ومضات عشوائية.

**س: What is the purpose of Configure()?**

ج: بتسمح للأنظمة الأخرى بتحديد شدة الإضاءة الأساسية، والـ Phase، وهل اللمبة معطلة أم لا.

**س: Why did you use Time.deltaTime?**

ج: عشان حركة الإضاءة التدريجية تعتمد على الوقت، مش على عدد الـ Frames، وبالتالي تكون أكثر ثباتًا مع اختلاف أداء الأجهزة.

**س: What does Mathf.Lerp do?**

ج: بتعمل انتقال تدريجي بين قيمتين، وده بيمنع التغيير المفاجئ في شدة الإضاءة أثناء خفوت اللمبة.

**س: What is Perlin Noise?**

ج: خوارزمية بتنتج قيم Noise سلسة ومترابطة، وبتستخدم في الألعاب لإنشاء تأثيرات طبيعية زي حركة السحب أو تغير الإضاءة.

## الخلاصة

`FlickerLight` هو نظام مسؤول عن التأثير البصري للإضاءة داخل Hollowmere. بيدعم الإضاءة الطبيعية المتذبذبة والإضاءة المعطلة اللي بتومض بشكل عشوائي، وده بيساعد في بناء أجواء رعب أكثر واقعية بدل الاعتماد على إضاءة ثابتة.
