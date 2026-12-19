# Frontend web do Proffy

Interface web criada com React para cadastro de professores e busca de aulas disponíveis.

## Objetivos

- Apresentar a plataforma Proffy aos usuários.
- Permitir que professores divulguem suas matérias, preços e horários.
- Permitir que alunos filtrem professores por matéria, dia da semana e horário.
- Direcionar o aluno ao WhatsApp do professor selecionado.
- Registrar a conexão realizada através da API.

O projeto foi inicializado com Create React App.

## Funcionalidades

### Página inicial

A landing page apresenta as ações principais:

- **Estudar**: abre a lista de professores disponíveis.
- **Dar aulas**: abre o formulário de cadastro.
- Exibe o total de conexões já registradas.

### Cadastro de professor

O formulário permite informar:

- Nome completo
- Avatar
- Número de WhatsApp
- Biografia
- Matéria
- Custo da hora/aula
- Um ou mais intervalos de disponibilidade

Após o envio, os dados são enviados ao endpoint `POST /classes` e o usuário é redirecionado para a página inicial.

### Busca de professores

A página de busca filtra aulas por:

- Matéria
- Dia da semana
- Horário

Os filtros são enviados ao endpoint `GET /list-classes`. Os resultados são renderizados como cartões contendo perfil, biografia, matéria, preço e botão de contato.

## Estrutura

- `src/routes.tsx`: rotas `/`, `/study` e `/give-classes`.
- `src/pages/Landing/`: página inicial.
- `src/pages/TeacherForm/`: cadastro de professores e horários.
- `src/pages/TeacherList/`: filtros e lista de professores.
- `src/components/`: campos, cabeçalhos, seletores e cartões reutilizáveis.
- `src/services/api.ts`: configuração do Axios para a API.
- `src/assets/styles/global.css`: estilos globais e padrão visual.

## Tecnologias

- React
- TypeScript
- React Router
- Axios
- CSS

## Instalação e execução

Com Node.js e Yarn instalados:

```bash
cd web
yarn install
yarn start
```

A aplicação fica disponível em `http://localhost:3000`.

O frontend se comunica por padrão com `http://localhost:3333`. Essa configuração pode ser alterada em `src/services/api.ts`.

## Scripts disponíveis

```bash
yarn start  # inicia o servidor de desenvolvimento
yarn test   # executa os testes em modo interativo
yarn build  # gera a versão de produção em build/
```
