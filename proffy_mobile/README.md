# Aplicação mobile do Proffy

Aplicativo React Native para alunos encontrarem professores, consultarem seus horários e salvar professores favoritos.

## Objetivos

- Disponibilizar a busca de professores em dispositivos móveis.
- Mostrar as matérias, horários, preços e informações de contato.
- Permitir acesso rápido ao WhatsApp.
- Guardar favoritos no próprio dispositivo.
- Contabilizar conexões iniciadas através da API.

O cadastro de professor é direcionado para a aplicação web; a tela móvel informa essa separação e não implementa o formulário completo de cadastro.

## Funcionalidades

### Página inicial

- Apresenta os caminhos para estudar ou dar aulas.
- Consulta o total de conexões realizadas pela API.

### Lista de professores

- Permite abrir ou fechar o formulário de filtros.
- Filtra por matéria, dia da semana e horário.
- Exibe o perfil e o cartão de cada professor.
- Permite iniciar contato pelo WhatsApp.
- Permite adicionar ou remover professores dos favoritos.

### Favoritos

- Recupera os professores salvos no AsyncStorage.
- Exibe uma lista local sem depender de uma conta ou autenticação.

### Navegação

- Navegação em pilha para a landing page, tela de cadastro e área de estudos.
- Navegação por abas entre a lista de professores e os favoritos.

A estrutura de navegação está em `src/routes/AppStack.tsx` e `src/routes/StudyTabs.tsx`.

## Tecnologias

- React Native
- TypeScript
- React Navigation
- Axios
- AsyncStorage
- React Native Gesture Handler
- React Native Vector Icons

## Estrutura

- `src/pages/Landing/`: apresentação e acesso às principais ações.
- `src/pages/TeacherList/`: busca e listagem de professores.
- `src/pages/Favorites/`: favoritos armazenados no dispositivo.
- `src/pages/GiveClasses/`: instrução para realizar o cadastro pela web.
- `src/components/`: cabeçalho e cartão de professor.
- `src/routes/`: configuração das rotas em pilha e abas.
- `src/services/api.ts`: configuração do cliente HTTP.

## Configuração da API

O endereço da API está configurado em `src/services/api.ts`:

```ts
baseURL: 'http://192.168.1.12:3333'
```

Substitua o endereço pelo IP da máquina onde o backend está executando. Para um emulador ou dispositivo real:

- Android Emulator: verifique se a API está acessível pelo endereço configurado para o ambiente.
- Dispositivo físico: backend e celular precisam estar na mesma rede.
- iOS Simulator: `localhost` pode ser utilizado quando o backend roda na mesma máquina.

## Instalação e execução

Com Node.js, Yarn e o ambiente React Native configurados:

```bash
cd proffy_mobile
yarn install
```

Inicie o Metro:

```bash
yarn start
```

Em outro terminal, execute o Android:

```bash
yarn android
```

Ou o iOS:

```bash
yarn ios
```

## Scripts disponíveis

```bash
yarn start   # inicia o Metro Bundler
yarn android # executa no Android
yarn ios     # executa no iOS
yarn test    # executa os testes Jest
yarn lint    # executa o ESLint
```

## Observações

- Os favoritos ficam apenas no dispositivo do usuário e não são sincronizados com o backend.
- Ao entrar em contato pelo WhatsApp, o aplicativo registra uma conexão através da API.
- Como o projeto utiliza uma versão antiga do React Native, instalar no ambiente atual pode exigir compatibilidade adicional com Java, Android SDK, CocoaPods e bibliotecas nativas.
