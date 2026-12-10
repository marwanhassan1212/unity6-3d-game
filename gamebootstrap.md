# GameBootstrap.cs — شرح الكود

## 1. وظيفة الكلاس

`GameBootstrap` هو نقطة البداية (Entry Point) للعبة. بعد تحميل الـ Scene، بيتأكد إن مفيش `GameManager` موجود بالفعل، وبعدها بينشئ GameObject ويضيف عليه `GameManager`.

الكلاس `static`، يعني مش محتاجين نضيفه على GameObject في Unity.

## 2. شرح الكود

### Imports & Namespace

```csharp
using UnityEngine;

namespace Hollowmere.Core
```

- `UnityEngine`: للوصول إلى Unity APIs زي `GameObject` و`Application` و`QualitySettings`.
- `Hollowmere.Core`: لتنظيم الكلاس داخل Core.

### Static Class

```csharp
public static class GameBootstrap
```

كلاس ثابت مسؤول عن تشغيل عملية التهيئة، ومش محتاج Instance أو MonoBehaviour.

### RuntimeInitializeOnLoadMethod

```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
static void Launch()
```

- `RuntimeInitializeOnLoadMethod`: بتخلي Unity تستدعي الميثود تلقائيًا أثناء تشغيل اللعبة.
- `AfterSceneLoad`: معناها إن الاستدعاء بيحصل بعد تحميل الـ Scene.
- `Launch()`: الميثود اللي بتبدأ عملية تجهيز اللعبة.

### منع تكرار GameManager

```csharp
if (GameManager.Instance != null) return;
```

بتتحقق هل فيه `GameManager` موجود بالفعل.

لو موجود، `return` بتنهي الميثود عشان تمنع إنشاء نسخة إضافية.

ده مهم لو حصل Hot Reload أو تم تحميل Scene تانية.

### إعدادات الأداء

```csharp
Application.targetFrameRate = -1;
QualitySettings.vSyncCount = 1;
```

- `targetFrameRate = -1`: مش بيحدد حد أقصى يدوي للـ FPS.
- `vSyncCount = 1`: بيخلي مزامنة الإطارات مرتبطة بمعدل تحديث الشاشة، وده ممكن يحد الـ FPS حسب الشاشة.

### إنشاء GameObject

```csharp
var go = new GameObject("[Game]");
```

بينشئ GameObject جديد اسمه `[Game]`، وهيكون الحاوية الأساسية للـ GameManager.

### إضافة GameManager

```csharp
go.AddComponent<GameManager>();
```

بيضيف Component من نوع `GameManager` على الـ GameObject.

بمجرد إضافته، Unity بتتعامل معاه كـ MonoBehaviour وتنفذ دورة حياته المعتادة، ومنها `Awake()` و`Start()` حسب ترتيب التشغيل.

### الحفاظ على الكائن بين الـ Scenes

```csharp
Object.DontDestroyOnLoad(go);
```

بتخلي الـ GameObject يستمر موجود حتى لو تم تحميل Scene جديدة، بدل ما Unity تحذفه مع المشهد القديم.

## 3. تسلسل التشغيل

1. Unity تحمل الـ Scene.
2. تستدعي `Launch()` تلقائيًا.
3. تتأكد إن مفيش `GameManager` موجود.
4. تضبط إعدادات Frame Rate وVSync.
5. تنشئ `[Game]`.
6. تضيف عليه `GameManager`.
7. تمنع حذف الكائن عند الانتقال بين الـ Scenes.

## 4. أسئلة متوقعة في المناقشة

**Q1: What is the purpose of GameBootstrap?**

تشغيل وتهيئة الأنظمة الأساسية للعبة تلقائيًا بعد تحميل الـ Scene.

**Q2: Why is GameBootstrap static?**

لأنه مجرد Entry Point ومش محتاج GameObject أو Instance خاص بيه.

**Q3: What does RuntimeInitializeOnLoadMethod do?**

بتخلي Unity تستدعي Method تلقائيًا أثناء مرحلة محددة من تشغيل اللعبة.

**Q4: Why did you use DontDestroyOnLoad?**

علشان نحافظ على GameManager أثناء الانتقال بين الـ Scenes.

**Q5: Why do you check GameManager.Instance?**

لمنع إنشاء أكثر من GameManager، وبالتالي تجنب تكرار إدارة أنظمة اللعبة.

## الخلاصة

`GameBootstrap` مسؤول عن بداية تشغيل اللعبة، وضبط إعدادات التشغيل الأساسية، وإنشاء GameManager مرة واحدة والحفاظ عليه أثناء التنقل بين المشاهد.
