# Rastreabilidade de Requisitos - Stratify

---

## 1. Introdução
Este documento tem como objetivo apresentar a rastreabilidade dos requisitos funcionais e não funcionais do sistema Stratify. O processo de rastreabilidade visa garantir que todos os requisitos levantados durante a fase de levantamento foram devidamente compreendidos, documentados e implementados conforme esperado.


## 2. Objetivo do Sistema
O sistema Stratify foi idealizado com o objetivo de oferecer uma plataforma de apoio à gestão de projetos, integrando-se ao Taiga e permitindo a visualização de indicadores essenciais para o acompanhamento do fluxo de trabalho. O sistema conta com níveis de acesso diferenciados (operadores, gestores e administradores) e será acompanhado de uma API para integração com outras ferramentas de gestão.


## 3. Rastreabilidade de Commits e Requisitos

### Objetivo
Estabelecer a ligação clara entre alterações de código e requisitos do sistema, garantindo rastreabilidade desde a implementação até a origem no Jira.

Para realizar a conexão das entregas com os requisitos, será feita a ligação da ferramenta Git com o Jira, garantindo assim a transparência e confirmação do que será desenvolvido. Esta conexão é realizada através da mensagem do commit, definindo assim uma atenção e observação rígida nos commits a serem realizados.

### Contexto
- Cada commit deve referenciar a tarefa correspondente no Jira.  
- Essa vinculação permite:
  - Auditoria de mudanças.
  - Visibilidade do progresso real.
  - Alinhamento entre código e requisitos.

### Formato Básico
`<ID_JIRA>-<tipo>: <descrição>`

### Benefícios
1. **Rastreamento**: Liga código às demandas de negócio.  
2. **Transparência**: Mostra o que foi implementado e por quê.  
3. **Eficiência**: Facilita identificação de impactos.

### Exemplo
`SCRUM-23-fix: corrige validação de formulário` → Vinculado à tarefa SCRUM-23 no Jira.

### Observação
Detalhes técnicos sobre tipos de commit e padrões estão disponíveis no documento *"Regras de desenvolvimento"*.

## 4. Rastreabilidade de Requisitos e Ferramentas

A seguir, mostramos o fluxo que utilizamos para garantir rastreabilidade dos requisitos, desde o levantamento das necessidades até a entrega no código, com apoio de ferramentas que centralizam e conectam as etapas.

---

### 1. User Stories  
Iniciamos com reuniões com a Youtan para entender seus problemas reais. A partir disso, elaboramos **User Stories** no formato:  
> *"Como [usuário], quero [objetivo] para [benefício]."*  
Essas histórias nos ajudaram a compreender e registrar as necessidades dos usuários.

---

### 2. Requisitos  
Cada User Story foi analisada e convertida em **Requisitos Funcionais e Não Funcionais**, descrevendo o que o sistema deve fazer para atender às necessidades levantadas.

---

### 3. Backlog  
Organizamos todas as User Stories e Requisitos em um **Product Backlog**, priorizando com base na importância e viabilidade. O backlog serve como guia para o planejamento e execução do projeto.

---

### 4. Jira  
Utilizamos o **Jira**, ferramenta da Atlassian, para gerenciar todas as etapas do projeto de forma estruturada e colaborativa. Ele nos permite organizar e visualizar o progresso por meio de boards e sprints, além de priorizar e distribuir tarefas entre os membros da equipe.
No Jira:
- **Tasks** são vinculadas a **User Stories**.
- **User Stories** estão ligadas aos **Requisitos**.  
Esse encadeamento garante que todo o desenvolvimento tenha um propósito claro e rastreável.

---

### 5. Integração com GitHub  
Integramos o Jira com o **GitHub** para conectar tarefas ao código.  
Usamos:
- **Branches nomeadas com IDs das tarefas** (ex: `SCRUM-41-implementar-funcionalidade-a`),
- **Commits com referências ao Jira** (ex: `SCRUM-41-fix: corrige validação de formulário`).  
Assim, cada entrega é automaticamente rastreável até sua origem.

---

### 6. Rastreamento por Tasks  
As **Tasks** funcionam como unidades de trabalho conectadas às User Stories. Nenhuma task é criada fora do escopo definido no backlog. Toda alteração no código está ligada a uma Task, que por sua vez está associada ao User Story que motivou sua criação.

---

## 4. Rastreabilidade de Requisitos e Ferramentas

A seguir, mostramos o fluxo que utilizamos para garantir rastreabilidade dos requisitos, desde o levantamento das necessidades até a entrega no código, com apoio de ferramentas que centralizam e conectam as etapas.

---

### 1. User Stories  
Iniciamos com reuniões com a Youtan para entender seus problemas reais. A partir disso, elaboramos **User Stories** no formato:  
> *"Como [usuário], quero [objetivo] para [benefício]."*  
Essas histórias nos ajudaram a compreender e registrar as necessidades dos usuários.

---

### 2. Requisitos  
Cada User Story foi analisada e convertida em **Requisitos Funcionais e Não Funcionais**, descrevendo o que o sistema deve fazer para atender às necessidades levantadas.

---

### 3. Backlog  
Organizamos todas as User Stories e Requisitos em um **Product Backlog**, priorizando com base na importância e viabilidade. O backlog serve como guia para o planejamento e execução do projeto.

---

### 4. Jira  
Utilizamos o **Jira**, ferramenta da Atlassian, para gerenciar todas as etapas do projeto de forma estruturada e colaborativa. Ele nos permite organizar e visualizar o progresso por meio de boards e sprints, além de priorizar e distribuir tarefas entre os membros da equipe.
No Jira:
- **Tasks** são vinculadas a **User Stories**.
- **User Stories** estão ligadas aos **Requisitos**.  
Esse encadeamento garante que todo o desenvolvimento tenha um propósito claro e rastreável.

---

### 5. Integração com GitHub  
Integramos o Jira com o **GitHub** para conectar tarefas ao código.  
Usamos:
- **Branches nomeadas com IDs das tarefas** (ex: `SCRUM-41-implementar-funcionalidade-a`),
- **Commits com referências ao Jira** (ex: `SCRUM-41-fix: corrige validação de formulário`).  
Assim, cada entrega é automaticamente rastreável até sua origem.

---

### 6. Rastreamento por Tasks  
As **Tasks** funcionam como unidades de trabalho conectadas às User Stories. Nenhuma task é criada fora do escopo definido no backlog. Toda alteração no código está ligada a uma Task, que por sua vez está associada ao User Story que motivou sua criação.

---

### 7. Garantia de Rastreabilidade  
Esse processo nos permite:
- Acompanhar o desenvolvimento desde a necessidade até a entrega,
- Manter alinhamento com o que o cliente espera,
- Facilitar a validação e auditoria por qualquer membro do time ou stakeholder.


Esse processo de organização permite que o desenvolvimento seja claro e bem direcionado, com **Requisitos**, **User Stories** e **Tasks** alinhados e rastreados de forma eficiente no **Jira**.


### 7. Garantia de Rastreabilidade  
Esse processo nos permite:
- Acompanhar o desenvolvimento desde a necessidade até a entrega,
- Manter alinhamento com o que o cliente espera,
- Facilitar a validação e auditoria por qualquer membro do time ou stakeholder.

---

Com o objetivo de facilitar a compreensão, o fluxo do processo é ilustrado no diagrama abaixo.