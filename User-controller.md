# authUser.ts

---

## **Importações de módulos:**

```tsx
import { Request, Response } from "express";
import bcrypt from "bcrypt";
import userModel from "../../models/userModels";
import { UserData } from "../../interfaces/userDataInterface";
```

- Importamos os módulos **`Request`** e **`Response`** de **`"express"`**, que são tipos definidos pelo Express para representar objetos de solicitação e resposta HTTP.
- Importamos o módulo **`bcrypt`**, que é uma biblioteca para hashing de senhas.
- Importamos o modelo **`userModel`** do arquivo **`"../../models/userModels"`**, que contém a definição do modelo de usuário para interagir com o banco de dados.
- Importamos a interface **`UserData`** do arquivo **`"../../interfaces/userDataInterface"`**, que é uma interface que define a estrutura dos dados de usuário.

## **Função `login`:**

```tsx
export const login = async (req: Request, res: Response) => {
  try {
    const userData: UserData = req.body;
    const user = await userModel.findOne(
      { email: userData.email },
      { password: true }
    );

    if (!user) {
      return res.status(404).json({ message: "Usuário não encontrado!" });
    }

    const validPassword: boolean = await bcrypt.compare(
      userData.password,
      user.password
    );

    if (!validPassword) {
      return res.status(401).json({ message: "Senha incorreta!" });
    }

    const userId = await getUserId(userData);

    res
      .status(200)
      .json({ message: "Save carregado com sucesso!", user: userId });
  } catch (err) {
    res.status(500).json({ message: `Erro interno do servidor ${err}` });
  }
};
```

- Esta função é exportada como o controlador para lidar com requisições de login de usuários.
- Ela recebe um objeto **`req`** representando a requisição HTTP e um objeto **`res`** representando a resposta HTTP.
- Primeiro, ela extrai os dados de usuário do corpo da requisição.
- Em seguida, tenta encontrar um usuário no banco de dados com o e-mail fornecido.
- Se o usuário não for encontrado, retorna um status 404 com uma mensagem de erro.
- Se o usuário for encontrado, verifica se a senha fornecida corresponde à senha armazenada no banco de dados usando a função **`bcrypt.compare()`**.
- Se a senha for incorreta, retorna um status 401 com uma mensagem de erro.
- Caso contrário, chama a função **`getUserId()`** para obter o ID do usuário e retorna um status 200 com uma mensagem de sucesso e o ID do usuário.
- Se ocorrer algum erro interno no processo, retorna um status 500 com a mensagem do erro correspondente.

## **Função `getUserId`:**

```tsx
async function getUserId(data: UserData) {
  return await userModel.findOne(
    {
      email: data.email,
    },
    {
      createdAt: false,
      updatedAt: false,
      __v: false,
      email: false,
      username: false,
      _id: true,
    }
  );
}
```

- Esta é uma função auxiliar assíncrona que recebe um objeto **`data`** do tipo **`UserData`** e retorna o ID do usuário.
- Ela consulta o banco de dados para encontrar o usuário com o email fornecido e retorna apenas o ID do usuário, excluindo outros campos como **`createdAt`**, **`updatedAt`**, **`__v`**, **`email`** e **`username`**

# registerUser.ts

---

## **Importações de módulos:**

```tsx
import { Request, Response } from "express";
import bcrypt from "bcrypt";
import userModel from "../../models/userModels";
import { validateUserData } from "../../utils/userValidation";
```

- **`Request`** e **`Response`** são tipos definidos pelo Express para representar objetos de solicitação e resposta HTTP.
- **`bcrypt`** é uma biblioteca utilizada para a criptografia de senhas.
- **`userModel`** é um modelo de dados definido para interagir com o banco de dados, representando um modelo de usuário.
- **`validateUserData`** é uma função importada de um arquivo de utilitário que valida os dados do usuário antes de serem processados.

## **Definição da função `register`:**

```tsx
export const register = async (req: Request, res: Response) => {
  try {
    const userData = await validateUserData(req.body);

    if (typeof userData === "string") {
      return res.status(400).json({ message: userData });
    }

    const existingEmail = await userModel.findOne({ email: userData.email });

    if (existingEmail) {
      return res.status(409).json({ message: "Este email já está em uso!" });
    }

    const hashPassword = await bcrypt.hash(userData.password, 10);
    const user = new userModel({
      username: userData.username,
      email: userData.email.toLowerCase(),
      password: hashPassword,
    });

    await user.save();

    res.status(201).json({ message: "Usuário criado com sucesso!" });
  } catch (err) {
    res.status(500).json({ message: `Erro interno do servidor: ${err}` });
  }
};
```

- Esta função é exportada como o controlador para lidar com requisições de registro de usuários.
- Ela recebe um objeto **`req`** representando a requisição HTTP e um objeto **`res`** representando a resposta HTTP.
- A função começa validando os dados do usuário usando a função **`validateUserData`**.
- Se os dados forem inválidos, retorna um status 400 com uma mensagem de erro.
- Verifica se o email fornecido já está em uso no banco de dados. Se estiver, retorna um status 409 com uma mensagem informando que o email já está em uso.
- Se o email não estiver em uso, a senha fornecida é criptografada usando **`bcrypt.hash()`**.
- Em seguida, um novo documento de usuário é criado utilizando o modelo **`userModel`** com o nome de usuário, email e senha criptografada.
- O novo usuário é então salvo no banco de dados e uma resposta com status 201 (Criado) é enviada com uma mensagem de sucesso.
- Se ocorrer algum erro durante o processo, uma resposta com status 500 (Erro interno do servidor) é enviada com uma mensagem de erro.

