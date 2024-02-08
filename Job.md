# scraperGameList.ts

---

## **Importações de módulos:**

```tsx
import puppeteer, { Page } from "puppeteer";
import fs from "fs-extra";
import path from "path";
import { GameList } from "../interfaces/gameListInterface";
import gameList from "../models/gameListModels";
```

- **`import puppeteer, { Page } from "puppeteer";`**: Importa o Puppeteer, uma biblioteca Node.js que fornece uma API de alto nível para controlar um navegador headless (sem interface gráfica) por meio do Chrome DevTools Protocol. Também importa o tipo **`Page`** para tipagem estática.
- **`import fs from "fs-extra";`**: Importa o módulo **`fs-extra`**, que fornece funcionalidades extras para trabalhar com arquivos e diretórios.
- **`import path from "path";`**: Importa o módulo **`path`** do Node.js para manipulação de caminhos de arquivo.
- **`import { GameList } from "../interfaces/gameListInterface";`**: Importa a interface **`GameList`** do arquivo **`gameListInterface.ts`**, que define a estrutura dos dados dos jogos.
- **`import gameList from "../models/gameListModels";`**: Importa o modelo de dados **`gameList`** definido na aplicação.

## **Declaração de variáveis globais:**

```tsx
const gameArchiveUrls: Array<string> = [
  "https://archive.org/download/PS2CollectionPart1ByGhostware/",
  "https://archive.org/download/PS2CollectionPart2ByGhostware/",
  "https://archive.org/download/TextsPS2CollectionPart3ByGhostware/",
  "https://archive.org/download/rr-sony-playstation-2-u1/usa/iso/",
  "https://archive.org/download/rr-sony-playstation-2-u2/usa/iso/",
  "https://archive.org/download/rr-sony-playstation-2-u3/usa/iso/",
];

let allData: GameList[] = [];
```

- **`const gameArchiveUrls: Array<string> = [ ... ];`**: Declara um array de URLs contendo os arquivos de jogo a serem raspados.
- **`let allData: GameList[] = [];`**: Declara um array que armazenará os dados coletados de todas as páginas raspadas.

## **Função principal `main()`:**

```tsx
export async function main() {
  let browser;

  try {
    browser = await puppeteer.launch();
    const page = await browser.newPage();

    for (let url of gameArchiveUrls) {
      try {
        const tableData: GameList[] = await getColumnsData(page, url);

        allData = [...allData, ...(await editLinkData(tableData, url))];
      } catch (err) {
        await writeErrorToLog(err);
        continue;
      }
    }

    await saveDataToDatabase(allData);
  } catch (err) {
    await writeErrorToLog(err);
  } finally {
    if (browser) {
      await browser.close();
    }
  }
}
```

- **Início do Bloco `try`**: Inicia um bloco **`try`** para lidar com possíveis erros durante o processo principal.
    - **Inicialização do Navegador**: Inicia o navegador Puppeteer.
    - **Criação de uma Nova Página**: Cria uma nova página no navegador para interagir com o conteúdo da web.
    - **Iteração sobre as URLs de Arquivos de Jogo**: Itera sobre cada URL no array **`gameArchiveUrls`**, que contém os URLs dos arquivos de jogo.
        - **Bloco `try` Interno**: Inicia um bloco **`try`** interno para lidar com possíveis erros durante a coleta de dados de cada URL.
            - **Coleta de Dados**: Chama a função **`getColumnsData()`** para coletar os dados de cada jogo na página atual.
            - **Edição dos Links dos Jogos**: Chama a função **`editLinkData()`** para editar os links dos jogos, adicionando a URL base.
        - **Bloco `catch` Interno**: Em caso de erro durante a coleta de dados, registra o erro em um arquivo de log e continua para a próxima iteração.
    - **Salvamento dos Dados no Banco de Dados**: Após coletar e processar todos os dados, chama a função **`saveDataToDatabase()`** para salvar os dados coletados no banco de dados.
- **Bloco `catch` Externo**: Em caso de erro durante todo o processo principal, registra o erro em um arquivo de log.
- **Bloco `finally`**: Fecha o navegador Puppeteer após o término do processo, garantindo que ele seja encerrado corretamente mesmo em caso de erro.

## **Função `getColumnsData()`:**

```tsx
async function getColumnsData(page: Page, url: string) {
  await page.goto(url);
  await page.waitForSelector(".directory-listing-table");

  return page.$$eval(".directory-listing-table tbody tr", (rows) =>
    rows
      .map((row) => {
        const columns = [...row.cells];
        return {
          gameName: columns[0].querySelector("a")?.innerText,
          href: columns[0].querySelector("a")?.getAttribute("href"),
          size: columns[2].innerText,
        };
      })
      .slice(1)
  );
}
```

- **Navegação para a URL**: Utiliza o método **`page.goto()`** para navegar até a URL fornecida.
- **Aguarda a Disponibilidade da Tabela**: Aguarda até que a tabela de listagem de diretórios com a classe **`.directory-listing-table`** esteja disponível na página.
- **Extração dos Dados da Tabela**: Utiliza o método **`page.$$eval()`** para extrair os dados de cada jogo da tabela. Este método executa uma função no contexto da página e retorna o resultado da função para o Node.js.
    - **Map das Linhas da Tabela**: Mapeia cada linha (**`<tr>`**) da tabela para um objeto que representa um jogo.
        - **Extração do Nome do Jogo**: Utiliza o método **`querySelector()`** para selecionar o elemento **`<a>`** dentro da primeira célula (**`<td>`**) da linha e obter seu texto interno como o nome do jogo.
        - **Extração do Link do Jogo**: Utiliza o método **`getAttribute()`** para obter o valor do atributo **`href`** do elemento **`<a>`** como o link do jogo.
        - **Extração do Tamanho do Jogo**: Obtém o texto interno da terceira célula (**`<td>`**) da linha como o tamanho do jogo.
    - **Slice do Array**: Ignora o primeiro elemento do array, que corresponde ao cabeçalho da tabela.

