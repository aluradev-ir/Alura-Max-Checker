# AluraDev Lite Checker

<p align="center"><img src="assets/aluradev-lite-checker.svg" alt="AluraDev Lite Checker" width="720"></p>
<p align="center"><strong>A lightweight, read-only Windows system status checker.</strong><br><strong>ابزار سبک و فقط‌خواندنی برای بررسی وضعیت ویندوز</strong></p>
<p align="center">
<img src="https://img.shields.io/badge/Product-Lite%20Checker-9b1c31?style=for-the-badge" alt="Lite Checker">
<img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-2563eb?style=for-the-badge" alt="Windows">
<img src="https://img.shields.io/badge/Mode-Read--Only-16a34a?style=for-the-badge" alt="Read only">
<img src="https://img.shields.io/badge/Language-English%20%7C%20Persian-6b7280?style=for-the-badge" alt="Bilingual">
</p>

---

## English

**AluraDev Lite Checker** is a lightweight Windows diagnostic utility that collects selected system configuration and security-status signals and presents them in a clear report.

> **This is Lite Checker — not Alura Scanner.** It is a read-only system information utility. It does not scan game files, inspect player activity, detect cheats, or enforce server policies.

### Checks covered by the current source baseline

- Windows version, build, and edition
- Automatic time synchronization and display resolution
- Microsoft Defender status and real-time protection
- Antivirus presence and selected Windows security settings
- Memory Integrity / HVCI and vulnerable-driver blocklist status
- Smart App Control status
- Riot Vanguard and FACEIT Anti-Cheat presence
- EAC / BattlEye presence
- Overclocking and RGB utility presence
- Virtualization indicators
- Secure Boot and Fast Boot status
- Visual C++ 2015–2022 x64 runtime presence

Some values cannot be reliably determined through standard Windows interfaces on every device. Those results must be shown as **Unknown / Not available**, never guessed.

### Safety & privacy

- Read-only diagnostics; no automatic changes to Windows settings.
- Does not disable Defender, Secure Boot, TPM, or other security controls.
- No kernel driver is installed by the checker.
- No silent upload of diagnostic reports should occur.
- See [Privacy & Data Handling](docs/PRIVACY.md).

### Download

A verified executable will be published under **Releases** only after a Windows x64 build and runtime validation. Until then, this repository does not claim to contain a production-ready executable.

### Build status

Static source validation passed. A real Windows WPF build and runtime smoke test are still required. See [BUILD-STATUS.md](BUILD-STATUS.md).

---

## فارسی

**AluraDev Lite Checker** یک ابزار سبک ویندوز است که تعدادی از مشخصات، تنظیمات و وضعیت‌های امنیتی سیستم را جمع‌آوری کرده و به‌شکل گزارشی قابل‌فهم نمایش می‌دهد.

> **این محصول Lite Checker است، نه Alura Scanner.** وظیفه آن بررسی اطلاعات و وضعیت سیستم به‌شکل فقط‌خواندنی است. فایل‌های بازی را اسکن نمی‌کند، فعالیت بازیکن را بررسی نمی‌کند، تقلب را تشخیص نمی‌دهد و هیچ سیاستی را روی سرور اعمال نمی‌کند.

### موارد بررسی‌شده در سورس فعلی

- نسخه، شماره ساخت و ویرایش ویندوز
- همگام‌سازی خودکار ساعت و وضوح تصویر
- وضعیت Microsoft Defender و محافظت بلادرنگ
- وجود آنتی‌ویروس و برخی تنظیمات امنیتی ویندوز
- Memory Integrity / HVCI و فهرست مسدودسازی درایورهای آسیب‌پذیر
- وضعیت Smart App Control
- وجود Riot Vanguard و FACEIT Anti-Cheat
- وجود EAC و BattlEye
- وجود ابزارهای اورکلاک و RGB
- نشانه‌های مجازی‌سازی
- وضعیت Secure Boot و Fast Boot
- وجود Visual C++ 2015–2022 نسخه x64

اگر تشخیص یک مقدار از طریق رابط‌های استاندارد ویندوز قابل‌اعتماد نباشد، نتیجه باید **Unknown / نامشخص** نمایش داده شود؛ نه اینکه حدس زده شود.

### امنیت و حریم خصوصی

- بررسی‌ها فقط‌خواندنی هستند و تنظیمات ویندوز را خودکار تغییر نمی‌دهند.
- Defender، Secure Boot، TPM یا سایر قابلیت‌های امنیتی غیرفعال نمی‌شوند.
- برنامه درایور کرنل نصب نمی‌کند.
- گزارش تشخیصی نباید بدون اطلاع کاربر بارگذاری شود.
- [اطلاعیه حریم خصوصی](docs/PRIVACY.md) را مطالعه کنید.

### دانلود

فایل اجرایی تأییدشده فقط پس از ساخت واقعی روی Windows x64 و گذراندن تست‌های اجرایی در بخش **Releases** منتشر می‌شود. تا آن زمان ادعایی مبنی بر آماده‌بودن نسخه نهایی وجود ندارد.

### وضعیت ساخت

اعتبارسنجی ایستای سورس موفق بوده است؛ اما ساخت واقعی WPF روی ویندوز و تست اجرایی هنوز باید انجام شود. جزئیات در [BUILD-STATUS.md](BUILD-STATUS.md) قرار دارد.

---

## Project information

| Field | Value |
|---|---|
| Product | AluraDev Lite Checker |
| Publisher | AluraDev |
| Website | https://aluradev.ir |
| Platform | Windows 10 / Windows 11 |
| Architecture | x64 |
| Application | WPF desktop utility |
| Diagnostic mode | Read-only |
| Product family | Lite Checker — not Scanner |

## License

No license has been granted yet. All rights remain with the copyright holder unless a license file is added. Do not redistribute or modify this project without permission.

<p align="center"><strong>AluraDev</strong> · <a href="https://aluradev.ir">aluradev.ir</a></p>
