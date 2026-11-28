# QA jurnali — Ma’lumotlar bazasi

## Umumiy tekshiruv (2026-11-28)
- Statik tekshiruv (`tekshir.py`, barcha darslar): 0 xato.
- Brauzer (headless Chrome, har bir sahifa): JS xatolar 0; barcha w-py/w-trace/w-sql/w-web vidjet testlari yechim bilan o‘tdi; har sahifadagi tugmalar bosib ko‘rildi — xato yo‘q; 404 resurs yo‘q; buzilgan rasm yo‘q; © va profil havolasi bor.
- Emoji: manbada emoji bor, lekin dvigatel ularni qurishda SVG ikonga aylantiradi — qurilgan sahifada emoji qoldig‘i 0 (faqat dvigatel bezagi ✎ ☰ — dvigatel egasiga xabar berildi).
- Mobil (375px): toshish topildi (sarlavha, pager — dvigatelda tuzatildi; vidjet panjaralari, jadvallar, uzun fayl nomlari) → `tema.css` oxiriga «QA: mobil toshishdan himoya» bloki qo‘shildi. Natija: 0 sahifa toshadi.
- Mazmun: alohida agent barcha darslarni reja.py/kurs.py bilan solishtirdi, test kalitlari, faktlar, imlo tekshirildi; topilmalar qo‘lda tasdiqlanib tuzatildi (pastda).

## Tuzatildi
- a16: `'detektiv'@'localhost'` hisobi bilan boshqa kompyuterdan ulanishda MySQL 1045 emas, **1130** «Host … is not allowed» qaytaradi — w-trials javobi, xatolar jadvali, nazorat savoli javobi va kodlar ro‘yxati tuzatildi.
- a05: «5. Shubhali yirik to‘lov» SQL topshirig‘ida boshlang‘ich kod yechim bilan bir xil natija berib, hech narsa yozmasdan o‘tib ketardi → boshlang‘ich kod `SELECT mijoz, summa FROM tolovlar`.
- a08: «shakldа» (kirill «а») → «shaklda».
- a05: «shunday shaxski:» → «shunday shaxs:».
- m12: «bir vaqtdalik muammosi» → «bir vaqtda ishlash (konkurentlik) muammosi».
