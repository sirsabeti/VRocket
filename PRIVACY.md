# VRocket – Privacy Policy

_Last updated: December 11, 2026_

This policy covers the **VRocket Windows app** and the **VRocket browser extension** published by sirsabeti.

## Short version
VRocket does not collect, sell or share your personal data. Nothing you browse is sent to us.

## Browser extension
- **Site rules** (for example `chatgpt.com → VPN`) and your settings are saved with Chrome's storage API. If Chrome sync is on, Google syncs them between your own browsers. You can also choose to keep them in the VRocket app on your computer.
- **The addresses of the pages you open** are read only on your device. The extension uses them to decide whether a site opens through the VPN or directly, to show the "VPN" badge, and to offer the VPN when a site fails to load. They are never stored on a server or sent anywhere.
- The extension talks **only to the VRocket app on your own computer** (`127.0.0.1`). It sends a one-time pairing request, then reads the connection status, connects or disconnects, switches configs and saves site rules.
- Web traffic that you route through the VPN goes from Chrome to the VRocket app on your computer, and from there to the proxy server that **you** configured. We do not run, see or log that traffic.
- The "Buy config" link opens our Telegram bot in a new tab, and only when you click it.
- No analytics, no ads, no tracking, no remote code.

## Windows app
- Your configs, subscriptions and rules are stored locally in `%LOCALAPPDATA%\VRocket`.
- The app contacts only:
  - the proxy servers and subscription links you add;
  - GitHub, to check for and download updates (customer edition);
  - Telegram links, when you click them.

## Your choices
- Remove the extension, or use "Unpair" in it or in the app's Network page, to stop all communication between them.
- Delete the app's data folder to remove everything stored locally.

## Contact
Telegram: https://t.me/vRocketvpn · GitHub: https://github.com/sirsabeti/VRocket

---

# حریم خصوصی VRocket

VRocket هیچ اطلاعات شخصی‌ای جمع‌آوری، فروش یا با کسی به اشتراک نمی‌گذارد و چیزی از وب‌گردی شما به ما ارسال نمی‌شود.

- **قانون سایت‌ها و تنظیمات افزونه** در حافظه‌ی خود کروم ذخیره می‌شود. اگر همگام‌سازی کروم روشن باشد، با حساب گوگل خودتان همگام می‌شود.
- **آدرس صفحه‌ها** فقط روی کامپیوتر خودتان خوانده می‌شود، برای اینکه معلوم شود هر سایت از VPN باز شود یا مستقیم. این آدرس‌ها به هیچ سروری ارسال نمی‌شوند.
- **افزونه فقط با برنامه‌ی VRocket روی کامپیوتر خودتان** (`127.0.0.1`) ارتباط دارد.
- **ترافیک VPN** فقط به سروری می‌رود که خودتان تنظیم کرده‌اید. ما آن را نمی‌بینیم و ثبت نمی‌کنیم.
- **بدون آمارگیری، تبلیغات یا ردیابی.**

ارتباط: https://t.me/vRocketvpn
