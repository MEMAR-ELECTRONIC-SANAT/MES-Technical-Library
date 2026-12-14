<!-- MES GitHub License Guide | Bilingual README -->

<p align="center">
  <img src="../../Images/GitHub-Assets/MES-Hero-Banner.svg" width="100%" alt="MEMAR ELECTRONIC SANAT — MES">
</p>

<p align="center">
  <img src="../../Images/GitHub-Assets/MES-Status-Strip.svg" width="100%" alt="MES Technical Library">
</p>

# راهنمای مجوزهای GitHub | GitHub License Guide

<div dir="rtl" align="right">

## معرفی مجموعه

🔍 تا به حال هنگام انتشار یک پروژه در GitHub به گزینه **Add a License** برخورد کرده‌اید و برای انتخاب آن تردید داشته‌اید؟

هر مجوز چه شرایطی دارد؟ تفاوت MIT، Apache، GPL و سایر Licenseها چیست؟ و برای پروژه‌های نرم‌افزاری، الکترونیکی و طراحی PCB کدام مجوز مناسب‌تر است؟

این مجموعه آموزشی پنج‌قسمتی، با زبانی ساده و کاربردی، شما را با مجوزهای متن‌باز (Open Source Licenses) آشنا می‌کند و کمک می‌کند متناسب با ماهیت پروژه و هدف انتشار، مجوز مناسب‌تری انتخاب کنید.

<p align="center">
  <img src="GitHub%20License%20Tutorial%20Series%20Infographic.jpg" width="90%" alt="اینفوگرافیک مجموعه پنج قسمتی آموزش مجوزهای GitHub">
</p>

