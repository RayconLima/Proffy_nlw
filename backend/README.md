# Backend do Proffy

API REST em Node.js responsável por armazenar professores, aulas, horários e conexões realizadas pelos usuários do Proffy.

## Objetivos

- Permitir que professores sejam cadastrados pela aplicação web.
- Registrar matéria, custo da hora e horários disponíveis de cada aula.
- Disponibilizar a busca de aulas por matéria, dia da semana e horário.
- Contabilizar quando um aluno inicia contato com um professor.

## Tecnologias

- Node.js
- TypeScript
- Express
- Knex.js
- MySQL
- Docker e Docker Compose

## Estrutura

- `src/app.ts`: inicialização do servidor HTTP, CORS e JSON.
- `src/routes.ts`: definição das rotas da API.
- `src/controllers/`: regras de criação e consulta de aulas e conexões.
- `src/database/migrations/`: estrutura das tabelas do banco.
- `src/database/connection.ts`: conexão do Knex com o MySQL.
- `src/utils/convertHourToMinutes.ts`: conversão de horários `HH:mm` para minutos.

## Modelo de dados

### `users`

Dados do professor:

- Nome
- Avatar
- WhatsApp
- Biografia

### `classes`

Dados da aula:

- Referência ao professor
- Materia
- Custo por hora

### `class_schedule`

Disponibilidade da aula:

- Referência à aula
- Dia da semana
- Horário inicial
- Horário final

### `connections`

Registro de uma tentativa de contato:

- Referência ao professor
- Data e hora da conexão

## Endpoints

| Método | Rota | Finalidade |
| --- | --- | --- |
| `GET` | `/list-classes` | Busca aulas pelos filtros `subject`, `week_day` e `time` |
| `POST` | `/classes` | Cadastra professor, aula e horários disponíveis |
| `GET` | `/connections` | Retorna o total de conexões registradas |
| `POST` | `/connections` | Registra um contato para o professor informado em `user_id` |

Os horários usados pela busca são convertidos para minutos antes da consulta. Uma aula aparece no resultado quando o horário informado estiver dentro de um dos seus intervalos disponíveis.

## Configuração

Copie o arquivo de exemplo e preencha as variáveis de ambiente:

```bash
cp .env.example .env
```

```env
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=nlw_proffy
DB_USERNAME=root
DB_PASSWORD=sua-senha
```

## Instalação e execução

Com Node.js e Yarn instalados:

```bash
cd backend
yarn install
yarn knex:migrate
yarn start
```

A API fica disponível em `http://localhost:3333`.

Para executar as migrations novamente a partir da configuração do projeto:

```bash
yarn knex:migrate
```

## Docker

O `docker-compose.yml` fornece:

- API Node.js na porta `3333`
- MySQL 5.7 na porta `3306`
- phpMyAdmin na porta `8080`

```bash
docker-compose up
```

## Observações técnicas

- O cadastro cria o usuário, a aula e os horários dentro de uma transação do Knex.
- Em caso de falha durante o cadastro, a transação é cancelada.
- As respostas de erro são simples e podem ser estendidas com validação de entrada mais detalhada.
- Não há autenticação ou autorização implementada neste backend.
