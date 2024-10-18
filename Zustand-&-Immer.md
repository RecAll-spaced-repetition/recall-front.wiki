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

## Middleware
*Это... Это реально больно, но может быть полезно, так что попытаюсь описать хотя бы в общих чертах*

Middleware - дополнительный промежуточный слой логики, в который заворачивается изначальный стэйт. Таким образом, middleware должен принимать в себя функцию-конструктор стэйта, которая изначально передаётся в `create` + возможно дополнительные аргументы и возвращать функцию-конструктор, которая была обёрнута в дополнительную логику.

Самый простой пример реализованных заранее слоёв - это `devtools`:
```ts
export const useAppStore = create<AppState>()(
  devtools((set) => {
    const setMutable = (mutator: (draft: AppState) => void) =>
      set(produce(mutator));
    return {
      counter: 0,
      inc: () => setMutable((state) => void state.counter++),
      dec: () => setMutable((state) => void state.counter--),
    };
  })
);
```
Можно заметить, что здесь также у нас вызывается каррированная версия `create` после её (дэ-факто пустого) создания. Это необходимо для корректной работы частичного определения типов через дженерики (сам не уверен, что написал, но вроде это верная интерпретация [происходящего тут](https://zustand.docs.pmnd.rs/guides/typescript#middleware-that-changes-the-store-type)). Можно и не делать так, но с использованием TS есть шанс получить ошибки либо как минимум не получить определения типов

Теперь попытаюсь чуть более формально определить тип middleware-функции:
```ts
import { StateCreator } from 'zustand';
type MiddleWareFunc<T> = (StateCreator<T>, ...args) => StateCreator<T>;
// T - тип нашего стэйта
// StateCreator: (set, get, state) => T;  (тут уже без типов обойдёмся)
```
*Ощущение, будто я в Хаскель попал...*

Стэйт можно обернуть в несколько middleware, однако их порядок может играть роль, т.к. [обёртка `immer`](#immer-в-zustand) сделает стэйт иммутабельным, оно должно идти раньше, чтобы не превратить в иммутабельную доп. логику, навешанную обёрткой `devtools` (по этой причине дэвтулз рекомендуется писать поверх всех, но хз, есть ли похожие правила для какой-либо ещё обёртки)

Вот пример собственной обёртки для логгирования:
```ts
import { create, StateCreator } from 'zustand';
import { produce } from 'immer';
import { devtools } from 'zustand/middleware';

export interface AppState {
  counter: number;
  inc(): void;
  dec(): void;
}

// 1 в 1 запись типа middleware выше (типы всех дополнительных аргументов надо будет указывать на месте)
type MiddleWare<T> = (
  creator: StateCreator<T>,
  ...args: any
) => StateCreator<T>;

// Собственно, лоигрующая обёртка
const loggerMiddleware: MiddleWare<AppState> =
  (stateCreator) =>
  (set, ...rest) =>
    stateCreator((state) => { // Держим в голове, что stateCreator - функция (set, get, state) => T - и мы хотим модифицировать поведение set, что дальше и происходит
      console.log(
        `update state: `,
        typeof state === `function` ? `function update` : state
      );
      set(state);
    }, ...rest);

export const useAppStore = create<AppState>()(
  // Самая внешняя обёртка будет навешана последней
  devtools(
    // А вот и наша обёртка, которой передём StateCreator
    loggerMiddleware((set) => {
      const setMutable = (mutator: (draft: AppState) => void) =>
        set(produce(mutator)); // про reduce смотри в блоке об immer

      // Наконец, возращаем стэйт
      return {
        counter: 0,
        inc: () => setMutable((state) => void state.counter++),
        dec: () => setMutable((state) => void state.counter--),
      };
    })
  )
);
```
Тут была рассмотрена обёртка, не меняющая тип стэйта, можно сделать и меняющую, но выглядит этот случай слишком специфично и сложно, поэтому сначала лучше подумать, а точно ли это хорошая идея. Если вдруг точно уверены, что хорошая, то вот [рецепт из доков](https://zustand.docs.pmnd.rs/guides/typescript#middleware-that-changes-the-store-type)

## Slices
Zustand позволяет делать отдельные сторы, однако сами разработчики при этом рекомендуют делать единый глобальный стор, который, при этом, может быть построен из отдельных частей, которые называются срезами или просто слайсами.

На простом JS делается он невероятно легко: делаем отдельные create-функции для каждого среза, а потом через spread-оператор добавляем их поля внутри общей create-функции, непосредственно вызываемой в `create`:
```ts
import { create } from 'zustand'

export const createFishSlice = (set) => ({
  fishes: 0,
  addFish: () => set((state) => ({ fishes: state.fishes + 1 })),
})

export const createBearSlice = (set) => ({
  bears: 0,
  addBear: () => set((state) => ({ bears: state.bears + 1 })),
  eatFish: () => set((state) => ({ fishes: state.fishes - 1 })),
})

export const useBoundStore = create((...a) => ({
  ...createBearSlice(...a),
  ...createFishSlice(...a),
}))
```

Куда сложнее обстоят дела со слайсами при использовании typescript. Здесь нужно определить типы тех частей слайса, с которыми мы работаем и тех, которые создаётся каждой отдельной create-функцией:
```ts
import { create, StateCreator } from 'zustand';

type BearSlice = {
  bears: number;
  addBear: () => void;
  eatFish: () => void;
}

type FishSlice = {
  fishes: number;
  addFish: () => void;
}

type SharedSlice = {
  addBoth: () => void;
  getBoth: () => void;
}

const createBearSlice: StateCreator<
  BearSlice & FishSlice, // Тут определяем, с чем работаем. Если убрать FishSlice, то state.fishes подсветится красным
  [], // При использовании обёрток надо будет заменить этот аргумент на Mutators (см. ниже)
  [],
  BearSlice // Этот аргумент определяет, какой тип должны вернуть
> = (set) => ({
  bears: 0,
  addBear: () => set((state) => ({ bears: state.bears + 1 })),
  eatFish: () => set((state) => ({ fishes: state.fishes - 1 })),
});

const createFishSlice: StateCreator<FishSlice, [], [], FishSlice> = (set) => ({
  fishes: 0,
  addFish: () => set((state) => ({ fishes: state.fishes + 1 })),
});

const createSharedSlice: StateCreator<
  BearSlice & FishSlice,
  [],
  [],
  SharedSlice
> = (set, get) => ({
  addBoth: () => {
    // you can reuse previous methods
    get().addBear();
    get().addFish();
    // or do them from scratch
    // set((state) => ({ bears: state.bears + 1, fishes: state.fishes + 1 })
  },
  getBoth: () => get().bears + get().fishes,
});

const useBoundStore = create<BearSlice & FishSlice & SharedSlice>()((...a) => ({
  ...createBearSlice(...a),
  ...createFishSlice(...a),
  ...createSharedSlice(...a),
}));
```
Если используются обёртки, то список `Mutators` должен будет состоять из пар, указанных [тут](https://zustand.docs.pmnd.rs/guides/typescript#middlewares-and-their-mutators-reference)

## Избавляемся от лишних рендеров
React-компонент будет перерисовываться в случае, если возвращаемый в него объект изменился, причём сравниваются они по базовым правилам, то есть, так как `"" === ""`, `[] === []` и `{} === {}` вернут `false`, возврат из селектора массива или объекта - сомнительная затея. Лучше разбить всё на несколько селекторов либо, если без вложенного объекта вообще никак не обойтись, надо обернуть его в `useShallow`:
```tsx
import { useShallow } from 'zustand/react/shallow';

import { useAppStore } from '@/state';

export const Component: React.FC = () => {
  const [val1, val2] = useAppStore(
    useShallow((state) => [state.val1, state.val2])
  );

  // ...

}
```

В таком случае будет проводить плоская проверка, то есть она поможет в случае, когда у нас массив просто сравниваемых объектов, но не поможет, если в возвращаемый объект будет вложен ещё какой-то объект. В общем, даже так надо избегать сильной вложенности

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
К счастью, можно пользоваться immer'ом, не меняя логики своего поведения (ну почти, смотри [возможные ошибки](https://immerjs.github.io/immer/pitfalls)), нам достаточно обернуть создание стэйта в middleware `immer` ([подробнее про обёртки](#middleware)):
```ts
import { create } from 'zustand'
import { immer } from 'zustand/middleware/immer'

type State = {
  count: number
}

type Actions = {
  increment: (qty: number) => void
  decrement: (qty: number) => void
}

export const useCountStore = create<State & Actions>()(
  immer((set) => ({
    count: 0,
    increment: (qty: number) =>
      set((state) => { // Теперь каррированная функция из-под produce не нужна
        state.count += qty
      }),
    decrement: (qty: number) =>
      set((state) => { // И работать immer будет при любой мутации стэйта
        state.count -= qty
      }),
  })),
)
```