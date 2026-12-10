# PlayerController.cs — Complete Code Explanation

## 1. Overview — نظرة عامة

ملف `PlayerController.cs` هو المسؤول عن التحكم الأساسي في شخصية اللاعب داخل لعبة **Hollowmere**، وهي لعبة رعب بمنظور الشخص الأول (First-Person Horror).

الـ Script مسؤول عن:

1. إنشاء اللاعب والكاميرا الخاصة به.
2. التحكم في حركة اللاعب.
3. التحكم في اتجاه النظر باستخدام الماوس.
4. المشي والجري (Walking & Sprinting).
5. الانحناء (Crouching).
6. تطبيق الجاذبية (Gravity).
7. تحريك الكاميرا بشكل بسيط أثناء المشي (Head Bob).
8. تشغيل أصوات الخطوات (Footsteps).
9. تحديد مستوى الضوضاء الناتج عن حركة اللاعب (Noise Radius).
10. منع حركة اللاعب مؤقتًا باستخدام `Frozen`.

**أهم فكرة في الـ Script:**

اللاعب مش مجرد شخصية بتتحرك؛ كل حركة بيعملها ليها تأثير على نظام الرعب. الجري بيستهلك Stamina وبيصدر صوت أعلى، بينما الانحناء بيقلل السرعة والضوضاء، وده بيأثر على قدرة الـ Entity على سماع اللاعب.

---

## 2. Using Statements

```csharp
using Hollowmere.Core;
using Hollowmere.Gen;
using UnityEngine;
```

### using UnityEngine;

دي المكتبة الأساسية الخاصة بمحرك Unity.

من خلالها نقدر نستخدم:

- `MonoBehaviour`
- `GameObject`
- `Transform`
- `Vector3`
- `Camera`
- `CharacterController`
- `Time`
- `Mathf`
- `Physics`
- `AudioSource`
- `Random`

من غيرها مش هنقدر نستخدم معظم وظائف Unity الموجودة في الكود.

### using Hollowmere.Core;

دي بتسمح للـ Script باستخدام الكلاسات الموجودة داخل Namespace اسمه `Hollowmere.Core`.

في الكود الحالي بنستخدم:

```csharp
GameSettings.Current
```

وده للوصول إلى إعدادات اللعبة، زي:

- Mouse Sensitivity.
- Invert Y.
- Field of View.
- Head Bob.

### using Hollowmere.Gen;

دي بتسمح باستخدام الكلاسات الموجودة داخل `Hollowmere.Gen`.

في الكود الحالي بنستخدم:

```csharp
ProceduralAudio.Footstep(_stepVariant)
```

وده لإنشاء أو الحصول على صوت الخطوة المستخدم أثناء حركة اللاعب.

---

## 3. Namespace

```csharp
namespace Hollowmere.Player
{
```

الـ Namespace هنا اسمه `Hollowmere.Player`.

وظيفته تنظيم الكلاسات المتعلقة باللاعب داخل مجموعة واحدة.

مثلًا:

- `PlayerController`
- `PlayerInput`
- `PlayerStatus`
- `Flashlight`

وجود Namespace بيقلل احتمالية حدوث تعارض بين أسماء الكلاسات، وبيخلي تنظيم المشروع أوضح.

---

## 4. Class Declaration

```csharp
[RequireComponent(typeof(CharacterController))]
public class PlayerController : MonoBehaviour
```

### MonoBehaviour

`MonoBehaviour` هو الـ Base Class الأساسي للـ Scripts اللي بتشتغل كـ Components داخل Unity.

لما الكلاس يرث منه، يقدر يستخدم Unity Lifecycle Methods زي:

- `Awake()`
- `Update()`
- `OnDestroy()`

ويقدر يتضاف على GameObject باستخدام:

```csharp
AddComponent<PlayerController>();
```

### RequireComponent

```csharp
[RequireComponent(typeof(CharacterController))]
```

دي Attribute بتضمن وجود Component من نوع `CharacterController` على نفس الـ GameObject اللي عليه `PlayerController`.

لو أضفنا `PlayerController` من خلال Unity Editor أو `AddComponent` ومفيش `CharacterController` موجود، Unity بيضيفه تلقائيًا.

**ليه استخدمناها؟**

لأن حركة اللاعب في المشروع معتمدة على `CharacterController`، والكود بيستخدمه في الحركة والجاذبية والتأكد من ملامسة الأرض.

---

## 5. Singleton Instance

```csharp
public static PlayerController Instance { get; private set; }
```

ده تطبيق لفكرة اسمها **Singleton Access Pattern**.

معناها إننا بنوفر نقطة وصول عامة للنسخة الحالية من `PlayerController`.

### public

يسمح لباقي الكلاسات بقراءة الخاصية.

### static

معناها إن الخاصية مرتبطة بالكلاس نفسه، مش بكل Object لوحده.

نقدر نوصل لها بالشكل ده:

```csharp
PlayerController.Instance
```

من غير ما نحتاج نعمل Object جديد.

### private set

معناها إن الكلاسات الخارجية تقدر تقرأ قيمة `Instance`، لكن مش تقدر تغيرها مباشرة.

التغيير بيتم من داخل `PlayerController` نفسه.

**ملاحظة مهمة:** وجود `Instance` مش معناه إن الكلاس بيمنع إنشاء أكثر من لاعب. الكود الحالي بيسجل آخر Instance تم تعيينها، وبيحتاج حماية إضافية لو اللعبة عايزة تضمن وجود لاعب واحد فقط.

---

# 6. Speeds — سرعات الحركة

```csharp
[Header("Speeds")]
public float walkSpeed = 2.6f;
public float sprintSpeed = 5.2f;
public float crouchSpeed = 1.3f;
public float acceleration = 12f;
```

الـ `Header` بيضيف عنوان داخل Inspector لتنظيم المتغيرات.

### walkSpeed

```csharp
public float walkSpeed = 2.6f;
```

السرعة المستهدفة للاعب أثناء المشي العادي.

### sprintSpeed

```csharp
public float sprintSpeed = 5.2f;
```

السرعة المستهدفة أثناء الجري.

قيمتها أكبر من سرعة المشي، وبالتالي اللاعب بيتحرك أسرع أثناء Sprint.

### crouchSpeed

```csharp
public float crouchSpeed = 1.3f;
```

السرعة المستهدفة أثناء الانحناء.

اتعملت أقل من سرعة المشي والجري علشان الانحناء يكون أبطأ وأكثر هدوءًا.

### acceleration

```csharp
public float acceleration = 12f;
```

بتحدد سرعة انتقال اللاعب من سرعته الحالية إلى السرعة المستهدفة.

مش معناها إن اللاعب بيتحرك بسرعة 12؛ دي قيمة بتتحكم في معدل تغيير السرعة.

بنستخدمها بعد كده مع:

```csharp
Vector3.MoveTowards()
```

---

# 7. Body — إعدادات جسم اللاعب والكاميرا

```csharp
[Header("Body")]
public float standHeight = 1.8f;
public float crouchHeight = 1.05f;
public float standEyeHeight = 1.65f;
public float crouchEyeHeight = 0.95f;
public float gravity = -18f;
```

### standHeight

ارتفاع الـ CharacterController أثناء وقوف اللاعب.

### crouchHeight

