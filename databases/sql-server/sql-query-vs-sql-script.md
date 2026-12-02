# SQL Query vs SQL Script

## 1. المقدمة

وأنت بتشتغل مع SQL Server، رح تقابل مصطلحين كثير:

- **SQL Query**
- **SQL Script**

ممكن تفكر إنهم نفس الاشي، أو إن الـ Query مخصصة لجلب البيانات والـ Script مخصص لإنشاء الجداول.

لكن الحقيقة أوسع من هيك.

الاثنين بنستخدم فيهم تعليمات SQL، والاثنين ممكن يحتويوا على عمليات جلب وإضافة وتعديل وحذف وحتى إنشاء الجداول.

الفرق الأساسي بينهم هو طريقة تنظيم التعليمات والغرض من استخدامها.

خلينا نفهم الموضوع بالتفصيل.

## 2. SQL Statement

قبل ما نحكي عن Query و Script، لازم نفهم مصطلح ثالث اسمه **SQL Statement**.

الـ Statement هي تعليمة SQL واحدة بتكتبها عشان تنفذ عملية معينة على قاعدة البيانات.

مثلاً:

```sql
SELECT *
FROM Students;
```

هاي Statement بتجيب جميع الطلاب.

مثال للإضافة:

```sql
INSERT INTO Students (StudentName, Age)
VALUES ('Ahmed', 20);
```

مثال للتعديل:

```sql
UPDATE Students
SET Age = 22
WHERE StudentID = 1;
```

مثال للحذف:

```sql
DELETE FROM Students
WHERE StudentID = 1;
```

ومثال لإنشاء جدول:

```sql
CREATE TABLE Courses
(
    CourseID INT PRIMARY KEY,
    CourseName NVARCHAR(100) NOT NULL
);
```

لاحظ إنه كل مثال من هدول عبارة عن SQL Statement، لكن كل واحدة بتنفذ عملية مختلفة.

## 3. SQL Query

الـ **SQL Query** هو مصطلح بنستخدمه عادةً لما نحكي عن تعليمات SQL اللي بنكتبها عشان نتعامل مع البيانات الموجودة في قاعدة البيانات.

ومش شرط تكون عملية جلب بيانات باستخدام SELECT فقط!

ممكن الـ Query تكون لإضافة أو تعديل أو حذف بيانات كمان.

### مثال 1: SELECT Query

```sql
SELECT *
FROM Students
WHERE Age > 18;
```

بترجع الطلاب اللي أعمارهم أكبر من 18.

### مثال 2: INSERT Query

```sql
INSERT INTO Students (StudentName, Age)
VALUES ('Ahmed', 21);
```

بتضيف طالب جديد لجدول Students.

### مثال 3: UPDATE Query

```sql
UPDATE Students
SET Age = 23
WHERE StudentID = 5;
```

بتعدل عمر الطالب اللي رقمه 5.

### مثال 4: DELETE Query

```sql
DELETE FROM Students
WHERE StudentID = 5;
```

بتحذف الطالب اللي رقمه 5.

### مثال 5: JOIN Query

```sql
SELECT
    Students.StudentName,
    Courses.CourseName
FROM Students
INNER JOIN StudentCourses
    ON Students.StudentID = StudentCourses.StudentID
INNER JOIN Courses
    ON StudentCourses.CourseID = Courses.CourseID;
```

هون بنربط أكثر من جدول عشان نجيب أسماء الطلاب والكورسات المسجلين فيها.

**إذن:**

الـ Query مش محصورة في SELECT، وممكن تستخدمها للإضافة والتعديل والحذف وغيرها.

## 4. SQL Script

الـ **SQL Script** هو مجموعة من تعليمات SQL بنجمعها ونرتبها مع بعض عشان ننفذ مهمة أو مجموعة عمليات مرتبطة ببعض.

غالباً بنحفظها في ملف بامتداد `.sql`، وبنشغلها من خلال أدوات مثل SSMS.

والأهم:

الـ Script مش محصور بإنشاء قواعد البيانات والجداول، وممكن يحتوي على أي نوع من تعليمات SQL تقريباً.

### مثال 1: Script لإنشاء Database وجداول

ملف اسمه `CreateDatabase.sql`:

```sql
CREATE DATABASE TrainingCenterDB;
GO

USE TrainingCenterDB;
GO

CREATE TABLE Students
(
    StudentID INT PRIMARY KEY,
    StudentName NVARCHAR(100) NOT NULL,
    Age INT CHECK (Age >= 16)
);
GO

CREATE TABLE Courses
(
    CourseID INT PRIMARY KEY,
    CourseName NVARCHAR(100) NOT NULL
);
GO
```

هذا الـ Script بعمل عدة عمليات:

1. إنشاء Database جديدة.
2. تحديد قاعدة البيانات اللي بدنا نشتغل عليها.
3. إنشاء جدول Students.
4. إنشاء جدول Courses.
5. تحديد القيود الخاصة بالأعمدة.

### مثال 2: Script لإضافة بيانات

ملف اسمه `InsertStudents.sql`:

```sql
USE TrainingCenterDB;
GO

INSERT INTO Students (StudentName, Age)
VALUES
    ('Ahmed', 21),
    ('Mohammed', 23),
    ('Omar', 20);
GO

INSERT INTO Courses (CourseName)
VALUES
    ('C# Programming'),
    ('Database Fundamentals');
GO
```

لاحظ إنه هذا الـ Script ما أنشأ أي جدول، وإنما استخدم INSERT لإضافة بيانات.

