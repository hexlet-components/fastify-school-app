<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=fastify-school-app">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# JS Fastify Example

[![CI](https://github.com/hexlet-components/fastify-school-app/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/fastify-school-app/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/fastify-school-app/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/fastify-school-app/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=fastify-school-app), образовательного проекта.

## Зачем это нужно

Учебное приложение на [Fastify](https://fastify.dev/): курсы, уроки и запись студентов. Сделано как самостоятельная работа курса по Fastify, поэтому показывает не библиотеку по отдельности, а собранный из них проект: маршруты, шаблоны, валидация формы, работа с базой.

## Запуск в браузере

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/hexlet-components/fastify-school-app?quickstart=1)

Кнопка открывает проект в редакторе GitHub Codespaces. Node.js, pnpm и зависимости ставятся сами при создании, это занимает несколько минут. Когда установка закончится, выполните в терминале `make test` или `make dev`.

## Requirement

- NodeJS v26

## Структура

Проект собран утилитой `fastify-cli`, поэтому раскладка у него стандартная.

```text
app.js        точка входа: подключает plugins и routes через @fastify/autoload
plugins/      расширения приложения: база данных, шаблонизатор, сессия, флеш
routes/       обработчики запросов, по файлу на сущность
views/        шаблоны eta
test/         тесты, приложение поднимается через fastify-cli/helper
```

База данных это PostgreSQL, но поднимается она внутри процесса через [PGlite](https://pglite.dev/) — тот же postgres, собранный в WebAssembly. Демо запускается одной командой, без сервера базы рядом, и при этом говорит с той же СУБД, что курс и учебные проекты. Запросы поэтому асинхронные, значения подставляются метками `$1`, а строки лежат в поле `rows`.

Сервер поднимает `fastify start`, поэтому в коде приложения нет ни создания объекта Fastify, ни вызова `listen()`. Опции приложения (логгер, отключение авто-HEAD, подмена метода формы) лежат в экспорте `options` файла _app.js_ и применяются флагом `--options`, который прописан в командах запуска.

## Commands

```bash
make install
make dev
make test
make lint
```
