# routers.ts

---

## **Importações de módulos:**

```tsx
import { gameListRouter } from "./gameList/gameListRouter";
import { userRouter } from "./user/userRouter";
```

Aqui, importamos os roteadores **`gameListRouter`** e **`userRouter`** dos respectivos arquivos.

## **Exportação do objeto `router`:**

```tsx
export const router = {
  gameListRouter,
  userRouter,
};
```

- Exportamos um objeto chamado **`router`**, que contém os roteadores importados anteriormente.
- Este objeto é exportado para que possa ser utilizado em outros arquivos do projeto.

## **Roteadores:**

- **`gameListRouter`**: Um roteador para lidar com requisições relacionadas a listas de jogos.
- **`userRouter`**: Um roteador para lidar com requisições relacionadas a usuários.

# gameListRouter.ts

---

## **Importações de módulos:**

```tsx
import express from "express";
import { controller } from "../../controllers/controllers";
```

- Importamos o módulo **`express`** para utilizar o framework Express.
- Importamos o objeto **`controller`** do arquivo de controladores localizado em **`"../../controllers/controllers"`**. Esse arquivo contém os controladores para lidar com as requisições relacionadas à lista de jogos

## **Criação do roteador `gameListRouter`:**

```tsx
export const gameListRouter = express.Router();
```

- Utilizamos o método **`express.Router()`** para criar um novo roteador específico para as rotas relacionadas à lista de jogos.
- Este roteador será usado para agrupar as rotas relacionadas à lista de jogos e facilitar sua organização e gerenciamento.

## **Definição da rota GET para `/games`:**

```tsx
gameListRouter.get("/games", controller.allGames);
```

- Usamos o método **`gameListRouter.get()`** para definir uma rota GET para o endpoint **`/games`**.
- Quando essa rota é acessada por um cliente, a função **`controller.allGames`** será chamada para lidar com a requisição.

# userRouter.ts

---

## **Importações de módulos:**

```tsx
import express from "express";
import { controller } from "../../controllers/controllers";
```

- Importamos o módulo **`express`** para utilizar o framework Express.
- Importamos o objeto **`controller`** do arquivo de controladores localizado em **`"../../controllers/controllers"`**. Este arquivo contém as funções de controle para lidar com as requisições relacionadas aos usuários.

## **Criação do roteador `userRouter`:**

```tsx
export const userRouter = express.Router();
```

- Utilizamos o método **`express.Router()`** para criar um novo roteador específico para as rotas relacionadas aos usuários.
- Este roteador será usado para agrupar as rotas relacionadas aos usuários, o que facilita a organização e o gerenciamento do código.

## **Definição das rotas:**

```tsx
userRouter.post("/user/login", controller.login);
userRouter.post("/user/register", controller.register);
userRouter.post("/user/data/:id", controller.getUserData);
userRouter.put("/user/update/:id", controller.update);
```

- Utilizamos o método **`userRouter.post()`** para definir uma rota POST para o endpoint **`/user/login`**. Quando esta rota é acessada por um cliente, a função **`controller.login`** será chamada para lidar com a requisição de login.
- Da mesma forma, utilizamos o método **`userRouter.post()`** para definir uma rota POST para o endpoint **`/user/register`**. Quando esta rota é acessada por um cliente, a função **`controller.register`** será chamada para lidar com a requisição de registro de usuário.
- Da mesma forma, utilizamos o método `userRouter.post()` para definir uma rota POST para o endpoint `/user/data/:id`.Esta rota permite recuperar o nome do usuário logado na página identificado pelo parâmetro `**:id**`.Quando esta rota é acessada por um cliente, a função `**controller.getUserData**` será chamada para lidar com a requisição de recuperação do nome de usuário.
- Utilizamos o método **`userRouter.put()`** para definir uma rota PUT para o endpoint **`/user/update/:id`**. Esta rota permite atualizar informações de um usuário específico identificado pelo parâmetro **`:id`**. Quando esta rota é acessada por um cliente, a função **`controller.update`** será chamada para lidar com a requisição de atualização de usuário.