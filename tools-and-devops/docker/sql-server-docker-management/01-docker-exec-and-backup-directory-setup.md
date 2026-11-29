# Docker Exec & Backup Directory Setup

> **السلسلة:** SQL Server Docker Management  
> **المرحلة:** 01 — Backup Directory Setup  
> **المستوى:** Beginner  
> **التصنيف:** Docker CLI / Linux Commands / SQL Server

---

# 1. Overview — مقدمة

قبل ما نبدأ نعمل Database Backup أو Restore باستخدام SQL Server داخل Docker، لازم نفهم إزاي نتعامل مع البيئة الداخلية للـ Container.

لأن SQL Server مش شغال مباشرة على نظام التشغيل الأساسي عندنا، لكنه شغال داخل بيئة معزولة اسمها Container.

وده معناه إن فيه فرق بين الملفات والمجلدات الموجودة على جهازنا، والملفات والمجلدات الموجودة داخل الحاوية.

في المرحلة دي هنتعلم إزاي نتعامل مع الحاوية، وننفّذ أوامر Linux جواها، ونجهّز مجلد مخصص لتخزين ملفات النسخ الاحتياطية.

**الهدف النهائي:**

إنشاء مجلد مخصص للنسخ الاحتياطية داخل SQL Server Container، والتأكد من وجوده وصلاحيات الوصول إليه.

---

# 2. Understanding the Environment — فهم بيئة العمل

قبل تنفيذ أي أمر، لازم نفهم إحنا بنتعامل مع إيه.

لما تشغّل SQL Server باستخدام Docker، بيكون عندك أكتر من مستوى:

```text
HOST MACHINE
│
│  Fedora Linux
│
└── DOCKER ENGINE
    │
    │  Container Management
    │
    └── SQL SERVER CONTAINER
        │
        ├── SQL Server Process
        │   │
        │   └── Databases
        │
        └── Linux Environment
            │
            ├── Directories
            ├── Files
            ├── Permissions
            └── Linux Commands
```

## المصطلحات الأساسية

| المصطلح | معناه |
|---|---|
| Host Machine | جهازك الأساسي اللي عليه Docker |
| Docker Engine | المحرك المسؤول عن إنشاء وتشغيل وإدارة الحاويات |
| Container | بيئة معزولة بتشغّل التطبيق وعملياته |
| SQL Server | نظام إدارة قواعد البيانات |
| Linux Shell | واجهة للتعامل مع نظام Linux وتنفيذ الأوامر |
| File System | نظام تنظيم الملفات والمجلدات |
| Process | عملية شغّالة داخل نظام التشغيل |

### نقطة مهمة

الـ Container مش Virtual Machine كاملة.

الـ Container بيستخدم آليات العزل في نظام التشغيل لتشغيل العمليات بشكل منفصل عن العمليات الأخرى، لكنه بيشارك الـ Host في الـ Kernel.

---

# 3. Docker Exec — تنفيذ الأوامر داخل الحاوية

## ما هو Docker Exec؟

`docker exec` هو أمر من أوامر Docker CLI بيسمحلك تشغّل عملية جديدة داخل Container شغّالة بالفعل.

بدل ما تدخل الحاوية بشكل تفاعلي وتكتب الأمر جواها، تقدر تنفّذ الأمر مباشرة من Terminal جهازك.

### مثال توضيحي

تخيّل إن عندك حاوية باسم:

`sql2025`

وبدك تنشئ مجلد جواها.

بدل ما تدخل الحاوية الأول، تقدر تطلب من Docker تنفيذ أمر إنشاء المجلد مباشرة داخلها.

## 3.1 Command Syntax — التركيب العام

```bash
docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
```

### شرح التركيب

| الجزء | الشرح |
|---|---|
| `docker` | أداة التعامل مع Docker |
| `exec` | تنفيذ عملية داخل Container |
| `OPTIONS` | خيارات بتتحكم بطريقة التنفيذ |
| `CONTAINER` | اسم الحاوية أو Container ID |
| `COMMAND` | الأمر المطلوب تنفيذه |
| `ARG` | المعاملات اللي الأمر محتاجها |

