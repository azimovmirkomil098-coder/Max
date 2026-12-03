# Anime World Telegram Bot

Python 3.11+ / Aiogram 3 / MongoDB Atlas / Render Worker.

## Render sozlamalari
- New -> Background Worker (yoki render.yaml orqali Worker)
- Build Command: `pip install -r requirements.txt`
- Start Command: `python main.py`
- Environment Variables: `.env.example` dagi qiymatlarni kiriting.

Bot doimiy polling ishlatgani uchun Render Web Service emas, Background Worker tanlanadi.

## MongoDB Atlas ulash
1. https://www.mongodb.com/atlas/database saytida bepul hisob oching.
2. Create/Build a database -> M0 Free cluster tanlang.
3. Database Access bo'limida database user va kuchli parol yarating.
4. Network Access -> Add IP Address -> `0.0.0.0/0` kiriting (Render serverlari IP manzili almashishi mumkin; xavfsizlik nuqtai nazaridan faqat kerakli IP diapazoni bo'lsa, shuni cheklang).
5. Cluster -> Connect -> Drivers -> Python tanlang va connection string nusxasini oling.
6. `MONGO_URI` ichidagi USERNAME va PASSWORD ni almashtiring. Parolda maxsus belgilar bo'lsa URL-encode qiling.
7. Render -> Environment -> `MONGO_URI` ga to'liq URI ni joylang.

MongoDB ichida database/collectionlarni oldindan yaratish shart emas. Bot birinchi ma'lumot yozilganda ularni avtomatik yaratadi.

## Telegram sozlash
1. @BotFather orqali bot yarating va tokenni oling.
2. Telegram ID ni @userinfobot orqali aniqlab, `OWNER_ID` ga kiriting.
3. Botni majburiy va post kanallariga admin qilib qo'shing.
4. Majburiy kanalda botga a'zolikni tekshirish imkoniyati, post kanalida esa post yuborish huquqi bo'lsin.

## Admin
`/admin` buyrug'i yoki startdan keyingi admin panel orqali boshqariladi.
Owner ID Render'dagi `OWNER_ID` orqali belgilanadi. Yangi admin qo'shish uchun Admin tayinlash bo'limidan uning raqamli Telegram ID sini kiriting.

## Muhim eslatma
Bu boshlang'ich ishlaydigan loyiha. Rejali post vaqtini UTC formatda kiriting. Masalan, Toshkent vaqti bilan 18:30 uchun UTC 13:30 ni yozing. Ishlab chiqarishga qo'yishdan oldin test bot va yopiq test kanalida tekshiring.
