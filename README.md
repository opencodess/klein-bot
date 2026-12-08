# klein-bot

**Telegram-бот для KLEIN** — выдаёт лицензии и ключи активации макроса KLEIN.

Бот: [@Kleinhvh](https://t.me/Kleinhvh) · Канал: [t.me/Kleinhvh](https://t.me/Kleinhvh) · Поддержка: [@oftencom](https://t.me/oftencom)

---

## Что делает

- 🤖 Принимает команду `/start` с ключом и привязывает аккаунт
- 🔑 Выдаёт лицензионные ключи активации для KLEIN
- 📦 Отдаёт клиент макроса KLEIN.exe (актуальный релиз)- 📦 Отдаёт клиент макроса KLEIN.exe (актуальный релиз)
- 🗂 Раздел «Файлы» — доступ подписчикам канала
- 👤 Админ-панель: просмотр пользователей, ключей, времени, города, онлайн

## Технологии

- Python + [python-telegram-bot](https://python-telegram-bot.org/) (или aiogram)
- Деплой: Docker / Cloudflare Workers (вебхук)
- Хранилище: Cloudflare KV / БД

## Запуск

```bash
pip install -r requirements.txt
python bot.py
```

Переменные окружения: `BOT_TOKEN`, `ADMIN_IDS`, `WEBHOOK_URL`.

## Связанные проекты

- [klein-macro](https://github.com/opencodess/klein-macro) — клиент KLEIN для Windows
- Сайт: https://opencodess.github.io/klein-macro/
- Лот на FunPay: https://funpay.com/lots/offer?id=84321875

---

© KLEIN
