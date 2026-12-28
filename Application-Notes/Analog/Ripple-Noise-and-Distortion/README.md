<!-- MES | Analog Application Note | Ripple, Noise & Distortion -->

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Section Divider"></p>

<div dir="rtl" align="right">

# ریپل، نویز و اعوجاج در مدارهای الکترونیکی\n\n> [کتابخانه فنی MES | MES Technical Library](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/blob/main/README.md) · [نمایه پوشه بالادست | Parent index](../README.md)\n\n
## Ripple, Noise, and Distortion in Electronic Circuits

این یادداشت کاربردی، سه پدیده مهم در کیفیت سیگنال و تغذیه مدارهای الکترونیکی را معرفی می‌کند: **ریپل (Ripple)، نویز (Noise) و اعوجاج (Distortion)**. هدف، ایجاد یک چارچوب فنی برای تشخیص، اندازه‌گیری و کاهش این مؤلفه‌ها در مدارهای آنالوگ، منابع تغذیه و زنجیره‌های سیگنال است.

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Application-Notes/Analog/Ripple-Noise-and-Distortion/Abstract%20MES-APR5-FA.jpg" width="68%" alt="چکیده ریپل، نویز و اعوجاج | Abstract"></p>

## سرفصل‌ها

- تعریف و تفاوت ریپل، نویز و اعوجاج
- منابع متداول آلودگی در خطوط تغذیه و مسیر سیگنال
- اثرات بر مدارهای حساس آنالوگ و مبدل‌های داده
- نکات اندازه‌گیری با اسیلوسکوپ و تحلیل طیفی
- راهکارهای کاهش نویز و بهبود طراحی PCB

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Application-Notes/Analog/Ripple-Noise-and-Distortion/Table%20of%20Contents%20FA-01.jpg" width="58%" alt="فهرست مطالب فارسی | Persian Table of Contents"></p>

## تفاوت ریپل، نویز و اعوجاج

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Application-Notes/Analog/Ripple-Noise-and-Distortion/The%20Difference%20Between%20Ripple%2C%20Noise%2C%20and%20Distortion.jpg" width="72%" alt="تفاوت ریپل، نویز و اعوجاج | The Difference Between Ripple, Noise, and Distortion"></p>

## ریپل (Ripple)

ریپل معمولاً مؤلفه تناوبی و نسبتاً قابل پیش‌بینی است که روی ولتاژ DC قرار می‌گیرد؛ برای نمونه، مؤلفه باقی‌مانده از یکسوسازی یا نوسان خروجی مبدل سوئیچینگ. دامنه ریپل به بار، فرکانس تبدیل، ظرفیت و امپدانس خازن‌ها، ساختار فیلتر و حلقه کنترل وابسته است.

## نویز (Noise)

نویز به تغییرات ناخواسته و غیرایده‌آل سیگنال گفته می‌شود که می‌تواند تصادفی، پهن‌باند، باریک‌باند یا ناشی از تداخل باشد. منابع رایج شامل نویز حرارتی قطعات، نویز مدارهای فعال، سوئیچینگ دیجیتال، EMI/RFI، زمین مشترک و کوپلینگ خازنی یا القایی هستند.

## اعوجاج (Distortion)

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Application-Notes/Analog/Ripple-Noise-and-Distortion/Ripple-Noise-Distortion-03.jpg" width="72%" alt="نمای گرافیکی ریپل، نویز و اعوجاج | Ripple, Noise and Distortion"></p>

اعوجاج زمانی رخ می‌دهد که شکل موج خروجی نسبت به ورودی یا سیگنال ایده‌آل تغییر کند. اعوجاج غیرخطی می‌تواند هارمونیک‌ها و محصولات بین‌مدولاسیون ایجاد کند؛ محدودیت پهنای باند، Slew Rate، اشباع و رفتار غیرخطی قطعات نیز ممکن است به تغییر شکل سیگنال منجر شوند.

## روش‌های اندازه‌گیری

- **Oscilloscope:** بررسی شکل موج، دامنه Peak-to-Peak، گذراها و نوسان‌های فرکانس بالا.
- **FFT / Spectrum:** تفکیک مؤلفه‌های فرکانسی، هارمونیک‌ها و نویز کف طیف.
- **اندازه‌گیری کم‌نویز:** اتصال کوتاه و مستقیم زمین پروب، محدودسازی حلقه اندازه‌گیری و تعیین پهنای باند آزمون.
- **شرایط آزمون:** ولتاژ ورودی، بار، پهنای باند ابزار و روش اندازه‌گیری را هنگام مقایسه نتایج ثبت کنید.

## راهکارهای کاهش

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Application-Notes/Analog/Ripple-Noise-and-Distortion/Info%20MES-APR5-FA.jpg" width="68%" alt="اطلاعات و نکات کلیدی مقاله | Article information and key points"></p>

