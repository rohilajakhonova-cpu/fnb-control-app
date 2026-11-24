# 🍽️ Time Saver F&B Control — The Restaurant Owner's Financial Shield

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PWA Ready](https://img.shields.io/badge/PWA-Ready-10B981.svg)](./manifest.json)
[![Languages](https://img.shields.io/badge/Languages-Uzbek%20%7C%20Russian%20%7C%20English-blue.svg)](./index.html)
[![Zero Build](https://img.shields.io/badge/Build-Zero%20Dependency-purple.svg)](./index.html)

> **Restoran, Kafe va Mehmonxona Egalari Uchun Jonli Moliyaviy Nazorat va Foyda Qo'riqchisi**  
> *A minimalist, production-ready F&B calculation and margin-protection system built specifically for restaurant owners, not just waiters.*

---

## ⚡ Nega Bu Tizim Oddiy POS (iiko, R-Keeper, Jowi, Poster) Dan Ustun? / Why Better than Traditional POS?

An'anaviy POS tizimlari (iiko, R-Keeper, Jowi, Poster) asosan ofitsiantlar buyurtma olishi va kassir chek urishi uchun mo'ljallangan. Ular restoran egasiga **haqiqiy cho'ntakdagi pulni** ko'rsatmaydi va oshxonadagi isrofni yashirin qoldiradi.

Ushbu loyiha restoran egasining **moliyaviy qalqoni** vazifasini bajaradi:

1. **⚠️ Jonli Narx Oshishi Radari (Live Price Spike Alert)**:  
   Bozorda go'sht, yog' yoki sut narxi oshganda tizim darhol signal beradi va bitta tugma bilan menyu narxini to'g'irlab, foyda marjasini himoya qiladi.
2. **💰 Cho'ntakdagi Haqiqiy Toza Pul Formulasi (True Pocket Cash Equation)**:  
   $$\text{Kassa Tushumi} - \text{Mahsulot Sarfi} - \text{Oshxona Isrofi} = \text{Cho'ntakdagi Haqiqiy Pul}$$  
   Kassir ko'rsatgan "katta tushum" aldamchiligiga chek qo'yadi.
3. **⚡ 5-Soniyalik Tezkor Isrof Yozish (5-Second Waste Logger)**:  
   Oshxona xodimlari 3 ta tugma bosish orqali kuygan, to'kilgan yoki buzilgan taomlarni zudlik bilan kiritadi va bu avtomatik sof foydadan ayirib boriladi.
4. **🎯 Maqsadli Narxlash Kalkulyatori (Target-Controlled Pricing)**:  
   Masalliq tannarxini kiritasiz, tizim siz xohlagan Food Cost % (masalan 24%) bo'yicha eng maqbul menyu narxini va har bir likopchadan qoladigan aniq foydani chiqaradi.
5. **🌐 3 Tilli Tizim (O'ZB / РУС / ENG)**:  
   Yuqori o'ng burchakdagi bitta tugma orqali butun interfeys O'zbek, Rus va Ingliz tillariga bir zumda o'tadi.

---

## 📂 Loyiha Fayllari Tarkibi (Project Structure)

```text
fnb-control-app/
├── index.html            # Asosiy ilova (Single Page App, Tailwind CSS, Lucide Icons, Trilingual)
├── manifest.json         # PWA konfiguratsiyasi (iOS va Android uchun mobil o'rnatish)
├── sw.js                 # Service Worker (Oflayn ishlash va kesh boshqaruvi)
├── capacitor.config.json # Native iOS va Android wrapper sozlamalari
├── server.ps1            # Windows uchun yengil HTTP server (no-cache headerlari bilan)
├── package.json          # Loyiha metama'lumotlari va skriptlar
├── .gitignore            # Git e'tiborsiz qoldiradigan fayllar
├── .nojekyll             # GitHub Pages to'g'ri ishlashi uchun
└── README.md             # Loyiha hujjatlari
```

---

## 🚀 Ishga Tushirish (How to Run)

### 1-Usul: Brauzerda To'g'ridan-To'g'ri Ochish
Hech qanday o'rnatish shart emas! Shunchaki `index.html` faylini ikki marta bosing va istalgan brauzerda (Chrome, Safari, Edge) oching.

### 2-Usul: Windows PowerShell orqali
```powershell
powershell -ExecutionPolicy Bypass -File server.ps1
```
Brauzerda oching: `http://localhost:5050`

### 3-Usul: Node.js / NPM orqali
```bash
npx serve .
```

---

## 🌐 GitHub Pages orqali Bepul Sayt Qilish (Deploy to GitHub Pages)

Loyiha GitHub Pages uchun 100% tayyor:
1. GitHub'da yangi repository oching (masalan, `fnb-control-app`).
2. Loyiha fayllarini yuklang (`Add file` -> `Upload files` -> Commit).
3. Repository sozlamalariga kiring: **Settings** -> **Pages**.
4. **Branch**: `main` (yoki `master`), **Folder**: `/ (root)` tanlang va **Save** tugmasini bosing.
5. 1 daqiqada sizga bepul havola beriladi (masalan: `https://username.github.io/fnb-control-app/`). Barcha telefon va kompyuterlarda to'g'ridan-to'g'ri ishlaydi!

---

## 📱 Mobil Ilova Sifatida O'rnatish (PWA & iOS/Android)

- **Safari (iPhone)**: Saytni oching -> "Ulashish" (Share) -> **"Bosh ekranga qo'shish"** (Add to Home Screen).
- **Chrome (Android)**: Saytni oching -> 3 nuqta -> **"Ilovani o'rnatish"** (Install App).
- **Capacitor bilan APK/IPA yig'ish**:
  ```bash
  npm install
  npx cap add android
  npx cap copy
  npx cap open android
  ```

---

## 📄 Litsenziya
Ushbu loyiha [MIT](LICENSE) litsenziyasi ostida taqdim etiladi.
