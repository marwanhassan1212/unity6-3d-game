# Entity.cs — Enemy AI System

## 1. وظيفة السكريبت

السكريبت مسؤول عن إنشاء العدو والتحكم في سلوكه داخل اللعبة.

العدو مش بيتحرك بشكل عشوائي فقط، لكنه بيستخدم:
- **Finite State Machine (FSM):** للتحكم في حالات وسلوك العدو.
- **A* Pathfinding:** لحساب المسارات داخل الخريطة.
- **Vision System:** لاكتشاف اللاعب عن طريق الرؤية.
- **Hearing System:** لاكتشاف اللاعب عن طريق الصوت.
- **Procedural Construction:** لبناء شكل العدو برمجيًا.
- **Audio System:** لتشغيل صوت الزمجرة والصرخة.

الفكرة الأساسية إن العدو يكون مخيف، لكن عادل؛ يعني اللاعب يقدر يعرف إنه قريب من خلال الصوت، والعدو ماينتقلش فجأة لمكان اللاعب.

---

## 2. Namespaces

```csharp
using System.Collections.Generic;
using Hollowmere.Core;
using Hollowmere.Gen;
using Hollowmere.Interact;
using Hollowmere.Player;
using UnityEngine;
```

- `System.Collections.Generic`: لاستخدام `List<T>` لتخزين نقاط الدوريات والمسار.
- `Hollowmere.Core`: للوصول إلى `GameManager`.
- `Hollowmere.Gen`: للوصول إلى `LevelGrid` وبيانات المرحلة والخامات والصوت.
- `Hollowmere.Interact`: للتعامل مع `HidingSpot`.
- `Hollowmere.Player`: للوصول إلى أنظمة اللاعب.
- `UnityEngine`: لاستخدام Unity Classes مثل `MonoBehaviour`, `Transform`, `Vector3`, `Physics` وغيرها.

## 3. EntityState — حالات العدو

```csharp
public enum EntityState
{
    Patrol,
    Investigate,
    Chase,
    Search
}
```

استخدمنا `enum` لتعريف الحالات الممكنة للعدو.

**ليه؟**

بدل ما نستخدم Strings ونكتب أسماء الحالات كل مرة، بنحدد مجموعة ثابتة من الاختيارات.

الحالات الأربع:

| الحالة | الوظيفة |
|---|---|
| Patrol | العدو بيتحرك في الخريطة ويدور على اللاعب. |
| Investigate | العدو بيتجه لمصدر صوت أو مكان مشتبه فيه. |
| Chase | العدو بيطارد اللاعب بعد اكتشافه. |
| Search | العدو بيدور حول آخر مكان معروف للاعب بعد فقدان رؤيته. |

الانتقال بين الحالات بيحصل حسب الظروف اللي بيكتشفها العدو.

## 4. تعريف Class Entity

```csharp
public class Entity : MonoBehaviour
{
    public static Entity Instance { get; private set; }
```

- `Entity`: اسم Class المسؤول عن العدو.
- `MonoBehaviour`: بيسمح للسكريبت يشتغل داخل Unity ويستخدم دوال زي `Awake`, `Start`, `Update`.
- `Instance`: مرجع ثابت للعدو الحالي، بحيث باقي الأنظمة تقدر توصل له بسهولة.
- `private set`: يسمح بقراءة القيمة من خارج الكلاس، لكن تعديلها بيكون من داخله فقط.

الأسلوب ده اسمه Singleton-like access، لكنه مش Singleton كامل؛ لأن مفيش منع صريح لإنشاء أكثر من Entity.

---

## 5. Movement Settings — إعدادات الحركة

```csharp
[Header("Movement")]
public float patrolSpeed = 1.7f;
public float investigateSpeed = 2.4f;
public float chaseSpeed = 4.3f;
public float turnSpeed = 8f;
```

القيم دي بتحدد سرعة العدو حسب حالته:

- `patrolSpeed`: سرعة الحركة أثناء Patrol.
- `investigateSpeed`: سرعة التحرك أثناء Investigate وSearch.
- `chaseSpeed`: سرعة المطاردة.
- `turnSpeed`: سرعة دوران العدو ناحية اتجاه الحركة.

**مثال:** لو العدو في Patrol هيتحرك بسرعة 1.7، لكن لما يدخل Chase سرعته هتزيد إلى 4.3.

## 6. Vision Settings — إعدادات الرؤية

```csharp
[Header("Vision")]
public float viewAngle = 110f;
public float viewDistanceLit = 26f;
public float viewDistanceDark = 7.5f;
public float flashlightVisibilityBonus = 14f;
```

- `viewAngle`: زاوية الرؤية الكاملة للعدو، وهي 110 درجات.
- `viewDistanceLit`: مدى الرؤية في الإضاءة الجيدة.
- `viewDistanceDark`: مدى الرؤية في الظلام.
- `flashlightVisibilityBonus`: زيادة مدى الرؤية لما اللاعب يشغل الكشاف.

يعني العدو بيشوف أبعد في الأماكن المضاءة، وكمان الكشاف ممكن يخلي اللاعب أسهل في الاكتشاف.

## 7. Float Settings — حركة الطفو

```csharp
[Header("Float")]
public float hoverHeight = 0.22f;
public float bobAmplitude = 0.10f;
public float bobSpeed = 1.6f;
public float chaseBobSpeedMultiplier = 2.6f;
public float chaseBobAmplitudeMultiplier = 1.8f;
```

القيم دي مسؤولة عن حركة العدو المرئية:

- `hoverHeight`: ارتفاع الجسم عن نقطة الأصل.
- `bobAmplitude`: مقدار الاهتزاز لأعلى وأسفل.
- `bobSpeed`: سرعة الاهتزاز الأساسية.
- `chaseBobSpeedMultiplier`: معامل زيادة سرعة الاهتزاز أثناء المطاردة.
- `chaseBobAmplitudeMultiplier`: معامل زيادة شدة الاهتزاز أثناء المطاردة.

الهدف إن حركة العدو تبقى هادئة أثناء Patrol وأكثر اضطرابًا أثناء Chase.

## 8. Behaviour Settings — إعدادات السلوك

```csharp
[Header("Behaviour")]
public float killDistance = 1.35f;
public float loseSightGrace = 3.5f;
public float searchDuration = 12f;
```

- `killDistance`: المسافة اللي عندها العدو يمسك اللاعب.
- `loseSightGrace`: المدة اللي يسمح فيها العدو بفقدان رؤية اللاعب قبل الانتقال إلى Search.
- `searchDuration`: المدة اللي يفضل فيها العدو يبحث قبل العودة إلى Patrol.

