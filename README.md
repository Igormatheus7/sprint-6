#Sprint 06 — Mensageiro Local
##Refatoração MVC — 26/11/2026

# Mensageiro Local - MVC

## Sobre o Projeto
O Mensageiro Local é uma API desenvolvida com Node.js e Express, utilizando a arquitetura MVC para organizar o código em camadas e gerenciar mensagens localmente.

## Tecnologias Utilizadas
- Node.js
- Express
- JavaScript (ES Modules)
- Insomnia
- JSON

## Estrutura do Projeto
- `models/` — Gerencia a leitura e a persistência dos dados das mensagens.
- `views/` — Interface web do sistema.
- `controllers/` — Valida os dados e controla as operações da API.
- `routes/` — Define os endpoints da aplicação.
- `data/mensagens.json` — Armazena as mensagens salvas.
- `server.js` — Configura e inicia o servidor.

## Como Executar
1. Instale as dependências:
   ```bash
   npm install