# 🧭 Sprint 1 — Setup Inicial, Arquitetura e Spike de Voz

📅 **Duração:** 1 semana  
🎯 **Objetivo da Sprint:**  
- Montar a base técnica do projeto  
- Estruturar o repositório e a documentação, recuperando atrasos da equipe
- Realizar testes iniciais de reconhecimento de voz (Spike)

---

## 🔖 Milestones da Sprint

- ✅ README.md e CONTRIBUTING.md atualizados  
- ✅ Arquitetura FastAPI funcionando com healthcheck  
- ✅ Banco PostgreSQL conectado e modelos iniciais definidos  
- ✅ Fluxo do usuário desenhado + telas no Figma  
- ✅ Spike funcional de biometria de voz (Resemblyzer)  
- ✅ Issues, milestones e sprints organizados no GitHub

---

## 🧩 Épicos, Histórias e Tarefas

### 🧱 Épico 1 – Estrutura e Documentação do Repositório

**História 1.1 — Como dev iniciante, quero encontrar instruções claras no repositório para começar sem dificuldade.**

| ID    | Tarefa                                                                                       | Responsável | Status     |
|-------|----------------------------------------------------------------------------------------------|-------------|------------|
| 1.1.1 | ✍️ Adicionar instruções de instalação, execução e uso no **README.md**                       |             | 🟩 To Do   |
| 1.1.2 | 🧑‍💻 Criar **CONTRIBUTING.md** com padrões de branch, commits e pull requests                |             | 🟩 To Do   |
| 1.1.3 | 🏷️ Criar labels de issues e configurar templates de **Issue** e **Pull Request**             |             | 🟩 To Do   |
| 1.1.4 | 📅 Criar e organizar **Milestones** e **Projects** no GitHub                                  |             | 🟩 To Do   |
| 1.1.5 | 🧾 Documentar como usar **GitHub Projects** para acompanhar sprints                          |             | 🟩 To Do   |

---

### 🏗️ Épico 2 – Montar Arquitetura FastAPI

**História 2.1 — Como dev backend, quero a arquitetura básica em FastAPI para já poder criar endpoints com padrão.**

| ID    | Tarefa                                                                                       | Responsável | Status     |
|-------|----------------------------------------------------------------------------------------------|-------------|------------|
| 2.1.1 | 📂 Criar estrutura de pastas em `api/app/`: `routers/`, `models/`, `schemas/`, `services/`    |             | 🟩 To Do   |
| 2.1.2 | ⚙️ Criar **main.py** com FastAPI, rota `/health` e CORS habilitado                           |             | 🟩 To Do   |
| 2.1.3 | 📝 Adicionar **fastapi** e **uvicorn** no **requirements.txt**                               |             | 🟩 To Do   |
| 2.1.4 | 🔄 Adicionar script de execução local: `uvicorn main:app --reload`                           |             | 🟩 To Do   |

---

### 🗄️ Épico 3 – Banco de Dados

**História 3.1 — Como dev backend, quero que o sistema se conecte a um banco de dados funcional.**

| ID    | Tarefa                                                                                       | Responsável | Status     |
|-------|----------------------------------------------------------------------------------------------|-------------|------------|
| 3.1.1 | 🧱 Criar banco PostgreSQL com Docker                                                         |             | 🟩 To Do   |
| 3.1.2 | 🔌 Configurar SQLAlchemy + sessão com `SessionLocal` e `get_db()`                           |             | 🟩 To Do   |
| 3.1.3 | 🗃️ Criar modelos **User** e **VoiceEnrollment**                                              |             | 🟩 To Do   |
| 3.1.4 | 🔄 Testar inserção e leitura de dados simples                                               |             | 🟩 To Do   |

---

### 🎨 Épico 4 – Design de Fluxo e Telas

**História 4.1 — Como UX Designer, quero mapear a jornada do usuário para guiar o design das telas.**

| ID    | Tarefa                                                                                       | Responsável | Status     |
|-------|----------------------------------------------------------------------------------------------|-------------|------------|
| 4.1.1 | 🗺️ Mapear fluxo do usuário: Login → Cadastro → Enrolamento de Voz → Verificação              |             | 🟩 To Do   |
| 4.1.2 | 🎯 Definir comportamento esperado em cada passo (erros, feedback de sucesso)                |             | 🟩 To Do   |

**História 4.2 — Como Designer, quero wireframes prontos para facilitar o desenvolvimento frontend.**

| ID    | Tarefa                                                                                       | Responsável | Status     |
|-------|----------------------------------------------------------------------------------------------|-------------|------------|
| 4.2.1 | 🎨 Criar projeto “VIDA Project” no Figma                                                     |             | 🟩 To Do   |
| 4.2.2 | 📱 Esboçar telas básicas: Login, Cadastro, Enrolar Voz, Verificar Voz                       |             | 🟩 To Do   |
| 4.2.3 | 📝 Adicionar anotações de comportamento em cada componente                                  |             | 🟩 To Do   |

---

### 🧪 Épico 5 – Spike de Reconhecimento de Voz

**História 5.1 — Como dev de IA, quero validar extração e comparação de embeddings de voz em scripts simples.**

| ID    | Tarefa                                                                                       | Responsável | Status     |
|-------|----------------------------------------------------------------------------------------------|-------------|------------|
| 5.1.1 | 🧠 Instalar e testar **resemblyzer**, **torch**, **torchvision**, **librosa**               |             | 🟩 To Do   |
| 5.1.2 | 🧪 Criar **spike_embed.py** para carregar arquivo `.wav` e imprimir shape do embedding       |             | 🟩 To Do   |
| 5.1.3 | 📏 Implementar e testar função de **cosine_similarity(a, b)**                               |             | 🟩 To Do   |
| 5.1.4 | 🎙️ Capturar áudio via microfone com **sounddevice** e gerar embedding                     |             | 🟩 To Do   |
| 5.1.5 | 📊 Documentar resultados do spike no README: tabela de scores e observações                 |             | 🟩 To Do   |

---

## ✅ Check-list da Sprint 1

- [ ] Repositório bem estruturado no GitHub  
- [ ] Projeto FastAPI rodando com healthcheck  
- [ ] Conexão com PostgreSQL testada  
- [ ] Fluxo de usuário e wireframes no Figma prontos  
- [ ] Spike de biometria de voz validado  
- [ ] Issues, milestones e GitHub Projects configurados  
- [ ] Responsáveis atribuídos a todas as tarefas  

---

*Use esta documentação diretamente no README.md ou em uma Wiki do GitHub para guiar sua equipe durante a Sprint!*
