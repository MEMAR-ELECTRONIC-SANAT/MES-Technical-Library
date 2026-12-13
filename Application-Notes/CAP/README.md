<!-- MES | Capacitor Application Notes -->

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Hero-Banner.svg" width="100%" alt="MES — Memar Electronic Sanat">
</p>

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Section Divider">
</p>

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Status-Strip.svg" width="100%" alt="MES engineering workspace — technical guides and design resources">
</p>

<div dir="rtl" align="right">

# یادداشت‌ها و منابع فنی خازن‌ها | Capacitors (CAP)

این بخش به گردآوری و معرفی منابع کاربردی درباره **خازن‌ها، پارامترهای الکتریکی، جریان ریپل (Ripple Current)، تلفات و گرمایش داخلی، مکانیزم‌های خرابی و ملاحظات انتخاب و طراحی** اختصاص دارد. هدف، فراهم‌کردن دسترسی منظم به اسناد مرجع، راهنماهای فارسی و تصاویر آموزشی مرتبط با کاربرد خازن‌ها در مدارهای الکترونیکی است.

## فهرست اسناد

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES engineering section heading">
</p>


### ۱. مکانیزم‌های خرابی خازن | Capacitor Failure Modes

این راهنما به معرفی و بررسی حالت‌های مختلف خرابی خازن و عوامل مؤثر بر قابلیت اطمینان آن می‌پردازد. شناخت شرایط تنش الکتریکی، حرارتی و محیطی در انتخاب قطعه و افزایش طول عمر مدار اهمیت دارد.

<p align="center">
  <a href="./Capacitor%20Failure%20Modes%20Infographic.jpg">
    <img src="./Capacitor%20Failure%20Modes%20Infographic.jpg" width="60%" alt="اینفوگرافیک حالت‌های خرابی خازن">
  </a>
</p>
<p align="center"><sub>اینفوگرافیک حالت‌های خرابی خازن — برای مشاهده اندازه کامل روی تصویر کلیک کنید.</sub></p>

| نسخه | توضیحات | فایل |
|---|---|---|
| فارسی | راهنمای فارسی حالت‌های خرابی خازن | [Capacitor Failure Modes-FA.pdf](./Capacitor%20Failure%20Modes-FA.pdf) |
| انگلیسی | نسخه انگلیسی راهنما | [Capacitor Failure Modes-EN.pdf](./Capacitor%20Failure%20Modes-EN.pdf) |
| تصویر آموزشی | اینفوگرافیک حالت‌های خرابی | [مشاهده تصویر](./Capacitor%20Failure%20Modes%20Infographic.jpg) |

### ۲. جریان ریپل خازن و تولید گرما | Capacitor Ripple Current & Heating

جریان ریپل، مؤلفه متناوب جریانی است که از خازن عبور می‌کند. عبور این جریان از مقاومت سری معادل خازن (ESR) باعث ایجاد تلفات توان و افزایش دمای داخلی می‌شود. مقدار گرمای تولیدشده به جریان ریپل، ESR در فرکانس کاری و شرایط دفع حرارت وابسته است. افزایش بیش از حد دما می‌تواند عمر خازن را کاهش دهد و در شرایط نامناسب به خرابی زودرس منجر شود.

**نکته طراحی:** انتخاب خازن فقط بر اساس ظرفیت نامی کافی نیست. جریان ریپل مجاز، ESR در فرکانس و دمای کاری، طول عمر، تهویه و شرایط نصب نیز باید بررسی شوند. در کاربردهای سوئیچینگ، مؤلفه‌های فرکانسی جریان و محدودیت‌های دیتاشیت سازنده اهمیت ویژه‌ای دارند.

<p align="center">
  <a href="./Capacitor%20Ripple%20Current%20Infographic-1.jpg">
    <img src="./Capacitor%20Ripple%20Current%20Infographic-1.jpg" width="60%" alt="اینفوگرافیک جریان ریپل خازن — بخش اول">
  </a>
</p>
<p align="center"><sub>اینفوگرافیک جریان ریپل خازن — بخش اول</sub></p>

<p align="center">
  <a href="./Capacitor%20Ripple%20Current%20Infographic-2.jpg">
    <img src="./Capacitor%20Ripple%20Current%20Infographic-2.jpg" width="60%" alt="اینفوگرافیک جریان ریپل خازن — بخش دوم">
  </a>
</p>
<p align="center"><sub>اینفوگرافیک جریان ریپل خازن — بخش دوم</sub></p>

### ۳. تصاویر و جداول تکمیلی