مثال: لو العدو فقد رؤية اللاعب، مش هيتوقف عن المطاردة فورًا، لكنه هينتظر 3.5 ثانية.

## 9. Properties — معلومات حالة العدو

```csharp
public EntityState State { get; private set; } = EntityState.Patrol;
public bool IsChasing => State == EntityState.Chase;
public Vector3 LastKnownPlayerPosition { get; private set; }
```

- `State`: الحالة الحالية للعدو، وتبدأ بـ Patrol.
- `IsChasing`: خاصية بترجع `true` لو العدو في حالة Chase.
- `LastKnownPlayerPosition`: آخر موقع معروف للاعب.

السطر:

```csharp
public bool IsChasing => State == EntityState.Chase;
```

اسمه Expression-bodied Property، وبيختصر كتابة Property عادية.

يعني بدل ما نخزن قيمة IsChasing ونحدثها كل مرة، بنحسبها مباشرة من State.

## 10. Private Variables — المتغيرات الداخلية

```csharp
LevelGrid _grid;
List<Vector3> _patrolPoints;
readonly List<Vector3> _path = new List<Vector3>();
int _pathIndex;
```

- `_grid`: شبكة الحركة المستخدمة في حساب المسارات.
- `_patrolPoints`: قائمة الأماكن اللي العدو ممكن يعمل فيها Patrol.
- `_path`: المسار الحالي اللي العدو هيمشي عليه.
- `_pathIndex`: رقم النقطة الحالية داخل المسار.

```csharp
float _repathTimer;
float _lostSightTimer;
float _searchTimer;
Vector3 _target;
```

- `_repathTimer`: للتحكم في توقيت إعادة حساب المسار.
- `_lostSightTimer`: لحساب مدة فقدان رؤية اللاعب.
- `_searchTimer`: لحساب مدة البحث.
- `_target`: الموقع المستهدف حاليًا.

```csharp
AudioSource _growl;
Transform _eyes;
Transform _rig;
float _bobPhase;
```

- `_growl`: AudioSource المسؤول عن صوت الزمجرة.
- `_eyes`: مرجع لموضع رأس العدو، ومنه تبدأ Raycast الخاصة بالرؤية.
- `_rig`: الجزء المرئي من جسم العدو.
- `_bobPhase`: المرحلة الحالية لحركة الاهتزاز.

---

## 11. Enemy Proportions — أبعاد جسم العدو

```csharp
const float TotalHeight = 2.30f;
const float HeadSize = 0.45f;
const float BodyWidth = 0.75f;
const float BodyHeight = 1.15f;
const float BodyDepth = 0.40f;
const float ArmThick = 0.16f;
const float ArmLength = 1.00f;
```

استخدمنا `const` لأن دي أبعاد ثابتة لتكوين جسم العدو.

- `TotalHeight`: الارتفاع الكلي.
- `HeadSize`: حجم الرأس.
- `BodyWidth`: عرض الجسم.
- `BodyHeight`: ارتفاع الجسم.
- `BodyDepth`: عمق الجسم.
- `ArmThick`: سمك الذراع.
- `ArmLength`: طول الذراع.

بعد كده بنحسب أماكن أجزاء الجسم:

```csharp
const float BodyBaseY = TotalHeight - HeadSize - BodyHeight;
const float BodyY = BodyBaseY + BodyHeight * 0.5f;
const float ShoulderY = BodyBaseY + BodyHeight;
const float HeadY = ShoulderY + HeadSize * 0.5f;
const float ArmX = BodyWidth * 0.5f + ArmThick * 0.5f;
```

بدل ما نحدد مكان كل جزء يدويًا، بنحسبه اعتمادًا على أبعاد الجسم.

مثلاً `HeadY` بيحدد ارتفاع الرأس بناءً على مكان الكتفين ونصف حجم الرأس.

ده بيخلي تصميم الجسم مترابط، ولو غيرنا أبعاد الجسم الحسابات تتحدث تلقائيًا.

## 12. Face Constants — أبعاد الوجه

```csharp
const float EyeX = 0.105f;
const float EyeY = 0.075f;
const float EyeWidth = 0.100f;
const float EyeHeight = 0.085f;
const float MouthY = -0.090f;
const float MouthWidth = 0.360f;
const float MouthCurve = 0.045f;
const float ToothHeight = 0.080f;
const int TeethCount = 11;
```

القيم دي بتحدد شكل وجه العدو:

- `EyeX`: المسافة الأفقية لمكان العينين.
- `EyeY`: ارتفاع العينين.
- `EyeWidth` و`EyeHeight`: أبعاد العين.
- `MouthY`: ارتفاع الفم.
- `MouthWidth`: عرض الابتسامة.
- `MouthCurve`: مقدار ارتفاع أطراف الابتسامة.
- `ToothHeight`: ارتفاع الأسنان.
- `TeethCount`: عدد الأسنان.

الوجه بيتكون من أجزاء هندسية بسيطة، لكن ترتيبها بيدي العدو شكل مخيف.

---

# 13. Spawn() — إنشاء العدو

```csharp
public static Entity Spawn(LevelData level)
{
    var go = new GameObject("Entity");
    go.transform.position = level.EntitySpawn;
```

دي Static Method مسؤولة عن إنشاء العدو.

- `level`: بيانات المرحلة الحالية.
- `new GameObject`: إنشاء GameObject جديد باسم Entity.
- `level.EntitySpawn`: تحديد مكان ظهور العدو.

### إنشاء Collider

```csharp
var capsule = go.AddComponent<CapsuleCollider>();
capsule.height = TotalHeight;
capsule.radius = 0.40f;
capsule.center = new Vector3(0f, TotalHeight * 0.5f, 0f);
capsule.isTrigger = true;
```

بنضيف CapsuleCollider على العدو.

- `height`: ارتفاع الـ Collider.
- `radius`: نصف قطره.
- `center`: مركزه المحلي.
- `isTrigger = true`: يخليه Trigger بدل ما يكون Collider تصادمي عادي.

العدو مش بيستخدم الـ Collider لدفع اللاعب؛ قرار الإمساك باللاعب بيتحدد عن طريق المسافة.

### إنشاء Rig

```csharp
var rig = Pivot(go.transform, "Rig", Vector3.zero);
```

بننشئ Transform اسمه Rig تحت العدو.

كل أجزاء الجسم المرئية هتكون داخله، علشان نقدر نحرك الشكل كله لأعلى وأسفل من غير ما نغير مكان الجذر الأساسي للعدو.

### إنشاء خامة الجسم

```csharp
var skin = ProceduralMaterials.Flat(
    new Color(0.045f, 0.04f, 0.05f), 0.05f);
```