ارتفاع الـ CharacterController أثناء الانحناء.

### standEyeHeight

ارتفاع الكاميرا أثناء الوقوف.

### crouchEyeHeight

ارتفاع الكاميرا أثناء الانحناء.

### gravity

قوة الجاذبية المؤثرة على اللاعب في اتجاه الأسفل.

القيمة سالبة لأن الاتجاه الرأسي الموجب في Unity هو لأعلى.

**الفرق بين Height وEye Height:**

- `standHeight` بيتحكم في ارتفاع جسم اللاعب الممثل بواسطة CharacterController.
- `standEyeHeight` بيتحكم في مكان الكاميرا اللي اللاعب بيشوف العالم منها.

الاتنين بيتغيروا أثناء Crouching، لكن كل واحد له وظيفة مختلفة.

---

# 8. Noise — نظام الضوضاء

```csharp
[Header("Noise (world units the entity can hear)")]
public float sprintNoise = 22f;
public float walkNoise = 9f;
public float crouchNoise = 2.5f;
public float idleNoise = 1f;
```

ده من أهم أجزاء الـ Script في لعبة Hollowmere.

القيم دي بتمثل مدى الضوضاء اللي بتنتج عن حالة اللاعب، وبتستخدم في تحديد المسافة اللي الـ Entity يقدر يسمع منها اللاعب.

### sprintNoise

مدى الضوضاء أثناء الجري.

قيمته 22، وده أعلى مستوى ضوضاء بين حالات الحركة الموجودة.

### walkNoise

مدى الضوضاء أثناء المشي العادي.

### crouchNoise

مدى الضوضاء أثناء الانحناء.

### idleNoise

مدى الضوضاء أثناء الوقوف بدون حركة تقريبًا.

**ليه النظام ده مهم؟**

لأن اللاعب لازم يفكر قبل ما يجري.

الجري بيساعده يهرب بسرعة، لكنه بيصدر صوت أعلى، وده ممكن يخلي الـ Entity يكتشف مكانه من مسافة أكبر.

أما الانحناء فبيقلل الضوضاء، وبالتالي بيساعد اللاعب على التخفي.

---

# 9. Public Properties — البيانات المتاحة لباقي الكلاسات

```csharp
public Camera Cam { get; private set; }
public Transform CameraRig { get; private set; }
public bool IsCrouching { get; private set; }
public bool IsSprinting { get; private set; }
public float CurrentSpeed { get; private set; }
public float NoiseRadius { get; private set; }
public bool Frozen { get; set; }
```

### Cam

بتحتفظ بالـ Camera الأساسية الخاصة باللاعب.

باقي الكلاسات تقدر تستخدمها للوصول للكاميرا، مثل `Flashlight`.

### CameraRig

ده الـ Transform المسؤول عن حمل الكاميرا وتحريكها.

بيسمح بفصل دوران جسم اللاعب عن دوران الكاميرا الرأسي.

### IsCrouching

بتحدد هل اللاعب في وضع الانحناء حاليًا أم لا.

### IsSprinting

بتحدد هل اللاعب بيجري حاليًا أم لا.

### CurrentSpeed

السرعة الأفقية الحالية للاعب.

بتتغير حسب الحركة والتسارع وحالة اللاعب.

### NoiseRadius

دي من أهم الـ Properties في الكلاس.

بتحتفظ بمدى الضوضاء الحالي للاعب.

الأنظمة الأخرى تقدر تقرأها لمعرفة مدى سماع الـ Entity للاعب.

### Frozen

بتحدد هل حركة اللاعب متوقفة مؤقتًا أم لا.

لأن الـ Setter من نوع `public`، تقدر كلاسات أخرى تغييرها.

مثال:

```csharp
PlayerController.Instance.Frozen = true;
```

ده بيطلب من اللاعب التوقف عن تنفيذ الحركة العادية.

---

# 10. Private Fields — المتغيرات الداخلية

```csharp
CharacterController _cc;
PlayerStatus _status;
AudioSource _footstepSource;

Vector3 _velocity;
Vector3 _horizontalVelocity;
float _pitch;
float _bobTimer;
float _distanceSinceStep;
float _eyeHeight;
int _stepVariant;
```

المتغيرات دي مستخدمة داخليًا داخل `PlayerController`.

### _cc

بيحتفظ بالـ CharacterController الخاص باللاعب.

بدل ما نطلبه من Unity في كل مرة، بنخزن Reference ليه.

### _status

بيحتفظ بالـ PlayerStatus.

وده مهم لأن الكود بيستخدمه للتحقق من الـ Stamina وحالة حبس النفس.

### _footstepSource

AudioSource المسؤول عن تشغيل أصوات خطوات اللاعب.

### _velocity

بيحتفظ بالسرعة الرأسية للاعب، خصوصًا تأثير الجاذبية.

### _horizontalVelocity

بيحتفظ بالسرعة الأفقية الحالية في اتجاهات الحركة.

فصل السرعة الرأسية عن الأفقية بيسهل التحكم في الحركة.

### _pitch

بيحتفظ بزاوية النظر الرأسية للكاميرا.

### _bobTimer

عداد زمني بيستخدم في حساب حركة الكاميرا أثناء المشي.

### _distanceSinceStep

بيحسب المسافة اللي قطعها اللاعب منذ آخر خطوة صوتية.

### _eyeHeight

بيحتفظ بارتفاع الكاميرا المستهدف أو الحالي أثناء الانتقال بين الوقوف والانحناء.

### _stepVariant

بيحدد نوع صوت الخطوة اللي هيتم تشغيله.

القيمة بتتغير بين 0 و3 علشان نستخدم أربعة Variants مختلفة.

---

# 11. Create — إنشاء اللاعب بالكامل من الكود

```csharp
public static PlayerController Create(Vector3 spawn)
```

الميثود دي مسؤولة عن إنشاء اللاعب وتجهيز الـ GameObjects والـ Components الخاصة به.

### static

معناها إننا نقدر نستدعي الميثود من الكلاس مباشرة:

```csharp
PlayerController.Create(spawnPosition);
```

من غير ما نحتاج PlayerController موجود بالفعل.

### Vector3 spawn

ده المكان اللي المفروض اللاعب يبدأ عنده.

`Vector3` بيمثل موقع أو اتجاه ثلاثي الأبعاد باستخدام X وY وZ.

## Step 1 — إنشاء GameObject

```csharp
var go = new GameObject("Player");
```

بننشئ GameObject جديد اسمه Player.

```csharp
go.tag = "Player";
```

بنحدد الـ Tag الخاص به باسم Player.

الـ Tag بيساعد الأنظمة الأخرى تتعرف على اللاعب.

```csharp
go.transform.position = spawn + Vector3.up * 0.2f;
```

بنحدد مكان اللاعب.

- `spawn` هو مكان البداية.
- `Vector3.up` اتجاه لأعلى.
- `0.2f` إزاحة رأسية بسيطة.

يعني اللاعب بيبدأ أعلى نقطة الـ Spawn بمقدار 0.2 وحدة.

## Step 2 — إضافة CharacterController

```csharp
var cc = go.AddComponent<CharacterController>();
```

بنضيف CharacterController إلى اللاعب.

وبعدها بنضبط خصائصه:

```csharp
cc.radius = 0.35f;
```