تصاویر زیر برای مرور سریع نکات، مشاهده اطلاعات جدولی و استفاده در کنار اسناد اصلی ارائه شده‌اند. برای مشاهده نسخه با وضوح کامل، روی هر تصویر کلیک کنید.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="./Info%20FA.jpg"><img src="./Info%20FA.jpg" width="88%" alt="اطلاعات تکمیلی خازن‌ها — فارسی"></a>
      <sub>اطلاعات تکمیلی — فارسی</sub>
    </td>
    <td align="center" width="50%">
      <a href="./Info%20EN.jpg"><img src="./Info%20EN.jpg" width="88%" alt="Capacitor information — English"></a>
      <sub>اطلاعات تکمیلی — انگلیسی</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="./Note%201.jpg"><img src="./Note%201.jpg" width="88%" alt="یادداشت فنی شماره یک"></a>
      <sub>یادداشت فنی</sub>
    </td>
    <td align="center">
      <a href="./Table.jpg"><img src="./Table.jpg" width="88%" alt="جدول مرجع خازن‌ها"></a>
      <sub>جدول مرجع</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="./Table%20A.jpg"><img src="./Table%20A.jpg" width="88%" alt="جدول A"></a>
      <sub>جدول A</sub>
    </td>
    <td align="center">
      <a href="./Table%20B.jpg"><img src="./Table%20B.jpg" width="88%" alt="جدول B"></a>
      <sub>جدول B</sub>
    </td>
  </tr>
</table>

## نکات مهم در انتخاب و ارزیابی خازن

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES engineering section heading">
</p>


- **ظرفیت و تلرانس (Capacitance & Tolerance):** مقدار ظرفیت واقعی را در شرایط بایاس، دما و فرکانس کاری بررسی کنید.
- **ولتاژ نامی (Rated Voltage):** تنش ولتاژی مدار و گذراهای احتمالی را در نظر بگیرید و حاشیه طراحی مناسب داشته باشید.
- **جریان ریپل (Ripple Current):** جریان RMS عبوری از خازن نباید از مقدار مجاز با لحاظ شرایط دمایی و فرکانسی تجاوز کند.
- **مقاومت سری معادل (ESR):** ESR در تلفات و گرمایش داخلی نقش دارد و به فرکانس و دما وابسته است.
- **دمای کاری و طول عمر (Temperature & Lifetime):** شرایط حرارتی واقعی و منحنی طول عمر اعلام‌شده توسط سازنده را بررسی کنید.
- **نوع خازن و فناوری ساخت:** خازن‌های سرامیکی، آلومینیومی الکترولیتی، پلیمری، فیلم و تانتالیوم رفتار و محدودیت‌های متفاوتی دارند.

## راهنمای استفاده

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES engineering section heading">
</p>


1. برای آشنایی با حالت‌های خرابی، ابتدا راهنمای فارسی یا انگلیسی را مطالعه کنید.
2. برای درک اثر جریان ریپل و گرمایش داخلی، اینفوگرافیک‌های بخش دوم را همراه با توضیحات فنی مرور کنید.
3. تصاویر و جداول را به‌عنوان ابزار کمکی مطالعه به کار ببرید؛ برای طراحی نهایی به تصویر به‌تنهایی اتکا نکنید.
4. مقادیر مجاز و شرایط آزمون را با دیتاشیت همان قطعه و اطلاعات رسمی سازنده تطبیق دهید.
5. خطاها یا پیشنهادهای اصلاحی را از طریق بخش [Issues](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/issues) گزارش کنید.

## حقوق نشر و شرایط استفاده

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES engineering section heading">
</p>


حقوق اسناد و تصاویر اشخاص ثالث متعلق به صاحبان اصلی آن‌ها است. قرارگرفتن منابع در این مخزن به‌تنهایی مجوز بازنشر یا استفاده تجاری ایجاد نمی‌کند. شرایط استفاده و مجوز هر سند باید جداگانه بررسی شود. مجوز ریشه مخزن MES به‌صورت خودکار بر محتوای اشخاص ثالث اعمال نمی‌شود.

## مشارکت و پیشنهاد سند

برای پیشنهاد Application Note جدید، معرفی دیتاشیت یا منبع معتبر، اصلاح اطلاعات فنی یا گزارش اشکال ترجمه، از بخش [Issues مخزن](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/issues) استفاده کنید. در صورت امکان، عنوان سند، سازنده، شماره سند یا Revision و لینک رسمی منبع را درج کنید.

</div>

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Section Divider">
</p>

<div dir="ltr" align="left">

# Capacitor Application Notes & Technical References

This directory collects practical references about **capacitors, electrical parameters, ripple current, internal power dissipation and heating, failure mechanisms, and component selection**. It provides organized access to technical documents, Persian guides, and supporting educational illustrations.

## Document Catalog

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES engineering section heading">
</p>


### 1. Capacitor Failure Modes

This guide introduces common capacitor failure modes and factors that affect component reliability. Understanding electrical, thermal, and environmental stresses is essential when selecting capacitors and designing for long service life.

<p align="center">
  <a href="./Capacitor%20Failure%20Modes%20Infographic.jpg">
    <img src="./Capacitor%20Failure%20Modes%20Infographic.jpg" width="60%" alt="Capacitor failure modes infographic">
  </a>
</p>
<p align="center"><sub>Capacitor failure modes infographic — click to view the full-size image.</sub></p>

| Edition | Description | File |
|---|---|---|
| Persian | Persian guide to capacitor failure modes | [Capacitor Failure Modes-FA.pdf](./Capacitor%20Failure%20Modes-FA.pdf) |
| English | English edition of the guide | [Capacitor Failure Modes-EN.pdf](./Capacitor%20Failure%20Modes-EN.pdf) |
| Infographic | Capacitor failure modes illustration | [View image](./Capacitor%20Failure%20Modes%20Infographic.jpg) |

