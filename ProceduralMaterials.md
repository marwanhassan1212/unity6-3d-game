# ProceduralMaterials.cs — شرح السكريبت

## 1. وظيفة السكريبت

السكريبت `ProceduralMaterials` مسؤول عن إنشاء كل الـ Materials المستخدمة في لعبة Hollowmere عن طريق الكود بدل الاعتماد على ملفات Textures وMaterials مستوردة من برامج خارجية.

بيستخدم `Standard Shader` مع `Perlin Noise` لإنشاء خامات مختلفة زي:
- Concrete: الحوائط الخرسانية.
- Floor: الأرضيات.
- Ceiling: الأسقف.
- RustMetal: المعادن الصدئة.
- Locker: الخزائن المعدنية.

كمان بيوفر إنشاء خامات مضيئة `Emissive Materials` وخامات بألوان وإعدادات بسيطة `Flat Materials`.

ومن أهم مميزاته إنه بيستخدم `Cache` عشان يعيد استخدام الخامات بدل إنشاء نسخ جديدة كل مرة.

## 2. شرح الكود

### Using Statements

```csharp
using System.Collections.Generic;
using UnityEngine;
```

- `System.Collections.Generic`: لاستخدام `Dictionary` في تخزين الخامات.
- `UnityEngine`: للوصول إلى مكونات Unity زي `Material`, `Shader`, `Texture2D`, `Color` و`Mathf`.

### Class Declaration

```csharp
public static class ProceduralMaterials
{
    static readonly Dictionary<string, Material> Cache =
        new Dictionary<string, Material>();
}
```

- `static class`: معناها إننا مش محتاجين نعمل Object من الكلاس، ونقدر نستدعي وظائفه مباشرة باستخدام اسم الكلاس.
- `Dictionary<string, Material>`: بتخزن الخامات، بحيث كل Material يكون ليه مفتاح نصي `Key`.
- `Cache`: اسم الـ Dictionary.
- `readonly`: يمنع استبدال الـ Dictionary نفسها بكائن جديد، لكنه يسمح بإضافة وحذف العناصر الموجودة فيها.

الهدف هو إعادة استخدام الـ Materials بدل تكرار إنشائها، وده بيساعد في تقليل استهلاك الموارد.

### StandardShader

```csharp
static Shader StandardShader
{
    get
    {
        var s = Shader.Find("Standard");

        if (s == null)
        {
            Debug.LogError("[Hollowmere] Standard shader not found. Run Hollowmere > Configure Project.");
            s = Shader.Find("Diffuse");
        }

        return s;
    }
}
```

دي `Static Property` مسؤولة عن الوصول للـ Shader المستخدم في إنشاء الخامات.

الخطوات:

1. `Shader.Find("Standard")`: بتحاول تجيب Standard Shader من Unity.
2. `if (s == null)`: لو مش موجود، بيتم تسجيل رسالة Error في الـ Console.
3. `Shader.Find("Diffuse")`: بتحاول تستخدم Diffuse Shader كبديل.
4. `return s`: بترجع الـ Shader اللي تم العثور عليه.

استخدام الـ Fallback بيوفر بديل لو الـ Standard Shader مش متاح، لكن الـ Diffuse مش بيدعم كل خصائص الـ Standard Shader زي Metallic وSmoothness.

### Predefined Materials

```csharp
public static Material Concrete =>
    Get("concrete", () => Build(
        new Color(0.30f, 0.30f, 0.32f),
        0.55f, 0.0f, 24f, 0.35f
    ));
```

السكريبت بيوفر خمس Materials جاهزة:

| Material | الاستخدام | اللون |
|---|---|---|
| Concrete | الحوائط | رمادي |
| Floor | الأرضيات | رمادي داكن |
| Ceiling | الأسقف | رمادي غامق |
| RustMetal | المعادن الصدئة | بني مائل للصدأ |
| Locker | الخزائن | رمادي مخضر |

كل واحدة بتستخدم `Get()` عشان تجيب الخامة من الـ Cache أو تنشئها لو مش موجودة.

الـ `Build()` بتستقبل خمس قيم:

1. `Color`: اللون الأساسي للخامة.
2. `smoothness`: درجة النعومة أو اللمعان.
3. `metallic`: مدى ظهور الخامة بمظهر معدني.
4. `noiseScale`: حجم وتفاصيل الـ Noise.
5. `contrast`: مدى التباين في تفاصيل الـ Texture.

الرمز `=>` هنا اسمه Expression-Bodied Property، وبيستخدم لكتابة الـ Property بشكل مختصر.