# updateUser.ts

---

## **Importações de módulos:**

```tsx
import { Request, Response } from "express";
import mongoose from "mongoose";
import userModel from "../../models/userModels";
import { updateData, validateUserData } from "../../utils/userValidation";
```

- **`Request`** e **`Response`** são tipos definidos pelo Express para representar objetos de solicitação e resposta HTTP.
- **`mongoose`** é uma biblioteca do Node.js para modelagem de objetos MongoDB.
- **`userModel`** é um modelo de dados definido para interagir com o banco de dados, representando um modelo de usuário.
- **`updateData`** e **`validateUserData`** são funções importadas de um arquivo de utilitário que são utilizadas para validar e atualizar os dados do usuário.

## **Definição da função `update`:**

```tsx
export const update = async (req: Request, res: Response) => {
  try {
    const id = req.params.id;

    if (!mongoose.isValidObjectId(id)) {
      return res
        .status(406)
        .json({ message: "Id de usuário não correspondente!" });
    }

    const userId = new mongoose.Types.ObjectId(id);
    const user = await userModel.findById(userId);

    if (!user) {
      return res.status(404).json({ message: "Usuário não encontrado!" });
    }

    const userData = await validateUserData(req.body);

    if (typeof userData === "string") {
      return res.status(400).json({ message: userData });
    }

    const endResponse = await updateData(userData, userId);

    if (typeof endResponse === "string") {
      return res.status(409).json({ message: endResponse });
    }

    res.status(200).json({ message: "Save atualizado com sucesso!" });
  } catch (err) {
    res.status(500).json({ message: `Erro interno no servidor: ${err}` });
  }
};
```

- Esta função é exportada como o controlador para lidar com requisições de atualização de dados de usuários.
- Ela recebe um objeto **`req`** representando a requisição HTTP e um objeto **`res`** representando a resposta HTTP.
- A função começa obtendo o ID do usuário a ser atualizado a partir dos parâmetros da URL (**`req.params.id`**).
- Verifica se o ID fornecido é um ObjectID válido do MongoDB. Se não for, retorna um status 406 com uma mensagem de erro.
- Busca o usuário no banco de dados pelo ID fornecido. Se o usuário não for encontrado, retorna um status 404 com uma mensagem informando que o usuário não foi encontrado.
- Valida os dados do usuário fornecidos na requisição utilizando a função **`validateUserData`**.
- Se os dados forem inválidos, retorna um status 400 com uma mensagem de erro.
- Chama a função **`updateData`** para atualizar os dados do usuário no banco de dados.
- Se ocorrer algum erro durante o processo de atualização, retorna um status 409 com uma mensagem de erro.
- Se a atualização for bem-sucedida, retorna um status 200 com uma mensagem de sucesso.
- Se ocorrer algum erro durante o processo, uma resposta com status 500 (Erro interno do servidor) é enviada com uma mensagem de erro.

# getUser.ts

---

## Importações de Módulos:

```tsx
import { Request, Response } from "express";
import mongoose from "mongoose";
import userModels from "../../models/userModels";
```

- **`Request`** e **`Response`** são tipos definidos pelo Express para representar objetos de solicitação e resposta HTTP.
- **`mongoose`** é uma biblioteca do Node.js para modelagem de objetos MongoDB.
- **`userModel`** é um modelo de dados definido para interagir com o banco de dados, representando um modelo de usuário.

## Definição da função `**getUserData**`:

```tsx
export const getUserData = async (req: Request, res: Response) => {
  try {
    const id = req.params.id;

    if (!mongoose.isValidObjectId(id)) {
      return res
        .status(406)
        .json({ message: "Id de usuário não correspondente!" });
    }

    const userId = new mongoose.Types.ObjectId(id);
    const user = await userModels.findById(userId, {
      username: true,
			email: true
      _id: false,
    });

    if (!user) {
      return res.status(404).json({ message: "Usuário não encontrado!" });
    }

    res.status(200).json({ user });
  } catch (err) {
    res.status(500).json({ message: `Erro interno do servidor: ${err}` });
  }
};
```

- Esta função é exportada como controlador para requisição de recuperação do nome de usuário cadastrado.
- Ela recebe um objeto **`req`** representando a requisição HTTP e um objeto `**res**` representando a resposta dessa requisição.
- Ela começa obtendo o id do usuário recebido como parâmetro da URL (`**req.params.id**`).
- Faz uma verificação se o id recebido é do tipo ObjectID do MongoDB. Se não for, retorna um status 406 com uma menagem de erro.
- Busca o usuário no banco de dados recuperando pelo o id passado. Se não existir, retorna um status  404 com uma mensagem de erro.
- Se existir, retornar um status 200 juntamente com o nome de usuário e email recuperado do banco de dados.
- Se ocorrer algum erro durante esses processos, retorna um status 500 com uma mensagem de erro.