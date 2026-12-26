---
title: "Как починить Google OAuth redirect_uri_mismatch в Lovable и Bolt"
slug: "kak-pochinit-google-oauth-redirect-uri-mismatch-v-ii-prilozheniyah"
date: 2026-12-26
lang: ru
description: "Пошагово чиним ошибку Google 400 redirect_uri_mismatch и возврат на localhost:3000 после деплоя приложений из Lovable, Bolt и Cursor на Supabase Auth."
image: "/images/news/fix-google-oauth-redirect-uri-mismatch-ai-apps.webp"
imageAlt: "Две тёмные стеклянные арки, соединённые изумрудно-золотым световым мостом, где слева рассыпается сломанная красная петля, а справа чистый луч точно входит в главную арку."
sources:
  - title: "Документация Supabase: Redirect URLs"
    url: "https://supabase.com/docs/guides/auth/redirect-urls"
  - title: "Документация Supabase: Sign in with Google"
    url: "https://supabase.com/docs/guides/auth/social-login/auth-google"
  - title: "База знаний Supabase: почему redirectTo ведёт на неверный URL"
    url: "https://supabase.com/docs/guides/troubleshooting/why-am-i-being-redirected-to-the-wrong-url-when-using-auth-redirectto-option-_vqIeO"
translationKey: "fix-google-oauth-redirect-uri-mismatch-ai-apps"
tags:
  - news
  - supabase
  - auth
cta: telegram
draft: false
---

В превью всё работало, вы подключили свой домен, нажали «Войти через Google» — и получили **Error 400: `redirect_uri_mismatch`**. Либо Google всё-таки пустил пользователя, но сайт тут же перекинул его на `http://localhost:3000`.

Это одна из самых частых проблем при запуске приложений из Lovable, Bolt, Cursor и v0 на базе Supabase Auth. Чинится она за пять минут, если понимать главное: вход через Google состоит из **двух разных перенаправлений**, а не одного.

## Почему ломается вход: схема из двух шагов

Когда пользователь нажимает кнопку входа через Google, браузер проходит два этапа:

1. **Google → Supabase:** Google проверяет аккаунт и возвращает пользователя на **callback-адрес Supabase** (`https://<project-ref>.supabase.co/auth/v1/callback` или ваш кастомный auth-домен Supabase).
2. **Supabase → ваш сайт:** Supabase проверяет токен и отправляет пользователя обратно в **ваше приложение** — по адресу из `redirectTo`, списка **Redirect URLs** или поля **Site URL**.

Нейросети и краткие инструкции часто путают эти два шага. Если вписать домен вашего сайта в Redirect URI в Google Cloud — выскочит `redirect_uri_mismatch`. Если забыть поменять Site URL в Supabase — вас будет уносить на `localhost:3000`.

## Шаг 1. Чиним ошибку 400 `redirect_uri_mismatch` в Google Cloud

Откройте **Google Auth Platform** в консоли Google Cloud (раздел OAuth 2.0 Web Client ID):

1. В поле **Authorized JavaScript origins** добавьте корневой адрес сайта — например, `https://yourdomain.com` (без хвоста вроде `/app`). Локальный `http://localhost:<port>` нужен только на этапе разработки, перед запуском его лучше убрать.
2. В поле **Authorized redirect URIs** вставьте точный callback-адрес из панели Supabase (**Authentication → Sign In / Providers → Google**). Он выглядит так: `https://<your-project-ref>.supabase.co/auth/v1/callback`
3. Проверьте мелочи: лишний слеш в конце, `http://` вместо `https://` или адрес фронтенда вместо адреса Supabase сразу дают `redirect_uri_mismatch`.
4. В разделе **Data Access (Scopes)** проверьте три обязательных разрешения для Supabase: `openid` (его нужно добавить вручную), `.../auth/userinfo.email` и `.../auth/userinfo.profile`.

## Шаг 2. Убираем редирект на `localhost:3000` в Supabase

Если Google пропускает вход, но браузер улетает на `localhost:3000` или на главную вместо личного кабинета, откройте **Supabase → Authentication → URL Configuration**:

1. **Поменяйте Site URL** с `http://localhost:3000` на боевой домен (например, `https://yourdomain.com`). По документации Supabase, Site URL работает как запасной адрес, если `redirectTo` не указан или не разрешён — и именно он используется в письмах подтверждения и сброса пароля.
2. **Добавьте рабочие адреса в Redirect URLs.** Если код передаёт `redirectTo` (например, `https://yourdomain.com/dashboard` или `https://yourdomain.com/auth/callback`), этот точный адрес должен быть в списке разрешённых.
3. **Настройте превью-ветки аккуратно.** Для тестовых деплоев Vercel и Netlify Supabase поддерживает маски: `*` совпадает с символами без `.` и `/`, а `**` — с любым путём (например, `https://*-yourteam.vercel.app/**`). Но для основного боевого домена документация Supabase рекомендует прописывать точный адрес без широких масок.

## Шаг 3. Проверьте `redirectTo` в коде проекта

ИИ-генераторы нередко зашивают `http://localhost:3000` прямо в вызов `signInWithOAuth`. Убедитесь, что адрес собирается динамически от текущего домена:

```ts
await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: {
    redirectTo: `${window.location.origin}/auth/callback`,
  },
})
```

И не забудьте добавить в Redirect URLs оба варианта, если сайт открывается и с `www`, и без него (`https://yourdomain.com/auth/callback` и `https://www.yourdomain.com/auth/callback`).

## Короткий чек-лист перед запуском

- В Google Authorized Redirect URI стоит `/auth/v1/callback` от Supabase, а не адрес вашего сайта.
- В Supabase Site URL прописан боевой `https://`-домен, а не `localhost`.
- Каждый путь из `redirectTo` (включая `www` и без `www`) добавлен в Redirect URLs.
- Для доверия пользователей можно позже подключить свой auth-домен (`auth.yourdomain.com`) и пройти проверку бренда в Google, чтобы на экране входа не светился технический адрес `<project-ref>.supabase.co`.

Если вход всё равно зацикливается, слетает сессия или деплой из Lovable, Bolt, Cursor или v0 застрял на полпути — напишите нам в Telegram-бот [t.me/Inqreon_bot](https://t.me/Inqreon_bot). Поможем найти причину и спокойно довести проект до рабочего запуска.
