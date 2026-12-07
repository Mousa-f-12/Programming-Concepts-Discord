 ما هو `Change Tracker`؟
هو الجزء المسؤول في `EF Core` عن تتبّع التغييرات التي تحدث على الكائنات (`Entities`) داخل `DbContext`. يسمح لـ `EF Core` بمعرفة:
* ما هي الـ `Entities` التي تم تحميلها أو إرفاقها.
* ما حالة (`State`) كل `Entity`.
* ما القيم الأصلية (`Original Values`) لكل خاصية.
* ما التغييرات التي حدثت على القيم الحالية (`Current Values`).
* ما العمليات التي يجب تنفيذها (`INSERT` / `UPDATE` / `DELETE`) عند استدعاء `SaveChanges()`.

---

### حالات الكائن (`Entity States`)
هناك خمس حالات أساسية تصف وضع الـ `Entity` بالنسبة إلى `Change Tracker`:

| الحالة (`State`) | المعنى والوصف |
| :--- | :--- |
| `Detached` | الـ `Entity` غير متتبّعة بواسطة `DbContext` حالياً |
| `Added` | `Entity` جديدة تنتظر الإضافة إلى قاعدة البيانات |
| `Unchanged` | لا توجد تغييرات مكتشفة على الـ `Entity` منذ تحميلها |
| `Modified` | توجد تغييرات مكتشفة على خاصية واحدة أو أكثر في الـ `Entity` |
| `Deleted` | `Entity` موجودة في قاعدة البيانات وتم تعليمها للحذف |

> [!note] ملاحظة هامة
> تصف الحالة (`State`) وضع الـ `Entity` بالنسبة إلى `Change Tracker` في الذاكرة، وليس بالضرورة وضعها الفعلي في قاعدة البيانات قبل تنفيذ `SaveChanges()`.




---


# EF Core – Change Tracking Data

‫`Tracking Data` هي المعلومات التي يحتفظ بها **EF Core** داخل الـ `DbContext` لمتابعة الكائنات (`Entities`) ومعرفة التغييرات التي تحدث عليها.‬

---

### أين تُخزّن `Tracking Data`؟
* **مكان التخزين:** داخل ذاكرة التطبيق (`RAM`).
* **المسؤول عن إدارتها:** مكوّن `ChangeTracker` الموجود داخل `DbContext`.
* **مدة البقاء:** تنتهي بيانات التتبع وتُمسح بمجرد التخلص من الـ `DbContext` (`Dispose`).

---

### ماذا تحتوي `Tracking Data`؟
1. **`Entity Reference`:** مرجع يشير إلى كائن الـ `Entity` الموجود في الذاكرة.
2. **`Primary Key`:** المفتاح الأساسي الذي يمثل هوية الـ `Entity`.
3. **`Entity State`:** حالة الـ `Entity` الحالية (مثل: `Unchanged`، `Added`، `Modified`، `Deleted`).
4. **`Original Values`:** القيم الأصلية للخصائص لحظة جلبها أو إرفاقها.
5. **`Current Values`:** القيم الحالية للخصائص بعد أي تعديل في الكود.
6. **`Relationship Information`:** معلومات العلاقات والروابط بين الـ `Entities` المتتبّعة.

---

### أهمية `Tracking Data`
* **تحديد المعدّل:** معرفة الـ `Entities` التي طرأ عليها تعديل بدقة.
* **اكتشاف الفروقات:** مقارنة `Original Values` مع `Current Values` لتحديد الأعمدة المتغيرة فقط.
* **تجهيز الحفظ:** تحديد أوامر الـ `SQL` (`INSERT` / `UPDATE` / `DELETE`) التي يجب إرسالها إلى قاعدة البيانات عند استدعاء `SaveChanges()`.
* **تحسين الأداء (`Caching`):** تمكين دالة `Find()` من إعادة الـ `Entity` إذا كانت موجودة مسبقاً في `ChangeTracker` دون الحاجة لإرسال استعلام `SQL` جديد لقاعدة البيانات.

---