- کوتاه و کم‌امپدانس نگه‌داشتن مسیر جریان‌های سوئیچینگ و حلقه‌های پرجریان.
- جداسازی مسیرهای حساس آنالوگ از گره‌های پرسرعت و پرنویز.
- انتخاب و جانمایی صحیح خازن‌های Decoupling و فیلترها با توجه به ESR/ESL و فرکانس کاری.
- مدیریت بازگشت جریان و زمین؛ جلوگیری از عبور جریان ریپل از مسیر مرجع سیگنال حساس.
- استفاده هدفمند از فیلتر، Ferrite Bead، Shielding و تنظیم پهنای باند اندازه‌گیری.
- ارزیابی پایداری رگولاتور و پاسخ مدار در بارها و شرایط واقعی.

## نکته طراحی

عدد ریپل یا نویز بدون ذکر **پهنای باند اندازه‌گیری، بار، روش اتصال پروب و شرایط آزمون** قابل مقایسه دقیق نیست. در مدارهای حساس، بررسی طیف و مسیر کوپلینگ معمولاً به‌اندازه مقدار RMS یا Peak-to-Peak اهمیت دارد.

## درباره مقاله و منابع

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Application-Notes/Analog/Ripple-Noise-and-Distortion/About%20this%20article%20and%20resources%20MES-APR5-FA.jpg" width="68%" alt="درباره مقاله و منابع | About this article and resources"></p>

## منابع تکمیلی

- [Analog Devices — Managing Noise in the Signal Chain, Part 2: Noise and Distortion in Data Converters](https://www.analog.com/en/resources/technical-articles/managing-noise-in-the-signal-chain-part-2-noise-and-distortion-in-data-converters.html)
- [XP Power — Ripple & Noise Measurement and Mitigation (Training PDF)](https://www.xppower.com/portals/0/trainingslides/RippleNoise-Module14.pdf)

**وضعیت محتوا:** این README یک راهنمای مقدماتی و مرجع موضوعی MES است؛ برای طراحی نهایی، مشخصات دیتاشیت و منابع رسمی قطعه/سازنده بررسی شود.

</div>

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Section Divider"></p>

<div dir="ltr" align="left">

# Ripple, Noise, and Distortion in Electronic Circuits

This application note introduces three important signal- and power-quality phenomena: **ripple, noise, and distortion**. It provides a practical framework for identifying, measuring, and mitigating them in analog circuits, power supplies, and signal chains.

## Topics

- Definitions and differences between ripple, noise, and distortion
- Common contamination sources in supply rails and signal paths
- Effects on sensitive analog circuits and data converters
- Oscilloscope and spectral measurement considerations
- Noise reduction and PCB design practices

## Ripple

Ripple is a periodic or repeatable AC component superimposed on a DC voltage, such as residual rectifier ripple or switching-converter output variation. Its amplitude depends on load, switching frequency, capacitor impedance and value, filter topology, and control-loop behavior.

## Noise

Noise is unwanted signal variation that may be random, broadband, narrowband, or interference-related. Typical sources include component thermal noise, active-circuit noise, digital switching, EMI/RFI, shared impedance in ground paths, and capacitive or inductive coupling.

## Distortion

Distortion occurs when an output waveform differs from the input or ideal waveform. Nonlinear distortion can generate harmonics and intermodulation products. Bandwidth limits, slew rate, clipping, and nonlinear component behavior can also alter signal shape.

## Measurement

- **Oscilloscope:** Inspect waveform shape, peak-to-peak amplitude, transients, and high-frequency spikes.
- **FFT / Spectrum:** Identify frequency components, harmonics, and the noise floor.
- **Low-noise probing:** Use a short probe-ground connection, minimize the measurement loop, and specify instrument bandwidth.
- **Test conditions:** Record input voltage, load, instrument bandwidth, and measurement setup when comparing results.

## Mitigation

- Minimize high-current switching loops and keep them low impedance.
- Separate sensitive analog paths from noisy, fast-switching nodes.
- Select and place decoupling capacitors and filters according to ESR/ESL and operating frequency.
- Manage return-current paths and grounding; avoid routing ripple current through sensitive signal references.
- Apply filters, ferrite beads, shielding, and measurement bandwidth limits where appropriate.
- Verify regulator stability and circuit behavior under realistic loads and operating conditions.

## Design Note

Ripple or noise figures are not directly comparable unless **measurement bandwidth, load, probe connection, and test conditions** are specified. In sensitive circuits, spectral content and coupling paths can be as important as RMS or peak-to-peak values.

## Further Reading

- [Analog Devices — Managing Noise in the Signal Chain, Part 2: Noise and Distortion in Data Converters](https://www.analog.com/en/resources/technical-articles/managing-noise-in-the-signal-chain-part-2-noise-and-distortion-in-data-converters.html)
- [XP Power — Ripple & Noise Measurement and Mitigation (Training PDF)](https://www.xppower.com/portals/0/trainingslides/RippleNoise-Module14.pdf)

**Content status:** This README is an MES introductory technical reference. Verify final design decisions against current component datasheets and manufacturer documentation.

</div>

<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Thank-You-Footer.svg" width="100%" alt="Thank you for visiting MES"></p>
<div align="center">

**معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

[GitHub](https://github.com/MEMAR-ELECTRONIC-SANAT) · [Telegram](https://t.me/Memar_Electronic) · [Instagram](https://www.instagram.com/Memar.Electronic) · [Email](mailto:Memari.h@gmail.com)

</div>
<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="160" alt="MES Animated Logo"></p>