بنستخدم `ProceduralMaterials.Flat` لإنشاء Material بلون داكن.

### إنشاء الجسم

```csharp
Part(rig, "Body", new Vector3(0f, BodyY, 0f),
    new Vector3(BodyWidth, BodyHeight, BodyDepth), skin);
```

بنستدعي `Part()` لإنشاء Cube يمثل جسم العدو.

بنمرر:
1. الـ Parent.
2. الاسم.
3. الموقع المحلي.
4. الحجم.
5. الخامة.

### إنشاء الرأس

```csharp
var headPivot = Pivot(rig, "HeadPivot", new Vector3(0f, HeadY, 0f));
Part(headPivot, "HeadMesh", Vector3.zero, Vector3.one * HeadSize, skin);
BuildFace(headPivot);
```

بننشئ HeadPivot مستقل، وبعدها نضيف الرأس والوجه.

وجود Pivot مستقل يسمح بتدوير الرأس بشكل منفصل عن الجسم.

### إنشاء الذراعين

```csharp
var armL = Pivot(rig, "ArmLeftPivot", new Vector3(-ArmX, ShoulderY, 0f));
Part(armL, "ArmLeftMesh", new Vector3(0f, -ArmLength * 0.5f, 0f),
    new Vector3(ArmThick, ArmLength, ArmThick), skin);
```

بننشئ الذراع الأيسر، ونثبت نقطة ارتكازه عند الكتف.

بنكرر نفس الفكرة للذراع الأيمن.

### إضافة Entity Component

```csharp
var entity = go.AddComponent<Entity>();
entity._grid = level.Grid;
entity._patrolPoints = new List<Vector3>(level.PatrolPoints);
entity._rig = rig;
entity._eyes = headPivot;
return entity;
```

بعد تكوين الشكل بنضيف السكريبت نفسه على GameObject.

وبنربطه ببيانات المرحلة:
- `_grid`: شبكة الحركة.
- `_patrolPoints`: نقاط الدوريات.
- `_rig`: الشكل المرئي.
- `_eyes`: نقطة بداية الرؤية.

وفي النهاية بنرجع كائن Entity الجديد.

---

# 14. BuildFace() — بناء وجه العدو

```csharp
static void BuildFace(Transform head)
{
    float front = HeadSize * 0.5f + 0.005f;
```

الدالة دي مسؤولة عن إنشاء العينين والأسنان على الرأس.

`front` بيحدد المسافة الأمامية لسطح الرأس علشان أجزاء الوجه تظهر فوقه بقليل.

### إنشاء الخامات

```csharp
var glow = ProceduralMaterials.Emissive(
    new Color(0.95f, 0.94f, 0.90f), 2.0f);

var iris = ProceduralMaterials.Flat(
    new Color(0.02f, 0.02f, 0.025f), 0f);
```

- `glow`: خامة مضيئة للعينين والأسنان.
- `iris`: خامة داكنة لحدقة العين.

`Emissive` بتخلي الخامة تصدر مظهرًا مضيئًا، لكنها مش بالضرورة تنور البيئة المحيطة.

### إنشاء العينين

```csharp
for (int i = 0; i < 2; i++)
{
    float side = i == 0 ? -1f : 1f;
```

Loop بتتنفذ مرتين:
- المرة الأولى للعين اليسرى.
- المرة الثانية للعين اليمنى.

```csharp
Part(head, "Eye", new Vector3(side * EyeX, EyeY, front),
    new Vector3(EyeWidth, EyeHeight, 0.02f), glow);
```

بننشئ الجزء المضيء من العين.

```csharp
Part(head, "Iris", new Vector3(side * EyeX, EyeY, front + 0.012f),
    new Vector3(EyeWidth * 0.42f, EyeHeight * 0.55f, 0.01f), iris);
```

بنضيف حدقة داكنة فوق الجزء المضيء، بحيث يفضل فيه إطار مضيء ظاهر حولها.

### إنشاء الأسنان

```csharp
float pitch = MouthWidth / TeethCount;
```

`pitch` هو المسافة المحسوبة لكل سن داخل عرض الفم.

```csharp
for (int i = 0; i < TeethCount; i++)
{
    float t = (i + 0.5f) / TeethCount * 2f - 1f;
    float x = t * MouthWidth * 0.5f;
    float y = MouthY + t * t * MouthCurve;
```

بنحسب موقع كل سن:

- `t`: قيمة بتتحرك تدريجيًا من ناحية الشمال لليمين.
- `x`: الموقع الأفقي للسن.
- `y`: ارتفاع السن، وبيزيد عند الأطراف بسبب `t * t`.

استخدمنا المعادلة دي علشان نعمل ابتسامة منحنية لأعلى عند الأطراف بدل ما تكون الأسنان في خط مستقيم.

```csharp
Part(head, "Tooth", new Vector3(x, y, front),
    new Vector3(pitch * 0.62f, ToothHeight, 0.02f), glow);
```

بننشئ كل سن باستخدام Cube صغير.

---

# 15. Pivot() — إنشاء نقاط الارتكاز

```csharp
static Transform Pivot(
    Transform parent, string name, Vector3 localPosition)
{
    var t = new GameObject(name).transform;
    t.SetParent(parent, false);
    t.localPosition = localPosition;
    return t;
}
```

الدالة دي بتنشىء GameObject فارغ ونستخدم Transform بتاعه كنقطة ارتكاز.

- `SetParent(parent, false)`: يربط العنصر بالـ Parent مع الحفاظ على التعامل مع Transform المحلي بدل تحويله إلى World Space.
- `localPosition`: يحدد مكانه بالنسبة للـ Parent.
- `return t`: ترجع Transform علشان نستخدمه بعد كده.

بنستخدمها للرأس والذراعين والـ Rig.

**ليه مش بنحرك الـ Mesh مباشرة؟**

لأن الـ Pivot بيدينا نقطة دوران واضحة، فمثلاً الذراع يقدر يتحرك من الكتف بدل ما يدور حول مركزه.

# 16. Part() — إنشاء أجزاء الجسم

```csharp
static GameObject Part(
    Transform parent,
    string name,
    Vector3 localPosition,
    Vector3 size,
    Material material)
{
    var go = GameObject.CreatePrimitive(PrimitiveType.Cube);
```

الدالة دي بتنشئ Cube باستخدام Unity Primitive.

```csharp
go.name = name;
go.transform.SetParent(parent, false);
go.transform.localPosition = localPosition;
go.transform.localScale = size;
go.GetComponent<MeshRenderer>().sharedMaterial = material;
```

