# userValidation.ts

---

## **Importações de módulos:**

```tsx
import bcrypt from "bcrypt";
import mongoose from "mongoose";
import userModel from "../models/userModels";
import { UserData } from "../interfaces/userDataInterface";
```

- **`import bcrypt from "bcrypt";`**: Importa o módulo **`bcrypt`** para lidar com a criptografia de senhas.
- **`import mongoose from "mongoose";`**: Importa o módulo **`mongoose`** para interagir com o MongoDB.
- **`import userModel from "../models/userModels";`**: Importa o modelo de usuário definido na aplicação.
- **`import { UserData } from "../interfaces/userDataInterface";`**: Importa a interface **`UserData`** que define a estrutura dos dados do usuário.

## **Função `validateUserData`:**

```tsx
export const validateUserData = async (
  userData: UserData
): Promise<string | UserData> => {
  const { username, password, email } = userData;

  if (!username && !password && !email) {
    return "Nenhum dado fornecido!";
  }

  if (
    (username && username !== username.trim()) ||
    (password && password !== password.trim())
  ) {
    return "Os dados não podem começar com espaçamentos";
  }

  if (username && (username.length < 4 || username.length > 16)) {
    return "O nome de usuário deve ter entre 4 e 16 caracteres!";
  }

  if (email) {
    const emailRegex = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
    if (!emailRegex.test(email)) {
      return "Insira um email válido!";
    }
  }

  if (password && (password.length < 6 || password.length > 20)) {
    return "A senha deve ter entre 6 e 20 caracteres!";
  }

  return userData;
};
```

- Esta função valida os dados do usuário antes de serem processados.
- Recebe um objeto **`userData`** do tipo **`UserData`**.
- Verifica se foram fornecidos dados de usuário (nome de usuário, senha e email).
- Verifica se os dados não começam com espaços em branco.
- Verifica se o nome de usuário tem entre 4 e 16 caracteres.
- Verifica se o email fornecido é válido.
- Verifica se a senha tem entre 6 e 20 caracteres.
- Retorna os dados de usuário válidos ou uma string de erro.

## **Função `updateData`:**

```tsx
export const updateData = async (
  userData: UserData,
  id: mongoose.Types.ObjectId
): Promise<void | string> => {
  let updateData: Partial<UserData> = {};
  const existingUser = await userModel.findById(id);
  const existingPassword = await userModel.findById(id, { password: true });
  let comparePassword: boolean | undefined;

  if (existingPassword)
    comparePassword = await bcrypt.compare(
      userData.password,
      existingPassword.password
    );

  if (userData.username && userData.username != existingUser?.username)
    updateData.username = userData.username;

  if (userData.email && userData.email != existingUser?.email) {
    const existingEmail = await userModel.findOne({ email: userData.email });

    if (existingEmail) {
      return "Email ja cadastrado!";
    } else {
      updateData.email = userData.email;
    }
  }

  if (userData.password && !comparePassword) {
    const newPassword = await bcrypt.hash(userData.password, 10);
    updateData.password = newPassword;
  }

  if (Object.keys(updateData).length > 0) {
    await userModel.findByIdAndUpdate(id, { $set: updateData });
  } else {
    return "Dados ja existentes!";
  }
};
```

- Esta função é responsável por atualizar os dados do usuário no banco de dados.
- Recebe os novos dados de usuário (**`userData`**) e o ID do usuário (**`id`**) a ser atualizado.
- Inicializa um objeto **`updateData`** para armazenar os dados atualizados.
- Busca o usuário existente no banco de dados com base no ID fornecido.
- Compara a senha fornecida com a senha existente no banco de dados usando bcrypt.
- Atualiza o nome de usuário e o email se forem diferentes dos existentes.
    - Se o email for diferente do existente ele ira buscar no banco de dados se já existe alguma conta cadastrada com esse email fornecido. Se tiver, retorna uma mensagem de erro avisando que o novo email fornecido já está em uso, se não existir continua o processo de atualização dos dados.
- Criptografa e atualiza a senha se a senha fornecida for diferente da senha existente.
- Atualiza os dados do usuário no banco de dados usando o método **`findByIdAndUpdate`**.
- Retorna uma string de erro se nenhum dado for atualizado ou **`void`** se a atualização for bem-sucedida.