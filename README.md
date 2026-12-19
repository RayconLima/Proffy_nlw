# Proffy - NLW #2

Proffy é uma plataforma para aproximar professores e alunos. Professores divulgam suas aulas e disponibilidades; alunos encontram professores por matéria, dia e horário, podem favoritar perfis no aplicativo móvel e iniciar contato pelo WhatsApp.

O projeto é composto por três aplicações:

- [`backend/`](./backend/): API REST em Node.js e banco de dados MySQL.
- [`web/`](./web/): interface web para cadastro de professores e busca de aulas.
- [`proffy_mobile/`](./proffy_mobile/): aplicativo para alunos consultarem professores e gerenciarem favoritos.

## Decisões técnicas

### Backend

- **Node.js, TypeScript e Express** fornecem a API HTTP e organizam rotas e controladores.
- **MySQL** armazena professores, aulas, agendas e conexões.
- **Knex.js** é usado como query builder e ferramenta de migrations, mantendo a estrutura do banco versionada no código.
- O cadastro de professor, aula e horários usa uma **transação**, para que os dados sejam confirmados ou revertidos em conjunto.
- Horários são convertidos de `HH:mm` para minutos desde o início do dia, facilitando a comparação com os intervalos disponíveis.
- A configuração do banco é lida de variáveis de ambiente; **Docker Compose** oferece uma configuração de desenvolvimento com API, MySQL e phpMyAdmin.

### Web

- **React com TypeScript**, inicializado com Create React App, implementa a interface e seus componentes.
- **React Router** organiza as páginas de início, busca de professores e cadastro.
- **Axios** centraliza as chamadas à API.
- A interface web é o fluxo disponível para cadastrar professores; os dados incluem perfil, matéria, custo e disponibilidade semanal.
- A busca envia matéria, dia e horário à API. O botão de contato abre o WhatsApp e registra a conexão no backend.

### Aplicação mobile

- **React Native com TypeScript** permite oferecer a experiência móvel para Android e iOS.
- **React Navigation** organiza a navegação em pilha e as abas de professores e favoritos.
- **Axios** comunica o aplicativo com a mesma API usada pela web.
- **AsyncStorage** persiste os favoritos localmente no dispositivo; não há sincronização de favoritos com o backend.
- O contato é iniciado por um link do WhatsApp e contabilizado pela API. O cadastro completo de professores permanece na aplicação web.
- O endereço da API está configurado em `src/services/api.ts` e deve ser ajustado para o ambiente local, especialmente ao usar um dispositivo físico ou emulador.

## Instalação

Instale as dependências em cada aplicação separadamente. É necessário ter Node.js e Yarn; para executar o mobile, configure também os ambientes nativos de Android e/ou iOS.

```bash
cd backend && yarn install
cd ../web && yarn install
cd ../proffy_mobile && yarn install
```

Instruções detalhadas de configuração, execução e scripts estão nos READMEs de cada módulo: [backend](./backend/README.md), [web](./web/README.md) e [mobile](./proffy_mobile/README.md).
