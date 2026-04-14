<div align="center">
  <img src="../../../assets/didata/didata_identity.png" alt="DiData Logo" width="300" />
  
  # DiData
  **Arquiteto Pedagógico de IA & Tutor Socrático**
</div>

---

## 1. O Conceito: O que é o DiData?

A inspiração para o **DiData** veio da frustração com o aprendizado passivo. A leitura de textos densos e livros complexos costuma ser uma jornada solitária e estática. A ideia central foi simples: **e se pudéssemos "conversar com o conhecimento"?**

O DiData não é apenas mais um chatbot ou uma plataforma de cursos. Ele é um **Arquiteto Pedagógico de IA**. 

Ele consome conteúdo bruto e estático (como um PDF de 500 páginas ou um texto longo) e o reconstrói como um curso estruturado, com módulos lógicos e aulas sequenciais. O grande diferencial é o seu **Tutor Socrático**: um agente de IA com quem você pode conversar por voz em tempo real.

<div align="center">
  <img src="../../../assets/hackathon/didata/seldon_shot_architect.png" alt="Seldon Arquiteto" width="800" />
</div>

---

## 2. Os Três Pilares de Funcionamento

O sistema opera sobre três pilares orquestrados por diferentes modelos de IA:

### 2.1. Estruturação Inteligente (O Arquiteto)
Utilizando modelos de linguagem rápidos (como o **Gemini 1.5 Flash**), a plataforma analisa grandes volumes de texto para identificar temas centrais e objetivos de aprendizagem. Ele aplica metodologias reais de design instrucional (como a Taxonomia de Bloom) para garantir que o curso tenha um começo, meio e fim com sentido pedagógico. Ele organiza o caos da informação bruta.

### 2.2. Geração de Conteúdo Profundo (O DiData)
Para cada aula gerada, modelos de raciocínio profundo (como o **Gemini 1.5 Pro**) entram em ação. O sistema não apenas resume; ele expande o conteúdo com uma "capacidade de reflexão" (Thinking Budget), criando textos didáticos ricos com:
*   Exemplos práticos.
*   Alertas visuais (dicas, notas e avisos).
*   Formatação que facilita a leitura rápida (Markdown).

### 2.3. O Tutor Socrático (O Link Neural)
Este é o diferencial tecnológico, impulsionado pela **Gemini Live API**. O DiData oferece um professor particular por voz em tempo real:
*   **Método Socrático:** O tutor não entrega a resposta pronta. Ele faz perguntas para que o aluno descubra o caminho, forçando o raciocínio.
*   **Voz Nativa e Fluida:** Não é uma leitura robótica text-to-speech. É uma conversa fluida com entonação humana, onde o aluno pode interromper a IA e tirar dúvidas como em uma chamada de vídeo real.

<div align="center">
  <img src="../../../assets/hackathon/didata/seldon_shot_voice.png" alt="Tutor Socrático" width="800" />
</div>

---

## 3. Experiência do Usuário (UX/UI)

O design do DiData reflete a filosofia visual do Rabelus Lab:
*   **Design Futurista (Glassmorphism):** A interface utiliza um visual de "vidro fosco" sobre um fundo espacial (dark tech), evocando a ideia de tecnologia de ponta e expansão do conhecimento.
*   **Privacidade e Velocidade (Local-First):** Utilizamos um banco de dados local (`IndexedDB`) dentro do navegador do usuário. As missões de estudo e históricos de chat ficam salvos no dispositivo, garantindo acesso instantâneo e total privacidade.
*   **Visualização Neural:** Durante a interação por voz, um visualizador de ondas sonoras reagente mostra a "atividade cerebral" da IA, tornando a interação imersiva e menos intimidante.

<div align="center">
  <img src="../../../assets/hackathon/didata/seldon_shot_interface.png" alt="Interface DiData" width="800" />
</div>

---

## 4. Stack Tecnológica

O DiData foi construído com as seguintes tecnologias:
*   **Frontend:** React 19, TypeScript, Vite.
*   **Estilização:** Tailwind CSS (focado em responsividade mobile-first e "clean visual logic", sem brutalismo).
*   **Armazenamento Local:** IndexedDB (Local-First).
*   **IA e Áudio:** Gemini Live API, Gemini Pro, Google AI SDK, Web Audio API.

---

<div align="center">
  <p><i>O DiData é a ponte entre a informação bruta e o conhecimento absorvido.</i></p>
  <a href="../../README.md">⬅️ Voltar para o Início</a>
</div>