نصف قطر جسم اللاعب المستخدم في التصادم.

```csharp
cc.height = 1.8f;
```

ارتفاع الـ CharacterController.

```csharp
cc.center = new Vector3(0f, 0.9f, 0f);
```

مركز الـ CharacterController بالنسبة إلى اللاعب.

```csharp
cc.slopeLimit = 45f;
```

أقصى زاوية ميل مسموح للاعب إنه يتحرك عليها.

```csharp
cc.stepOffset = 0.4f;
```

أقصى ارتفاع للدرجة أو العائق الصغير اللي يقدر اللاعب يتخطاه تلقائيًا.

```csharp
cc.skinWidth = 0.03f;
```

مسافة احتياطية بتساعد في تقليل مشاكل التصادم والتداخل مع الأسطح.

## Step 3 — إضافة PlayerStatus

```csharp
go.AddComponent<PlayerStatus>();
```

بنضيف PlayerStatus قبل إضافة PlayerController.

**ليه الترتيب ده مهم؟**

لأن `AddComponent` بيؤدي إلى تشغيل `Awake` الخاص بالـ Component المضاف أثناء عملية الإضافة.

و`PlayerController.Awake()` بيحاول الوصول إلى PlayerStatus باستخدام:

```csharp
_status = GetComponent<PlayerStatus>();
```

فلازم PlayerStatus يكون موجود قبل تشغيل Awake الخاص بـ PlayerController.

## Step 4 — إضافة PlayerController

```csharp
var player = go.AddComponent<PlayerController>();
```

بنضيف الـ Script الرئيسي المسؤول عن التحكم في اللاعب.

وبنحتفظ بالـ Reference في متغير اسمه `player`.

## Step 5 — إنشاء CameraRig

```csharp
var rig = new GameObject("CameraRig").transform;
```

بننشئ GameObject جديد اسمه CameraRig ونحصل على الـ Transform الخاص به.

```csharp
rig.SetParent(go.transform, false);
```

بنخلي CameraRig ابن للـ Player.

الـ `false` معناها إننا مش عايزين نحافظ على الـ World Position عند تغيير الـ Parent؛ بنستخدم الـ Local Transform.

```csharp
rig.localPosition = new Vector3(0f, 1.65f, 0f);
```

بنحدد مكان الـ CameraRig بالنسبة للاعب.

```csharp
player.CameraRig = rig;
```

بنخزن الـ Reference داخل PlayerController.

**ليه CameraRig منفصل؟**

علشان نقدر نحرك الكاميرا رأسيًا أثناء النظر لأعلى وأسفل، من غير ما نغير اتجاه جسم اللاعب الأفقي.

## Step 6 — إنشاء MainCamera

```csharp
var camGo = new GameObject("MainCamera");
```

بننشئ GameObject للكاميرا.

```csharp
camGo.tag = "MainCamera";
```

بندي الكاميرا Tag اسمه MainCamera.

```csharp
camGo.transform.SetParent(rig, false);
```

بنخلي الكاميرا Child للـ CameraRig.

```csharp
var cam = camGo.AddComponent<Camera>();
```

بنضيف Camera Component.

## Step 7 — إعدادات الكاميرا

```csharp
cam.nearClipPlane = 0.03f;
```

أقرب مسافة بتبدأ الكاميرا عندها في عرض الأجسام.

```csharp
cam.farClipPlane = 120f;
```

أبعد مسافة ممكن الكاميرا تعرض عندها الأجسام.

```csharp
cam.fieldOfView = GameSettings.Current.fieldOfView;
```

بنحدد زاوية الرؤية بناءً على إعدادات اللعبة الحالية.

`Field Of View` بتحدد مدى اتساع المشهد اللي الكاميرا بتشوفه.

```csharp
camGo.AddComponent<AudioListener>();
```

بنضيف AudioListener علشان الكاميرا تستقبل الصوت في المشهد.

```csharp
player.Cam = cam;
```

بنخزن الكاميرا في PlayerController.

## Step 8 — إضافة باقي Components

```csharp
go.AddComponent<Interactor>();
```

بنضيف Interactor إلى اللاعب.

وظيفته التفصيلية لازم نراجعها من الكود الخاص به، لكن وجوده هنا معناه إن اللاعب بيتم تجهيزه بنظام التفاعل الخاص بالمشروع.

```csharp
Flashlight.Attach(player);
```

بنستدعي Attach من Flashlight لإنشاء الكشاف وربطه بالكاميرا.

الميثود دي بتنشئ GameObject للكشاف وتضيف عليه Flashlight Component.

وفي النهاية:

```csharp
return player;
```

بنرجع PlayerController اللي تم إنشاؤه وتجهيزه.

**ملحوظة مهمة للمناقشة:**

المشروع بيستخدم Code-Based Construction لإنشاء اللاعب بدل الاعتماد على Prefab جاهز.

---

# 12. Awake — تهيئة اللاعب

```csharp
void Awake()
{
    Instance = this;
    _cc = GetComponent<CharacterController>();
    _status = GetComponent<PlayerStatus>();
    _eyeHeight = standEyeHeight;

    _footstepSource = gameObject.AddComponent<AudioSource>();
    _footstepSource.spatialBlend = 0f;
    _footstepSource.playOnAwake = false;
    _footstepSource.volume = 0.55f;
}
```

`Awake()` من Unity Lifecycle Methods.

بتتنفذ عند تهيئة الـ Component.

### Instance = this

بنخلي النسخة الحالية من PlayerController هي النسخة المسجلة في Singleton Property.

### GetComponent

```csharp
_cc = GetComponent<CharacterController>();
```

بنجيب CharacterController الموجود على نفس GameObject.

```csharp
_status = GetComponent<PlayerStatus>();
```

بنجيب PlayerStatus الموجود على نفس GameObject.

### _eyeHeight = standEyeHeight

بنبدأ بارتفاع الكاميرا الخاص بوضع الوقوف.

### إنشاء AudioSource

```csharp
_footstepSource = gameObject.AddComponent<AudioSource>();
```

بنضيف AudioSource على اللاعب لتشغيل أصوات الخطوات.

```csharp
_footstepSource.spatialBlend = 0f;
```

القيمة 0 معناها إن الصوت ثنائي الأبعاد (2D Audio)، مش صوت ثلاثي الأبعاد مرتبط بالمسافة والمكان.

```csharp
_footstepSource.playOnAwake = false;
```

معناها إن الصوت مش هيشتغل تلقائيًا بمجرد بدء اللعبة.

```csharp
_footstepSource.volume = 0.55f;
```

بنحدد مستوى الصوت الافتراضي بقيمة 0.55.

---

# 13. OnDestroy — تنظيف Singleton

```csharp
void OnDestroy()
{
    if (Instance == this) Instance = null;
}
```

الميثود دي بتتنفذ لما الـ Component بيتدمر.

```csharp
if (Instance == this)
```

بنتأكد إن النسخة اللي بتتدمر هي نفسها النسخة المسجلة في Instance.

```csharp
Instance = null;
```

بنمسح الـ Reference علشان مايفضلش بيشير إلى Object تم تدميره.

**ليه الشرط مهم؟**

علشان لو فيه نسخة تانية سجلت نفسها في Instance، تدمير نسخة قديمة مايمسحش الـ Reference الخاص بالنسخة الجديدة.

