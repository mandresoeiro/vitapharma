Marcio, excelente! Esse alias está muito bem pensado e realmente facilita a vida em projetos grandes. Para você ter o conteúdo pronto em Markdown e poder salvar direto no seu manual, aqui vai o bloco formatado:

markdown
# ✅ Alias para voltar para a raiz do projeto

```bash
alias root='cd "$(git rev-parse --show-toplevel)"'
🧱 Como salvar corretamente no ZSH
Você usa zsh, então faça:

1️⃣ Abra o arquivo de configuração:

bash
nano ~/.zshrc
2️⃣ Vá até o final do arquivo e cole:

bash
# ==============================
# VitaPharma - Aliases úteis
# ==============================

alias root='cd "$(git rev-parse --show-toplevel)"'
3️⃣ Salve:

Pressione CTRL + O

Depois Enter

Depois CTRL + X

4️⃣ Ative o alias:

bash
source ~/.zshrc
🔎 Testando
Entre em qualquer subpasta do projeto e digite:

bash
root
👉 Você voltará para a raiz do repositório automaticamente.

🧠 O que esse alias faz?
Ele cria um comando personalizado chamado root.
Quando você digita:

bash
root
Ele executa:

bash
cd "$(git rev-parse --show-toplevel)"
Ou seja:

O Git descobre onde começa o projeto.
O terminal muda para essa pasta.

🏁 Resultado
Você ganhou um comando profissional que:
Funciona em qualquer repositório Git
Não depende da profundidade
É usado por devs experientes
Código

---

Assim você pode copiar e colar direto no `.md` e manter seu manual organizado.
Quer que eu já monte o próximo bloco no mesmo estilo para o **`git checkout -b`** e você vai juntando tudo em um guia completo de comandos?
