# سیستەمی بەڕێوەبردنی کتێبخانە | Bookshop Management System

## بە کوردی (سۆرانی)

ئەم پڕۆژەیە سیستەمێکی سادەی بەڕێوەبردنی کتێبخانەیە، تەنها بە HTML و CSS و JavaScript ـی بنەڕەتی دروست کراوە. پێویستی بە هیچ فریمۆرک یان کتێبخانەی دەرەکی نییە و بەبێ ئینتەرنێتیش کار دەکات.

### تایبەتمەندییەکان
- داشبۆرد و ئاماری فرۆشتن، کۆگا، قازانج و قەرز.
- تۆمارکردنی فرۆشتن و کڕینی کتێب و چاودێریکردنی بڕی کۆگا.
- بەڕێوەبردنی کتێب، کڕیار و دابینکەر.
- تۆمارکردنی پارەدان و خەرجی گشتی.
- ڕاپۆرت، هێڵکاری و گەڕانی گشتی.
- چاپکردنی وەسڵ، Backup/Restore ـی JSON و هەناردەکردنی CSV بە UTF-8 BOM.
- هەڵگرتنی داتا لە IndexedDB و localStorage و دیزاینی RTL بۆ مۆبایل.

### وێنەی شاشە
`[وێنەی داشبۆرد لێرە دابنێ]`

### چۆنیەتی کارپێکردن
1. فایلەکانی پڕۆژە دابگرە یان repository ـەکە clone بکە.
2. `index.html` لە Chrome یان هەر وێبگەڕێکی نوێدا بکەرەوە.
3. بۆ بەکارهێنان پێویستت بە server یان ئینتەرنێت نییە.

### Backup ـی داتا
لە پەڕەی «ڕێکخستنەکان» کرتە لە «داگرتنی Backup ـی JSON» بکە. بۆ گەڕاندنەوەی داتا، هەمان پەڕە بکەرەوە و فایلی JSON هەڵبژێرە. داتاکان لە وێبگەڕی هەمان ئامێردا هەڵدەگیرێن؛ پاککردنەوەی داتای وێبگەڕ یان بەکارهێنانی ئامێرێکی تر دەتوانێت کاریگەرییان لەسەر هەبێت.

## English

A lightweight, offline-capable bookshop management app built with plain HTML, CSS, and vanilla JavaScript. No frameworks, packages, or external libraries are required.

### Features
- Dashboard KPIs for sales, stock, estimated profit, and customer debts.
- Sales and purchase records with automatic stock adjustments.
- Book, customer, and supplier management.
- Customer receipts, supplier payments, and general expenses.
- Financial reports, canvas charts, top-selling books, and global search.
- JSON backup/restore and UTF-8-BOM CSV export.
- IndexedDB storage with localStorage fallback; responsive Sorani Kurdish RTL interface.

### Screenshots
`[Add a dashboard screenshot here]`

### Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser such as Chrome.
3. The app works offline; no build step or web server is required.

### Back up your data
Open **Settings**, choose **Download JSON Backup**, and keep the downloaded file somewhere safe. To restore, choose **Restore Backup** and select that JSON file. Data is stored in the current browser on the current device; browser data clearing or switching devices can affect locally stored data.

### GitHub Pages
In the repository, open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose branch `main` and folder `/ (root)`, then save. GitHub Pages will publish `index.html`.
