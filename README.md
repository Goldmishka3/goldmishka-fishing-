# Goldmishka Fishing

Браузерная рыбалка в духе «Русской Рыбалки 3». Лови рыбу, заполняй садок,
продавай улов, лови трофеи и общайся в чате.

## Как запустить

Просто откройте **`index.html`** в браузере (дважды кликните по файлу или
перетащите в окно браузера). Для игры нужен интернет — используется Firebase
SDK (чат, онлайн-счётчик). Без сети игра запустится, но чат будет в локальном
демо-режиме.

## Возможности

- 750+ видов рыбы с фото
- 559 водоёмов с реальными фото (по 3 снимка на водоём — под точку ловли)
- 3 удочки с переключением 1/2/3
- Ловля на поплавок, спиннинг, фидер и в отвес (море)
- Весовые категории: незачёт / зачёт / трофей / редкий трофей
- Зал трофеев, таксидермист (чучела), именование редких трофеев
- Рыболовная база с книгой услуг (магазин, бар, новости, команды…)
- Онлайн-чат и счётчик игроков через Firebase Firestore
- Управление: пробел — заброс, W — подсечка, G — леска, H — удочка, 1/2/3 — слот удочки

## Структура

```
index.html      — игра (один файл)
config.js       — Firebase-конфиг (ключи вставить сюда)
photos/         — фото водоёмов
fish_images/    — фото рыб
```

## Настройка чата (Firebase Firestore)

1. Создайте проект на https://console.firebase.google.com
2. Добавьте Web-приложение, скопируйте firebaseConfig в `config.js`
3. Поставьте `window.FIREBASE_ENABLED = true`
4. В Firestore создайте коллекции `chat_messages` и `online_users`
5. Вкладка **Security** (Rules) — опубликуйте правила с цензурой:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /chat_messages/{id} {
      allow read: if true;
      allow create: if validMessage(request.resource.data);
      allow update, delete: if false;
    }
    match /online_users/{id} {
      allow read: if true;
      allow create, update: if request.resource.data.ts is number
                          && request.resource.data.ts > 0;
      allow delete: if false;
    }
    function validMessage(data) {
      return data is map
        && data.text is string
        && data.text.size() > 0
        && data.text.size() <= 300
        && noBadWords(data.text)
        && data.who is string
        && data.who.size() <= 30
        && data.ts is number;
    }
    function noBadWords(text) {
      return !text.matches('(?i)хуй|пизд|бля|ебал|ебан|сука|мудак|гандон|шлюх')
          && !text.matches('(?i)fuck|shit|bitch|dick|asshole|cunt|whore');
    }
  }
}
```

## Сборка из исходника

Игра собирается скриптом Node:

```
node build_html_game.cjs
```

Он читает данные Unity-проекта (`client/Assets/Scripts`) и генерирует `html/index.html`.

## Лицензия

Личный проект. Фото водоёмов и рыб — из открытых источников (Wikimedia Commons
и др., подробнее в `credits.json` рядом с каждым набором фото).