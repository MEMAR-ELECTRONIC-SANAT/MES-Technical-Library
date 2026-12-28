<!-- MES | Persian section | RTL -->
<div dir="rtl" align="right">

![MES Technical Library](../../../Images/GitHub-Assets/MES-Hero-Banner.svg)

![MES Divider](../../../Images/GitHub-Assets/MES-Divider.svg)

# راهنمای ارتباط سریال RS-232، RS-422 و RS-485\n\n> [کتابخانه فنی MES | MES Technical Library](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/blob/main/README.md) · [نمایه پوشه بالادست | Parent index](../README.md)\n\n

این بخش از **کتابخانه فنی معمار الکترونیک صنعت (MES)** به معرفی و بررسی سه استاندارد پرکاربرد رابط سریال **RS-232، RS-422 و RS-485** می‌پردازد. محتوای این مجموعه برای شناخت لایه الکتریکی ارتباط، انتخاب رابط مناسب و طراحی اتصالات قابل‌اعتماد در سامانه‌های嵌ه‌شده و صنعتی گردآوری شده است.

> **نکته فنی:** RS-232، RS-422 و RS-485 استانداردهای رابط الکتریکی هستند و به‌تنهایی پروتکل ارتباطی یا قالب پیام را تعریف نمی‌کنند. پروتکل‌هایی مانند Modbus RTU می‌توانند بر بستر یک رابط مناسب اجرا شوند.

## معرفی مجموعه

در این پوشه، نسخه فارسی MES در سه بخش و همچنین یک مرجع انگلیسی قرار گرفته است:

| نوع سند | فایل | توضیحات |
|---|---|---|
| راهنمای فارسی MES – بخش ۱ | [MES-RS48-FA Part1 v1_0.pdf](MES-RS48-FA%20Part1%20v1_0.pdf) | بخش نخست مجموعه فارسی |
| راهنمای فارسی MES – بخش ۲ | [MES-RS4852-FA Part12 v1_0.pdf](MES-RS4852-FA%20Part12%20v1_0.pdf) | بخش دوم مجموعه فارسی |
| راهنمای فارسی MES – بخش ۳ | [MES-RS4853-FA Part3 v1_0.pdf](MES-RS4853-FA%20Part3%20v1_0.pdf) | بخش سوم مجموعه فارسی |
| مرجع انگلیسی | [RS485_Explained_ebook.pdf](RS485_Explained_ebook.pdf) | کتاب الکترونیکی انگلیسی درباره RS-232، RS-422 و RS-485 |

## موضوعات فنی مجموعه

- مروری بر UART و تفاوت آن با استانداردهای رابط الکتریکی
- محدودیت‌های انتقال داده UART روی کابل‌های بلند
- ساختار و ویژگی‌های سیگنال‌دهی تک‌سَر (Single-Ended) در RS-232
- مفهوم سیگنال‌دهی تفاضلی (Differential Signaling) در RS-422 و RS-485
- توپولوژی اتصال، تعداد فرستنده‌ها و گیرنده‌ها و حالت‌های ارتباطی
- ارتباط نیمه‌دوطرفه (Half-Duplex) و تمام‌دوطرفه (Full-Duplex)
- کابل زوج‌تابیده، امپدانس مشخصه و مقاومت خاتمه (Termination)
- مقاومت‌های بایاس (Biasing) و وضعیت Fail-Safe در گذرگاه RS-485
- کنترل پایه Driver Enable (DE) و زمان‌بندی آزادسازی گذرگاه
- زمین مرجع، ایزولاسیون و حفاظت در برابر اضافه‌ولتاژ و نویز
- بررسی و عیب‌یابی عملی لینک ارتباطی

## تصاویر و دیاگرام‌های راهنما

### معرفی مرجع انگلیسی

![RS-232 to RS-485 Explained](RS-232%20to%20RS-485%20Explained.jpg)

### مقایسه استانداردهای سریال

![Serial Standards — RS-232, RS-422 and RS-485](Serial%20Standards_%20RS-232,%20RS-422,%20RS-485.jpg)

### مجموعه فارسی MES

<div align="center">

