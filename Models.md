# gameListModels.ts

---

## **Importação do Mongoose:**

```tsx
import mongoose from "mongoose";
```

**`import mongoose from "mongoose";`**: Importa o módulo Mongoose para interagir com o MongoDB no Node.js.

## **Definição do esquema `gameListSchema`:**

```tsx
const gameListSchema = new mongoose.Schema(
  {
    gameName: {
      type: String,
      required: false,
      trim: true,
    },
    href: {
      type: String,
      required: false,
      trim: true,
    },
    size: {
      type: String,
      required: false,
      trim: true,
    },
  },
  { timestamps: true }
);
```

- **`const gameListSchema = new mongoose.Schema({ ... }, { timestamps: true });`**: Cria um novo esquema utilizando **`mongoose.Schema()`**.
- O esquema possui três campos:
    - **`gameName`**: Representa o nome do jogo. É uma string que pode ser opcional, definida como **`{ type: String, required: false, trim: true }`**.
    - **`href`**: Representa o link do jogo. Também é uma string opcional e é definida da mesma forma que **`gameName`**.
    - **`size`**: Representa o tamanho do jogo. Mais uma vez, é uma string opcional definida da mesma maneira que os campos anteriores.
- **`{ timestamps: true }`**: Opção que adiciona automaticamente campos de **`createdAt`** e **`updatedAt`** ao documento, registrando a data e hora de criação e atualização.

## **Exportação do modelo:**

```tsx
export default mongoose.model("game list", gameListSchema);
```

**`export default mongoose.model("game list", gameListSchema);`**: Exporta o modelo MongoDB baseado no esquema definido. O modelo é registrado com o nome "game list" e utiliza o esquema **`gameListSchema`**.

# userModels.ts

---

## **Importação do Mongoose:**

```tsx
import mongoose from "mongoose";
```

**`import mongoose from "mongoose";`**: Importa o Mongoose, uma biblioteca do Node.js que fornece uma solução baseada em esquemas para modelar os dados da aplicação e interagir com o MongoDB de forma assíncrona.

## **Definição do Schema do Usuário:**

```tsx
const UserSchema = new mongoose.Schema(
  {
    username: {
      type: String,
      required: true,
      trim: true,
      minlength: 4,
      maxlength: 16,
    },
    email: {
      type: String,
      unique: true,
      required: true,
      lowercase: true,
      trim: true,
    },
    password: {
      type: String,
      required: true,
      select: false,
      trim: true,
    },
  },
  { timestamps: true }
);
```

- **`const UserSchema = new mongoose.Schema({ ... }, { timestamps: true });`**: Define um novo esquema para representar a estrutura de dados de um usuário.
- O esquema possui três campos:
    - **`username`**: Representa o nome de usuário do usuário. É uma string obrigatória (**`required: true`**) com limite mínimo de caracteres (**`minlength: 4`**) e limite máximo de caracteres (**`maxlength: 16`**). O método **`trim: true`** remove espaços em branco desnecessários no início e no final do valor.
    - **`email`**: Representa o endereço de e-mail do usuário. É uma string única (**`unique: true`**) e obrigatória, com todas as letras minúsculas (**`lowercase: true`**) e sem espaços em branco desnecessários.
    - **`password`**: Representa a senha do usuário. É uma string obrigatória e sensível (não será selecionada por padrão em consultas), com espaços em branco desnecessários removidos.
- **`{ timestamps: true }`**: Adiciona automaticamente campos de **`createdAt`** e **`updatedAt`** ao documento, registrando a data e hora de criação e atualização.

## **Exportação do Modelo de Usuário:**

```tsx
export default mongoose.model("users", UserSchema);
```

**`export default mongoose.model("users", UserSchema);`**: Exporta o modelo MongoDB baseado no esquema definido. O modelo é registrado com o nome "users" e utiliza o esquema **`UserSchema`**.