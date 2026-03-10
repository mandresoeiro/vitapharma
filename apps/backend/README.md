# Backend — VitaPharma ERP

O backend do VitaPharma ERP será responsável por:

- Expor a API REST do sistema
- Aplicar regras de negócio
- Controlar autenticação e autorização
- Gerenciar conexão com banco de dados
- Garantir segurança e validação

---

## Papel na Arquitetura

Este módulo integra-se com:

- `apps/frontend` → Cliente da API
- `packages/*` → Domínio e lógica central do sistema

A regra principal é:

👉 O domínio pertence aos `packages`
👉 O backend apenas implementa e expõe o domínio

---

## Stack prevista

- NestJS
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT para autenticação

---

## Status Atual

⏳ Em fase de estruturação arquitetural.

O framework ainda não foi instalado.
A pasta existe para manter separação clara de responsabilidades no monorepo.
