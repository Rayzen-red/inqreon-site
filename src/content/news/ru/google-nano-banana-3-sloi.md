---
title: "Nano Banana 3 от Google правит один предмет и режет картинку на слои"
slug: "google-nano-banana-3-sloi"
date: 2026-12-09
lang: ru
description: "8 декабря Google выпустила Nano Banana 3. Можно выделить один предмет, разложить картинку на слои, получить прозрачный фон и SVG с правимым текстом."
image: "/images/news/nano-banana-3.webp"
imageAlt: "Жёлтый банан раскрыт на прозрачные стеклянные слои, которые парят отдельно друг от друга на глубоком фиолетовом фоне."
sources:
  - title: "Nano Banana 3 brings precise creative control to your images (Google)"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/"
  - title: "Google's Nano Banana 3 adds layers to take on pro image editing (TechCrunch)"
    url: "https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/"
translationKey: "nano-banana-3"
tags:
  - news
  - google
  - image-generation
cta: telegram
draft: false
---

8 декабря Google выпустила Nano Banana 3, свою новую модель для картинок, и главная идея в том, что картинка больше не один плоский кусок. По [анонсу Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/), можно ткнуть в предмет, обвести его или описать словами и изменить только его, а остальная сцена останется нетронутой.

## Что умеет

Вот что перечисляет Google:

- **Слои.** Плоскую картинку можно разложить на слои: фон, предметы, текст. Модель дорисовывает то, что было закрыто.
- **Точный цвет и шрифт.** Предмет перекрашивается по hex-коду, а текст меняет начертание, если назвать шрифт.
- **Прозрачный фон.** Стикеры, иконки и другие элементы без фона, а ещё можно вырезать объект из готовой картинки.
- **SVG с живым текстом.** В API и в Google Flow можно запросить SVG: текст остаётся правимым, а тени и отражения подстраиваются, когда вы двигаете предметы.
- **Длинные правки.** Google пишет, что персонажи, товары и композиция сохраняются через много шагов, а картинку можно увеличить до 4K и 8K.

TechCrunch [описывает](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/) это как заход Google на рынок профессиональной обработки изображений. Ещё Google сообщает, что моделями Nano Banana уже сделали больше 50 миллиардов картинок. Каждое изображение, созданное или изменённое новой моделью, получает водяной знак SynthID и метки Content Credentials (C2PA).

## Где попробовать

Доступ зависит от продукта. По словам Google, модель разворачивается в приложении Gemini, в Поиске Google и в Gemini Notebook для всех. Подписчики Google AI Pro и Ultra получают её в приложении Google Pics, а также в Docs, Slides и Drive. Разработчикам она доступна в платном тарифе Gemini API, в Google AI Studio с платным ключом и в Google Antigravity. Adobe, Figma Weave, Comfy и Unreal Engine указаны как интеграции, которые начинают подключаться. Часть функций, например экспорт SVG, есть только в API и Flow.

## Что это даёт тем, кто делает сайт

Если вы собираете сайты в Lovable, Bolt, Cursor или v0, картинки часто тормозят работу: нужен другой цвет у главной иллюстрации, логотип на прозрачном фоне, тень товара под цвет страницы. Слои и прозрачный фон превращают такую доводку в запрос вместо задачи для дизайнера. Но результат стоит проверять до выкладки. Примеры у Google выбирала сама Google, а прозрачный PNG, который хорош на белом, на тёмной теме может показать неровный край. Следите за размером файла, пишите нормальный alt-текст и смотрите на реальной странице.

Если сайт, собранный с ИИ, в превью выглядит хорошо, а после запуска ведёт себя странно, напишите в [Telegram-бот](https://t.me/Inqreon_bot). Мы такое чиним.
