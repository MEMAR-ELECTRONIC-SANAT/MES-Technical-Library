<p align="center">
  <img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Divider">
</p>

# راهنمای جامع انتخاب و کاربرد وریستور (MOV)\n\n> [کتابخانه فنی MES | MES Technical Library](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/blob/main/README.md) · [نمایه پوشه بالادست | Parent index](../README.md)\n\n
**Varistor Selection & Application Guide**

<p align="center">
  <a href="README.md">🇮🇷 فارسی</a> |
  <a href="README_EN.md">🇬🇧 English</a> |
  <a href="README_ZH.md">🇨🇳 简体中文</a>
</p>

## معرفی

این مجموعه آموزشی به معرفی وریستور، به‌ویژه **وریستور اکسید فلزی (Metal-Oxide Varistor – MOV)**، ساختار و سازوکار عملکرد آن و روش انتخاب و به‌کارگیری آن در مدارهای حفاظت در برابر اضافه‌ولتاژهای گذرا می‌پردازد. مطالب برای مهندسان الکترونیک، طراحان مدار، دانشجویان و علاقه‌مندان به طراحی سیستم‌های حفاظتی گردآوری شده‌اند.

این محتوا پیش‌تر در مخزن مستقل [MES-Varistor-Guide](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Varistor-Guide) منتشر شده بود و اکنون همراه با تمام فایل‌ها، تصاویر، فایل PDF و دارایی‌های گرافیکی در کتابخانه فنی MES گردآوری شده است.

## سرفصل‌های آموزشی

1. معرفی وریستور و نقش آن در حفاظت مدار
2. ساختار MOV و سازوکار دانه‌ها و مرزدانه‌های اکسید روی (ZnO)
3. منحنی مشخصه ولتاژ–جریان (V–I) و نواحی عملکرد
4. پارامترهای مهم دیتاشیت و روش تفسیر آن‌ها
5. مقایسه MOV با دیود TVS و لوله تخلیه گاز (GDT)
6. کاربردها و اصول پیاده‌سازی مدارهای حفاظتی
7. معیارهای انتخاب: ولتاژ کاری پیوسته، ولتاژ کلمپینگ، جریان ضربه‌ای و انرژی
8. مثال عملی انتخاب وریستور برای برق شهر
9. مدل‌های پیشنهادی برای ولتاژهای متداول DC و سیستم سه‌فاز 380 ولت
10. جمع‌بندی، واژه‌نامه و نکات ایمنی

## دریافت مستندات

- 📘 [دانلود راهنمای فارسی وریستور — PDF، نسخه 1.4](./MES-Varistor-Guide-FA%20v1_4.pdf)
- 🖼️ [مشاهده تصاویر و اینفوگرافیک‌های آموزشی](./Images/README.md)
- 🎨 [مشاهده فایل‌های گرافیکی و هویت بصری MES](./Images/GitHub-Assets/README.md)

## چهار معیار اصلی انتخاب وریستور

| پارامتر | مفهوم و نکته انتخاب |
|---|---|
| **MCOV — حداکثر ولتاژ کاری پیوسته** | باید از بیشینه ولتاژ عادی مدار با درنظرگرفتن تلرانس و شرایط شبکه بیشتر باشد. |
| **Clamping Voltage (V₍C₎) — ولتاژ کلمپینگ** | ولتاژ باقی‌مانده روی وریستور هنگام عبور جریان ضربه‌ای است و باید با تحمل ولتاژ تجهیز حفاظت‌شونده سازگار باشد. |
| **Peak Surge Current (Iₚₑₐₖ) — جریان ضربه‌ای بیشینه** | باید از جریان ضربه‌ای مورد انتظار و شکل موج آزمون مربوط بیشتر باشد. |
| **Energy Rating (J) — انرژی قابل جذب** | باید با انرژی، شکل موج گذرا و تعداد تکرار مورد انتظار سازگار باشد. |

علاوه بر این موارد، ولتاژ وریستور در جریان آزمون مشخص (مانند V₁mA)، ظرفیت خازنی، ابعاد دیسک، دمای محیط، فاصله‌های ایزولاسیون و هماهنگی با فیوز یا قطع‌کن حرارتی نیز باید بررسی شوند.

## نکات طراحی و ایمنی

- وریستور معمولاً به‌صورت **موازی با ورودی یا بار حفاظت‌شونده** قرار می‌گیرد.
- ولتاژ کلمپینگ مقدار ثابتی مستقل از جریان نیست و به جریان ضربه‌ای و شکل موج آزمون وابسته است.
- در تجهیزات متصل به برق شهر، هماهنگی MOV با فیوز یا قطع‌کن حرارتی ضروری است؛ خرابی وریستور ممکن است به اتصال کوتاه و افزایش دما منجر شود.
- انتخاب قطعه باید بر اساس دیتاشیت دقیق سازنده و شماره فنی انجام شود. مقایسه اعداد بدون توجه به شکل موج و شرایط آزمون معتبر نیست.
- برای حفاظت در برابر صاعقه و گذراهای پرانرژی، ممکن است طراحی چندمرحله‌ای و هماهنگی MOV، TVS و GDT لازم باشد.
- مثال‌ها و مدل‌های معرفی‌شده جنبه آموزشی دارند و جایگزین ارزیابی ایمنی، استانداردهای محصول و بررسی دیتاشیت قطعه نهایی نیستند.

## تصاویر و دیاگرام‌های راهنما

تصاویر زیر بخشی از مجموعه اینفوگرافیک‌های فارسی راهنمای وریستور هستند. برای مشاهده نسخه کامل، روی هر تصویر کلیک کنید.

<p align="center">
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-00.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-00.jpg" width="30%" alt="معرفی وریستور"></a>
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-01.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-01.jpg" width="30%" alt="ساختار و عملکرد MOV"></a>
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-02.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-02.jpg" width="30%" alt="پارامترهای دیتاشیت"></a>
</p>
<p align="center">
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-03.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-03.jpg" width="30%" alt="ولتاژ کاری و کلمپینگ"></a>
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-04.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-04.jpg" width="30%" alt="جریان ضربه‌ای و انرژی"></a>
  <a href="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-05.jpg"><img src="Images/Varistor%20Protection_%20MES%20Persian%20Infographic-05.jpg" width="30%" alt="ابعاد و قطر وریستور"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Divider">
</p>

## جایگاه در کتابخانه فنی MES

این راهنما در شاخه **Application Notes → Varistor / VDR** قرار دارد. برای دسترسی به سایر منابع فنی، به [MES Technical Library](../../README.md) مراجعه کنید.

## تهیه و تدوین

**معمار الکترونیک صنعت**  
**MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

- تلگرام: [Memar Electronic](https://t.me/Memar_Electronic)
- اینستاگرام: [Memar Electronic](https://www.instagram.com/Memar.Electronic)
- GitHub: [MEMAR-ELECTRONIC-SANAT](https://github.com/MEMAR-ELECTRONIC-SANAT)
- ایمیل: [Memari.h@gmail.com](mailto:Memari.h@gmail.com)

<p align="center">
  <img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/main/Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="140" alt="MES Animated Logo">
</p>
