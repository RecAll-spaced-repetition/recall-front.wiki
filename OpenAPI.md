# Что такое и для чего нужно?
OpenAPI позволит допускать в разы меньше ошибок при взаимодействии бэка и фронта за счёт генерации модуля на TS, который уже проверяет все типы.

Суть работы очень проста:
1. Пишем на бэке все входные точки API
2. Генерируем JSON-файл с путями в формате OpenAPI (для разных фрэймворков это делается по разному, смотри [бэк репозиторий](https://github.com/FIT-2024-RecALL/recall-back))
3. Запускаем генератор клиента для запросов
4. Кайфуем от того, что нам известны все пути API бэка и все необходимые аргументы для них, а также типы всего возвращаемого

# openapi-ts
Библиотека для генерации клиента - [openapi-ts](https://heyapi.vercel.app/openapi-ts/get-started.html):
```bash
npm install --save @hey-api/openapi-ts
npx @hey-api/openapi-ts --input openapi.json --output ./src/api --client <client>
```
Удобно будет определить скрипт в `package.json`:
```json
  "scripts": {
    // ...
    "generate-api": "openapi-ts --input openapi.json --output ./src/api --client <client>"
    // ...
  },
```

## Клиенты
На месте аргумента `<client>` надо указать используемый фронтом HTTP-клиент. На данный момент в документации `openapi-ts` рекомендуется один из двух:
- Fetch API
- Axios

В статье Хабра от 2019-го года нашёл, что axios удобнее для ручного использования, но, похоже, начинает поддерживаться слабее, однако в нашем случае код на любой из библиотек будет генериться автоматически, так что существенной разницы нет. Пока что выберем Fetch API:
```bash
npm install @hey-api/client-fetch
```
Теперь можно указывать `@hey-api/client-fetch` вместо `<client>`

## Конфиг-файл
Во многом более удобным может оказаться использование не аргументов командной строки, а отдельного конфига для настройки генерируемого клиента.

В этом случае в `package.json` можно оставить такой скрипт:
```json
  "scripts": {
    // ...
    "generate-api": "openapi-ts -f openapi-ts.config.ts"
    // ...
  },
```

А в файле `openapi-ts.config.ts` указывать следующие опции:
```ts
import { defineConfig } from '@hey-api/openapi-ts';

export default defineConfig({
  client: '<client>',
  input: 'path/to/openapi.json',
  output: {
    format: 'prettier', 
    lint: 'eslint',
    path: 'src/api',
  },
});
```
Если в качестве значения поля `output` указать просто строку, то сгенерированный клиент будет без форматирования