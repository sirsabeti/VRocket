<h1 align="center">🚀 VRocket</h1>

<p align="center">
<b>Per-app VPN for Windows</b><br>
Choose which apps go through the VPN — everything else connects directly at full speed.
</p>

<p align="center">
<a href="https://github.com/sirsabeti/VRocket/releases/latest/download/VRocket.exe"><b>⬇️ Download the latest version (VRocket.exe)</b></a>
&nbsp;·&nbsp;
<a href="https://chromewebstore.google.com/detail/opdlmmpldpmmijbephineniijjaohjon">🧩 Chrome extension</a>
&nbsp;·&nbsp;
<a href="https://t.me/sir2vpnbot">🛒 Buy a config</a>
&nbsp;·&nbsp;
<a href="https://t.me/vRocketvpn">📢 Telegram channel</a>
</p>

## What is VRocket?

Most VPN apps send your whole computer through the VPN, so local sites, downloads and games get slower or break.
VRocket does the opposite: only the apps and sites you pick (Telegram, Discord, ChatGPT, Claude, a game…) go through the VPN, and everything else connects directly with no speed loss.
Think of it as Proxifier — simpler, bilingual (English/Persian), with built-in support for V2Ray configs.

## ✨ Features

**Smart routing**
- **Per-app rules**: for any app (e.g. `Telegram.exe`) or site (e.g. `chatgpt.com`), choose VPN, direct or block
- **Ready-made rules**: Telegram, Discord, AI tools (ChatGPT, Claude, Gemini, Grok), Spotify, game launchers… in one click
- **Iran mode**: Iranian sites and services always connect directly
- **Global mode**: send the whole system through the VPN when you need to
- **Game mode**: one click and games run fully direct, untouched by VRocket
- **UDP control**: send Discord voice and game traffic directly to keep ping low

**Configs**
- **Subscription links** with automatic refresh
- **VLESS, VMess, Trojan, Shadowsocks, Hysteria2, SOCKS and HTTP** (Reality, WS, gRPC, TCP…)
- **Ping and speed tests** for every config, with automatic best-server selection
- **Failover**: if the active config dies, VRocket switches to the next healthy one
- **Fragment** to get past filtering, **Chain** (two configs in a row) and **Cloudflare WARP**

**Stability & security**
- **Kill Switch**: if the connection drops, VPN apps can't leak onto your normal connection
- **DNS leak protection** and custom DNS
- **Automatic reconnect** after sleep, a Wi-Fi change or an engine restart
- **Automatic updates** from this GitHub page, verified by checksum

**Comfort**
- **Compact (phone-sized) view** with just Connect, speed and config
- Tray menu to **switch configs** without opening the app
- **Share your connection** with phones and laptops on the same network (password-protected)
- **Live connections** and **per-app data usage**
- **Start with Windows**, hotkey `Ctrl+Alt+V`
- **English and Persian**, **light and dark** themes

## 📥 Install

