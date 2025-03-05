Тут будут собраны некоторые фишки по разметке

# [Tailwind](https://tailwindcss.com/docs)
База современной CSS-стилизации за счёт прописывания множества классов с короткими и понятными именами

# Grid
Новый вариант значения поля `display`, позволяющий делать таблицы, не использую архаичные тэги. При этом куда проще, чем flex.

Вот пример, как сделать контейнер, для карточек, которых в зависиомсти от устройства и масштаба в ряду может 1, 2, 3, 4, 5 и даже больше (используется ещё и tailwind):
```tsx
<div
  className="grid gap-x-5 gap-y-1 w-full"
  style={{
    gridTemplateColumns: 'repeat( auto-fit, minmax(300px, 1fr) )',
  }}
>
  {cards.map((card) => (
    <Card cardData={card} mode="edit" key={card.id} />
  ))}
</div>
```

Примеры работы разных свойств можно увидеть также в [доках tailwind](https://tailwindcss.com/docs/grid-template-rows)

[А вот ещё сайт](https://grid.layoutit.com/), где можно в визуальном режиме нагенерить стили для грида

# [shadcn/ui](https://ui.shadcn.com/docs)
Сборник компонентов на основе radix/ui, для которых сразу прописаны +- красивые стили с использованием tailwind