| بخش اول | بخش دوم | بخش سوم |
|:---:|:---:|:---:|
| ![اطلاعات بخش اول](Info%20MES-RS485-FA%20Part1%20v1_0.jpg) | ![اطلاعات بخش دوم](Info%20MES-RS485-FA%20Part2%20v1_0.jpg) | ![اطلاعات بخش سوم](Info%20MES-RS485-FA%20Part3%20v1_0.jpg) |

</div>

## نکات کاربردی هنگام طراحی

1. **انتخاب استاندارد:** نوع رابط را با توجه به فاصله، نرخ داده، تعداد گره‌ها، توپولوژی و شرایط نویزی محیط انتخاب کنید.
2. **کابل و توپولوژی:** در شبکه‌های RS-485، آرایش باس و انشعاب‌ها را با دقت طراحی کنید و از ایجاد شاخه‌های بلند و غیرضروری بپرهیزید.
3. **خاتمه‌دهی:** مقاومت خاتمه باید با امپدانس مشخصه کابل و شرایط واقعی خط سازگار باشد؛ استفاده بی‌دلیل از مقاومت خاتمه می‌تواند بار اضافی ایجاد کند.
4. **بایاس و حالت بیکار:** وضعیت خطوط در زمان نبود ارسال باید مشخص باشد تا گیرنده در حالت شناور قرار نگیرد.
5. **کنترل فرستنده:** در ارتباط نیمه‌دوطرفه، زمان فعال و غیرفعال‌کردن DE باید با پایان واقعی ارسال UART هماهنگ باشد.
6. **حفاظت و ایزولاسیون:** اختلاف پتانسیل زمین، تخلیه الکترواستاتیکی و گذراهای الکتریکی را در طراحی صنعتی در نظر بگیرید.

> مقادیر مقاومت‌ها، محدودیت طول کابل و نرخ داده، به ترنسیور، کابل، توپولوژی و شرایط نصب وابسته‌اند. برای طراحی نهایی، دیتاشیت قطعه و مستندات استاندارد مربوط را مبنا قرار دهید.

## منابع و حقوق نشر