### مثال 3: Script لتعديل بيانات

ملف اسمه `UpdateStudents.sql`:

```sql
USE TrainingCenterDB;
GO

UPDATE Students
SET Age = 22
WHERE StudentName = 'Ahmed';
GO

UPDATE Students
SET Age = 24
WHERE StudentName = 'Mohammed';
GO
```

هذا الـ Script يحتوي على أكثر من UPDATE، وهدفه تعديل بيانات الطلاب.

### مثال 4: Script يحتوي على عمليات مختلفة

ملف اسمه `ManageStudents.sql`:

```sql
USE TrainingCenterDB;
GO

-- Retrieve students
SELECT *
FROM Students;
GO

-- Insert a new student
INSERT INTO Students (StudentName, Age)
VALUES ('Ali', 22);
GO

-- Update student information
UPDATE Students
SET Age = 23
WHERE StudentName = 'Ali';
GO

-- Delete a student
DELETE FROM Students
WHERE StudentName = 'Omar';
GO
```

هذا المثال مهم جداً!

الـ Script الواحد ممكن يحتوي على:

- SELECT لجلب البيانات.
- INSERT لإضافة البيانات.
- UPDATE لتعديل البيانات.
- DELETE لحذف البيانات.

يعني مش نوع الأمر هو اللي بحدد إذا كان Query أو Script، وإنما إحنا بنجمع مجموعة تعليمات في Script واحد لتنفيذ مهمة معينة.

## 5. شو الفرق بينهم فعلياً؟

| المقارنة | SQL Query | SQL Script |
|---|---|---|
| المعنى | تعليمة أو مجموعة تعليمات SQL للاستعلام أو التعامل مع البيانات | مجموعة تعليمات SQL منظمة لتنفيذ مهمة أو مجموعة مهام |
| المحتوى | SELECT أو INSERT أو UPDATE أو DELETE وغيرها | ممكن يحتوي على جميع أنواع تعليمات SQL |
| الحجم | ممكن تكون تعليمة واحدة أو أكثر | غالباً يحتوي على عدة تعليمات |
| طريقة الاستخدام | غالباً لتنفيذ عملية معينة | غالباً لتنفيذ Workflow أو مهمة متكاملة |
| الحفظ | ممكن تكتبها مباشرة في SSMS | غالباً بتحفظها في ملف `.sql` |
| الهدف | التعامل مع البيانات أو الاستعلام عنها | تنظيم وتنفيذ عمليات متكاملة على قاعدة البيانات |

**ملاحظة مهمة:** الحدود بين المصطلحين مش صارمة 100%. ممكن تكتب Query واحدة داخل ملف SQL Script، وممكن ملف Script يحتوي على عدة Queries وStatements.

## 6. شو قصة GO؟

وأنت بتقرأ SQL Scripts، رح تلاحظ كلمة `GO` بتتكرر كثير.

الـ `GO` اسمها **Batch Separator**.

يعني بتستخدمها عشان تفصل مجموعة تعليمات عن المجموعة اللي بعدها.

مثلاً:

```sql
CREATE DATABASE TrainingCenterDB;
GO

USE TrainingCenterDB;
GO

CREATE TABLE Students
(
    StudentID INT PRIMARY KEY,
    StudentName NVARCHAR(100) NOT NULL
);
GO
```

هون قسمنا التعليمات إلى ثلاث Batches.

لما SSMS توصل لـ `GO`، بتبعت الـ Batch اللي قبلها إلى SQL Server عشان تنفذه.

**مهم:** كلمة `GO` مش جزء من لغة T-SQL نفسها، وإنما أمر بتتعرف عليه أدوات مثل SSMS.

## 7. مصطلحات لازم تميز بينها

| المصطلح | معناه |
|---|---|
| SQL Statement | تعليمة SQL واحدة |
| SQL Query | استعلام أو تعليمات SQL للتعامل مع البيانات |
| SQL Script | مجموعة تعليمات SQL منظمة لتنفيذ مهمة |
| SQL Batch | مجموعة تعليمات يتم إرسالها مع بعض للتنفيذ |
| GO | فاصل بين الـ Batches في أدوات SQL Server |

## 8. الخلاصة

خلينا نثبت أهم الأفكار:

- الـ Query مش شرط تكون SELECT، ممكن تكون INSERT أو UPDATE أو DELETE.
- الـ Script مش شرط يكون لإنشاء Database أو Tables، ممكن يحتوي على إضافة وتعديل وحذف وجلب بيانات.
- ممكن تكتب Query واحدة وتشغلها مباشرة من SSMS.
- وممكن تجمع عدة Queries و Statements في ملف واحد وتسميه SQL Script.
- الـ Script ممكن يحتوي على أكثر من Batch، وبتستخدم GO للفصل بينهم.

**مثال لتثبيت الفكرة:**

لو كتبت:

```sql
UPDATE Students
SET Age = 22
WHERE StudentID = 1;
```

فأنت كتبت SQL Statement، وممكن تسميها Update Query.

لكن لو جمعت عدة تعليمات في ملف `ManageStudents.sql` عشان تضيف وتعدل وتحذف وتجيب بيانات الطلاب، صار عندك SQL Script.

**الفكرة الأساسية:**

الـ Query والـ Script مش لغتين مختلفتين، ومش نوعين منفصلين من أوامر SQL. هما مصطلحين بنستخدمهم لوصف طريقة كتابة وتنظيم وتنفيذ تعليمات SQL.