- `name`: اسم الجزء.
- `SetParent`: ربطه بالجزء الأب.
- `localPosition`: تحديد مكانه.
- `localScale`: تحديد حجمه.
- `MeshRenderer`: المسؤول عن عرض المجسم.
- `sharedMaterial`: تطبيق الخامة المشتركة.

```csharp
Destroy(go.GetComponent<Collider>());
return go;
```

بنحذف الـ Collider الافتراضي اللي Unity بيضيفه مع الـ Cube.

**ليه؟**

لأن العدو عنده CapsuleCollider واحد على الجذر، وإضافة Collider لكل جزء من الجسم ممكن تسبب تعارضات في التعامل مع Raycast.

---

# 17. Awake() — تهيئة الصوت

```csharp
void Awake()
{
    Instance = this;

    _growl = gameObject.AddComponent<AudioSource>();
    _growl.clip = ProceduralAudio.Growl;
    _growl.loop = true;
    _growl.volume = 0f;
```

أول حاجة بنسجل العدو في `Instance`.

بعد كده بنضيف AudioSource ونحدد:
- `clip`: الصوت المستخدم وهو Growl.
- `loop = true`: تكرار الصوت باستمرار.
- `volume = 0`: يبدأ من غير صوت مسموع.

```csharp
_growl.spatialBlend = 1f;
_growl.rolloffMode = AudioRolloffMode.Linear;
_growl.minDistance = 2f;
_growl.maxDistance = 30f;
_growl.playOnAwake = false;
_growl.Play();
```

- `spatialBlend = 1`: الصوت ثلاثي الأبعاد بالكامل.
- `rolloffMode = Linear`: الصوت يقل تدريجيًا مع المسافة.
- `minDistance`: المسافة اللي عندها الصوت يكون بأقصى مستوى محدد.
- `maxDistance`: المسافة اللي عندها الصوت يصل للصمت تقريبًا.
- `playOnAwake = false`: منع التشغيل التلقائي بواسطة Unity.

بعدها `Play()` بتبدأ تشغيل الصوت، لكن الـ Volume يبدأ بصفر ويتم رفعه تدريجيًا في `UpdateGrowl()`.

## 18. OnDestroy() و Start()

```csharp
void OnDestroy()
{
    if (Instance == this) Instance = null;
}
```

لما العدو يتدمر، بنتأكد إنه هو نفس الكائن المسجل في Instance، وبعدها بنمسح المرجع.

ده يمنع بقاء Reference لكائن اتدمر.

```csharp
void Start() => PickNewPatrolTarget();
```

عند بداية تشغيل العدو، بيختار أول نقطة Patrol يتحرك ليها.

---

# 19. Update() — حلقة الذكاء الاصطناعي الأساسية

```csharp
void Update()
{
    var player = PlayerController.Instance;

    if (player == null || GameManager.Instance == null ||
        !GameManager.Instance.IsPlaying) return;
```

دي أهم دالة في السكريبت؛ لأنها بتشتغل كل Frame.

أولًا:
- بنجيب اللاعب.
- بنتأكد إن اللاعب موجود.
- بنتأكد إن GameManager موجود.
- بنتأكد إن اللعبة في حالة Playing.

لو أي شرط مش متحقق، بنوقف تنفيذ الدالة في الـ Frame ده.

### فحص الرؤية والسمع

```csharp
bool canSee = CanSeePlayer(player, out float distanceToPlayer);
bool canHear = CanHearPlayer(player, distanceToPlayer);
```

بننفذ عمليتين:

1. `CanSeePlayer`: هل العدو قادر يشوف اللاعب؟
2. `CanHearPlayer`: هل العدو قادر يسمع اللاعب؟

`out float distanceToPlayer` معناها إن الدالة بترجع نتيجة الرؤية، وفي نفس الوقت بتحط مسافة اللاعب في المتغير `distanceToPlayer`.

### تحديد الحالة

```csharp
switch (State)
{
    case EntityState.Patrol:
        TickPatrol(canSee, canHear, player);
        break;

    case EntityState.Investigate:
        TickInvestigate(canSee, canHear, player);
        break;

    case EntityState.Chase:
        TickChase(canSee, player);
        break;

    case EntityState.Search:
        TickSearch(canSee, canHear, player);
        break;
}
```

بنستخدم `switch` علشان نحدد الدالة المناسبة للحالة الحالية.

مثلاً لو State تساوي Chase، هننفذ `TickChase()`.

### تنفيذ الحركة والتأثيرات

```csharp
MoveAlongPath(CurrentSpeed());
UpdateFloat();
UpdateGrowl(distanceToPlayer);
```

بعد تحديث الحالة:
- `CurrentSpeed()`: تحديد سرعة الحركة.
- `MoveAlongPath()`: تنفيذ الحركة.
- `UpdateFloat()`: تحديث حركة الطفو.
- `UpdateGrowl()`: تحديث صوت الزمجرة.

### الإمساك باللاعب

```csharp
if (distanceToPlayer <= killDistance &&
    !IsPlayerSafelyHidden(player))
{
    GameManager.Instance.OnPlayerCaught();
}
```

لو اللاعب دخل نطاق الإمساك، ومش في مكان اختباء آمن، بنبلغ GameManager إن اللاعب اتقبض عليه.

ملحوظة: قرار الإمساك هنا بيعتمد على المسافة، مش على الـ Trigger Event الخاص بالـ CapsuleCollider.

---

# 20. CurrentSpeed() — تحديد سرعة الحركة

```csharp
float CurrentSpeed()
{
    switch (State)
    {
        case EntityState.Chase:
            return chaseSpeed;

        case EntityState.Investigate:
        case EntityState.Search:
            return investigateSpeed;

        default:
            return patrolSpeed;
    }
}
```

الدالة بترجع السرعة المناسبة حسب حالة العدو.

- Chase: أسرع سرعة.
- Investigate وSearch: سرعة متوسطة.
- Patrol: سرعة بطيئة.

استخدام دالة منفصلة بيخلينا نحدد السرعة في مكان واحد بدل تكرار الشروط في كل دالة حركة.

---

# 21. TickPatrol() — حالة الدوريات

```csharp
void TickPatrol(
    bool canSee,
    bool canHear,
    PlayerController player)
{
    if (canSee) { BeginChase(player); return; }
```

أول أولوية هي رؤية اللاعب.

لو العدو شاف اللاعب، يبدأ Chase وينهي تنفيذ الدالة باستخدام `return`.

```csharp
if (canHear)
{
    BeginInvestigate(player.transform.position);
    return;
}
```

لو مش شايف اللاعب لكنه سمعه، يبدأ Investigate ويتجه لموقع اللاعب الحالي.

