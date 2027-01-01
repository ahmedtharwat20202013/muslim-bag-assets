# muslim-bag-assets

المستودع الرئيسي لمحتويات التطبيق — Main Repository

> تجميع موحّد لمحتويات تطبيق Muslim Bag في مستودع واحد، بدلاً من ثلاثة مستودعات منفصلة.

## البنية

```
muslim-bag-assets/
├── README.md
├── manifest.json / catalog.json / editions.json  # ملفات التحديثات
├── adhan/          # أصوات الأذان
│   ├── README.md
│   ├── audio/      # 245 ملف MP3
│   └── sources/    # manifest.tsv — فهرس المصادر
├── tafsir/         # التفاسير القرآنية
│   ├── README.md
│   └── <التفسير>/  # 798 ملف JSON (114 ملفًا لكل تفسير)
└── Tilawat_Quran/  # التلاوات الصوتية
    ├── README.md
    ├── reciters.json  # قائمة القراء (243 قارئًا) — تُستدعى من التطبيق
    └── Eyad_Mohamed/  # إياد محمد — 10 ملفات MP3
```

## المصادر الأصلية

| المجلد في هذا المستودع | المستودع الأصلي | الوصف |
|---|---|---|
| [`adhan/`](adhan/) | `adhan-audio-collection` (محذوف بعد النقل) | أصوات الأذان (245 ملفًا) |
| [`tafsir/`](tafsir/) | `quran-tafsir-data` (محذوف بعد النقل) | التفاسير القرآنية (798 ملف JSON) |
| [Tilawat_Quran/](Tilawat_Quran/) | `Tilawat_Quran` (محذوف بعد النقل) | التلاوات الصوتية (10 ملفات) |

> تم نقل محتوى المستودعات الأصلية الثلاثة بالكامل إلى هذا المستودع، وتم التحقق من تطابق كل ملف بهاش SHA، ثم حُذفت المستودعات القديمة. هذا المستودع هو النسخة الوحيدة والرئيسية للمحتويات.

## أمثلة على الروابط المباشرة (Raw URLs)

```
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/Tilawat_Quran/reciters.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/Tilawat_Quran/Eyad_Mohamed/01_Tilawat_Surah_Al_Fatihah.mp3
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/tafsir/Al-Tabari/1.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/adhan/audio/Abdu_Al_Karem_Jabare.mp3
```

## ملفات التحديثات (Updates)

ملفات JSON في جذر المستودع يستدعيها التطبيق لجلب/تحديث المحتوى:

| الملف | الوصف |
|---|---|
| [`manifest.json`](manifest.json) | فهرس التحديثات الرئيسي — إصدارات الأقسام (التلاوات، الأذان، التفاسير) ومساراتها وروابط Raw/CDN الأساسية |
| [`catalog.json`](catalog.json) | كتالوج أصوات الأذان — 245 صوتًا بالاسم العربي/الإنجليزي والدولة والرابط المباشر لكل ملف |
| [`editions.json`](editions.json) | بيانات التفاسير السبعة — الاسم والمؤلف والوصف ومجلد كل تفسير |

روابط الاستدعاء المباشر:

```
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/manifest.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/catalog.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/editions.json
https://cdn.jsdelivr.net/gh/ahmedtharwat20202013/muslim-bag-assets@main/manifest.json
https://cdn.jsdelivr.net/gh/ahmedtharwat20202013/muslim-bag-assets@main/catalog.json
https://cdn.jsdelivr.net/gh/ahmedtharwat20202013/muslim-bag-assets@main/editions.json
```

## إضافة محتوى جديد

1. ضع الملف في المجلد المناسب: `adhan/audio/` للأذان، `tafsir/<اسم-التفسير>/` للتفاسير، `Tilawat_Quran/Eyad_Mohamed/` للتلاوات (أو مجلد قارئ جديد داخل `Tilawat_Quran/`).
2. حدّث `adhan/sources/manifest.tsv` عند إضافة أصوات أذان جديدة.
3. التزم بحد GitHub البالغ 100MB لكل ملف.
4. أسماء الملفات بالإنجليزية (ASCII) فقط — بدون عربي في اسم الملف لتجنب مشاكل الروابط.
