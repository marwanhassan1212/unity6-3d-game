# GameSettings.cs — شرح الكود

## 1. وظيفة الكلاس

`GameSettings` مسؤول عن تخزين إعدادات اللاعب، زي حساسية الماوس والصوت والإضاءة وField of View، وتطبيقها على Unity وحفظها في ملف JSON عن طريق `SaveSystem`.

## 2. شرح الكود

### Imports & Namespace

- `using System;` لاستخدام `[Serializable]`.
- `using UnityEngine;` لاستخدام Unity APIs زي `Mathf`, `Color`, `Screen` و`AudioListener`.
- `namespace Hollowmere.Core` لتنظيم الكلاس داخل Core.

### Serializable Class

`[Serializable]`

بتسمح بتحويل بيانات الكلاس إلى صيغة قابلة للحفظ، وده مهم لأن الإعدادات بتتحفظ باستخدام JSON.

### إعدادات اللاعب

```csharp
public float mouseSensitivity = 2.0f;
public float fieldOfView = 75f;
public float masterVolume = 0.8f;
public float brightness = 1.0f;
public bool invertY = false;
public bool headBob = true;
public bool subtitles = true;
public bool fullscreen = true;
```

- `mouseSensitivity`: حساسية حركة الماوس.
- `fieldOfView`: زاوية رؤية الكاميرا.
- `masterVolume`: مستوى الصوت العام من 0 إلى 1.
- `brightness`: مستوى الإضاءة.
- `invertY`: عكس حركة الماوس رأسيًا.
- `headBob`: تفعيل حركة الكاميرا أثناء المشي.
- `subtitles`: تشغيل أو إيقاف الترجمة.
- `fullscreen`: تحديد وضع الشاشة Fullscreen أو Windowed.

### Current Property

```csharp
public static GameSettings Current { get; private set; } = new GameSettings();
```

دي نسخة مشتركة من الإعدادات على مستوى البرنامج.

- `static`: نقدر نوصل لها من غير إنشاء Object جديد.
- `private set`: التعديل على مرجع النسخة نفسه بيتم من داخل الكلاس فقط.
- `new GameSettings()`: بتنشئ إعدادات افتراضية عند بداية التشغيل.

### BaseAmbient

```csharp
public static readonly Color BaseAmbient = new Color(0.035f, 0.038f, 0.05f);
```

لون الإضاءة المحيطة الأساسي في اللعبة. `readonly` معناها إن قيمة المتغير لا يمكن إعادة تعيينها بعد تهيئته.

### FileName

```csharp
const string FileName = "settings.json";
```

اسم الملف اللي بيتخزن فيه إعدادات اللعبة.

### Load()

```csharp
public static void Load()
{
    Current = SaveSystem.Load<GameSettings>(FileName) ?? new GameSettings();
    Current.Apply();
}
```

مسؤولة عن تحميل الإعدادات:

1. تستدعي `SaveSystem.Load` لقراءة ملف JSON وتحويله إلى `GameSettings`.
2. تستخدم `??` عشان لو مفيش إعدادات محفوظة، تنشئ إعدادات افتراضية.
3. تستدعي `Apply()` لتطبيق الإعدادات على Unity.

### Save()

```csharp
public static void Save()
{
    Current.Apply();
    SaveSystem.Save(FileName, Current);
}
```

بتطبق الإعدادات الحالية الأول، وبعدها تحفظها باستخدام `SaveSystem.Save`.

### Apply()

الميثود دي بتطبق الإعدادات على محرك Unity.

**أولًا: التحقق من القيم**

```csharp
mouseSensitivity = Mathf.Clamp(mouseSensitivity, 0.1f, 10f);
fieldOfView = Mathf.Clamp(fieldOfView, 60f, 110f);
masterVolume = Mathf.Clamp01(masterVolume);
brightness = Mathf.Clamp(brightness, 0.4f, 2.0f);
```

`Mathf.Clamp` بتمنع القيمة من الخروج عن الحد الأدنى والأقصى، و`Clamp01` بتحصرها بين 0 و1.

ده بيحمي الإعدادات من القيم غير المناسبة.

**ثانيًا: تطبيق الصوت**

```csharp
AudioListener.volume = masterVolume;
```

بتتحكم في مستوى الصوت العام للعبة.

**ثالثًا: تطبيق الإضاءة**

```csharp
RenderSettings.ambientLight = BaseAmbient * brightness;
```

بتضرب اللون الأساسي في قيمة السطوع لتغيير Ambient Light في المشهد، بدل إضافة طبقة بيضاء فوق الشاشة.

**رابعًا: تطبيق وضع الشاشة**

```csharp
if (Screen.fullScreen != fullscreen)
{
    Screen.fullScreenMode = fullscreen
        ? FullScreenMode.FullScreenWindow
        : FullScreenMode.Windowed;
}
```

بتقارن وضع الشاشة الحالي بالإعداد المطلوب، ولو مختلف بتغيره.

- `FullScreenWindow`: تشغيل اللعبة في وضع ملء الشاشة.
- `Windowed`: تشغيلها داخل نافذة.
- `?:`: Conditional Operator لاختيار قيمة حسب الشرط.

## 3. علاقة GameSettings بباقي المشروع

- `SaveSystem`: مسؤول عن حفظ وتحميل الإعدادات.
- `PlayerController`: ممكن يستخدم `mouseSensitivity` و`fieldOfView` و`headBob`.
- `PlayerInput`: ممكن يستخدم `invertY`.
- Unity Engine: بيستقبل إعدادات الصوت والإضاءة والشاشة من `Apply()`.

## 4. أسئلة متوقعة في المناقشة

**Q1: What is the purpose of GameSettings?**

تخزين إعدادات اللاعب وتطبيقها وحفظها واسترجاعها.

**Q2: Why did you use Serializable?**

علشان نقدر نحول بيانات الكلاس لصيغة قابلة للحفظ زي JSON.

**Q3: What is the difference between Clamp and Clamp01?**

`Clamp` بتحدد أي Minimum وMaximum، أما `Clamp01` فبتحصر القيمة بين صفر وواحد.

**Q4: Why did you use a static Current property?**

علشان باقي الأنظمة تقدر توصل لنفس إعدادات اللعبة بسهولة من غير إنشاء نسخة جديدة كل مرة.

**Q5: Why do you apply settings after loading?**

علشان القيم المحفوظة تتطبق فعليًا على Unity، مش مجرد تتخزن في الذاكرة.

## الخلاصة

`GameSettings` هو المسؤول عن إعدادات اللاعب الأساسية، وبيوفر طريقة مركزية لتحميلها وحفظها وتطبيقها، مع التأكد إن القيم داخل الحدود المسموح بها.