- **نسخه فارسی MES:** ترجمه و تدوین فارسی در سه بخش؛ فایل‌های موجود در همین پوشه.
- **مرجع انگلیسی:** *RS-232, RS-422 and RS-485 Explained*، منتشرشده توسط Inside Embedded / Polezero. این کتاب الکترونیکی مباحث UART، سیگنال‌دهی تفاضلی، خاتمه‌دهی، بایاس، زمان‌بندی DE و بررسی لینک را پوشش می‌دهد.
- [صفحه منابع و کتاب‌های الکترونیکی Inside Embedded](https://polezero0.com/free-resources/)
- [راهنمای انتخاب و استفاده از استانداردهای RS-232، RS-422 و RS-485 – Analog Devices](https://www.analog.com/en/resources/technical-articles/guide-to-selecting-and-using-rs232-rs422-and-rs485-serial-data-standards.html)

> پیش از بازنشر یا توزیع عمومی فایل‌های منبع انگلیسی یا ترجمه آن‌ها، شرایط مجوز و حقوق نشر را بررسی کنید. ذکر نام منبع به‌تنهایی مجوز بازنشر محسوب نمی‌شود.

## تهیه و تدوین

**معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)**

*همراه شما در مسیر طراحی و ساخت مدارهای مطمئن*

[GitHub](https://github.com/MEMAR-ELECTRONIC-SANAT) · [Telegram](https://t.me/Memar_Electronic) · [Instagram](https://www.instagram.com/Memar.Electronic) · [Email](mailto:Memari.h@gmail.com)

</div>

---

<!-- MES | English section | LTR -->

![MES Divider](../../../Images/GitHub-Assets/MES-Divider.svg)

# RS-232, RS-422 and RS-485 Serial Communication

This section of the **MEMAR ELECTRONIC SANAT (MES) Technical Library** covers three widely used serial electrical interface standards: **RS-232, RS-422 and RS-485**. It brings together Persian MES documentation and an English reference for understanding physical-layer signaling, selecting an appropriate interface, and designing reliable serial links for embedded and industrial systems.

> **Technical note:** RS-232, RS-422 and RS-485 define electrical interface characteristics. They do not, by themselves, define a communication protocol or message format. Protocols such as Modbus RTU can operate over a suitable physical interface.

## Document Collection

This directory contains the three-part Persian MES guide and an English reference ebook:

| Document | File | Description |
|---|---|---|
| MES Persian Guide – Part 1 | [MES-RS48-FA Part1 v1_0.pdf](MES-RS48-FA%20Part1%20v1_0.pdf) | First part of the Persian guide |
| MES Persian Guide – Part 2 | [MES-RS4852-FA Part12 v1_0.pdf](MES-RS4852-FA%20Part12%20v1_0.pdf) | Second part of the Persian guide |
| MES Persian Guide – Part 3 | [MES-RS4853-FA Part3 v1_0.pdf](MES-RS4853-FA%20Part3%20v1_0.pdf) | Third part of the Persian guide |
| English Reference | [RS485_Explained_ebook.pdf](RS485_Explained_ebook.pdf) | English ebook covering RS-232, RS-422 and RS-485 |

## Technical Topics

- UART fundamentals and the distinction between UART and electrical interface standards
- Why ordinary UART signaling becomes unreliable over long cables
- Single-ended signaling and RS-232 characteristics
- Differential signaling used by RS-422 and RS-485
- Network topologies, transmitter/receiver configurations and communication modes
- Half-duplex and full-duplex operation
- Twisted-pair cabling, characteristic impedance and termination
- RS-485 biasing and fail-safe idle states
- Driver Enable (DE) control and bus-release timing
- Signal reference, isolation, transient protection and noise considerations
- Practical link verification and troubleshooting

## Reference Images and Diagrams

### English Reference

![RS-232 to RS-485 Explained](RS-232%20to%20RS-485%20Explained.jpg)

### Serial Standards Comparison

![Serial Standards — RS-232, RS-422 and RS-485](Serial%20Standards_%20RS-232,%20RS-422,%20RS-485.jpg)

### MES Persian Guide

<div align="center">

| Part 1 | Part 2 | Part 3 |
|:---:|:---:|:---:|
| ![Part 1 information](Info%20MES-RS485-FA%20Part1%20v1_0.jpg) | ![Part 2 information](Info%20MES-RS485-FA%20Part2%20v1_0.jpg) | ![Part 3 information](Info%20MES-RS485-FA%20Part3%20v1_0.jpg) |

</div>

## Practical Design Considerations

1. **Interface selection:** Consider cable length, data rate, node count, topology and the electrical noise environment.
2. **Cable and topology:** For RS-485 networks, plan the bus layout carefully and avoid unnecessarily long stubs.
3. **Termination:** Select termination according to the cable's characteristic impedance and the actual line conditions. Unnecessary termination adds load to the driver.
4. **Biasing and idle state:** Ensure that the bus has a defined state when no transmitter is active.
5. **Driver control:** In half-duplex operation, coordinate DE de-assertion with the actual completion of UART transmission.
6. **Protection and isolation:** Account for ground-potential differences, electrostatic discharge and electrical transients in industrial installations.

> Cable-length and data-rate limits, as well as resistor values, depend on the transceiver, cable, topology and installation conditions. Use the selected device datasheet and the applicable standard for the final design.

## References and Copyright

- **MES Persian edition:** A Persian guide prepared and edited in three parts; the files are available in this directory.
- **English reference:** *RS-232, RS-422 and RS-485 Explained* by Inside Embedded / Polezero. The ebook covers UART, differential signaling, termination, biasing, DE timing and link verification.
- [Inside Embedded – Free Resources and Ebooks](https://polezero0.com/free-resources/)
- [Analog Devices – Guide to Selecting and Using RS-232, RS-422 and RS-485 Serial Data Standards](https://www.analog.com/en/resources/technical-articles/guide-to-selecting-and-using-rs232-rs422-and-rs485-serial-data-standards.html)

> Check the applicable licenses and copyright terms before redistributing the original English files or translations. Attribution alone does not grant republication rights.

## Prepared by

**MEMAR ELECTRONIC SANAT (MES)**

*Your partner in designing and building reliable circuits.*

[GitHub](https://github.com/MEMAR-ELECTRONIC-SANAT) · [Telegram](https://t.me/Memar_Electronic) · [Instagram](https://www.instagram.com/Memar.Electronic) · [Email](mailto:Memari.h@gmail.com)

![MES Animated Logo](../../../Images/GitHub-Assets/MES_Animated_Logo_640x480.svg)
