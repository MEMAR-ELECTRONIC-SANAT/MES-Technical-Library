<!-- MES | Application Notes Index -->
<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Hero-Banner.svg" width="100%" alt="MES — Memar Electronic Sanat"></p>
<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Section Divider"></p>

<div dir="rtl" align="right">

# کتابخانه فنی MES | MES Technical Library

**کتابخانه فنی معمار الکترونیک صنعت (MES)** مجموعه‌ای ساختارمند از Application Noteها، راهنماهای فنی، دیتاشیت‌ها، طرح‌های مرجع، مقالات و ترجمه‌های فارسی در حوزه الکترونیک و طراحی سیستم‌های嵌ه‌شده است.

این نمایه بر اساس نام پوشه‌ها و فایل‌های موجود در مخزن تنظیم شده است. وضعیت هر شاخه باید با محتوای واقعی آن سنجیده شود؛ پوشه‌های خالی یا دارای فایل `.gitkeep` صرفاً برای توسعه آینده آماده شده‌اند.

## ساختار اصلی مخزن

| بخش | کاربرد |
|---|---|
| [Application-Notes](./Application-Notes/) | یادداشت‌های کاربردی سازندگان و راهنماهای طراحی مدار |
| [Technical-Guides](./Technical-Guides/README.md) | راهنماهای تخصصی طراحی PCB، الکترونیک قدرت، ارتباطات سریال و USB Type-C |
| [Datasheets](./Datasheets/) | دیتاشیت‌ها و مشخصات قطعات |
| [Reference-Designs](./Reference-Designs/) | طرح‌ها و مدارهای مرجع |
| [Articles](./Articles/) | مقالات و مطالب فنی |
| [Translations-FA](./Translations-FA/) | ترجمه‌های فارسی |
| [Templates](./Templates/) | قالب‌ها و الگوهای مستندسازی |
| [Index](./Index/) | نمایه‌ها و فهرست‌های کمکی |
| [Images](./Images/) | تصاویر و دارایی‌های گرافیکی مخزن |

راهنمای مشارکت و استاندارد ثبت مشخصات اسناد نیز در فایل‌های [CONTRIBUTING.md](./CONTRIBUTING.md) و [DOCUMENT-METADATA-STANDARD.md](./DOCUMENT-METADATA-STANDARD.md) ارائه شده است.

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Status-Strip.svg" width="100%" alt="MES Technical Library — Application Notes"></p>

## فهرست دسته‌بندی‌ها

| ردیف | دسته | موضوعات اصلی | وضعیت |
|:---:|---|---|:---:|
| ۱ | [Analog](./Analog/README.md) | طراحی و تحلیل مدارهای آنالوگ، تقویت‌کننده، فیلتر، مرجع ولتاژ و اندازه‌گیری | دارای مستندات |
| ۲ | [CAP — Capacitors](./CAP/README.md) | پارامترهای خازن، ESR/ESL، جریان ریپل، تلفات، خرابی و قابلیت اطمینان | دارای مستندات |
| ۳ | [Diode](./Diode/) | دیودهای نیمه‌هادی، یکسوسازی و سوئیچینگ | ساختار اولیه |
| ۴ | [Diode-TVS](./Diode-TVS/README.md) | مهار اضافه‌ولتاژ گذرا، حفاظت ESD و حفاظت خودرویی با TVS | دارای مستندات |
| ۵ | [Diode-Zener](./Diode-Zener/) | دیود زنر، مرجع و تثبیت ولتاژ | ساختار اولیه |
| ۶ | [IGBT](./IGBT/) | سوئیچینگ توان، درایو گیت و طراحی حرارتی | ساختار اولیه |
| ۷ | [MOSFET](./MOSFET/) | انتخاب MOSFET، مشخصه‌های سوئیچینگ، درایو گیت و تلفات | ساختار اولیه |
| ۸ | [Microcontrollers](./Microcontrollers/) | معماری MCU، سخت‌افزار، تغذیه، کلاک و رابط‌های ارتباطی | ساختار اولیه |
| ۹ | [Motor](./Motor/) | انواع موتورهای الکتریکی، مشخصه‌ها و انتخاب موتور | ساختار اولیه |
| ۱۰ | [Motor-Driver](./Motor-Driver/) | درایور موتور، پل H، کنترل سرعت و حفاظت طبقه قدرت | ساختار اولیه |
| ۱۱ | [Power-Management](./Power-Management/README.md) | طراحی منبع تغذیه، مدیریت توان، مقایسه LDO و رگولاتور سوئیچینگ، نکات طراحی و عیب‌یابی | دارای اسناد و ترجمه فارسی |
| ۱۲ | [Protection](./Protection/) | حفاظت اضافه‌ولتاژ، اضافه‌جریان، ESD و حفاظت ورودی/خروجی | ساختار اولیه |
| ۱۳ | [Sensors](./Sensors/) | حسگرها، اصول عملکرد، Signal Conditioning و مدارهای واسط | ساختار اولیه |
| ۱۴ | [Servo-Motor](./Servo-Motor/) | سرووموتور، فیدبک موقعیت و کنترل حرکت | ساختار اولیه |
| ۱۵ | [Stepper-Motor](./Stepper-Motor/) | موتور پله‌ای، Microstepping، درایور و کنترل حرکت | ساختار اولیه |
| ۱۶ | [Transistor](./Transistor/) | BJT، بایاس، تقویت، سوئیچینگ و انتخاب قطعه | ساختار اولیه |
| ۱۷ | [Varistor-VDR](./Varistor-VDR/README.md) | وریستور MOV، حفاظت گذرا و پارامترهای طراحی حفاظتی | دارای مستندات |