## 3. Emissive Materials

```csharp
public static Material Emissive(Color color, float intensity = 2f)
{
    string key = $"emis_{ColorUtility.ToHtmlStringRGB(color)}_{intensity:F2}";

    return Get(key, () =>
    {
        var m = new Material(StandardShader);
        m.color = color;
        m.EnableKeyword("_EMISSION");
        m.globalIlluminationFlags =
            MaterialGlobalIlluminationFlags.RealtimeEmissive;
        m.SetColor("_EmissionColor", color * intensity);
        return m;
    });
}
```

الدالة دي مسؤولة عن إنشاء خامات بتظهر كأنها بتصدر ضوء، زي لمبات الإضاءة أو العناصر المضيئة.

شرح الخطوات:

- `Color color`: اللون اللي هيظهر في الخامة.
- `float intensity = 2f`: شدة تأثير الانبعاث، والقيمة الافتراضية 2.
- `ColorUtility.ToHtmlStringRGB`: بتحول اللون إلى صيغة Hex لاستخدامه في تكوين مفتاح الـ Cache.
- `new Material(StandardShader)`: إنشاء Material جديدة.
- `m.color = color`: تحديد اللون الأساسي.
- `EnableKeyword("_EMISSION")`: تفعيل خاصية Emission في الـ Shader.
- `globalIlluminationFlags`: تحديد إن الخامة تستخدم Realtime Emissive ضمن إعدادات Global Illumination.
- `SetColor("_EmissionColor", color * intensity)`: تحديد لون وقوة الانبعاث.

ملحوظة: `Emission` بتخلي الخامة تظهر مضيئة، لكن مش معناها تلقائيًا إنها بتنور الأجسام المحيطة؛ ده بيعتمد على إعدادات وإمكانيات نظام الإضاءة وGlobal Illumination.

## 4. Flat Materials

```csharp
public static Material Flat(
    Color color,
    float smoothness = 0.2f,
    float metallic = 0f)
{
    string key =
        $"flat_{ColorUtility.ToHtmlStringRGBA(color)}_{smoothness:F2}_{metallic:F2}";

    return Get(key, () =>
    {
        var m = new Material(StandardShader);
        m.color = color;
        m.SetFloat("_Glossiness", smoothness);
        m.SetFloat("_Metallic", metallic);
        return m;
    });
}
```

الدالة دي بتنشئ خامات بسيطة بلون محدد من غير إضافة Noise Texture.

Parameters:

- `color`: اللون الأساسي.
- `smoothness`: درجة النعومة، والقيمة الافتراضية 0.2.
- `metallic`: التأثير المعدني، والقيمة الافتراضية 0.

بعد إنشاء الـ Material، بنحدد اللون وخصائص اللمعان والمعدنية.

الفرق بينها وبين `Build()` إن `Flat()` مش بتنشئ Texture إضافية.

## 5. نظام الـ Cache — Get()

```csharp
static Material Get(string key, System.Func<Material> factory)
{
    if (Cache.TryGetValue(key, out var existing) && existing != null)
        return existing;

    var created = factory();
    created.name = "Proc_" + key;
    Cache[key] = created;

    return created;
}
```

دي من أهم الدوال في السكريبت، لأنها بتمنع إنشاء نفس الـ Material أكتر من مرة طالما موجودة في الـ Cache.

الخطوات:

1. `TryGetValue`: بتدور على الـ Key داخل الـ Dictionary.
2. لو لقت Material موجودة ومش `null`، بترجعها مباشرة.
3. لو مش موجودة، بتنفذ `factory()` لإنشاء Material جديدة.
4. بتحدد اسمها باستخدام `Proc_` قبل الـ Key.
5. بتخزنها داخل `Cache`.
6. بترجع الـ Material الجديدة.

**يعني إيه Func؟**

`System.Func<Material>` معناها إننا بنستقبل Function بدون Parameters، ولما تتنفذ بترجع `Material`.

استخدمناها هنا عشان نأجل إنشاء الخامة لحد ما نحتاجها فعلًا.

وده اسمه `Lazy Creation` أو الإنشاء عند الحاجة.

## 6. Build()

```csharp
static Material Build(
    Color tint,
    float smoothness,
    float metallic,
    float noiseScale,
    float contrast)
{
    var m = new Material(StandardShader);
    m.color = tint;
    m.SetFloat("_Glossiness", smoothness);
    m.SetFloat("_Metallic", metallic);
    m.mainTexture = NoiseTexture(256, noiseScale, contrast);
    m.mainTextureScale = new Vector2(2f, 2f);

    return m;
}
```

