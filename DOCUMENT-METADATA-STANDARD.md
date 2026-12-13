# استاندارد شناسنامه‌گذاری و ثبت اسناد فنی MES
# MES Technical Document Metadata & Identification Standard

<div dir="rtl" align="right">

## ۱. هدف و دامنه

این استاندارد برای شناسایی یکتا، ثبت فراداده، دسته‌بندی، ردیابی نسخه‌ها، تعیین وضعیت ترجمه و ثبت شرایط حق نشر اسناد موجود در **MES Technical Library** تدوین شده است.

این استاندارد برای Application Notes، Technical Guides، Datasheets، Reference Designs و Articles کاربرد دارد. هر سند مستقل باید یک شناسه MES و یک شناسنامه فراداده داشته باشد؛ حتی اگر فایل کامل آن به دلیل محدودیت حق نشر در مخزن قرار نگیرد.

## ۲. ساختار شناسه یکتا (MES Document ID)

قالب شناسه:

`MES-[TYPE]-[NNNN]`

- `MES`: پیشوند ثابت مجموعه معمار الکترونیک صنعت
- `TYPE`: کد نوع سند
- `NNNN`: شماره ترتیبی چهاررقمی، با شروع از 0001

| نوع سند | کد | نمونه |
|---|---|---|
| Application Note | `AN` | `MES-AN-0001` |
| Technical Guide | `TG` | `MES-TG-0001` |
| Datasheet | `DS` | `MES-DS-0001` |
| Reference Design | `RD` | `MES-RD-0001` |
| Article | `ART` | `MES-ART-0001` |

**قواعد تخصیص شناسه:**

1. شناسه در کل مخزن یکتا است و پس از تخصیص تغییر نمی‌کند.
2. شناسه حذف‌شده یا بایگانی‌شده دوباره استفاده نمی‌شود.
3. ویرایش یا Revision جدید همان سند، شناسه MES جدید نمی‌گیرد؛ نسخه سند در فیلد جداگانه ثبت می‌شود.
4. ترجمه فارسی سند اصلی شناسه مستقل از نوع سند نمی‌گیرد؛ شناسه سند اصلی را در شناسنامه خود ارجاع می‌دهد. در صورت نیاز می‌توان شناسه ترجمه را به شکل مشتق‌شده `MES-AN-0001-FA` نمایش داد، اما این شناسه جایگزین شناسه اصلی نیست.
5. شماره‌ها به‌صورت ترتیبی و در نمایه مرکزی تخصیص داده شوند. پیش از تخصیص، هر سه نمایه و جست‌وجوی مخزن بررسی شوند.

## ۳. محل فایل شناسنامه

برای هر سند، یک فایل Markdown با نام شناسه در کنار فایل سند قرار دهید:

`MES-AN-0001.md`

نمونه:
`Application-Notes/Analog/MES-AN-0001.md`

اگر فایل اصلی قابل بازنشر نیست، فقط شناسنامه و لینک رسمی منبع را ثبت کنید. از بارگذاری نسخه‌ای که مجوز آن روشن نیست خودداری شود.

## ۴. فیلدهای الزامی و پیشنهادی

| فیلد | الزام | توضیح |
|---|---|---|
| MES ID | الزامی | شناسه یکتای داخلی |
| Document Type | الزامی | نوع سند |
| Original Title | الزامی | عنوان دقیق روی سند اصلی |
| Manufacturer / Publisher | الزامی | سازنده، ناشر یا سازمان منتشرکننده |
| Document Number | در صورت وجود | شماره رسمی سند؛ در نبود آن `N/A` |
| Revision / Version | در صورت وجود | شماره بازنگری یا نسخه رسمی |
| Publication Date | در صورت وجود | تاریخ انتشار |
| Source URL | الزامی | لینک صفحه رسمی یا فایل اصلی |
| Technical Category | الزامی | دسته‌بندی موضوعی مخزن |
| Language | الزامی | زبان نسخه اصلی |
| Translation Status | الزامی | یکی از وضعیت‌های تعریف‌شده در بخش ۵ |
| Persian File | در صورت وجود | مسیر نسبی ترجمه فارسی |
| Copyright Holder | الزامی | صاحب حق نشر؛ در صورت نامشخص بودن `Unknown` |
| License | الزامی | نام مجوز یا `All Rights Reserved` / `Unknown` |
| Redistribution Status | الزامی | وضعیت مجاز بودن بازتوزیع |
| MES Notes | اختیاری | توضیحات، اصلاحیه‌ها یا نکات فنی |
| Last Verified | الزامی | تاریخ آخرین بررسی لینک و اطلاعات |

## ۵. مقادیر کنترل‌شده

### وضعیت ترجمه

- `Not Started`: ترجمه آغاز نشده است.
- `In Progress`: ترجمه در حال انجام است.
- `Translated`: ترجمه انجام شده، اما بازبینی فنی نهایی نشده است.
- `Reviewed`: ترجمه از نظر فنی بازبینی شده است.
- `Not Planned`: ترجمه‌ای برای این سند برنامه‌ریزی نشده است.

### وضعیت بازتوزیع

- `Allowed`: مجوز یا اجازه روشن برای بازتوزیع فایل وجود دارد.
- `Link Only`: فایل در مخزن میزبانی نمی‌شود؛ فقط لینک منبع رسمی ثبت می‌شود.
- `Permission Required`: انتشار فایل منوط به اخذ اجازه است.
- `Unknown`: شرایط بازتوزیع هنوز بررسی یا تأیید نشده است.

