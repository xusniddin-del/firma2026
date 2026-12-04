# Firma 2026 — admin panel

Haydovchilar, mashinalar (GPS qurilma, SIM karta), yo'l varaqalari, ichki xodimlar, firmalar, to'lovlar va fond uchun admin panel.
Interfeys uch alifboda ishlaydi: lotin, kirill va yangi lotin (Ö, Ğ, Ş, Ç).

## Fayllar
- `index.html` — saytning o'zi (GitHub Pages shu faylni ochadi)
- `support.js` — sahifa ishlashi uchun yordamchi skript
- `apps-script/Code.gs` — Google Sheets bazasi uchun Apps Script kodi

## Google Sheets'ni ulash
1. Google Sheets'da yangi jadval oching (masalan, «Firma 2026 baza»).
2. **Kengaytmalar → Apps Script**. Ichidagi kodni o'chirib, `apps-script/Code.gs` ni to'liq qo'ying va saqlang.
3. Xohlasangiz, koddagi `PAROL` qatoriga parol yozing.
4. **Joylashtirish → Yangi joylashtirish → Veb-ilova**: «Kim nomidan» — Men, «Kim kira oladi» — Hamma. Ruxsat bering.
5. Chiqqan veb-ilova URL'ini (…/exec) saytdagi **Sozlamalar** sahifasiga qo'ying, parolni yozing va **Saqlash va ulanish** ni bosing.
6. Birinchi marta **Hozirgi ma'lumotlarni Sheets'ga yuborish** tugmasini bosing.

Shundan keyin har bir o'zgarish avtomatik Google Sheets'ga yoziladi va boshqa kompyuterlarda ham ko'rinadi
(har bir kompyuterda Sozlamalar'ga bir marta URL va parolni kiritish kerak).

Apps Script kodi o'zgartirilsa: **Joylashtirish → Joylashtirishlarni boshqarish → tahrirlash → Yangi versiya**.

## Mashinalar va SIM kartalar
- **Mashinalar**: davlat raqami, rusumi, GPS qurilma (IMEI, plomba), SIM karta, haydovchi, holati (Faol / Bekor qilingan / Brak).
- **SIM kartalar**: raqam, operator, tarif, oylik to'lov, kimniki, holati. Qaysi mashinaga biriktirilgani avtomatik ko'rinadi.
- Birinchi ochilganda UZGPS AKT №20484 bo'yicha 12 ta mashina va SIM karta o'zi kiritiladi.

Bu bo'limlar Google Sheets'ga saqlanishi uchun `apps-script/Code.gs` ni yangilang
(**Joylashtirish → Joylashtirishlarni boshqarish → tahrirlash → Yangi versiya**).

## Karta (GPS)
Menyudagi **Karta (GPS)** bo'limi mashinalarni xaritada jonli ko'rsatadi (Traccar serveridan, har 10 soniyada).
1. Bo'limda **Sozlama**: server manzili (`https://demo3.traccar.org`), Traccar akkaunti email va paroli.
2. Traccar'dagi qurilma **IMEI** yoki **nomi (davlat raqami)** Mashinalar bo'limidagi bilan bir xil bo'lsa, avtomatik bog'lanadi.
3. Telefonni sinash: Traccar Client ilovasi → Server URL `http://demo3.traccar.org:5055` → Device identifier'ni Traccar saytida qurilma qilib qo'shing.

### Treklar
Karta sahifasidagi **Treklar** yorlig'i: obyekt va vaqt oralig'i (Bugun / Kecha / Hafta / Oy) tanlanadi → **Trek chizish**.
Xaritada yo'l (A → B), to'xtash joylari; chapda masofa, maks tezlik, harakat vaqti, safarlar va to'xtashlar ro'yxati.
**Excel** tugmasi safarlar va to'xtashlarni CSV faylga yuklaydi (Excel ochadi).
