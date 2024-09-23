# Zustand
Простейший пример стора для счётчика:
```ts
import { create } from 'zustand';

export interface AppState {
  counter: number;
  inc(): void;
  dec(): void;
}

export const useAppStore = create<AppState>((set) => ({
  counter: 0,
  inc: () => set((state) => ({ counter: state.counter + 1 })),
  dec: () => set((state) => ({ counter: state.counter - 1 })),
}));
```

`useAppStore` далее используется как хук, принимающий лямбда-функцию селектор для выбора полей из стэйта, которые будут использоваться в конкретном компоненте:
```tsx
import React from 'react';
import { useAppStore } from '@/state/state';
import { Button } from './library/Button';

export const Counter: React.FC = () => {
  const counter = useAppStore((s) => s.counter);
  const [inc, dec] = useAppStore((s) => [s.inc, s.dec]);

  return (
    <div className={'flex w-full items-center justify-between'}>
      <Button onClick={dec} variant={`red`}>
        -
      </Button>
      <div className={'center px-2 min-w-[100px] max-w-[100px]'}>
        <div>{counter}</div>
      </div>
      <Button onClick={inc} variant={`green`}>
        +
      </Button>
    </div>
  );
};
```
- *Писать одинаковые или похожие селекторы для каждого всех полей стора (особенно большого) может быть утомительно, поэтому предлагается [сгенерить особый хук-обёртку](https://zustand.docs.pmnd.rs/guides/auto-generating-selectors) поверх нашего `useStore`*

Важно учитывать, что каждый новый стэйт иммутабелен, поэтому внутри лямбда-функции в `set((oldState) => ({...}))` мы должны вернуть целый новый объект стэйта. Для полей верхнего уровня в `set` реализовано автоматическое копирование, однако для вложенных объектов его надо прописывать вручную при помощи spread-оператора:
```ts
type State = {
  deep: {
    nested: {
      obj: { count: number }
    }
  }
}

// ...

  normalInc: () =>
    set((state) => ({
      deep: {
        ...state.deep,
        nested: {
          ...state.deep.nested,
          obj: {
            ...state.deep.nested.obj,
            count: state.deep.nested.obj.count + 1
          }
        }
      }
    })),
```
Более красивое и удобное решение с написанием иммутабельных действий с сохранением иммутабельности даёт [immer](#immer)

# Immer
[Статья с Хабра](https://habr.com/ru/companies/ruvds/articles/349492/)

Самая главная функция в Immer - это `produce(currentState, (draft) => { /* draft mutations */ })`, которая примёт текущее состояние сложного объекта и внутри лямбда-функции позволит изменить его отдельные поля (**используя строго аргумент `draft`**), а наружу получить новый иммутабельный объект с отдельными мутировавшими полями

Если в `produce` передать только лямбда-функцию, то мы получим каррированную функцию, изменяющую передаваемое ей состояние. Такое поведение идеально сочетается со стэейтом из Zustand:
```ts
import { create } from 'zustand';
import { produce } from 'immer';

export interface AppState {
  counter: number;
  inc(): void;
  dec(): void;
}

export const useAppStore = create<AppState>((set) => ({
  counter: 0,
  inc: () =>
    set(
      produce((state: AppState) => {
        state.counter++;
      })
    ),
  dec: () =>
    set(
      produce((state: AppState) => {
        state.counter--;
      })
    ),
}));
```

Огромное преимущество - сохранение вложенных объектов больше не наша забота:
```ts
type State = {
  deep: {
    nested: {
      obj: { count: number }
    }
  }
}

// ...

  normalInc: () =>
    set(produce((state) => { state.deep.nested.obj.count++ })),
```
Все переданные в лямбда-функцию аргументы после первого будут также приниматься как аргументы функцией, возвращённой из `produce` (*не очень много причин использовать это в стэйтах, т.к. можно юзать замыкание, но пусть будет тем не менее и эта фишка*)

Особого внимания требует использование Immer с TypeScript. Приведу несколько базовых правил:
- Любой тип в TS лучше делать с полями `readonly`, Для этого можно использовать такую обёртку:
```ts
import { Immutable } from "immer"

type Todo = Immutable<{
    title: string
    done: boolean
}>
```
- При работе внутри `reduce` метки `readonly` будут автоматически сниматься с полей и мы получим особый тип `Draft<Type>`
- Ещё есть правила для сужения и расширения типов для использование карри-`reduce` и каст драфта и иммутабельности страничку в документации, но это приёмы достаточно специфичные, поэтому для инфы о них смотри [документацию](https://immerjs.github.io/immer/typescript/)

# Immer в Zustand