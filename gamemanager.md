# GameManager.cs — شرح الكود

## 1. وظيفة الكلاس

`GameManager` هو المدير الرئيسي للعبة، ومسؤول عن:
- إدارة حالات اللعبة.
- بدء جولة جديدة وإنشاء الـ Level واللاعب والعدو.
- متابعة الأهداف وعدد الـ Fuses.
- إيقاف اللعبة واستكمالها.
- إنهاء الجولة عند الفوز أو الخسارة.
- إدارة الانتقال بين الـ Main Menu والـ Gameplay.

## 2. GameState Enum

```csharp
public enum GameState
{
    MainMenu,
    Playing,
    Paused,
    Ended
}
```

بيحدد الحالات الأساسية للعبة:
- `MainMenu`: القائمة الرئيسية.
- `Playing`: اللعب شغال.
- `Paused`: اللعبة متوقفة مؤقتًا.
- `Ended`: الجولة انتهت.

استخدام `enum` بيخلي حالات اللعبة واضحة بدل الاعتماد على أرقام أو Strings.

## 3. المتغيرات والخصائص الأساسية

```csharp
public static GameManager Instance { get; private set; }
```

Singleton-style reference للوصول إلى مدير اللعبة من باقي الأنظمة.

```csharp
public int fusesRequired = 4;
```

عدد الـ Fuses المطلوبة لاستعادة الكهرباء.

أهم الـ Properties:

- `State`: حالة اللعبة الحالية.
- `IsPlaying`: هل اللعبة في حالة Playing؟
- `FusesCarried`: عدد الفيوزات اللي اللاعب شايلها.
- `FusesInstalled`: عدد الفيوزات اللي ركبها.
- `FusesRequired`: العدد المطلوب.
- `PowerRestored`: هل تم تركيب العدد المطلوب؟
- `RunTime`: مدة الجولة بالثواني.
- `Level`: بيانات المرحلة الحالية.

`private set` معناها إن باقي الكلاسات تقدر تقرأ القيمة، لكن تعديلها متاح من داخل `GameManager` فقط.

## 4. ObjectiveText

```csharp
public string ObjectiveText
{
    get
    {
        if (PowerRestored) return "Power restored - get to the exit door";
        if (FusesCarried > 0) return $"Fuses {FusesInstalled}/{fusesRequired} installed - carrying {FusesCarried}";
        return $"Fuses {FusesInstalled}/{fusesRequired} installed - find another";
    }
}
```

بتحدد نص المهمة حسب تقدم اللاعب:
- لو الكهرباء رجعت: يتوجه للخروج.
- لو معاه Fuse: تعرض عدد الفيوزات المركبة واللي شايلها.
- غير كده: تطلب منه البحث عن Fuse جديد.

## 5. دورة حياة الكلاس

### Awake()

```csharp
void Awake()
{
    Instance = this;
    GameSettings.Load();
}
```

- يسجل النسخة الحالية في `Instance`.
- يحمل إعدادات اللاعب المحفوظة.

### OnDestroy()

بيمسح `Instance` لو النسخة اللي بتتدمر هي نفسها النسخة المسجلة، لتجنب الاحتفاظ بمرجع غير صالح.

### Start()

بتجهز اللعبة بعد إنشاء الـ GameManager:

1. تستدعي `ConfigureAtmosphere()`.
2. تنشئ واجهة اللعبة باستخدام `UIRoot.Create()`.
3. تعرض القائمة الرئيسية.
4. تنشئ AudioSource لتشغيل صوت الأجواء `ProceduralAudio.Drone`.
5. تضبط حالة اللعبة على MainMenu.
6. تستدعي `SteamManager.Initialise()`.

### ConfigureAtmosphere()

بتضبط شكل البيئة:
- `ambientMode`: نظام الإضاءة المحيطة.
- `fog`: تفعيل الضباب.
- `fogMode`: استخدام Exponential Squared.
- `fogColor`: لون الضباب.
- `fogDensity`: كثافة الضباب.
- `skybox = null`: إزالة الـ Skybox.

وفي النهاية تستدعي `GameSettings.Current.Apply()` لتطبيق إعداد السطوع.

## 6. Update()

بتتابع حالة اللعبة كل Frame:

- أثناء `Playing`: تزود `RunTime` باستخدام `Time.deltaTime`، وتفحص زر Escape لإيقاف اللعبة.
- أثناء `Paused`: تفحص Escape لاستكمال اللعب.

## 7. SetState()

```csharp
void SetState(GameState state)
```

الميثود المسؤولة عن تغيير حالة اللعبة وتطبيق التغييرات المرتبطة بيها:

- تحديث `State`.
- إيقاف أو السماح بقراءة Gameplay Input عن طريق `PlayerInput.Suspended`.
- قفل الماوس وإخفاء المؤشر أثناء اللعب.
- إظهار المؤشر في القوائم.
- ضبط `Time.timeScale` على صفر عند Pause، وواحد في باقي الحالات.
- تقليل صوت الأجواء خارج اللعب.

## 8. StartNewRun()

دي الميثود المسؤولة عن بدء جولة جديدة:

1. `TeardownRun()` تحذف عناصر الجولة السابقة.
2. إنشاء Random Seed جديد.
3. `LevelGenerator.Generate()` تنشئ مرحلة جديدة.
4. تصفير عدادات الفيوزات ووقت الجولة.
5. تنظيف حالة الاختباء والـ Noise System.
6. `SpawnItems()` تنشئ العناصر داخل المرحلة.
7. `PlayerController.Create()` تنشئ اللاعب.
8. `Entity.Spawn()` تنشئ الكيان المعادي.
9. تعرض واجهة Gameplay.
10. تحول الحالة إلى Playing.
11. تعرض Notification للاعب.

