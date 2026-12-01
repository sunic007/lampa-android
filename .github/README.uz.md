<picture><img src="../docs/logo.png" width="210" align="left" alt="Lampa"></picture>

<p align="center"><b>Android'dagi Lampa</b> uchun <b>Sunic Apps</b> imkoniyatlari — telefon, planshet, Android TV va pristavkalar.<br>Telegram-bot, «to'xtagan joydan davom ettirish», pleer qo'riqchisi va manbani avtomatik tanlash — alohida ilovasiz, plagin sifatida.</p>

<p align="center">
<a href="https://github.com/sunic007/lampa-android/tags"><img src="https://img.shields.io/github/v/tag/sunic007/lampa-android?style=flat-square&label=version&color=2f81f7" alt="version"></a>
<picture><img src="https://img.shields.io/badge/Lampa-plugin-3ddc84?style=flat-square&logo=android&logoColor=white" alt="Lampa plugin"></picture>
<picture><img src="https://img.shields.io/badge/Telegram-bot-26a5e4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram bot"></picture>
<a href="https://t.me/sunicapps"><img src="https://img.shields.io/badge/Telegram-help-26a5e4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

<p align="center"><a href="README.md"><img src="https://flagcdn.com/h60/gb.png" height="30" align="middle" alt=""> English</a>&nbsp;&nbsp;&nbsp;<a href="README.ru.md"><img src="https://flagcdn.com/h60/ru.png" height="30" align="middle" alt=""> Русский</a>&nbsp;&nbsp;&nbsp;<picture><img src="https://flagcdn.com/h60/uz.png" height="30" align="middle" alt=""></picture> <b>O'zbekcha</b></p>

<p align="center"><sub>Bepul · <a href="https://sunic.stream">sunic.stream</a> · Android 6+ · <a href="CHANGELOG.md">Yangiliklar</a> (RU) · <a href="../docs/DEVELOPMENT.md">Dasturchilar uchun</a> (RU)</sub></p>

<br clear="left">

## Qanday ulash

<div align="justify">

