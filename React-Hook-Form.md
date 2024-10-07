[Доки](https://react-hook-form.com/get-started)

# `useForm`
Для большинства случаев будет хватать этой штуки. Хук, для которого через дженерик передаётся тип данных в форме, а в качестве аргумента - объект с дополнительными параметрами (базово интерес представляет `defaultValues: {}`, а весь список смотри [тут](https://react-hook-form.com/docs/useform))

Возвращает хук объект с кучев полей и методов, которые и будут использоваться для работы формы

Пример использования (*много лишнего кода, но лучше будет, если будет полное понимание цикла работы*):
```ts
import React, { useState } from 'react';
import { SubmitHandler, useForm } from 'react-hook-form';

import { createSecretGeneratePost } from '@/api';
import { Button } from '@/components/library/Button';

// Объект данных формы. Может быть и type, и interface
type CreateSecretFormData = {
  secret_text: string;
  password: string;
};

export const GeneratePage: React.FC = () => {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<CreateSecretFormData>();

  const [secretKey, setSecretKey] = useState('');

  const sendCreateData: SubmitHandler<CreateSecretFormData> = (data) => {
    // data будет иметь тип CreateSecretFormData
    createSecretGeneratePost({
      body: data,
    }).then((response) => {
      if (!response.response.ok) {
        setSecretKey(response.response.statusText);
        return;
      }
      if (response.data) setSecretKey(response.data.secret_key);
      else console.log(response.error.detail);
    });
  };

  return (
    <>
      {/* handleSubmit - функция высшего порядка, которая передаст 
      в наш собственный обработчик чистые данные желаемого типа */}
      <form onSubmit={handleSubmit(sendCreateData)}>
        <input
          placeholder="Secret text"
          {...register('secret_text', { required: true })}
        />
        {errors.secret_text && <span>Secret text is required</span>}
        <input
          placeholder="Password"
          {...register('password', { required: true, minLength: 4 })}
        />
        {errors.password?.type == 'required' && (
          <span>Password is required</span>
        )}
        {errors.password?.type == 'minLength' && (
          <span>Minimal password length is 4</span>
        )}
        <Button variant="default" type="submit">
          Create secret message
        </Button>
      </form>
      {secretKey && (
        <span>
          Your secret code is: <code>{secretKey}</code>
        </span>
      )}
    </>
  );
};
``` 

[Подробнее о параметрах валидации в `register`](https://react-hook-form.com/docs/useform/register)

[Подробнее про объект `formState`](https://react-hook-form.com/docs/useform/formstate)
- Поле `errors` - Объект, в котором будут появляться поля с именами тех полей формы, которые не прошли валидацию. Очень удобно использовать с [optional-chaining](https://learn.javascript.ru/optional-chaining)
- Есть [дополнительный компонент `<ErrorMessage/>`](https://react-hook-form.com/docs/useformstate/errormessage), использование которого не видится мне особенно удобным

---

*И... Собственно, из основного тут это всё. Ну правда, для нормальной работы с библиотекой будто бы больше ничего и не надо. Вряд ли у нас появятся формы, требующие сильно больше специфики, но если вдруг, вэлком ту документация*