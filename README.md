<div dir="rtl" align="center">

# تعريب Wild West Supermarket Simulator — العربية

تعريب عربي لِـ Wild West Supermarket Simulator (نسخة Steam): نصوص اللعبة بالعربية، مع خط عربي واتجاه صحيح.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Wild-West-Supermarket-Simulator-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.3**](https://github.com/yumorgan34-netizen/Wild-West-Supermarket-Simulator-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Wild-West-Supermarket-Simulator-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Wild-West-Supermarket-Simulator-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

تدير متجرًا عامًا في الغرب القديم: تبني متجرك وتوسّعه وتراعي أذواق زبائنك. التعريب يغطّي **1,102 نصًا** (منها 1,087 نصًا قابلًا للترجمة): أسماء الأغراض والأوصاف والقوائم والإعدادات والرسائل ونصوص اللعب، بخط عربي واتجاه صحيح.

| | |
|---|---|
| **اللعبة** | Wild West Supermarket Simulator |
| **المعرّف على Steam** | [3690760](https://store.steampowered.com/app/3690760) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.3 — 2026-12-25 |
| **حجم الحزمة** | 75.4 م.ب |
| **صيغة التوزيع** | حزمة ZIP — برنامج تثبيت + ملفات ترجمة |

## ما الذي يشمله

- القوائم والإعدادات والرسائل.
- أسماء الأغراض والأوصاف ونصوص اللعب.
- خط عربي واتجاه صحيح للنصوص.

## قبل التثبيت

- نسخة أصلية من **Wild West Supermarket Simulator** على Steam (رقم اللعبة 3690760) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.

## التثبيت

1. أغلق اللعبة تمامًا من Steam.
2. فك ضغط الحزمة في مجلد فارغ.
3. انقر نقرًا مزدوجًا على `WildWestSupermarketArabic.exe`.
4. تأكّد من مجلد اللعبة (المجلد الذي فيه `Wild West Supermarket Simulator.exe`). يكتشف البرنامج المجلد تلقائيًا من Steam عادةً؛ إن لم يظهر فاضغط **استعراض**.
5. اضغط **ثبّت التعريب**.
6. افتح اللعبة. اترك لغة اللعبة على **English**؛ النص العربي يظهر مكان النص الإنجليزي.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
WildWestSupermarketArabic.exe --install --game "مسار مجلد اللعبة"
```

البرنامج لا يحتاج Python ولا اتصالًا بالإنترنت. يتحقق من ملفات اللعبة، ويأخذ نسخة احتياطية من كل ملف أصلي، ثم يثبّت التعريب. لا تُلمس ملفات الحفظ.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `WildWestSupermarketArabic.exe` نفسه واضغط **أزل التعريب**، أو نفّذ من موجه الأوامر داخل مجلد الحزمة:

```bat
WildWestSupermarketArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخ الاحتياطية داخل مجلد اللعبة تُستخدم للاستعادة عند الإزالة. ملفات الحفظ خارج نطاق التعريب تمامًا.

## التحقق من الحزمة

```bat
certutil -hashfile Wild_West_Supermarket_Simulator_Arabic_v1.3.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`.

## تحذير برامج الحماية

البرنامج لا يتصل بالإنترنت، ولا يحتاج صلاحيات مدير، ولا يكتب في سجل النظام. بعض برامج الحماية تنبّه على البرامج غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- لا توجد خانة لغة عربية منفصلة في اللعبة؛ تُستبدل النصوص الإنجليزية بالعربية. اترك اللغة على **English**.
- الصور والنصوص المطبوعة فيها تبقى كما هي.
- بعض النصوص الطويلة قد تُقص في الصناديق الضيقة.
- إن ظهرت مربعات مكان الحروف، أرسل صورة الشاشة.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.3 — 2026-12-25

- حزمة جديدة ببرنامج تثبيت محدّث (إصلاحات في البرنامج).
- التعريب نفسه بلا تغيير في النصوص.

### v1.2 — 2026-12-25

- حزمة جديدة (75.4 م.ب) ببرنامج تثبيت بنقرة مزدوجة: يكتشف مجلد اللعبة، وفيه **ثبّت التعريب** و**أزل التعريب**، ولا يحتاج Python ولا اتصالًا بالإنترنت.
- التعريب نفسه (1,102 نصًا) بلا تغيير في النصوص.

### v1.1 — 2026-12-23

- تحديث النصوص: 1,102 نصًا (منها 1,087 نصًا قابلًا للترجمة)، مع حزمة جديدة بحجم 39.0 م.ب.

### v1.0 — 2026-12-23

- الإصدار الأول: نصوص اللعبة بالعربية (890 نصًا) بخط عربي واتجاه صحيح.

## الاعتمادات والحقوق

- **اللعبة:** Wild West Supermarket Simulator — تطوير SunDust · نشر Toplitz Productions وSunDust.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for Wild West Supermarket Simulator (Steam): item names, descriptions, menus, settings, messages and gameplay text in Arabic, with an Arabic font and correct direction.

Install: close the game, unzip the pack, run `WildWestSupermarketArabic.exe`, check the game folder (found automatically) and press **ثبّت التعريب** (install). No Python needed. Keep the game language on English; the Arabic text replaces the English text. Remove with the same tool; verifying game files in Steam also works. Save files are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/Wild-West-Supermarket-Simulator-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