---

# 14. Update — دورة تحديث اللاعب

```csharp
void Update()
{
    if (Frozen)
    {
        _horizontalVelocity = Vector3.zero;
        CurrentSpeed = 0f;
        NoiseRadius = idleNoise;
        return;
    }

    HandleLook();
    HandleCrouch();
    HandleMovement();
    HandleHeadBob();
    HandleFootsteps();
    UpdateNoise();
}
```

`Update()` بتتنفذ مرة كل Frame.

دي نقطة التجميع الرئيسية لمعظم عمليات التحكم في اللاعب.

## أولًا: فحص Frozen

```csharp
if (Frozen)
```

بنتأكد هل اللاعب متوقف مؤقتًا أم لا.

لو `Frozen = true`:

```csharp
_horizontalVelocity = Vector3.zero;
```

بنصفر السرعة الأفقية.

```csharp
CurrentSpeed = 0f;
```

بنعتبر السرعة الحالية صفر.

```csharp
NoiseRadius = idleNoise;
```

بنرجع مدى الضوضاء لقيمة الوقوف.

```csharp
return;
```

بنوقف تنفيذ بقية Update في الـ Frame الحالي.

ده معناه إن النظر والحركة والانحناء والـ Head Bob وأصوات الخطوات وتحديث الضوضاء مش هيتنفذوا خلال حالة Frozen.

**ملاحظة:** الكود بيوقف الحركة الأفقية في هذه الحالة، لكنه لا يستدعي `CharacterController.Move` لتطبيق الجاذبية أثناء Frozen. كمان لا يعيد ضبط كل المتغيرات الداخلية المرتبطة بالحركة والصوت.

## ثانيًا: تنفيذ وظائف اللاعب

لو اللاعب مش Frozen، بننفذ بالترتيب:

1. `HandleLook()` للتحكم في النظر.
2. `HandleCrouch()` للتحكم في الانحناء.
3. `HandleMovement()` للتحكم في الحركة.
4. `HandleHeadBob()` لتحريك الكاميرا.
5. `HandleFootsteps()` لتشغيل صوت الخطوات.
6. `UpdateNoise()` لتحديث مستوى الضوضاء.

---

# 15. HandleLook — التحكم في النظر

```csharp
void HandleLook()
{
    var look = PlayerInput.Look * GameSettings.Current.mouseSensitivity;
    if (GameSettings.Current.invertY) look.y = -look.y;

    transform.Rotate(Vector3.up, look.x, Space.Self);

    _pitch = Mathf.Clamp(_pitch - look.y, -85f, 85f);
    CameraRig.localRotation = Quaternion.Euler(_pitch, 0f, 0f);
}
```

الميثود دي مسؤولة عن التحكم في اتجاه النظر باستخدام الماوس.

## Step 1 — قراءة حركة الماوس

```csharp
var look = PlayerInput.Look * GameSettings.Current.mouseSensitivity;
```

بنقرأ قيمة النظر من `PlayerInput.Look`.

وبنضربها في Mouse Sensitivity الموجودة في GameSettings.

الهدف إن المستخدم يقدر يتحكم في سرعة استجابة النظر لحركة الماوس.

## Step 2 — Invert Y

```csharp
if (GameSettings.Current.invertY) look.y = -look.y;
```

لو إعداد Invert Y مفعل، بنعكس اتجاه حركة الماوس الرأسية.

يعني اتجاه النظر الرأسي بيتغير حسب اختيار المستخدم.

## Step 3 — دوران جسم اللاعب أفقيًا

```csharp
transform.Rotate(Vector3.up, look.x, Space.Self);
```

بنلف جسم اللاعب حول محور Y.

- `Vector3.up` هو محور الدوران الرأسي.
- `look.x` مقدار الدوران.
- `Space.Self` معناه استخدام المحاور المحلية للـ Transform.

بالتالي حركة الماوس الأفقية بتغير اتجاه جسم اللاعب.

## Step 4 — تحديد زاوية النظر الرأسية

```csharp
_pitch = Mathf.Clamp(_pitch - look.y, -85f, 85f);
```

بنغير زاوية النظر الرأسية بناءً على حركة الماوس.

`Mathf.Clamp` بتضمن إن القيمة تفضل بين -85 و85 درجة.

**ليه؟**

علشان اللاعب مايلفش الكاميرا 360 درجة رأسيًا بطريقة غير طبيعية.

## Step 5 — تطبيق الدوران على CameraRig

```csharp
CameraRig.localRotation = Quaternion.Euler(_pitch, 0f, 0f);
```

بنحول زاوية الـ Pitch إلى Rotation ونطبقها على CameraRig.

`Quaternion.Euler` بتحول زوايا Euler إلى Quaternion Rotation.

هنا:

- X = زاوية النظر الرأسية.
- Y = 0.
- Z = 0.

**النتيجة:**

- الماوس يمين وشمال: جسم اللاعب يلف.
- الماوس فوق وتحت: CameraRig والكاميرا يلفوا رأسيًا.

وده بيفصل حركة النظر الرأسية عن دوران جسم اللاعب الأفقي.

---

# 16. HandleCrouch — نظام الانحناء

```csharp
void HandleCrouch()
{
    bool wantsCrouch = PlayerInput.CrouchHeld;
```

بنقرأ هل زر الانحناء مضغوط حاليًا أم لا.

`wantsCrouch` متغير مؤقت بيحدد هل اللاعب عايز ينحني.

## منع الوقوف تحت السقف

```csharp
if (!wantsCrouch && IsCrouching && Physics.SphereCast(
        transform.position + Vector3.up * 0.4f, _cc.radius * 0.95f,
        Vector3.up, out _, standHeight - 0.5f, ~0, QueryTriggerInteraction.Ignore))
{
    wantsCrouch = true;
}
```

ده جزء مهم جدًا في الكود.

المشكلة اللي بيعالجها:

لو اللاعب كان منحني تحت سقف منخفض، ورفع إيده عن زر Crouch، مينفعش الشخصية تقف وتدخل في السقف.

علشان كده بنستخدم `Physics.SphereCast`.

### Physics.SphereCast

دي عملية Physics بتطلق شكلًا كرويًا في اتجاه معين علشان تتحقق من وجود Collider في الطريق.

الـ Parameters هنا:

1. `transform.position + Vector3.up * 0.4f`

   نقطة بداية الـ SphereCast، أعلى من مركز اللاعب بمقدار 0.4.

2. `_cc.radius * 0.95f`

   نصف قطر الكرة المستخدمة في الفحص.

3. `Vector3.up`

   اتجاه الفحص لأعلى.

4. `out _`

   مكان استقبال معلومات الاصطدام، لكننا مش محتاجينها؛ علشان كده استخدمنا discard operator `_`.

5. `standHeight - 0.5f`

   مسافة الفحص الرأسية.

6. `~0`

   Layer Mask بيشمل كل الـ Layers.

7. `QueryTriggerInteraction.Ignore`

   بيتجاهل الـ Trigger Colliders أثناء الفحص.

لو SphereCast اكتشف عائق فوق اللاعب، بنعمل:

```csharp
wantsCrouch = true;
```

يعني اللاعب يفضل منحني بدل ما يقف ويدخل في السقف.

