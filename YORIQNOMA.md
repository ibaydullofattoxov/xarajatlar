# Xarajatlar hisobi — telefonga o'rnatish va Google Play'ga joylash

Bu papkada tayyor ilova bor. U internet sahifasi sifatida ishlaydi (PWA): telefonga oddiy ilova kabi o'rnatiladi, ekranda o'z ikonkasi bo'ladi, internetsiz ham ishlaydi. Shu fayllarning o'zidan Google Play uchun Android paketi yasaladi, kod yozish shart emas.

## Papkada nimalar bor

| Fayl | Vazifasi |
|---|---|
| `index.html` | Ilovaning o'zi |
| `manifest.webmanifest` | Ilova nomi, rangi, ikonkasi (telefonga o'rnatish uchun) |
| `sw.js` | Internetsiz ishlashni ta'minlaydi |
| `icons/` | Ikonkalar (192 va 512 px, Android uchun "maskable" variant ham bor) |
| `privacy.html` | Maxfiylik siyosati, Google Play buni talab qiladi |
| `.well-known/assetlinks.json` | Play ilovasini saytingizga bog'laydi (6-qadamda to'ldiriladi) |

---

## 1-bosqich. Bepul joylash va do'stlarga ulashish (≈15 daqiqa)

1. **github.com** saytidan bepul akkaunt oching.
2. **New repository** tugmasini bosing, nomini `xarajatlar` qo'ying, **Public** ni tanlang.
3. **uploading an existing file** havolasini bosib, shu papkadagi **hamma fayl va papkalarni** sudrab tashlang. `.well-known` papkasi ham yuklanganini tekshiring. **Commit changes** ni bosing.
4. **Settings → Pages** bo'limiga o'ting. *Branch* qatorida `main` va `/ (root)` ni tanlab, **Save** ni bosing.
5. 1–2 daqiqadan keyin ilovangiz shu manzilda ochiladi:
   `https://FOYDALANUVCHI_NOMINGIZ.github.io/xarajatlar/`

**Telefonga o'rnatish:** havolani Android'da Chrome orqali oching, so'ng ⋮ → **Ilovani o'rnatish** (yoki "Bosh ekranga qo'shish") ni bosing. iPhone'da Safari → Ulashish → **Bosh ekranga qo'shish**.

**Ulashish:** havolani Telegram orqali yuboring. Ilova ichidagi *Sozlamalar → Havolani ulashish* tugmasi ham shu ishni qiladi. Har bir foydalanuvchining ma'lumoti faqat o'z telefonida saqlanadi.

> Muhim: ma'lumotlar telefonning brauzer xotirasida turadi. Foydalanuvchilarga vaqti-vaqti bilan *Sozlamalar → Zaxirani fayl qilib yuklab olish* ni bosib turishni tavsiya qiling.

---

## 2-bosqich. Google Play'ga joylash

### Kerak bo'ladigan narsalar
- Google Play Console akkaunti: bir martalik **25 AQSh dollari** to'lov va shaxsni tasdiqlash. Bu to'lov har bir ilova yoki har yil uchun emas, faqat bir marta olinadi.
- 1-bosqichdagi ishlab turgan havola.
- Telefon skrinshotlari: `screenshots/` papkasida 3 ta tayyor (1080×1920). Yana 1024×500 o'lchamli banner rasmi kerak.

### Muhim shart: 12 tester, 14 kun
2023-yil 13-noyabrdan keyin ochilgan **shaxsiy** akkauntlar ilovani hammaga chiqarishdan oldin **yopiq test** o'tkazishi shart: kamida **12 kishi** ilovani **14 kun uzluksiz** sinab turishi kerak. Shundan keyingina "Production" (hammaga ochiq) uchun ariza beriladi.
Maslahat: 15–20 kishini jalb qiling (hamkasblar, talabalar, oila), chunki kimdir chiqib ketsa, 14 kun qaytadan boshlanadi. Rasmiy ro'yxatdan o'tgan tashkilot akkaunti bu shartdan ozod, lekin u D-U-N-S raqamini talab qiladi.

### Qadamlar
1. **play.google.com/console** da akkaunt oching, 25 $ to'lang, shaxsingizni tasdiqlang.
2. **pwabuilder.com** saytiga 1-bosqichdagi havolangizni kiriting → **Package for stores** → **Android**.
   - Package ID: `uz.xarajatlar.hisobi` (keyin o'zgartirib bo'lmaydi)
   - App name: `Xarajatlar hisobi`
   - **Generate** ni bosing. Zip fayl yuklanadi: ichida `.aab` (Play'ga yuklanadigan fayl), imzo kaliti (`signing.keystore`) va `assetlinks.json` bor.
   - ⚠️ `signing.keystore` va parollar yozilgan faylni **ehtiyotlab saqlang**. Ular yo'qolsa, ilovani yangilab bo'lmaydi.
3. Play Console → **Create app** → nomi, tili (o'zbek), *App*, *Free* yoki *Paid* ni tanlang.
4. **Testing → Closed testing** ga `.aab` faylni yuklang, testerlarning Gmail manzillarini qo'shing.
5. Ilova sahifasini to'ldiring: qisqa va to'liq tavsif, ikonka (`icons/icon-512.png`), skrinshotlar, **Privacy policy URL** sifatida `https://...github.io/xarajatlar/privacy.html` (oldin `privacy.html` ichiga email manzilingizni yozing).
6. **assetlinks.json:** PWABuilder bergan `assetlinks.json` faylini (yoki Play Console → *Setup → App signing* dagi SHA-256 kalitni) olib, GitHub'dagi `.well-known/assetlinks.json` faylining o'rniga qo'ying. Bu qadam bajarilmasa, ilova tepasida brauzer manzil satri ko'rinib turadi.
7. 14 kun o'tgach, **Apply for production** → savollarga javob bering → ko'rib chiqilgandan so'ng ilova Play'da chiqadi.

---

## Sotish haqida

O'zbekiston Google Play'da **pullik ilova sotish** (merchant akkaunt) qo'llab-quvvatlanadigan mamlakatlar ro'yxatida bor. Daromad AQSh dollarida, bank o'tkazmasi orqali tushadi. Play Console'da *Monetize → Payments profile* bo'limida bank hisobingizni ulaysiz.

Lekin bir narsani hisobga oling: Play'da bepul xarajat ilovalari juda ko'p, shuning uchun pullik ilovani kam odam yuklab oladi. Odatda bunday yo'l yaxshiroq ishlaydi:
- **Bepul chiqarish**, keyin foydalanuvchilar ko'paygach, pullik "Pro" imkoniyatlar qo'shish (masalan, bir nechta hamyon, qarz daftari, PDF hisobot). Buning uchun ilovaga Google Play Billing qo'shiladi, bu esa keyingi bosqichdagi ish.
- Yoki o'zbek tilidagi qulay ilova sifatida bepul chiqarib, nom chiqarish.

> Bu umumiy ma'lumot, moliyaviy yoki yuridik maslahat emas. Ilovadan daromad olsangiz, soliq masalasini mutaxassis bilan aniqlashtiring.
