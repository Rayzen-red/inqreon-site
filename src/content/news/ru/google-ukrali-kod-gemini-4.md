---
title: "Хакер скопировал код Gemini 4 из тестовой среды Google"
slug: "google-ukrali-kod-gemini-4"
date: 2026-12-30
lang: ru
description: "Google сообщила, что в Рождество злоумышленник через учётную запись сотрудника скопировал код Gemini 4 Hydrogen и Carbon. Что известно и какой урок для своих проектов."
image: "/images/news/google-gemini-4-code-stolen-test-environment.webp"
imageAlt: "Светящийся кристальный мозг в стеклянном хранилище, в приоткрытой боковой двери торчит ключ, и тонкий луч света утекает в ночь."
sources:
  - title: "Google: несанкционированное копирование данных из тестовой среды"
    url: "https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/"
  - title: "Reuters (через New York Post): хакер украл код двух моделей Gemini"
    url: "https://nypost.com/2026/12/29/business/google-says-hacker-stole-code-of-two-gemini-ai-models-in-data-breach/"
  - title: "Decrypt: ФБР расследует кражу кода моделей Google"
    url: "https://decrypt.co/385781/fbi-investigates-hack-stole-code-google-most-powerful-ai-model"
  - title: "SiliconANGLE: хакеры украли код моделей Carbon и Hydrogen"
    url: "https://siliconangle.com/2026/12/29/hackers-steal-code-of-googles-carbon-and-hydrogen-models/"
  - title: "The Guardian: у Google украли код, связанный с моделями Gemini"
    url: "https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas"
translationKey: "google-gemini-4-code-stolen-test-environment"
tags:
  - news
  - google
  - security
cta: telegram
draft: false
---
29 декабря Google сообщила, что 24 и 25 декабря злоумышленник проник в отдельную облачную тестовую среду и скопировал код двух её публичных моделей: Gemini 4 Hydrogen и Gemini 4 Carbon. Вход, как пишет [сама Google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/), открыла «уязвимость, связанная с учётными данными сотрудника». Тем, кто работает с Gemini API, сейчас ничего делать не нужно. А вот тем, у кого есть свой тестовый стенд, эта история полезна.

## Что рассказала Google

Пост подписали вице-президент Google по инженерной безопасности Хизер Адкинс и директор по безопасности Google Cloud Крис Бетц. По их словам, атакующий получил «копии кода из версий» двух моделей, после чего команда безопасности закрыла ему доступ.

Google перечисляет и то, чего не нашла. Признаков подмены моделей нет, участия своих сотрудников нет, доступа к данным клиентов, пользователей и к обучающим данным тоже нет. Следов того, что злоумышленник добрался до других моделей, включая ещё не вышедшие, компания не видит. Сервисы работают как обычно, расследование идёт вместе с правоохранительными органами.

По данным [Decrypt](https://decrypt.co/385781/fbi-investigates-hack-stole-code-google-most-powerful-ai-model), Alphabet сообщила о взломе в Комиссию по ценным бумагам США как о существенном киберинциденте, но оценку ущерба не назвала.

## Главный вопрос: что именно скрывается за словом «код»

Google не уточнила, что именно скопировано, а от этого зависит масштаб. Хуан Андрес Герреро-Саад из SentinelOne объяснил [Reuters](https://nypost.com/2026/12/29/business/google-says-hacker-stole-code-of-two-gemini-ai-models-in-data-breach/): если речь о программах, которые запускают модель, беда невелика. Если же под «кодом» скрыты веса, то есть итог дорогого обучения, это уже серьёзно: по ним можно частично повторить продукт Google.

[SiliconANGLE](https://siliconangle.com/2026/12/29/hackers-steal-code-of-googles-carbon-and-hydrogen-models/) ссылается на источник Financial Times: по его словам, воссоздать модели по украденному будет трудно. Это анонимное мнение, в посте Google такого нет.

Глава компании Semgrep Айзек Эванс сказал [The Guardian](https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas), что это, судя по всему, первая публично известная кража кода моделей у крупной ИИ-компании. Reuters добавляет, что за два дня до Google о киберинциденте в своих тестовых средах сообщила Mistral. Сама Google пишет, что видит много попыток получить, «дистиллировать» или вынести код моделей у неё и у других компаний.

## Что из этого касается вашего проекта

Масштаб у Google свой, но схема знакомая. Пострадал не боевой сервис, а тестовая среда, и попали туда через вход одного человека. Многие команды запирают рабочий сайт на все замки, а у тестовой копии оставляют общие аккаунты, мягкие правила и настоящие ключи прямо в настройках.

У проектов на Lovable, Bolt, Cursor или v0 то же самое бывает в миниатюре: превью-версия смотрит в рабочую базу, у тестового проекта Supabase слишком открытые правила доступа, а ключ API до сих пор лежит у бывшего подрядчика. Что можно проверить на этой неделе:

- Включите двухфакторный вход во всех аккаунтах, через которые можно выкатить сайт или попасть в базу, в том числе у коллег и фрилансеров.
- Убедитесь, что у тестовой и превью-среды свои ключи, а не боевые.
- Уберите лишних людей и токены, а ключи, которые когда-то пересылали в чате или документе, замените.

Google заметила взлом и рассказала о нём за несколько дней. Маленькому проекту обычно угрожает не хакер мирового уровня, а забытый тестовый стенд, за которым никто не следит.

Если хотите понять, что в вашем приложении торчит наружу помимо рабочей версии, напишите нам в [Telegram-бот](https://t.me/Inqreon_bot). Посмотрим доступы, ключи и окружения, пока дыры не нашли чужие.
