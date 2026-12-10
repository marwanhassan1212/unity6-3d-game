# UIBuilder.cs — شرح الكود بالكامل

## 1. فكرة الـ Script

`UIBuilder` عبارة عن **Static Helper Class** مسؤولة عن إنشاء عناصر الـ UI برمجيًا باستخدام Unity uGUI بدل ما ننشئها يدويًا من الـ Editor أو نعتمد على Prefabs.

الـ Class بتوفر Methods جاهزة لإنشاء:
- Canvas.
- Panels وImages.
- Text Labels.
- Buttons.
- Sliders.
- Progress Bars.
- وتحديد أماكن وأحجام العناصر.

بالتالي أي Script محتاج ينشئ UI يقدر يستخدم `UIBuilder` بدل ما يكرر نفس الكود كل مرة.

---

## 2. Imports والـ Namespace

```csharp
using UnityEngine;
using UnityEngine.UI;

namespace Hollowmere.UI
```

- `UnityEngine`: للوصول إلى GameObject وTransform وVector2 وColor وباقي أدوات Unity.
- `UnityEngine.UI`: لاستخدام عناصر uGUI زي Canvas وImage وText وButton وSlider.
- `Hollowmere.UI`: بيحدد إن الكلاس تابع لنظام واجهة المستخدم في المشروع.

---

## 3. تعريف الـ Class والمتغيرات

```csharp
public static class UIBuilder
{
    static Font _font;
    static Sprite _white;
```

- `static class`: معناها إننا نقدر نستدعي Methods الكلاس مباشرة باستخدام `UIBuilder.MethodName()` من غير إنشاء Object.
- `_font`: بيحتفظ بالـ Font المستخدم في النصوص.
- `_white`: بيحتفظ بـ Sprite أبيض بسيط نستخدمه في عناصر الـ UI.

الاتنين Static عشان يتم إنشاء الموارد مرة واحدة وإعادة استخدامها بدل إنشاء نسخة جديدة في كل مرة.

---

## 4. UiFont Property

```csharp
public static Font UiFont
{
    get
    {
        if (_font != null) return _font;

        _font = Resources.GetBuiltinResource<Font>("LegacyRuntime.ttf");
        if (_font == null) _font = Resources.GetBuiltinResource<Font>("Arial.ttf");
        return _font;
    }
}
```

الـ Property دي مسؤولة عن توفير الخط المستخدم في عناصر Text.

- `get`: بتتنفذ لما نطلب قيمة `UiFont`.
- `if (_font != null)`: لو الخط اتحمّل قبل كده، يرجعه مباشرة.
- `Resources.GetBuiltinResource<Font>()`: بيحاول يحمّل Font مدمج مع Unity.
- `LegacyRuntime.ttf`: الاسم الأساسي اللي الكود بيجربه.
- `Arial.ttf`: اسم بديل لو المحاولة الأولى فشلت.
- `return _font`: بيرجع الخط.

**ليه استخدمنا الطريقة دي؟**

عشان الخط يتحمّل عند أول استخدام فقط، وبعد كده نعيد استخدام نفس المرجع. وده مثال على Lazy Initialization.

---

## 5. WhiteSprite Property

```csharp
public static Sprite WhiteSprite
{
    get
    {
        if (_white != null) return _white;

        var tex = new Texture2D(4, 4, TextureFormat.RGBA32, false);
        var pixels = new Color32[16];

        for (int i = 0; i < pixels.Length; i++)
            pixels[i] = new Color32(255, 255, 255, 255);

        tex.SetPixels32(pixels);
        tex.Apply();

        _white = Sprite.Create(
            tex,
            new Rect(0, 0, 4, 4),
            new Vector2(0.5f, 0.5f)
        );

        return _white;
    }
}
```

الـ Property دي بتنشىء Sprite أبيض صغير ونستخدمه كصورة أساسية لعناصر الـ UI.

**شرح الأجزاء:**

