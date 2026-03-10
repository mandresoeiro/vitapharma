# Ambiente de Execução

O VitaPharma ERP define explicitamente o ambiente de execução para garantir
consistência entre desenvolvimento, CI e produção.

---

## Versão do Node.js

A versão oficial do Node é definida através do arquivo `.nvmrc`.

Exemplo:

20

Para ativar a versão correta:


nvm use

Isso garante que todos os desenvolvedores utilizem a mesma versão do Node.

---

## Campo `engines` no package.json

Além do `.nvmrc`, o projeto define a versão mínima do Node no `package.json`:

```json
"engines": {
  "node": ">=20"
}

Isso alerta caso alguém tente rodar o projeto com uma versão incompatível.
