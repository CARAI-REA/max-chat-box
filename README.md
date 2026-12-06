# Бот MAX для чата РЭУ

Это отдельная система. Она не ставится рядом с аватаром, не читает его файлы и не использует его процессы.

Папка переносится на свой сервер целиком. Боту нужен только интернет: он сам ходит в MAX и в `https://ai-chat.rea.ru`. Входящие порты и свой сертификат не нужны.

Серверу достаточно обычного выхода в интернет. Из сети университета имя `ai-chat.rea.ru` открывается как `10.190.0.17`, снаружи — как `194.85.206.17`. Это один и тот же чат.

## Что заполнить

Секретов два:

- `MAX_BOT_TOKEN` — токен бота MAX;
- `CHAT_API_KEY` — ключ чата `https://ai-chat.rea.ru`, заголовок `X-Server-Key`.

`CHAT_USER_REF` оставьте `max-bot`. Это отдельный контур диалогов на том же адресе чата. У каждого человека в MAX свой диалог: `external_ref` вида `max-<id>`.

## Запуск

1. Скопируйте папку `max-bot` на сервер, например в `/opt/max-bot`.
2. Поставьте Python 3.9 или новее: `sudo apt install python3 ca-certificates`.
3. В папке выполните `cp env.example .env` и впишите токен и ключ.
4. Закройте файл от остальных: `chmod 600 .env`.
5. Проверьте оба сервиса: `python3 bot.py --check`. Должны появиться имя бота и `dialog_id`.
6. Запустите: `python3 bot.py`. Напишите боту в MAX. Старые сообщения он не разбирает, отвечает только на новые. Вопросы пишутся в `questions.log` в этой же папке, на экран не выводятся.
7. Чтобы бот жил после выхода из консоли и поднимался сам:

```bash
sudo cp /opt/max-bot/max-bot.service /etc/systemd/system/max-bot.service
sudo systemctl daemon-reload
sudo systemctl enable --now max-bot
sudo systemctl status max-bot
journalctl -u max-bot -f
```

Если папка лежит не в `/opt/max-bot`, поправьте пути в `max-bot.service` до копирования в systemd.

## Как идёт вопрос

1. `GET https://platform-api2.max.ru/updates` с заголовком `Authorization: <токен>`.
2. `POST https://ai-chat.rea.ru/api/v1/dialogs/ensure` с `user_ref=max-bot` и `external_ref`.
3. `POST https://ai-chat.rea.ru/api/v1/chat` с текстом вопроса. Заголовок `X-Server-Key`.
4. Ответ читается из `GET /api/v1/chat/{request_id}/events`, а если потока нет — из `GET /api/v1/chat/{request_id}/result`.
5. Текст уходит в MAX: `POST https://platform-api2.max.ru/messages`.

## Если проверка не проходит

- `MAX не принял токен` — токен скопирован с пробелом или бот уже подписан на webhook. Webhook и этот режим вместе не работают. Подписку можно снять методом `DELETE /subscriptions` с тем же заголовком.
- `Чат не принял ключ` — неверный `CHAT_API_KEY` или с сервера не открывается `https://ai-chat.rea.ru`. Проверка: `curl -I https://ai-chat.rea.ru`.
- Ошибка сертификата на `platform-api2.max.ru` — на сервере нет корневого сертификата Минцифры. Его ставят в доверенные по инструкции MAX: https://dev.max.ru/docs-api/
