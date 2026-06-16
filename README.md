# Telegram bot: email to Google Sheets

Бот принимает email от пользователя в Telegram, проверяет формат и записывает строку в Google Таблицу:

```text
telegram_login | email
```

## 1. Установка

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## 2. Telegram token

1. Откройте BotFather в Telegram.
2. Создайте бота командой `/newbot`.
3. Скопируйте token в `.env`.

## 3. Google Sheets

1. Создайте проект в Google Cloud.
2. Включите Google Sheets API.
3. Создайте Service Account.
4. Скачайте JSON-ключ и положите его рядом с `bot.py`, например как `service-account.json`.
5. Откройте JSON и найдите поле `client_email`.
6. Дайте этому email доступ на редактирование к вашей Google Таблице.
7. Скопируйте ID таблицы из ссылки:

```text
https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit
```

## 4. Настройка `.env`

Скопируйте `.env.example` в `.env` и заполните значения:

```bash
copy .env.example .env
```

```env
TELEGRAM_BOT_TOKEN=ваш_telegram_token
GOOGLE_SPREADSHEET_ID=id_вашей_таблицы
GOOGLE_SERVICE_ACCOUNT_FILE=service-account.json
GOOGLE_WORKSHEET_NAME=Emails
```

Для Railway вместо файла `service-account.json` удобнее использовать переменную окружения:

```env
GOOGLE_SERVICE_ACCOUNT_JSON={"type":"service_account","project_id":"..."}
```

Вставьте туда все содержимое JSON-ключа Service Account одной строкой. Файл `service-account.json` в GitHub отправлять не нужно и небезопасно.

## 5. Запуск

```bash
python bot.py
```

После `/start` отправьте боту email. Если формат корректный, он добавит строку в лист `Emails`.