## مجموعه‌های دارای مستندات

### ۱. مدارهای آنالوگ | Analog

**مجموعه:** [Analog Engineer's Pocket Reference](./Analog/Analog%20Engineer's%20Pocket%20Reference/README.md) از Texas Instruments (TI)

محتویات موجود:
- نسخه اصلی انگلیسی PDF.
- ترجمه فارسی MES در چهار بخش PDF.
- تصاویر جلد نسخه اصلی و چهار بخش ترجمه.
- تصاویر فهرست مطالب و صفحه معرفی مجموعه.

### ۲. خازن‌ها | CAP

**صفحه مجموعه:** [CAP — Capacitors](./CAP/README.md)

محتویات موجود:
- راهنمای **Capacitor Failure Modes** به زبان فارسی و انگلیسی.
- مستند **Equivalent Series Resistance & Equivalent Series Inductance** درباره ESR و ESL.
- راهنمای فارسی **MES-BATHTUB-FA.pdf** درباره منحنی وان و قابلیت اطمینان خازن‌ها.
- اینفوگرافیک حالت‌های خرابی خازن، جریان ریپل و تصاویر منحنی وان.
- تصاویر معرفی، فهرست مطالب، جدول‌ها و مطالب آموزشی تکمیلی.

### ۳. حفاظت با دیود TVS | Diode-TVS

**صفحه دسته‌بندی:** [Diode-TVS](./Diode-TVS/README.md)

مجموعه مستند موجود:
- [Protection of Automotive Application — حفاظت خودرویی با یک TVS نامتقارن](./Diode-TVS/Protection%20of%20Automotive%20Application/README.md)
- مقاله اصلی انگلیسی **Protection_of_Automotive_Application_by_a_Single_Asymmetric_TVS.pdf**.
- سند فارسی **TVS-ASYM-FA V1_1.pdf**.
- تصاویر معرفی فارسی و انگلیسی، فهرست مطالب و تصویر آموزشی حفاظت خودرویی.

این مجموعه به کاربرد TVS نامتقارن در حفاظت مدارهای خودرویی می‌پردازد. انتخاب قطعه باید با توجه به پروفایل گذرا، ولتاژ کاری، جریان/انرژی ضربه و ولتاژ محدودسازی (Clamping Voltage, Vc) انجام شود.

### ۴. مدیریت توان | Power-Management

**صفحه دسته‌بندی:** [Power-Management](./Power-Management/README.md)

**مجموعه‌های موجود:**
- [20 Power Tips](./Power-Management/20%20Power%20Tips/README.md)
- [LDO vs. Switching Regulator](./Power-Management/LDO%20vs.%20Switching%20Regulator/README.md)