---

# 4. Understanding Docker Exec Options — فهم الاختصارات

من المهم تفهم الخيارات دي؛ لأنها بتحدد طريقة تعاملنا مع العملية اللي هنشغّلها داخل الحاوية.

## 4.1 Interactive Mode — الخيار -i

```bash
-i
```

**الاسم:** Interactive

بيحافظ على Standard Input مفتوح أثناء تنفيذ العملية.

### يعني إيه Standard Input؟

اختصارها `stdin`، ودي قناة الإدخال القياسية اللي العملية بتستقبل من خلالها البيانات.

بمعنى أبسط: بتسمحلك تبعت بيانات للعملية أثناء تشغيلها.

## 4.2 TTY — الخيار -t

```bash
-t
```

**الاسم:** Allocate a pseudo-TTY

كلمة TTY أصلها TeleTYpewriter.

الخيار ده بيخصص طرفية افتراضية للعملية، وبيساعد على عرض المخرجات والتعامل مع الجلسات التفاعلية بطريقة مشابهة للـ Terminal الطبيعي.

## 4.3 استخدام الخيارين مع بعض

```bash
docker exec -it sql2025 bash
```

شرح الأمر:

| الجزء | الوظيفة |
|---|---|
| `docker exec` | تنفيذ عملية داخل الحاوية |
| `-i` | إبقاء الإدخال مفتوحًا |
| `-t` | تخصيص طرفية افتراضية |
| `sql2025` | اسم الحاوية |
| `bash` | تشغيل Bash Shell |

### ما هو Bash؟

اختصار لـ Bourne Again SHell.

وهو أحد أنواع الـ Shell المستخدمة في Linux لتنفيذ الأوامر والتعامل مع نظام الملفات والعمليات.

**النتيجة:** هتدخل جلسة تفاعلية داخل الحاوية، وتقدر تنفّذ أوامر Linux مباشرة.

للخروج من الجلسة:

```bash
exit
```

الخروج من الجلسة لا يعني إيقاف الحاوية.

### هل كل أمر يحتاج -it؟

لا.

لو بدك تنفّذ أمر مباشر زي إنشاء مجلد أو عرض ملف، مش محتاج جلسة تفاعلية.

مثال:

```bash
docker exec sql2025 mkdir -p /var/opt/mssql/Sql-Backups
```

---

# 5. Checking the Container — التأكد من حالة الحاوية

قبل استخدام `docker exec` لازم نتأكد إن الحاوية شغّالة.

نفّذ:

```bash
docker ps
```

## شرح الأمر

`ps` اختصار تاريخي مرتبط بـ Process Status، لكن داخل Docker وظيفته عرض الحاويات الشغّالة.

الأمر:

```bash
docker ps
```

بيعرض الحاويات اللي حالتها Running.

أما:

```bash
docker ps -a
```

فالخيار `-a` معناه All، وبيعرض جميع الحاويات، بما فيها المتوقفة.

### مثال على النتيجة المتوقعة

```text
CONTAINER ID   IMAGE           STATUS         NAMES
a1b2c3d4e5f6   mssql/server    Up 2 hours     sql2025
```

لاحظ إن اسم الحاوية موجود في عمود:

`NAMES`

وده الاسم اللي هنستخدمه في أوامرنا.

**معلومة:** لو الحاوية متوقفة، `docker exec` مش هيقدر ينفّذ عملية جواها.

---

# 6. Linux Directory Management — إدارة المجلدات

دلوقتي وصلنا للجزء العملي.

بدنا ننشئ مجلد مخصص لتخزين ملفات النسخ الاحتياطية.

لكن قبلها، لازم نفهم أوامر Linux اللي هنستخدمها.

## 6.1 mkdir — إنشاء مجلد

`mkdir` اختصار لـ Make Directory.

وظيفته إنشاء مجلد جديد.

### مثال

```bash
mkdir Backups
```

الأمر بينشئ مجلد باسم `Backups` داخل المسار الحالي.

