# 📦 ChilaBoard Altium Library

### Comprehensive Altium Designer Library with 5,000+ Components, IPC-Compliant Footprints & 3D STEP Models
### کتابخانه جامع آلتیوم دیزاینر شامل بیش از ۵,۰۰۰ قطعه الکترونیکی، فوت‌پرینت‌های استاندارد IPC و مدل‌های سه‌بعدی STEP

🌐 **Online Component Search / جست‌وجوی آنلاین قطعات:**
👉 [https://chilaboard.github.io/Altium-Library/](https://chilaboard.github.io/Altium-Library/)

---

## ✨ Key Features / ویژگی‌های کلیدی

* **5,000+ Ready-to-Use Components:** Extensive collection of schematic symbols (`AltiumSCHLIB`) and PCB footprints (`AltiumPCBLIB`).
  <br>بیش از ۵,۰۰۰ قطعه آماده استفاده شامل سمبل‌های شماتیک و فوت‌پرینت‌های PCB.
* **IPC-Compliant Footprints:** Designed according to IPC standards for reliable PCB manufacturing and assembly.
  <br>فوت‌پرینت‌های طراحی‌شده بر اساس استانداردهای IPC برای تولید و مونتاژ مطمئن برد.
* **3D STEP Models Included:** Accurate 3D models embedded for mechanical clearance checks and realistic 3D PCB previews.
  <br>دارای مدل‌های سه‌بعدی دقیق (STEP) برای بررسی تداخل‌های مکانیکی و پیش‌نمایش سه‌بعدی برد.
* **Instant Online Search:** Search part numbers, descriptions, and footprints directly in your browser without downloading the whole repository.
  <br>امکان جست‌وجوی سریع قطعات، توضیحات و فوت‌پرینت‌ها به صورت آنلاین بدون نیاز به دانلود کل مخزن.
* **Searchable Database (`DB_Chilaboard_Altium-Library.csv`):** Complete CSV index of all available components.
  <br>فایل دیتابیس کامل (CSV) شامل لیست و مشخصات تمامی قطعات موجود در کتابخانه.

---

## 📂 Repository Structure / ساختار پوشه‌ها و فایل‌ها

| Folder / File | Description / توضیحات |
| :--- | :--- |
| `AltiumSCHLIB/` | Schematic symbol libraries (`.SchLib`) / کتابخانه‌های سمبل شماتیک |
| `AltiumPCBLIB/` | PCB footprint libraries with 3D models (`.PcbLib`) / کتابخانه‌های فوت‌پرینت و مدل سه‌بعدی |
| `DB_Chilaboard_Altium-Library.csv` | Complete searchable list of components / جدول کامل مشخصات قطعات |
| `index.html` | Web interface for online component search / رابط وب برای جست‌وجوی آنلاین قطعات |

---

## 🚀 How to Use / نحوه استفاده

1. **Clone or Download:** Download the repository as a ZIP file or clone it using Git.
   <br>مخزن را به صورت فایل ZIP دانلود کنید یا با Git کلون نمایید.
2. **Search Online First:** Use the [Online Search Tool](https://chilaboard.github.io/Altium-Library/) to find which `.SchLib` or `.PcbLib` file contains your desired component.
   <br>ابتدا از طریق ابزار جست‌وجوی آنلاین، نام قطعه مورد نظر و فایل کتابخانه مربوط به آن را پیدا کنید.
3. **Install in Altium:** Open Altium Designer → *Panels* → *Components* → *File-based Libraries Preferences* → *Install* and select the required `.SchLib` and `.PcbLib` files.
   <br>در نرم‌افزار آلتیوم دیزاینر از بخش کتابخانه‌ها، فایل‌های `.SchLib` و `.PcbLib` مورد نیاز را نصب و استفاده کنید.

---

## 🛠 Contributing / مشارکت و توسعه

Contributions, new components, and footprint improvements are always welcome!
<br>از مشارکت شما، افزودن قطعات جدید و بهبود فوت‌پرینت‌ها استقبال می‌کنیم:

1. **Fork** the repository.
   <br>مخزن را فورک (Fork) کنید.
2. Add or update your `.SchLib` and `.PcbLib` files in their respective folders, and update `DB_Chilaboard_Altium-Library.csv` accordingly.
   <br>فایل‌های `.SchLib` و `.PcbLib` جدید یا ویرایش‌شده را در پوشه‌های مربوطه قرار دهید و جدول `DB_Chilaboard_Altium-Library.csv` را متناسب با آن به‌روز کنید.
3. Submit a **Pull Request** with a clear description of the added or modified components.
   <br>یک Pull Request به همراه توضیح کوتاهی درباره قطعات اضافه‌شده ارسال نمایید.

---

## 🔗 Related Tools / ابزارهای مرتبط

* **[ChilaBoard Altium Symbol Generator](https://github.com/chilaboard/ChilaBoard-Altium-Symbol-Generator):** Automatically generate `.SchLib` files from CSV/XLSX pinout data using Web, CLI, or AI assistants.
  <br>ابزار تولید خودکار سمبل شماتیک آلتیوم از فایل اکسل و CSV با کمک هوش مصنوعی.

---

## 📄 License / مجوز انتشار

This project is licensed under the **GPL-3.0 License** — see the [LICENSE](LICENSE) file for details.

* **Creator & Maintainer / سازنده و توسعه‌دهنده:** جواد بورقانی / چیلابرد (ChilaBoard)
* **Telegram Channel / کانال تلگرام:** [@chilaboard](https://t.me/chilaboard)
