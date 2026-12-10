# SaveSystem.cs — شرح الكود

## 1. وظيفة الكلاس

`SaveSystem` هو نظام التخزين في اللعبة، وبيوفر 3 عمليات أساسية:

- `Save`: حفظ البيانات.
- `Load`: تحميل البيانات.
- `Delete`: حذف ملف البيانات.

الكلاس `static`، يعني نقدر نستخدمه مباشرة من غير إنشاء Object.

## 2. Imports & Namespace

```csharp
using System;
using System.IO;
using UnityEngine;
```

- `System`: لاستخدام `Exception`.
- `System.IO`: للتعامل مع الملفات والمجلدات.
- `UnityEngine`: لاستخدام `Application` و`JsonUtility` و`Debug`.

## 3. PathFor()

```csharp
static string PathFor(string fileName)
{
    return Path.Combine(Application.persistentDataPath, fileName);
}
```

بتحدد المسار الكامل للملف.

- `Application.persistentDataPath`: مكان مخصص لحفظ بيانات اللعبة بشكل دائم على جهاز اللاعب.
- `Path.Combine`: بتجمع مسار المجلد مع اسم الملف بطريقة مناسبة لنظام التشغيل.

مثال: لو اسم الملف `settings.json`، الميثود بترجع مساره داخل مجلد حفظ بيانات اللعبة.

## 4. Save()

```csharp
public static void Save<T>(string fileName, T data) where T : class
```

الميثود دي Generic، يعني تقدر تحفظ أنواع Classes مختلفة بدل ما تكون مخصصة لكلاس واحد.

- `T`: نوع البيانات المطلوب حفظها.
- `fileName`: اسم الملف.
- `data`: الـ Object اللي عايزين نحفظه.
- `where T : class`: بتشترط إن النوع المستخدم يكون Reference Type.

### خطوات الحفظ

1. تحديد المسار النهائي باستخدام `PathFor`.
2. إنشاء مسار مؤقت بإضافة `.tmp` لاسم الملف.
3. إنشاء مجلد الحفظ لو مش موجود.
4. تحويل البيانات إلى JSON باستخدام:

```csharp
JsonUtility.ToJson(data, true)
```

القيمة `true` معناها تنسيق JSON بشكل مقروء ومنظم (Pretty Print).

5. كتابة البيانات في الملف المؤقت باستخدام `File.WriteAllText`.
6. لو الملف الأصلي موجود، يتم حذفه.
7. نقل الملف المؤقت إلى المسار النهائي باستخدام `File.Move`.

استخدام الملف المؤقت هدفه تقليل احتمالية تلف ملف الحفظ لو حصلت مشكلة أثناء الكتابة.

## 5. Load()

```csharp
public static T Load<T>(string fileName) where T : class
```

مسؤولة عن استرجاع البيانات:

1. تحدد مسار الملف.
2. تتأكد إن الملف موجود باستخدام `File.Exists`.
3. لو مش موجود ترجع `null`.
4. تقرأ محتواه باستخدام `File.ReadAllText`.
5. تحول JSON إلى Object باستخدام:

```csharp
JsonUtility.FromJson<T>(File.ReadAllText(path))
```

وبالتالي نقدر نسترجع البيانات بنفس نوع الكلاس اللي اتحفظ.

## 6. Delete()

```csharp
public static void Delete(string fileName)
```

مسؤولة عن حذف ملف الحفظ:

- تحدد مساره.
- تتأكد إنه موجود.
- تحذفه باستخدام `File.Delete`.

## 7. Exception Handling

كل عملية من العمليات الثلاث موجودة داخل `try-catch`.

```csharp
catch (Exception e)
{
    Debug.LogWarning($"[Hollowmere] Save failed for {fileName}: {e.Message}");
}
```

لو حصل خطأ أثناء التعامل مع الملفات، البرنامج يمسك الـ Exception ويعرض Warning في Unity Console بدل ما يسيب الخطأ يوقف عملية الحفظ أو التحميل بشكل غير متحكم فيه.

في `Load()`، عند حدوث خطأ بترجع `null`.

## 8. العلاقة مع باقي المشروع

- `GameSettings.Load()`: بيستخدم `SaveSystem.Load` لاسترجاع الإعدادات.
- `GameSettings.Save()`: بيستخدم `SaveSystem.Save` لحفظ الإعدادات.
- `GameManager`: بيستدعي حفظ الإعدادات قبل الخروج من اللعبة.

## 9. أسئلة متوقعة في المناقشة

**Q1: What is the purpose of SaveSystem?**

توفير نظام مركزي لحفظ وتحميل وحذف بيانات اللعبة باستخدام JSON.

**Q2: Why did you use persistentDataPath?**

لأنه بيوفر مكان مخصص لبيانات اللعبة يفضل موجود بعد إغلاق التطبيق.

**Q3: What is JSON?**

صيغة نصية لتخزين وتبادل البيانات بشكل منظم، وبتسمح بتحويل Objects إلى نص والعكس.

**Q4: Why did you use a temporary file?**

لتقليل خطر تلف ملف الحفظ الأصلي لو حصل Crash أثناء الكتابة.

**Q5: What is the purpose of try-catch?**

التعامل مع الأخطاء المحتملة أثناء عمليات الملفات ومنعها من التسبب في توقف غير متحكم فيه.

**Q6: What does Generic Method mean?**

Method بتتعامل مع أنواع بيانات مختلفة باستخدام Type Parameter زي `T` بدل تحديد نوع واحد فقط.

## الخلاصة

`SaveSystem` هو المسؤول عن Persistence في اللعبة؛ بيحول البيانات إلى JSON ويحفظها في ملف، ويقدر يسترجعها أو يحذفها، مع التعامل مع الأخطاء المحتملة.