### إنشاء مجلد باستخدام مسار كامل

```bash
mkdir /var/opt/mssql/Backups
```

هون بنحدد مكان المجلد بشكل مباشر.

## 6.2 فهم الخيار -p

```bash
mkdir -p Backups
```

الخيار `-p` معناه Parent Directories.

وبيقدم وظيفتين:

**الوظيفة الأولى: إنشاء المجلدات الأب عند الحاجة.**

مثلاً:

```bash
mkdir -p /data/projects/backups
```

لو المجلدات الأب مش موجودة، الأمر بيقوم بإنشائها.

**الوظيفة الثانية: عدم إظهار خطأ لو المجلد موجود بالفعل.**

يعني تقدر تنفّذ نفس الأمر أكثر من مرة بدون ما يفشل بسبب وجود المجلد مسبقًا.

> ملاحظة: `-p` هو اسم الخيار في أمر `mkdir`، مش اختصار حرفي رسمي لازم تكون كل حروفه مطابقة لكلمة Parent.

---

# 7. Practical Implementation — التطبيق العملي

## السيناريو

عندنا SQL Server شغّال داخل Docker Container اسمه:

`sql2025`

وبدنا ننشئ مجلد باسم:

`Sql-Backups`

داخل المسار:

`/var/opt/mssql/`

## 7.1 الأمر الكامل

```bash
docker exec sql2025 mkdir -p /var/opt/mssql/Sql-Backups
```

## 7.2 تحليل الأمر بالتفصيل

| الجزء | وظيفته |
|---|---|
| `docker` | التعامل مع Docker Engine |
| `exec` | تشغيل عملية داخل Container |
| `sql2025` | تحديد الحاوية المستهدفة |
| `mkdir` | إنشاء مجلد |
| `-p` | إنشاء المجلدات الأب عند الحاجة وتجنب الخطأ إذا كان المجلد موجودًا |
| `/var/opt/mssql/Sql-Backups` | مسار المجلد المطلوب |

### ماذا يحدث عند تنفيذ الأمر؟

1. جهازك يرسل طلب إلى Docker Engine.
2. Docker Engine يتأكد من وجود الحاوية وأنها شغّالة.
3. يتم تشغيل عملية `mkdir` داخل بيئة الحاوية.
4. يتم إنشاء المجلد في المسار المحدد إذا كانت الصلاحيات تسمح بذلك.
5. تنتهي العملية ويرجع التحكم إلى Terminal جهازك.

### النتيجة المتوقعة

لو العملية نجحت، غالبًا مش هيظهر أي Output.

**عدم ظهور رسالة مش معناه إن الأمر فشل.**

---

# 8. Understanding the Directory Path — فهم المسار

المسار اللي استخدمناه:

`/var/opt/mssql/Sql-Backups`

خلينا نفهم مكوناته:

```text
/
└── var/
    └── opt/
        └── mssql/
            └── Sql-Backups/
```

| المجلد | التوضيح |
|---|---|
| `/` | Root Directory، الجذر الرئيسي لنظام الملفات |
| `/var` | مجلد يُستخدم عادةً لتخزين البيانات المتغيرة |
| `/opt` | مجلد يُستخدم عادةً للبرامج والبيانات الإضافية |
| `/mssql` | مجلد مرتبط ببيئة SQL Server |
| `/Sql-Backups` | المجلد اللي أنشأناه لتخزين النسخ الاحتياطية |

### ما الفرق بين Absolute Path وRelative Path؟

**Absolute Path — المسار الكامل**

هو مسار بيبدأ من الجذر `/`.

مثال:

```text
/var/opt/mssql/Sql-Backups
```

**Relative Path — المسار النسبي**

هو مسار بيتحدد بالنسبة للمجلد الحالي.

مثال:

```text
Sql-Backups
```

الفرق مهم لأن المسار النسبي ممكن يشير لمكان مختلف حسب الـ Current Working Directory.

---

# 9. Verification — التأكد من إنشاء المجلد

بعد إنشاء المجلد، لازم نتأكد إنه موجود فعلًا.

