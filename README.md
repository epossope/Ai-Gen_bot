<h1 align="center"><img src="docs/github-cover.svg" alt="AI Studio" width="460"></h1>

Демонстрационный Telegram-бот и Mini App для генерации, редактирования и стилизации изображений.

**Демо · Python · FastAPI · Telegram Mini App**

## Возможности

- Меню бота, ввод запроса и выбор стилизации.
- Разделы генерации, редактирования, профиля и истории.
- API и временное хранилище; результат генерации — синтетическая SVG-заглушка.

## Как запустить

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
Copy-Item .env.example .env
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

- Mini App: http://localhost:8000/webapp
- Проверка API: http://localhost:8000/health
- Для бота установите `START_BOT_IN_API=true`, укажите собственный `TELEGRAM_BOT_TOKEN` и доступный HTTPS-адрес Mini App; для локального API без бота токен не нужен.

## Ограничения

Это демонстрация интерфейса, а не рабочий генератор. Интеграции с AI-провайдерами, реальные платежи, административные инструменты и постоянная база данных отсутствуют. Не используйте демо для хранения пользовательских данных или приёма оплаты.