## **Função `editLinkData()`:**

```tsx
async function editLinkData(value: GameList[], url: string) {
  const data = value.map((gameList) => {
    if (gameList.href !== null && gameList.href !== undefined) {
      gameList.href = url + gameList.href;
    }
    return gameList;
  });

  return data;
}
```

- **Mapeamento dos Objetos de Jogo**: Utiliza o método **`map()`** para iterar sobre cada objeto de jogo no array de entrada.
    - **Verificação do Link do Jogo**: Verifica se o link do jogo não é nulo ou indefinido.
        - **Concatenação do Link**: Se o link existente não for nulo ou indefinido, concatena-o com a URL base fornecida. Isso é feito para transformar os links relativos em links absolutos.
    - **Retorno do Objeto de Jogo Atualizado**: Retorna o objeto de jogo atualizado para o novo array.
- **Retorno do Array de Objetos de Jogo Atualizados**: Retorna o array de objetos de jogo atualizados após o processamento de cada objeto.

## **Função `saveDataToDatabase()`:**

```tsx
async function saveDataToDatabase(data: GameList[]) {
  try {
    await gameList.deleteMany();
    await gameList.insertMany(data);
    console.log("Games salvos no banco!");
  } catch (err) {
    writeErrorToLog(err);
  }
}
```

- **Bloco `try`**: Inicia um bloco **`try`** para executar as operações de salvamento dos dados no banco de dados.
    - **Limpeza da Coleção de Dados**: Utiliza o método **`deleteMany()`** para limpar a coleção de dados existente no banco de dados. Isso garante que os novos dados sejam inseridos em uma coleção vazia.
    - **Inserção dos Novos Dados**: Utiliza o método **`insertMany()`** para inserir os novos dados coletados na coleção do banco de dados.
    - **Registro de Mensagem de Sucesso**: Registra uma mensagem de sucesso no console, indicando que os jogos foram salvos com sucesso no banco de dados.
- **Bloco `catch`**: Em caso de erro durante a operação de salvamento dos dados, captura o erro e chama a função **`writeErrorToLog()`** para registrar o erro em um arquivo de log.

## **Função `writeErrorToLog()`:**

```tsx
async function writeErrorToLog(error: unknown) {
  const logFolder = path.resolve(__dirname, "./logs");

  if (!fs.existsSync(logFolder)) {
    fs.mkdirSync(logFolder);
  }

  const logFilePath = path.join(logFolder, "error-log.txt");
  const currentDate = new Date().toLocaleString();
  const errorLog = `[${currentDate}] - Erro: ${error}\n`;

  fs.appendFileSync(logFilePath, errorLog);
}
```

- **Definição do Caminho para a Pasta de Logs**: Utiliza o módulo **`path`** para definir o caminho absoluto para a pasta de logs.
- **Verificação e Criação da Pasta de Logs**: Verifica se a pasta de logs não existe e, se não existir, cria-a utilizando o método **`fs.existsSync()`** e **`fs.mkdirSync()`**.
- **Definição do Caminho Completo para o Arquivo de Log**: Utiliza o módulo **`path`** novamente para definir o caminho completo para o arquivo de log de erros dentro da pasta de logs.
- **Obtenção da Data e Hora Atuais**: Utiliza o construtor **`Date()`** para obter a data e hora atuais e formata-as em uma string legível utilizando o método **`toLocaleString()`**.
- **Formatação da Mensagem de Erro**: Formata a mensagem de erro concatenando a data e hora atuais com o erro recebido como argumento.
- **Escrita da Mensagem de Erro no Arquivo de Log**: Utiliza o método **`fs.appendFileSync()`** para escrever a mensagem de erro no arquivo de log de erros. Este método anexa a mensagem de erro ao final do arquivo de log.

# scrapingCron.ts

---

## **Importação do Módulo `cron` e da Função `main()`**:

```tsx
import cron from "node-cron";
import { main } from "./scraperGameList";
```

- Importa o módulo **`cron`** que permite agendar tarefas cron no Node.js.
- Importa a função **`main()`** do arquivo **`scraperGameList.ts`**, que é a função principal responsável por iniciar o processo de raspagem de dados.

## **Definição do Cron Job**:

```tsx
export const scrapingCron = cron.schedule("0 0 * * 0", () => {
  main();
});
```

- Define uma constante **`scrapingCron`** que representa o cron job para agendar a execução da função **`main()`** em um horário específico.
- Utiliza o método **`cron.schedule()`** para configurar o cron job com uma expressão de agendamento cron. Neste caso, a expressão **`"0 0 * * 0"`** significa que a função **`main()`** será executada à meia-noite de cada domingo.
- Passa uma função de callback que será executada quando o cron job for acionado. Esta função simplesmente chama a função **`main()`**.