```csharp
if (NoiseSystem.TryGetLoudest(transform.position, out var noise))
{
    BeginInvestigate(noise);
    return;
}
```

لو مفيش رؤية أو سماع مباشر، بيحاول يستقبل أعلى صوت متاح من NoiseSystem.

- `TryGetLoudest`: بتحاول تجيب أعلى صوت.
- `out var noise`: بتستقبل موقع مصدر الصوت.

```csharp
if (_pathIndex >= _path.Count)
    PickNewPatrolTarget();
```

لو العدو خلص المسار الحالي، يختار نقطة Patrol جديدة.

**ترتيب الأولويات:** رؤية اللاعب، ثم سماعه، ثم استقبال صوت من NoiseSystem، ثم متابعة الدوريات.

---

# 22. TickInvestigate() — حالة التحقيق

```csharp
void TickInvestigate(
    bool canSee,
    bool canHear,
    PlayerController player)
{
    if (canSee) { BeginChase(player); return; }
```

لو العدو شاف اللاعب أثناء التحقيق، ينتقل فورًا إلى Chase.

```csharp
if (canHear)
{
    _target = player.transform.position;
    Repath(_target);
    return;
}
```

لو سمع اللاعب، يحدث الهدف إلى موقع اللاعب الحالي ويحسب مسارًا جديدًا.

```csharp
if (_pathIndex >= _path.Count)
    BeginSearch(transform.position);
```

لو وصل لمصدر الصوت وملاقاش اللاعب، يبدأ Search في المنطقة اللي وصل إليها.

يعني العدو مش بيرجع للدوريات بمجرد وصوله للصوت؛ لكنه بيبدأ يبحث عن مصدره.

---

# 23. TickChase() — حالة المطاردة

```csharp
void TickChase(bool canSee, PlayerController player)
{
    if (canSee)
    {
        _lostSightTimer = 0f;
        LastKnownPlayerPosition = player.transform.position;
    }
```

لو العدو لسه شايف اللاعب:
- بيصفر عداد فقدان الرؤية.
- يحدث آخر موقع معروف للاعب.

```csharp
else
{
    _lostSightTimer += Time.deltaTime;

    if (_lostSightTimer >= loseSightGrace)
    {
        BeginSearch(LastKnownPlayerPosition);
        return;
    }
}
```

لو فقد رؤية اللاعب:
- بيزود العداد باستخدام `Time.deltaTime`.
- لو الوقت وصل إلى `loseSightGrace`، ينتقل إلى Search.

**ليه Time.deltaTime؟**

علشان حساب الوقت يبقى بالثواني ومش مرتبط بعدد الـ Frames.

### إعادة حساب المسار

```csharp
_repathTimer -= Time.deltaTime;

if (_repathTimer <= 0f)
{
    _repathTimer = 0.35f;
    Repath(LastKnownPlayerPosition);
}
```

العدو مش بيحسب المسار في كل Frame؛ لأنه ده ممكن يكون مكلف حسابيًا.

بدل كده، بيعيد حسابه كل 0.35 ثانية تقريبًا، متجهًا إلى آخر موقع معروف للاعب.

---

# 24. TickSearch() — حالة البحث

```csharp
void TickSearch(
    bool canSee,
    bool canHear,
    PlayerController player)
{
    if (canSee) { BeginChase(player); return; }
    if (canHear) { BeginInvestigate(player.transform.position); return; }
```

أثناء البحث:
- لو شاف اللاعب: يرجع Chase.
- لو سمع اللاعب: يرجع Investigate.

```csharp
_searchTimer -= Time.deltaTime;

if (_searchTimer <= 0f)
{
    State = EntityState.Patrol;
    PickNewPatrolTarget();
    return;
}
```

بيقلل وقت البحث تدريجيًا، ولما الوقت ينتهي يرجع Patrol ويختار نقطة جديدة.

### الحركة حول آخر موقع معروف

```csharp
if (_pathIndex >= _path.Count)
{
    var offset = Random.insideUnitCircle * 9f;

    Repath(LastKnownPlayerPosition +
        new Vector3(offset.x, 0f, offset.y));
}
```

لو خلص المسار الحالي ولسه وقت البحث موجود:
- بيختار Offset عشوائي داخل دائرة نصف قطرها 9.
- بيضيفه إلى آخر موقع معروف للاعب.
- بيحسب مسارًا جديدًا للمكان الناتج.

الهدف إن العدو يفتش المنطقة بدل ما يفضل واقف في نقطة واحدة.

---

# 25. BeginChase() — بدء المطاردة

```csharp
void BeginChase(PlayerController player)
{
    if (State != EntityState.Chase)
    {
        AudioSource.PlayClipAtPoint(
            ProceduralAudio.Scream,
            transform.position,
            0.85f);

        GameManager.Instance?.Notify("It has seen you");
    }
```

لو العدو لسه مش في Chase:
- بيشغل صوت الصرخة.
- بيظهر Notification للاعب.

استخدام الشرط يمنع تكرار الصرخة مع كل Frame أثناء المطاردة.

```csharp
State = EntityState.Chase;
_lostSightTimer = 0f;
LastKnownPlayerPosition = player.transform.position;
Repath(LastKnownPlayerPosition);
```

بعد كده:
- يغير الحالة إلى Chase.
- يصفر عداد فقدان الرؤية.
- يحفظ موقع اللاعب.
- يحسب مسارًا جديدًا للمطاردة.

`?.` اسمها Null-conditional operator، وبتخلي استدعاء Notify يحصل فقط لو GameManager مش null.

# 26. BeginInvestigate() — بدء التحقيق

```csharp
void BeginInvestigate(Vector3 position)
{
    State = EntityState.Investigate;
    _target = position;
    Repath(position);
}
```

بتغير حالة العدو إلى Investigate، وتحفظ المكان المستهدف، وبعدها تحسب المسار إليه.

# 27. BeginSearch() — بدء البحث

```csharp
void BeginSearch(Vector3 around)
{
    State = EntityState.Search;
    _searchTimer = searchDuration;
    LastKnownPlayerPosition = around;
    Repath(around);
}
```

بتعمل 4 حاجات:
1. تغير الحالة إلى Search.
2. تضبط وقت البحث.
3. تحفظ الموقع اللي هيبحث حوله.
4. تحسب المسار للموقع ده.

---

# 28. PickNewPatrolTarget() — اختيار نقطة دورية

```csharp
void PickNewPatrolTarget()
{
    if (_patrolPoints == null || _patrolPoints.Count == 0)
        return;
```

أولًا بيتأكد إن قائمة نقاط الدوريات موجودة ومش فاضية.

