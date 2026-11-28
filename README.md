# Шаблон репозитория с Telegram-уведомлениями

При каждом `push` GitHub Actions запускает [`.github/workflows/telegram-notify.yml`](.github/workflows/telegram-notify.yml) и отправляет в Telegram-канал автора, ветку, ссылку на diff и текст каждого коммита.

## Секреты репозитория

В `Settings → Secrets and variables → Actions` должны быть заданы два секрета:

- `TELEGRAM_BOT_TOKEN` — токен бота от `@BotFather` (бот должен быть админом канала с правом публикации)
- `TELEGRAM_CHAT_ID` — `@channel_username` для публичного канала или `-100...` для приватного

## Быстрое создание нового репозитория

С помощью локального скрипта `new-tg-repo` (создаёт репо из этого шаблона, клонирует его и автоматически загружает секреты из `~/.config/tg-notify.env`):

```bash
new-tg-repo my-project            # приватный (по умолчанию)
new-tg-repo my-project --public   # публичный
```
