# روتيني (Routine)

متتبع روتين يومي بالعربية: عادات، تركيز، وتقارير. تطبيق ويب كامل في ملف واحد، بيشتغل offline كـ PWA، وكل البيانات على جهازك (localStorage) — مفيش حسابات ولا سيرفر.

**جرّبه لايف:** https://rwtn-0b6ead126ef1.surge.sh

---

A daily routine tracker in Egyptian Arabic (with English toggle): habits, focus, and daily reports. The whole app is a single `index.html`, works offline as a PWA, and stores everything on the device (localStorage) — no accounts, no server.

**Live demo:** https://rwtn-0b6ead126ef1.surge.sh

## المميزات / Features

- واجهة عربي RTL مع زر تبديل للإنجليزي / Arabic RTL UI with an English language toggle
- PWA: يتثبّت على الموبايل ويشتغل بدون نت (service worker) / installable, offline-first
- عادات يومية، مؤقت تركيز، تقارير، ونسخة احتياطية محلية / habits, focus timer, reports, local backup
- بدون مكتبات خارجية: HTML + CSS + Vanilla JS / zero dependencies

## التشغيل محلياً / Run locally

```bash
python -m http.server 3000
# then open http://127.0.0.1:3000
```

## الملفات / Files

| File | Purpose |
| --- | --- |
| `index.html` | التطبيق كله (HTML + CSS + JS) |
| `sw.js` | Service worker (network-first, offline cache) |
| `manifest.webmanifest` + `icon-*.png` | PWA manifest and icons |

## ملاحظات / Notes

- زر «ادعمنا» بيفتح لينك InstaPay خارجي.
- النسخة الحالية v33 (`APPV` في `index.html` واسم الكاش في `sw.js` — الاتنين بيتزودوا مع كل إصدار).
