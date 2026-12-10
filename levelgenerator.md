# LevelGenerator.cs — شرح الكود

## 1. وظيفة الكود

الملف مسؤول عن إنشاء Level عشوائي جديد باستخدام `Random Seed`، وبيحتوي على جزئين:

- `LevelData`: تخزين بيانات المرحلة ومواقع العناصر.
- `LevelGenerator`: إنشاء تصميم المرحلة وبناء الـ 3D Geometry.

## 2. LevelData Class

```csharp
public class LevelData
{
    public LevelGrid Grid;
    public Transform Root;
    public Vector3 PlayerSpawn;
    public Vector3 ExitPosition;
    public Vector3 EntitySpawn;
    public readonly List<Vector3> FuseSpots = new List<Vector3>();
    public readonly List<Vector3> BatterySpots = new List<Vector3>();
    public readonly List<Vector3> HidingSpots = new List<Vector3>();
    public readonly List<Vector3> PatrolPoints = new List<Vector3>();
}
```

الكلاس ده بيجمع كل المعلومات اللي اللعبة محتاجاها عن المرحلة:

- `Grid`: شبكة المرحلة وتقسيمها إلى Cells.
- `Root`: الـ Parent الرئيسي لعناصر المرحلة.
- `PlayerSpawn`: مكان ظهور اللاعب.
- `ExitPosition`: مكان باب الخروج.
- `EntitySpawn`: مكان ظهور الكيان المعادي.
- `FuseSpots`: أماكن الفيوزات.
- `BatterySpots`: أماكن البطاريات.
- `HidingSpots`: أماكن الاختباء.
- `PatrolPoints`: النقاط اللي ممكن يستخدمها العدو في الدوريات.

استخدام `List<Vector3>` بيسمح بتخزين عدد متغير من المواقع.

## 3. إعدادات المرحلة

```csharp
public const float CellSize = 3f;
public const float WallHeight = 3.4f;

public const int GridW = 41;
public const int GridH = 41;
public const int RoomAttempts = 140;
public const int MinRoom = 3;
public const int MaxRoom = 8;
```

دي Constants بتتحكم في تصميم المرحلة:

- `CellSize`: حجم كل Cell في العالم، 3 أمتار.
- `WallHeight`: ارتفاع الحوائط.
- `GridW / GridH`: أبعاد الشبكة 41×41.
- `RoomAttempts`: عدد محاولات إنشاء الغرف.
- `MinRoom / MaxRoom`: أقل وأكبر عرض أو ارتفاع للغرفة بالـ Cells.

استخدام `const` معناه إن القيم دي ثابتة أثناء التشغيل.

## 4. GenerateData()

```csharp
public static LevelData GenerateData(int seed, int fuseCount)
```

الميثود دي مسؤولة عن إنشاء تصميم المرحلة وبياناتها فقط، من غير إنشاء GameObjects.

الخطوات:

1. إنشاء Random Generator باستخدام `seed`.
2. إنشاء `LevelData` و`LevelGrid`.
3. استدعاء `CarveRooms()` لإنشاء الغرف.
4. استدعاء `CarveCorridors()` لربط الغرف.
5. استدعاء `ChooseKeyPositions()` لتحديد أماكن العناصر واللاعب والخروج.

الفصل ده مفيد لاختبار تصميم المراحل من غير الحاجة لإنشاء الـ 3D Objects.

## 5. Generate()

```csharp
public static LevelData Generate(int seed, int fuseCount)
```

دي الميثود الرئيسية لإنشاء المرحلة بالكامل.

1. تستدعي `GenerateData()`.
2. تنشئ Random Generator منفصل للديكورات والإضاءة.
3. تنشئ GameObject باسم `Level`.
4. تستدعي `BuildGeometry()` لإنشاء البيئة.
5. تستدعي `StaticBatchingUtility.Combine()` لتجميع الـ Static Objects وتحسين Rendering Performance.

استخدام Random Generator منفصل بيضمن إن تغيير أماكن الديكورات مش هيغير تصميم الغرف والممرات.

## 6. إنشاء الغرف والممرات (Carving)

### CarveRooms()

بتحاول إنشاء غرف عشوائية داخل الـ Grid:

- تختار عرض وارتفاع عشوائيين.
- تختار موقع الغرفة.
- تنشئ `RectInt` يمثل حدودها.
- تضيف Padding بمقدار Cell واحدة حول الغرفة.
- تتأكد إن الغرفة مش متداخلة مع غرفة موجودة.
- تحول Cells الخاصة بالغرفة إلى Walkable.

