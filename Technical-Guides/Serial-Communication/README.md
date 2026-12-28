<!-- MES | Serial Communication | Persian RTL -->
<div dir="rtl" align="right">

![MES Technical Library](../../Images/GitHub-Assets/MES-Hero-Banner.svg)

![MES Divider](../../Images/GitHub-Assets/MES-Divider.svg)

# راهنمای ارتباطات سریال | Serial Communication\n\n> [کتابخانه فنی MES | MES Technical Library](https://github.com/MEMAR-ELECTRONIC-SANAT/MES-Technical-Library/blob/main/README.md) · [نمایه پوشه بالادست | Parent index](../README.md)\n\n

این بخش از کتابخانه فنی **معمار الکترونیک صنعت (MES)** به گردآوری منابع مربوط به ارتباطات سریال سیمی، رابط‌های الکتریکی و پروتکل‌های صنعتی اختصاص دارد. هدف، ایجاد مرجعی برای شناخت لایه فیزیکی، انتخاب بستر ارتباطی، طراحی شبکه و پیاده‌سازی ارتباط مطمئن میان تجهیزات است.

> **توجه:** رابط الکتریکی و پروتکل ارتباطی دو مفهوم متفاوت‌اند. برای نمونه، RS-485 مشخصات الکتریکی رابط را تعیین می‌کند، درحالی‌که Modbus RTU قالب تبادل داده را تعریف می‌کند و می‌تواند روی بسترهایی مانند RS-485 اجرا شود.

## فهرست مجموعه‌ها

| موضوع | توضیحات | وضعیت فعلی |
|---|---|---|
| [RS-232 / RS-422 / RS-485](./RS-232-RS-422-RS-485/README.md) | راهنمای رابط‌های سریال ناهم‌زمان، سیگنال‌دهی تک‌سَر و تفاضلی، توپولوژی، خاتمه‌دهی و بایاس | سه PDF فارسی MES، یک کتاب الکترونیکی انگلیسی و تصاویر آموزشی |
| [CAN Bus](./CAN/README.md) | گذرگاه Controller Area Network؛ ارتباط چندگرهی، Arbitration، فریم‌ها و کاربردهای خودرویی/صنعتی | پوشه و README معرفی موجود؛ منابع تکمیلی در انتظار افزودن |
| [Modbus](./Modbus/README.md) | پروتکل صنعتی Modbus شامل گونه‌های RTU و TCP، ساختار پیام و مدل Client/Server | پوشه و README معرفی موجود؛ منابع تکمیلی در انتظار افزودن |

## مسیر مطالعه پیشنهادی

1. ابتدا تفاوت UART، رابط الکتریکی و پروتکل را بشناسید.
2. بر اساس فاصله، نرخ داده، تعداد گره‌ها و محیط نویزی، رابط فیزیکی مناسب را انتخاب کنید.
3. توپولوژی، کابل، امپدانس، خاتمه‌دهی، بایاس و حفاظت را طراحی کنید.
4. سپس پروتکل و ساختار پیام موردنیاز، مانند Modbus، را پیاده‌سازی کنید.
5. برای کاربردهای چندگرهی و بلادرنگ، ویژگی‌های گذرگاه CAN و سازوکار Arbitration را بررسی کنید.

## تصاویر و دیاگرام‌های راهنما

برای مشاهده تصاویر، نمودارها و پیش‌نمایش اسناد هر استاندارد، به README اختصاصی همان مجموعه مراجعه کنید. تصاویر و دیاگرام‌های عمومی برند MES نیز در مسیر [Images/GitHub-Assets](../../Images/GitHub-Assets/) قرار دارند.

![MES Divider](../../Images/GitHub-Assets/MES-Divider.svg)

## تهیه و تدوین

**معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)**

*همراه شما در مسیر طراحی و ساخت مدارهای مطمئن*

[GitHub](https://github.com/MEMAR-ELECTRONIC-SANAT) · [Telegram](https://t.me/Memar_Electronic) · [Instagram](https://www.instagram.com/Memar.Electronic) · [Email](mailto:Memari.h@gmail.com)

</div>

---

![MES Divider](../../Images/GitHub-Assets/MES-Divider.svg)

# Serial Communication

This section of the **MEMAR ELECTRONIC SANAT (MES) Technical Library** collects resources on wired serial communication, electrical interfaces, and industrial protocols. It is intended as a practical reference for understanding physical layers, selecting communication media, designing networks, and implementing reliable links between devices.

> **Important:** An electrical interface and a communication protocol are different concepts. For example, RS-485 specifies electrical interface characteristics, while Modbus RTU defines a data-exchange protocol that can operate over physical layers such as RS-485.

## Collection Index

| Topic | Description | Current status |
|---|---|---|
| [RS-232 / RS-422 / RS-485](./RS-232-RS-422-RS-485/README.md) | Asynchronous serial interfaces, single-ended and differential signaling, topology, termination, and biasing | Three Persian MES PDFs, one English ebook, and educational images |
| [CAN Bus](./CAN/README.md) | Controller Area Network; multi-node communication, arbitration, frames, and automotive/industrial applications | Directory and introductory README available; further resources pending |
| [Modbus](./Modbus/README.md) | Industrial Modbus protocol, including RTU and TCP variants, message structure, and client/server model | Directory and introductory README available; further resources pending |

## Suggested Learning Path

1. Understand the distinction between UART, an electrical interface, and a protocol.
2. Select the physical interface according to distance, data rate, node count, and noise environment.
3. Design the topology, cabling, impedance, termination, biasing, and protection.
4. Implement the required protocol and message structure, such as Modbus.
5. For multi-node and real-time applications, study CAN bus features and its arbitration mechanism.

## Reference Images and Diagrams

For images, diagrams, and document previews, see the README in each topic directory. General MES visual assets are available in [Images/GitHub-Assets](../../Images/GitHub-Assets/).

![MES Divider](../../Images/GitHub-Assets/MES-Divider.svg)

## Prepared by

**MEMAR ELECTRONIC SANAT (MES)**

*Your partner in designing and building reliable circuits.*

[GitHub](https://github.com/MEMAR-ELECTRONIC-SANAT) · [Telegram](https://t.me/Memar_Electronic) · [Instagram](https://www.instagram.com/Memar.Electronic) · [Email](mailto:Memari.h@gmail.com)

![MES Animated Logo](../../Images/GitHub-Assets/MES_Animated_Logo_640x480.svg)
