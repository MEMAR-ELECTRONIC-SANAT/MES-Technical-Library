<div align="center">

<img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Hero-Banner.svg" alt="MES Technical Library — Op-Amp Comparison Guide" width="100%">

# راهنمای مقایسه تقویت‌کننده‌های عملیاتی | Op-Amp Comparison Guide

**مرجع مقایسه و انتخاب تقویت‌کننده‌های عملیاتی برای طراحی مدارهای آنالوگ**

[فارسی](#فارسی) · [English](#english) · [الکترونیک آنالوگ](../README.md) · [کتابخانه فنی MES](../../../README.md)

</div>

---

<div align="center">

<img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" alt="MES divider" width="100%">

</div>

<a id="فارسی"></a>

## فارسی

این پوشه به **راهنمای مقایسه تقویت‌کننده‌های عملیاتی (Operational Amplifiers / Op-Amps)** اختصاص دارد و با هدف کمک به مهندسان و طراحان مدارهای آنالوگ برای بررسی مشخصات فنی، شناخت تفاوت خانواده‌ها و انتخاب قطعه مناسب در کاربردهای گوناگون تهیه شده است.

### هدف و دامنه راهنما

انتخاب Op-Amp مناسب تنها بر اساس پهنای باند یا ولتاژ تغذیه انجام نمی‌شود. پارامترهایی مانند ولتاژ آفست ورودی، جریان بایاس، نویز، بهره پهنای باند، نرخ تغییر خروجی، محدوده مد مشترک ورودی، توانایی درایو بار، مصرف توان و پایداری در مدار واقعی نیز باید در نظر گرفته شوند.

این راهنما می‌تواند برای مقایسه قطعات عمومی، دقیق، کم‌نویز، کم‌مصرف، سریع و مناسب ورودی/خروجی Rail-to-Rail مورد استفاده قرار گیرد. مقادیر مشخصات باید با دیتاشیت رسمی سازنده و شرایط آزمون آن تطبیق داده شوند.

### معیارهای فنی مقایسه

- **Input Offset Voltage (Vos):** خطای آفست ورودی و اثر آن بر دقت DC
- **Input Bias / Offset Current:** جریان‌های ورودی و اثر آن‌ها بر مقاومت‌های منبع
- **Input Voltage Noise / Current Noise:** نویز ورودی و ملاحظات منابع با امپدانس بالا
- **Gain-Bandwidth Product (GBW):** پهنای باند در حلقه‌بسته و محدودیت پاسخ فرکانسی
- **Slew Rate:** محدودیت تغییر سریع خروجی و اعوجاج سیگنال‌های دینامیکی
- **Input Common-Mode Range:** محدوده ولتاژ قابل قبول ورودی
- **Output Swing & Load Drive:** دامنه خروجی و توانایی راه‌اندازی بار
- **Supply Voltage & Quiescent Current:** محدوده تغذیه و مصرف توان
- **Stability / Capacitive Load:** پایداری حلقه و رفتار در برابر بارهای خازنی
- **Package, Temperature Range & Availability:** بسته‌بندی، محدوده دمای کاری و وضعیت تأمین

### اسناد و فایل‌های این مجموعه

فایل‌های مقایسه، جدول مشخصات، دیتاشیت‌ها، تصاویر راهنما و مدارهای نمونه مرتبط با این موضوع در همین پوشه نگهداری خواهند شد. پس از افزودن هر سند، لینک مستقیم آن در این بخش درج می‌شود.

| نوع منبع | توضیحات |
|---|---|
| جدول مقایسه Op-Amp | مقایسه پارامترهای کلیدی قطعات منتخب؛ در صورت افزودن فایل، لینک آن در این جدول درج می‌شود |
| دیتاشیت سازندگان | مرجع نهایی برای حدود مجاز، شرایط آزمون و مشخصات تضمین‌شده |
| مدارهای کاربردی | نمونه‌های تقویت، فیلتر، بافر و مدارهای اندازه‌گیری، در صورت موجود بودن |

### نکات مهم در انتخاب قطعه

- مشخصات را در شرایط کاری مورد نیاز، از جمله دما، ولتاژ تغذیه و بهره حلقه‌بسته بررسی کنید.
- مقدار Typical را با مقدار Guaranteed یا حدود Min/Max اشتباه نگیرید.
- در کاربردهای دقیق، خطای آفست، رانش دمایی، نویز و جریان بایاس را همراه با خطاهای سایر اجزای زنجیره تحلیل کنید.
- در طراحی‌های سریع، GBW و Slew Rate به‌تنهایی کافی نیستند؛ پایداری، پاسخ گذرا، بار خروجی و رفتار در مدار واقعی نیز بررسی شوند.
- برای بار خازنی یا فیلترهای فعال، توصیه‌های سازنده درباره جبران‌سازی و پایداری را رعایت کنید.

### منبع و حقوق نشر

این صفحه و ساختار راهنمای مقایسه توسط **معمار الکترونیک صنعت (MES)** برای سامان‌دهی و معرفی منابع فنی تهیه شده است. حقوق دیتاشیت‌ها، نمودارها و اسناد اصلی متعلق به سازندگان و ناشران مربوطه است. هنگام بازنشر یا استفاده از فایل‌های منبع، شرایط و مجوزهای ناشر اصلی رعایت شود.

---

<a id="english"></a>

## English

This directory is dedicated to the **Operational Amplifier (Op-Amp) Comparison Guide**. It is intended to help analog engineers and circuit designers review device specifications, understand differences between op-amp families, and select suitable parts for a range of applications.

### Scope and Purpose

Choosing an op-amp should not rely on bandwidth or supply voltage alone. Input offset voltage, bias current, noise, gain-bandwidth product, slew rate, input common-mode range, output drive capability, power consumption, and stability in the actual circuit also need to be considered.

The guide may cover general-purpose, precision, low-noise, low-power, high-speed, and rail-to-rail input/output devices. Specifications should always be checked against the manufacturer's official datasheet and its stated test conditions.

### Key Comparison Parameters

- **Input Offset Voltage (Vos):** DC input error and its impact on accuracy
- **Input Bias / Offset Current:** Input currents and their interaction with source resistance
- **Input Voltage Noise / Current Noise:** Noise performance, especially with high-impedance sources
- **Gain-Bandwidth Product (GBW):** Closed-loop bandwidth and frequency-response limits
- **Slew Rate:** Output transition limits and dynamic signal distortion
- **Input Common-Mode Range:** Valid input voltage range
- **Output Swing & Load Drive:** Output range and load-driving capability
- **Supply Voltage & Quiescent Current:** Supply requirements and power consumption
- **Stability / Capacitive Load:** Loop stability and capacitive-load behavior
- **Package, Temperature Range & Availability:** Package options, operating temperature, and sourcing considerations

### Documents in This Collection

Comparison files, specification tables, datasheets, supporting graphics, and example circuits related to this topic will be organized in this directory. Direct links will be added here as individual resources become available.

| Resource | Description |
|---|---|
| Op-Amp Comparison Table | Comparison of key parameters for selected devices; a direct link will be added when the file is available |
| Manufacturer Datasheets | Primary reference for operating limits, test conditions, and guaranteed specifications |
| Application Circuits | Example amplifier, filter, buffer, and measurement circuits, when available |

### Device Selection Notes

- Review specifications under the intended operating conditions, including temperature, supply voltage, and closed-loop gain.
- Do not treat typical values as guaranteed minimum or maximum limits.
- For precision applications, consider offset, temperature drift, noise, and bias-current errors together with the rest of the signal chain.
- In high-speed designs, GBW and slew rate are not sufficient by themselves; stability, transient response, output loading, and real-circuit behavior must also be assessed.
- For capacitive loads and active filters, follow the manufacturer's recommendations for compensation and stability.

### Source and Copyright

This guide structure and resource index are maintained by **Memar Electronic Sanat (MES)** for technical reference and organization. Copyright in original datasheets, graphics, and documents belongs to their respective manufacturers and publishers. Respect the original source's copyright and licensing terms when redistributing or using source files.

---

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