**قاعده ایمنی:** تا زمانی که وضعیت `Allowed` مستند نشده است، فایل کامل سند را در مخزن بارگذاری نکنید. وضعیت `Unknown` به معنی مجاز بودن نیست.

### فیلد مجوز

مجوز را دقیقاً مطابق متن منبع ثبت کنید؛ مانند `CC BY 4.0`، `CC BY-NC-ND 4.0`، `MIT` یا `All Rights Reserved`. اگر مجوزی پیدا نشد، `Unknown` بنویسید. صرف رایگان بودن دانلود، به معنی اجازه بازنشر نیست.

## ۶. نسخه‌بندی و اصلاحیه‌ها

- Revision رسمی ناشر را عیناً ثبت کنید؛ برای مثال `Rev. B` یا `v2.1`.
- اگر ناشر Revision اعلام نکرده است، `Not Specified` ثبت کنید؛ نسخه را حدس نزنید.
- در صورت تغییر نسخه رسمی، شناسنامه همان سند به‌روزرسانی و تاریخ `Last Verified` اصلاح شود.
- نسخه قدیمی را بدون ثبت سابقه حذف نکنید؛ در صورت اهمیت تاریخی، آن را با وضعیت منسوخ یا جایگزین‌شده مشخص کنید.

## ۷. ارتباط سند اصلی و ترجمه

ترجمه باید در شاخه `Translations-FA/` و در مسیر متناظر با نوع و موضوع سند ذخیره شود. شناسنامه ترجمه باید شامل MES ID سند اصلی، عنوان اصلی، نام مترجم/بازبین، تاریخ ترجمه، وضعیت بازبینی و مسیر فایل ترجمه باشد.

ترجمه، حق نشر مستقل منبع اصلی را از بین نمی‌برد و انتشار آن نیز باید با شرایط مجوز اثر اصلی سازگار باشد.

## ۸. نمایه مرکزی

پس از ایجاد شناسنامه، ردیف مربوطه را در نمایه نوع سند ثبت کنید:

- [Application Notes](Index/Application-Notes.md)
- [Technical Guides](Index/Technical-Guides.md)
- [Persian Translations](Index/Translations.md)

شناسه MES باید در تمام این نقاط یکسان باشد. از ایجاد ردیف‌های تکراری برای یک سند و یک Revision خودداری کنید.

</div>

---

<div dir="ltr" align="left">

## 1. Purpose and scope

This standard defines a consistent method to identify, catalogue, version-track, translate, and record copyright and redistribution conditions for documents in the MES Technical Library.

It applies to Application Notes, Technical Guides, Datasheets, Reference Designs, and Articles. Every distinct document must have an MES ID and metadata record, even when copyright restrictions prevent hosting the full document.

## 2. Unique MES ID

Format: `MES-[TYPE]-[NNNN]`

| Document type | Code | Example |
|---|---|---|
| Application Note | `AN` | `MES-AN-0001` |
| Technical Guide | `TG` | `MES-TG-0001` |
| Datasheet | `DS` | `MES-DS-0001` |
| Reference Design | `RD` | `MES-RD-0001` |
| Article | `ART` | `MES-ART-0001` |

IDs are unique, immutable, sequential within each type, and never reused. A publisher revision does not create a new MES ID. Persian translations refer to the original MES ID; an optional derived suffix such as `-FA` may identify a translation file, but does not replace the original ID.

## 3. Metadata record location

Create one Markdown metadata record named after the ID alongside the document, for example:

`Application-Notes/Analog/MES-AN-0001.md`

If the original file cannot legally be redistributed, publish metadata and the official source link only.

## 4. Required metadata

Each record must include: MES ID, document type, original title, manufacturer/publisher, document number (or N/A), revision/version (or Not Specified), publication date when available, official source URL, technical category, original language, translation status, copyright holder, license, redistribution status, and last verified date. Translation path and MES notes are included when applicable.

## 5. Controlled values

Translation status: `Not Started`, `In Progress`, `Translated`, `Reviewed`, or `Not Planned`.

Redistribution status: `Allowed`, `Link Only`, `Permission Required`, or `Unknown`.

**Do not upload a complete document unless redistribution is explicitly permitted and the permission or license can be documented.** `Unknown` never means permission granted. A free download does not automatically permit redistribution.

Record the license exactly as stated by the rights holder, such as `CC BY 4.0`, `CC BY-NC-ND 4.0`, `MIT`, or `All Rights Reserved`. Use `Unknown` when it cannot be verified.

## 6. Revisions and translations

Preserve the publisher's exact revision label. Never guess a missing revision. Update the same metadata record when a new publisher revision is adopted and update the verification date. Keep important superseded revisions clearly labelled.

Persian translations belong under `Translations-FA/` and must reference the original MES ID. Record translator/reviewer, translation date, review status, and relative file path. Translation does not remove the original copyright restrictions.

## 7. Indexing

After creating a metadata record, add it to the relevant central index: Application Notes, Technical Guides, or Persian Translations. Keep IDs consistent and avoid duplicate entries for the same document and revision.

</div>

---

**MES — Memar Electronic Sanat**  
همراه شما در مسیر طراحی و ساخت مدارهای مطمئن
