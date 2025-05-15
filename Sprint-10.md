# 🧭 Sprint 10 — Setup Inicial, Organização, Arquitetura, Spike de Voz e Telas

📅 **Duração:** 1 semana  
🎯 **Objetivo da Sprint:**  
- Montar a base técnica do projeto  
- Estruturar o repositório e a documentação, recuperando atrasos da equipe  
- Realizar testes iniciais de reconhecimento de voz (Spike)  
- Organizar quadro Kanban no Notion com as tarefas desta sprint e preparar para a próxima

---

## 🔖 Milestones da Sprint

- ✅ README.md e CONTRIBUTING.md atualizados  
- ✅ Arquitetura FastAPI funcionando com healthcheck  
- ✅ Banco PostgreSQL (via Docker) conectado e modelos iniciais definidos  
- ✅ Fluxo do usuário desenhado + telas no Figma  
- ✅ Spike funcional de biometria de voz (Resemblyzer)  
- ✅ Issues, milestones e sprints organizados no GitHub  
- ✅ Quadro Kanban no Notion criado e tarefas desta sprint + próximas adicionadas

---

## 🧩 Épicos, Histórias e Tarefas

### 🧱 Épico 1 – Estrutura e Documentação do Repositório  
**Responsável: Marcus**

**História 1.1 — Como dev iniciante, quero encontrar instruções claras no repositório para começar sem dificuldade.**

| ID    | Tarefa                                                                                       | Responsável | Status     |
|-------|----------------------------------------------------------------------------------------------|-------------|------------|
| 1.1.1 | ✍️ Adicionar instruções de instalação, execução e uso no **README.md**                       | Marcus      | 🟩 To Do   |
| 1.1.2 | 🧑‍💻 Criar **CONTRIBUTING.md** com padrões de branch, commits e pull requests                | Marcus      | 🟩 To Do   |
| 1.1.3 | 🏷️ Criar labels de issues e configurar templates de **Issue** e **Pull Request**             | Marcus      | 🟩 To Do   |
| 1.1.4 | 📅 Criar e organizar **Milestones** e **Projects** no GitHub                                  | Marcus      | 🟩 To Do   |
| 1.1.5 | 🧾 Documentar como usar **GitHub Projects** para acompanhar sprints                          | Marcus      | 🟩 To Do   |

---

### 🏗️ Épico 2 – Montar Arquitetura FastAPI  
**Responsáveis: Isaac, Victor, Pablo**

**História 2.1 — Como dev backend, quero a arquitetura básica em FastAPI para já poder criar endpoints com padrão.**

| ID    | Tarefa                                                                                       | Responsável     | Status     |
|-------|----------------------------------------------------------------------------------------------|-----------------|------------|
| 2.1.1 | 📂 Criar estrutura de pastas em `api/app/`: `routers/`, `models/`, `schemas/`, `services/`    | Isaac, Victor, Pablo | 🟩 To Do   |
| 2.1.2 | ⚙️ Criar **main.py** com FastAPI, rota `/health` e CORS habilitado                           | Isaac, Victor, Pablo | 🟩 To Do   |
| 2.1.3 | 📝 Adicionar **fastapi** e **uvicorn** no **requirements.txt**                               | Isaac, Victor, Pablo | 🟩 To Do   |
| 2.1.4 | 🔄 Adicionar script de execução local: `uvicorn main:app --reload`                           | Isaac, Victor, Pablo | 🟩 To Do   |

---

### 🗄️ Épico 3 – Banco de Dados  
**Responsáveis: Isaac, Victor, Pablo**

**História 3.1 — Como dev backend, quero que o sistema se conecte a um banco de dados funcional via Docker.**

| ID    | Tarefa                                                                                       | Responsável     | Status     |
|-------|----------------------------------------------------------------------------------------------|-----------------|------------|
| 3.1.1 | 🧱 Criar serviço PostgreSQL com Docker Compose                                               | Isaac, Victor, Pablo | 🟩 To Do   |
| 3.1.2 | 🔌 Configurar SQLAlchemy + sessão com `SessionLocal` e `get_db()` em `app/dependencies/`     | Isaac, Victor, Pablo | 🟩 To Do   |
| 3.1.3 | 🗃️ Criar modelos **User** e **VoiceEnrollment**                                              | Isaac, Victor, Pablo | 🟩 To Do   |
| 3.1.4 | 🔄 Testar inserção e leitura de dados simples via endpoint de exemplo (`/users/count`)      | Isaac, Victor, Pablo | 🟩 To Do   |

