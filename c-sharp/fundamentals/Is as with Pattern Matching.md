. الأنواع المرجعية وتحويل الأنواع (`Reference Types & Type Conversion`)

لنفترض تسلسل الوراثة التالي:

```csharp
class Animal
{
    public string Name { get; set; }
}

class Mammal : Animal
{
    public int NumberOfLegs { get; set; }
}

class Reptile : Animal
{
    public bool HasScales { get; set; }
}
```

---

### النوع المُصرّح به مقابل نوع وقت التنفيذ (`Declared Type vs Runtime Type`)

```csharp
Animal animal = new Mammal();
```

* **`Declared Type` (`Animal`):** نوع المتغير المُعرّف في الكود.
* **`Runtime Type` (`Mammal`):** النوع الحقيقي للكائن (`Object`) أثناء التنفيذ في الذاكرة.

> [!note] ملاحظة هامة
> يبقى الكائن في الذاكرة من نوع `Mammal` ولا يتحول إلى `Animal`.

---

### التحويل لأعلى (`Upcasting`)

هو وضع كائن ابن (`Child Object`) داخل مرجع أب (`Parent Reference`):

```csharp
Animal animal = new Mammal();
```

* `animal` مرجع (`Reference`) من نوع `Animal` يشير إلى كائن `Mammal`.
* يحدث `Upcasting` تلقائياً (`Implicit Conversion`) دون الحاجة إلى تحويل صريح.

---

### التحويل لأسفل (`Downcasting`)

هو التعامل مع مرجع أب (`Parent Reference`) باعتباره مرجع ابن (`Child Reference`):

```csharp
Mammal mammal = (Mammal)animal;
```

* يشير كل من `animal` و `mammal` إلى **نفس الكائن (`Same Object`)**.
* يتيح `mammal` الوصول إلى أعضاء (`Members`) الكلاس `Mammal` بالإضافة إلى الأعضاء الموروثة من `Animal`.
* يتطلب `Downcasting` تحويلاً صريحاً (`Explicit Cast`).

> [!warning] خطر الاستثناء (`InvalidCastException`)
> قد يفشل `Downcasting` إذا كان `Runtime Type` غير متوافق مع النوع المطلوب، مما يؤدي إلى رمي `InvalidCastException`.

---

### إتاحة الوصول عبر المرجع (`Reference Accessibility`)

يحدد نوع المرجع (`Declared Type`) الأعضاء (`Members`) التي يمكن الوصول إليها مباشرة عبر ذلك المتغير:

```csharp
Animal animal = new Mammal();

animal.Name = "Lion";        // مسموح (معرّفة في Animal)
animal.NumberOfLegs = 4;   // خطأ برمجي (معرّفة فقط في Mammal)
```

* رغم أن الكائن الحقيقي في الذاكرة هو `Mammal`، فإن المتغير `animal` لا يستطيع الوصول مباشرة إلى خصائص `Mammal` الخاصة.

---

## 2. مطابقة الأنماط (`Pattern Matching`)

`Pattern Matching` هي طريقة لفحص قيمة أو كائن (`Object`) والتأكد من مطابقته لنمط أو شرط معين، مع إمكانية إنشاء متغير للتعامل معه مباشرة إذا نجح الفحص.

```csharp
Animal animal = new Mammal();

if (animal is Mammal mammal)
{
    mammal.Name = "Lion";
    mammal.NumberOfLegs = 4;
}
```

### ماذا يحدث أثناء التنفيذ؟

1. يتم فحص `Runtime Type` للكائن الذي يشير إليه `animal`.
2. إذا كان متوافقاً مع `Mammal`، يتم إنشاء متغير مرجعي باسم `mammal`.
3. يشير `mammal` إلى **نفس الكائن** الذي يشير إليه `animal`.
4. يمكن الوصول إلى أعضاء `Mammal` و `Animal` معاً عبر `mammal`.

> [!tip] نقطة جوهرية
> لا يتم إنشاء كائن جديد ولا يتغير نوع الكائن الأصلي؛ بل يصبح لدينا مرجعان (`animal` من نوع `Animal` و `mammal` من نوع `Mammal`) يشيران إلى كائن واحد فقط.