```csharp
Vector3 best = _patrolPoints[0];
float bestScore = -1f;
```

بنحدد نقطة مبدئية وScore مبدئي.

```csharp
for (int i = 0; i < 4; i++)
{
    var candidate = _patrolPoints[
        Random.Range(0, _patrolPoints.Count)];

    float score = Vector3.Distance(
        candidate, transform.position);

    if (score > bestScore)
    {
        bestScore = score;
        best = candidate;
    }
}
```

بنختار 4 نقاط عشوائية من قائمة PatrolPoints.

وبنحسب المسافة بين كل نقطة ومكان العدو الحالي.

النقطة الأبعد بتاخد أعلى Score، وفي النهاية بنختارها.

```csharp
_target = best;
Repath(best);
```

بنحفظ النقطة ونحسب المسار إليها.

**الفكرة:** بدل ما العدو يتحرك بين نقاط قريبة من بعضها باستمرار، بنحاول نختار نقطة أبعد علشان يغطي مساحة أكبر من الخريطة.

---

# 29. CanSeePlayer() — نظام الرؤية

دي من أهم دوال السكريبت.

```csharp
bool CanSeePlayer(
    PlayerController player,
    out float distance)
{
    var origin = _eyes != null
        ? _eyes.position
        : transform.position + Vector3.up * 1.9f;

    var playerHead =
        player.transform.position + Vector3.up * 1.4f;

    distance = Vector3.Distance(
        transform.position, player.transform.position);
```

أولًا بنحدد:
- `origin`: نقطة بداية الرؤية، وهي الرأس لو موجود، وإلا نقطة أعلى جسم العدو.
- `playerHead`: نقطة تقريبية عند رأس اللاعب.
- `distance`: المسافة بين العدو واللاعب.

```csharp
if (IsPlayerSafelyHidden(player))
    return false;
```

لو اللاعب مختبئ بشكل آمن، العدو مش هيقدر يشوفه.

### تحديد مدى الرؤية حسب الإضاءة

```csharp
var status = player.GetComponent<PlayerStatus>();
float lit = status != null ? status.Illumination : 0f;

float range = Mathf.Lerp(
    viewDistanceDark,
    viewDistanceLit,
    Mathf.Clamp01(lit * 2f));
```

بنجيب PlayerStatus من اللاعب.

- `Illumination`: مستوى إضاءة اللاعب.
- `Mathf.Clamp01`: بتحصر القيمة بين 0 و1.
- `Mathf.Lerp`: بتحسب قيمة بين مدى الرؤية في الظلام ومدى الرؤية في الإضاءة.

مثال:
لو قيمة `lit * 2` وصلت إلى 0.5، هتكون الرؤية تقريبًا في منتصف المسافة بين 7.5 و26.

### تأثير الكشاف والانحناء

```csharp
if (Flashlight.Instance != null &&
    Flashlight.Instance.IsOn)
    range += flashlightVisibilityBonus;

if (player.IsCrouching)
    range *= 0.7f;
```

- تشغيل الكشاف يضيف 14 إلى مدى الرؤية.
- الانحناء يقلل مدى الرؤية إلى 70% من قيمته الحالية.

### فحص المسافة

```csharp
if (distance > range)
    return false;
```

لو اللاعب أبعد من مدى الرؤية، العدو مش هيشوفه.

### فحص زاوية الرؤية

```csharp
var toPlayer = (playerHead - origin).normalized;

if (Vector3.Angle(transform.forward, toPlayer) >
    viewAngle * 0.5f)
    return false;
```

- `toPlayer`: اتجاه اللاعب بالنسبة للعدو.
- `normalized`: يحول الاتجاه إلى Vector بطول 1.
- `Vector3.Angle`: بتحسب الزاوية بين اتجاه العدو واتجاه اللاعب.

بنقسم `viewAngle` على 2 لأن الزاوية 110 درجة هي زاوية الرؤية الكاملة، أي 55 درجة على كل جانب من اتجاه العدو.

لو اللاعب خارج الزاوية دي، العدو مش هيشوفه.

### Line of Sight باستخدام Raycast

```csharp
if (Physics.Raycast(
    origin,
    toPlayer,
    out var hit,
    distance + 1f,
    ~0,
    QueryTriggerInteraction.Ignore))
{
    if (!hit.collider.transform.IsChildOf(player.transform))
        return false;
}
```

هنا بنستخدم Raycast لإرسال شعاع من عين العدو في اتجاه اللاعب.

الهدف هو التأكد إن مفيش حائط أو جسم حاجب الرؤية.

شرح المعاملات:
- `origin`: بداية الشعاع.
- `toPlayer`: اتجاه الشعاع.
- `out hit`: معلومات أول جسم اصطدم به الشعاع.
- `distance + 1f`: أقصى مسافة للشعاع.
- `~0`: فحص جميع الـ Layers.
- `QueryTriggerInteraction.Ignore`: تجاهل الـ Trigger Colliders.

لو أول جسم اصطدم به الشعاع مش جزء من اللاعب، يبقى فيه حاجز للرؤية.

استخدمنا `IsChildOf()` علشان نسمح بالتصادم مع أي Collider تابع للاعب نفسه.

لو كل الفحوصات نجحت:

```csharp
return true;
```

يبقى العدو قادر يشوف اللاعب.

---

# 30. CanHearPlayer() — نظام السمع

```csharp
bool CanHearPlayer(
    PlayerController player,
    float distance)
{
    return distance <= player.NoiseRadius;
}
```

الدالة بسيطة جدًا.

بتقارن المسافة بين العدو واللاعب مع `NoiseRadius` الموجود في PlayerController.

لو المسافة أقل من أو تساوي NoiseRadius، يبقى العدو قادر يسمع اللاعب.

يعني كلما زاد نطاق الضوضاء اللي بيصدرها اللاعب، زادت فرصة اكتشافه عن طريق السمع.

---

# 31. IsPlayerSafelyHidden() — نظام الاختباء

```csharp
bool IsPlayerSafelyHidden(PlayerController player)
{
    if (HidingSpot.Occupied == null)
        return false;

    return State != EntityState.Chase;
}
```

الدالة بتحدد إذا كان اللاعب في مكان اختباء آمن.

- لو مفيش HidingSpot مشغول، بترجع false.
- لو فيه مكان اختباء مشغول، بتفحص حالة العدو.
- لو العدو مش في Chase، الاختباء يعتبر آمنًا.
- لو العدو في Chase، الاختباء مش هيحمي اللاعب.

**الفكرة:** لو العدو كان بيطارد اللاعب وشافه وهو داخل الخزانة، فالاختباء مش هيخفيه عنه مباشرة.

---