1. Android'da Lampa'ni oching — masalan, <b>Lampa BS</b>.
2. <b>Настройки → Расширения → Добавить плагин</b> (Sozlamalar → Kengaytmalar → Plagin qo'shish).
3. Manzilni qo'ying va tasdiqlang:

</div>

```
https://sunic.stream/sunic.js
```

<div align="justify">

Eski manzil <code>https://sunic007.github.io/lampa-android/sunic.js</code> ham ishlayveradi.

4. Lampa'ni qayta ishga tushiring. Sozlamalarda <b>«Sunic Apps»</b> bo'limi paydo bo'ladi — «Синхронизация» (Sinxronizatsiya) ostida.

Shundan keyin plagin GitHub'dan o'zi yangilanadi: yangi versiya Lampa keyingi ishga tushganda o'rnatiladi. Darhol — Sozlamalar → Sunic Apps → «Обновление» → «Проверить и обновить».

</div>

<p align="center">
  <picture><img src="../docs/screenshots/01.webp" width="24.4%" alt="Lampa sozlamalaridagi Sunic Apps bo'limi"></picture>
  <picture><img src="../docs/screenshots/02.webp" width="24.4%" alt="Sunic Apps bo'limlari: pleer, manbalar, Telegram-bot, interfeys, yangilanish"></picture>
  <picture><img src="../docs/screenshots/03.webp" width="24.4%" alt="Pleer sozlamalari: qo'riqchi, internet tezligiga mos sifat"></picture>
  <picture><img src="../docs/screenshots/04.webp" width="24.4%" alt="Telegram-botni ulash"></picture>
</p>

## Qayerda ishlaydi

<div align="justify">

Sunic Apps bilan o'sha Lampa istalgan platformada ishlaydi — <a href="https://sunic.stream">sunic.stream</a>:

- <b>Android</b> — televizor, pristavka, telefon: shu plagin, <code>https://sunic.stream/sunic.js</code> (yuqoriga qarang).
- <b>Istalgan Smart TV</b> — Samsung, LG, Android TV va boshqalar — <b>Media Station X</b> ilovasi orqali: <b>Settings → Start Parameter → Setup</b> → <code>sunic.stream</code>. Dasturchi rejimi kerak emas.
- <b>Brauzer</b> — <a href="https://sunic.stream/lampa/">sunic.stream/lampa</a>. Brauzerda Skaz manbalari ochilmaydi (Skaz serverlari faqat http'da, sahifa esa https'da); Online Mod va Z01 ishlaydi.
- <b>Samsung Smart TV</b> — eng to'liq versiya: <a href="https://github.com/sunic007/lampa-samsung">Samsung uchun Lampa</a> ilovasi (televizor ovoz balandligini eslab qolish, Smart Hub paneli, ilovani yopadigan uyqu taymeri, televizor pleeri AVPlay).

</div>

## Imkoniyatlar

<div align="justify">

<a href="https://github.com/sunic007/lampa-samsung">Samsung uchun Lampa</a>dagi imkoniyatlarning o'zi — bu bir xil kod:

- <b>Telegram-bot</b>: telefondan qidirish, «▶️ Смотреть» (Ko'rish) — film Lampa'da boshlanadi, yangi qismlar va «yaxshi sifatda chiqdi» xabarlari. Bir nechta qurilma uchun bitta bot — «Подключить через бота» (Bot orqali ulash) kodi.
- <b>To'xtagan joydan davom ettirish</b>: bitta OK — o'sha qism, o'sha manba, o'sha ovoz.
- <b>Pleer qo'riqchisi</b>: video qotib qolsa — qayta ishga tushirish, boshqa sifat yoki boshqa manba.
- <b>Ko'rish paytida</b>: kirish va titrlarni o'tkazib yuborish, «Keyingi qism» sanog'i, «Hali ko'ryapsizmi?», uyqu taymeri, audio yo'lakni eslab qolish.
- <b>Manbalar</b>: manbani avtomatik tanlash, oldindan tekshirish, Skaz serverlarini tanlash, tanlash uchun boshqa onlayn manbalar.
- <b>Interfeys</b>: kartochkada bitta «Смотреть» tugmasi, menyuda «Турецкие сериалы» (Turk seriallari) va «Мультики» (Multfilmlar), ishga tushganda «Новые серии» (Yangi qismlar).
- <b>Telekanallar</b>: menyudagi «Телеканалы» bandi — bepul kanal ro'yxatlari, o'z pleylistlaringiz va teledastur.

Samsung uchun Lampa'ning yangi versiyasi chiqsa — keyingi ishga tushirishda xuddi shu imkoniyatlar va sozlamalar bu yerda ham o'zi paydo bo'ladi.

</div>

## Samsung uchun Lampa'dan farqi

<div align="justify">

- <b>Pleer, reklama va Lampa'ning o'zini yangilash</b> — ilovaga bog'liq, plagin ularga tegmaydi. «Ko'rish paytida» imkoniyatlari Lampa'ning ichki pleerida ishlaydi.
- <b>Bot Lampa ochiq turganda javob beradi</b> (Samsung televizorida u Lampa yopiq bo'lsa ham ishlaydi — u yerda bu paket xizmati).
- <b>Faqat Samsung'da bor narsalar yo'q</b>: Smart Hub paneli va televizor ovozi.
- <b>«Парсер» (Parser) va «TorrServer»</b> darhol ko'rinadi (televizorda ular kerak bo'lgunicha yashirin).

</div>

## Ko'p beriladigan savollar

<details>
<summary><b>Kengaytmalarda 404 xatosi yoki «Не удалось проверить» (tekshirib bo'lmadi)</b></summary>
<br>
<div align="justify">Manzilni tekshiring — u aynan <code>https://sunic.stream/sunic.js</code> (yoki eski <code>https://sunic007.github.io/lampa-android/sunic.js</code>) bo'lishi kerak. «Tekshirib bo'lmadi» internet sekin bo'lganda chiqadi: Lampa'ni qayta ishga tushiring — plagin yuklangan bo'lsa, «Sunic Apps» bo'limi paydo bo'ladi.</div>
</details>

<details>
<summary><b>Televizordagi o'sha botni qanday ulash mumkin</b></summary>
<br>
<div align="justify">Android'da: <b>Настройки → Sunic Apps → Telegram-бот → «Подключить через бота»</b> — ekranda kod paydo bo'ladi. Uni Telegram'da televizorda ishlab turgan botga yuboring. Tokenni qayta kiritish shart emas.</div>
</details>

<details>
<summary><b>Qaysi ilovalar mos keladi</b></summary>
<br>
<div align="justify">Ilova ko'prigi bor Android uchun Lampa — masalan, <b>Lampa BS</b>. Lampa BS 0.1.0.935 (Lampa 3.3.2) da tekshirilgan. Boshqa ilovada nimadir noto'g'ri bo'lsa, <a href="https://t.me/sunicapps">guruhga</a> yozing.</div>
</details>

<details>
<summary><b>Qanday o'chirish mumkin</b></summary>
<br>
<div align="justify"><b>Настройки → Расширения</b> (Sozlamalar → Kengaytmalar) → «Sunic Apps» plagini → o'chirish, so'ng Lampa'ni qayta ishga tushiring.</div>
</details>

## Ma'lumotlar va maxfiylik

<div align="justify">

Plagin reklama qo'shmaydi, dasturchi sizning shaxsiy ma'lumotlaringizni olmaydi. Yagona statistika — sunic.stream uchun anonim hisoblagich («hozir ko'ryapti» va «bir oyda»): Lampa ochiq ekan, u har 10 daqiqada qurilmaning o'zida yaratilgan tasodifiy raqamni va qurilma turini (Samsung, televizor, Android, brauzer) yuboradi — hisoblagichning o'zi IP-manzil, ism va nima ko'rayotganingizni saqlamaydi (faqat sanash uchun anonim «iz»), 30 kundan eski yozuvlar o'chiriladi. Har qanday saytdagidek, xosting veb-serverining jurnali so'rov IP-manzilini bir muddat saqlashi mumkin; biz uni statistika uchun ishlatmaymiz. Telegram-bot qurilmangizdagi Lampa'da ishlaydi: uning tokeni, siz ruxsat bergan odamlar va ro'yxatlaringiz faqat o'sha yerda saqlanadi. Telefonni ulash ntfy.sh xizmati orqali shifrlangan holda o'tadi. Filmlar haqidagi ma'lumotlar — TMDB'dan. AI-qidiruv tavsif yoki skrinshotni faqat siz kalitini qo'shgan AI xizmatiga yuboradi. Lampa'da yoqadigan uchinchi tomon onlayn manbalari ilova ichida ishlaydi — faqat ishonganlaringizni yoqing.

</div>

## Loyihadan foydalanish

<div align="justify">

Plaginni o'z loyihangiz, yig'ma, maqola yoki videoda ishlatmoqchimisiz? Marhamat — faqat <b>shu repozitoriyga havola qoldiring</b>. <b>Menga xabar bersangiz</b> (ixtiyoriy) xursand bo'laman: <a href="https://t.me/sunicapps">Telegram guruhiga</a> yozing yoki <a href="https://github.com/sunic007/lampa-android/issues/new/choose">issue</a> oching. Kod — MIT litsenziyasi bo'yicha.

</div>

## Loyihani qo'llab-quvvatlash

<div align="justify">

Sunic Apps — bepul. Plagin sizga yordam bergan bo'lsa, rivojlanishini <a href="https://github.com/sponsors/sunic007"><b>GitHub Sponsors</b></a>da qo'llab-quvvatlashingiz mumkin (Lampa'da: «Настройки → Sunic Apps → Обновление → Поддержать проект»).

</div>

---

<div align="justify"><sub>Loyiha filmlar, seriallar va boshqa materiallarni saqlamaydi, joylamaydi va tarqatmaydi hamda u bilan ishlatilishi mumkin bo'lgan kontent xizmatlariga aloqador emas. Android — Google LLC savdo belgisi; loyiha Google'ga aloqador emas. Telegram — Telegram FZ-LLC savdo belgisi; loyiha Telegram'ga aloqador emas. Filmlar haqidagi ma'lumotlar — <a href="https://www.themoviedb.org">TMDB</a>: bu mahsulot TMDB API'dan foydalanadi, lekin TMDB tomonidan ma'qullanmagan va sertifikatlanmagan. Lampa — <a href="https://github.com/yumata/lampa">yumata/lampa</a> loyihasi; Lampa BS ilovasi, plaginlar va server — <a href="https://lampabs.com">byskaz</a>; plagin ularni o'zgartirmaydi va ularning tarkibiga kirmaydi. Uchinchi tomon komponentlari — <a href="../licenses/THIRD_PARTY_NOTICES.md">THIRD_PARTY_NOTICES.md</a>.</sub></div>