- `Texture2D(4, 4, ...)`: إنشاء Texture أبعادها 4×4 pixels.
- `TextureFormat.RGBA32`: كل Pixel بيحتوي على Red وGreen وBlue وAlpha.
- `false`: عدم إنشاء Mip Maps.
- `Color32[16]`: مصفوفة فيها 16 Pixel.
- `new Color32(255,255,255,255)`: كل Pixel أبيض بالكامل ومعتم.
- `SetPixels32()`: نقل ألوان الـ Pixels إلى الـ Texture.
- `Apply()`: تطبيق التعديلات على الـ Texture.
- `Sprite.Create()`: تحويل الـ Texture إلى Sprite.
- `Rect(0,0,4,4)`: تحديد الجزء المستخدم من الصورة.
- `Pivot (0.5,0.5)`: تحديد نقطة الارتكاز في المنتصف.

**ليه محتاجين WhiteSprite؟**

لأن بعض أنواع Image، خصوصًا `Image.Type.Filled` المستخدمة في الـ Progress Bars، محتاجة Sprite حقيقي عشان ترسم الـ Fill بشكل صحيح.

---

## 6. ألوان الواجهة

```csharp
public static readonly Color Ink = new Color(0.88f, 0.87f, 0.84f, 1f);
public static readonly Color Dim = new Color(0.60f, 0.59f, 0.57f, 1f);
public static readonly Color Accent = new Color(0.85f, 0.62f, 0.25f, 1f);
public static readonly Color Danger = new Color(0.82f, 0.24f, 0.20f, 1f);
```

دي ألوان ثابتة بيستخدمها نظام الـ UI:

- `Ink`: اللون الأساسي الفاتح للنصوص.
- `Dim`: لون أهدى للعناصر الأقل أهمية أو غير المتاحة.
- `Accent`: اللون المميز للواجهة.
- `Danger`: لون التحذير والخطر.

`readonly` معناها إننا نقدر نحدد قيمة المتغير وقت تعريفه، لكن مش نقدر نعمل له Assignment جديد بعد كده.

أما `Color` فبتستقبل قيم RGBA، وكل قيمة عادةً بتكون بين 0 و1.

---

## 7. CreateCanvas()

```csharp
public static Canvas CreateCanvas(string name, int sortOrder)
```

الميثود دي بتنشىء Canvas جديد مسؤول عن عرض عناصر الـ UI.

**الخطوات:**

1. إنشاء GameObject بالاسم اللي استقبلناه.
2. إضافة Component من نوع `Canvas`.
3. ضبط `renderMode` على `ScreenSpaceOverlay` عشان الواجهة تظهر فوق المشهد مباشرة.
4. ضبط `sortingOrder` لتحديد ترتيب ظهور الـ Canvas مقارنة بغيره.

بعد كده بنضيف `CanvasScaler`:

```csharp
scaler.uiScaleMode = CanvasScaler.ScaleMode.ScaleWithScreenSize;
scaler.referenceResolution = new Vector2(1920f, 1080f);
scaler.screenMatchMode = CanvasScaler.ScreenMatchMode.MatchWidthOrHeight;
scaler.matchWidthOrHeight = 0.5f;
```

- `ScaleWithScreenSize`: يخلي حجم الواجهة يتناسب مع دقة الشاشة.
- `referenceResolution`: الدقة المرجعية اللي التصميم مبني عليها.
- `MatchWidthOrHeight`: يوازن بين العرض والارتفاع.
- `0.5f`: قيمة وسط بين العرض والارتفاع.

وأخيرًا:

```csharp
go.AddComponent<GraphicRaycaster>();
```

إضافة `GraphicRaycaster` عشان Unity يقدر يحدد عناصر UI اللي المستخدم بيضغط عليها بالماوس.

**Return:** بترجع الـ Canvas بعد إنشائه.

---

## 8. Stretch()

```csharp
public static RectTransform Stretch(
    GameObject go,
    float left = 0f,
    float bottom = 0f,
    float right = 0f,
    float top = 0f
)
```

الميثود دي بتخلي عنصر UI يتمدد بالنسبة لمساحة الـ Parent بتاعه.

```csharp
var rect = go.GetComponent<RectTransform>();
if (rect == null) rect = go.AddComponent<RectTransform>();
```

بتحاول تجيب `RectTransform`، ولو مش موجود بتضيفه.

