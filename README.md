# API de jogadores e clubes — Projeto Champions

API desenvolvida em Node.js e TypeScript com Express. Apesar do nome do repositório, o código encontrado implementa operações relacionadas a jogadores e clubes de futebol.

## O que a API faz
- Lista jogadores.
- Consulta um jogador pelo identificador.
- Cadastra jogadores.
- Atualiza dados de jogadores.
- Remove jogadores.
- Lista clubes disponíveis.

## Organização do código
- `src/controllers`: recebe e trata as requisições.
- `src/services`: concentra regras da aplicação.
- `src/repositories`: acesso aos dados.
- `src/models`: modelos usados pela API.
- `src/routes.ts`: define os caminhos da API.
- `src/server.ts`: inicialização do servidor.
- `src/data/clubs.json`: dados de clubes.

## Tecnologias
- Node.js
- TypeScript
- Express
- CORS
- tsx e tsup

## Executar localmente
1. Entre na pasta `projeto-champions`.
2. Execute `npm install`.
3. Configure o arquivo `.env`, se necessário.
4. Execute `npm run start:dev`.

> API de estudo de rotas REST e organização de um backend em camadas.