محتویات مدیریت توان:
- مقاله اصلی انگلیسی **20 Power Tips** و ترجمه فارسی MES با شناسه **MES-PWR20-FA**.
- سند اصلی **LDO vs. Switching Regulator** و ترجمه فارسی MES با نام **MES-LDOSW-FA.pdf**.
- تصاویر معرفی، چکیده، فهرست مطالب و مقایسه رگولاتورهای خطی و سوئیچینگ.

### ۵. وریستورها | Varistor-VDR

**صفحه مجموعه:** [Varistor-VDR](./Varistor-VDR/README.md)

محتویات موجود:
- راهنمای فارسی **MES-Varistor-Guide-FA v1_4.pdf**.
- توضیح ساختار MOV، منحنی V–I و پارامترهای MCOV، ولتاژ محدودسازی، جریان ضربه‌ای و انرژی.
- تصاویر جلد و اینفوگرافیک‌های آموزشی.
- READMEهای فارسی، انگلیسی و چینی و فایل‌های گرافیکی SVG اختصاصی MES.

## راهنماهای فنی | Technical Guides

**صفحه نمایه:** [Technical-Guides](./Technical-Guides/README.md)

این بخش چهار حوزه اصلی دارد:

| شاخه | توضیح | وضعیت |
|---|---|---|
| [PCB-Design](./Technical-Guides/PCB-Design/) | طراحی و ساخت برد مدار چاپی | پوشه اولیه؛ مستندات هنوز افزوده نشده |
| [Power-Electronics](./Technical-Guides/Power-Electronics/) | طراحی مبدل‌ها و مدارهای الکترونیک قدرت | پوشه اولیه؛ مستندات هنوز افزوده نشده |
| [Serial-Communication](./Technical-Guides/Serial-Communication/README.md) | رابط‌ها و پروتکل‌های ارتباط سریال | دارای سه زیرمجموعه موضوعی |
| [USB-Type-C](./Technical-Guides/USB-Type-C/) | رابط USB Type-C و فناوری‌های وابسته | پوشه اولیه؛ مستندات هنوز افزوده نشده |

### ارتباطات سریال

- [RS-232 / RS-422 / RS-485](./Technical-Guides/Serial-Communication/RS-232-RS-422-RS-485/README.md): سه راهنمای فارسی MES، یک مرجع الکترونیکی انگلیسی و تصاویر آموزشی.
- [CAN](./Technical-Guides/Serial-Communication/CAN/README.md): پوشه معرفی گذرگاه CAN؛ منابع تکمیلی در انتظار افزودن.
- [Modbus](./Technical-Guides/Serial-Communication/Modbus/README.md): پوشه معرفی Modbus RTU و Modbus TCP؛ منابع تکمیلی در انتظار افزودن.

## اصول نگهداری و ثبت اسناد

- هر موضوع فنی در پوشه مستقل خود نگهداری می‌شود.
- README اختصاصی مجموعه، دامنه موضوع، فایل‌های موجود و منابع را معرفی می‌کند.
- در صورت دسترس بودن، نام سازنده/ناشر، شماره سند، Revision/Version، تاریخ و لینک منبع اصلی ثبت شود.
- نسخه اصلی و ترجمه MES باید از یکدیگر تفکیک و به هم ارجاع داده شوند.
- حقوق نشر و شرایط بازتوزیع هر سند جداگانه بررسی شود؛ دسترسی رایگان به فایل به‌تنهایی مجوز بازنشر نیست.
- پس از افزودن سند یا ترجمه، این نمایه و وضعیت دسته مربوطه به‌روزرسانی شود.

## مشارکت و پیشنهاد منبع

برای معرفی Application Note، افزودن منبع معتبر، اصلاح مشخصات یا گزارش اشکال ترجمه، از [Issues مخزن](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/issues) استفاده کنید. عنوان، ناشر/سازنده، شماره یا Revision و لینک رسمی منبع را در پیشنهاد درج کنید.

</div>

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Section Divider"></p>

<div dir="ltr" align="left">

# MES Technical Library

The **MEMAR ELECTRONIC SANAT (MES) Technical Library** is a structured collection of manufacturer application notes, technical guides, datasheets, reference designs, articles, and Persian translations covering electronics and embedded-system design.

