# lista-de-tarefas-com-API

Aplicação full stack de lista de tarefas: uma API REST permite criar, listar, marcar como concluída (alternar) e remover tarefas, com uma interface web que consome a API. As tarefas ficam em memória no servidor (sem banco de dados).

## Tecnologias

- Node.js e Express (backend, com CORS)
- HTML, CSS e JavaScript (frontend em `index.html` e `frontend/`)

## Como rodar

1. Instale as dependências e inicie o backend:

   ```bash
   cd backend
   npm install
   node server.js
   ```

   A API sobe em `http://localhost:3000` (rotas principais: `GET /tarefas`, `POST /tarefas`, `PUT /tarefas/:id` e `DELETE /tarefas/:id`).

2. Abra o arquivo `index.html` no navegador para usar a interface.