## 9. SpawnItems()

بتنشئ GameObject اسمه `Items` ليكون Parent للعناصر، وبعدها تنشئ:

- Fuse Pickups.
- Battery Pickups.
- Hiding Spots.
- Exit Door.
- Fuse Box.

وبتستخدم بيانات الأماكن الموجودة داخل `Level` لتحديد مواقع العناصر.

## 10. TeardownRun()

مسؤولة عن تنظيف الجولة الحالية عن طريق حذف:

- `Level.Root`
- `_itemRoot`
- `_player`
- `_entity`

وبعد الحذف بتصفر المراجع الخاصة بيهم.

الهدف إن كل جولة تبدأ بعناصر جديدة بدل إعادة استخدام عناصر الجولة القديمة.

## 11. Pause / Resume / Quit

### PauseGame()

بتتأكد إن اللعبة Playing، وبعدها تحولها إلى Paused وتعرض Pause Menu.

### ResumeGame()

بتتأكد إن اللعبة Paused، وبعدها تعرض Gameplay UI وترجع الحالة إلى Playing.

### QuitToMenu()

بتنهي الجولة، تنظف حالة الاختباء، وترجع للقائمة الرئيسية.

### QuitApplication()

بتحفظ إعدادات اللعبة أولًا باستخدام `GameSettings.Save()`، وبعدها:
- في Unity Editor: توقف Play Mode.
- في النسخة النهائية: تستدعي `Application.Quit()`.

## 12. Objectives & End Game

### CollectFuse()

بتزود عدد الفيوزات اللي اللاعب شايلها، وتعرض Notification بالتقدم.

### InstallFuse()

بتتحقق الأول إن اللاعب معاه Fuse وإن الكهرباء لسه مرجعتش.

بعدها:
- تقلل `FusesCarried`.
- تزود `FusesInstalled`.

لو اكتمل العدد المطلوب:
- تعرض رسالة استعادة الكهرباء.
- تفتح Achievement عن طريق Steam.

غير كده تعرض عدد الفيوزات المركبة.

### OnPlayerCaught()

بتتعامل مع خسارة اللاعب:
- تتأكد إن اللعبة Playing.
- تعرض Damage Flash.
- تشغل صوت الصرخة.
- تنهي الجولة باعتبارها خسارة، مع عرض وقت الصمود وعدد الفيوزات المركبة.

### OnEscaped()

بتتعامل مع فوز اللاعب:
- تفتح Achievement الهروب.
- تفتح Fast Escape لو زمن الجولة لا يتجاوز 300 ثانية.
- تنهي الجولة باعتبارها فوز.

### EndRun()

بتحول الحالة إلى Ended، وتعمل Freeze للاعب، وتعرض شاشة النتيجة.

### FormatTime()

بتحول الوقت من ثواني إلى صيغة دقائق وثواني `MM:SS`.

### Notify()

```csharp
public void Notify(string message) => _ui?.Hud?.Notify(message);
```

بتبعت رسالة إلى HUD لعرض Notification، واستخدام `?.` بيمنع حدوث NullReferenceException لو أي مرجع غير موجود.

## 13. أهم العلاقات مع باقي المشروع

| Script / System | دوره مع GameManager |
|---|---|
| `GameBootstrap` | إنشاء GameManager عند بداية التشغيل |
| `GameSettings` | تحميل الإعدادات وتطبيقها |
| `LevelGenerator` | إنشاء المرحلة |
| `PlayerController` | إنشاء اللاعب |
| `Entity` | إنشاء الكيان المعادي |
| `UIRoot` | إدارة واجهات اللعبة |
| `HidingSpot` | تنظيف حالة الاختباء |
| `NoiseSystem` | تنظيف بيانات الضوضاء |
| `SteamManager` | تهيئة Steam وفتح Achievements |
| `ProceduralAudio` | توفير أصوات اللعبة |

## 14. أسئلة متوقعة في المناقشة

**Q1: What is the main responsibility of GameManager?**

إدارة دورة حياة اللعبة، وحالة الجولة، والأهداف، والتعامل مع الفوز والخسارة.

**Q2: Why did you use an Enum for GameState?**

لتحديد حالات اللعبة بشكل واضح ومنظم وتسهيل التحكم في الانتقالات بينها.

**Q3: What is the purpose of Time.timeScale?**

التحكم في سرعة مرور وقت اللعبة. القيمة صفر بتوقف الوقت، والقيمة واحد بترجعه للسرعة الطبيعية.

**Q4: What is the purpose of TeardownRun()?**

حذف عناصر الجولة القديمة وتجهيز اللعبة لجولة جديدة نظيفة.

**Q5: What is Random Seed used for?**

تحديد القيم العشوائية المستخدمة في توليد المرحلة، بحيث يكون لكل جولة Seed جديد.

**Q6: Why do you use DontDestroyOnLoad in the bootstrap?**

للحفاظ على GameManager أثناء الانتقال بين الـ Scenes.

## الخلاصة

`GameManager` هو مركز التحكم الرئيسي في Hollowmere؛ بيدير حالة اللعبة والجولات والأهداف، وبينسق عمل الـ Player والـ Level والـ Entity والـ UI وباقي الأنظمة.