الدالة دي مسؤولة عن بناء Material كاملة باستخدام اللون والخصائص والـ Noise Texture.

الخطوات:

1. إنشاء Material باستخدام `StandardShader`.
2. تحديد اللون الأساسي.
3. تحديد `Smoothness`.
4. تحديد `Metallic`.
5. إنشاء Texture باستخدام `NoiseTexture()`.
6. تعيين الـ Texture كـ Main Texture.
7. ضبط تكرار الـ Texture باستخدام `Vector2(2f, 2f)`.
8. إرجاع الـ Material.

بالتالي كل خامة ممكن يكون ليها شكل وتفاصيل مختلفة حسب القيم اللي اتبعتت للدالة.

## 7. NoiseTexture()

دي أهم دالة من ناحية الـ Procedural Generation، لأنها بتنشئ Texture كاملة عن طريق الكود بدل تحميل صورة جاهزة.

```csharp
static Texture2D NoiseTexture(int size, float scale, float contrast)
{
    var tex = new Texture2D(size, size, TextureFormat.RGB24, true);
    tex.wrapMode = TextureWrapMode.Repeat;
    var pixels = new Color32[size * size];
```

شرح البداية:

- `Texture2D`: إنشاء صورة ثنائية الأبعاد.
- `size`: أبعاد الصورة، وفي الاستخدام الحالي 256 × 256.
- `TextureFormat.RGB24`: تخزين بيانات الألوان باستخدام RGB.
- `true`: إنشاء Mip Maps لتحسين عرض الـ Texture على المسافات المختلفة.
- `wrapMode = Repeat`: يسمح بتكرار الصورة عند استخدام UV خارج نطاقها.
- `Color32[]`: مصفوفة لتخزين ألوان كل Pixel باستخدام قيم من 0 إلى 255.

### إنشاء الـ Noise

```csharp
for (int y = 0; y < size; y++)
{
    for (int x = 0; x < size; x++)
    {
        float v = 0f, amp = 0.5f, freq = scale / size;
```

هنا بنستخدم Nested Loops عشان نمر على كل Pixel في الصورة.

- `x`: الإحداثي الأفقي.
- `y`: الإحداثي الرأسي.
- `v`: القيمة النهائية للـ Noise.
- `amp`: الـ Amplitude أو وزن تأثير الـ Noise.
- `freq`: الـ Frequency أو معدل تغير الـ Noise.

بعد كده:

```csharp
for (int octave = 0; octave < 4; octave++)
{
    v += Mathf.PerlinNoise(
        x * freq + octave * 13.7f,
        y * freq + octave * 7.3f
    ) * amp;

    amp *= 0.5f;
    freq *= 2.07f;
}
```

الجزء ده بيستخدم `Perlin Noise` أربع مرات عن طريق نظام اسمه `Octaves`.

فكرته إننا بنجمع طبقات مختلفة من الـ Noise عشان نحصل على تفاصيل أغنى بدل نمط واحد بسيط.

- `octave`: رقم الطبقة الحالية.
- `Mathf.PerlinNoise`: بتولد قيمة Noise سلسة.
- `amp *= 0.5f`: بتقلل تأثير كل طبقة جديدة للنصف.
- `freq *= 2.07f`: بتزود تردد الطبقة التالية عشان تظهر تفاصيل أصغر.

أما الإضافات `13.7f` و`7.3f` فهي Offsets بتغير نقطة أخذ العينات بين الطبقات، وبتساعد في تقليل ظهور أنماط منتظمة أو متراصة.

### تطبيق الـ Contrast

```csharp
v = Mathf.Lerp(
    1f - contrast,
    1f,
    Mathf.Clamp01(v)
);

byte b = (byte)(Mathf.Clamp01(v) * 255f);
pixels[y * size + x] = new Color32(b, b, b, 255);
```

بعد حساب الـ Noise:

1. `Mathf.Clamp01(v)`: بتحصر القيمة بين 0 و1.
2. `Mathf.Lerp`: بتحول القيمة لنطاق مناسب حسب الـ Contrast.
3. بنحول القيمة إلى `byte` بين 0 و255.
4. بنستخدم نفس القيمة في Red وGreen وBlue، وبالتالي بننتج درجات رمادي.
5. `255` معناها إن الـ Alpha كامل، أي إن الـ Pixel معتم.

### إنهاء إنشاء الـ Texture

```csharp
tex.SetPixels32(pixels);
tex.Apply(true);
return tex;
```

