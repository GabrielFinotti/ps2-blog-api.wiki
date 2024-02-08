# gameListInterface.ts

---

## **Exportação da interface `GameList`:**

```tsx
export interface GameList {
  gameName?: string;
  href?: string | null;
  size: string;
}
```

**`export interface GameList { ... }`**: Define uma interface chamada **`GameList`** que especifica a estrutura de um objeto que representa um item de uma lista de jogos.

## **Propriedades da interface `GameList`:**

- **`gameName?: string;`**: Uma propriedade opcional que representa o nome do jogo. O sinal de interrogação (**`?`**) indica que essa propriedade é opcional.
- **`href?: string | null;`**: Uma propriedade opcional que representa o link do jogo. Pode ser uma string contendo o URL do jogo ou **`null`** se o link não estiver disponível.
- **`size: string;`**: Uma propriedade obrigatória que representa o tamanho do jogo, armazenado como uma string.

# userDataInterface.ts

---

## **Exportação da interface `UserData`:**

```tsx
export interface UserData {
  username: string;
  email: string;
  password: string;
}
```

**`export interface UserData { ... }`**: Define uma interface chamada **`UserData`** que especifica a estrutura de um objeto contendo os dados de um usuário.

## **Propriedades da interface `UserData`:**

- **`username: string;`**: Uma propriedade obrigatória que representa o nome de usuário do usuário, armazenado como uma string.
- **`email: string;`**: Uma propriedade obrigatória que representa o endereço de e-mail do usuário, armazenado como uma string.
- **`password: string;`**: Uma propriedade obrigatória que representa a senha do usuário, armazenada como uma string.