**مطالعه مجموعه در کانال تلگرام MES:**
[شروع مجموعه — قسمت اول](https://t.me/Memar_Electronic/1255)

## محتوای آموزشی پنج‌قسمتی

### قسمت ۱ از ۵ — مجوز License چیست و چرا در GitHub اهمیت دارد؟

وقتی پروژه‌ای را در GitHub منتشر می‌کنیم، عمومی بودن مخزن (Public Repository) به این معنی نیست که دیگران به‌طور خودکار اجازه استفاده، تغییر یا بازنشر تمام محتویات آن را دارند.

**License** یک سند حقوقی است که شرایط استفاده دیگران از اثر را مشخص می‌کند؛ از جمله:

- امکان استفاده تجاری از پروژه
- اجازه تغییر کدها، طراحی‌ها و فایل‌ها
- شرایط انتشار نسخه‌های تغییر‌یافته
- الزام حفظ نام پدیدآورنده و اعلان‌های حقوقی
- تعهدات مربوط به انتشار کد منبع در مجوزهای متقابل

اگر مجوزی تعیین نشده باشد، حقوق اثر عموماً به‌صورت پیش‌فرض برای پدیدآورنده محفوظ است و مجوز عمومی برای استفاده، تغییر یا بازنشر ایجاد نمی‌شود. بنابراین عمومی بودن مخزن را نباید با آزاد بودن مجوز اشتباه گرفت.

💡 **نکته:** فایل License یک تشریفات در مخزن نیست؛ بلکه چارچوب حقوقی استفاده دیگران از دستاورد فنی شما را تعیین می‌کند.

<p align="center">
  <a href="Part-01.jpg"><img src="Part-01.jpg" width="72%" alt="تصویر آموزشی قسمت اول"></a>
</p>

**مطالعه در تلگرام:** [GitHub License Guide — Part 1](https://t.me/Memar_Electronic/1255)

---

### قسمت ۲ از ۵ — آشنایی با انواع License در GitHub

مجوزهای متن‌باز از نظر میزان آزادی استفاده و تعهداتی که برای استفاده‌کنندگان ایجاد می‌کنند، به چند گروه اصلی تقسیم می‌شوند.

#### ۱. مجوزهای آزاد و آسان‌گیر (Permissive)

این مجوزها معمولاً اجازه استفاده تجاری، تغییر، بازنشر و استفاده از کد در نرم‌افزارهای اختصاصی را می‌دهند؛ مشروط به رعایت اعلان‌ها و شرایط خود مجوز.

- **MIT License:** ساده و کوتاه؛ مناسب بسیاری از پروژه‌های نرم‌افزاری.
- **Apache License 2.0:** مشابه MIT از نظر آزادی استفاده، با مقررات صریح‌تر درباره حقوق اختراع (Patent) و اطلاع‌رسانی.
- **BSD 2-Clause / 3-Clause:** مجوزهای آسان‌گیر با شرایط حفظ اعلان‌های حقوقی و محدودیت‌های مشخص در بندهای خود.

#### ۲. مجوزهای متقابل یا کپی‌لفت (Copyleft)

هدف این مجوزها حفظ آزادی نرم‌افزار در نسخه‌های مشتق‌شده است. تعهدات دقیق به نوع مجوز و نحوه استفاده، تغییر و توزیع بستگی دارد.

- **GPL:** هنگام توزیع نسخه مشتق‌شده مشمول GPL، الزامات کپی‌لفت و ارائه کد منبع مطابق شرایط مجوز اعمال می‌شود.
- **AGPL:** علاوه بر توزیع، سناریوهای مشخص استفاده از نرم‌افزار از طریق شبکه را نیز پوشش می‌دهد.
- **LGPL:** برای برخی کتابخانه‌ها طراحی شده و تعهدات آن به نحوه پیونددهی، تغییر و توزیع وابسته است.
- **MPL 2.0:** کپی‌لفت را عمدتاً در سطح فایل‌های مشمول مجوز اعمال می‌کند.

#### ۳. مجوزهای محتوایی (Creative Commons)

این مجوزها بیشتر برای مقاله‌ها، مستندات، تصاویر و محتوای آموزشی مناسب‌اند:

- **CC BY 4.0:** استفاده و تغییر با الزام انتساب اثر به پدیدآورنده.
- **CC BY-SA 4.0:** انتساب اثر و انتشار اقتباس‌ها تحت شرایط مشابه.
- **CC0:** تلاش برای واگذاری اثر به مالکیت عمومی تا حد مجاز قانون.

⚠️ مجوزهای Creative Commons عموماً برای محتوا و مستندات مناسب‌اند، نه برای کد نرم‌افزار؛ برای نرم‌افزار بهتر است از مجوزهای تخصصی نرم‌افزاری استفاده شود.

💡 **جمع‌بندی:** مجوزهای Permissive آزادی بیشتری در ترکیب و استفاده مجدد فراهم می‌کنند؛ مجوزهای Copyleft می‌کوشند آزادی‌های متن‌باز را در نسخه‌های مشتق‌شده نیز حفظ کنند.

<p align="center">
  <a href="Part-02.jpg"><img src="Part-02.jpg" width="72%" alt="تصویر آموزشی قسمت دوم"></a>
</p>

**مطالعه در تلگرام:** [GitHub License Guide — Part 2](https://t.me/Memar_Electronic/1256)

---

### قسمت ۳ از ۵ — تفاوت MIT، Apache، GPL و سایر Licenseها چیست؟

برای انتخاب License لازم نیست تمام متن حقوقی مجوزها را حفظ کنیم؛ اما باید تفاوت تعهدات اصلی آن‌ها را بشناسیم.

#### مقایسه کلی مجوزهای شناخته‌شده

| مجوز | استفاده تجاری | تغییر و بازنشر | تعهدات مهم هنگام توزیع |
|---|---|---|---|
| MIT | مجاز | مجاز | حفظ متن مجوز و اعلان حق نشر |
| Apache 2.0 | مجاز | مجاز | حفظ اعلان‌ها، ذکر تغییرات و رعایت بندهای Patent |
| BSD | مجاز | مجاز | حفظ اعلان‌های حقوقی و رعایت شروط نسخه انتخابی |
| GPL | مجاز | مجاز | در توزیع اثر مشتق‌شده مشمول، رعایت کپی‌لفت و دسترسی به کد منبع |
| AGPL | مجاز | مجاز | تعهدات GPL و الزامات ویژه تعامل شبکه‌ای طبق متن مجوز |
| LGPL | مجاز | مجاز | شرایط ویژه کتابخانه، تغییرات و نحوه پیونددهی/توزیع |
| MPL 2.0 | مجاز | مجاز | الزامات کد منبع برای فایل‌های مشمول MPL |

#### تفاوت MIT و Apache 2.0

هر دو مجوز آسان‌گیر هستند و امکان استفاده تجاری، تغییر و بازنشر را فراهم می‌کنند؛ اما Apache 2.0 مقررات صریح‌تری درباره اعطای حقوق اختراع (Patent License)، خاتمه برخی حقوق در صورت طرح دعوای اختراع و حفظ اعلان‌ها دارد. بنابراین در پروژه‌هایی که موضوع Patent اهمیت دارد، بررسی Apache 2.0 می‌تواند مفید باشد.

#### آیا GPL مانع استفاده تجاری است؟

خیر. استفاده تجاری از نرم‌افزار GPL مجاز است. نکته مهم این است که هنگام توزیع نسخه مشتق‌شده مشمول GPL، باید تعهدات مجوز از جمله ارائه کد منبع متناظر و حفظ آزادی‌های مقرر در GPL رعایت شود. صرف استفاده داخلی یا اجرای نرم‌افزار، لزوماً همان تعهدات توزیع را ایجاد نمی‌کند.

#### تفاوت اصلی در یک نگاه

- **MIT / Apache:** مجوزهای آسان‌گیر؛ امکان استفاده در پروژه‌های اختصاصی نیز وجود دارد.
- **GPL:** حفظ آزادی نرم‌افزار در نسخه‌های مشتق‌شده‌ای که توزیع می‌شوند.
- **AGPL:** پوشش برخی سناریوهای ارائه نرم‌افزار از طریق شبکه.
- **LGPL:** مجوزی با شرایط خاص برای کتابخانه‌ها.
- **MPL:** کپی‌لفت در سطح فایل‌های مشمول مجوز.

<p align="center">
  <a href="Part-03.jpg"><img src="Part-03.jpg" width="72%" alt="تصویر آموزشی قسمت سوم"></a>
</p>
<p align="center">
  <a href="Comp%20License-01.png"><img src="Comp%20License-01.png" width="48%" alt="جدول مقایسه مجوزها — تصویر اول"></a>
  <a href="Comp%20License-02.png"><img src="Comp%20License-02.png" width="48%" alt="جدول مقایسه مجوزها — تصویر دوم"></a>
</p>

**مطالعه در تلگرام:** [GitHub License Guide — Part 3](https://t.me/Memar_Electronic/1263)

---

### قسمت ۴ از ۵ — برای پروژه‌های الکترونیکی و سخت‌افزاری چه License انتخاب کنیم؟

یک مخزن الکترونیکی ممکن است ترکیبی از محتواهای متفاوت باشد:

- فایل‌های شماتیک (Schematic)
- طراحی PCB و فایل‌های ساخت
- فایل‌های سه‌بعدی و مکانیکی
- کد Firmware و نرم‌افزار
- کتابخانه قطعات
- مستندات، مقاله‌ها، تصاویر و دیاگرام‌ها

همه این اجزا الزاماً نباید تحت یک مجوز قرار بگیرند.

#### ۱. کد نرم‌افزار و Firmware

- **MIT:** برای انتشار ساده و آسان‌گیر.
- **Apache 2.0:** برای پروژه‌هایی که مقررات Patent و اعلان تغییرات اهمیت دارند.
- **GPL:** برای حفظ شرایط کپی‌لفت در نسخه‌های مشتق‌شده توزیع‌شده.

#### ۲. طراحی سخت‌افزار و PCB

برای سخت‌افزار متن‌باز (Open Hardware)، خانواده **CERN Open Hardware Licence 2.0 (CERN-OHL-2.0)** گزینه‌ای تخصصی است:

- **CERN-OHL-P-2.0:** نوع آسان‌گیر (Permissive).
- **CERN-OHL-W-2.0:** نوع متقابل ضعیف (Weakly Reciprocal).
- **CERN-OHL-S-2.0:** نوع متقابل قوی (Strongly Reciprocal).

این خانواده برای انتشار مستندات طراحی سخت‌افزار مانند شماتیک، PCB و اطلاعات لازم برای ساخت و بازتولید طراحی در نظر گرفته شده است. انتخاب نسخه مناسب به میزان آزادی و تعهد متقابلی بستگی دارد که طراح می‌خواهد اعمال کند.

#### ۳. مستندات و محتوای آموزشی

- **CC BY 4.0:** انتشار، استفاده و بازنشر محتوا با الزام ذکر منبع.
- **CC BY-SA 4.0:** علاوه بر انتساب، انتشار اقتباس‌ها تحت شرایط مشابه.

#### ۴. فونت‌ها و فایل‌های جانبی

فونت‌ها، تصاویر، مدل‌های سه‌بعدی و کتابخانه‌های شخص ثالث ممکن است مجوز مستقل داشته باشند. برای نمونه، فونت‌های منتشرشده تحت **SIL Open Font License (OFL)** باید مطابق شرایط همان مجوز استفاده و بازنشر شوند.

#### ساختار پیشنهادی مجوز برای یک پروژه الکترونیکی

| بخش پروژه | گزینه‌های قابل بررسی |
|---|---|
| Firmware / Software | MIT یا Apache 2.0 یا GPL |
| PCB و شماتیک | CERN-OHL-P-2.0 یا CERN-OHL-W-2.0 یا CERN-OHL-S-2.0 |
| مستندات آموزشی | CC BY 4.0 یا CC BY-SA 4.0 |
| فونت و کتابخانه خارجی | مجوز اصلی هر منبع |

⚠️ این پیشنهادها برای محتوای اصیل پروژه هستند و نمی‌توانند مجوز فایل‌های متعلق به دیگران را تغییر دهند. پیش از انتشار، منشأ هر فایل و مجوز آن را جداگانه بررسی کنید.

<p align="center">
  <a href="Part-4.jpg"><img src="Part-4.jpg" width="72%" alt="تصویر آموزشی قسمت چهارم"></a>
</p>

**مطالعه در تلگرام:** [GitHub License Guide — Part 4](https://t.me/Memar_Electronic/1266)

---

### قسمت ۵ از ۵ — چگونه License مناسب پروژه خود را انتخاب کنیم؟

انتخاب مجوز به ماهیت پروژه، هدف انتشار و حقوقی بستگی دارد که می‌خواهیم حفظ کنیم.

| هدف انتشار | مجوزهایی که می‌توان بررسی کرد |
|---|---|
| اجازه استفاده، تغییر و بازنشر با محدودیت‌های حداقلی | MIT یا Apache 2.0 |
| حفظ آزادی نسخه‌های مشتق‌شده نرم‌افزار هنگام توزیع | GPL |
| پوشش تعهدات متن‌باز در سناریوهای مشخص استفاده شبکه‌ای | AGPL |
| انتشار کتابخانه با تعهدات خاص و محدودتر از GPL | LGPL |
| حفظ شرایط متن‌باز در سطح فایل‌های مشخص | MPL 2.0 |
| انتشار طراحی سخت‌افزار و PCB | خانواده CERN-OHL-2.0 |
| انتشار مقاله، آموزش و مستندات | CC BY 4.0 یا CC BY-SA 4.0 |

#### پنج نکته مهم پیش از انتشار پروژه در GitHub

۱. اگر پروژه از مخزن دیگری Fork شده است، ابتدا مجوز مخزن اصلی و شرایط استفاده از تمام اجزای آن را بررسی کنید.

۲. افزودن یک فایل LICENSE جدید، به‌تنهایی مجوز کدها و فایل‌های متعلق به پروژه اصلی یا اشخاص دیگر را تغییر نمی‌دهد.

۳. اگر از کتابخانه‌ها، فونت‌ها، تصاویر، مدل‌ها یا فایل‌های شخص ثالث استفاده می‌کنید، شرایط مجوز هر منبع را رعایت کنید.

۴. نام و لوگوی تجاری شما لزوماً تحت مجوز نرم‌افزار آزاد قرار نمی‌گیرد. مجوزهایی مانند MIT یا Apache 2.0 به‌تنهایی مجوز استفاده از علامت تجاری را اعطا نمی‌کنند.

۵. در پروژه‌های چندبخشی، در صورت نیاز برای اجزای مختلف مجوزهای جداگانه تعیین کنید و از فایل‌هایی مانند `THIRD_PARTY_NOTICES` یا پوشه `LICENSES` برای ثبت مجوزها و اعلان‌های اشخاص ثالث استفاده کنید.

#### منابع مفید برای بررسی و انتخاب License

- [Choose a License](https://choosealicense.com/) — راهنمای انتخاب مجوز
- [Open Source Initiative — Licenses](https://opensource.org/licenses) — فهرست مجوزهای متن‌باز
- [SPDX License List](https://spdx.org/licenses/) — شناسه‌ها و فهرست استاندارد مجوزها
- [CERN Open Hardware Licence](https://ohwr.org/cern_ohl_w_v2.txt) — متن مجوز سخت‌افزار متن‌باز
- [GitHub Docs — Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) — راهنمای رسمی GitHub

💡 **جمع‌بندی نهایی:** انتخاب License یعنی مشخص کنیم دیگران تحت چه شرایطی می‌توانند از نتیجه کار ما استفاده کنند. مجوز مناسب باید با ماهیت پروژه، هدف انتشار و حقوقی که می‌خواهیم حفظ کنیم هماهنگ باشد.

**پیش از انتشار هر پروژه در GitHub، برای آن یک مجوز روشن و متناسب انتخاب کنیم.**

<p align="center">
  <a href="Part-05.jpg"><img src="Part-05.jpg" width="72%" alt="تصویر آموزشی قسمت پنجم"></a>
</p>

**مطالعه در تلگرام:** [GitHub License Guide — Part 5](https://t.me/Memar_Electronic/1283)

## دریافت نسخه کامل راهنما

- [نسخه PDF فارسی — MES GitHub License Guide](MES_GitHub_License_Guide_FA.pdf)
- [نسخه HTML فارسی — مطالعه در مرورگر](MES_GitHub_License_Guide_FA.html)
- [اینفوگرافیک مجموعه پنج‌قسمتی](GitHub%20License%20Tutorial%20Series%20Infographic.jpg)

## نکته حقوقی

این مجموعه با هدف آموزش عمومی و آشنایی فنی با مجوزها تهیه شده است و مشاوره حقوقی محسوب نمی‌شود. متن کامل هر مجوز، قوانین قابل اعمال و شرایط خاص پروژه باید پیش از انتشار یا استفاده تجاری بررسی شوند. جدول‌ها و پیشنهادها خلاصه آموزشی‌اند و جایگزین متن رسمی مجوز نیستند.

## برچسب‌ها

#GitHub #License #OpenSource #MIT #Apache #GPL #AGPL #CERN_OHL #CreativeCommons #GitHubTutorial #MES

</div>

---

<div dir="ltr" align="left">

## About This Collection

Have you ever encountered **Add a License** while publishing a GitHub project and wondered which license to choose?

What does each license allow? How do MIT, Apache, GPL, and other licenses differ? Which license should be considered for software, electronics, firmware, and PCB design projects?

This five-part educational series introduces Open Source Licenses in a practical way and explains how to select a license based on the type of project and its distribution goals.

<p align="center">
  <img src="GitHub%20License%20Tutorial%20Series%20Infographic.jpg" width="90%" alt="Five-part GitHub License tutorial infographic">
</p>

**Read the series on the MES Telegram channel:** [Start with Part 1](https://t.me/Memar_Electronic/1255)

## Five-Part Learning Series

### Part 1 of 5 — What Is a License and Why Does It Matter on GitHub?

Making a repository public does not automatically grant everyone permission to use, modify, or redistribute its contents.

A **License** is a legal instrument that defines the permissions and conditions under which others may use a project. Depending on the license, it may address:

- Commercial use
- Modification of source code, designs, and files
- Redistribution of original or modified versions
- Preservation of copyright and attribution notices
- Source-code availability obligations under certain copyleft licenses

When no license is provided, copyright and other applicable rights generally remain with the author. Public visibility should not be confused with permission to reuse or redistribute a work.

💡 A license is not merely a repository decoration; it defines the legal framework for reuse of the project.

<p align="center">
  <a href="Part-01.jpg"><img src="Part-01.jpg" width="72%" alt="Part 1 illustration"></a>
</p>

**Telegram:** [GitHub License Guide — Part 1](https://t.me/Memar_Electronic/1255)

---

### Part 2 of 5 — Main Types of GitHub Licenses

Open-source licenses can be grouped by the freedoms they grant and the obligations they impose.

#### 1. Permissive Licenses

Permissive licenses generally allow commercial use, modification, redistribution, and incorporation into proprietary software, subject to their specific notice and license conditions.

- **MIT License:** A short, simple license suitable for many software projects.
- **Apache License 2.0:** A permissive license with explicit patent provisions and additional notice requirements.
- **BSD 2-Clause / 3-Clause:** Permissive licenses requiring preservation of specified legal notices and compliance with their respective conditions.

#### 2. Copyleft Licenses

Copyleft licenses aim to preserve specified freedoms in covered derivative works. The exact obligations depend on the license and on how the software is modified, used, and conveyed.

- **GPL:** When distributing a covered derivative work, the applicable copyleft and corresponding-source requirements must be followed.
- **AGPL:** Extends copyleft obligations to defined network-interaction scenarios.
- **LGPL:** Designed for certain library use cases, with obligations depending on linking, modification, and distribution.
- **MPL 2.0:** Applies its copyleft requirements primarily at the level of covered files.

#### 3. Content Licenses — Creative Commons

Creative Commons licenses are generally intended for articles, documentation, images, and educational content:

- **CC BY 4.0:** Reuse and adaptation are allowed with attribution.
- **CC BY-SA 4.0:** Adaptations must be shared under the same or compatible terms, in addition to attribution.
- **CC0:** A dedication to the public domain to the fullest extent permitted by law.

⚠️ Creative Commons licenses are generally not recommended for software source code. Software-specific licenses are better suited to software-related rights and conditions.

💡 **Summary:** Permissive licenses provide broad reuse flexibility, while copyleft licenses seek to preserve specified freedoms in covered derivative works.

<p align="center">
  <a href="Part-02.jpg"><img src="Part-02.jpg" width="72%" alt="Part 2 illustration"></a>
</p>

**Telegram:** [GitHub License Guide — Part 2](https://t.me/Memar_Electronic/1256)

---

### Part 3 of 5 — MIT vs. Apache vs. GPL: What Are the Differences?

You do not need to memorize every legal clause to choose a license, but you should understand the main differences in their obligations.

#### High-Level License Comparison

| License | Commercial use | Modification and redistribution | Key obligations when distributing |
|---|---|---|---|
| MIT | Allowed | Allowed | Preserve copyright and license notices |
| Apache 2.0 | Allowed | Allowed | Preserve notices, identify changes, comply with patent terms |
| BSD | Allowed | Allowed | Preserve required notices and comply with the selected BSD variant |
| GPL | Allowed | Allowed | Copyleft and corresponding-source obligations for covered distributed derivatives |
| AGPL | Allowed | Allowed | GPL obligations plus defined network-source requirements |
| LGPL | Allowed | Allowed | Special conditions for libraries, modifications, and linking/distribution |
| MPL 2.0 | Allowed | Allowed | Source obligations for files covered by MPL |

#### MIT vs. Apache 2.0

Both are permissive and allow commercial use, modification, and redistribution. Apache 2.0, however, contains more explicit patent-license provisions, patent-litigation termination language, and notice requirements. Where patent rights are important, Apache 2.0 may deserve closer consideration.

#### Does GPL Prohibit Commercial Use?

No. Commercial use of GPL-licensed software is allowed. The important distinction is that distributing a covered derivative work triggers obligations such as providing the corresponding source code and preserving the freedoms required by the GPL. Merely running software internally is not necessarily the same as distributing it.

#### The Main Distinction

- **MIT / Apache:** Permissive licenses that can also be used in proprietary projects.
- **GPL:** Preserves copyleft conditions for covered distributed derivatives.
- **AGPL:** Addresses specified network-use scenarios.
- **LGPL:** Provides a library-oriented license with specific conditions.
- **MPL:** Applies copyleft primarily to covered files.

<p align="center">
  <a href="Part-03.jpg"><img src="Part-03.jpg" width="72%" alt="Part 3 illustration"></a>
</p>
<p align="center">
  <a href="Comp%20License-01.png"><img src="Comp%20License-01.png" width="48%" alt="License comparison image 1"></a>
  <a href="Comp%20License-02.png"><img src="Comp%20License-02.png" width="48%" alt="License comparison image 2"></a>
</p>

**Telegram:** [GitHub License Guide — Part 3](https://t.me/Memar_Electronic/1263)

---

### Part 4 of 5 — Which License Should You Choose for Electronics and Hardware Projects?

An electronics repository may contain several types of work:

- Schematics
- PCB layouts and manufacturing files
- 3D and mechanical design files
- Firmware and software
- Component libraries
- Documentation, articles, images, and diagrams

These different components do not necessarily need to be distributed under a single license.

#### 1. Software and Firmware

- **MIT:** A straightforward permissive option.
- **Apache 2.0:** Worth considering when patent provisions and change notices matter.
- **GPL:** Suitable when you want copyleft conditions to apply to covered distributed derivatives.

#### 2. Hardware and PCB Design

For Open Hardware, the **CERN Open Hardware Licence 2.0 (CERN-OHL-2.0)** family is a hardware-oriented option:

- **CERN-OHL-P-2.0:** Permissive.
- **CERN-OHL-W-2.0:** Weakly reciprocal.
- **CERN-OHL-S-2.0:** Strongly reciprocal.

This family is designed for hardware design documentation, such as schematics, PCB layouts, and information needed to manufacture and reproduce a design. The appropriate variant depends on the desired level of reuse freedom and reciprocity.

#### 3. Documentation and Educational Content

- **CC BY 4.0:** Allows reuse and redistribution with attribution.
- **CC BY-SA 4.0:** Requires adaptations to be shared under the same or compatible terms, with attribution.

#### 4. Fonts and Third-Party Assets

Fonts, images, 3D models, and external libraries may have their own licenses. For example, fonts distributed under the **SIL Open Font License (OFL)** must be used and redistributed according to that license.

#### Suggested License Structure for an Electronics Project

| Project component | Options to consider |
|---|---|
| Firmware / Software | MIT, Apache 2.0, or GPL |
| PCB and schematics | CERN-OHL-P-2.0, CERN-OHL-W-2.0, or CERN-OHL-S-2.0 |
| Educational documentation | CC BY 4.0 or CC BY-SA 4.0 |
| External fonts and libraries | The original license of each resource |

⚠️ These suggestions apply to original project materials. They do not change the license of files owned by third parties. Verify the origin and license of each included file before redistribution.

<p align="center">
  <a href="Part-4.jpg"><img src="Part-4.jpg" width="72%" alt="Part 4 illustration"></a>
</p>

**Telegram:** [GitHub License Guide — Part 4](https://t.me/Memar_Electronic/1266)

---

### Part 5 of 5 — How Do You Choose the Right License?

The right license depends on the nature of the project, its distribution goals, and the rights you want to preserve.

| Distribution goal | Licenses to consider |
|---|---|
| Broad reuse, modification, and redistribution | MIT or Apache 2.0 |
| Preserve freedoms in covered distributed derivatives | GPL |
| Address defined network-use scenarios | AGPL |
| Library use cases with specific, more limited copyleft conditions | LGPL |
| Preserve open-source conditions at file level | MPL 2.0 |
| Open hardware and PCB designs | CERN-OHL-2.0 family |
| Articles, tutorials, and documentation | CC BY 4.0 or CC BY-SA 4.0 |

#### Five Things to Check Before Publishing on GitHub

1. If your project is a fork, review the upstream repository's license and the terms covering all included components.
2. Adding a new LICENSE file does not, by itself, change the license of upstream or third-party materials.
3. Check the licenses of external libraries, fonts, images, models, and other assets.
4. Your project name and logo are not necessarily covered by its open-source software license. Licenses such as MIT and Apache 2.0 do not automatically grant trademark rights.
5. For projects containing multiple types of material, consider separate licenses where appropriate and maintain a `THIRD_PARTY_NOTICES` file or a `LICENSES` directory.

#### Useful License Resources

- [Choose a License](https://choosealicense.com/) — License selection guide
- [Open Source Initiative — Licenses](https://opensource.org/licenses) — Open-source license information
- [SPDX License List](https://spdx.org/licenses/) — Standardized license identifiers and texts
- [CERN Open Hardware Licence](https://ohwr.org/cern_ohl_w_v2.txt) — Open hardware license
- [GitHub Docs — Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) — Official GitHub documentation

💡 **Final takeaway:** Choosing a license means defining how others may use your work. The license should match the project's nature, distribution goals, and the rights you intend to preserve.

**Choose a clear and appropriate license before publishing a project on GitHub.**

<p align="center">
  <a href="Part-05.jpg"><img src="Part-05.jpg" width="72%" alt="Part 5 illustration"></a>
</p>

**Telegram:** [GitHub License Guide — Part 5](https://t.me/Memar_Electronic/1283)

## Download the Complete Guide

- [Persian PDF edition](MES_GitHub_License_Guide_FA.pdf)
- [Persian HTML edition](MES_GitHub_License_Guide_FA.html)
- [Five-part series infographic](GitHub%20License%20Tutorial%20Series%20Infographic.jpg)

## Legal Notice

This collection is intended for general educational and technical awareness and does not constitute legal advice. Review the complete license text, applicable law, and project-specific circumstances before publishing or commercially using a project. Comparison tables and recommendations are educational summaries, not substitutes for the official license terms.

## Tags

#GitHub #License #OpenSource #MIT #Apache #GPL #AGPL #CERN_OHL #CreativeCommons #GitHubTutorial #MES

</div>

---

<p align="center">
  <img src="../../Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES divider">
</p>

## تهیه و تدوین | Prepared by

<div align="center">

**معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

[GitHub](https://github.com/MEMAR-ELECTRONIC-SANAT) · [Telegram](https://t.me/Memar_Electronic) · [Instagram](https://www.instagram.com/Memar.Electronic) · [Email](mailto:Memari.h@gmail.com)

</div>

<p align="center">
  <img src="../../Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="240" alt="MES Animated Logo">
</p>