> [!abstract] Mental Anchor (الخلاصة الذهنية)
> `ChangeTracker` = ذاكرة إدارة ومتابعة حالة الـ `Entities` داخل `DbContext`، وليس نسخة مطابقة لقاعدة البيانات.


---

### لقطة القيم الأصلية (`Original Values Snapshot`)
عند جلب `Entity` باستخدام التتبع (`Tracking`)، يحتفظ `EF Core` بالقيم الأصلية للخصائص ضمن بيانات التتبع في الذاكرة:

```csharp
var student = context.Students.First(s => s.Id == 1);
// القيمة المحمّلة: Name = "Ali"
```

| `Entity Object` (Current) | `Original Snapshot` |
| :--- | :--- |
| `Name = "Ali"` | `Name = "Ali"` |

عند تعديل الخاصية في الكود:

```csharp
student.Name = "Ahmed";
```

| `Entity Object` (Current) | `Original Snapshot` |
| :--- | :--- |
| `Name = "Ahmed"` | `Name = "Ali"` |

**نقاط جوهرية:**
* القيم الحالية (`Current Values`) موجودة داخل كائن الـ `Entity` نفسه.
* القيم الأصلية (`Original Values Snapshot`) محفوظة بشكل منفصل ضمن بيانات التتبع.
* تعديل الـ `Entity` لا يُعدّل الـ `Original Snapshot`.
* لا ينشئ `EF Core` نسخة كاملة ثانية من الكائن؛ بل يحتفظ بالقيم الأصلية فقط كبيانات تتبع، وهو ما يُعرف باستراتيجية `Snapshot Tracking` الافتراضية.

---

### متى يتم إنشاء `Original Snapshot`؟
يتم الاحتفاظ بالقيم الأصلية **لحظة تحميل الـ `Entity` بطريقة `Tracking`** (أو إرفاقها)، وليس عند استدعاء `SaveChanges()`.

**التسلسل الزمني:**
1. تنفيذ الاستعلام (`Query Execution`).
2. استقبال البيانات من قاعدة البيانات.
3. `Materialization`: إنشاء كائن الـ `Entity` في الذاكرة.
4. تسجيل الكائن في `Change Tracker`.
5. حفظ القيم الأصلية ضمن بيانات التتبع (`Tracking Data`).

---

### أين يتم الاحتفاظ بالبيانات؟
تُخزّن كائنات الـ `Entities` وبيانات التتبع داخل **ذاكرة التطبيق (`RAM`)** وتحديداً ضمن نطاق عمر الـ `DbContext`:
* ليست محفوظة في قاعدة البيانات وليست مشتركة بين التطبيقات.
* يحتفظ `DbContext` بمراجع (`References`) إلى الكائنات المتتبّعة وبياناتها.
* إذا توقفت عن استخدام متغير الـ `Entity` في الكود، يظل `EF Core` محتفظاً بها ومتتبعاً لها طالما أن `DbContext` حي؛ ولا يستعيدها جامع القمامة (`Garbage Collector`) إلا بعد انتهاء صلاحية الـ `DbContext` أو فصل الكائن (`Detached`).

---

### هل يتتبع `EF Core` جميع بيانات قاعدة البيانات؟
**لا.** يتتبع `EF Core` فقط الكائنات التي تم تحميلها أو إرفاقها باستخدام `Tracking` داخل `DbContext` محدد. لذلك تعتمد تكلفة الذاكرة والأداء على عدد الكائنات والخصائص المتتبّعة فقط.

عند قراءة البيانات للعرض فقط دون تعديل، نستخدم:

```csharp
var students = context.Students.AsNoTracking().ToList();
```

> [!tip] تحسين الأداء
> استخدام `AsNoTracking()` لا يُعطّل الـ `Change Tracker` على مستوى التطبيق بالكامل، بل يجعل نتائج هذا الاستعلام تحديداً غير متتبّعة، مما يوفر الذاكرة ويسرّع الأداء.

---

### اكتشاف التغييرات (`Change Detection`)
هي عملية مقارنة `Original Values` مع `Current Values`. في استراتيجية `Snapshot Tracking`، لا يراقب `EF Core` كل عملية إسناد لحظياً؛ بل يكتشف التغييرات عند نقاط محددة، أشهرها قبل تنفيذ `SaveChanges()` تلقائياً، أو عند استدعاء الدالة يدوياً:

```csharp
context.ChangeTracker.DetectChanges();
```

---

### البنية التحتية لدالة `SaveChanges()`
تعمل `SaveChanges()` كمنسّق (`Orchestrator`) لعملية الحفظ وفق الخطوات التالية:

```text
  استدعاء SaveChanges()
         │
         ▼
  Change Detection (اكتشاف التغييرات)
         │
         ▼
  تحديد العمليات (Insert / Update / Delete)
         │
         ▼
  Database Provider (ترجمة العمليات إلى أوامر SQL)
         │
         ▼
  ADO.NET (فتح الاتصال وتنفيذ الأوامر على القاعدة)
         │
         ▼
  AcceptAllChanges() (قبول التغييرات وتحديث التتبع)
```

---

### ماذا يحدث بعد نجاح `SaveChanges()`؟
بعد نجاح الحفظ وقبول التغييرات افتراضياً، يتم تحديث `Original Snapshot` ليطابق القيم الجديدة، وتعود حالة الكائن إلى `Unchanged`:

| الحالة | `Original Snapshot` | `Current Value` |
| :--- | :--- | :--- |
| **قبل الحفظ** | `"Ali"` | `"Ahmed"` |
| **بعد الحفظ** | `"Ahmed"` | `"Ahmed"` |

> [!important] تنبيه
> لا يحتفظ `EF Core` بسجل تاريخي لكل التعديلات السابقة، ولا يحذف بيانات التتبع بعد الحفظ؛ بل يجعل القيم الحالية هي خط الأساس (`Baseline`) الجديد للمقارنة القادمة. *(يُستثنى من ذلك حالة فشل الحفظ أو استخدام `SaveChanges(false)`)*.

---

### التمييز المعماري: العلاقة بين `EF Core` و `SaveChanges()`

```csharp
using (var context = new AppDbContext())
{
    var student = context.Students.First();
    student.Name = "Ahmed";
    context.SaveChanges(); // Invocation (الاستدعاء من كود التطبيق)
}
```

* **`EF Core`:** مكتبة توفر `DbContext` و`SaveChanges()` (`Definition`).
* **`Application Code`:** كود تطبيقك الذي يستدعي الدالة (`Invocation`).
* **`Database Provider`:** يترجم الأوامر لقاعدة البيانات المحددة (مثل `SQL Server`).
* **`ADO.NET`:** الطبقة المسؤولة عن الاتصال الفعلي وتنفيذ الأوامر.



---

## 📖 How to Check State

var state = context.Entry(student).State;

---

## 2. أسئلة عميقة للمراجعة والفهم

### س1: ما البنية التحتية لـ `SaveChanges`؟ وكيف تعمل؟
هي عملية منسّقة تعتمد على تكامل عدة مكونات (`Change Tracker`، و`State Manager`، و`Change Detection`، و`Database Provider`، وآليات التنفيذ في `ADO.NET`). تقوم دالة `SaveChanges` بتنسيق العمل بين هذه المكونات بدلاً من تنفيذ جميع المهام بمفردها.

---

### س2: هل `SaveChanges` والدوال الداخلية التي تخدمها موجودة داخل `EF Core`؟
* **ما توفره `EF Core`:** الوظائف الأساسية مثل `SaveChanges()` و`DetectChanges()` ومنطق التتبع وإدارة الحالة.
* **ما توفره الطبقات الأخرى:** يتولى `Database Provider` و`ADO.NET` المسؤوليات الخاصة بترجمة الاستعلامات إلى `SQL` والاتصال الفعلي بقاعدة البيانات.

---

### س3: ما هو `EF Core` تحديداً؟ هل هو `Class`؟
**لا**، `EF Core` هو مجموعة متكاملة من مكتبات `.NET Libraries` تحتوي على `Classes` و`Interfaces` و`Services` متعددة:
* **`DbContext`:** `Class` أساسي توفره مكتبة `EF Core`.
* **`SaveChanges()`:** `Method` معرّفة داخل `DbContext`.
* **`AppDbContext`:** `Class` خاصة بتطبيقك ترث من `DbContext`.

