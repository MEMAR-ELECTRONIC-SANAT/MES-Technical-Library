<!-- MES | Technical Library Overview -->
<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Hero-Banner.svg" width="100%" alt="MES — Memar Electronic Sanat"></p>
<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Section Divider"></p>

<div dir="rtl" align="right">

# کتابخانه فنی MES | MES Technical Library

**کتابخانه فنی معمار الکترونیک صنعت (MES)** یک مرجع ساختارمند برای گردآوری، سازمان‌دهی و ارائه منابع مهندسی الکترونیک و طراحی سیستم‌های嵌ه‌شده است. این مخزن شامل یادداشت‌های کاربردی سازندگان، راهنماهای فنی، دیتاشیت‌ها، طرح‌های مرجع، مقالات، ترجمه‌های فارسی و قالب‌های مستندسازی است.

هدف این مجموعه، دسترسی منظم به منابع معتبر و فراهم‌کردن بستری برای مطالعه، طراحی، تحلیل و توسعه مدارهای الکترونیکی است. محتوای هر بخش در پوشه اختصاصی آن نگهداری می‌شود و README همان بخش، راهنمای ورود به مجموعه‌های جزئی‌تر است.

## ساختار اصلی مخزن

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES Technical Library Structure"></p>

| بخش | کاربرد و دامنه |
|---|---|
| [Application-Notes](./Application-Notes/README.md) | یادداشت‌های کاربردی سازندگان، راهنماهای طراحی مدار، منابع مهندسی و ترجمه‌های فارسی؛ شامل ۱۷ دسته موضوعی و مجموعه‌های منتشرشده در Analog، CAP، Diode-TVS، Power Management و Varistor-VDR |
| [Technical-Guides](./Technical-Guides/README.md) | راهنماهای تخصصی طراحی PCB، الکترونیک قدرت، ارتباطات سریال و USB Type-C |
| [Datasheets](./Datasheets/) | دیتاشیت‌ها، مشخصات الکتریکی و اطلاعات فنی قطعات |
| [Reference-Designs](./Reference-Designs/) | مدارها، شماتیک‌ها و طرح‌های مرجع برای پیاده‌سازی کاربردی |
| [Articles](./Articles/) | مقالات، یادداشت‌ها و مطالب تحلیلی مهندسی |
| [Translations-FA](./Translations-FA/) | سازمان‌دهی ترجمه‌های فارسی منابع فنی |
| [Templates](./Templates/) | قالب‌ها و الگوهای یکسان برای تهیه و ثبت مستندات |
| [Index](./Index/) | نمایه‌ها و فهرست‌های کمکی برای یافتن سریع منابع |
| [Images](./Images/) | تصاویر مستندات و دارایی‌های گرافیکی مخزن؛ از جمله [GitHub Assets](./Images/GitHub-Assets/) |

## راهنماهای فنی

بخش [Technical-Guides](./Technical-Guides/README.md) برای راهنماهای موضوعی و آموزش‌های جامع در نظر گرفته شده است:

| شاخه | موضوع |
|---|---|
| [PCB-Design](./Technical-Guides/PCB-Design/) | اصول طراحی برد مدار چاپی، چیدمان، مسیریابی و ملاحظات ساخت |
| [Power-Electronics](./Technical-Guides/Power-Electronics/) | مبدل‌ها، طبقات قدرت، کنترل و ملاحظات طراحی الکترونیک قدرت |
| [Serial-Communication](./Technical-Guides/Serial-Communication/README.md) | رابط‌ها و استانداردهای ارتباط سریال؛ شامل RS-232/RS-422/RS-485، CAN و Modbus |
| [USB-Type-C](./Technical-Guides/USB-Type-C/) | رابط USB Type-C، اتصال، تغذیه و قابلیت‌های وابسته |

برای جزئیات و وضعیت هر موضوع، README بخش مربوطه را بررسی کنید. وجود یک پوشه به‌تنهایی به معنای تکمیل مستندات آن نیست.

## مجموعه‌های شاخص