1. Download [`VRocket.exe`](https://github.com/sirsabeti/VRocket/releases/latest/download/VRocket.exe).
2. Run it. If Windows shows the blue **"Windows protected your PC"** screen, click **More info** → **Run anyway** (see the FAQ).
3. **"Install VRocket on this computer?"** → **Yes**.
   Shortcuts are added to the Start menu and desktop. (**No** runs it without installing.)
4. Windows asks for **Administrator** permission to create the virtual network adapter — click **Yes**.

## ▶️ Getting started

1. A short tour appears the first time (you can skip it).
2. Paste your **subscription link** (the link you got when you bought; it starts with `https://`, `vless://`…).
3. Pick which apps should use the VPN (Telegram, Discord, AI tools…).
4. Click **Connect**. Done! 🎉

When you close the window, VRocket keeps running next to the Windows clock — click its icon to open it again.

## 🧩 Chrome extension

**[Add VRocket to Chrome](https://chromewebstore.google.com/detail/opdlmmpldpmmijbephineniijjaohjon)** — choose, site by site, whether a website opens through the VPN or directly, right from the toolbar.

- One click per site: **VPN**, **Direct** or **Auto** (subdomains follow).
- Modes: all sites via VPN, selected sites only, or off. `.ir` and banking sites stay direct.
- Connect, disconnect and switch configs without opening the app.
- The browser needs **no admin rights and no TUN mode**.

Setup: open VRocket (version 5.4.1 or newer) → click the extension icon → **Pair with VRocket** → click **Allow** in the VRocket window.

## ❓ FAQ

<details>
<summary><b>Why does Windows say "Windows protected your PC"?</b></summary>

Windows shows this for apps without a paid code-signing certificate that haven't been downloaded by many people yet. It has nothing to do with viruses. Click **More info** → **Run anyway**.
</details>

<details>
<summary><b>My antivirus flags the file</b></summary>

Apps that create a virtual network adapter and route traffic (like every VPN) are sometimes flagged by mistake. Only download VRocket from this page.
</details>

<details>
<summary><b>Why does it need Administrator rights?</b></summary>

To create the virtual network adapter (TUN) that separates each app's traffic. Per-app routing isn't possible without it.
</details>

<details>
<summary><b>An app in my rules doesn't go through the VPN</b></summary>

- On the **Rules** page, use **🔍 Rule tester** to see which rule that app matches.
- The app's file name must be exact (e.g. `Telegram.exe`). On the **Connections** page you can right-click an app to add it to a rule.
- A rule with both "apps" and "hosts" only applies when both match.
</details>

<details>
<summary><b>High ping in games or Discord voice</b></summary>

In **Settings**, set "UDP traffic" to **Bypass**, or click **🎮 Game mode** on the dashboard.
</details>

<details>
<summary><b>Conflicts with other VPN apps</b></summary>

Close other VPNs and similar tools (v2rayN, Proxifier, game ping boosters…) while using VRocket — two apps routing traffic at the same time get in each other's way.
</details>

<details>
<summary><b>How do updates work?</b></summary>

VRocket checks this page for new versions and installs them automatically (you can turn this off in Settings). You can also download the new file and run it; your settings and configs are kept.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

From Windows **Settings › Apps**, or **Uninstall** in VRocket's settings. All settings, shortcuts and network changes are removed.
</details>

## 💻 Requirements
- Windows 10 or 11 (64-bit)
- Microsoft Edge WebView2 (included with Windows 10 and 11)
- A V2Ray config or subscription link

## 🛒 Buy a config & support
- **Buy a dedicated config:** Telegram bot [@sir2vpnbot](https://t.me/sir2vpnbot)
- **News, guides and new versions:** channel [@vRocketvpn](https://t.me/vRocketvpn)

---

<div dir="rtl">

# 🇮🇷 فارسی

**فیلترشکن برنامه‌محور برای ویندوز** — خودت انتخاب کن کدام برنامه‌ها از VPN رد شوند و بقیه مستقیم و با سرعت کامل وصل شوند.

**[⬇️ دانلود آخرین نسخه (VRocket.exe)](https://github.com/sirsabeti/VRocket/releases/latest/download/VRocket.exe)** · **[🧩 اکستنشن کروم](https://chromewebstore.google.com/detail/opdlmmpldpmmijbephineniijjaohjon)**

## VRocket چیست؟

بیشتر فیلترشکن‌ها کل اینترنت سیستم را از VPN رد می‌کنند؛ یعنی سایت‌ها و برنامه‌های ایرانی، دانلودها و بازی‌ها هم کند می‌شوند یا قطع می‌شوند.
VRocket کار را برعکس می‌کند: فقط برنامه‌ها و سایت‌هایی که تو انتخاب می‌کنی (مثل تلگرام، دیسکورد، ChatGPT، Claude یا یک بازی) از VPN رد می‌شوند و بقیه‌ی سیستم مستقیم و بدون افت سرعت کار می‌کند.
مثل Proxifier، ولی ساده‌تر، فارسی و با پشتیبانی مستقیم از کانفیگ‌های V2Ray.

## ✨ امکانات

**مسیریابی هوشمند**
- **رول برای هر برنامه**: برای هر برنامه (مثلاً `Telegram.exe`) یا سایت (مثلاً `chatgpt.com`) مشخص کن از VPN برود، مستقیم برود یا مسدود شود
- **رول‌های آماده**: تلگرام، دیسکورد، هوش مصنوعی (ChatGPT، Claude، Gemini، Grok)، Spotify، لانچرهای بازی و… با یک کلیک
- **حالت ایران**: سایت‌ها و سرویس‌های ایرانی همیشه مستقیم وصل می‌شوند
- **حالت سراسری**: در صورت نیاز همه‌ی سیستم از VPN
- **حالت بازی**: با یک کلیک بازی‌ها کاملاً مستقیم و بدون دخالت VRocket
- **کنترل UDP**: صدای دیسکورد و بازی‌ها را مستقیم بفرست تا پینگ پایین بماند

**کانفیگ‌ها**
- پشتیبانی از **لینک اشتراک (ساب)** با به‌روزرسانی خودکار
- پروتکل‌های **VLESS، VMess، Trojan، Shadowsocks، Hysteria2، SOCKS و HTTP** (Reality، WS، gRPC، TCP و…)
- **تست پینگ و تست سرعت** همه‌ی کانفیگ‌ها و انتخاب خودکار بهترین
- **Failover**: اگر کانفیگ فعال قطع شود، خودکار به کانفیگ سالم بعدی می‌رود
- **Fragment** برای عبور از فیلترینگ، **Chain** (دو کانفیگ پشت سر هم) و **Cloudflare WARP**

**پایداری و امنیت**
- **Kill Switch**: اگر اتصال قطع شود، برنامه‌های VPN‌دار بدون فیلترشکن به اینترنت وصل نمی‌شوند
- **جلوگیری از نشت DNS** و تنظیم DNS اختصاصی
- **اتصال خودکار** بعد از Sleep، عوض شدن Wi-Fi یا قطع موتور
- **به‌روزرسانی خودکار** از همین صفحه‌ی گیت‌هاب، با بررسی checksum

**راحتی**
- **نمای کوچک** (اندازه‌ی گوشی) فقط با دکمه‌ی اتصال، سرعت و کانفیگ
- منوی کنار ساعت برای **عوض کردن سریع کانفیگ** بدون باز کردن برنامه
- **اشتراک‌گذاری اینترنت** با گوشی و لپ‌تاپ‌های همان شبکه (با رمز)
- نمایش **اتصال‌های زنده** و **آمار مصرف** هر برنامه
- **اجرا با روشن شدن ویندوز**، کلید میان‌بر `Ctrl+Alt+V`
- **انگلیسی و فارسی**، تم **روشن و تیره**

## 📥 نصب

1. فایل [`VRocket.exe`](https://github.com/sirsabeti/VRocket/releases/latest/download/VRocket.exe) را دانلود کن.
2. اجرایش کن. اگر ویندوز پیام آبی **«Windows protected your PC»** نشان داد، روی **More info** و بعد **Run anyway** بزن (توضیح در «سؤال‌های رایج»).
3. پیام **«Install VRocket on this computer?»** ← **Yes**.
   برنامه نصب می‌شود و میان‌برش در منوی استارت و دسکتاپ ساخته می‌شود. (با **No** بدون نصب اجرا می‌شود.)
4. ویندوز برای ساختن کارت شبکه‌ی مجازی اجازه‌ی **Administrator** می‌خواهد؛ **Yes** بزن.

## ▶️ شروع کار

1. بار اول یک آموزش کوتاه نشان داده می‌شود (می‌توانی ردش کنی).
2. **لینک اشتراکت** را وارد کن (همان لینکی که موقع خرید گرفتی؛ با `https://` یا `vless://` و… شروع می‌شود).
3. انتخاب کن کدام برنامه‌ها از VPN رد شوند (تلگرام، دیسکورد، هوش مصنوعی…).
4. دکمه‌ی **Connect** را بزن. تمام! 🎉

زبان برنامه به‌طور پیش‌فرض انگلیسی است؛ با دکمه‌ی **«فا»** در منوی کناری فارسی می‌شود.

وقتی پنجره را ببندی، VRocket کنار ساعت ویندوز می‌ماند و کار می‌کند؛ برای باز کردنش روی آیکونش کلیک کن.

## 🧩 اکستنشن کروم

**[افزودن VRocket به کروم](https://chromewebstore.google.com/detail/opdlmmpldpmmijbephineniijjaohjon)** — برای هر سایت از همان نوار ابزار انتخاب کن از VPN باز شود یا مستقیم.

- هر سایت با یک کلیک: **VPN**، **مستقیم** یا **خودکار** (زیردامنه‌ها هم شامل می‌شوند).
- حالت‌ها: همه از VPN، فقط سایت‌های انتخابی، خاموش. سایت‌های `.ir` و بانک‌ها همیشه مستقیم.
- اتصال، قطع و عوض کردن کانفیگ بدون باز کردن برنامه.
- مرورگر **دسترسی ادمین و حالت TUN لازم ندارد**.

راه‌اندازی: VRocket (نسخه‌ی 5.4.1 یا جدیدتر) را باز کن ← روی آیکون اکستنشن بزن ← **Pair with VRocket** ← در پنجره‌ی VRocket روی **«اجازه بده»** بزن.

## ❓ سؤال‌های رایج

<details>
<summary><b>چرا ویندوز می‌گوید «Windows protected your PC»؟</b></summary>

این پیام برای همه‌ی برنامه‌هایی است که امضای دیجیتال پولی (Code Signing) ندارند و هنوز تعداد زیادی کاربر دانلودشان نکرده‌اند. ربطی به ویروس ندارد. روی **More info** و بعد **Run anyway** بزن.
</details>

<details>
<summary><b>آنتی‌ویروس فایل را مشکوک می‌داند</b></summary>

برنامه‌هایی که کارت شبکه‌ی مجازی می‌سازند و ترافیک را مسیریابی می‌کنند (مثل همه‌ی فیلترشکن‌ها) گاهی به اشتباه مشکوک تشخیص داده می‌شوند. فایل را فقط از همین صفحه دانلود کن.
</details>

<details>
<summary><b>چرا اجازه‌ی Administrator می‌خواهد؟</b></summary>

برای ساختن کارت شبکه‌ی مجازی (TUN) که ترافیک هر برنامه را جدا می‌کند. بدون آن، تفکیک برنامه‌ها ممکن نیست.
</details>

<details>
<summary><b>یک برنامه با اینکه در رول هست از VPN رد نمی‌شود</b></summary>

- در صفحه‌ی **رول‌ها** از دکمه‌ی **🔍 تست رول** استفاده کن تا ببینی آن برنامه به کدام رول می‌خورد.
- اسم فایل برنامه باید دقیق باشد (مثلاً `Telegram.exe`). از صفحه‌ی **اتصال‌ها** با راست‌کلیک روی برنامه می‌توانی مستقیم به رول اضافه‌اش کنی.
- اگر رولی هم «برنامه» و هم «هاست» دارد، فقط وقتی اعمال می‌شود که هر دو با هم درست باشند.
</details>

<details>
<summary><b>پینگ بازی یا صدای دیسکورد بالاست</b></summary>

در **تنظیمات** گزینه‌ی «ترافیک UDP» را روی **Bypass** بگذار، یا دکمه‌ی **🎮 حالت بازی** را در داشبورد بزن.
</details>

<details>
<summary><b>با فیلترشکن‌ها یا برنامه‌های دیگر مشکل دارد</b></summary>

موقع استفاده از VRocket، فیلترشکن‌ها و برنامه‌های مشابه دیگر (v2rayN، Proxifier، برنامه‌های کاهش پینگ بازی و…) را ببند؛ دو برنامه‌ای که هم‌زمان ترافیک را مسیریابی می‌کنند با هم تداخل دارند.
</details>

<details>
<summary><b>به‌روزرسانی چطور است؟</b></summary>

VRocket خودش نسخه‌های جدید را از همین صفحه پیدا و خودکار نصب می‌کند (از تنظیمات قابل خاموش کردن است). می‌توانی فایل جدید را دستی هم دانلود و اجرا کنی؛ تنظیمات و کانفیگ‌هایت می‌مانند.
</details>

<details>
<summary><b>چطور حذفش کنم؟</b></summary>

از **Settings › Apps** ویندوز یا دکمه‌ی **حذف برنامه** در تنظیمات VRocket. همه‌ی تنظیمات، میان‌برها و تغییرات شبکه هم پاک می‌شوند.
</details>

## 💻 نیازمندی‌ها
- ویندوز ۱۰ یا ۱۱ (۶۴ بیتی)
- Microsoft Edge WebView2 (روی ویندوز ۱۰ و ۱۱ به‌طور پیش‌فرض نصب است)
- یک کانفیگ یا لینک اشتراک V2Ray

## 🛒 خرید کانفیگ و پشتیبانی
- **خرید کانفیگ اختصاصی:** ربات [@sir2vpnbot](https://t.me/sir2vpnbot)
- **اخبار، آموزش‌ها و نسخه‌های جدید:** کانال [@vRocketvpn](https://t.me/vRocketvpn)

</div>
