<div align="center">

<img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Hero-Banner.svg" alt="MES Technical Library — Op-Amp Comparison Guide" width="100%">

# راهنمای جامع دسته‌بندی و انتخاب تقویت‌کننده‌های عملیاتی (Op-Amp) | Comprehensive Op-Amp Guide

**مقایسۀ خانواده‌های معروف، پارامترهای تعیین‌کننده و انتخاب بر اساس کاربرد — مرجع طراحی مدارهای آنالوگ**

[فارسی](#فارسی) · [English](#english) · [الکترونیک آنالوگ](../README.md) · [کتابخانه فنی MES](../../../README.md)

</div>

---

<div align="center">
<img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" alt="MES divider" width="100%">
</div>

<a id="فارسی"></a>

## فارسی

این مجموعه یک مرجع کاربردی برای دسته‌بندی و انتخاب تقویت‌کننده‌های عملیاتی (Operational Amplifiers / Op-Amps) است. در آن خانواده‌های متداول، ساختارهای ورودی، پارامترهای فنی تعیین‌کننده و معیارهای انتخاب قطعه بر اساس نوع کاربرد مرور می‌شوند؛ از شناخت نیاز مدار تا بررسی دیتاشیت و انتخاب قطعه مناسب در طراحی آنالوگ.

### فایل‌های موجود

| فایل | توضیحات |
|---|---|
| [MES OpAmp Comparison Guide FA.pdf](./MES%20OpAmp%20Comparison%20Guide%20FA.pdf) | فایل کامل راهنمای فارسی |
| [MES OpAmp Comparison Guide FA.jpg](./MES%20OpAmp%20Comparison%20Guide%20FA.jpg) | تصویر جلد و معرفی راهنما |
| [Info OpAmp Comparison Guide FA.jpg](./Info%20OpAmp%20Comparison%20Guide%20FA.jpg) | تصویر اطلاعات و مرور کلی موضوع |
| [Comp OpAmp Comparison Guide FA.jpg](./Comp%20OpAmp%20Comparison%20Guide%20FA.jpg) | تصویر مقایسه‌ای پارامترها و قطعات |
| [Ref OpAmp Comparison Guide FA.jpg](./Ref%20OpAmp%20Comparison%20Guide%20FA.jpg) | تصویر مرجع و نکات انتخاب |\n| [Comprehensive Guide to Classification and Selection of Operational Amplifiers.jpg](./Comprehensive%20Guide%20to%20Classification%20and%20Selection%20of%20Operational%20Amplifiers.jpg) | پوستر جامع دسته‌بندی خانواده‌ها، پارامترهای فنی و انتخاب بر اساس کاربرد |

### پیش‌نمایش اسناد و تصاویر

<div align="center">

<a href="./MES%20OpAmp%20Comparison%20Guide%20FA.jpg">
<img src="./MES%20OpAmp%20Comparison%20Guide%20FA.jpg" alt="جلد راهنمای مقایسه Op-Amp" width="42%">
</a>

<a href="./Comprehensive%20Guide%20to%20Classification%20and%20Selection%20of%20Operational%20Amplifiers.jpg">\n<img src="./Comprehensive%20Guide%20to%20Classification%20and%20Selection%20of%20Operational%20Amplifiers.jpg" alt="پوستر جامع دسته‌بندی و انتخاب تقویت‌کننده‌های عملیاتی" width="48%">\n</a>\n\n<a href="./Comprehensive%20Guide%20to%20Classification%20and%20Selection%20of%20Operational%20Amplifiers.jpg">\n<img src="./Comprehensive%20Guide%20to%20Classification%20and%20Selection%20of%20Operational%20Amplifiers.jpg" alt="Comprehensive Op-Amp classification and selection poster" width="48%">\n</a>\n\n<a href="./Info%20OpAmp%20Comparison%20Guide%20FA.jpg">
<img src="./Info%20OpAmp%20Comparison%20Guide%20FA.jpg" alt="نمای کلی و اطلاعات راهنما" width="42%">
</a>

<a href="./Comp%20OpAmp%20Comparison%20Guide%20FA.jpg">
<img src="./Comp%20OpAmp%20Comparison%20Guide%20FA.jpg" alt="تصویر مقایسه تقویت‌کننده‌های عملیاتی" width="82%">
</a>

<a href="./Ref%20OpAmp%20Comparison%20Guide%20FA.jpg">
<img src="./Ref%20OpAmp%20Comparison%20Guide%20FA.jpg" alt="تصویر مرجع انتخاب Op-Amp" width="82%">
</a>

</div>

*برای مشاهده جزئیات کامل، روی هر تصویر کلیک کنید یا فایل PDF را دریافت نمایید.*

### دسته‌بندی کاربردی خانواده‌های Op-Amp\n\n| گروه کاربردی | اولویت طراحی | نمونه‌های درج‌شده در راهنما |\n|---|---|---|\n| عمومی (General Purpose) | کاربری عمومی، دسترسی و هزینه مناسب | LM741، LM358 |\n| دقیق (Precision) | آفست و رانش کم، دقت DC بالا | OPA277، OP07 |\n| سرعت بالا (High Speed) | پهنای باند و Slew Rate بالا | AD8001 |\n| کم‌نویز و صوتی (Low Noise / Audio) | نویز کم و اعوجاج پایین | NE5532 |\n| کم‌مصرف (Low Power) | جریان سکون و توان مصرفی پایین | MCP6001 |\n| ابزار دقیق (Instrumentation) | CMRR بالا و تقویت سیگنال‌های کوچک | INA128 |\n| تقویت‌کننده‌های تخصصی | انتخاب بر اساس توپولوژی، بار و نیاز سیستم | OPA333، OPA548 |\n\n### پارامترهای کلیدی در مقایسه Op-Amp

- **Input Offset Voltage (Vos):** آفست ورودی و خطای DC، به‌ویژه در مدارهای دقیق و بهره بالا.
- **Input Bias / Offset Current:** جریان ورودی و خطای ناشی از مقاومت منبع یا شبکه فیدبک.
- **Voltage Noise / Current Noise:** نویز ولتاژ و جریان؛ اثر امپدانس منبع و پهنای باند اندازه‌گیری را در نظر بگیرید.
- **Gain-Bandwidth Product (GBW):** رابطه بهره حلقه‌بسته و پهنای باند قابل استفاده.
- **Slew Rate:** محدودیت نرخ تغییر خروجی و احتمال اعوجاج در سیگنال‌های سریع یا دامنه بزرگ.
- **Input Common-Mode Range:** محدوده ولتاژ مجاز ورودی در شرایط تغذیه موردنظر.
- **Output Swing & Load Drive:** فاصله خروجی از ریل‌های تغذیه و توانایی راه‌اندازی بار مقاومتی یا خازنی.
- **Supply Voltage & Quiescent Current:** محدوده تغذیه، جریان سکون و بودجه توان.
- **Stability & Capacitive Load:** پایداری حلقه فیدبک، پاسخ گذرا و ملاحظات بار خازنی.
- **Temperature Drift, Package & Availability:** تغییر مشخصات با دما، نوع پکیج و امکان تأمین قطعه.

### راهنمای انتخاب بر اساس کاربرد\n\n| نوع کاربرد | اولویت‌های انتخاب |\n|---|---|\n| سنسور و اندازه‌گیری دقیق | Precision، Low Bias، Low Offset و Low Drift |\n| لودسل و پل مقاومتی | Instrumentation Amplifier و CMRR بالا |\n| ورودی ADC | محدوده ورودی/خروجی سازگار، settling و پایداری |\n| فیلتر فعال آنالوگ | GBW، نویز، فاز و پایداری |\n| صوت و سیگنال کم‌اعوجاج | Low Noise و Low Distortion |\n| تجهیزات باتری‌خور و IoT | Low Power و جریان سکون کم |\n| پردازش سیگنال سریع | High Speed، GBW و Slew Rate کافی |\n| راه‌اندازی بارهای سنگین | Power Op-Amp و توانایی جریان‌دهی مناسب |\n\n### نکات کاربردی انتخاب

1. ابتدا الزامات مدار را مشخص کنید: دقت DC، پهنای باند، دامنه سیگنال، امپدانس منبع، تغذیه و بار خروجی.
2. مشخصات را در شرایط واقعی کاربرد و در سراسر محدوده دمایی بررسی کنید؛ مقادیر Typical را با حدود تضمین‌شده Min/Max یکسان فرض نکنید.
3. در مدارهای دقیق، خطای آفست، رانش دما، جریان بایاس و نویز را به‌صورت بودجه خطای کل زنجیره محاسبه کنید.
4. در طراحی سریع، GBW و Slew Rate کافی نیستند؛ پایداری، settling time، بار، چیدمان PCB و توصیه‌های سازنده را نیز ارزیابی کنید.
5. برای ورودی/خروجی Rail-to-Rail، محدوده واقعی عملکرد را در بار و ولتاژ تغذیه موردنظر از دیتاشیت استخراج کنید.
6. Op-Amp را به‌جای Comparator در کاربردهای سوئیچینگ سریع انتخاب نکنید، مگر آنکه زمان بازیابی از اشباع، محدوده ورودی و سطح خروجی آن به‌طور مشخص بررسی شده باشد.

### منابع تکمیلی

- [Analog Devices — Operational Amplifier Inputs](https://www.analog.com/en/resources/design-notes/operational-amplifier-inputs.html): ساختارهای ورودی و ارتباط آن‌ها با آفست و جریان بایاس.
- [Analog Devices — Choosing a Precision Amplifier Topology](https://www.analog.com/en/resources/technical-articles/choosing-precision-amplifier-topology.html): انتخاب توپولوژی تقویت در زنجیره اندازه‌گیری دقیق.
- [Analog Devices — Amplifiers as Comparators?](https://www.analog.com/en/resources/analog-dialogue/articles/amplifiers-as-comparators.html): تفاوت کاربرد تقویت‌کننده عملیاتی و Comparator.
- [Analog Devices University — Op-Amp Tutorials](https://developer.analog.com/docs/system-level/university/courses/tutorials/): منابع آموزشی درباره مشخصات، نویز، پهنای باند و خطاهای Op-Amp.

### حقوق نشر و وضعیت سند

این صفحه و سامان‌دهی منابع توسط **معمار الکترونیک صنعت (MES)** انجام شده است. فایل‌ها و تصاویر این پوشه برای معرفی و استفاده آموزشی/مرجع ارائه شده‌اند؛ حقوق اثر اصلی و هر محتوای متعلق به ناشر یا سازنده، تابع مجوز و شرایط همان صاحب اثر است. پیش از بازنشر عمومی، مجوز مربوطه را بررسی کنید.

---

<a id="english"></a>

## English

This collection is a practical reference for classifying and selecting operational amplifiers (Op-Amps). It reviews common device families, input-stage structures, decisive technical specifications, and application-oriented selection criteria, guiding the designer from circuit requirements to datasheet review and component selection.

### Files in This Collection

| File | Description |
|---|---|
| [MES OpAmp Comparison Guide FA.pdf](./MES%20OpAmp%20Comparison%20Guide%20FA.pdf) | Complete Persian guide PDF |
| [MES OpAmp Comparison Guide FA.jpg](./MES%20OpAmp%20Comparison%20Guide%20FA.jpg) | Guide cover and overview |
| [Info OpAmp Comparison Guide FA.jpg](./Info%20OpAmp%20Comparison%20Guide%20FA.jpg) | Information graphic and topic overview |
| [Comp OpAmp Comparison Guide FA.jpg](./Comp%20OpAmp%20Comparison%20Guide%20FA.jpg) | Comparison graphic for devices and parameters |
| [Ref OpAmp Comparison Guide FA.jpg](./Ref%20OpAmp%20Comparison%20Guide%20FA.jpg) | Reference graphic and selection notes |\n| [Comprehensive Guide to Classification and Selection of Operational Amplifiers.jpg](./Comprehensive%20Guide%20to%20Classification%20and%20Selection%20of%20Operational%20Amplifiers.jpg) | Comprehensive poster covering families, specifications, and application-oriented selection |

### Document and Graphic Preview

<div align="center">

<a href="./MES%20OpAmp%20Comparison%20Guide%20FA.jpg">
<img src="./MES%20OpAmp%20Comparison%20Guide%20FA.jpg" alt="Op-Amp comparison guide cover" width="42%">
</a>

<a href="./Info%20OpAmp%20Comparison%20Guide%20FA.jpg">
<img src="./Info%20OpAmp%20Comparison%20Guide%20FA.jpg" alt="Guide overview infographic" width="42%">
</a>

<a href="./Comp%20OpAmp%20Comparison%20Guide%20FA.jpg">
<img src="./Comp%20OpAmp%20Comparison%20Guide%20FA.jpg" alt="Operational amplifier comparison graphic" width="82%">
</a>

<a href="./Ref%20OpAmp%20Comparison%20Guide%20FA.jpg">
<img src="./Ref%20OpAmp%20Comparison%20Guide%20FA.jpg" alt="Op-Amp selection reference graphic" width="82%">
</a>

</div>

*Click any preview to open the full-size image, or download the PDF for the complete guide.*

### Application-Based Op-Amp Family Classification\n\n| Application group | Main design priority | Examples shown in the guide |\n|---|---|---|\n| General purpose | General use, availability, and cost | LM741, LM358 |\n| Precision | Low offset and drift; high DC accuracy | OPA277, OP07 |\n| High speed | High bandwidth and slew rate | AD8001 |\n| Low-noise / audio | Low noise and distortion | NE5532 |\n| Low power | Low quiescent current and power consumption | MCP6001 |\n| Instrumentation | High CMRR and small-signal amplification | INA128 |\n| Specialized amplifiers | Topology, load, and system-specific requirements | OPA333, OPA548 |\n\n### Key Op-Amp Comparison Parameters

- **Input Offset Voltage (Vos):** DC error, particularly relevant in precision and high-gain circuits.
- **Input Bias / Offset Current:** Input current and its interaction with source and feedback resistances.
- **Voltage Noise / Current Noise:** Noise contributions, including source impedance and measurement bandwidth.
- **Gain-Bandwidth Product (GBW):** Closed-loop gain versus usable bandwidth.
- **Slew Rate:** Output transition limit and potential distortion with fast or large-amplitude signals.
- **Input Common-Mode Range:** Valid input voltage range under the intended supply conditions.
- **Output Swing & Load Drive:** Output headroom and capability to drive resistive or capacitive loads.
- **Supply Voltage & Quiescent Current:** Supply requirements and power budget.
- **Stability & Capacitive Load:** Feedback-loop stability, transient response, and capacitive-load behavior.
- **Temperature Drift, Package & Availability:** Temperature dependence, package options, and sourcing.

### Application-Based Selection Guide\n\n| Application | Selection priorities |\n|---|---|\n| Sensors and precision measurement | Precision, low bias, low offset, and low drift |\n| Load cells and bridge sensors | Instrumentation amplifier and high CMRR |\n| ADC input stages | Compatible input/output range, settling, and stability |\n| Active analog filters | GBW, noise, phase, and stability |\n| Audio and low-distortion signals | Low noise and low distortion |\n| Battery-powered and IoT equipment | Low power and low quiescent current |\n| High-speed signal processing | High speed, sufficient GBW, and slew rate |\n| Heavy-load driving | Power op amp with suitable output-current capability |\n\n### Practical Selection Checklist

1. Define circuit requirements first: DC accuracy, bandwidth, signal range, source impedance, supply, and output load.
2. Check specifications under actual operating conditions and across the required temperature range. Typical values are not guaranteed Min/Max limits.
3. For precision circuits, calculate offset, drift, bias-current, and noise contributions as a total signal-chain error budget.
4. For high-speed designs, GBW and slew rate are not enough; evaluate stability, settling time, loading, PCB layout, and manufacturer guidance.
5. For rail-to-rail devices, verify the actual input and output operating range at the intended supply and load.
6. Do not use an op amp as a fast switching comparator unless saturation recovery, input range, and output logic compatibility have been evaluated.

### Further Reading

- [Analog Devices — Operational Amplifier Inputs](https://www.analog.com/en/resources/design-notes/operational-amplifier-inputs.html): input architectures and their offset/bias-current tradeoffs.
- [Analog Devices — Choosing a Precision Amplifier Topology](https://www.analog.com/en/resources/technical-articles/choosing-precision-amplifier-topology.html): amplifier topology selection in precision measurement chains.
- [Analog Devices — Amplifiers as Comparators?](https://www.analog.com/en/resources/analog-dialogue/articles/amplifiers-as-comparators.html): differences between op amps and comparators.
- [Analog Devices University — Op-Amp Tutorials](https://developer.analog.com/docs/system-level/university/courses/tutorials/): learning material on specifications, noise, bandwidth, and error sources.

### Copyright and Document Status

This page and resource organization are maintained by **Memar Electronic Sanat (MES)**. Files and graphics are provided for technical reference and educational context. Copyright and license terms for original publications or manufacturer content remain with their respective owners. Check applicable permissions before redistribution.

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
