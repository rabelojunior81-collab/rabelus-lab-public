<div align="center">
  <img src="../../../assets/tessy/tessy_identity_banner.png" alt="Tessy Logo" width="600" />
  
  # Tessy
  **Córtex Externo · AI-Assisted Hyper-Engineering**
</div>

---

## 1. A Inspiração: O Fim da Fragmentação

O desenvolvimento de software moderno está quebrado. A proliferação de ferramentas isoladas cria um atrito cognitivo insustentável.

Os desenvolvedores precisam alternar entre um editor de código, um terminal em outra janela, documentações desatualizadas no navegador e assistentes de IA (como o ChatGPT ou Copilot) que não possuem contexto profundo do projeto inteiro.

A **Tessy** foi criada para resolver essa fragmentação. O objetivo não era construir um "assistente", mas uma **extensão cognitiva** do desenvolvedor — um Córtex Externo onde a inteligência artificial é nativa e onisciente.

<div align="center">
  <img src="../../../assets/hackathon/tessy/argenta_shot1_frustration.png" alt="Frustração do Dev" width="800" />
</div>

---

## 2. O que é a Tessy?

A Tessy é uma plataforma de Hiper-Engenharia Assistida por IA. Ela não é apenas um editor de código (como o VS Code), mas um **ambiente de desenvolvimento completo, Local-First**, que integra nativamente:

### 2.1. CoPilot "Antigravity"
Um assistente de IA multimodal (integrando modelos como Gemini Pro e Claude Sonnet) que possui **onisciência do workspace**. Ele não apenas lê o arquivo atual, mas entende toda a árvore de diretórios e o contexto do projeto localmente.

### 2.2. Terminal Quântico
Um terminal real (não simulado) integrado à interface, rodando `node-pty` e `xterm.js` via WebSockets. Isso permite a execução de código, testes e comandos shell no mesmo fluxo de trabalho, sem sair da IDE. O agente de IA pode interagir diretamente com este terminal.

<div align="center">
  <img src="../../../assets/hackathon/tessy/argenta_shot4_conversation.png" alt="Tessy Conversation" width="800" />
</div>

### 2.3. Integração Profunda (GitLab/GitHub)
A Tessy atua como um agente autônomo acionado por eventos de repositório (via webhooks):
*   **Análise de Merge Request:** O agente clona a branch, analisa as mudanças, roda testes localmente (ex: Vitest) e comenta no MR com um relatório de qualidade detalhado.
*   **Auto-Documentação:** Em cada push para a branch `main`, o agente gera ou atualiza a documentação do projeto com base no *diff* do código, garantindo que a documentação nunca fique obsoleta.
*   **Análise de Segurança (Shift-Left):** Utilizando modelos avançados, o agente escaneia o código por vulnerabilidades conhecidas antes mesmo do commit.

---

## 3. A Arquitetura Molecular (Local-First)

A Tessy foi construída sobre uma arquitetura **Local-First**, garantindo privacidade absoluta (o código fonte não sai da máquina do desenvolvedor sem permissão explícita) e velocidade extrema.

<div align="center">
  <img src="../../../assets/tessy/tessy_infographic.png" alt="Tessy Arquitetura" width="800" />
</div>

### 3.1. Tecnologias Core
*   **Frontend:** React 19, TypeScript, Vite.
*   **Editor Engine:** Monaco Editor (o mesmo motor do VS Code).
*   **Acesso Local:** `File System Access API` (para onisciência do workspace sem servidor backend pesado).
*   **Terminal Real:** `xterm.js` + `node-pty` (WebSockets).
*   **Camada de IA (Agnóstica):** Vercel AI SDK orquestrando provedores (Google Gemini, Anthropic Claude).
*   **Persistência Local:** IndexedDB (Dexie).

---

## 4. O Design "Tudo Quadrado" (Clean Visual Logic)

A interface da Tessy segue rigorosamente as diretrizes visuais do Rabelus Lab:
*   **Eliminação do Brutalismo:** Remoção drástica de elementos de interface poluentes (botões gigantes, modais intrusivos, headers desproporcionais).
*   **Glassmorphism Sutil:** Elementos de interface discretos que não competem pela atenção com o código.
*   **Dark Tech Premium:** Fundo espacial escuro com acentos em dourado e verde oliva.

<div align="center">
  <p><i>A Tessy não é uma ferramenta. É o seu par programming quântico.</i></p>
  <a href="../../README.md">⬅️ Voltar para o Início</a>
</div>