الميثود بترجع `List<RectInt>` تحتوي على الغرف اللي تم إنشاؤها.

### Overlaps()

```csharp
static bool Overlaps(RectInt a, RectInt b)
```

بتتحقق هل مستطيلين بيتداخلوا مع بعض باستخدام مقارنة حدودهم.

### CarveCorridors()

بتربط الغرف ببعض عن طريق الممرات:

- أولًا بتربط كل غرفة بالغرفة اللي بعدها في القائمة، لتكوين شبكة مترابطة.
- بعد كده بتضيف ممرات إضافية عشوائية لإنشاء Loops.

الـ Loops مهمة لأنها بتوفر طرق بديلة للهروب من الكيان بدل ما كل الممرات تنتهي بطريق مسدود.

### Center()

بترجع مركز الغرفة كـ `Vector2Int` باستخدام حدودها وأبعادها.

### CarveL()

بتنشئ ممر على شكل حرف L بين نقطتين.

بتختار عشوائيًا هل تبدأ بالحركة الأفقية ولا الرأسية، وبعدها تكمل الاتجاه التاني.

### CarveHorizontal() وCarveVertical()

بيحولوا مجموعة Cells أفقية أو رأسية إلى Walkable Cells باستخدام `SetWalkable()`.

## 7. تحديد أماكن العناصر (Placement)

### ChooseKeyPositions()

الميثود دي بتحدد مواقع العناصر الأساسية في المرحلة.

**أولًا: التعامل مع عدم وجود غرف**

لو مفيش غرف اتولدت، بتنشىء غرفة بديلة بمساحة 10×10 Cells عشان المرحلة تفضل قابلة للعب.

**ثانيًا: مكان اللاعب**

بتختار أول غرفة وتحدد مركزها باستخدام `Center()`، وبعدها تحول الموقع إلى World Position باستخدام `ToWorld()`.

**ثالثًا: مكان الخروج**

بتبحث عن الغرفة الأبعد عن غرفة البداية، وتحدد مركزها كمكان للخروج.

**رابعًا: أماكن الفيوزات**

بتستبعد غرفة البداية وغرفة الخروج، وتعمل Shuffle لباقي الغرف، وبعدها تختار منها أماكن الفيوزات حسب `fuseCount`.

**خامسًا: Patrol Points**

بتضيف مركز كل غرفة إلى `PatrolPoints` عشان تكون نقاطًا مستهدفة لدوريات الكيان.

**سادسًا: Hiding Spots**

بتحدد عدد أماكن الاختباء باستخدام:

```csharp
int hidingCount = Mathf.Clamp(rooms.Count / 2, 3, 10);
```

يعني العدد المستهدف بين 3 و10 حسب عدد الغرف، ثم تختار مواقع داخل الغرف المتاحة.

**سابعًا: Battery Spots**

بتحدد عدد البطاريات باستخدام:

```csharp
int batteryCount = Mathf.Clamp(fuseCount + 3, 4, 12);
```

يعني العدد المستهدف بين 4 و12، وتختار أماكن عشوائية داخل الغرف.

**أخيرًا: Entity Spawn**

```csharp
data.EntitySpawn = data.ExitPosition;
```

مكان ظهور الكيان هو نفس موقع الخروج في التصميم الحالي.

### ToWorld()

بتحول إحداثيات الـ Grid إلى إحداثيات حقيقية في عالم Unity عن طريق `CellToWorld()`.

### Shuffle()

بتعمل خلط عشوائي لعناصر الـ List باستخدام Fisher-Yates Shuffle، وده بيغير ترتيب العناصر بشكل عشوائي.

## 8. إنشاء البيئة ثلاثية الأبعاد (Geometry)

### BuildGeometry()

الميثود دي بتحول بيانات الـ Grid إلى بيئة 3D فعلية.

بتنشئ:

1. Floor: أرضية المرحلة.
2. Ceiling: سقف المرحلة.
3. Walls: الحوائط.
4. Lights: الإضاءة.
5. Props: الصناديق والديكورات.

الأرضية والسقف بيتعملوا كـ Slabs كبيرة بدل إنشاء قطعة لكل Cell، لتقليل عدد الـ Objects.

### TouchesOpenSpace()