- **مدارهای آنالوگ و پردازش سیگنال:** مرجع Analog Engineer's Pocket Reference، راهنمای مقایسه Op-Amp با PDF و تصاویر مرجع، مجموعه Ripple, Noise, and Distortion و مقاله AN-1264 درباره Precision Signal Conditioning برای کاربردهای صنعتی با رزولوشن بالا.
- **خازن‌ها:** حالت‌های خرابی، ESR/ESL، جریان ریپل، منحنی Bathtub و قابلیت اطمینان.
- **حفاظت با TVS:** راهنمای حفاظت کاربردهای خودرویی.
- **مدیریت توان:** مجموعه 20 Power Tips و مقایسه LDO با رگولاتور سوئیچینگ.
- **وریستورها:** راهنمای انتخاب و کاربرد Varistor/MOV.
- **ارتباطات سریال:** مجموعه راهنماهای فارسی RS-232، RS-422 و RS-485، به‌همراه بخش‌های CAN و Modbus.

برای فهرست کامل دسته‌های Application Notes و محتوای هر دسته به [نمایه Application Notes](./Application-Notes/README.md) مراجعه کنید. مقاله [AN-1264 — Precision Signal Conditioning](./Application-Notes/Analog/Precision-Signal-Conditioning/README.md) نیز در بخش Analog همراه با نسخه اصلی PDF، ترجمه فارسی PDF و تصاویر راهنما در دسترس است.

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Status-Strip.svg" width="100%" alt="MES Technical Library"></p>

## استاندارد مستندسازی و مشارکت

- [راهنمای مشارکت](./CONTRIBUTING.md): ساختار پوشه‌ها، نام‌گذاری و شیوه افزودن منابع.
- [استاندارد فراداده اسناد](./DOCUMENT-METADATA-STANDARD.md): اطلاعات هویتی و فنی اسناد، شامل MES ID، سازنده، شماره سند، نسخه، لینک منبع، وضعیت ترجمه و حقوق نشر.
- [یادداشت‌های مجوز](./LICENSE-NOTES.md) و [مجوز مخزن](./LICENSE): اطلاعات مربوط به مجوز و ملاحظات بازتوزیع.

هنگام افزودن هر منبع، تا حد امکان عنوان اصلی، نام سازنده یا ناشر، شماره سند، Revision/Version، تاریخ انتشار، زبان، لینک رسمی و وضعیت حقوق نشر را ثبت کنید. نسخه اصلی و ترجمه یا بازنویسی MES باید به‌روشنی از یکدیگر متمایز باشند. رایگان‌بودن دسترسی به یک سند لزوماً به معنای مجازبودن بازنشر آن نیست.

## وضعیت محتوا

ساختار پوشه‌ها ممکن است پیش از تکمیل محتوای آموزشی ایجاد شده باشد. برای تشخیص وضعیت واقعی هر مجموعه، فایل‌ها و README همان مسیر را بررسی کنید؛ پوشه‌های خالی یا دارای فایل `.gitkeep` محل آماده‌سازی برای توسعه آینده هستند.

## ارتباط و پیشنهاد

برای پیشنهاد منبع، گزارش خطا یا درخواست اصلاح از [Issues مخزن](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/issues) استفاده کنید.

</div>

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Section Divider"></p>

<div dir="ltr" align="left">

# MES Technical Library

The **MEMAR ELECTRONIC SANAT (MES) Technical Library** is a structured repository for collecting, organizing, and presenting engineering resources related to electronics and embedded-system design. It brings together manufacturer application notes, technical guides, datasheets, reference designs, articles, Persian translations, and documentation templates.

The library is intended to provide organized access to reliable technical references and support the study, design, analysis, and development of electronic circuits. Each major subject is maintained in its own directory, with a dedicated README serving as the entry point to its collections.

## Repository Structure

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES Technical Library Structure"></p>