## تحديث حالة الانحناء

```csharp
IsCrouching = wantsCrouch;
```

بنحدث الحالة الحالية للاعب.

## تحديد القيم المستهدفة

```csharp
float targetHeight = IsCrouching ? crouchHeight : standHeight;
float targetEye = IsCrouching ? crouchEyeHeight : standEyeHeight;
```

استخدمنا Ternary Operator.

لو اللاعب منحني:

- `targetHeight` تساوي crouchHeight.
- `targetEye` تساوي crouchEyeHeight.

غير كده:

- `targetHeight` تساوي standHeight.
- `targetEye` تساوي standEyeHeight.

## تغيير ارتفاع الجسم تدريجيًا

```csharp
_cc.height = Mathf.MoveTowards(_cc.height, targetHeight, Time.deltaTime * 6f);
```

بنغير ارتفاع CharacterController تدريجيًا بدل ما يتغير فجأة.

`Mathf.MoveTowards` بتحرك القيمة الحالية ناحية القيمة المستهدفة بمقدار محدد في كل Frame.

`Time.deltaTime * 6f` بيحدد سرعة الانتقال مع مراعاة الوقت بين الفريمات.

## تحديث مركز الجسم

```csharp
_cc.center = new Vector3(0f, _cc.height * 0.5f, 0f);
```

بنخلي مركز CharacterController في منتصف ارتفاعه تقريبًا.

لما ارتفاع الجسم يقل أثناء Crouching، المركز بيتحرك لأسفل بما يتناسب مع الارتفاع الجديد.

## تغيير ارتفاع الكاميرا

```csharp
_eyeHeight = Mathf.MoveTowards(_eyeHeight, targetEye, Time.deltaTime * 6f);
```

بنغير ارتفاع الكاميرا تدريجيًا بنفس فكرة تغيير ارتفاع الجسم.

---

# 17. HandleMovement — نظام الحركة

```csharp
void HandleMovement()
{
    var input = PlayerInput.Move;
    if (input.sqrMagnitude > 1f) input.Normalize();

    bool wantsSprint = PlayerInput.SprintHeld && !IsCrouching && input.y > 0.1f;
    IsSprinting = wantsSprint && _status != null && _status.TrySpendStamina(Time.deltaTime);

    float targetSpeed = IsCrouching ? crouchSpeed : (IsSprinting ? sprintSpeed : walkSpeed);
    var wish = (transform.right * input.x + transform.forward * input.y) * targetSpeed;

    _horizontalVelocity = Vector3.MoveTowards(_horizontalVelocity, wish, acceleration * Time.deltaTime);
    CurrentSpeed = _horizontalVelocity.magnitude;

    if (_cc.isGrounded && _velocity.y < 0f) _velocity.y = -2f;
    _velocity.y += gravity * Time.deltaTime;

    var motion = _horizontalVelocity + Vector3.up * _velocity.y;
    _cc.Move(motion * Time.deltaTime);

    if (Cam != null)
    {
        float targetFov = GameSettings.Current.fieldOfView + (IsSprinting ? 8f : 0f);
        Cam.fieldOfView = Mathf.Lerp(Cam.fieldOfView, targetFov, Time.deltaTime * 6f);
    }
}
```

دي أهم ميثود مسؤولة عن حركة اللاعب.

## Step 1 — قراءة Input الحركة

```csharp
var input = PlayerInput.Move;
```

بنقرأ اتجاه الحركة من PlayerInput.

القيمة غالبًا Vector2 فيها:

- X للحركة يمين وشمال.
- Y للحركة أمام وخلف.

التأكيد على مصدر القيم وطريقة قراءتها يحتاج مراجعة PlayerInput.cs.

## Step 2 — منع زيادة السرعة القطرية

```csharp
if (input.sqrMagnitude > 1f) input.Normalize();
```

لما اللاعب يضغط أمام ويمين في نفس الوقت، ممكن طول متجه الحركة يبقى أكبر من 1.

وده ممكن يخلي الحركة القطرية أسرع من الحركة في اتجاه واحد.

`Normalize()` بتخلي طول المتجه يساوي 1 مع الاحتفاظ باتجاهه.

استخدمنا `sqrMagnitude` بدل `magnitude` لأننا بنقارن مربع الطول بـ 1، وده بيتجنب حساب الجذر التربيعي.

## Step 3 — تحديد هل اللاعب عايز يجري

```csharp
bool wantsSprint = PlayerInput.SprintHeld && !IsCrouching && input.y > 0.1f;
```

لازم تتحقق ثلاثة شروط:

1. زر Sprint مضغوط.
2. اللاعب مش منحني.
3. اللاعب بيتحرك للأمام بمقدار أكبر من 0.1.

استخدام `input.y > 0.1f` معناه إن اللاعب مش هيجري لمجرد إنه بيتحرك للخلف أو ناحية اليمين واليسار.

## Step 4 — التحقق من الـ Stamina

```csharp
IsSprinting = wantsSprint && _status != null && _status.TrySpendStamina(Time.deltaTime);
```

مش كفاية اللاعب يضغط Sprint؛ لازم يكون عنده Stamina يقدر يصرفها.

الترتيب:

1. `wantsSprint`: اللاعب طلب الجري.
2. `_status != null`: نتأكد إن PlayerStatus موجود.
3. `TrySpendStamina(Time.deltaTime)`: نحاول نخصم Stamina.

لو الشروط كلها اتحققت، `IsSprinting` تبقى true.

**ملاحظة مهمة:** تفاصيل استهلاك الـ Stamina نفسها موجودة في PlayerStatus، ولازم نراجع الميثود هناك علشان نعرف معدل الاستهلاك وشروط النجاح بدقة.

## Step 5 — تحديد السرعة المستهدفة

```csharp
float targetSpeed = IsCrouching ? crouchSpeed : (IsSprinting ? sprintSpeed : walkSpeed);
```

بنختار السرعة حسب حالة اللاعب:

- Crouching: `crouchSpeed`.
- Sprinting: `sprintSpeed`.
- غير كده: `walkSpeed`.

## Step 6 — تحديد اتجاه الحركة

```csharp
var wish = (transform.right * input.x + transform.forward * input.y) * targetSpeed;
```

بنحسب اتجاه الحركة بالنسبة لاتجاه اللاعب.

### transform.right

الاتجاه المحلي ليمين اللاعب.

### transform.forward

الاتجاه المحلي لأمام اللاعب.

### input.x

مقدار الحركة يمين أو شمال.

### input.y

مقدار الحركة أمام أو خلف.

بنضرب الناتج في السرعة المستهدفة علشان نطلع متجه الحركة المطلوب.

## Step 7 — تطبيق Acceleration

```csharp
_horizontalVelocity = Vector3.MoveTowards(_horizontalVelocity, wish, acceleration * Time.deltaTime);
```

بدل ما سرعة اللاعب تتغير فورًا، بنحرك السرعة الحالية تدريجيًا ناحية السرعة المطلوبة.

ده بيخلي الحركة أكثر سلاسة.

## Step 8 — حساب السرعة الحالية

```csharp
CurrentSpeed = _horizontalVelocity.magnitude;
```

بنحسب طول متجه السرعة الأفقية.

القيمة دي بتستخدم لاحقًا في:

- Head Bob.
- Footsteps.
- Noise System.

## Step 9 — التعامل مع الأرض والجاذبية

```csharp
if (_cc.isGrounded && _velocity.y < 0f) _velocity.y = -2f;
```

`_cc.isGrounded` بتحدد هل CharacterController ملامس للأرض أم لا.

لو اللاعب على الأرض وسرعته الرأسية سالبة، بنخليها -2.

**ليه مش صفر؟**

القيمة السالبة البسيطة بتساعد CharacterController يحافظ على ملامسة الأرض بشكل مستقر، خصوصًا عند الانتقال بين الأسطح.

بعدها:

```csharp
_velocity.y += gravity * Time.deltaTime;
```

بنطبق الجاذبية على السرعة الرأسية مع مراعاة الوقت.

## Step 10 — حساب الحركة النهائية

```csharp
var motion = _horizontalVelocity + Vector3.up * _velocity.y;
```

بنجمع:

- الحركة الأفقية.
- الحركة الرأسية الناتجة عن الجاذبية.

وبكده بنحصل على متجه الحركة النهائي.

```csharp
_cc.Move(motion * Time.deltaTime);
```

بنحرك CharacterController باستخدام الحركة النهائية مضروبة في الزمن بين الفريمات.

`CharacterController.Move` بيتعامل مع التصادمات أثناء الحركة.

## Step 11 — تغيير Field Of View أثناء Sprint

```csharp
if (Cam != null)
```

بنتأكد إن الكاميرا موجودة.

```csharp
float targetFov = GameSettings.Current.fieldOfView + (IsSprinting ? 8f : 0f);
```

لو اللاعب بيجري، بنضيف 8 درجات إلى Field Of View الأساسي.

لو مش بيجري، بنرجع للقيمة الأساسية.

```csharp
Cam.fieldOfView = Mathf.Lerp(Cam.fieldOfView, targetFov, Time.deltaTime * 6f);
```

بنغير مجال الرؤية تدريجيًا باستخدام `Mathf.Lerp`.

ده بيخلي الإحساس بالسرعة أكبر أثناء الجري، بدل ما مجال الرؤية يتغير فجأة.

---

# 18. HandleHeadBob — حركة الكاميرا أثناء المشي

```csharp
void HandleHeadBob()
{
    float bobAmount = 0f, bobSpeed = 0f;

    if (GameSettings.Current.headBob && CurrentSpeed > 0.15f && _cc.isGrounded)
    {
        bobSpeed = IsSprinting ? 13f : (IsCrouching ? 6f : 8.5f);
        bobAmount = IsSprinting ? 0.075f : (IsCrouching ? 0.02f : 0.04f);
        _bobTimer += Time.deltaTime * bobSpeed;
    }
    else
    {
        _bobTimer = Mathf.MoveTowards(_bobTimer, 0f, Time.deltaTime * 6f);
    }

    float vertical = Mathf.Sin(_bobTimer) * bobAmount;
    float horizontal = Mathf.Cos(_bobTimer * 0.5f) * bobAmount * 0.6f;

    CameraRig.localPosition = Vector3.Lerp(
        CameraRig.localPosition,
        new Vector3(horizontal, _eyeHeight + vertical, 0f),
        Time.deltaTime * 12f);
}
```

الميثود دي مسؤولة عن تحريك الكاميرا بشكل بسيط أثناء حركة اللاعب.

الهدف إن الكاميرا تحاكي حركة الرأس الطبيعية أثناء المشي والجري.

## Step 1 — المتغيرات الأولية

```csharp
float bobAmount = 0f, bobSpeed = 0f;
```

- `bobAmount`: مقدار حركة الكاميرا.
- `bobSpeed`: سرعة حركة الكاميرا.

## Step 2 — التحقق من شروط الحركة

```csharp
if (GameSettings.Current.headBob && CurrentSpeed > 0.15f && _cc.isGrounded)
```

لازم تتحقق ثلاثة شروط:

1. إعداد Head Bob مفعل.
2. اللاعب بيتحرك بسرعة أكبر من 0.15.
3. اللاعب ملامس للأرض.

## Step 3 — تحديد سرعة الحركة

```csharp
bobSpeed = IsSprinting ? 13f : (IsCrouching ? 6f : 8.5f);
```

- Sprinting: سرعة 13.
- Crouching: سرعة 6.
- Walking: سرعة 8.5.

## Step 4 — تحديد مقدار الحركة

```csharp
bobAmount = IsSprinting ? 0.075f : (IsCrouching ? 0.02f : 0.04f);
```

- Sprinting: حركة أكبر.
- Crouching: حركة أقل.
- Walking: حركة متوسطة.

## Step 5 — تحديث العداد

```csharp
_bobTimer += Time.deltaTime * bobSpeed;
```

بنزود العداد حسب الوقت وسرعة حركة الكاميرا.

## Step 6 — إيقاف الحركة تدريجيًا

```csharp
_bobTimer = Mathf.MoveTowards(_bobTimer, 0f, Time.deltaTime * 6f);
```

لو اللاعب مش بيتحرك بالشكل المطلوب، بنرجع العداد تدريجيًا للصفر.

## Step 7 — استخدام Sin وCos

```csharp
float vertical = Mathf.Sin(_bobTimer) * bobAmount;
```

بنستخدم Sine علشان نحصل على حركة رأسية ناعمة ومتكررة.

```csharp
float horizontal = Mathf.Cos(_bobTimer * 0.5f) * bobAmount * 0.6f;
```

بنستخدم Cosine لإضافة حركة أفقية بسيطة.

## Step 8 — تطبيق الحركة على الكاميرا

```csharp
CameraRig.localPosition = Vector3.Lerp(
    CameraRig.localPosition,
    new Vector3(horizontal, _eyeHeight + vertical, 0f),
    Time.deltaTime * 12f);
```

بنحرك CameraRig تدريجيًا ناحية الموقع المطلوب.

- X: الحركة الأفقية.
- Y: ارتفاع العين مع حركة Head Bob.
- Z: يظل صفرًا.

استخدمنا `Vector3.Lerp` علشان الانتقال يكون سلس.

---

# 19. HandleFootsteps — أصوات الخطوات

```csharp
void HandleFootsteps()
{
    if (!_cc.isGrounded || CurrentSpeed < 0.15f)
    {
        _distanceSinceStep = 0f;
        return;
    }

    _distanceSinceStep += CurrentSpeed * Time.deltaTime;
    float stride = IsCrouching ? 1.1f : (IsSprinting ? 2.0f : 1.5f);
    if (_distanceSinceStep < stride) return;

    _distanceSinceStep = 0f;
    _stepVariant = (_stepVariant + 1) % 4;

    _footstepSource.pitch = Random.Range(0.9f, 1.12f);
    _footstepSource.volume = IsCrouching ? 0.18f : (IsSprinting ? 0.7f : 0.45f);
    _footstepSource.PlayOneShot(ProceduralAudio.Footstep(_stepVariant));
}
```

الميثود دي مسؤولة عن تشغيل صوت الخطوات حسب حركة اللاعب.

## Step 1 — التحقق من الحركة والأرض

```csharp
if (!_cc.isGrounded || CurrentSpeed < 0.15f)
```

