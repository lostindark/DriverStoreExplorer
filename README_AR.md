<table><tr>
<td><img src="./Rapr/icon.ico" alt="logo" width="96"></td>
<td>
<h1>Driver Store Explorer (RAPR)</h1>
🌏: <a href="/README.md">English</a> | <a href="/README_ES.md">Español</a> | <a href="/README_FR.md">Français</a> | <a href="/README_TR.md">Türkçe</a> | <a href="/README_KO.md">한국어</a> | <a href="/README_ZH-CN.md">简体中文</a> | <a href="/README_ZH-TW.md">繁體中文</a> | <a href="/README_JA.md">日本語</a> | <a href="/README_AR.md"><b>العربية</b></a>
</td>
</tr></table>

---

[![Build Status](https://ci.appveyor.com/api/projects/status/kqtvhfq23am2gq26/branch/master?svg=true)](https://ci.appveyor.com/project/lostindark/driverstoreexplorer/branch/master)
[![Build Status](https://github.com/lostindark/DriverStoreExplorer/actions/workflows/ci.yml/badge.svg)](https://github.com/lostindark/DriverStoreExplorer/actions/workflows/ci.yml)

## ⚠️ تحذير
**تعدّل أداة Driver Store Explorer مستودع التعريفات (driver store) في Windows. قد يؤدي الاستخدام غير الصحيح إلى خلل في النظام، أو منع Windows من الإقلاع، أو توقف بعض الأجهزة عن العمل. اعرف المخاطر قبل المتابعة، واحرص دائمًا على أخذ نسخة احتياطية من تعريفاتك (drivers) قبل حذف أي شيء.**

---

## ما هي أداة Driver Store Explorer؟

تُعدّ Driver Store Explorer (RAPR) أداة قوية لعرض [DriverStore](https://learn.microsoft.com/windows-hardware/drivers/install/driver-store) (مستودع التعريفات) في Windows وإدارته وتنظيفه. وهي موجّهة إلى المستخدمين المتقدمين ومسؤولي الأنظمة. إذا لم تكن على دراية بآلية عمل Windows الداخلية، فلا يُنصح باستخدام هذه الأداة.

---


## الميزات

### العمليات الأساسية
* **التصفح والعرض**: عرض جميع حزم التعريفات الخارجية (third-party) مع بيانات وصفية مفصلة (الحجم والإصدار والتاريخ وغيرها)
* **الإضافة والتثبيت**: تثبيت حزم تعريفات جديدة مع خيار تثبيتها تلقائيًا على الأجهزة
* **الإزالة والحذف**: حذف تعريف واحد أو عدة تعريفات، مع الحذف القسري للتعريفات المستخدمة حاليًا  
	_ملاحظة: تختلف عواقب إزالة التعريفات أو حذفها بحسب حالة النظام وطريقة استخدامه. توخَّ الحذر، فقد تؤثر الإزالة في عمل الأجهزة أو تستلزم إعادة تثبيت التعريفات لبعض العتاد._
* **التصدير**: نسخ احتياطي للتعريفات المحددة أو لجميعها في بنية مجلدات منظمة
* **التنظيف الذكي**: التعرّف تلقائيًا على الإصدارات القديمة أو غير المستخدمة من التعريفات وتحديدها

### إمكانات متقدمة
* **واجهات برمجية متعددة**: دعم واجهة Windows البرمجية الأصلية (Native API) أو DISM أو PnPUtil بوصفها واجهة خلفية، مع اكتشاف تلقائي
* **العمل على الجهاز أو على مستودع غير متصل**: العمل على مستودع تعريفات الجهاز المحلي أو على مستودع تعريفات صورة Windows غير متصلة (offline image)
* **ارتباط الأجهزة**: عرض الأجهزة المرتبطة بكل تعريف ومعرفة ما إذا كانت موصولة حاليًا
* **عمليات جماعية**: تحديد عدة عناصر لتنفيذ العمليات دفعة واحدة مع متابعة التقدم
* **بحث فوري**: تصفية فورية للقائمة وتصدير إلى CSV للتحليل

### واجهة المستخدم
* **تعدد اللغات**: أكثر من 20 لغة مع دعم الكتابة من اليمين إلى اليسار (RTL)
* **قابلية التخصيص**: أعمدة قابلة للفرز، وتجميع، وتخطيط مرن
* **إشارات مرئية**: ترميز لوني، وإبراز التحديد، وسجل مفصل

---

## فهم حالة التعريفات وخيارات الإزالة

- **التعريفات القديمة:** يُعدّ التعريف "قديمًا" عندما توجد له إصدارات أحدث على النظام. قد تساعد إزالة هذه التعريفات في توفير المساحة وتقليل الفوضى، لكنها قد تؤثر في التوافق مع بعض الأجهزة أو الإعدادات. يُستحسن أخذ نسخة احتياطية من التعريفات قبل إزالتها. يستطيع زر "Select Old Driver(s)" (تحديد التعريفات القديمة) التعرف على التعريفات القديمة تلقائيًا، لكن النتائج قد تختلف.
- **التعريفات غير المستخدمة:** يحدد زر "Select Unused Driver(s)" (تحديد التعريفات غير المستخدمة) التعريفات التي لا يرتبط بها أي جهاز، وليس التعريفات التي ثبت أن حذفها آمن. فقد يحدد أيضًا تعريفات أساسية لبرامج مكافحة الفيروسات وخدمات الشبكة والطابعات وبرامج أخرى. يعرض كلٌّ من الزر وقائمة السياق تحذيرًا قبل تغيير التحديد، ويكون زر Cancel (إلغاء) هو الخيار الافتراضي. هذا التحذير مفعّل افتراضيًا، ويمكن إيقافه من **Options > Warn Before Selecting Unused Drivers** (خيارات > التحذير قبل تحديد التعريفات غير المستخدمة). ويبقى تذكير أصفر في شريط الحالة بجانب نتائج العمليات ما دام أي من هذه التعريفات محددًا، وتبقى الأخطاء باللون الأحمر دون أن تخفي التذكير. عند نجاح تصدير حزم التعريفات يختفي التذكير للتعريفات التي نُسخت احتياطيًا، أما تصدير CSV والنسخ الاحتياطي الفاشل فلا يخفيانه. راجع التعريفات المحددة وخذ نسخة احتياطية منها قبل الحذف.
- **التعريفات المهمة للإقلاع (Boot critical):** قد يحتاج Windows إلى هذه التعريفات ليُقلع. يتخطاها زرا "Select Old Driver(s)" و"Select Unused Driver(s)" ما لم تفعّل الخيار **Options > Include Boot Critical in Old and Unused Drivers** (تضمين التعريفات المهمة للإقلاع في التعريفات القديمة وغير المستخدمة).
- **التحديد أثناء البحث:** عندما يصفّي مربع البحث القائمة، فإن "Select All" (تحديد الكل) و"Invert Selection" (عكس التحديد) و"Select" (تحديد) لا تغيّر إلا التعريفات الظاهرة لك. أما زرا "Select Old Driver(s)" و"Select Unused Driver(s)" فيفحصان مستودع التعريفات كله، لذلك يمسحان البحث أولًا ويبقى كل ما يحددانه ظاهرًا.
- **أسماء الأجهزة الرمادية:** التعريفات التي تظهر أسماء أجهزتها باللون الرمادي مرتبطة بأجهزة غير موصولة حاليًا (مثل الكاميرات أو الهواتف أو الأقراص الخارجية). إذا أزلت هذه التعريفات، فستحتاج إلى إعادة تثبيتها عند توصيل الجهاز مرة أخرى مستقبلًا.
- **تنظيف المستودعات غير المتصلة (offline):** التحديد التلقائي للتعريفات القديمة أو غير المستخدمة معطّل في المستودعات غير المتصلة، لأنه لا يمكن التحقق من استخدام الأجهزة لها بشكل موثوق. ويظل بإمكانك تحديد التعريفات يدويًا لإزالتها.
- **الحذف القسري:** استخدم هذا الخيار إذا احتجت إلى حذف تعريف مستخدم حاليًا. ملاحظة: قد لا يعمل هذا الخيار مع تعريفات الطابعات.
---

## لقطة شاشة
![لقطة شاشة لأداة DriverStoreExplorer](https://github.com/user-attachments/assets/2d7df896-494d-4bcd-b064-5f05696cd0d3)

---

## التثبيت

### المتطلبات
- نظام Windows 7 أو أحدث
- إطار .NET Framework 4.7.2 أو أحدث
- صلاحيات المسؤول (Administrator)

### الخيار 1: تنزيل نسخة مبنية مسبقًا (موصى به)
1. انتقل إلى [صفحة أحدث إصدار](https://github.com/lostindark/DriverStoreExplorer/releases/latest)
2. نزّل أحدث أرشيف ZIP
3. استخرج الملفات إلى مجلد من اختيارك
4. شغّل `Rapr.exe`

### الخيار 2: التثبيت عبر Winget (موصى به)
```powershell
winget install lostindark.DriverStoreExplorer
```
بعد التثبيت، شغّل الأداة بالأمر:
```powershell
rapr
```

### الخيار 3: التثبيت عبر Scoop
```powershell
scoop bucket add extras
scoop install driverstoreexplorer
```
بعد التثبيت، شغّل الأداة بالأمر:
```powershell
rapr
```

### الخيار 4: البناء من الشيفرة المصدرية
1. استنسخ هذا المستودع أو نزّله
2. افتح `Rapr.sln` في Visual Studio 2022
3. ابنِ الحل (Build → Build Solution أو Ctrl+Shift+B)
4. شغّل الملف التنفيذي من مجلد المخرجات

---

## تاريخ المشروع
كان المشروع مستضافًا في الأصل على [https://driverstoreexplorer.codeplex.com/](https://web.archive.org/web/20190417132137/https://archive.codeplex.com/?p=driverstoreexplorer).

## شكر وتقدير
- [ObjectListView](https://github.com/lostindark/ObjectListView)
- [Managed DismApi Wrapper](https://github.com/jeffkl/ManagedDism)
- [FlexibleMessageBox](https://www.codeproject.com/Articles/601900/FlexibleMessageBox-A-Flexible-Replacement-for-the)
- [Resource Embedder](https://github.com/0xced/resource-embedder)
- [PortableSettingsProvider](https://github.com/bluegrams/SettingsProviders)
- [Strong Namer](https://github.com/dsplaisted/strongnamer)

## الرعاة
توقيع الشيفرة (code signing) مجانًا على Windows مقدَّم من [SignPath.io]، والشهادة من [SignPath Foundation].

[SignPath.io]: https://signpath.io
[SignPath Foundation]: https://signpath.org
