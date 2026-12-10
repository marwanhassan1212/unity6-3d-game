# LevelGrid.cs — شرح الكود

## 1. وظيفة الكلاس

`LevelGrid` مسؤول عن حاجتين أساسيتين:

- تخزين الخلايا المفتوحة والمغلقة في المرحلة (Walkability Grid).
- حساب أقصر مسار بين نقطتين باستخدام خوارزمية A*.

بدل استخدام Unity NavMesh، المشروع بيستخدم Custom A* مناسب لتصميم المرحلة المعتمد على Grid.

## 2. إعدادات الـ Grid

```csharp
public readonly int Width;
public readonly int Height;
public readonly float CellSize;

readonly bool[] _walkable;
```

- `Width`: عرض الشبكة بعدد الخلايا.
- `Height`: ارتفاع الشبكة بعدد الخلايا.
- `CellSize`: حجم كل خلية في العالم.
- `_walkable`: Array بتحدد إذا كانت كل خلية قابلة للمشي أم لا.

`readonly` معناها إن المرجع أو القيمة لا يمكن إعادة تعيينها بعد التهيئة.

### Constructor

```csharp
public LevelGrid(int width, int height, float cellSize)
{
    Width = width;
    Height = height;
    CellSize = cellSize;
    _walkable = new bool[width * height];
}
```

بينشئ Grid بالأبعاد المطلوبة، وكل الخلايا بتبدأ `false`، يعني غير قابلة للمشي.

استخدام Array واحدة بدل Array ثنائية الأبعاد بيخزن الخلايا بطريقة خطية، باستخدام Index محسوب من X وY.

## 3. التعامل مع الخلايا

### InBounds()

```csharp
public bool InBounds(int x, int y)
```

بتتأكد إن إحداثيات الخلية داخل حدود الـ Grid.

### IsWalkable()

بتتحقق إن الخلية داخل الحدود وقابلة للمشي.

### SetWalkable()

بتغير حالة الخلية إلى Walkable أو Blocked، بشرط إنها تكون داخل الحدود.

### CellToWorld()

بتحول إحداثيات Grid إلى World Position في Unity.

```csharp
new Vector3(x * CellSize, 0f, y * CellSize);
```

### WorldToCell()

بتحول World Position إلى أقرب Cell باستخدام `Mathf.RoundToInt`.

وده بيسمح للنظام بالتعامل مع مواقع العالم بدل ما يحتاج إحداثيات Grid مباشرة.

## 4. NearestWalkable()

```csharp
public Vector2Int NearestWalkable(Vector3 world, int maxRadius = 12)
```

بتبحث عن أقرب خلية قابلة للمشي لموقع معين.

الخطوات:

1. تحويل الموقع من World إلى Cell.
2. لو الخلية Walkable ترجعها مباشرة.
3. لو مش Walkable، تبدأ البحث في Rings حوالين الخلية.
4. تبحث لحد `maxRadius`.
5. ترجع أول خلية Walkable تلاقيها.

البحث بيتم في حدود كل Ring فقط، مش في كل المربع الداخلي مرة تانية.

لو مفيش خلية مناسبة، بترجع نقطة البداية نفسها.

## 5. A* Pathfinding

دي أهم وظيفة في الملف.

A* Algorithm بتبحث عن مسار مناسب بين نقطة البداية والهدف، مع استخدام تكلفة الحركة وتقدير المسافة المتبقية.

### Neighbours

```csharp
static readonly Vector2Int[] Neighbours =
{
    new Vector2Int( 1,  0), new Vector2Int(-1,  0),
    new Vector2Int( 0,  1), new Vector2Int( 0, -1),
    new Vector2Int( 1,  1), new Vector2Int( 1, -1),
    new Vector2Int(-1,  1), new Vector2Int(-1, -1),
};
```

بتحدد الـ 8 اتجاهات الممكنة للحركة:

- 4 اتجاهات أساسية: أعلى وأسفل ويمين وشمال.
- 4 اتجاهات قطرية: Diagonal.

### Dictionaries

```csharp
readonly Dictionary<int, int> _cameFrom;
readonly Dictionary<int, float> _gScore;
```

- `_cameFrom`: بتخزن الخلية السابقة لكل خلية، عشان نقدر نرجع المسار بعد الوصول للهدف.
- `_gScore`: بتخزن أقل تكلفة معروفة للوصول لكل خلية من البداية.

### FindPath()

```csharp
public List<Vector3> FindPath(
    Vector3 fromWorld,
    Vector3 toWorld,
    int maxNodes = 4000)
```

الميثود الرئيسية لحساب المسار.

**أولًا: تجهيز البداية والهدف**

بتحول النقطتين إلى أقرب Walkable Cells باستخدام `NearestWalkable()`.

لو البداية والهدف نفس الخلية، بترجع List فاضية.

**ثانيًا: تجهيز البحث**

- تنظيف Dictionaries القديمة.
- إنشاء `MinHeap` لتخزين الخلايا المطلوب فحصها حسب الأولوية.
- حساب Index للبداية والهدف.
- تسجيل تكلفة البداية بصفر.

**ثالثًا: تنفيذ A***

طالما فيه خلايا في الـ Open List ولسه ما وصلناش للحد الأقصى:

1. استخراج الخلية صاحبة أقل Priority باستخدام `Pop()`.
2. لو وصلنا للهدف، نوقف البحث.
3. نحدد إحداثيات الخلية الحالية.
4. نفحص الجيران الثمانية.
5. نتجاهل أي خلية خارج الحدود أو غير Walkable.
6. نحسب تكلفة الحركة.
7. نحدّث بيانات المسار لو لقينا طريق بتكلفة أقل.
8. نضيف الخلية للـ Heap.

### منع المرور القطري خلال الحوائط

```csharp
if (ox != 0 && oy != 0 &&
    (!IsWalkable(cx + ox, cy) || !IsWalkable(cx, cy + oy)))
    continue;
```

لو الحركة قطرية، لازم الخليتين المجاورتين أفقيًا ورأسيًا يكونوا Walkable.

ده بيمنع الكيان من المرور قطريًا من خلال ركن حائط.

### حساب تكلفة الحركة

```csharp
float step = (ox != 0 && oy != 0) ? 1.41421f : 1f;
```

- الحركة العادية تكلفتها `1`.
- الحركة القطرية تكلفتها تقريبًا `1.41421`، وهي قيمة √2.

### G Score و F Score

```csharp
float tentative = currentG + step;
```

`G Score` هي تكلفة الوصول من البداية للخلية الحالية.

أما الأولوية اللي بتتحط في الـ Heap فهي:

```csharp
tentative + Heuristic(next, goal)
```

وده بيمثل:

\[
F = G + H
\]

- `G`: التكلفة الفعلية من البداية.
- `H`: التكلفة التقديرية من الخلية الحالية للهدف.
- `F`: القيمة المستخدمة لتحديد أولوية البحث.

### استرجاع المسار

بعد الوصول للهدف:

1. نبدأ من خلية الهدف.
2. نرجع للخلايا السابقة باستخدام `_cameFrom`.
3. نخزن الخلايا في List عكسية.
4. نعكس الترتيب أثناء تحويلها إلى World Positions.
5. نرجع المسار بدون خلية البداية.

لو مفيش طريق أو انتهت ميزانية البحث، بترجع List فاضية.

## 6. Index() و Heuristic()

### Index()

```csharp
int Index(Vector2Int c) => c.y * Width + c.x;
```

بتحول إحداثيات X وY إلى Index واحد داخل الـ Array.

### Heuristic()

بتستخدم Octile Distance، وهي مناسبة للحركة في 8 اتجاهات مع تكلفة الحركة القطرية √2.

بتساعد A* تتوقع المسافة المتبقية للهدف من غير ما تقلل تكلفة المسار المثالي.

## 7. MinHeap

`MinHeap` عبارة عن Binary Min-Heap، وبيستخدمه A* لاختيار الخلية صاحبة أقل F Score بسرعة.

أهم أجزائه:

- `_items`: تخزين أرقام الخلايا.
- `_priorities`: تخزين الأولويات المرتبطة بيها.
- `Count`: عدد العناصر الحالية.

### Constructor

بينشئ Arrays بالسعة الأولية المحددة.

### Push()

بتضيف عنصر جديد وتحافظ على ترتيب الـ Min-Heap، بحيث الأب تكون أولويته أقل من أو تساوي أولوية أبنائه.

لو السعة خلصت، بتكبر الـ Arrays باستخدام `Array.Resize`.

### Pop()

بتشيل العنصر صاحب أقل Priority، وبعدها تعيد ترتيب الـ Heap للحفاظ على خصائصه.

### Swap()

بتبدل عنصرين مع بعض في الـ Items والـ Priorities.

## 8. أهم العلاقات مع باقي المشروع

| Script | العلاقة |
|---|---|
| `LevelGenerator` | ينشئ Grid ويحدد الخلايا المفتوحة |
| `GameManager` | يستخدم LevelGenerator لإنشاء المرحلة |
| `Entity` | يمكنه استخدام FindPath للتحرك بين المواقع |
| `LevelData` | يحتفظ بمرجع LevelGrid الخاص بالمرحلة |

## 9. أسئلة متوقعة في المناقشة

**Q1: What is A* Pathfinding?**

خوارزمية للبحث عن مسار مناسب بين نقطتين باستخدام التكلفة الفعلية وتقدير المسافة المتبقية.

**Q2: What is the difference between G, H and F?**

- G: تكلفة الوصول من البداية.
- H: تقدير المسافة المتبقية.
- F: مجموع G وH، وبيحدد أولوية البحث.

**Q3: Why did you use A* instead of NavMesh?**

لأن المرحلة مبنية أصلًا على Grid، فتنفيذ A* مخصص بيسهل التحكم والاختبار ومش محتاج NavMesh Baking أو Package إضافي.

**Q4: Why use eight neighbours?**

للسماح بالحركة في الاتجاهات الأساسية والقطرية.

**Q5: Why prevent diagonal corner cutting?**

عشان نمنع الشخصية أو العدو من المرور خلال أركان الحوائط.

**Q6: What is the purpose of MinHeap?**

اختيار الخلية صاحبة أقل F Score بكفاءة أثناء البحث.

**Q7: What happens if no path is found?**

الميثود بترجع List فاضية.

## الخلاصة

`LevelGrid` هو نظام الشبكة والـ Pathfinding في Hollowmere؛ بيحدد الخلايا القابلة للمشي، ويحول الإحداثيات بين Grid وWorld، وينفذ A* عشان يحسب مسارات الحركة داخل المرحلة.