بتفحص الخلايا المحيطة بكل Cell، ولو فيه Walkable Cell قريب، تعتبر إن الخلية دي محتاجة Wall Geometry.

الهدف هو إنشاء الحوائط المحيطة بالمساحات المفتوحة بدل بناء كل خلايا الـ Grid المغلقة.

## 9. إنشاء الإضاءة والديكورات

### BuildLights()

بتنشئ إضاءات عشوائية في بعض نقاط الدوريات:

- إنشاء GameObject باسم `CeilingLight`.
- إضافة `Light` من نوع Point.
- تحديد Range وIntensity وColor والـ Shadows.
- إضافة `FlickerLight` للتحكم في وميض الإضاءة.
- إنشاء Bulb صغير باستخدام `MakeBox()` بمادة Emissive.

وبتستخدم Random Generator منفصل عشان أماكن الإضاءة متأثرش بتوليد المرحلة.

### BuildProps()

بتنشئ صناديق عشوائية داخل الغرف:

- عدد الصناديق = ضعف عدد Patrol Points.
- تختار غرفة عشوائية.
- تحدد Offset عشوائي لمكان الصندوق.
- تتأكد إن الموقع داخل Walkable Cell.
- تختار ارتفاع وأبعاد عشوائية.
- تنشئ الصندوق باستخدام `MakeBox()`.
- تضيف Rotation عشوائي وتجعله Static.

الصناديق بتساعد على حجب الرؤية (Break Sightlines)، وده بيخلي المطاردات أكثر تحديًا.

## 10. MakeBox()

```csharp
public static GameObject MakeBox(
    Transform parent,
    string name,
    Vector3 position,
    Vector3 size,
    Material material)
```

دي Utility Method بتنشئ Cube جاهز للاستخدام:

1. `GameObject.CreatePrimitive(PrimitiveType.Cube)` لإنشاء Cube ومعاه Collider.
2. تحديد الاسم.
3. ربطه بالـ Parent.
4. تحديد Position وScale.
5. تعيين Material باستخدام `sharedMaterial`.
6. إرجاع الـ GameObject.

الميثود دي مستخدمة في إنشاء الأرضية والحوائط والسقف والصناديق واللمبات.

## 11. أهم العلاقات مع باقي المشروع

| Script | العلاقة |
|---|---|
| `LevelGrid` | تخزين شبكة المرحلة وتحويل الإحداثيات |
| `GameManager` | استدعاء Generate وإنشاء الجولة |
| `ProceduralMaterials` | توفير Materials للبيئة |
| `FlickerLight` | التحكم في وميض الإضاءة |
| `PlayerController` | استخدام PlayerSpawn |
| `Entity` | استخدام EntitySpawn وPatrolPoints |
| `GameManager / SpawnItems` | استخدام مواقع الفيوزات والبطاريات والاختباء |

## 12. أسئلة متوقعة في المناقشة

**Q1: What is Procedural Generation?**

إنشاء محتوى اللعبة تلقائيًا باستخدام Algorithms بدل تصميم كل مرحلة يدويًا.

**Q2: What is a Random Seed?**

قيمة بتحدد سلسلة الأرقام العشوائية المستخدمة في التوليد، واستخدام نفس Seed مع نفس الخوارزمية يسمح بإعادة إنتاج نفس النتائج.

**Q3: Why did you separate GenerateData from Generate?**

لفصل تصميم المرحلة عن إنشاء الـ GameObjects، وده بيسهل اختبار التصميم من غير بناء البيئة ثلاثية الأبعاد.

**Q4: Why do you create additional corridors?**

لإنشاء Loops وطرق بديلة تساعد اللاعب على الهروب والمناورة أثناء المطاردة.

**Q5: Why use Static Batching?**

لتقليل Draw Calls عن طريق تجميع Static Objects وتحسين أداء Rendering.

**Q6: Why use a separate Random Generator for decoration?**

عشان تغيير الديكورات والإضاءة ما يغيرش تخطيط الغرف والممرات.

**Q7: What is the purpose of LevelData?**

تجميع كل بيانات المرحلة ومواقع العناصر في Object واحد يسهل على باقي الأنظمة استخدامه.

## الخلاصة

`LevelGenerator` هو المسؤول عن إنشاء مراحل Hollowmere بشكل Procedural، بداية من تصميم الغرف والممرات، مرورًا بتحديد أماكن العناصر، وانتهاءً ببناء البيئة ثلاثية الأبعاد وإضافة الإضاءة والديكورات.
