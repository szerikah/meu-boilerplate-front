# 🚀 Meu Boilerplate Front-End & Skills CLI

Template front-end estruturado com uma arquitetura modular de **Agentes de Skills** para uso no terminal via **Antigravity CLI** e **VS Code**. Em vez de digitar prompts longos e repetitivos, você aciona fluxos padronizados de desenvolvimento, design e qualidade por meio de comandos rápidos (*slash commands*).

## ✨ O que este template oferece?

| Comando | Descrição |
| :--- | :--- |
| `/menu` | Lista todos os comandos e *skills* disponíveis no projeto de forma clara. |
| `/svg [link]` | Converte vetores do Figma, limpa o código SVG e aplica `currentColor`. |
| `/tokens [link]` | Lê um frame do Figma via MCP e extrai variáveis CSS (cores e tipografia). |
| `/seo` | Analisa o HTML atual com foco em semântica, meta tags e acessibilidade. |
| `/qa` | Simula uma etapa de CI: valida a *branch* atual (alertando edições na `main`), realiza análise estrutural (*white box*), gera cenários de teste (*black box*) e cria o relatório `ci-report.md`. |

## 🛠️ Pré-requisitos

Antes de começar, certifique-se de ter instalado:

1. **Git:** Para clonar o repositório criado a partir do template.
2. **Visual Studio Code (VS Code):** Editor recomendado para o fluxo de trabalho.
3. **Antigravity CLI:** Ferramenta de linha de comando responsável por interpretar e executar as *skills*.
4. **Extensão do Antigravity para VS Code:** Necessária para integrar os agentes diretamente no ambiente do editor.

## 🚀 Passo a Passo: Como usar este Template

### 1. Crie seu repositório no GitHub
1. No topo desta página, clique no botão verde **"Use this template"** > **"Create a new repository"**.
2. Escolha um nome para o seu projeto, defina a visibilidade (Público ou Privado) e clique em **"Create repository"**.

### 2. Clone o projeto para a sua máquina
Abra o terminal na pasta desejada e execute:

```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-SEU-REPOSITORIO.git
cd NOME-DO-SEU-REPOSITORIO
```

### 3. Instale a Extensão e Ative o Antigravity no Terminal (`agy`)
> **Importante:** Os comandos das *skills* só funcionam depois que o Antigravity estiver ativado na sessão do terminal/projeto.

1. Abra o projeto no **VS Code**:
   ```bash
   code .
   ```
2. Vá até a aba de **Extensões** (`Ctrl + Shift + X`), pesquise pela extensão oficial do **Antigravity** e clique em **Instalar** (certifique-se de que ela esteja habilitada e autenticada).
3. Abra o terminal integrado do VS Code (`Ctrl + '`) e ative o Antigravity executando:
   ```bash
   agy
   ```

### 4. Execute os comandos
Com o `agy` ativo no terminal, digite `/menu` para visualizar todos os comandos prontos para uso:

```bash
/menu
```

## 📁 Personalização

As instruções de cada agente ficam armazenadas nos arquivos Markdown de *skills* dentro do repositório. Você pode editar as regras existentes ou criar novos arquivos `.md` seguindo o mesmo cabeçalho (`name` e `description`) para adaptar os comandos à sua rotina.

---

Desenvolvido por [**Érika de Souza Leite**](https://github.com/szerikah).
