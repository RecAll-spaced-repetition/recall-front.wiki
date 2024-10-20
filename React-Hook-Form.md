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

# Zod
Для задания условий валидации удобнее будет использовать стороннюю библиотеку по типу Zod

Подробнее обо всех её возможностях смотри в [документации](https://github.com/colinhacks/zod), а тут будет пример использования:
```tsx
import React from 'react';
import { SubmitHandler, useForm } from 'react-hook-form';
import { Button } from '@/components/library/Button';
import { z } from 'zod';
import { zodResolver } from '@hookform/resolvers/zod/src/zod';

const userRegisterScheme = z
  .object({
    email: z.string().email('Invalid email').min(1, 'Email is required'),
    password1: z.string().min(8, 'Password must be >= 8 symbols'),
    password2: z.string().min(8, 'Repetition of password is required'),
  })
  .refine((data) => data.password1 === data.password2, {
    message: 'Repeat your password correctly',
    path: ['password2'],
  }); // refine можно использовать почти около типов из зода, будет вызываться в качестве дополнительной валидации
// Из схемы можно вывести тип
export type UserRegisterData = z.infer<typeof userRegisterScheme>;

export const RegisterForm: React.FC = () => {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<UserRegisterData>({
    resolver: zodResolver(userRegisterScheme), // Вроде можно и свой резолвер переопределить, но выглядит это слишком больно и не нужно
  });

  const registerUser: SubmitHandler<UserRegisterData> = (data) => {
    console.log(data);
  };

  return (
    <form className="vstack w-full p-2" onSubmit={handleSubmit(registerUser)}>
      <input
        placeholder="Email"
        className="m-2 p-2 bg-1-2 focus:bg-1-3 text-1-6 rounded-md"
        {...register('email')} {/* Теперь не надо в register писать правила валидации */}
      />
      {/* Вывод сообщений об ошибках немного изменился */}
      {errors.email?.message && (
        <span className="text-red text-center m-2 p-2 bg-1-1 rounded-md">
          {errors.email?.message.toString()}
        </span>
      )}
      <input
        placeholder="Create password"
        className="m-2 p-2 bg-1-2 focus:bg-1-3 text-1-6 rounded-md"
        {...register('password1')}
        type="password"
      />
      {errors.password1?.message && (
        <span className="text-red text-center m-2 p-2 bg-1-1 rounded-md">
          {errors.password1?.message.toString()}
        </span>
      )}
      <input
        placeholder="Repeat password"
        className="m-2 p-2 bg-1-2 focus:bg-1-3 text-1-6 rounded-md"
        {...register('password2')}
        type="password"
      />
      {errors.password2?.message && (
        <span className="text-red text-center m-2 p-2 bg-1-1 rounded-md">
          {errors.password2?.message.toString()}
        </span>
      )}
      <Button variant="plate" type="submit" className="m-2">
        Sign up
      </Button>
    </form>
  );
};

```