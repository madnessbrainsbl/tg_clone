# tg_clone

Небольшой Telegram-подобный проект/бот на TypeScript.

![build](https://img.shields.io/badge/build-pending-lightgrey) ![license](https://img.shields.io/badge/license-MIT-blue)

Коротко
> Проект-реплика/клон Telegram с целью обучения / демонстрации архитектуры. Опиши здесь назначение вашего проекта более подробно.

Быстрый старт

1. Клонировать:
```bash
git clone https://github.com/madnessbrainsbl/tg_clone.git
cd tg_clone
```

2. Установить зависимости:
```bash
npm install
```

3. Локальная разработка:
```bash
npm run dev
# или, если используется nodemon/ts-node-dev
```

4. Сборка и запуск:
```bash
npm run build
npm start
```

Рекомендуемые скрипты (package.json):
- "dev" — запуск в режиме разработки (например, ts-node-dev)
- "build" — tsc
- "start" — node dist/index.js
- "lint" — eslint src --ext .ts
- "format" — prettier --write "src/**/*.{ts,js,json,md}"
- "test" — jest или vitest

Структура (рекомендация)
- src/
  - index.ts
  - server/
  - bot/
  - services/
  - controllers/
  - utils/
  - tests/

Вклад
Пожалуйста, см. CONTRIBUTING.md для правил вклада.

Лицензия
Этот проект лицензирован под MIT — см. файл LICENSE.