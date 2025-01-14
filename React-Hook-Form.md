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

## `control`
В случае сложных форм нам может потребоваться другой компонент - [`Controller`](https://react-hook-form.com/docs/usecontroller/controller) вместе с объектом `control` из хука `useForm` (либо `useController` - смотри доки)

В контроллер необходимо передать `control` текущей формы, а сам компонент поля ложен быть возвращаемым значением пропса `render`, который принимает в качестве аргумента объект, интерес из которого в первую очередь представляет поле `field`, позволяющее привязывать react-hook-form к сложной логике внутреннего компонента

Примеры использования с react-select и кастомным инпутом для загрузки файлов:
```jsx
  const {
    register,
    control,
    handleSubmit,
    formState: { errors },
  } = useForm<BookEditData>({
    resolver: zodResolver(bookEditScheme),
    defaultValues: {
      theme: book
        ? { value: book.themeId, label: getTheme(book.themeId).name }
        : undefined,
      author: author ? { value: author.name, label: author.name } : undefined,
      genre: genre ? { value: genre.name, label: genre.name } : undefined,
      imageQname: book?.imageQname,
      pdfQname: book?.pdfQname ?? '',
    },
  });
  const imageUrlWatched = useWatch({ name: 'imageQname', control: control });
  const pdfUrlWatched = useWatch({ name: 'pdfQname', control: control });

  // ...

              <Controller
                name="genre"
                control={control}
                render={({ field }) => (
                  <CreatableSelect
                    {...field}
                    {...selectComponentStaticProps}
                    placeholder="Select a genre"
                    isClearable
                    options={genres?.map((genre) => ({
                      value: genre.name,
                      label: genre.name,
                    }))}
                  />
                )}
              />

              // ...

              <Controller
                control={control}
                name="pdfQname"
                render={({ field: { onChange } }) => (
                  <>
                    <UploadButton
                      buttonText="Upload new PDF"
                      buttonClassname="rounded-md"
                      onSuccess={(response) => onChange(response.qname)}
                    />
                  </>
                )}
              />

              // ...

          <div className="center">
            <a href={getFileRealUrl(pdfUrlWatched)}>
              <Button className="rounded-md w-fit" variant="plate-grey">
                <span>Download book</span>
                <Icon icon="download" />
              </Button>
            </a>
          </div>
```
*[Полный код компонента](https://github.com/FIT-2024-Digital-Library/digital-library-front/blob/fed900ca375abc9b5a1d3cb613b2355b7868a244/src/components/book/BookEdit.tsx) (он страшный и кривой во многом другом, так что не надо воспринимать его как хороший пример)*

В этот же пример добавил использование [`useWatch`](https://react-hook-form.com/docs/usewatch), который позволяет добавить долю реактивности в UI (**react-hook-form по своей природе НЕ РЕАКТИВЕН, то есть простой доступ к formState либо не будет работать вовсе, либо приведёт к ряду визуальных ошибок и багов**)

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