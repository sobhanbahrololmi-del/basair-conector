# درگاه مرکزی مجموعه بصائر

PWA آماده برای GitHub Pages.

## ساختار فایل‌ها (باید دقیقاً همین باشد)

```
├── index.html
├── manifest.json
├── sw.js
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-192.png
│   ├── icon-maskable-512.png
│   ├── apple-touch-icon.png
│   ├── favicon-32.png
│   ├── favicon-16.png
│   └── favicon.ico
└── README.md
```

> اگر پوشه `basaeer-portal` را داخل مخزن بگذارید، آدرس می‌شود  
> `https://USERNAME.github.io/REPO/basaeer-portal/`  
> و باید همان آدرس را باز کنید. بهتر است **محتویات** پوشه را در ریشه مخزن بریزید.

## انتشار روی GitHub Pages

1. مخزن بسازید.
2. **محتویات** این پوشه را در ریشه مخزن آپلود کنید (نه خود پوشه تو در تو، مگر عمداً).
3. Settings → Pages → Branch: `main` / root.
4. چند دقیقه صبر کنید تا HTTPS فعال شود.
5. سایت را با آدرس `https://...` باز کنید (نه `http://` و نه فایل محلی).

## رمز پیش‌فرض مدیریت

`Raha!5831` — بعد از اولین ورود عوض کنید.

## اگر کروم «Can't install» زد

این‌ها را چک کنید:

1. **حتماً روی HTTPS** باشید (GitHub Pages خودش HTTPS دارد).
2. آدرس را مستقیم باز کنید، نه از طریق `file://`.
3. در DevTools (F12) → **Application** → **Manifest**:
   - باید بدون خطا باشد
   - آیکون‌های 192 و 512 باید سبز/قابل بارگذاری باشند
4. همانجا → **Service Workers**: باید `sw.js` با status activated باشد.
5. اگر قبلاً نسخه خراب کش شده: Application → Clear storage → Clear site data، بعد رفرش سخت (Ctrl+Shift+R).
6. در Console اگر خطای 404 برای `icons/...` یا `manifest.json` دیدید، یعنی فایل‌ها آپلود نشده یا مسیر اشتباه است.

## آیکون / لوگو دیده نمی‌شود

- پوشه `icons` را کامل آپلود کرده باشید.
- بعد از آپلود، Clear site data بزنید و دوباره باز کنید.
- favicon گاهی تا بستن کامل تب کروم عوض نمی‌شود.

## سامانه تجهیزات (PWA)

آدرس آن را در تنظیمات وارد کنید. برای کارکرد کامل PWA آن سامانه، از دکمه **پنجره جدا** استفاده کنید.