This index reflects the directory and file names currently present in the repository. Each section's status should be assessed from its actual contents; empty directories or directories containing only a `.gitkeep` file are reserved for future material.

## Repository Structure

| Section | Purpose |
|---|---|
| [Application-Notes](./Application-Notes/) | Manufacturer application notes and circuit-design guides |
| [Technical-Guides](./Technical-Guides/README.md) | PCB design, power electronics, serial communication, and USB Type-C guides |
| [Datasheets](./Datasheets/) | Component datasheets and specifications |
| [Reference-Designs](./Reference-Designs/) | Reference circuits and designs |
| [Articles](./Articles/) | Technical articles and engineering notes |
| [Translations-FA](./Translations-FA/) | Persian translations |
| [Templates](./Templates/) | Documentation templates |
| [Index](./Index/) | Supporting indexes and catalogs |
| [Images](./Images/) | Repository images and visual assets |

Contribution guidance and the document metadata convention are described in [CONTRIBUTING.md](./CONTRIBUTING.md) and [DOCUMENT-METADATA-STANDARD.md](./DOCUMENT-METADATA-STANDARD.md).

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Status-Strip.svg" width="100%" alt="MES Technical Library — Application Notes"></p>

## Category Index

| No. | Category | Scope | Status |
|:---:|---|---|:---:|
| 1 | [Analog](./Analog/README.md) | Analog circuit design and analysis, amplifiers, filters, voltage references, and measurement | Documented |
| 2 | [CAP — Capacitors](./CAP/README.md) | Capacitor parameters, ESR/ESL, ripple current, losses, failure modes, and reliability | Documented |
| 3 | [Diode](./Diode/) | Semiconductor diodes, rectification, and switching | Initial structure |
| 4 | [Diode-TVS](./Diode-TVS/README.md) | Transient-voltage suppression, ESD, and automotive TVS protection | Documented |
| 5 | [Diode-Zener](./Diode-Zener/) | Zener diodes, voltage references, and regulation | Initial structure |
| 6 | [IGBT](./IGBT/) | Power switching, gate driving, and thermal design | Initial structure |
| 7 | [MOSFET](./MOSFET/) | MOSFET selection, switching characteristics, gate driving, and losses | Initial structure |
| 8 | [Microcontrollers](./Microcontrollers/) | MCU architecture, hardware, power, clocking, and communication interfaces | Initial structure |
| 9 | [Motor](./Motor/) | Electric motor types, characteristics, and selection | Initial structure |
| 10 | [Motor-Driver](./Motor-Driver/) | Motor drivers, H-bridges, speed control, and power-stage protection | Initial structure |
| 11 | [Power-Management](./Power-Management/README.md) | Power-supply design, power management, LDO vs. switching-regulator comparison, design tips, and troubleshooting | Documents and Persian translations available |
| 12 | [Protection](./Protection/) | Overvoltage, overcurrent, ESD, and I/O protection | Initial structure |
| 13 | [Sensors](./Sensors/) | Sensors, operating principles, signal conditioning, and interface circuits | Initial structure |
| 14 | [Servo-Motor](./Servo-Motor/) | Servo motors, position feedback, and motion control | Initial structure |
| 15 | [Stepper-Motor](./Stepper-Motor/) | Stepper motors, microstepping, drivers, and motion control | Initial structure |
| 16 | [Transistor](./Transistor/) | BJTs, biasing, amplification, switching, and component selection | Initial structure |
| 17 | [Varistor-VDR](./Varistor-VDR/README.md) | MOV varistors, transient protection, and protection-design parameters | Documented |

## Documented Collections

### 1. Analog Circuits | Analog

**Collection:** [Analog Engineer's Pocket Reference](./Analog/Analog%20Engineer's%20Pocket%20Reference/README.md), published by Texas Instruments (TI).

Available files:
- Original English PDF.
- MES Persian translation in four PDF parts.
- Cover images for the original reference and translated parts.
- Table-of-contents images and collection introduction.

### 2. Capacitors | CAP

**Collection page:** [CAP — Capacitors](./CAP/README.md)

