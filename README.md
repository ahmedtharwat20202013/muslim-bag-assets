# muslim-bag-assets

المستودع الرئيسي لمحتويات التطبيق — Main Repository

> تجميع موحّد لمحتويات تطبيق Muslim Bag في مستودع واحد، بدلاً من ثلاثة مستودعات منفصلة.

## البنية

```
muslim-bag-assets/
├── README.md
├── adhan/          # أصوات الأذان
│   ├── README.md
│   ├── audio/      # 245 ملف MP3
│   └── sources/    # manifest.tsv — فهرس المصادر
├── tafsir/         # التفاسير القرآنية
│   ├── README.md
│   └── <التفسير>/  # 798 ملف JSON (114 ملفًا لكل تفسير)
└── quran/          # التلاوات الصوتية
    ├── README.md
    └── *.mp3       # 10 ملفات MP3
```

## المصادر الأصلية

| المجلد في هذا المستودع | المستودع الأصلي | الوصف |
|---|---|---|
| [`adhan/`](adhan/) | [adhan-audio-collection](https://github.com/ahmedtharwat20202013/adhan-audio-collection) | أصوات الأذان (245 ملفًا) |
| [`tafsir/`](tafsir/) | [quran-tafsir-data](https://github.com/ahmedtharwat20202013/quran-tafsir-data) | التفاسير القرآنية (798 ملف JSON) |
| [`quran/`](quran/) | [Tilawat_Quran](https://github.com/ahmedtharwat20202013/Tilawat_Quran) | التلاوات الصوتية (10 ملفات) |

> المستودعات الأصلية ما زالت موجودة كما هي؛ هذا المستودع نسخة تجميعية للتنظيم والوصول الموحّد.

## أمثلة على الروابط المباشرة (Raw URLs)

```
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/quran/01_سورة_الفاتحة_Tilawat_Surah_Al_Fatihah.mp3
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/tafsir/Al-Tabari/1.json
https://raw.githubusercontent.com/ahmedtharwat20202013/muslim-bag-assets/main/adhan/audio/abdul_basit_abdus_samad.mp3
```

## إضافة محتوى جديد

1. ضع الملف في المجلد المناسب: `adhan/audio/` للأذان، `tafsir/<اسم-التفسير>/` للتفاسير، `quran/` للتلاوات.
2. حدّث `adhan/sources/manifest.tsv` عند إضافة أصوات أذان جديدة.
3. التزم بحد GitHub البالغ 100MB لكل ملف.
