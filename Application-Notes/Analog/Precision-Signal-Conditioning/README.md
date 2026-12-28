<div align="center">

<img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Hero-Banner.svg" alt="MES Technical Library — Precision Signal Conditioning" width="100%">

# پردازش دقیق سیگنال | Precision Signal Conditioning

**آماده‌سازی سیگنال‌های اندازه‌گیری برای کاربردهای صنعتی با رزولوشن بالا**

[فارسی](#فارسی) · [English](#english) · [الکترونیک آنالوگ](../README.md) · [کتابخانه فنی MES](../../../README.md)

</div>

---

<div align="center">

<img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" alt="MES divider" width="100%">

</div>

<a id="فارسی"></a>

## فارسی

این پوشه به مقاله فنی **AN-1264 — Precision Signal Conditioning for High Resolution Industrial Applications** اختصاص دارد. موضوع مقاله، طراحی و بررسی یک زنجیره آنالوگ دقیق برای آماده‌سازی سیگنال‌های اندازه‌گیری پیش از تبدیل آن‌ها به داده دیجیتال است.

### درباره مقاله

در سیستم‌های اندازه‌گیری صنعتی با رزولوشن بالا، تنها استفاده از یک ADC با تعداد بیت زیاد تضمین‌کننده دقت واقعی نیست. دامنه سیگنال ورودی، نویز، خطاهای تقویت و فیلتر، تطبیق طبقات آنالوگ و نحوه راه‌اندازی ورودی ADC همگی بر عملکرد نهایی اثر می‌گذارند.

این Application Note ساختار یک سامانه Signal Conditioning را بررسی می‌کند و نشان می‌دهد چگونه انتخاب و ترکیب بلوک‌های آنالوگ می‌تواند به دریافت سیگنال‌های کوچک با دقت مناسب کمک کند.

### موضوعات فنی

- طراحی **Analog Signal Conditioning** برای سیستم‌های صنعتی دقیق
- تقویت سیگنال‌های کم‌دامنه و بررسی ملاحظات نویز
- نقش تقویت‌کننده ابزار دقیق (**Instrumentation Amplifier**)
- فیلترکردن سیگنال و آماده‌سازی آن برای ADC
- درایو و تطبیق مناسب با ورودی مبدل آنالوگ به دیجیتال (**ADC**)
- بررسی شاخص‌هایی مانند **CMRR**، **RSS** و **ENOB**
- ارزیابی عملکرد سیستم و ملاحظات اندازه‌گیری در محیط صنعتی

### اسناد و فایل‌های این مجموعه

| فایل | توضیحات |
|---|---|
| [AN_1264_Precision_Signal_Conditioning_for_High_Resolution_Industrial.pdf](./AN_1264_Precision_Signal_Conditioning_for_High_Resolution_Industrial.pdf) | مقاله اصلی انگلیسی |
| [MES-AN1264-FA.pdf](./MES-AN1264-FA.pdf) | ترجمه فارسی فنی MES در قالب PDF، همراه با تصاویر و نمودارهای اصلی |

فایل‌های زیر هم‌اکنون در همین پوشه مخزن موجود و قابل دریافت‌اند:


### تصاویر و منابع تصویری موجود

- [Info FA.jpg](./Info%20FA.jpg) — معرفی فارسی مقاله.
- [Info EN.jpg](./Info%20EN.jpg) — معرفی انگلیسی مقاله.
- [Precision Signal Conditioning Poster.jpg](./Precision%20Signal%20Conditioning%20Poster.jpg) — پوستر آموزشی پردازش دقیق سیگنال.
- [Precision Signal Conditioning for Industry.jpg](./Precision%20Signal%20Conditioning%20for%20Industry.jpg) — تصویر معرفی کاربرد صنعتی.
- [Ref MES-AN1264-FA.jpg](./Ref%20MES-AN1264-FA.jpg) — تصویر مرجع ترجمه فارسی.
- [Table of MES-AN1264-FA.jpg](./Table%20of%20MES-AN1264-FA.jpg) — فهرست مطالب ترجمه فارسی.

<p align="center"><a href="./Precision%20Signal%20Conditioning%20Poster.jpg"><img src="./Precision%20Signal%20Conditioning%20Poster.jpg" width="78%" alt="پوستر پردازش دقیق سیگنال در کاربردهای صنعتی"></a></p>
<p align="center"><a href="./Info%20FA.jpg"><img src="./Info%20FA.jpg" width="78%" alt="معرفی فارسی AN-1264"></a></p>

### منبع و حقوق نشر

- **شماره سند:** AN-1264
- **عنوان اصلی:** Precision Signal Conditioning for High Resolution Industrial Applications
- **منبع:** Analog Devices
- **نوع محتوا:** Application Note / یادداشت کاربردی مهندسی
- حقوق مقاله اصلی و تصاویر آن متعلق به ناشر مربوطه است. این صفحه با هدف معرفی و دسترسی سازمان‌یافته به منابع فنی تهیه شده است. هنگام بازنشر، حقوق و شرایط استفاده ناشر اصلی رعایت شود.

---

<a id="english"></a>

## English

This directory is dedicated to **AN-1264 — Precision Signal Conditioning for High Resolution Industrial Applications**. The application note focuses on designing and evaluating a precision analog signal chain for conditioning measurement signals before digitization.

### About the Application Note

In high-resolution industrial measurement systems, selecting a high-bit-count ADC alone does not guarantee effective system accuracy. Input signal amplitude, noise, amplifier and filter errors, analog-stage interfacing, and ADC input drive requirements all influence overall performance.

This application note explores an analog signal-conditioning architecture and explains how carefully selected and interconnected analog blocks can help acquire low-level signals with suitable accuracy.

### Technical Topics

- **Analog Signal Conditioning** for precision industrial measurement
- Amplification of low-level signals and noise considerations
- The role of an **Instrumentation Amplifier**
- Signal filtering and preparation for ADC conversion
- Proper drive and interfacing of an **Analog-to-Digital Converter (ADC)**
- Performance metrics including **CMRR**, **RSS**, and **ENOB**
- System evaluation and measurement considerations in industrial environments

### Documents in This Collection

| File | Description |
|---|---|
| [AN_1264_Precision_Signal_Conditioning_for_High_Resolution_Industrial.pdf](./AN_1264_Precision_Signal_Conditioning_for_High_Resolution_Industrial.pdf) | Original English application note |
| [MES-AN1264-FA.pdf](./MES-AN1264-FA.pdf) | MES Persian technical translation in PDF format, including original figures and diagrams |

The following files are currently available in this repository directory:


### Available Supporting Images

- [Info FA.jpg](./Info%20FA.jpg) — Persian introduction graphic.
- [Info EN.jpg](./Info%20EN.jpg) — English introduction graphic.
- [Precision Signal Conditioning Poster.jpg](./Precision%20Signal%20Conditioning%20Poster.jpg) — educational poster.
- [Precision Signal Conditioning for Industry.jpg](./Precision%20Signal%20Conditioning%20for%20Industry.jpg) — industrial application overview.
- [Ref MES-AN1264-FA.jpg](./Ref%20MES-AN1264-FA.jpg) — Persian translation reference image.
- [Table of MES-AN1264-FA.jpg](./Table%20of%20MES-AN1264-FA.jpg) — Persian table of contents.

<p align="center"><a href="./Precision%20Signal%20Conditioning%20Poster.jpg"><img src="./Precision%20Signal%20Conditioning%20Poster.jpg" width="78%" alt="Precision signal conditioning poster for industrial applications"></a></p>
<p align="center"><a href="./Info%20EN.jpg"><img src="./Info%20EN.jpg" width="78%" alt="AN-1264 English introduction"></a></p>

### Source and Copyright

- **Document number:** AN-1264
- **Original title:** Precision Signal Conditioning for High Resolution Industrial Applications
- **Source:** Analog Devices
- **Document type:** Application Note
- Copyright in the original document and figures belongs to their respective publisher. This page is intended to organize and reference technical resources. The original publisher's copyright and usage terms should be respected when redistributing materials.

---

<div align="center">

<img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" alt="MES divider" width="100%">

</div>

## تصاویر و دیاگرام‌های راهنما

<div align="center">

<img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Section-Header.svg" alt="MES section header" width="100%">

</div>

## تهیه و تدوین

<div align="center">

**معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)**  
همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

[GitHub Organization](https://github.com/MEMAR-ELECTRONIC-SANAT) · [Telegram](https://t.me/Memar_Electronic) · [Instagram](https://www.instagram.com/Memar.Electronic) · [Email](mailto:Memari.h@gmail.com)

<img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" alt="MES Animated Logo" width="220">

</div>
