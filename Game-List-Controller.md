# getGameList

---

## Importações:

```tsx
import { Request, Response } from "express";
import gameListModel from "../../models/gameListModels";
```

Esta parte do código importa os tipos **`Request`** e **`Response`** do módulo **`express`** para garantir a tipagem correta dos parâmetros da função **`allGames`**. Além disso, importa o modelo **`gameListModel`** do arquivo correspondente para interagir com o banco de dados.

## Função `allGames`:

```tsx
export const allGames = async (req: Request, res: Response) => {
  try {
    const page = req.query.page ? parseInt(req.query.page as string) : 1;
    const gameName = req.query.name ? req.query.name.toString() : "";

    if (isNaN(page)) {
      return res
        .status(400)
        .json({
          message:
            "O parâmetro de consulta de página deve ser do tipo numérico!",
        });
    }

    const gameList = await gameFilter(page, gameName);

    res.status(200).json({ gameList });
  } catch (err) {
    res.status(500).json({ message: `Erro interno do servidor: ${err}` });
  }
};
```

- Essa função assíncrona é responsável por lidar com a requisição HTTP para o envio da lista de jogos recebendo como parâmetro de pesquisa o `page` e o `name`.
- Função `try`:
    - Recupera os parâmetros de pesquisa enviados e verificam se eles existem. Se existir, transforma cada um em seu tipo correto equivalente, se não existir, seta um valor padrão para as variáveis `page` e  `gameName`.
    - Verifica se a variável `page` não é do tipo número. Se ela não for, retornar um erro de status 400 e a mensagem informando a necessidade do parâmetro ser do tipo numérico, caso contrário, segue adiante com a execução da função.
    - A variável `gameList` recebe os dados filtrados da lista de jogos retornado da função `gameFilter()` que recebe o `page` e o `gameName` como valores para execução.
    - Se todas as etapas concluídas com sucesso, retorna uma resposta com status 200 e a lista de jogos ao cliente.
- Se ocorrer algum erro por fora, retorna uma resposta com status 500 e a mensagem de erro respectiva.
- 

# Função `gameFilter`:

```tsx
async function gameFilter(page: number, gameName: string) {
  const totalDocs = await gameListModel.countDocuments({
    gameName: { $regex: gameName, $options: "i" },
  });

  const docLimit: number = 10;
  const totalPages = Math.ceil(totalDocs / docLimit);

  const games = await gameListModel
    .find(
      {
        gameName: { $regex: gameName, $options: "i" },
      },
      { createdAt: false, updatedAt: false, _id: false, __v: false }
    )
    .skip((page - 1) * docLimit)
    .limit(docLimit);

  let nextPage;
  let prevPage;

  if (page > 1) {
    prevPage = `?page=${page - 1}&name=${gameName}`;
  }

  if (page < totalPages) {
    nextPage = `?page=${page + 1}&name=${gameName}`;
  }

  return { games, prevPage, nextPage, totalPages, totalDocs };
}
```

- Essa função assíncrona é responsável pela filtragem e retorno da lista de jogos de acordo com o parâmetro de pesquisa recebido do cliente.
- A variável `totalDocs` recebe a quantidade de documentos filtrados do banco de dados pelo valor do `gameName`.
- A variável `docLimit` recebe o valor 10 para ser utilizado posteriormente como limite de documentos por página na criação da paginação dos dados.
- A variável `totalPages` recebe o valor da divisão entre o `totalDocs` e o `docLimit`.
- A variável `games` recebe a lista de documentos filtrados pelo `gameName` ignorando a diferença ente maiúsculas e minúsculas.
- As variáveis `nextPage` e `prevPage` recebem respectivamente os parâmetros de consultas que serão utilizados para a paginação da lista.
    - Se `page` for maior que 1, `prevPage` recebe o parâmetro de consulta para a página anterior a ela, caso contrário, seu valor é indefinido.
    - Se `page` for menor que o total de páginas recuperada no `totalPages`, `nextPage` recebe o parâmetro de consulta para a próxima página, caso contrário, seu valor é indefinido.
- Após todos os processos ser concluído com sucesso, retornar os dados de `games`, `prevPage`, `nextPage`, `totalPage,` e `totalDocs` respectivamente.