الفرق بين `Transform` و`RectTransform` إن الأخير مخصص لعناصر UI وبيتعامل مع Anchors وPivot والأبعاد.

```csharp
rect.anchorMin = Vector2.zero;
rect.anchorMax = Vector2.one;
```

- `anchorMin = (0,0)`: أقل Anchor عند أسفل يسار الـ Parent.
- `anchorMax = (1,1)`: أعلى Anchor عند أعلى يمين الـ Parent.

وبالتالي العنصر يتمدد على مساحة الـ Parent.

```csharp
rect.offsetMin = new Vector2(left, bottom);
rect.offsetMax = new Vector2(-right, -top);
```

القيم دي بتحدد المسافات بين حدود العنصر وحدود الـ Parent.

القيم الافتراضية صفر معناها إنه يغطي المساحة بالكامل.

**Return:** بترجع RectTransform بعد ضبطه.

---

## 9. Place()

```csharp
public static RectTransform Place(
    GameObject go,
    Vector2 anchor,
    Vector2 pivot,
    Vector2 anchoredPosition,
    Vector2 size
)
```

الميثود دي بتحدد مكان وحجم عنصر UI.

- `anchor`: نقطة ارتباط العنصر بالـ Parent.
- `pivot`: نقطة الارتكاز الخاصة بالعنصر.
- `anchoredPosition`: موقع العنصر بالنسبة للـ Anchor.
- `size`: أبعاد العنصر.

```csharp
rect.anchorMin = anchor;
rect.anchorMax = anchor;
```

بنخلي الـ Min والـ Max متساويين، وبالتالي العنصر مرتبط بنقطة Anchor واحدة بدل ما يتمدد بين نقطتين.

```csharp
rect.pivot = pivot;
rect.anchoredPosition = anchoredPosition;
rect.sizeDelta = size;
```

بنحدد نقطة الارتكاز، والموقع، والحجم.

**مثال:** لو عايزين عنصر في منتصف الشاشة، نستخدم Anchor بقيمة `(0.5, 0.5)`.

---

## 10. MakePanel()

```csharp
public static Image MakePanel(Transform parent, string name, Color color)
```

الميثود دي بتنشىء Panel أو Image داخل Parent معين.

```csharp
var go = new GameObject(name);
go.transform.SetParent(parent, false);
var image = go.AddComponent<Image>();
image.color = color;
return image;
```

- إنشاء GameObject بالاسم المحدد.
- `SetParent(parent, false)`: وضعه كـ Child للـ Parent، مع عدم الاحتفاظ بالـ World Transform.
- إضافة Image Component.
- تحديد لون الصورة.
- إرجاع Image لاستخدامه أو تعديل خصائصه بعد كده.

---

## 11. MakeLabel()

```csharp
public static Text MakeLabel(
    Transform parent,
    string name,
    string content,
    int size,
    TextAnchor alignment = TextAnchor.MiddleCenter,
    Color? color = null
)
```

الميثود دي بتنشىء Text Element.

**Parameters:**

- `parent`: العنصر الأب.
- `name`: اسم الـ GameObject.
- `content`: النص اللي هيظهر.
- `size`: حجم الخط.
- `alignment`: محاذاة النص، والافتراضي في المنتصف.
- `color`: لون النص، وهو Optional.

```csharp
text.font = UiFont;
text.text = content;
text.fontSize = size;
text.alignment = alignment;
text.color = color ?? Ink;
```

بنحدد الخط والنص والحجم والمحاذاة واللون.

`Color?` معناها Nullable Color، و`??` معناها لو اللون المرسل null استخدم `Ink`.

```csharp
text.horizontalOverflow = HorizontalWrapMode.Wrap;
text.verticalOverflow = VerticalWrapMode.Overflow;
```

- `Wrap`: يسمح للنص بالنزول لسطر جديد عند الحاجة.
- `Overflow`: يسمح للنص بالامتداد رأسيًا بدل قصه.

```csharp
text.raycastTarget = false;
```

معناها إن النص نفسه مش هيستقبل UI Raycast، وده مفيد عشان النصوص ما تعطلش الضغط على العناصر اللي تحتها.

**Return:** بترجع Text Component.

---