| Section | Purpose and scope |
|---|---|
| [Application-Notes](./Application-Notes/README.md) | Manufacturer application notes, circuit-design guides, engineering references, and Persian translations; organized into 17 topic categories |
| [Technical-Guides](./Technical-Guides/README.md) | In-depth guides for PCB design, power electronics, serial communication, and USB Type-C |
| [Datasheets](./Datasheets/) | Component datasheets, electrical characteristics, and technical specifications |
| [Reference-Designs](./Reference-Designs/) | Reference circuits, schematics, and implementation examples |
| [Articles](./Articles/) | Engineering articles, technical notes, and analytical material |
| [Translations-FA](./Translations-FA/) | Organization of Persian translations of technical resources |
| [Templates](./Templates/) | Reusable templates for consistent technical documentation |
| [Index](./Index/) | Supporting indexes and catalogs for resource discovery |
| [Images](./Images/) | Documentation images and repository visual assets, including [GitHub Assets](./Images/GitHub-Assets/) |

## Technical Guides

The [Technical-Guides](./Technical-Guides/README.md) section is intended for focused technical guides and broader learning resources. The current serial-communication collection includes a documented RS-232/RS-422/RS-485 guide and introductory CAN and Modbus directories:

| Directory | Scope |
|---|---|
| [PCB-Design](./Technical-Guides/PCB-Design/) | PCB design principles, layout, routing, and manufacturing considerations |
| [Power-Electronics](./Technical-Guides/Power-Electronics/) | Power converters, power stages, control, and power-electronics design |
| [Serial-Communication](./Technical-Guides/Serial-Communication/README.md) | Serial interfaces and standards, including RS-232/RS-422/RS-485, CAN, and Modbus |
| [USB-Type-C](./Technical-Guides/USB-Type-C/) | USB Type-C connectivity, power delivery, and related capabilities |

Consult each directory's README for its detailed contents and current status. The existence of a directory does not necessarily mean its documentation is complete.

## Featured Collections

- **Analog circuits and signal conditioning:** Analog Engineer's Pocket Reference, the Op-Amp Comparison Guide with PDF and visual references, Ripple, Noise, and Distortion, and AN-1264 on precision signal conditioning for high-resolution industrial applications.
- **Capacitors:** Failure modes, ESR/ESL, ripple current, the bathtub curve, and reliability.
- **TVS protection:** A guide to TVS protection in automotive applications.
- **Power management:** 20 Power Tips and an LDO versus switching-regulator comparison.
- **Varistors:** Varistor/MOV selection and application guidance.
- **Serial communication:** MES Persian guides to RS-232, RS-422, and RS-485, with introductory CAN and Modbus sections.

For the complete Application Notes category list and the contents of each topic, see the [Application Notes index](./Application-Notes/README.md). The [AN-1264 — Precision Signal Conditioning](./Application-Notes/Analog/Precision-Signal-Conditioning/README.md) collection is available under Analog with its original PDF, MES Persian PDF translation, and supporting graphics.

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Status-Strip.svg" width="100%" alt="MES Technical Library"></p>

## Documentation Standards and Contributions

- [Contribution Guide](./CONTRIBUTING.md): directory structure, naming conventions, and procedures for adding resources.
- [Document Metadata Standard](./DOCUMENT-METADATA-STANDARD.md): document identity and technical metadata, including MES ID, manufacturer, document number, version, source URL, translation status, and copyright status.
- [License Notes](./LICENSE-NOTES.md) and [Repository License](./LICENSE): licensing information and redistribution considerations.

When adding a resource, record its original title, manufacturer or publisher, document number, revision/version, publication date, language, official source URL, and copyright status whenever available. Clearly distinguish original publications from MES translations or adaptations. Free access to a document does not automatically grant redistribution rights.

## Content Status

Directories may be created before their educational content is complete. Check the files and README in each path to determine its actual status. Empty directories or directories containing only a `.gitkeep` file are placeholders for future development.

## Contact and Suggestions

Use the repository [Issues](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/issues) to suggest references, report errors, or request corrections.

</div>

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Thank-You-Footer.svg" width="100%" alt="Thank you for visiting MES"></p>

<div align="center">

**معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

[GitHub](https://github.com/MEMAR-ELECTRONIC-SANAT) · [Telegram](https://t.me/Memar_Electronic) · [Instagram](https://www.instagram.com/Memar.Electronic) · [Email](mailto:Memari.h@gmail.com)

</div>
<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="160" alt="MES Animated Logo"></p>
