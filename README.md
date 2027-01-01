# muslim-bag-assets

المستودع الرئيسي لمحتويات تطبيق Muslim Bag — كل حاجة في مكانها، وكل قسم مستقل.

## خريطة المستودع

```
muslim-bag-assets/
├── README.md                  ← انت هنا (الخريطة العامة)
├── manifest.json              ← فهرس الإصدارات (التطبيق بيقراه عشان يعرف إن في تحديث)
│
├── Tilawat_Quran/             ← التلاوات
│   ├── README.md
│   ├── reciters.json          ← قايمة القراء (الاسم العربي هنا)
│   └── Eyad_Mohamed/          ← إياد محمد
│       ├── surahs.json        ← سور إياد (رقم السورة ← اسم الملف)
│       └── *.mp3
│
├── adhan/                     ← أصوات الأذان
│   ├── README.md
│   ├── catalog.json           ← كتالوج الأذان (الاسم العربي والدولة والرابط لكل صوت)
│   └── audio/                 ← ملفات MP3
│
├── theme/                     ← ثيمات واجهة التطبيق (رمضان والعيد) — تُفعَّل من GitHub
│   ├── ui-theme.json          ← الثيم الافتراضي + جدول الاكتشاف الهجري التلقائي
│   ├── presets/               ← default و ramadan و eid-fitr و eid-adha
│   └── images/                ← صور الهيدر والإطار (header1/2/3 و rim)
│
└── tafsir/                    ← التفاسير
    ├── README.md
    ├── editions.json          ← بيانات التفاسير (الاسم والمؤلف والوصف)
    └── <اسم-التفسير>/         ← 1.json لحد 114.json
```

## أهم قاعدة: اسم الملف إنجليزي بس

- اسم أي ملف ترفعه يكون إنجليزي وحروف وأرقام بس، ممنوع عربي في اسم الملف.
- الاسم العربي اللي هيظهر جوه البرنامج بيتحط جوه ملف الـJSON بتاع القسم، مش في اسم الملف.
- شرح كل قسم وخطوات الإضافة والحذف موجود في الـREADME جوه مجلد القسم نفسه.

## روابط التطبيق

القاعدة الأساسية (GitHub Raw):
```
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/
```

ملفات التحديثات:
```
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/manifest.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/adhan/catalog.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/tafsir/editions.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/Tilawat_Quran/reciters.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/Tilawat_Quran/Eyad_Mohamed/surahs.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/theme/ui-theme.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/theme/presets/ramadan.json
```

ونسخة احتياطية على jsDelivr بنفس المسارات (استبدل الدومين بـ `https://cdn.jsdelivr.net/gh/ahmedtharwat20202013/muslim-bag-assets@main/`).

## رقم الإصدار بيزيد لوحده

فيه GitHub Action اسمه **Bump manifest version** شغال تلقائيًا: أي إضافة أو حذف أو تعديل في المحتوى بيزوّد رقم الإصدار في `manifest.json` لوحده، فالتطبيق يكتشف التحديث. انت مش محتاج تعدّل أي رقم بإيدك.

## تحذير مهم

أوعى تمسح أو تنقل الملفات دي من مكانها:
`manifest.json`، `adhan/catalog.json`، `tafsir/editions.json`، `Tilawat_Quran/reciters.json`، `Tilawat_Quran/Eyad_Mohamed/surahs.json`، `theme/ui-theme.json`
دول اللي التطبيق بيقرأ منهم.