## 9.1 استخدام ls

`ls` اختصار لـ List.

وظيفته عرض الملفات والمجلدات.

```bash
docker exec sql2025 ls /var/opt/mssql/
```

هيعرض محتويات المجلد المحدد.

## 9.2 عرض التفاصيل باستخدام -l

```bash
docker exec sql2025 ls -l /var/opt/mssql/
```

الخيار `-l` معناه Long Listing.

بيعرض معلومات إضافية زي:

- نوع الملف.
- صلاحيات الوصول.
- عدد الروابط.
- المالك.
- المجموعة.
- الحجم.
- تاريخ آخر تعديل.
- الاسم.

## 9.3 عرض معلومات المجلد نفسه باستخدام -d

```bash
docker exec sql2025 ls -ld /var/opt/mssql/Sql-Backups
```

| الخيار | المعنى |
|---|---|
| `-l` | عرض التفاصيل |
| `-d` | عرض معلومات المجلد نفسه بدل عرض محتوياته |

## 9.4 التحقق باستخدام test

```bash
docker exec sql2025 test -d /var/opt/mssql/Sql-Backups
```

`test` أمر من أوامر Shell لفحص شرط معين.

الخيار `-d` بيفحص إذا كان المسار موجودًا ويمثل Directory.

- Exit Code `0`: الشرط صحيح.
- Exit Code غير صفر: الشرط غير صحيح.

ممكن كمان تعرض رسالة واضحة:

```bash
docker exec sql2025 sh -c '
if test -d /var/opt/mssql/Sql-Backups; then
    echo "Backup directory exists"
else
    echo "Backup directory does not exist"
fi
'
```

---

# 10. File Permissions — صلاحيات الوصول

إنشاء المجلد مش معناه إن كل العمليات تقدر تستخدمه.

في Linux فيه نظام صلاحيات بيتحكم في مين يقدر:

- يقرأ الملفات (Read).
- يكتب أو يعدّل الملفات (Write).
- يدخل المجلد ويستعرض محتوياته (Execute).

## أنواع الصلاحيات

| الرمز | المعنى | القيمة |
|---|---|---|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |

مثال:

```text
drwxr-xr-x
```

ده مثال على شكل صلاحيات مجلد.

تقسيم الصلاحيات:

```text
d | rwx | r-x | r-x
    │     │     │
    │     │     └── Others
    │     └──────── Group
    └────────────── Owner
```

- `d`: العنصر Directory.
- `rwx`: المالك عنده قراءة وكتابة ودخول.
- `r-x`: المجموعة عندها قراءة ودخول.
- `r-x`: المستخدمون الآخرون عندهم قراءة ودخول.

### نقطة مهمة مع SQL Server

SQL Server لازم يكون عنده صلاحية الوصول إلى مسار النسخ الاحتياطية.

لو ظهر خطأ `Permission denied`، لازم نفحص المستخدم اللي بينفّذ العملية وملكية المجلد وصلاحياته.

ما تستخدمش `chmod 777` كحل تلقائي؛ لأنه بيدي صلاحيات واسعة جدًا، ومش حل احترافي لمشكلة الصلاحيات.

---

# 11. Common Errors — الأخطاء الشائعة

| الخطأ | السبب المحتمل | طريقة التعامل |
|---|---|---|
| No such container | اسم الحاوية غير صحيح | افحص `docker ps -a` |
| Container is not running | الحاوية متوقفة | افحص حالة الحاوية |
| Permission denied | المستخدم مش عنده صلاحية | افحص المالك والصلاحيات |
| No such file or directory | المسار غير موجود أو غير صحيح | راجع المسار |
| executable not found | الأمر مش موجود داخل الحاوية | افحص توفر الأمر |

---

# 12. Important Concepts — مفاهيم لازم تفهمها

## هل المجلد موجود على جهازي الأساسي؟

لا، مش بمجرد تنفيذ الأمر ده.

إحنا أنشأنا المجلد داخل نظام الملفات الخاص بالحاوية.

