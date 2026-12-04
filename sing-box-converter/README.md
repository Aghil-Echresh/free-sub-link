# مبدل کانفیگ sing-box

ابزار وب فارسی و آفلاین برای تبدیل لینک‌های پروکسی به فایل JSON قابل استفاده در sing-box.

## اجرا
فایل `index.html` را در مرورگر باز کنید. نیازی به نصب، سرور، API key یا ارسال کانفیگ به سرویس بیرونی نیست.

## ورودی‌های پشتیبانی‌شده
- VLESS (شامل TLS / Reality و انتقال‌های متداول)
- VMess
- Trojan
- Shadowsocks
- Hysteria2 / hy2
- TUIC
- JSON موجود sing-box برای قالب‌بندی و اصلاح محدود فیلد inbound قدیمی

## امکانات
- تبدیل چند لینک در یک مرحله
- ساخت گروه selector و urltest
- افزودن ورودی محلی Mixed روی 127.0.0.1:2080
- گزارش لینک‌های تبدیل‌نشده و هشدارهای احتمالی
- دانلود و کپی config.json
- پردازش محلی در مرورگر

## محدودیت مهم
این ابزار جایگزین اعتبارسنج رسمی sing-box نیست. نگاشت فیلدها ممکن است با تغییر نسخه‌ها یا پارامترهای خاص هر کلاینت نیازمند اصلاح باشد. خروجی را با نسخه نصب‌شده خود بررسی کنید:

```sh
sing-box check -c config.json
```

YAML کلش/مِیهُمو و تبدیل کامل قوانین route/dns در این نسخه پشتیبانی نمی‌شود. کانفیگ JSON موجود فقط قالب‌بندی می‌شود و اعتبارسنجی کامل Schema انجام نمی‌گیرد.

## مستندات مرجع
- https://sing-box.sagernet.org/
- https://sing-box.sagernet.org/configuration/outbound/
- https://sing-box.sagernet.org/configuration/inbound/mixed/
- https://sing-box.sagernet.org/configuration/route/
- https://sing-box.sagernet.org/migration/
- https://sing-box.sagernet.org/deprecated/

## حریم خصوصی
محتوای کانفیگ در مرورگر پردازش می‌شود و این صفحه هیچ API یا درخواست شبکه‌ای برای تبدیل ارسال نمی‌کند. لینک مستندات فقط با کلیک کاربر باز می‌شود.