لو اللاعب مش على الأرض أو سرعته قليلة جدًا:

```csharp
_distanceSinceStep = 0f;
return;
```

بنصفر المسافة ونخرج من الميثود.

## Step 2 — حساب المسافة المقطوعة

```csharp
_distanceSinceStep += CurrentSpeed * Time.deltaTime;
```

بنحسب المسافة اللي قطعها اللاعب منذ آخر خطوة.

الفكرة إن توقيت الخطوات بيعتمد على المسافة المقطوعة، مش مجرد عداد زمني ثابت.

## Step 3 — تحديد المسافة بين الخطوات

```csharp
float stride = IsCrouching ? 1.1f : (IsSprinting ? 2.0f : 1.5f);
```

المسافة المطلوبة قبل تشغيل الخطوة التالية:

- Crouching: 1.1.
- Sprinting: 2.0.
- Walking: 1.5.

## Step 4 — التحقق من وصول المسافة

```csharp
if (_distanceSinceStep < stride) return;
```

لو اللاعب لسه ماقطعش المسافة المطلوبة، بنخرج من الميثود من غير تشغيل صوت.

## Step 5 — إعادة ضبط المسافة

```csharp
_distanceSinceStep = 0f;
```

بعد الوصول للمسافة المطلوبة، بنبدأ حساب المسافة من جديد.

## Step 6 — اختيار Variation للصوت

```csharp
_stepVariant = (_stepVariant + 1) % 4;
```

بنغير رقم نوع الخطوة بين 0 و3.

استخدام `% 4` بيخلي القيم تلف بالشكل ده:

0 → 1 → 2 → 3 → 0

وده بيساعد على تنويع أصوات الخطوات بدل تكرار نفس الصوت دائمًا.

## Step 7 — تغيير Pitch

```csharp
_footstepSource.pitch = Random.Range(0.9f, 1.12f);
```

بنغير طبقة الصوت بشكل عشوائي بسيط.

ده بيخلي أصوات الخطوات أقل تكرارًا وميكانيكية.

## Step 8 — تحديد مستوى الصوت

```csharp
_footstepSource.volume = IsCrouching ? 0.18f : (IsSprinting ? 0.7f : 0.45f);
```

- Crouching: صوت منخفض 0.18.
- Sprinting: صوت مرتفع 0.7.
- Walking: صوت متوسط 0.45.

## Step 9 — تشغيل الصوت

```csharp
_footstepSource.PlayOneShot(ProceduralAudio.Footstep(_stepVariant));
```

بنطلب من ProceduralAudio الصوت المناسب حسب رقم الـ Variant.

وبعدين بنشغله باستخدام `PlayOneShot`.

الميزة إن `PlayOneShot` بتشغل الصوت من غير ما نحتاج نغير AudioClip الأساسي للـ AudioSource.

---

# 20. UpdateNoise — تحديث مدى الضوضاء

```csharp
void UpdateNoise()
{
    float target;
    if (CurrentSpeed < 0.15f) target = idleNoise;
    else if (IsCrouching) target = crouchNoise;
    else if (IsSprinting) target = sprintNoise;
    else target = walkNoise;

    if (_status != null && _status.IsHoldingBreath) target *= 0.35f;

    NoiseRadius = Mathf.Lerp(NoiseRadius, target, Time.deltaTime * 8f);
}
```

دي من أهم الميثودز في المشروع؛ لأنها بتربط حركة اللاعب بنظام اكتشاف الـ Entity.

## Step 1 — تحديد مستوى الضوضاء المستهدف

```csharp
float target;
```

بننشئ متغير هيحتفظ بمدى الضوضاء المطلوب.

بعدها بنحدد قيمته حسب حالة اللاعب.

```csharp
if (CurrentSpeed < 0.15f) target = idleNoise;
```

لو اللاعب واقف أو حركته قليلة جدًا، الضوضاء بتكون idleNoise.

```csharp
else if (IsCrouching) target = crouchNoise;
```

لو اللاعب بيتحرك وهو منحني، بنستخدم crouchNoise.

```csharp
else if (IsSprinting) target = sprintNoise;
```

لو اللاعب بيجري، بنستخدم sprintNoise.

```csharp
else target = walkNoise;
```

في غير الحالات السابقة، بنعتبر اللاعب بيمشي عادي.

**ترتيب الشروط مهم:** الوقوف بيتفحص أولًا، ثم الانحناء، ثم الجري، ثم المشي.

## Step 2 — تأثير حبس النفس

```csharp
if (_status != null && _status.IsHoldingBreath) target *= 0.35f;
```

بنتأكد إن PlayerStatus موجود وإن اللاعب حابس نفسه.

لو الشرط اتحقق، بنضرب الضوضاء في 0.35.

يعني الضوضاء المستهدفة بتبقى 35% من قيمتها الأصلية.

مثال:

لو اللاعب بيجري والـ sprintNoise يساوي 22:

22 × 0.35 = 7.7

وده بيقلل مدى الضوضاء أثناء حبس النفس.

لكن حبس النفس مرتبط باستهلاك Breath Meter، وتفاصيل الاستهلاك موجودة في PlayerStatus.

## Step 3 — تحديث NoiseRadius تدريجيًا

```csharp
NoiseRadius = Mathf.Lerp(NoiseRadius, target, Time.deltaTime * 8f);
```

بنغير قيمة NoiseRadius تدريجيًا ناحية القيمة المستهدفة.

ليه استخدمنا Lerp؟

علشان مدى الضوضاء مايتغيرش فجأة عند الانتقال من المشي للجري أو العكس.

**مثال:**

لو NoiseRadius الحالية 9 والهدف 22، القيمة هتبدأ تزيد تدريجيًا لحد ما تقرب من 22.

**النتيجة:**

الـ Entity يقدر يستخدم NoiseRadius لتحديد هل اللاعب داخل نطاق سماعه أم لا.

لكن لازم نراجع Entity.cs وNoiseSystem.cs علشان نعرف بالضبط إزاي بيتم استقبال القيمة واستخدامها في اكتشاف اللاعب.

---

# 21. Complete Player Workflow — تسلسل عمل اللاعب

لما اللعبة تنشئ اللاعب:

1. `Create()` بينشئ GameObject باسم Player.
2. بيضيف CharacterController.
3. بيضيف PlayerStatus.
4. بيضيف PlayerController.
5. بينشئ CameraRig.
6. بينشئ MainCamera.
7. بيضيف Interactor.
8. بينشئ Flashlight ويربطه بالكاميرا.

بعد إنشاء اللاعب، Unity بيشغل Lifecycle Methods الخاصة بالـ Components.

أثناء اللعب:

1. `Update()` بتقرأ حالة Frozen.
2. لو اللاعب مش متوقف، بيتم قراءة Input النظر.
3. بيتم تحديث وضع Crouch.
4. بيتم حساب Sprint والتحقق من Stamina.
5. بيتم تطبيق الحركة والجاذبية.
6. بيتم تحريك الكاميرا باستخدام Head Bob.
7. بيتم تشغيل صوت الخطوات عند قطع المسافة المطلوبة.
8. بيتم تحديث NoiseRadius حسب حالة اللاعب.

---

# 22. Important Unity Concepts Used

