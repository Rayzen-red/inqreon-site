---
title: "Как починить ошибки Supabase RLS в приложениях из Lovable и Bolt"
slug: "kak-pochinit-oshibki-supabase-rls-v-ii-prilozheniyah"
date: 2026-12-25
lang: ru
description: "Разбираем ошибку 42501, пустые ответы и утечку таблиц в Supabase для проектов на Lovable, Bolt и Cursor — как настроить права и политики без отключения RLS."
image: "/images/news/fix-supabase-rls-errors-ai-apps.webp"
imageAlt: "Открытая дверь хранилища из изумрудного стекла и латуни в тёмном коридоре, за которой светящаяся зелёная защитная сетка закрывает ряды золотых кристаллов."
sources:
  - title: "Документация Supabase: Row Level Security"
    url: "https://supabase.com/docs/guides/database/postgres/row-level-security"
  - title: "Документация Supabase: Securing your API"
    url: "https://supabase.com/docs/guides/api/securing-your-api"
  - title: "Документация Lovable: Control who can access your app's data"
    url: "https://docs.lovable.dev/features/database-access"
translationKey: "fix-supabase-rls-errors-ai-apps"
tags:
  - news
  - supabase
  - security
cta: telegram
draft: false
---

Если приложение из Lovable, Bolt, Cursor или v0 внезапно выдаёт ошибку `42501` (`new row violates row-level security policy` или `permission denied for table`), а таблица с реальными записями вдруг возвращает пустой массив `[]`, причина почти всегда в Postgres Row Level Security (RLS). Худшее, что можно сделать в такой момент, — просто выключить RLS, «чтобы заработало».

В документации Supabase прямо указано: любая таблица в открытой схеме без включённого RLS доступна на чтение и запись всем ролям, у которых есть права на неё. Поскольку публичный ключ клиента лежит прямо в браузере, отключение RLS часто открывает чужие профили, заказы и заявки любому желающему. Ниже — пошаговый способ спокойно починить доступ, не ломая защиту.

## Почему запрос падает или возвращает пустоту

Перед тем как пустить запрос из браузера к таблице, Postgres проверяет два разных уровня: **права роли (grants)** и **политики строк (policies)**.

1. **Права (grants)** решают, может ли роль (`anon` для гостей без входа, `authenticated` для вошедших пользователей) вообще делать `SELECT`, `INSERT`, `UPDATE` или `DELETE` в таблице. Если нужного права нет, PostgREST сразу возвращает ошибку `42501`, даже не доходя до политик.
2. **Политики (policies)** решают, какие именно строки видит или меняет пользователь. Как только вы включаете RLS, Supabase закрывает весь доступ через публичный ключ до появления первой политики. Запрос `SELECT` без подходящей политики не выдаст ошибку — он молча вернёт `[]`. А `INSERT` без политики `WITH CHECK` упадёт с кодом `42501`.

В проектах, собранных нейросетями, чаще всего встречаются две проблемы. Первая: ИИ включил RLS и написал политику на чтение, но забыл добавить `INSERT` или `UPDATE` (либо вообще не добавил колонку `user_id`). Вторая обратная: в части проектов новые таблицы в схеме `public` по умолчанию получают полные права для `anon` и `authenticated`, и само добавление политик эти права не отзывает.

## Шаг 1. Приведите в порядок RLS и права ролей

Откройте SQL Editor в панели Supabase (а в Lovable текущие правила можно посмотреть в меню **More -> Database -> Manage -> Policies**). Включите RLS, сначала отзовите лишние права у клиентских ролей и выдайте обратно только нужные.

Для приватной таблицы пользователей (например, `reports`) документация Supabase рекомендует делать это в одной миграции:

```sql
alter table public.reports enable row level security;

revoke all on table public.reports from anon, authenticated;

grant select, insert, update, delete on table public.reports to authenticated;
```

После этого гости без входа (`anon`) не смогут трогать таблицу, а авторизованные пользователи (`authenticated`) получат доступ только к тем строкам, которые разрешают политики. Ключ `service_role` в коде фронтенда использовать нельзя: он полностью обходит RLS и должен оставаться только на сервере или в Edge Functions.

## Шаг 2. Пропишите отдельные политики под каждое действие

Политика RLS работает как автоматическое условие `WHERE` в каждом запросе. В официальных примерах Supabase рекомендует оборачивать `auth.uid()` в подзапрос `(select auth.uid())` и задавать отдельное правило на каждую операцию:

```sql
create policy "Users can view their own reports"
on public.reports for select
to authenticated
using ((select auth.uid()) = user_id);

create policy "Users can insert their own reports"
on public.reports for insert
to authenticated
with check ((select auth.uid()) = user_id);

create policy "Users can update their own reports"
on public.reports for update
to authenticated
using ((select auth.uid()) = user_id)
with check ((select auth.uid()) = user_id);

create policy "Users can delete their own reports"
on public.reports for delete
to authenticated
using ((select auth.uid()) = user_id);
```

Проверьте код отправки формы на фронтенде: при создании строки поле `user_id` должно совпадать с ID текущего пользователя (или заполняться по умолчанию через `auth.uid()`). Если туда приходит `null` или чужой идентификатор, проверка `with check` отклонит запись с ошибкой `42501`.

Для действительно публичных данных только на чтение — например, ленты объявлений — выдавайте `anon` и `authenticated` только `grant select` и одну политику `for select` с условием `using (true)`.

## Шаг 3. Проверьте доступ с двух аккаунтов и без входа

Не ограничивайтесь проверкой в одном браузере. Откройте сайт в режиме инкогнито (роль `anon`) и под вторым тестовым аккаунтом, чтобы убедиться, что один пользователь не видит и не может перезаписать чужие строки. Если вы работаете с Supabase CLI, в документации советуют добавить SQL-тест в `supabase/tests/` и запускать `supabase test db` — так следующая правка от ИИ-ассистента не сломает доступ незаметно. В Lovable вкладка **Policies** работает только на чтение: там удобно проверять правила, просить Lovable поправить их в чате, а затем сверять итоговый SQL в Supabase.

База данных, авторизация и права доступа — именно то место, где проекты из нейросетей чаще всего спотыкаются перед релизом. Если ваше приложение на Lovable, Bolt, Cursor или v0 застряло на ошибках Supabase или вы хотите проверить безопасность перед запуском, напишите нам в [Telegram-бот Inqreon](https://t.me/Inqreon_bot) — поможем починить и довести проект до запуска.
