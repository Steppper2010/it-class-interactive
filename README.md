# Интерактивная презентация — пакет для Coolify

Сайт полностью статический: сервер, база данных, переменные окружения и сборка не нужны. Основная страница находится по адресу `/interactive/`.

## Вариант 1: Static (рекомендуется)

1. Подключите этот репозиторий в Coolify.
2. Создайте новый Application.
3. Выберите **Build Pack: Static**.
4. Укажите **Base Directory: `/public`**.
5. Build Command и Publish Directory оставьте пустыми.
6. Добавьте домен `https://nerabotaet.website/interactive`.
7. Нажмите Deploy.

Папка `public/interactive/` содержит готовый сайт. Файл `public/index.html` перенаправляет посетителя с корня на `/interactive/`.

## Вариант 2: Dockerfile

Этот вариант удобен, если нужен собственный Nginx-конфиг и health-check.

1. Выберите **Build Pack: Dockerfile**.
2. Base Directory: `/`.
3. Dockerfile Location: `/Dockerfile`.
4. Ports Exposes: `80`.
5. Добавьте домен `https://nerabotaet.website/interactive`.
6. Нажмите Deploy.

Проверка состояния контейнера: `/health` возвращает `ok`.

## Важно про домен с путём

Если `nerabotaet.website` уже обслуживает другой проект, оба приложения должны маршрутизироваться одним reverse proxy. В Coolify добавьте этому приложению домен именно с путём `/interactive`. Если основной сайт находится на другом сервере, на нём потребуется настроить проксирование `/interactive` в этот контейнер.

## Проверка после публикации

- откройте `https://nerabotaet.website/interactive/`;
- нажмите `F` для полноэкранного режима;
- проверьте игру с роботом, звук и первый вопрос викторины;
- убедитесь, что обновление страницы на `/interactive/#10` не возвращает 404.