| Concept | Purpose |
|---|---|
| MonoBehaviour | ربط الكلاس بنظام Components في Unity |
| RequireComponent | ضمان وجود Component مطلوب |
| GameObject | إنشاء Objects داخل المشهد |
| Transform | التحكم في الموقع والدوران والـ Parent |
| CharacterController | حركة اللاعب والتعامل مع التصادم |
| Camera | عرض منظور اللاعب |
| AudioSource | تشغيل أصوات الخطوات |
| AudioListener | استقبال الصوت من منظور الكاميرا |
| Vector3 | تمثيل الاتجاهات والمواقع ثلاثية الأبعاد |
| Vector2 | تمثيل Input الحركة والنظر |
| Quaternion | تمثيل الدوران |
| Mathf.Clamp | حصر قيمة داخل نطاق |
| Mathf.Lerp | الانتقال التدريجي بين قيمتين |
| Mathf.MoveTowards | تحريك قيمة ناحية هدف بمقدار محدد |
| Mathf.Sin | إنشاء حركة دورية ناعمة |
| Mathf.Cos | إنشاء حركة دورية |
| Time.deltaTime | مراعاة الزمن بين الفريمات |
| Physics.SphereCast | فحص وجود عائق في اتجاه معين |
| Random.Range | اختيار قيمة عشوائية |
| PlayOneShot | تشغيل AudioClip دون استبدال الـ Clip الأساسي |

---

# 23. Important Technical Notes — ملاحظات للمراجعة

1. `PlayerController.Create()` بيعتمد على `GameSettings.Current`، فلازم إعدادات اللعبة تكون مهيأة قبل إنشاء اللاعب، وإلا ممكن يحصل NullReferenceException.

2. `PlayerController.Awake()` بيعتمد على وجود `CharacterController` و`PlayerStatus` على نفس GameObject.

3. الكود بيضيف PlayerStatus قبل PlayerController عمدًا، لأن PlayerController بيحتاجه داخل Awake.

4. `Flashlight.Attach(player)` بيعتمد على أن `player.Cam` اتجهز بالفعل قبل استدعائه.

5. `PlayerInput` هو مصدر بيانات الحركة والنظر والأزرار، ولازم مراجعة PlayerInput.cs لفهم نظام قراءة الإدخال بالكامل.

6. `PlayerStatus` مسؤول عن تفاصيل الـ Stamina وحبس النفس، ولازم مراجعته لفهم استهلاك الموارد بالكامل.

7. `ProceduralAudio` مسؤول عن توفير أصوات الخطوات، ولازم مراجعة كوده لفهم طريقة إنشاء الصوت والـ Variants.

8. `NoiseRadius` هو المخرج الأساسي من ناحية تفاعل حركة اللاعب مع نظام سماع الـ Entity، لكن طريقة استخدامه الفعلية لازم تتراجع داخل Entity وNoiseSystem.

9. `Frozen` بيمنع تنفيذ باقي عمليات Update، لكنه لا يوقف كل الأنظمة الخارجية تلقائيًا، ولا يوقف بالضرورة أي صوت بدأ تشغيله قبل التجميد.

10. لا يوجد Jump في نظام الحركة الحالي. ده قرار تصميمي مقصود لتقليل حرية الحركة الرأسية والحفاظ على التوتر في لعبة الرعب.

---

# 24. Viva Questions — أسئلة متوقعة في المناقشة

### Q1: What is the main responsibility of PlayerController?

**Answer:**

It controls the player's first-person movement, camera rotation, crouching, sprinting, gravity, head bob, footsteps, and noise radius.

### Q2: Why did you use CharacterController instead of Rigidbody?

**Answer:**

CharacterController provides controlled character movement and collision handling without requiring a physics-driven Rigidbody movement system.

### Q3: Why did you separate CameraRig from the Player GameObject?

**Answer:**

To separate horizontal body rotation from vertical camera rotation, allowing independent control of yaw and pitch.

### Q4: Why is there no Jump functionality?

**Answer:**

The game is designed as a horror experience. Removing jumping limits vertical movement and helps preserve the intended tension and enemy threat.

### Q5: What is the purpose of RequireComponent?

**Answer:**

It ensures that the GameObject containing PlayerController also has the required CharacterController component.

### Q6: Why do you use Time.deltaTime?

**Answer:**

To make movement, gravity, and time-dependent calculations consistent across different frame rates.

### Q7: What is the purpose of MoveTowards?

**Answer:**

It gradually moves a value toward a target at a controlled rate, which helps create smooth acceleration and transitions.

### Q8: What is the difference between Lerp and MoveTowards?

**Answer:**

Lerp interpolates between two values using a factor, while MoveTowards moves toward a target by a maximum specified amount per call.

### Q9: Why do you use SphereCast in HandleCrouch?

**Answer:**

To detect obstacles above the player before allowing them to stand up, preventing the character from clipping through ceilings.

### Q10: How does Sprint affect gameplay?

**Answer:**

Sprint increases movement speed, consumes stamina, increases footstep volume, and increases the player's noise radius.

### Q11: How does crouching affect gameplay?

**Answer:**

Crouching reduces movement speed, lowers the player's height, reduces footstep volume, and decreases the noise radius.

### Q12: What is NoiseRadius?

**Answer:**

It represents the current noise detection radius generated by the player's movement and actions. It can be used by the entity's hearing system to detect the player.

### Q13: Why do you use Mathf.Lerp in UpdateNoise?

**Answer:**

To make changes in the player's noise radius gradual rather than instantaneous.

### Q14: What is Head Bob?

**Answer:**

It is a camera movement effect that simulates natural head motion while walking, sprinting, or crouching.

### Q15: Why do you use different footstep variants?

**Answer:**

To reduce repetitive audio and make footsteps sound more natural.

### Q16: What is the purpose of PlayerStatus?

**Answer:**

PlayerController uses PlayerStatus to check and consume stamina during sprinting and to check whether the player is holding their breath.

### Q17: Why is PlayerStatus added before PlayerController?

**Answer:**

Because PlayerController retrieves PlayerStatus inside Awake. Adding PlayerStatus first ensures that the required component exists when PlayerController initializes.

### Q18: What happens when Frozen is true?

**Answer:**

The controller resets horizontal velocity and current speed, sets the noise radius to the idle value, and skips the remaining player update operations.

---

# 25. Final Summary

`PlayerController.cs` هو المسؤول الأساسي عن تجربة التحكم في شخصية اللاعب داخل Hollowmere.

الكلاس بيجمع بين أنظمة الحركة والكاميرا والصوت والضوضاء في مكان واحد، وبيوفر البيانات اللي باقي أنظمة اللعبة ممكن تعتمد عليها.

أهم نقطة في تصميمه إن حركة اللاعب مرتبطة مباشرة بأسلوب اللعب:

- Sprint أسرع لكنه يستهلك Stamina ويصدر ضوضاء أعلى.
- Crouch أبطأ لكنه يقلل الضوضاء.
- Holding Breath يقلل الضوضاء مقابل استهلاك مورد مرتبط بالتنفس.
- NoiseRadius بيوفر قيمة يمكن لنظام الـ Entity استخدامها لاكتشاف اللاعب.

وبالتالي PlayerController مش مجرد Movement Script، لكنه جزء أساسي من تصميم تجربة الرعب والتخفي في Hollowmere.