---

### س4: أين توجد `Original Snapshot` و`Current Values` في الذاكرة؟
* **`Current Values`:** توجد مباشرة داخل كائن الـ `Entity` نفسه.
* **`Original Snapshot`:** تُحفظ بشكل منفصل ضمن بيانات التتبع الداخلية لدى `EF Core`.

> هما ليستا مرجعين لنفس القيمة؛ لذا فإن تعديل خصائص الكائن في الكود لا يغيّر اللقطة الأصلية المحفوظة.

---

### س5: هل يتم إنشاء `Original Snapshot` عند استدعاء `SaveChanges`؟
**لا.** يتم الاحتفاظ بالقيم الأصلية **لحظة تحميل الـ `Entity`** بطريقة `Tracking` (أو إرفاقها)، أما `SaveChanges()` فتستخدم هذه البيانات المحفوظة مسبقاً لاكتشاف الفروقات وتوليد أوامر التحديث.

---

### س6: هل تبقى `Original Snapshot` محفوظة إذا لم أعد أستخدم متغير الـ `Entity` في الكود؟
**نعم**، تبقى محفوظة في الذاكرة طالما أن الـ `Entity` ما زالت متتبّعة بواسطة `DbContext` ولم يتم التخلص من السياق (`Dispose`) أو فصل الكائن (`Detached`).

---

### س7: ماذا يحدث للنسخة الأصلية بعد `SaveChanges`؟
بعد نجاح الحفظ وقبول التغييرات، يتم تحديث `Original Values` لتطابق القيم الحالية وتصبح هي **خط الأساس الجديد (`Baseline`)** للمقارنة القادمة. ولا يحتفظ `EF Core` بسجل تاريخي دائم لكل النسخ السابقة.

---

### س8: هل يتتبع `EF Core` كل البيانات الموجودة في قاعدة البيانات؟
**لا.** يتتبع فقط الكائنات التي تم تحميلها أو إرفاقها بطريقة `Tracking` داخل `DbContext` الحالي، مما يحافظ على كفاءة استهلاك الذاكرة وقابلية التوسع (`Scalability`).

---

### س9: هل يجب أن تكون `SaveChanges` داخل `EF Core`؟
يجب التمييز بين مفهومين معماريين:
* **التعريف (`Definition`):** الدالة معرّفة وموجودة كجزء أصيل داخل مكتبة `EF Core`.
* **الاستدعاء (`Invocation`):** يتم استدعاؤها من داخل كود تطبيقك (`Application Code`) عبر كائن `DbContext`.

---

## 3. أهم المصطلحات التقنية (`Glossary`)

* **إدارة التتبع:** `Change Tracker` • `Change Tracking` • `State Manager` • `Tracking Strategy` • `Tracking Data`
* **الكائنات والحالات:** `Entity` • `Entity Object` • `Entity State` • `Detached` • `Added` • `Unchanged` • `Modified` • `Deleted`
* **القيم والمقارنة:** `Original Values` • `Original Values Snapshot` • `Current Values` • `Snapshot Tracking` • `Snapshot Comparison`
* **العمليات والذاكرة:** `Change Detection` • `DetectChanges()` • `AcceptAllChanges()` • `SaveChanges()` • `AsNoTracking()` • `Garbage Collector (GC)`

---

## 4. الخلاصة الفكرية للمحور

```text
Entity Loading ──▶ Materialization ──▶ Change Tracking ──▶ Original Snapshot ──▶ Change Detection ──▶ SaveChanges() ──▶ Database Execution ──▶ Accept Changes
```

> [!summary] الفكرة الجوهرية
> `EF Core` لا ينتظر استدعاء `SaveChanges()` ليعرف ما حدث للبيانات؛ بل يبدأ بمراقبة الكائن لحظة تحميله عبر التتبع، ويحتفظ بنسخة مرجعية لقيمه الأصلية في الذاكرة. وعند طلب الحفظ، يقارن الحاضر بالماضي ليولّد أوامر `SQL` الدقيقة والمطلوبة فقط.
