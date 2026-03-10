
---

# 📄 2️⃣ `docs/02-arquitetura/variaveis-ambiente.md`

```markdown
# Variáveis de Ambiente

O VitaPharma ERP utiliza variáveis de ambiente para configurar aspectos sensíveis
e dependentes do ambiente de execução.

Isso permite separar código de configuração, seguindo boas práticas de engenharia.

---

## Arquivo `.env.example`

O arquivo `.env.example` define as variáveis obrigatórias do sistema.

Exemplo:

NODE_ENV=development
PORT=3000
DATABASE_URL=
JWT_SECRET=


Esse arquivo serve como modelo para que cada desenvolvedor crie seu próprio
arquivo `.env`.

---

## Arquivo `.env`

O arquivo `.env` contém os valores reais utilizados na execução local ou
em produção.

⚠️ O arquivo `.env` nunca deve ser versionado no Git.

Por isso, ele deve estar incluído no `.gitignore`.

---

## O que configuramos via variáveis?

No VitaPharma ERP, as variáveis controlam:

- Porta do servidor
- Conexão com banco de dados
- Segredo JWT
- Ambiente (development / production)

---

## Por que isso é importante?

Sem variáveis de ambiente:

- Dados sensíveis poderiam ser expostos no código
- Não seria possível alternar facilmente entre dev e produção
- O deploy se tornaria inseguro

Separar configuração de código é uma prática essencial em sistemas profissionais.