# 32. Repath() — حساب مسار جديد

```csharp
void Repath(Vector3 destination)
{
    if (_grid == null)
        return;

    _path.Clear();

    _path.AddRange(
        _grid.FindPath(transform.position, destination));

    _pathIndex = 0;
}
```

الدالة مسؤولة عن طلب مسار جديد من LevelGrid.

الخطوات:
1. التأكد إن Grid موجودة.
2. مسح المسار القديم باستخدام `Clear()`.
3. استدعاء `FindPath()` لحساب المسار من موقع العدو إلى الوجهة.
4. إضافة نقاط المسار إلى `_path`.
5. إعادة `_pathIndex` إلى صفر علشان يبدأ من أول نقطة.

هنا بنستفيد من A* Pathfinding الموجود في LevelGrid بدل ما نعيد كتابة خوارزمية البحث داخل Entity.

---

# 33. MoveAlongPath() — تحريك العدو

```csharp
void MoveAlongPath(float speed)
{
    if (_pathIndex >= _path.Count)
        return;
```

لو مفيش نقاط متبقية في المسار، الدالة بتخرج.

```csharp
var waypoint = _path[_pathIndex];
waypoint.y = transform.position.y;
```

بنجيب النقطة الحالية ونثبت ارتفاعها على ارتفاع العدو الحالي.

ده بيخلي الحركة أفقية على مستوى الأرض.

```csharp
var delta = waypoint - transform.position;

if (delta.sqrMagnitude < 0.16f)
{
    _pathIndex++;
    return;
}
```

- `delta`: الفرق بين موقع العدو والـ Waypoint.
- `sqrMagnitude`: مربع طول المتجه، وبيستخدم بدل `magnitude` لتجنب حساب الجذر التربيعي.

لو العدو قرب من النقطة بدرجة كافية، ينتقل إلى النقطة التالية.

### تنفيذ الحركة

```csharp
var direction = delta.normalized;

transform.position +=
    direction * speed * Time.deltaTime;
```

بنحسب اتجاه الحركة، وبعدها نحرك العدو بالسرعة المحددة مضروبة في الزمن بين الـ Frames.

### تدوير العدو

```csharp
var facing = Quaternion.LookRotation(
    new Vector3(direction.x, 0f, direction.z),
    Vector3.up);

transform.rotation = Quaternion.Slerp(
    transform.rotation,
    facing,
    turnSpeed * Time.deltaTime);
```

- `Quaternion.LookRotation`: بتحسب الدوران المطلوب علشان العدو يبص ناحية اتجاه الحركة.
- `Quaternion.Slerp`: بتعمل انتقال تدريجي بين الدوران الحالي والدوران المطلوب.
- `turnSpeed`: بتحدد سرعة الدوران.

بدل ما العدو يلف فجأة، بيلف بشكل تدريجي وطبيعي.

---

# 34. UpdateFloat() — حركة الطفو والاهتزاز

```csharp
void UpdateFloat()
{
    if (_rig == null)
        return;
```

لو Rig مش موجود، مش هنقدر نحدث الحركة المرئية.

### تحديد مستوى الاضطراب

```csharp
float agitation;

switch (State)
{
    case EntityState.Chase:
        agitation = 1f;
        break;

    case EntityState.Patrol:
        agitation = 0f;
        break;

    default:
        agitation = 0.5f;
        break;
}
```

كل حالة لها مستوى اضطراب:

- Chase: قيمة 1.
- Patrol: قيمة 0.
- Investigate وSearch: قيمة 0.5.

### حساب سرعة وشدة الاهتزاز

```csharp
float speed = bobSpeed *
    Mathf.Lerp(1f, chaseBobSpeedMultiplier, agitation);

float amplitude = bobAmplitude *
    Mathf.Lerp(1f, chaseBobAmplitudeMultiplier, agitation);
```

بنحسب سرعة الاهتزاز وشدته حسب حالة العدو.

مثلاً أثناء Chase، قيمة agitation تساوي 1، وبالتالي نستخدم معاملات زيادة السرعة والسعة بالكامل.

### حساب حركة Sin

```csharp
_bobPhase +=
    Time.deltaTime * speed * Mathf.PI * 2f;

if (_bobPhase > Mathf.PI * 2f)
    _bobPhase -= Mathf.PI * 2f;
```

بنزود المرحلة الحالية للـ Sine Wave حسب الزمن والسرعة.

بنستخدم `Mathf.PI * 2` لأنها دورة كاملة في الـ Radian.

```csharp
_rig.localPosition = new Vector3(
    0f,
    hoverHeight + Mathf.Sin(_bobPhase) * amplitude,
    0f);
```

بنحسب ارتفاع Rig باستخدام دالة Sin.

- `hoverHeight`: الارتفاع الأساسي.
- `Mathf.Sin`: قيمة متغيرة بين -1 و1.
- `amplitude`: مقدار الاهتزاز.

النتيجة إن العدو بيطلع وينزل بشكل مستمر، وسرعة وشدة الحركة بتتغير حسب حالته.

**ليه استخدمنا _bobPhase بدل Time.time * speed؟**

لأن سرعة الاهتزاز ممكن تتغير مع تغيير حالة العدو. الاحتفاظ بالمرحلة الحالية بيمنع حدوث قفزة مفاجئة في شكل الموجة عند تغيير السرعة.

---

# 35. UpdateGrowl() — تحديث صوت العدو

```csharp
void UpdateGrowl(float distanceToPlayer)
{
    if (_growl == null)
        return;
```

لو AudioSource مش موجود، بنوقف تنفيذ الدالة.

```csharp
float target = State == EntityState.Chase
    ? 0.85f
    : 0.35f;
```

بنحدد مستوى الصوت المستهدف:

- Chase: مستوى الصوت 0.85.
- باقي الحالات: مستوى الصوت 0.35.

```csharp
_growl.volume = Mathf.Lerp(
    _growl.volume, target, Time.deltaTime * 2f);
```

بنغير مستوى الصوت تدريجيًا بدل ما يتغير فجأة.

```csharp
_growl.pitch = Mathf.Lerp(
    _growl.pitch,
    State == EntityState.Chase ? 1.25f : 0.85f,
    Time.deltaTime * 2f);
```

بنغير Pitch حسب الحالة:

- Chase: صوت أعلى وأسرع.
- باقي الحالات: صوت أخفض وأهدأ.

ملحوظة: `distanceToPlayer` موجود كـ Parameter لكنه غير مستخدم داخل الدالة حاليًا؛ يعني الصوت بيتغير حسب حالة العدو وليس حسب المسافة.

---

# 36. ResetForNewRun() — إعادة تجهيز العدو