Available files:
- **Capacitor Failure Modes** guide in Persian and English.
- **Equivalent Series Resistance & Equivalent Series Inductance** reference on ESR and ESL.
- Persian **MES-BATHTUB-FA.pdf** guide to the bathtub curve and capacitor reliability.
- Failure-mode, ripple-current, and bathtub-curve infographics.
- Introduction, contents, tables, and additional educational material.

### 3. TVS Diode Protection | Diode-TVS

**Category page:** [Diode-TVS](./Diode-TVS/README.md)

Documented collection:
- [Protection of Automotive Application — Protection using a Single Asymmetric TVS](./Diode-TVS/Protection%20of%20Automotive%20Application/README.md)
- Original **Protection_of_Automotive_Application_by_a_Single_Asymmetric_TVS.pdf**.
- Persian **TVS-ASYM-FA V1_1.pdf**.
- Persian and English introduction graphics, table-of-contents images, and automotive TVS protection illustration.

The collection discusses asymmetric TVS protection in automotive applications. Device selection should consider the transient profile, operating voltage, surge current/energy, and clamping voltage (Vc).

### 4. Power Management | Power-Management

**Category page:** [Power-Management](./Power-Management/README.md)

**Available collection:** [20 Power Tips](./Power-Management/20%20Power%20Tips/README.md)

Available files:
- Original English **20 Power Tips** article.
- MES Persian translation, collection ID **MES-PWR20-FA**.
- Persian and English introduction, abstract, table-of-contents, and tips-overview images.

### 5. Varistors | Varistor-VDR

**Collection page:** [Varistor-VDR](./Varistor-VDR/README.md)

Available files:
- Persian **MES-Varistor-Guide-FA v1_4.pdf**.
- MOV construction, V–I curve, and key parameters: MCOV, clamping voltage, surge current, and energy rating.
- Cover image and educational infographics.
- Persian, English, and Chinese README files and MES-branded SVG assets.

## Technical Guides

**Index:** [Technical-Guides](./Technical-Guides/README.md)

This section currently contains four main topic directories:

| Directory | Scope | Status |
|---|---|---|
| [PCB-Design](./Technical-Guides/PCB-Design/) | Printed circuit board design and fabrication | Initial directory; documentation not yet added |
| [Power-Electronics](./Technical-Guides/Power-Electronics/) | Power converters and power-electronic circuits | Initial directory; documentation not yet added |
| [Serial-Communication](./Technical-Guides/Serial-Communication/README.md) | Serial communication interfaces and protocols | Three topic directories available |
| [USB-Type-C](./Technical-Guides/USB-Type-C/) | USB Type-C interface and related technologies | Initial directory; documentation not yet added |

### Serial Communication

- [RS-232 / RS-422 / RS-485](./Technical-Guides/Serial-Communication/RS-232-RS-422-RS-485/README.md): Three Persian MES guide parts, one English reference ebook, and educational images.
- [CAN](./Technical-Guides/Serial-Communication/CAN/README.md): CAN bus introductory directory; further resources are pending.
- [Modbus](./Technical-Guides/Serial-Communication/Modbus/README.md): Modbus RTU and Modbus TCP introductory directory; further resources are pending.

## Document Maintenance

- Keep each technical subject in its own directory.
- Each collection README should describe its scope, available files, and source references.
- Record manufacturer/publisher, document number, revision/version, date, and original source link when available.
- Clearly distinguish original publications from MES translations and cross-link related editions.
- Check copyright and redistribution conditions for each document; free access alone does not grant redistribution rights.
- Update this index and the category status whenever a document or translation is added.

## Contributions and Source Suggestions

Use the repository [Issues](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/issues) to suggest an application note, submit a reliable reference, correct document metadata, or report a translation issue. Include the document title, publisher/manufacturer, document number or revision, and official source link.

</div>

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="300" alt="Memar Electronic Sanat — MES"></p>

<p align="center"><b>معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)</b><br>
همراه شما در مسیر طراحی و ساخت مدارهای مطمئن</p>

<p align="center">
<a href="https://github.com/MEMAR-ELECTRONIC-SANAT">GitHub</a> ·
<a href="https://t.me/Memar_Electronic">Telegram</a> ·
<a href="https://www.instagram.com/Memar.Electronic">Instagram</a> ·
<a href="mailto:Memari.h@gmail.com">Email</a>
</p>
