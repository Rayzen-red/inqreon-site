---
title: "Ошибка 404 при обновлении страницы после деплоя Lovable или Bolt"
slug: "oshibka-404-pri-obnovlenii-stranitsy-lovable-bolt"
date: 2026-12-30
lang: ru
description: "Главная открывается, а при обновлении /dashboard выходит 404? Разбираем, почему так и как починить на Vercel, Netlify и Cloudflare Pages по официальной документации."
image: "/images/news/fix-404-on-refresh-lovable-bolt-vercel-netlify.webp"
imageAlt: "Светящийся дверной проём парит в тёмной пустоте, а яркая дорожка света возвращает все блуждающие стрелки к одной центральной двери."
sources:
  - title: "Документация Vercel: Vite на Vercel (раздел про SPA)"
    url: "https://vercel.com/docs/frameworks/frontend/vite"
  - title: "Документация Netlify: перезаписи и прокси"
    url: "https://docs.netlify.com/manage/routing/redirects/rewrites-proxies/"
  - title: "Netlify: как развернуть приложение Lovable на Netlify"
    url: "https://www.netlify.com/knowledge-base/deploy-your-lovable-app-to-netlify/"
  - title: "Документация Cloudflare: как Pages отдаёт страницы"
    url: "https://developers.cloudflare.com/pages/configuration/serving-pages/"
  - title: "Документация Lovable: деплой, хостинг и владение кодом"
    url: "https://docs.lovable.dev/tips-tricks/deployment-hosting-ownership"
translationKey: "fix-404-on-refresh-lovable-bolt-vercel-netlify"
tags:
  - news
  - lovable
  - deployment
cta: telegram
draft: false
---
Вы перенесли приложение из Lovable или Bolt на Vercel или Netlify. Главная грузится, меню работает, но стоит обновить страницу `/dashboard`, и вместо неё 404. Или клиент открывает присланную ссылку и видит ошибку. Приложение при этом цело: хостинг просто не знает о ваших маршрутах. Лечится одним маленьким файлом.

## Откуда 404 при обновлении страницы

Многие приложения из Lovable и Bolt устроены как одностраничные приложения на React и Vite. После сборки остаётся один `index.html` и файлы JavaScript, а что показать по адресу `/dashboard` или `/settings`, решает роутер прямо в браузере. Пока вы кликаете по ссылкам внутри приложения, к серверу за новой страницей никто не ходит, поэтому всё работает.

При обновлении или прямом заходе браузер спрашивает у хостинга файл `/dashboard`. Такого файла нет, и сервер честно отвечает 404. В [инструкции Netlify для приложений Lovable](https://www.netlify.com/knowledge-base/deploy-your-lovable-app-to-netlify/) так и сказано: без запасного правила обновление маршрута даёт 404. Значит, хостингу нужно объяснить: на любой адрес, за которым нет реального файла, отдавай `index.html`, дальше разберётся роутер.

Сначала проверьте тип проекта. Если в репозитории есть файл `vite.config` и один `index.html`, инструкция ниже ваша. В [документации Lovable](https://docs.lovable.dev/tips-tricks/deployment-hosting-ownership) отдельно оговорено, что новые приложения на TanStack Start выполняют серверный код и им нужен хостинг, который этот код запускает. Для них смотрите руководство по хостингу TanStack Start.

## Vercel: файл vercel.json

[Документация Vercel по Vite](https://vercel.com/docs/frameworks/frontend/vite) предупреждает, что прямые ссылки в SPA на Vite сами по себе не заработают. Создайте в корне репозитория, рядом с `package.json`, файл `vercel.json`:

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

Закоммитьте его и запустите деплой заново. Если в вашем `vercel.json` уже включён `cleanUrls`, Vercel просит писать путь без расширения: вместо `/index.html` будет `/`.

## Netlify: файл _redirects

В папке `public/` создайте файл `_redirects` без расширения. Vite сам скопирует его в собранную версию. Внутри одна строка:

```
/* /index.html 200
```

Код `200` здесь важен. Как пишет [Netlify](https://docs.netlify.com/manage/routing/redirects/rewrites-proxies/), с ним сервер отдаёт `index.html`, не меняя адрес, и в строке браузера остаётся `/dashboard`. С `301` или `302` каждого посетителя выкидывало бы на главную. Если других правил несколько, это ставьте последним. Картинки и другие настоящие файлы продолжат грузиться: Netlify не трогает существующие пути, пока вы не добавите `!`.

## Cloudflare Pages: лишний 404.html

Cloudflare Pages и так отдаёт `index.html`, если файл не найден. Подвох описан в [документации](https://developers.cloudflare.com/pages/configuration/serving-pages/): файл `404.html` в корне собранной версии этот механизм отключает. Если на Cloudflare при обновлении выходит 404, поищите `404.html` в `public/` или в папке сборки и уберите его или перенесите во вложенную папку.

## Как проверить, что всё починилось

После деплоя откройте глубокую ссылку в режиме инкогнито, обновите несколько внутренних страниц и пройдите по ссылкам из писем: сброс пароля, приглашения. Если 404 пропала, а вход всё равно уводит не туда, это уже другая проблема. Netlify в той же инструкции напоминает: после переезда новый домен нужно добавить в Site URL и список адресов перенаправления в Supabase.

Если после переезда из Lovable или Bolt приложение всё ещё сыпется на маршрутах, входе или переменных окружения, напишите нам в [Telegram-бот](https://t.me/Inqreon_bot). Доведём деплой до рабочего состояния.
