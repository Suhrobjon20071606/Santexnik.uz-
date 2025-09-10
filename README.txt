README - Santexnik Ustalar Sayti

1) Fayl: index.html
   - Ochib, quyidagi joylarni o'zgartiring:
     const BOT_TOKEN = 'REPLACE_WITH_YOUR_BOT_TOKEN';
     const CHAT_ID = 'REPLACE_WITH_YOUR_CHAT_ID';

   - BOT_TOKEN ni sizning Telegram bot tokeningiz bilan almashtiring (masalan: 123456:ABC-DEF...).
   - CHAT_ID — botga jo'natiladigan chat yoki guruh ID si (agar guruh bo'lsa, botni guruhga admin sifatida qo'shing).

2) CORS: Ba'zi brauzerlar Telegram Bot API ga bevosita so'rovni bloklashi mumkin (CORS sababli).
   Agar xabarlar kelmasa, ikkita yechim:
   a) Eng oson: kichik server ishlating (Node.js / PHP) — index.html bilan birga server tomon kodini ishga tushiring.
   b) Quyidagi minimal Node.js proxy fayli (misol):

const express = require('express');
const fetch = require('node-fetch');
const app = express();
app.use(express.json());
const BOT_TOKEN = 'YOUR_TOKEN';
app.post('/sendMessage', async (req, res) => {
  const r = await fetch(`https://api.telegram.org/bot${BOT_TOKEN}/sendMessage`, {method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify(req.body)});
  const j = await r.text();
  res.status(r.status).send(j);
});
app.listen(3000, ()=>console.log('proxy on 3000'));

   So'ngra browserdan fetch('/sendMessage', ...) orqali proxyga yuboring va proxy Telegramga yuboradi.

3) Telefon raqam — sahifadagi "+998200007516" ustiga bosilganda brauzer telefonga qo'ng'iroq bosadi.

4) Sayt premium ko'rinishda — dizayn CSS ichiga kiritilgan. O'zgarmoqchi bo'lsa, CSS ustida tahrir qilishingiz mumkin.

5) ZIP fayl ichida index.html va README mavjud.

Agar xohlasangiz, men server-yon (Node.js) proxy kodini ham zipga qo'shishim mumkin.