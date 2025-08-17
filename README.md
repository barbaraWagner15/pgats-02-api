# API de Transferências e Usuários

Esta API permite registrar usuários, realizar login, consultar usuários e efetuar transferências entre contas. O objetivo é servir de base para estudos de testes e automação de APIs.

## Tecnologias
- Node.js
- Express
- Swagger (documentação)

## Instalação

1. Clone o repositório:
   ```sh
   git clone <url-do-repo>
   ```
2. Instale as dependências:
   ```sh
   npm install express swagger-ui-express
   ```

## Como rodar

- Para iniciar o servidor:
  ```sh
  node server.js
  ```
- O servidor rodará na porta 3000 por padrão.

## Endpoints

- `POST /register` — Registra um novo usuário. Campos obrigatórios: `username`, `password`. Opcional: `isFavored` (boolean).
- `POST /login` — Realiza login. Campos obrigatórios: `username`, `password`.
- `GET /users` — Lista todos os usuários cadastrados.
- `POST /transfer` — Realiza transferência. Campos obrigatórios: `from`, `to`, `amount` (number).
- `GET /transfers` — Lista todas as transferências realizadas.
- `GET /api-docs` — Documentação Swagger interativa.

## Regras de Negócio

- Não é permitido registrar usuários duplicados.
- Login exige usuário e senha.
- Transferências para destinatários não favorecidos só podem ser feitas se o valor for menor que R$ 5.000,00.
- O banco de dados é em memória (os dados são perdidos ao reiniciar o servidor).

## Testes

Para testar a API, utilize ferramentas como Postman, Insomnia ou scripts automatizados (ex: Supertest).

## Estrutura de Pastas

- `controller/` — Lógica dos endpoints
- `service/` — Regras de negócio
- `model/` — Dados em memória
- `app.js` — Configuração do Express
- `server.js` — Inicialização do servidor
- `swagger.json` — Documentação da API

---

Acesse a documentação interativa em: [http://localhost:3000/api-docs](http://localhost:3000/api-docs)
