# controllers.ts

## **Importações de módulos:**

```tsx
import { allGames } from "./gameList/getGameList";
import { login } from "./user/authUser";
import { getUserData } from "./user/getUser";
import { register } from "./user/registerUser";
import { update } from "./user/updateUser";
```

- Importamos as funções **`allGames`**, **`login`**, `**getUserData**`, **`register`** e **`update`** de diferentes arquivos do projeto.
- Esses arquivos contêm a lógica para lidar com as requisições relacionadas a listagem de jogos, autenticação de usuários, registro de usuários, atualização de informações de usuário e retorno do nome do usuário, respectivamente.

## **Exportação do objeto `controller`:**

```tsx
export const controller = {
  login,
  register,
  update,
  allGames,
};
```

- Exportamos um objeto chamado **`controller`**, que contém as funções importadas anteriormente.
- Esse objeto serve como um ponto de acesso central para todas as funções de controle relacionadas a diferentes partes da aplicação.

## **Controladores:**

- **`login`**: Uma função para lidar com requisições de autenticação de usuários.
- **`register`**: Uma função para lidar com requisições de registro de novos usuários.
- **`update`**: Uma função para lidar com requisições de atualização de informações de usuário.
- **`allGames`**: Uma função para lidar com requisições relacionadas à listagem de jogos.