```csharp
public void ResetForNewRun(LevelData level)
{
    _grid = level.Grid;

    _patrolPoints =
        new List<Vector3>(level.PatrolPoints);

    transform.position = level.EntitySpawn;

    State = EntityState.Patrol;

    _path.Clear();
    _pathIndex = 0;
    _lostSightTimer = 0f;

    PickNewPatrolTarget();
}
```

الدالة دي بتستخدم لما اللاعب يبدأ Run جديدة والعدو محتاج يرجع لحالته الأساسية.

بتعمل الآتي:

1. تحديث Grid الخاصة بالمرحلة الجديدة.
2. نسخ نقاط Patrol الجديدة.
3. نقل العدو لمكان ظهوره.
4. تغيير الحالة إلى Patrol.
5. مسح المسار القديم.
6. إعادة مؤشر المسار إلى البداية.
7. تصفير عداد فقدان الرؤية.
8. اختيار نقطة Patrol جديدة.

استخدمناها بدل ما نضطر ندمر العدو وننشئ GameObject جديد في كل Run.

ملحوظة: الدالة لا تعيد تصفير كل المؤقتات مثل `_searchTimer` و`_repathTimer`، ولا تعيد ضبط كل المؤثرات الصوتية؛ هي بتعيد ضبط العناصر الأساسية لحركة العدو وحالته.

---

# 37. دورة عمل العدو بالكامل

ده ملخص طريقة عمل النظام من بداية اللعبة:

1. `Spawn()` ينشئ العدو ويربطه ببيانات المرحلة.
2. `Awake()` يجهز الصوت.
3. `Start()` يختار أول نقطة Patrol.
4. `Update()` يفحص رؤية اللاعب وسماعه.
5. `TickPatrol()` أو أي State أخرى تحدد سلوكه.
6. `Repath()` يطلب مسارًا من LevelGrid.
7. `MoveAlongPath()` يحرك العدو على المسار.
8. `UpdateFloat()` يحدث حركة الطفو.
9. `UpdateGrowl()` يحدث صوت العدو.
10. لو اقترب من اللاعب ولم يكن مختبئًا بأمان، يتم استدعاء `OnPlayerCaught()`.

## 38. العلاقة مع باقي ملفات المشروع

| الملف | علاقته بـ Entity |
|---|---|
| GameManager | معرفة حالة اللعبة والتعامل مع الإمساك باللاعب. |
| LevelGenerator | توفير مكان ظهور العدو ونقاط الدوريات. |
| LevelGrid | حساب مسارات الحركة باستخدام A*. |
| PlayerController | الحصول على موقع اللاعب وسرعته الصوتية وحالة الانحناء. |
| PlayerStatus | معرفة مستوى إضاءة اللاعب. |
| Flashlight | معرفة إذا كان الكشاف يعمل. |
| NoiseSystem | استقبال مصادر الضوضاء. |
| HidingSpot | التحقق من حالة الاختباء. |
| ProceduralMaterials | إنشاء خامات الجسم والوجه. |
| ProceduralAudio | توفير صوت الصرخة والزمجرة. |

---

# 39. Viva Questions — أسئلة المناقشة

**Q1: What is the purpose of Entity.cs?**

It controls the enemy AI, including movement, vision, hearing, chasing, searching, and procedural appearance.

**Q2: What is a Finite State Machine?**

It is a behavioral model where an AI operates through predefined states and switches between them based on specific conditions.

**Q3: Why did you use four states?**

To separate patrol, investigation, chase, and search behaviors, making the enemy's behavior easier to organize and control.

**Q4: What is A* Pathfinding?**

A pathfinding algorithm that finds a suitable route between two positions while considering the available paths and obstacles.

**Q5: Why does the enemy not recalculate its path every frame?**

Because pathfinding can be computationally expensive. Instead, the enemy recalculates its path periodically during chasing.

**Q6: How does the enemy detect the player?**

Using vision checks based on distance, angle, illumination, and line of sight, along with hearing based on NoiseRadius.

**Q7: What is Raycast used for?**

To check whether an obstacle blocks the enemy's line of sight to the player.

**Q8: What happens when the enemy loses sight of the player?**

It waits for the loseSightGrace period, then enters Search and looks around the last known position.

**Q9: Why did you use Quaternion.Slerp?**

To rotate the enemy smoothly toward its movement direction instead of rotating instantly.

**Q10: Why use Mathf.Sin in UpdateFloat?**

To create continuous up-and-down movement that makes the enemy appear to float.

**Q11: Why is the visual Rig separate from the root GameObject?**

To animate the visible model independently while keeping the root position stable for pathfinding and distance checks.

**Q12: How does lighting affect enemy vision?**

The enemy sees farther in brighter conditions, and using the flashlight increases its detection range.

**Q13: What is the purpose of ResetForNewRun?**

To reset the enemy's position, state, grid, and patrol points when starting a new run.

---

# 40. ملاحظات تقنية مهمة في الكود

فيه شوية تفاصيل لازم تكون فاهمها لو اتسألت عنها:

1. **Trigger Collider:** موجود على جذر العدو، لكن الكود الحالي لا يحتوي على `OnTriggerEnter`. الإمساك باللاعب يتم عن طريق مقارنة المسافة في `Update()`.

2. **Audio Distance:** متغير `distanceToPlayer` بيتبعت إلى `UpdateGrowl()` لكنه غير مستخدم حاليًا.

3. **Search Path:** المكان العشوائي الناتج عن `Random.insideUnitCircle` مش مضمون يكون Walkable؛ نجاح الوصول يعتمد على نتيجة `FindPath()` في LevelGrid.

4. **Hidden Player:** الاختباء لا يحمي اللاعب إذا كان العدو في Chase؛ لأن الكود يعتبر أن العدو تتبع اللاعب إلى مكان الاختباء.

5. **ResetForNewRun:** لا يعيد تصفير كل المؤقتات الداخلية؛ بل يعيد ضبط العناصر الأساسية المطلوبة لبدء دورية جديدة.

## Final Summary

`Entity.cs` هو نظام ذكاء العدو في Hollowmere.

بيجمع بين Finite State Machine لإدارة السلوك، وA* Pathfinding للحركة، وVision & Hearing Systems لاكتشاف اللاعب، بالإضافة إلى Procedural Construction لبناء شكل العدو، وAudio & Floating Effects لإضافة التأثيرات المرئية والصوتية.

الهدف من النظام هو إنشاء عدو يتفاعل مع تصرفات اللاعب ويتخذ قرارات مختلفة بدل ما يتحرك بشكل عشوائي أو يطارد اللاعب طوال الوقت.