---

## 3. معامل التحقق `is` (`is Operator`)

يُستخدم `is` للتحقق من توافق `Runtime Type` للكائن مع نوع معين.

### الفحص المنطقي (`Boolean Check`)

```csharp
Animal animal = new Mammal();

Console.WriteLine(animal is Animal);  // true
Console.WriteLine(animal is Mammal);  // true
Console.WriteLine(animal is Reptile); // false
```

* تعتمد النتيجة على `Runtime Type` للكائن وعلاقة الوراثة (`Inheritance`).

---

### استخدام `is` مع `Pattern Matching`

```csharp
if (animal is Mammal mammal)
{
    Console.WriteLine(mammal.NumberOfLegs);
}
```

* يقوم `is` بالتحقق من النوع، وإذا نجح يوفر مرجعاً بالنوع المطلوب في خطوة واحدة دون الحاجة إلى `Explicit Cast` منفصل.

---

## 4. معامل التحويل الآمن `as` (`as Operator`)

يُستخدم `as` لمحاولة الحصول على مرجع (`Reference`) بنوع معين.

### التحويل الناجح (`Successful Conversion`)

```csharp
Animal animal = new Mammal();
Mammal mammal = animal as Mammal;
```

* تنجح العملية لأن الكائن الحقيقي هو `Mammal`.
* يشير `mammal` إلى نفس الكائن دون إنشاء كائن جديد.

---

### التحويل الفاشل (`Failed Conversion`)

```csharp
Animal animal = new Reptile();
Mammal mammal = animal as Mammal;
```

* تفشل العملية لأن `Reptile` ليس من نوع `Mammal`.
* تعيد `as` القيمة `null` بدلاً من رمي `InvalidCastException`.
* لذلك يُفضّل التحقق من النتيجة قبل الاستخدام:

```csharp
if (mammal != null)
{
    Console.WriteLine(mammal.NumberOfLegs);
}
```

---

### مقارنة بين `is` و `as`

| وجه المقارنة | `is` | `as` |
| :--- | :--- | :--- |
| **الوظيفة الأساسية** | التحقق من توافق النوع (`Type Compatibility`) | محاولة الحصول على مرجع بالنوع المطلوب |
| **القيمة المُرجعة** | `true` أو `false` | مرجع (`Reference`) بالنوع المطلوب أو `null` |
| **دعم `Pattern Matching`** | يدعم `Pattern Matching` | لا يوفر `Pattern Matching` |
| **الأنواع المدعومة** | `Value Types` و `Reference Types` | `Reference Types` و `Nullable Value Types` |

---

### متى تستخدم كلاً منهما؟ (`Practical Usage`)

* **استخدم `is` مع `Pattern Matching`:** عندما تريد التحقق من النوع واستخدام الكائن مباشرة ضمن نفس الشرط.
* **استخدم `as`:** عندما تريد محاولة الحصول على مرجع وتخزين النتيجة للتعامل معها لاحقاً دون إثارة `Exception` عند الفشل.

---

## 5. ملخص سريع ونقاط أساسية (`Important Notes`)

* **`Upcasting`:** تحويل من مرجع ابن (`Child Reference`) إلى مرجع أب (`Parent Reference`).
* **`Downcasting`:** تحويل من مرجع أب (`Parent Reference`) إلى مرجع ابن (`Child Reference`).
* **`Runtime Type`:** النوع الحقيقي للكائن في الذاكرة.
* **`Declared Type`:** يحدد الأعضاء (`Members`) المتاحة مباشرة عبر المرجع.
* **تعدد المراجع (`Multiple References`):** لا يعني تعدد الكائنات (`Objects`) في الذاكرة.
* **`is`:** لا يغيّر نوع الكائن ولا ينشئ كائناً جديداً.
* **`as`:** يُرجع `null` عند فشل التحويل بدلاً من رمي `Exception`.
* **`is` + `Pattern Matching`:** غالباً أبسط وأكثر وضوحاً عند التحقق والاستخدام مع
