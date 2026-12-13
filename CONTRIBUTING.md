# مشارکت در MES Technical Library | Contributing

<div dir="rtl" align="right">

از مشارکت شما در توسعه کتابخانه فنی MES استقبال می‌کنیم.

## افزودن یک سند

1. نوع سند و نزدیک‌ترین دسته‌بندی را مشخص کنید.
2. پیش از تخصیص شناسه، نمایه‌های مربوط را بررسی کنید تا شناسه تکراری ایجاد نشود.
3. شناسه را مطابق [استاندارد شناسنامه‌گذاری](DOCUMENT-METADATA-STANDARD.md) تخصیص دهید؛ برای مثال `MES-AN-0001`.
4. فایل شناسنامه را از [قالب آماده](Templates/Document-Record-Template.md) بسازید و در کنار سند قرار دهید.
5. اطلاعات عنوان، ناشر، شماره سند، Revision، لینک رسمی، وضعیت ترجمه و شرایط حق نشر را تا حد امکان با منبع اصلی تطبیق دهید.
6. ردیف سند را در نمایه مرکزی نوع مربوطه ثبت کنید.
7. فایل اصلی و ترجمه را از یکدیگر تفکیک و در شناسنامه به هم مرتبط کنید.

## حقوق نشر

پیش از بارگذاری فایل کامل، مجوز و شرایط بازتوزیع آن را بررسی کنید. فقط زمانی `redistribution_status: Allowed` ثبت شود که مجوز یا اجازه صریح و قابل استناد وجود داشته باشد. اگر شرایط روشن نیست، وضعیت را `Unknown` یا `Permission Required` قرار دهید و فقط فراداده و لینک منبع رسمی را منتشر کنید. رایگان بودن دانلود به معنی اجازه بازنشر نیست. مجوز AGPL موجود در ریشه مخزن، مجوز عمومی اسناد متعلق به اشخاص ثالث نیست.

## ترجمه فارسی

ترجمه باید از نظر فنی دقیق باشد، اصطلاحات تخصصی انگلیسی در صورت نیاز حفظ شوند و شماره شکل‌ها، جدول‌ها، معادلات و ارجاعات با نسخه اصلی تطبیق داده شوند. شناسه MES سند اصلی در شناسنامه ترجمه درج شود. مترجم و بازبین فنی نیز در صورت وجود مشخص شوند.

## کنترل کیفیت پیش از Pull Request

- شناسه MES یکتا و مطابق الگو باشد.
- شناسنامه کامل و لینک منبع معتبر باشد.
- Revision یا شماره سند حدس زده نشده باشد.
- وضعیت ترجمه و بازتوزیع از مقادیر استاندارد انتخاب شده باشد.
- وضعیت حق نشر و اجازه میزبانی فایل روشن باشد.
- نمایه مرکزی به‌روزرسانی شده باشد.

</div>

---

<div dir="ltr" align="left">

Contributions to the MES technical reference collection are welcome.

## Adding a document

1. Identify the document type and closest technical category.
2. Check the relevant indexes before assigning an ID.
3. Assign an ID according to the [metadata standard](DOCUMENT-METADATA-STANDARD.md), for example `MES-AN-0001`.
4. Create a metadata record using the [record template](Templates/Document-Record-Template.md) and place it alongside the document.
5. Verify the title, publisher, document number, revision, official source, translation status, and copyright terms against the original source.
6. Add the document to the relevant central index.
7. Keep original files and translations separate and cross-reference them in metadata.

## Copyright

Check the document's license and redistribution terms before uploading a full copy. Set `redistribution_status: Allowed` only when explicit, documented permission or a license permits redistribution. If unclear, use `Unknown` or `Permission Required` and publish metadata plus the official source link only. Free downloads do not automatically permit redistribution. The root AGPL license is not a blanket license for third-party documents.

## Persian translations

Translations should be technically accurate, preserve essential English terminology where appropriate, and maintain figure, table, equation, and reference numbering. Include the original document's MES ID in the translation record and credit the translator and technical reviewer where applicable.

## Pull request checklist

- MES ID is unique and follows the naming convention.
- Metadata record is complete and the source URL is valid.
- Document number and revision have not been guessed.
- Translation and redistribution statuses use controlled values.
- Copyright and hosting permission have been checked.
- The central index has been updated.

</div>