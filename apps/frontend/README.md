# Frontend — VitaPharma ERP

O frontend do VitaPharma ERP será responsável pela interface do sistema.

Este módulo consumirá a API do backend e exibirá:

- Gestão de produtos
- Controle de estoque
- Administração de filiais
- Autenticação e controle de acesso
- Dashboard administrativo

---

## Papel na Arquitetura

Este projeto faz parte de um monorepo estruturado com:

- `apps/frontend` → Interface do usuário
- `apps/backend` → API e regras de negócio
- `packages/*` → Domínio e módulos compartilhados

O frontend nunca deve conter regras de negócio críticas.
Ele apenas consome serviços expostos pelo backend.

---

## Stack prevista

- Next.js
- TypeScript
- React
- Consumo de API REST
- Possível uso de Zustand ou Context API para estado

---

## Status Atual

⏳ Em fase de fundação arquitetural.

Ainda não inicializado com framework.
A estrutura existe para garantir organização profissional do monorepo.