---

### 🎨 Épico 4 – Design de Fluxo e Telas  
**Responsáveis: Letícia, Gabriel**

**História 4.1 — Como UX Designer, quero mapear a jornada do usuário para guiar o design das telas.**

| ID    | Tarefa                                                                                       | Responsável     | Status     |
|-------|----------------------------------------------------------------------------------------------|-----------------|------------|
| 4.1.1 | 🗺️ Mapear fluxo do usuário: Login → Cadastro → Enrolamento de Voz → Verificação              | Letícia, Gabriel | 🟩 To Do   |
| 4.1.2 | 🎯 Definir comportamento esperado em cada passo (erros, feedback de sucesso)                | Letícia, Gabriel | 🟩 To Do   |

**História 4.2 — Como Designer, quero wireframes prontos para facilitar o desenvolvimento frontend.**

| ID    | Tarefa                                                                                       | Responsável     | Status     |
|-------|----------------------------------------------------------------------------------------------|-----------------|------------|
| 4.2.1 | 🎨 Criar projeto “VIDA Project” no Figma                                                     | Letícia, Gabriel | 🟩 To Do   |
| 4.2.2 | 📱 Esboçar telas básicas: Login, Cadastro, Enrolar Voz, Verificar Voz                       | Letícia, Gabriel | 🟩 To Do   |
| 4.2.3 | 📝 Adicionar anotações de comportamento em cada componente                                  | Letícia, Gabriel | 🟩 To Do   |

---

### 🧪 Épico 5 – Spike de Reconhecimento de Voz  
**Responsável: Eduardo**

**História 5.1 — Como dev de IA, quero validar extração e comparação de embeddings de voz em scripts simples.**

| ID    | Tarefa                                                                                       | Responsável | Status     |
|-------|----------------------------------------------------------------------------------------------|-------------|------------|
| 5.1.1 | 🧠 Instalar e testar **resemblyzer**, **torch**, **torchvision**, **librosa**               | Eduardo     | 🟩 To Do   |
| 5.1.2 | 🧪 Criar **spike_embed.py** para carregar arquivo `.wav` e imprimir shape do embedding       | Eduardo     | 🟩 To Do   |
| 5.1.3 | 📏 Implementar e testar função de **cosine_similarity(a, b)**                               | Eduardo     | 🟩 To Do   |
| 5.1.4 | 🎙️ Capturar áudio via microfone com **sounddevice** e gerar embedding                     | Eduardo     | 🟩 To Do   |
| 5.1.5 | 📊 Documentar resultados do spike no README: tabela de scores e observações                 | Eduardo     | 🟩 To Do   |

---

### 📋 Épico 6 – Quadro Kanban no Projects do Github
**Responsável: Paulo**

**História 6.1 — Como Scrum Master, quero um quadro Kanban no Projects do Github para acompanhar esta sprint e já planejar a próxima.**

| ID    | Tarefa                                                                                       | Responsável | Status     |
|-------|----------------------------------------------------------------------------------------------|-------------|------------|
| 6.1.1 | 📑 Criar um board Kanban “Sprint 10” no Projects do Github                                              | Paulo       | 🟩 To Do   |
| 6.1.2 | 📌 Adicionar colunas: To Do, In Progress, Review, Done                                      | Paulo       | 🟩 To Do   |
| 6.1.3 | 🗂️ Criar cards para cada tarefa listada nos Epicos 1–5                                      | Paulo       | 🟩 To Do   |
| 6.1.4 | 🔗 Linkar cada card Projects do Github à issue correspondente no GitHub                                 | Paulo       | 🟩 To Do   |

---

## ✅ Check-list da Sprint 10

- [ ] README.md e CONTRIBUTING.md atualizados  
- [ ] FastAPI + healthcheck funcionando  
- [ ] PostgreSQL (via Docker) integrado e testado  
- [ ] Fluxo do usuário e wireframes no Figma prontos  
- [ ] Spike de biometria de voz validado  
- [ ] Issues, milestones e GitHub Projects configurados  
- [ ] Quadro Kanban no Projects do Github criado e pronto para Sprint 11  
- [ ] Responsáveis atribuídos a todas as tarefas  