### 2. Capacitor Ripple Current & Heating

Ripple current is the AC component of current flowing through a capacitor. Current flowing through the capacitor's equivalent series resistance (ESR) causes power dissipation and internal temperature rise. The resulting heat depends on ripple current, ESR at the operating frequency, and the thermal conditions around the component. Excessive temperature can shorten capacitor lifetime and, under unsuitable conditions, contribute to premature failure.

**Design note:** Capacitance alone is not sufficient for capacitor selection. Check the permissible ripple current, ESR over the relevant frequency and temperature range, lifetime rating, ventilation, and mounting conditions. In switching applications, the frequency content of the ripple current and the manufacturer's datasheet limits are particularly important.

<p align="center">
  <a href="./Capacitor%20Ripple%20Current%20Infographic-1.jpg">
    <img src="./Capacitor%20Ripple%20Current%20Infographic-1.jpg" width="60%" alt="Capacitor ripple current infographic — part 1">
  </a>
</p>
<p align="center"><sub>Capacitor ripple current infographic — Part 1</sub></p>

<p align="center">
  <a href="./Capacitor%20Ripple%20Current%20Infographic-2.jpg">
    <img src="./Capacitor%20Ripple%20Current%20Infographic-2.jpg" width="60%" alt="Capacitor ripple current infographic — part 2">
  </a>
</p>
<p align="center"><sub>Capacitor ripple current infographic — Part 2</sub></p>

### 3. Additional Images and Reference Tables

The following images provide supporting information, technical notes, and tabular references. Click an image to open its full-resolution version.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="./Info%20FA.jpg"><img src="./Info%20FA.jpg" width="88%" alt="Additional capacitor information — Persian"></a>
      <sub>Additional information — Persian</sub>
    </td>
    <td align="center" width="50%">
      <a href="./Info%20EN.jpg"><img src="./Info%20EN.jpg" width="88%" alt="Additional capacitor information — English"></a>
      <sub>Additional information — English</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="./Note%201.jpg"><img src="./Note%201.jpg" width="88%" alt="Technical note 1"></a>
      <sub>Technical note</sub>
    </td>
    <td align="center">
      <a href="./Table.jpg"><img src="./Table.jpg" width="88%" alt="Capacitor reference table"></a>
      <sub>Reference table</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="./Table%20A.jpg"><img src="./Table%20A.jpg" width="88%" alt="Table A"></a>
      <sub>Table A</sub>
    </td>
    <td align="center">
      <a href="./Table%20B.jpg"><img src="./Table%20B.jpg" width="88%" alt="Table B"></a>
      <sub>Table B</sub>
    </td>
  </tr>
</table>

## Key Capacitor Selection Considerations

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES engineering section heading">
</p>


- **Capacitance and tolerance:** Check the effective capacitance under actual bias, temperature, and frequency conditions.
- **Rated voltage:** Consider the circuit's steady-state voltage and possible transients; apply an appropriate design margin.
- **Ripple current:** Ensure the RMS current does not exceed the rated limit after accounting for temperature and frequency conditions.
- **Equivalent series resistance (ESR):** ESR contributes to power loss and internal heating and varies with frequency and temperature.
- **Operating temperature and lifetime:** Evaluate the actual thermal environment and the manufacturer's lifetime data.
- **Capacitor technology:** Ceramic, aluminum electrolytic, polymer, film, and tantalum capacitors have different characteristics and limitations.

## Usage Guidelines

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES engineering section heading">
</p>


1. Start with the Persian or English guide when reviewing capacitor failure mechanisms.
2. Use the ripple-current infographics together with the technical explanations to understand internal heating.
3. Treat the images and tables as study aids; do not rely on an illustration alone for a final design decision.
4. Verify ratings and test conditions against the datasheet for the exact component and the manufacturer's official documentation.
5. Report errors or suggested improvements through the repository [Issues](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/issues).

## Copyright and Licensing

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES engineering section heading">
</p>


Third-party documents and images remain the property of their respective copyright holders. Their presence in this repository does not, by itself, grant redistribution or commercial-use rights. Check the applicable terms for each document separately. The root MES repository license does not automatically apply to third-party content.

## Contributions

To suggest a new application note, datasheet, or reliable reference, correct technical metadata, or report a translation issue, please use the [repository Issues](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/issues). Include the document title, manufacturer, document number or revision, and official source URL whenever possible.

</div>

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES-Thank-You-Footer.svg" width="100%" alt="Thank you for visiting MES">
</p>

<div align="center">

**معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

[GitHub](https://github.com/MEMAR-ELECTRONIC-SANAT) · [Telegram](https://t.me/Memar_Electronic) · [Instagram](https://www.instagram.com/Memar.Electronic) · [Email](mailto:Memari.h@gmail.com)

</div>

<p align="center">
  <img src="../../../Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="160" alt="MES Animated Logo">
</p>
