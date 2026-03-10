# Configuração de Debug no VS Code

O VitaPharma utiliza um arquivo `.vscode/launch.json` para padronizar a execução do frontend e backend diretamente pelo VS Code.

## Objetivo

Permitir rodar e debugar o projeto com F5.

## Estrutura

- Frontend: executa `pnpm dev` dentro de `apps/frontend`
- Backend: executa `pnpm start:dev` dentro de `apps/backend`

## Por que isso é importante?

- Padroniza a equipe
- Facilita debug
- Evita rodar comandos manualmente
- Mantém organização do monorepo
