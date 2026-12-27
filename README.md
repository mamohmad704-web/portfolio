<div dir="rtl">

<img src="images/logo.png" width="96" align="left" alt="سجلني">

# تطبيقات عربية كاملة لويندوز وأندرويد

برمجة تطبيقات Flutter بالعربي من الأول للآخر: واجهات RTL، أرقام عربية، تواريخ وأوقات مصرية، وتشتغل **أوفلاين** من غير إنترنت ولا حساب ولا سيرفر.

<br clear="left">

| التطبيق | لمين | بيعمل إيه | المنصات |
| --- | --- | --- | --- |
| **سجلني** | سنتر دروس | الطلبة والمجموعات والحضور والفلوس ورسالة ولي الأمر | ويندوز + أندرويد |
| **احجز** | عيادة طبيب واحد | المرضى ومواعيد اليوم ونقل الموعد ورسالة التذكير وعدّاد ماردش | ويندوز + أندرويد |

---

## ١. سجلني — إدارة سنتر الدروس

صاحب السنتر بيمسك كل حاجة في دفتر وفي موبايله: مين حاضر، مين دفع، مين عليه فلوس، ومين محتاج يكلم ولي أمره. **سجلني** بيلم ده كله في برنامج واحد.

**اللي جواه:**

- **الطلبة:** إضافة وتعديل وحذف، الاسم ورقم الموبايل والملاحظات والمجموعة.
- **المجموعات:** اسم المجموعة، الصف الدراسي، المادة، يوم الحصة، ميعاد الحصة، والاشتراك الشهري.
- **الحضور:** حاضر أو غايب لكل طالب في كل حصة، وزرار **الكل حاضر** و**الكل غايب**.
- **الفلوس:** المفروض والمتحصل والباقي لكل شهر، تسجيل دفعة في ثانية، وقايمة المتأخرين.
- **رسالة ولي الأمر:** بضغطة واحدة بتتنسخ رسالة عربية جاهزة فيها اسم الطالب والمبلغ، تبعتها لولي الأمر على واتساب.
- **النهاردة:** شاشة واحدة بتوري حصص النهاردة، وكام طالب، وكام واحد متأخر في الفلوس.

### صور من التطبيق

| | |
| --- | --- |
| <img src="images/1-today.png" width="240"> | <img src="images/2-students.png" width="240"> |
| شاشة النهاردة: حصص اليوم والفلوس | الطلبة والبحث بالاسم أو الموبايل |
| <img src="images/3-groups.png" width="240"> | <img src="images/4-new-group.png" width="240"> |
| المجموعات | مجموعة جديدة واختيار الصف الدراسي |
| <img src="images/5-attendance.png" width="240"> | <img src="images/6-fees.png" width="240"> |
| تسجيل الحضور | فلوس الشهر: المفروض والمتحصل والباقي |
| <img src="images/7-parent-message.png" width="240"> | |

### فيديو

[▶ شاهد الفيديو (٤٠ ثانية)](media/sagilni-demo.mp4)

---

## ٢. احجز — مواعيد العيادة

عيادة طبيب واحد وموظف استقبال بيمسكوا المواعيد في أجندة ورقية وفي موبايل الموظف، والنتيجة إن المواعيد بتتزنق ومحدش عارف مين ماردش. **احجز** بينظم اليوم كله في شاشة واحدة.

**اللي جواه:**

- **المرضى:** إضافة وتعديل وحذف، الاسم والموبايل والملاحظات وتاريخ آخر زيارة.
- **المواعيد:** التاريخ والوقت والمريض والسبب، وخمس حالات: منتظر / دخل / خلص / ملغي / ماردش.
- **شاشة اليوم:** مواعيد النهاردة بالترتيب مع عدّاد لكل حالة.
- **نقل الموعد:** نقله ليوم تاني أو وقت تاني، مع شبكة الأوقات الفاضية في اليوم.
- **رسالة تذكير:** بضغطة واحدة بتتنسخ رسالة واتساب جاهزة باسم العيادة والتاريخ والوقت.
- **عدّاد ماردش:** عدد مرات الغياب محفوظ على كارت كل مريض.
- **حمل الأسبوع:** كام موعد محجوز في كل يوم من أيام الأسبوع.

### صور من التطبيق

| | |
| --- | --- |
| <img src="images/ahgez/1-appointment.png" width="420"> | <img src="images/ahgez/2-patient-card.png" width="420"> |
| الميعاد ورسالة التذكير | كارت المريض ومواعيده |
| <img src="images/ahgez/3-patients.png" width="420"> | <img src="images/ahgez/4-new-appointment.png" width="420"> |
| المرضى والبحث بالاسم أو الموبايل | ميعاد جديد |
| <img src="images/ahgez/5-new-patient.png" width="420"> | <img src="images/ahgez/6-week.png" width="420"> |
| مريض جديد | حمل الأسبوع: عدد المواعيد في كل يوم |

---

## التقنيات

- **Flutter** و Material 3، بكود واحد للويندوز والأندرويد.
- تخزين محلي بـ `shared_preferences`: مفيش سيرفر، مفيش إنترنت، مفيش تسجيل حساب.
- عربي RTL بالكامل، أرقام عربية-هندية، تواريخ وأوقات بصيغة مصرية.
- أقل عدد ممكن من الاعتماديات، وكلها حزم رسمية.

## التواصل

عايز تطبيق زي دول، أو عندك سؤال؟ ابعتلي على **mmjoemousa211@gmail.com**

## ملاحظة عن الكود

الكود المصدري للتطبيقين **مش في الريبو ده**. الريبو هنا للعرض: الشرح والصور والفيديو. تطبيق **سجلني** متاح للبيع ككود مصدري على [Coodify](https://coodify.dev/).

</div>

---

## English

Arabic-first Flutter apps for Windows desktop and Android. Full RTL layouts, Arabic-Indic digits, Egyptian date and time formats, and offline storage: no server, no account, no internet.

**سجلني (Sagilni)** is a management app for a private tutoring centre. Students, groups with grade and monthly fee, daily attendance, monthly fees with payments and outstanding balances, a one-tap ready-to-send Arabic WhatsApp message for the parent, and a today dashboard.

**احجز (Ahgez)** is an appointments app for a single-doctor clinic. Patients, a day view of appointments in time order with five statuses (waiting, in, done, cancelled, no-show), moving an appointment to another day with a free-slot grid, a one-tap reminder message, a no-show counter per patient, and a weekly load view.

**Stack:** Flutter, Material 3, `shared_preferences`, no other non-SDK dependencies. One codebase for Windows and Android.

**Contact:** mmjoemousa211@gmail.com

**Note:** the source code is not in this repository. This repo is the showcase: description, screenshots and demo video. سجلني is sold as source code on [Coodify](https://coodify.dev/).