## 12. MakeButton()

```csharp
public static Button MakeButton(
    Transform parent,
    string label,
    Vector2 anchoredPosition,
    Vector2 size,
    UnityEngine.Events.UnityAction onClick
)
```

الميثود دي بتنشىء Button وتربطه بالوظيفة اللي المفروض تتنفذ عند الضغط عليه.

**الخطوات:**

1. إنشاء GameObject باسم `Button_` وبعده اسم الزر.
2. إضافته للـ Parent.
3. استخدام `Place()` لتحديد مكانه وحجمه.
4. إضافة Image وتحديد لون الخلفية.
5. إضافة Button Component.

```csharp
button.targetGraphic = image;
```

بتحدد الصورة اللي الـ Button هيطبق عليها تأثيرات الألوان.

بعد كده بنضبط:

- `normalColor`: اللون الطبيعي.
- `highlightedColor`: اللون عند مرور المؤشر.
- `pressedColor`: اللون أثناء الضغط.
- `fadeDuration`: مدة الانتقال بين الألوان.

```csharp
button.colors = colors;
```

تطبيق إعدادات الألوان.

```csharp
if (onClick != null)
    button.onClick.AddListener(onClick);
```

لو فيه Action تم تمريره، بنربطه بحدث الضغط على الزر.

`UnityAction` هو Delegate خاص بأحداث Unity، بيسمح بتمرير Method تتنفذ عند الضغط.

بعد كده بنستخدم `MakeLabel()` لإنشاء النص داخل الزر، و`Stretch()` عشان النص يغطي مساحة الزر.

**Return:** بترجع Button Component.

---

## 13. MakeSlider()

```csharp
public static Slider MakeSlider(
    Transform parent,
    Vector2 anchoredPosition,
    Vector2 size,
    float min,
    float max,
    float value,
    UnityEngine.Events.UnityAction<float> onChanged
)
```

الميثود دي بتنشىء Slider بدون Handle، بحيث يظهر كشريط تحكم بدل الشكل التقليدي اللي فيه مقبض.

**Parameters:**

- `min`: أقل قيمة.
- `max`: أكبر قيمة.
- `value`: القيمة الابتدائية.
- `onChanged`: Method تتنفذ لما قيمة Slider تتغير.

أولًا بننشئ GameObject ونضيف Image للخلفية، وبعدها Slider Component.

```csharp
slider.targetGraphic = background;
slider.direction = Slider.Direction.LeftToRight;
slider.minValue = min;
slider.maxValue = max;
```

- `targetGraphic`: الصورة المرتبطة بتفاعل Slider.
- `LeftToRight`: اتجاه زيادة القيمة من الشمال لليمين.
- `minValue` و`maxValue`: حدود القيم.

بعد كده بننشئ `FillArea` و`Fill` كـ Child Objects.

```csharp
Stretch(fillArea, 2f, 2f, 2f, 2f);
```

بيخلي منطقة الـ Fill تتمدد داخل الخلفية مع ترك مسافة 2 pixels من كل ناحية.

```csharp
fillRect.anchorMin = Vector2.zero;
fillRect.anchorMax = new Vector2(0f, 1f);
fillRect.sizeDelta = Vector2.zero;
```

بنحدد الـ Anchors الخاصة بمنطقة التعبئة بحيث يبدأ الـ Fill من الشمال ويتمدد حسب قيمة Slider.

```csharp
slider.fillRect = fillRect;
slider.value = value;
```

ربط الـ Fill بالـ Slider وتحديد القيمة الابتدائية.

```csharp
if (onChanged != null)
    slider.onValueChanged.AddListener(onChanged);
```

ربط الـ Callback اللي هيستقبل القيمة الجديدة عند تغيير Slider.

**Return:** بترجع Slider Component.

---

## 14. MakeBar()

```csharp
public static Image MakeBar(
    Transform parent,
    string name,
    Vector2 anchoredPosition,
    Vector2 size,
    Color color,
    Vector2 anchor,
    Vector2 pivot
)
```

الميثود دي بتنشىء Progress Bar غير تفاعلي، زي Battery وStamina وBreath في الـ HUD.

أولًا بننشئ الخلفية:

```csharp
var back = MakePanel(
    parent,
    name + "_bg",
    new Color(0f, 0f, 0f, 0.55f)
);
```

بعدها بنحدد مكانها وحجمها باستخدام `Place()`.

```csharp
var fill = MakePanel(back.transform, name + "_fill", color);
```

بننشئ عنصر Fill داخل الخلفية.

```csharp
rect.anchorMin = Vector2.zero;
rect.anchorMax = Vector2.one;
rect.offsetMin = new Vector2(2f, 2f);
rect.offsetMax = new Vector2(-2f, -2f);
```

بنخلي الـ Fill يغطي مساحة الخلفية تقريبًا، مع ترك هامش داخلي مقداره 2 pixels.

```csharp
fill.sprite = WhiteSprite;
fill.type = Image.Type.Filled;
fill.fillMethod = Image.FillMethod.Horizontal;
fill.fillOrigin = (int)Image.OriginHorizontal.Left;
fill.fillAmount = 1f;
```

- `sprite`: الصورة المستخدمة في الرسم.
- `Filled`: يخلي الصورة تتملى تدريجيًا.
- `Horizontal`: التعبئة تكون أفقيًا.
- `fillOrigin`: بداية التعبئة من الشمال.
- `fillAmount = 1`: الشريط ممتلئ بالكامل.

```csharp
fill.raycastTarget = false;
```

الشريط مش محتاج يستقبل ضغطات أو تفاعل.

**Return:** بترجع Image الخاصة بالـ Fill، وده مهم لأن الـ HUD بيغير `fillAmount` و`color` بعد كده.

---

## 15. علاقة UIBuilder بباقي المشروع

`UIBuilder` مش مسؤول عن إدارة اللعبة أو تحديث قيم اللاعب، هو مسؤول عن إنشاء عناصر الواجهة فقط.

أمثلة على استخدامه:

- `HUD`: بيستخدمه لإنشاء عناصر الـ HUD زي النصوص والـ Bars والـ Panels.
- أي UI Script تاني: يقدر يستخدم `CreateCanvas()` و`MakeButton()` و`MakeSlider()` لإنشاء واجهته.

بالتالي بنفصل **UI Construction** عن **UI Logic**.

---

## 16. أسئلة متوقعة في المناقشة (Viva Questions)

**Q1: Why did you use a static class?**

عشان نقدر نستدعي أدوات إنشاء الـ UI مباشرة من غير ما ننشئ Instance من الكلاس.

**Q2: Why did you create WhiteSprite manually?**

عشان نوفر Sprite أساسي لعناصر Image، خصوصًا الـ Filled Bars، بدل الاعتماد على Assets خارجية.

**Q3: What is the difference between Transform and RectTransform?**

`Transform` بيحدد موقع ودوران وحجم GameObjects العادية، أما `RectTransform` فهو مخصص لعناصر UI وبيوفر Anchors وPivot وSize.

**Q4: What is CanvasScaler used for?**

عشان حجم عناصر الـ UI يتناسب مع دقة الشاشة المختلفة.

**Q5: Why use UnityAction?**

عشان نقدر نمرر Method للزر أو Slider وتتَنفذ لما يحصل تفاعل.

**Q6: Why use Legacy uGUI instead of TextMeshPro?**

حسب تصميم المشروع، عشان نقلل خطوات الإعداد المطلوبة عند عمل Clone جديد للمشروع، ونتجنب الاعتماد على استيراد TMP Essential Resources.

**Q7: What is the difference between MakeSlider and MakeBar?**

`MakeSlider` عنصر تفاعلي المستخدم يقدر يغير قيمته، أما `MakeBar` مجرد مؤشر بصري لعرض قيمة زي البطارية أو الـ Stamina.

---

## الخلاصة

`UIBuilder` هو المسؤول عن توفير أدوات موحدة لإنشاء عناصر واجهة المستخدم برمجيًا داخل Hollowmere.

أهم ميزة فيه إنه بيمنع تكرار كود إنشاء عناصر UI في أكتر من Script، وبيخلي تصميم الواجهة وإعداداتها متناسقة، مع عدم الاعتماد على Prefabs خارجية.