عشان نخلي الملفات مرتبطة بمجلد على جهازنا، هنحتاج نتعلم:

- Docker Volumes.
- Bind Mounts.

## هل المجلد هيستمر بعد حذف الحاوية؟

مش بالضرورة.

لو المجلد موجود في طبقة الكتابة الخاصة بالحاوية (Container Writable Layer)، فحذف الحاوية ممكن يؤدي لفقدانه.

أما لو المسار مربوط بـ Volume أو Bind Mount، فالتعامل مع البيانات بيكون مختلف، والملفات ممكن تستمر خارج دورة حياة الحاوية.

## هل إحنا عملنا Backup بالفعل؟

لا.

إحنا جهزنا مكان لتخزين النسخ الاحتياطية فقط.

إنشاء النسخة الفعلية هيكون في المرحلة التالية باستخدام:

```sql
BACKUP DATABASE
```

---

# 13. Final Result — النتيجة النهائية

بعد تنفيذ الخطوات بنكون جهزنا المسار التالي داخل SQL Server Container:

```text
/var/opt/mssql/
│
└── Sql-Backups/
```

وده المكان اللي هنستخدمه لاحقًا لتخزين ملفات النسخ الاحتياطية.

---

# 14. Practical Exercises — اختبر فهمك

حاول تنفّذ التمارين بنفسك قبل ما تنتقل للمرحلة التالية.

### Exercise 01 — Interactive Shell

افتح جلسة تفاعلية داخل الحاوية باستخدام `bash`.

**المطلوب:** استخدم الخيارين `-i` و `-t`.

### Exercise 02 — Create Directory

أنشئ مجلدًا باسم:

`Test-Backups`

داخل المسار:

`/var/opt/mssql/`

**الشرط:** استخدم `docker exec` بدون الدخول التفاعلي للحاوية.

### Exercise 03 — Verify Directory

اكتب أمرًا يعرض معلومات المجلد وصلاحياته.

**تلميح:** استخدم `ls` مع الخيارين `-l` و `-d`.

### Exercise 04 — Understand -p

ما الفرق بين:

```bash
mkdir Backups
```

وبين:

```bash
mkdir -p Backups
```

وماذا يحدث لو المجلد موجود مسبقًا؟

### Exercise 05 — Think Like an Engineer

لو أنشأت مجلد النسخ الاحتياطية داخل الحاوية، وبعدها حذفت الحاوية وأنشأت واحدة جديدة، هل هتلاقي ملفات النسخ القديمة؟

اشرح إجابتك بناءً على الفرق بين Container Writable Layer وDocker Volumes.

---

# 15. Key Takeaways — الخلاصة

بنهاية الدرس لازم تكون فاهم:

- الفرق بين Host Machine وDocker Container.
- وظيفة Docker Engine.
- طريقة عمل `docker exec`.
- الفرق بين Interactive وNon-Interactive Execution.
- معنى `-i` و`-t`.
- وظيفة `mkdir` و`mkdir -p`.
- الفرق بين Absolute Path وRelative Path.
- طريقة استعراض المجلدات باستخدام `ls`.
- فهم أساسيات Linux File Permissions.
- الفرق بين تجهيز Backup Directory وإنشاء Database Backup.
- لماذا نحتاج Docker Volumes أو Bind Mounts للحفاظ على البيانات.

---

# References — المصادر الرسمية

1. [Docker CLI — docker container exec](https://docs.docker.com/reference/cli/docker/container/exec/)
2. [Docker CLI — docker container ls](https://docs.docker.com/reference/cli/docker/container/ls/)
3. [GNU Coreutils — mkdir](https://www.gnu.org/software/coreutils/manual/html_node/mkdir-invocation.html)
4. [GNU Coreutils — ls](https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html)
5. [Microsoft — SQL Server Linux Container](https://learn.microsoft.com/en-us/sql/linux/containers/deploy?view=sql-server-ver17)

---

**End of Lesson 01**

**Next:** Database Backup — إنشاء أول نسخة احتياطية من SQL Server Database باستخدام Docker وT-SQL.