- `SetPixels32`: بتنقل بيانات الألوان من المصفوفة إلى الـ Texture.
- `Apply(true)`: بتطبق التغييرات وتجهز الـ Texture للاستخدام، مع تحديث الـ Mip Maps.
- `return tex`: بترجع الـ Texture النهائية.

وبكده نكون أنشأنا Texture من الصفر باستخدام Noise بدل صورة مستوردة.

## 8. أهم المفاهيم المستخدمة

| المفهوم | وظيفته |
|---|---|
| `static class` | استخدام الوظائف بدون إنشاء Object |
| `Dictionary` | تخزين وإعادة استخدام Materials |
| `Cache` | تقليل تكرار إنشاء الموارد |
| `Shader` | تحديد طريقة عرض الخامة |
| `Material` | تحديد شكل سطح المجسم |
| `Texture2D` | إنشاء Texture ثنائية الأبعاد |
| `Perlin Noise` | إنتاج تفاصيل Noise سلسة |
| `Octaves` | دمج طبقات Noise مختلفة |
| `Amplitude` | تحديد قوة تأثير كل طبقة |
| `Frequency` | تحديد معدل تغير تفاصيل Noise |
| `Mip Maps` | تحسين عرض Texture على المسافات |
| `Emission` | جعل الخامة تبدو مضيئة |
| `Metallic` | التحكم في المظهر المعدني |
| `Smoothness` | التحكم في نعومة وانعكاس السطح |

## 9. علاقة السكريبت بباقي المشروع

السكريبت بيتكامل بشكل أساسي مع `LevelGenerator`.

- `LevelGenerator` بيطلب Materials جاهزة من `ProceduralMaterials`.
- `ProceduralMaterials` بتنشئ الخامات وتحفظها في الـ Cache.
- `LevelGenerator` بيستخدم الخامات دي في بناء الأرضيات والحوائط والأسقف والعناصر المختلفة.

بالتالي فصل إنشاء الخامات عن إنشاء المستوى بيخلي الكود أكثر تنظيمًا، ويسهل تعديل شكل اللعبة من مكان واحد.

## 10. أسئلة متوقعة في المناقشة (Viva Questions)

**س: What is the purpose of ProceduralMaterials?**

ج: إنشاء جميع الخامات المستخدمة في اللعبة برمجيًا بدل الاعتماد على Materials وTextures مستوردة.

**س: What is Procedural Generation?**

ج: إنشاء عناصر أو بيانات داخل اللعبة باستخدام Algorithms وكود بدل تجهيزها يدويًا مسبقًا.

**س: Why did you use Perlin Noise?**

ج: لأنه بيوفر Noise سلس ومترابط، وده مناسب لإنشاء تفاصيل طبيعية على الأسطح.

**س: What is the purpose of the Cache Dictionary?**

ج: إعادة استخدام الـ Materials الموجودة بدل إنشاء نسخ جديدة، وده بيقلل تكرار إنشاء الموارد.

**س: What is the difference between Build() and Flat()?**

ج: `Build()` بتنشيء Material مع Noise Texture، أما `Flat()` فبتنشئ Material بلون وخصائص سطح فقط.

**س: What is Emission?**

ج: خاصية بتخلي الخامة تظهر وكأنها بتصدر ضوء، زي خامة اللمبة.

**س: Why did you use multiple Octaves?**

ج: عشان ندمج طبقات Noise مختلفة ونحصل على تفاصيل أغنى وأكثر تنوعًا.

**س: What are Mip Maps?**

ج: نسخ بأحجام أصغر من الـ Texture الأصلية، بتساعد Unity تعرض الخامات بشكل أفضل لما تكون بعيدة عن الكاميرا.

**س: What is the difference between Metallic and Smoothness?**

ج: `Metallic` بتحدد مدى ظهور السطح كمعدن، بينما `Smoothness` بتحدد مدى نعومة السطح وانعكاسه.

**س: Why did you use a static class?**

ج: لأن إنشاء الخامات خدمة مشتركة بيستخدمها أكتر من جزء في المشروع، ومش محتاجين نعمل Instance من الكلاس كل مرة.

## الخلاصة

`ProceduralMaterials` مسؤول عن إنشاء وإدارة الخامات في Hollowmere برمجيًا، باستخدام Standard Shader وPerlin Noise وTexture Generation.

ومن أهم مميزاته إنه بيسمح بتعديل شكل الخامات من خلال Parameters، وبيستخدم Cache لإعادة استخدام الموارد، وده بيساعد في الحفاظ على تنظيم المشروع وتقليل الاعتماد على الملفات الخارجية.
