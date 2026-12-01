# C# Records — A Deep Dive

### فهم الـ Records في C# من الـ Fundamentals إلى الاستخدام العملي

مش كل `Object` بننشئه في C# لازم يكون هدفه إنه يمثل كيان مستقل له هوية داخل النظام.

أحيانًا كل اللي محتاجينه هو تمثيل مجموعة بيانات، وتكون **القيم اللي بيمثلها الكائن** أهم من هويته في الذاكرة.

وهنا بيظهر دور الـ `record`.

الـ `record` مش مجرد طريقة مختصرة لكتابة `class`، لكنه بيقدم مجموعة من السلوكيات المصممة للتعامل مع البيانات، أهمها:

- Value-Based Equality
- Non-Destructive Mutation
- Compiler-Generated Members
- Readable Object Representation
- Deconstruction
- Support for Immutability

علشان نفهمه صح، لازم نفهم مش بس الـ Syntax، لكن كمان الـ Semantics اللي بتحصل خلف الكواليس.

## Table of Contents

1. [The Problem — لماذا نحتاج Record؟](#1-the-problem--لماذا-نحتاج-record)
2. [What Is a Record?](#2-what-is-a-record)
3. [Record Class vs Record Struct](#3-record-class-vs-record-struct)
4. [Record Declaration Styles](#4-record-declaration-styles)
5. [Properties and Immutability](#5-properties-and-immutability)
6. [Compiler-Generated Members](#6-compiler-generated-members)
7. [Value-Based Equality](#7-value-based-equality)
8. [GetHashCode and Hash-Based Collections](#8-gethashcode-and-hash-based-collections)
9. [The With Expression](#9-the-with-expression)
10. [Shallow Copy vs Deep Copy](#10-shallow-copy-vs-deep-copy)
11. [Record Inheritance](#11-record-inheritance)
12. [Records in ASP.NET Core](#12-records-in-aspnet-core)
13. [Records with Entity Framework Core](#13-records-with-entity-framework-core)
14. [Records and Value Objects](#14-records-and-value-objects)
15. [Class vs Record — Choosing the Right Type](#15-class-vs-record--choosing-the-right-type)
16. [Common Mistakes](#16-common-mistakes)

---

# 1. The Problem — لماذا نحتاج Record؟

خلينا نبدأ بمثال بسيط.

عندنا `Customer`:

```csharp
public class Customer
{
    public int Id { get; set; }

    public string Name { get; set; }
}
```

أنشأنا كائنين بنفس البيانات:

```csharp
var customer1 = new Customer
{
    Id = 1,
    Name = "Ahmed"
};

var customer2 = new Customer
{
    Id = 1,
    Name = "Ahmed"
};
```

لو نفذنا:

```csharp
Console.WriteLine(customer1 == customer2);
```

النتيجة:

```text
False
```

ليه؟

لأن الـ `class` افتراضيًا بيستخدم Reference-Based Equality.

يعني المقارنة بتسأل:

هل المتغيرين بيشاوروا على نفس الـ Object؟

مش:

هل الكائنين بيمثلوا نفس البيانات؟

وده سلوك منطقي جدًا في أنواع كتير من التطبيقات؛ لأن بعض الكائنات ليها Identity مستقلة، حتى لو بياناتها متطابقة.

لكن تخيل إن الكائن هدفه الأساسي تمثيل مجموعة بيانات، ومش مهم عندنا إذا كان هو نفس الـ Object في الذاكرة.

في الحالة دي، المقارنة بالقيم تكون أكثر منطقية.

وهنا بييجي دور الـ `record`.

الـ Records بتوفر Value-Based Equality تلقائيًا، بالإضافة إلى سلوكيات أخرى بتقلل الـ Boilerplate Code اللي كنا هنحتاج نكتبه يدويًا.

# 2. What Is a Record?

الـ `record` هو نوع في C# مصمم أساسًا لتمثيل البيانات، مع توفير سلوكيات تلقائية زي المقارنة بالقيم وإنشاء النسخ.

تقدر تستخدمه مع `class` أو `struct`.

```csharp
public record Customer(int Id, string Name);
```

والتعريف ده مكافئ من ناحية نوع البيانات لـ:

```csharp
public record class Customer(int Id, string Name);
```

الاتنين Reference Type.

أما:

```csharp
public record struct Customer(int Id, string Name);
```

فده Value Type.

**مهم:** كلمة `record` لوحدها مش معناها إن النوع أصبح Value Type. طبيعة النوع بتتحدد حسب استخدام `class` أو `struct`.

الـ Records ظهرت في C# 9، وبعدها اتضاف `record struct` في C# 10.

# 3. Record Class vs Record Struct

الفرق هنا مش مجرد Syntax؛ إحنا بنتكلم عن اختلاف في طبيعة النوع وسلوك النسخ.

## 3.1 Record Class

```csharp
public record Person(int Id, string Name);
```

ده Reference Type.

```csharp
var person1 = new Person(1, "Ahmed");

var person2 = person1;

var person3 = new Person(1, "Ahmed");
```

بالنسبة إلى `person2`، إحنا نسخنا الـ Reference، مش أنشأنا Object جديد.

أما `person3` فهو Object جديد.

نشوف النتائج:

```csharp
Console.WriteLine(ReferenceEquals(person1, person2)); // True

Console.WriteLine(ReferenceEquals(person1, person3)); // False

Console.WriteLine(person1 == person3);                 // True
```

لاحظ إن `person1` و`person3` كائنين مختلفين في الذاكرة، لكن متساويين من ناحية القيم.

وده جوهر الـ Record Class.

## 3.2 Record Struct

```csharp
public record struct Coordinate(double X, double Y);
```

ده Value Type.

```csharp
var coordinate1 = new Coordinate(10, 20);

var coordinate2 = coordinate1;

coordinate2.X = 50;

Console.WriteLine(coordinate1.X); // 10
Console.WriteLine(coordinate2.X); // 50
```

هنا `coordinate2` حصل على نسخة من القيمة، وبالتالي تعديل النسخة مش بيعدل المتغير الأصلي.

## 3.3 Readonly Record Struct

```csharp
public readonly record struct Coordinate(
    double X,
    double Y
);
```

النوع ده مناسب لتمثيل القيم اللي المفروض تفضل ثابتة بعد إنشائها.

كمان الـ Positional Properties في `record struct` العادي بتكون قابلة للقراءة والكتابة، بينما `readonly record struct` بيجعلها للقراءة فقط.

## Comparison

| Feature | Record Class | Record Struct |
|---|---|---|
| Type | Reference Type | Value Type |
| Assignment | Copies Reference | Copies Value |
| Equality | Value-Based | Value-Based |
| Inheritance | Supported | Not Supported |
| Default Positional Properties | init-only | Read-write |
| `with` | Supported | Supported |

**ملحوظة عن Memory:** كون النوع Value Type مش معناه إنه لازم يتخزن على الـ Stack دائمًا. مكان التخزين بيعتمد على سياق الاستخدام وطريقة تخزين البيانات. الأهم هو فهم سلوك النسخ والقيمة.

# 4. Record Declaration Styles

عندنا أكتر من طريقة لتعريف Record، والاختيار بيعتمد على احتياجنا للتحكم في الـ Initialization والـ Properties.

## 4.1 Positional Record

```csharp
public record Employee(
    int Id,
    string Name,
    decimal Salary
);
```

الاستخدام:

```csharp
var employee = new Employee(
    1,
    "Ahmed",
    15000
);
```

الـ Compiler بيولّد Properties مقابلة للـ Parameters، بالإضافة إلى Constructor وأعضاء المقارنة والنسخ.

في حالة `record class`، الـ Positional Properties بتكون `init`-only افتراضيًا.

## 4.2 Property-Based Record

```csharp
public record Employee
{
    public int Id { get; init; }

    public string Name { get; init; }

    public decimal Salary { get; init; }
}
```

الاستخدام:

```csharp
var employee = new Employee
{
    Id = 1,
    Name = "Ahmed",
    Salary = 15000
};
```

الطريقة دي بتديك تحكم أكبر في تعريف الـ Properties، ومناسبة لما تحتاج تضيف Computed Properties أو Custom Initialization أو Constructors مخصصة.

## 4.3 Record with Custom Constructor

```csharp
public record Product
{
    public int Id { get; init; }

    public string Name { get; init; }

    public decimal Price { get; init; }

    public Product(int id, string name, decimal price)
    {
        if (price <= 0)
        {
            throw new ArgumentOutOfRangeException(nameof(price));
        }

        Id = id;
        Name = name;
        Price = price;
    }
}
```

هنا فرضنا Business Rule وقت إنشاء الكائن.

وده يوضح إن الـ Record مش مجرد مجموعة Properties، وتقدر تتحكم في طريقة إنشائه وتحافظ على قواعد التصميم.

# 5. Properties and Immutability

من أهم المفاهيم المرتبطة بالـ Records هو الـ Immutability.

لكن لازم نفرّق بين `set` و`init`، وكمان نفهم إن الـ Record مش Immutable بالكامل بشكل تلقائي.

## 5.1 set

```csharp
public class Product
{
    public string Name { get; set; }
}
```

```csharp
var product = new Product
{
    Name = "Laptop"
};

product.Name = "Keyboard";
```

ده مسموح؛ لأن `set` بتسمح بإعادة إسناد قيمة جديدة للخاصية.

## 5.2 init

```csharp
public record Product
{
    public string Name { get; init; }
}
```

```csharp
var product = new Product
{
    Name = "Laptop"
};
```

لكن:

```csharp
product.Name = "Keyboard";
```

ده غير مسموح بعد انتهاء مرحلة التهيئة.

الـ `init` بتسمح بإسناد القيمة أثناء:

- Object Initializer
- Constructor
- Init Accessor
- `with` Expression

يعني تقدر تحدد قيمة الخاصية وقت إنشاء الكائن، لكن مش تقدر تعيد إسناد قيمة جديدة لها بالطريقة المعتادة بعد كده.

## 5.3 هل Record Immutable بالكامل؟

لأ.

شوف المثال:

```csharp
public record Student
{
    public string Name { get; init; }

    public List<string> Subjects { get; init; }
}
```

```csharp
var student = new Student
{
    Name = "Ahmed",
    Subjects = new List<string>
    {
        "C#",
        "SQL"
    }
};
```

هل ينفع نعمل:

```csharp
student.Subjects.Add("EF Core");
```

آه، ينفع.

لكن هل ينفع نعمل:

```csharp
student.Subjects = new List<string>();
```

لأ.

السبب إن فيه فرق بين تعديل محتويات الـ List نفسها، وتغيير الـ Reference الموجود في الـ Property.

الـ `init` منعت إعادة إسناد الـ Reference، لكنها ما منعتش تعديل الكائن اللي المرجع بيشاور عليه.

وهنا عندنا مفهومين:

**Shallow Immutability:** منع إعادة إسناد الخصائص بعد التهيئة، لكن ممكن تظل الكائنات الداخلية قابلة للتعديل.

**Deep Immutability:** ضمان إن الكائن نفسه وكل البيانات الداخلية اللي بيعتمد عليها غير قابلة للتعديل.

الـ Record بيساعدك في تصميم بيانات ثابتة، لكنه مش بيضمن Deep Immutability تلقائيًا.

# 6. Compiler-Generated Members

لما بتكتب Record، الـ Compiler بيولّد مجموعة من الأعضاء بدل ما تكتبها بنفسك.

خلينا نستخدم المثال:

```csharp
public record User(int Id, string Name);
```

## 6.1 Constructor and Properties

```csharp
var user = new User(1, "Ahmed");

Console.WriteLine(user.Id);
Console.WriteLine(user.Name);
```

الـ Positional Parameters بتوفر Constructor، والـ Compiler بيولّد Properties مقابلة ليها.

## 6.2 Equality Members

الـ Compiler بيولّد منطق المقارنة الخاص بالـ Record، ومن أهم أعضائه:

- `Equals`
- `GetHashCode`
- `==`
- `!=`

وده اللي بيسمح بمقارنة Records باستخدام قيم أعضائها بدل الاعتماد على Reference Equality.

## 6.3 ToString()

```csharp
Console.WriteLine(user);
```

الناتج:

```text
User { Id = 1, Name = Ahmed }
```

ده مفيد في الـ Debugging، لكن خلي بالك من استخدامه في الـ Logging؛ لأن `ToString()` ممكن يعرض قيم الـ Properties، بما فيها بيانات حساسة لو موجودة داخل الـ Record.

## 6.4 Deconstruct()

في الـ Positional Records، الـ Compiler بيولّد `Deconstruct()`.

```csharp
var (id, name) = user;

Console.WriteLine(id);
Console.WriteLine(name);
```

وده بيسمح باستخراج القيم الموجودة في الكائن إلى متغيرات منفصلة.

**ملحوظة:** مش كل Record لازم يحتوي على `Deconstruct()` تلقائيًا بنفس الطريقة؛ ده مرتبط بتعريفه وأعضائه، والـ Positional Record هو الحالة المعتادة اللي بيتم فيها توليده.

# 7. Value-Based Equality

دي أهم ميزة تميز الـ Record عن الـ Class في الاستخدام المعتاد.

خلينا نقارن بين الاتنين.

## 7.1 Class Equality

```csharp
public class Customer
{
    public int Id { get; set; }

    public string Name { get; set; }
}
```

```csharp
var customer1 = new Customer
{
    Id = 1,
    Name = "Ahmed"
};

var customer2 = new Customer
{
    Id = 1,
    Name = "Ahmed"
};

Console.WriteLine(customer1 == customer2); // False
```

المقارنة الافتراضية هنا بتعتمد على هوية الـ Object.

## 7.2 Record Equality

```csharp
public record Customer(
    int Id,
    string Name
);
```

```csharp
var customer1 = new Customer(1, "Ahmed");

var customer2 = new Customer(1, "Ahmed");

Console.WriteLine(customer1 == customer2); // True
```

السبب إن الـ Record بيقارن القيم الموجودة داخله.

لكن هل الاتنين نفس الـ Object؟

```csharp
Console.WriteLine(
    ReferenceEquals(customer1, customer2)
);
```

الناتج:

```text
False
```

إذن عندنا مفهومين مختلفين:

| Concept | المعنى |
|---|---|
| Reference Equality | هل الاتنين نفس الـ Object؟ |
| Value Equality | هل الاتنين بيمثلوا نفس القيم؟ |

ممكن يكون عندك Objectين مختلفين في الذاكرة، لكن متساويين من ناحية البيانات.

## 7.3 ماذا يحدث مع Reference Types داخل Record؟

دي نقطة مهمة جدًا.

```csharp
public record Order(
    int Id,
    List<string> Items
);
```

```csharp
var order1 = new Order(
    1,
    new List<string> { "Laptop", "Mouse" }
);

var order2 = new Order(
    1,
    new List<string> { "Laptop", "Mouse" }
);

Console.WriteLine(order1 == order2); // False
```

رغم إن محتويات القائمتين متطابقة، النتيجة `False`.

ليه؟

لأن الـ Record بيستخدم Equality Semantics الخاصة بكل Member.

والـ `List<T>` بتستخدم Reference Equality في المقارنة، مش Structural Equality لمحتوياتها.

لكن لو استخدمنا نفس الـ List:

```csharp
var items = new List<string>
{
    "Laptop",
    "Mouse"
};

var order1 = new Order(1, items);

var order2 = new Order(1, items);

Console.WriteLine(order1 == order2); // True
```

النتيجة هنا `True` لأن الاتنين بيشاوروا على نفس الـ List.

**القاعدة المهمة:** الـ Record مش بيحوّل كل أنواع البيانات اللي جواه إلى Value Equality. هو بيستخدم سلوك المقارنة الخاص بكل Member.

# 8. GetHashCode and Hash-Based Collections

فهم `GetHashCode()` مهم جدًا علشان تفهم استخدام الـ Records مع:

- `Dictionary<TKey, TValue>`
- `HashSet<T>`

الـ Hash Code عبارة عن قيمة رقمية بتستخدمها الـ Hash-Based Collections في تنظيم العناصر والوصول ليها بكفاءة.

الـ Record بيولّد `GetHashCode()` متوافق مع منطق الـ Equality الخاص بيه.

```csharp
public record Product(int Id, string Name);
```

```csharp
var product1 = new Product(1, "Laptop");

var product2 = new Product(1, "Laptop");

Console.WriteLine(product1.Equals(product2)); // True

Console.WriteLine(
    product1.GetHashCode() == product2.GetHashCode()
); // True
```

فيه قاعدة أساسية لازم تفضل فاكرها:

**لو كائنين متساويين حسب `Equals`، لازم يكون عندهم نفس الـ Hash Code.**

لكن العكس مش صحيح.

تساوي الـ Hash Codes مش دليل كافي إن الكائنين متساويين؛ لأن ممكن يحصل Hash Collision.

## Mutable Records داخل HashSet

```csharp
public record User
{
    public int Id { get; set; }

    public string Name { get; set; }
}
```

```csharp
var user = new User
{
    Id = 1,
    Name = "Ahmed"
};

var users = new HashSet<User>();

users.Add(user);

user.Name = "Mohamed";
```

إيه المشكلة؟

إحنا غيرنا قيمة داخلة في حساب الـ Equality والـ Hash Code بعد إضافة الكائن إلى `HashSet`.

وده ممكن يخلي عمليات البحث أو الحذف أو التحقق من وجود العنصر تتصرف بشكل غير متوقع.

علشان كده، تجنب تغيير أي Member بيؤثر على Equality أو Hash Code أثناء وجود الكائن داخل Hash-Based Collection.

# 9. The With Expression

الـ `with` من أهم المميزات المرتبطة بالـ Records.

خلينا نفترض إن عندنا:

```csharp
public record Employee(
    int Id,
    string Name,
    decimal Salary
);
```

```csharp
var employee = new Employee(
    1,
    "Ahmed",
    15000
);
```

وعايزين نعمل نسخة من الموظف ونغير الراتب فقط.

بدل ما ننشئ Object جديد وننسخ كل البيانات يدويًا:

```csharp
var updatedEmployee = employee with
{
    Salary = 18000
};
```

النتيجة:

```csharp
Console.WriteLine(employee.Salary);        // 15000

Console.WriteLine(updatedEmployee.Salary); // 18000
```

اللي حصل:

1. تم إنشاء نسخة من الكائن الأصلي.
2. تم تطبيق التغييرات المحددة على النسخة.
3. الكائن الأصلي فضل زي ما هو.
4. النسخة الجديدة بقت تحتوي على الراتب الجديد.

السلوك ده اسمه:

**Non-Destructive Mutation**

يعني بنعمل تعديل عن طريق إنشاء نسخة جديدة بدل تغيير الكائن الأصلي.

## 9.1 With Expression بدون تغييرات

```csharp
var copy = employee with { };
```

ده بيعمل نسخة جديدة بدون تعديل أي Property.

```csharp
Console.WriteLine(
    ReferenceEquals(employee, copy)
); // False

Console.WriteLine(employee == copy); // True
```

الكائنين مختلفين في الهوية، لكن متساويين في القيم.

## 9.2 هل With خاص بالـ Records فقط؟

لأ.

الـ `with` بيدعم Records، وكمان بيدعم أنواعًا أخرى من Structs وفق قواعد اللغة.

لكن بنربطه بالـ Records بشكل أساسي بسبب استخدامه الشائع مع الـ Immutable Data.

# 10. Shallow Copy vs Deep Copy

دي من أهم النقاط اللي لازم نفهمها قبل استخدام `with` في مشروع حقيقي.

خلينا نشوف:

```csharp
public record Student(
    string Name,
    List<string> Skills
);
```

```csharp
var original = new Student(
    "Ahmed",
    new List<string>
    {
        "C#",
        "SQL"
    }
);
```

نعمل نسخة:

```csharp
var copy = original with
{
    Name = "Mohamed"
};
```

دلوقتي:

```csharp
Console.WriteLine(original.Name); // Ahmed

Console.WriteLine(copy.Name);     // Mohamed
```

لكن إيه اللي يحصل لو عملنا:

```csharp
copy.Skills.Add("EF Core");
```

وبعدين:

```csharp
Console.WriteLine(original.Skills.Count); // 3

Console.WriteLine(copy.Skills.Count);     // 3
```

ليه؟

لأن الـ `with` في حالة الـ Record Class بيعمل Shallow Copy افتراضيًا.

يعني بيعمل نسخة من الكائن الأساسي، لكن الـ Reference Types الموجودة داخله ممكن تفضل بتشاور على نفس الكائنات.

### Shallow Copy

```text
Original ──────┐
               ├────> Same List
Copy ──────────┘
```

الـ Object الأساسي اتنسخ، لكن الـ List فضلت مشتركة بين النسختين.

### Deep Copy

```text
Original ─────────> List A

Copy ─────────────> List B
```

هنا بننشئ نسخًا مستقلة من البيانات الداخلية اللي محتاجين نفصلها.

## الفرق باختصار

| Shallow Copy | Deep Copy |
|---|---|
| ينسخ الكائن الأساسي | ينسخ الكائن والبيانات الداخلية المطلوبة |
| المراجع الداخلية ممكن تفضل مشتركة | ينشئ نسخًا مستقلة حسب التصميم |
| أبسط وأقل تكلفة غالبًا | يحتاج تنفيذًا وتحديدًا واضحًا |
| السلوك الافتراضي المعتاد لـ `with` مع Record Class | يحتاج معالجة إضافية |

**مهم:** الـ Deep Copy مش مجرد استخدام `new` أو `with`. لازم تحدد أي أجزاء من الـ Object محتاج تكون مستقلة، وتنسخها بالشكل المناسب.

# 11. Record Inheritance

الـ Record Class بيدعم الوراثة من Record Class آخر.

```csharp
public record Person(
    int Id,
    string Name
);

public record Employee(
    int Id,
    string Name,
    decimal Salary
) : Person(Id, Name);
```

الاستخدام:

```csharp
var employee = new Employee(
    1,
    "Ahmed",
    15000
);
```

فيه قواعد مهمة:

- Record Class يرث من Record Class.
- Record Class لا يرث من Class عادي.
- Class عادي لا يرث من Record Class.
- Record Struct لا يدعم الوراثة من أنواع أخرى.

## 11.1 Equality مع Inheritance

الـ Runtime Type جزء من منطق المساواة في Record Inheritance.

```csharp
public record Person(string Name);

public record Employee(
    string Name,
    decimal Salary
) : Person(Name);
```

```csharp
Person person = new Person("Ahmed");

Person employee = new Employee("Ahmed", 15000);

Console.WriteLine(person == employee); // False
```

رغم إن المتغيرين من النوع `Person` وقت الكتابة، لكن الـ Runtime Types مختلفة.

وده مقصود للحفاظ على صحة المقارنة في الوراثة.

# 12. Records in ASP.NET Core

من أشهر استخدامات الـ Records في تطبيقات ASP.NET Core إنها تمثل:

- Request DTOs
- Response DTOs
- API Contracts

ليه؟

لأن الـ DTO غالبًا هدفه نقل البيانات بين الـ Client والـ Server، ومش بالضرورة يحتاج هوية مستقلة أو دورة حياة زي الـ Entity.

## 12.1 Request DTO

```csharp
using System.ComponentModel.DataAnnotations;

public record CreateCustomerRequest(
    [property: Required]
    [property: StringLength(100)]
    string Name,

    [property: Required]
    [property: EmailAddress]
    string Email
);
```

لاحظ استخدام:

```csharp
[property: Required]
```

السبب إننا بنستخدم Attribute Target علشان نحدد إن الـ Attribute تتطبق على الـ Property المولّدة من الـ Positional Parameter.

وده مهم مع Positional Records عند استخدام Data Annotations.

## 12.2 Response DTO

```csharp
public record CustomerResponse(
    int Id,
    string Name,
    string Email
);
```

## 12.3 Controller Example

```csharp
[ApiController]
[Route("api/[controller]")]
public class CustomersController : ControllerBase
{
    [HttpPost]
    public ActionResult<CustomerResponse> Create(
        CreateCustomerRequest request
    )
    {
        var response = new CustomerResponse(
            1,
            request.Name,
            request.Email
        );

        return CreatedAtAction(
            nameof(GetById),
            new { id = response.Id },
            response
        );
    }

    [HttpGet("{id:int}")]
    public ActionResult<CustomerResponse> GetById(int id)
    {
        return Ok();
    }
}
```

الـ Record هنا مناسب لأنه بيمثل Contract واضح بين أجزاء التطبيق.

لكن لازم نفهم إن استخدام Record مش بديل عن Validation أو Business Rules.

الـ Data Annotations بتتعامل مع Validation، أما قواعد العمل المعقدة فمكانها المناسب يكون في طبقة الـ Business Logic أو Domain حسب تصميم التطبيق.

# 13. Records with Entity Framework Core

دي نقطة مهمة جدًا في تصميم تطبيقات .NET.

هل ينفع نستخدم Records مع EF Core؟

الإجابة: آه، لكن لازم نفرّق بين أنواع البيانات اللي بنمثلها.

خلينا نفهم الفرق بين:

- Entity
- DTO
- Value Object

## 13.1 Entity

الـ Entity بيمثل كيان له هوية مستقلة داخل النظام.

مثال:

```csharp
public class Customer
{
    public int Id { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }
}
```

ليه استخدمنا `class`؟

لأن الـ Customer له Identity، وبيمر بدورة حياة داخل النظام.

ممكن يتم تحميله من قاعدة البيانات، وتعديل بياناته، وتتبع التغييرات عليه بواسطة EF Core Change Tracker.

الـ Entity مش مجرد مجموعة قيم؛ هو كيان له هوية وسلوك ودورة حياة.

## 13.2 DTO

```csharp
public record CustomerResponse(
    int Id,
    string Name,
    string Email
);
```

الـ DTO هدفه نقل البيانات، ومش محتاج بالضرورة يكون Tracked بواسطة EF Core.

وده استخدام مناسب جدًا للـ Record.

## 13.3 هل EF Core يمنع استخدام Records؟

لأ.

EF Core يقدر يتعامل مع بعض سيناريوهات الـ Records، لكن لازم تراعي متطلبات الـ Mapping والـ Construction والـ Change Tracking.

استخدام Record كـ Entity ممكن يشتغل في حالات معينة، لكنه غالبًا بيكون أقل ملاءمة للـ Traditional Mutable Entities.

السبب إن الـ Change Tracker بيتعامل مع هوية الكائن ودورة حياته والتغييرات اللي بتحصل على خصائصه.

كمان استخدام `with` لإنشاء نسخة جديدة من Entity متتبّع مش معناه إن EF Core هيعتبر النسخة الجديدة هي نفس الكائن المتتبّع أو هيحدث الـ Tracking تلقائيًا بالطريقة اللي تتوقعها.

**قاعدة تصميم عملية:**

- استخدم `class` غالبًا مع Entities اللي ليها Identity وLifecycle.
- استخدم `record` غالبًا مع DTOs وبيانات النقل.
- استخدم `record` أو `record struct` مع Value Objects حسب طبيعة القيمة ومتطلبات التصميم.

الاختيار النهائي يعتمد على شكل الـ Model وطريقة الـ Mapping والـ Tracking المطلوبة.

# 14. Records and Value Objects

من الاستخدامات المهمة للـ Records في Domain-Driven Design تمثيل الـ Value Objects.

لكن الأول لازم نفهم الفرق بين Entity وValue Object.

## Entity

كائن هويته مهمة.

مثال: Customer.

ممكن تغير اسم العميل أو بريده الإلكتروني، لكنه يظل نفس العميل لأن الـ Identity بتاعته ثابتة.

## Value Object

كائن قيمته هي اللي بتحدده، ومش بيكون عنده Identity مستقلة.

مثال: Money.

مبلغ 100 جنيه بيمثل نفس القيمة لمبلغ آخر 100 جنيه بنفس العملة، حسب قواعد المقارنة اللي بنحددها.

## Example: Money Value Object

```csharp
public sealed record Money
{
    public decimal Amount { get; }

    public string Currency { get; }

    public Money(decimal amount, string currency)
    {
        if (amount < 0)
        {
            throw new ArgumentOutOfRangeException(nameof(amount));
        }

        if (string.IsNullOrWhiteSpace(currency))
        {
            throw new ArgumentException(
                "Currency is required.",
                nameof(currency)
            );
        }

        Amount = amount;
        Currency = currency;
    }
}
```

الاستخدام:

```csharp
var money1 = new Money(100, "EGP");

var money2 = new Money(100, "EGP");

Console.WriteLine(money1 == money2); // True
```

ليه النتيجة `True`؟

لأن الـ Record بيقارن القيم الموجودة داخل الكائن.

وده مناسب جدًا لفكرة الـ Value Object.

لكن خد بالك: استخدام `record` وحده مش كفاية علشان تضمن إن الـ Value Object مصمم صح.

لازم تحدد:

- قواعد الـ Validation.
- هل القيم قابلة للتعديل أم لا؟
- هل كل الخصائص تدخل في Equality؟
- هل فيه قواعد خاصة للمقارنة؟
- هل فيه عمليات مسموح تنفيذها على القيمة؟

الـ Record بيساعدك في تنفيذ Value Equality، لكن الـ Domain Rules مسؤوليتك أنت.

# 15. Class vs Record — Choosing the Right Type

السؤال مش: مين أفضل؟

السؤال الحقيقي: مين الأنسب لطبيعة الكائن؟

| Design Concern | Class | Record |
|---|---|---|
| Identity-based Entity | مناسب جدًا | ممكن، لكن غالبًا مش الاختيار الأبسط |
| Value-based Equality | تحتاج تنفيذًا مخصصًا غالبًا | متوفر تلقائيًا |
| DTO | مناسب | مناسب جدًا |
| Value Object | ممكن | مناسب جدًا |
| Mutable State | مناسب | ممكن |
| Immutable Data | ممكن | مدعوم بشكل مريح |
| `with` Expression | محدود حسب نوع البيانات | مدعوم |
| Inheritance | مرن | Record Class من Record Class |

## إمتى أستخدم Class؟

استخدم `class` لما:

- يكون للكائن Identity مستقلة.
- يكون عنده Lifecycle داخل النظام.
- يحتاج Mutable State بشكل طبيعي.
- يكون جزءًا من EF Core Entity Model تقليدي.
- تكون المقارنة بالهوية هي السلوك المطلوب.

## إمتى أستخدم Record؟

استخدم `record` لما:

- يكون الكائن Data-Centric.
- تكون Value Equality هي المقارنة المطلوبة.
- تمثل Request أو Response DTO.
- تمثل Value Object.
- تحتاج إنشاء نسخ بتعديلات محددة باستخدام `with`.
- تكون البيانات مناسبة للتعامل بأسلوب Immutable.

## هل Record أسرع من Class؟

مش بالضرورة.

الـ `record class` في النهاية Reference Type، لكنه بيضيف سلوكيات زي Value Equality وأعضاء أخرى بيولّدها الـ Compiler.

مفيش قاعدة تقول إن Record أسرع من Class أو العكس في كل الحالات.

الأهم تختار النوع المناسب من ناحية التصميم والسلوك، وبعدها تقيس الأداء لو عندك سبب حقيقي للقلق منه.

# 16. Common Mistakes

خلينا نجمع أشهر الأخطاء اللي ممكن تقابلك.

### 1. اعتقاد إن Record Class هو Value Type

```csharp
public record Student(int Id);
```

ده Reference Type.

لو عايز Value Type:

```csharp
public record struct Student(int Id);
```

### 2. اعتقاد إن Record Immutable بالكامل

```csharp
public record Student(List<string> Subjects);
```

ممكن تعدل محتويات القائمة.

الـ `init` مش بتعمل Deep Immutability.

### 3. اعتقاد إن With بيعمل Deep Copy

```csharp
var copy = original with { };
```

الـ Copy الافتراضي في Record Class هو Shallow Copy.

### 4. افتراض إن كل Collections بتستخدم Value Equality

```csharp
public record Order(List<string> Items);
```

قائمتان مختلفتان بمحتويات متطابقة مش بالضرورة يكونوا متساويتين.

### 5. استخدام Record لكل أنواع المشروع

مش معنى إن Record بيوفر Boilerplate أقل إننا نستبدل كل Classes بيه.

### 6. استخدام Mutable Record كمفتاح في Dictionary أو HashSet

تغيير البيانات اللي بتدخل في Equality أو Hash Code بعد إضافة الكائن ممكن يسبب مشاكل في البحث عن العنصر.

### 7. تجاهل Runtime Type في Inheritance Equality

نوع الـ Runtime جزء من مقارنة Records في الوراثة.

### 8. افتراض إن EF Core لا يدعم Records

EF Core يقدر يتعامل مع بعض سيناريوهات Records، لكن لازم تختار شكل الـ Model بناءً على طبيعة البيانات ومتطلبات الـ Change Tracking.

---

## Final Thoughts

الـ `record` مش مجرد Syntax مختصر بدل `class`.

هو اختيار تصميمي بيعبّر عن طبيعة البيانات اللي بتمثلها.

أهم حاجة تطلع بيها من الموضوع إنك تفرق بين:

- **Identity:** هل الكائن مهم بسبب هويته؟
- **Value:** هل الكائن مهم بسبب القيم اللي بيمثلها؟
- **Mutability:** هل محتاج أغير حالة الكائن بعد إنشائه؟
- **Equality:** هل المقارنة المفروض تعتمد على الهوية ولا القيم؟
- **Copying:** هل النسخة الجديدة مستقلة فعلًا، ولا فيها References مشتركة؟

لما تفهم النقاط دي، اختيارك بين `class` و`record class` و`record struct` هيبقى مبني على تصميم النظام، مش مجرد تفضيل للـ Syntax.

**الخلاصة:**

استخدم `class` لما تكون هوية الكائن وسلوكه ودورة حياته هي الأساس، واستخدم `record` لما تكون القيم اللي بيمثلها الكائن هي الأساس.
