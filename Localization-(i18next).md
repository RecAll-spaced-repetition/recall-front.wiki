Не буду здесь подробно расписывать нюансы реализации, просто прикреплю ссылку на основные материалы из документации:

[Общий гид](https://react.i18next.com/latest/using-with-hooks)

[Интеграция с TS](https://www.i18next.com/overview/typescript)

Последнее имеет некоторую спецфику в случае, если мы захотим получить для свободного использования тип всех ключей локализации, так что прикреплю тут необходимую декларацию и итоговый файлик настроек:

`i18n.d.ts`:
```ts
import 'i18next';
import translationNS from '@public/locales/en/translation.json';

declare module 'i18next' {
  interface CustomTypeOptions {
    resources: {
      translation: typeof translationNS;
    };
  }
}
```
`i18n.ts`:
```ts
import i18next, { CustomTypeOptions } from 'i18next';
import localesBackend from 'i18next-http-backend';
import languageDetector from 'i18next-browser-languagedetector';
import { initReactI18next } from 'react-i18next';
import { DeepestPaths } from '@/utils/helpers';

i18next.use(languageDetector).use(localesBackend).use(initReactI18next).init({
  fallbackLng: 'en',
});

export type CustomTKeys = DeepestPaths<
  CustomTypeOptions['resources']['translation']
>;

export default i18next;
```
`helpers.ts`:
```ts
export type Join<K, P> = K extends string | number
  ? P extends string
    ? `${K}.${P}`
    : `${K}`
  : never;

export type DeepestPaths<T> = T extends object
  ? {
      [K in keyof T]-?: K extends string | number
        ? Join<K, DeepestPaths<T[K]>>
        : never;
    }[keyof T]
  : -1;
```