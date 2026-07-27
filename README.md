# Все Свои - демо для GitHub Pages

Это статическая версия сайта онлайн-записи для публикации на GitHub Pages.

## Страницы

- `index.html` - онлайн-запись
- `privacy-policy/index.html` - политика обработки персональных данных
- `assets/` - логотип и фоновая картинка

## Рекомендуемый вариант

Создайте репозиторий вида:

```text
username.github.io
```

Тогда сайт будет доступен по адресу:

```text
https://username.github.io/
```

## Обычный репозиторий

Если создать обычный репозиторий, например:

```text
vse-svoi-demo
```

сайт будет доступен по адресу:

```text
https://username.github.io/vse-svoi-demo/
```

Файлы уже настроены на относительные пути, поэтому фон, логотип и политика должны открываться в обоих вариантах.

## Как опубликовать

1. Создайте публичный репозиторий на GitHub.
2. Загрузите в него содержимое папки `github-pages-site`, не саму папку.
3. Откройте `Settings -> Pages`.
4. В `Build and deployment` выберите:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. Нажмите `Save`.
6. Дождитесь публикации. Обычно ссылка появляется через 1-3 минуты.

## Что обновить после публикации

В Google Sheets на листе `Settings` замените:

```text
tilda_booking_url
```

на адрес GitHub Pages:

```text
https://username.github.io/
```

или:

```text
https://username.github.io/vse-svoi-demo/
```

Также замените:

```text
privacy_policy_url
```

на:

```text
https://username.github.io/privacy-policy/
```

или:

```text
https://username.github.io/vse-svoi-demo/privacy-policy/
```

## Проверка

После публикации проверьте:

- открывается главная страница;
- открывается `/privacy-policy/`;
- видны логотип и фон;
- загружаются услуги, мастера и свободные слоты;
- создаётся тестовая запись;
- запись попадает в Google Sheets;
- уведомление приходит в Telegram;
- ссылка отмены возвращает на страницу GitHub Pages.
