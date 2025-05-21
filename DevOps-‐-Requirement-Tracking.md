# Rastreabilidade de Requisitos - Stratify

---

## 1. Introdução
Este documento tem como objetivo apresentar a rastreabilidade dos requisitos funcionais e não funcionais do sistema Stratify. O processo de rastreabilidade visa garantir que todos os requisitos levantados durante a fase de levantamento foram devidamente compreendidos, documentados e implementados conforme esperado.

---

## 2. Objetivo do Sistema
O sistema Stratify foi idealizado com o objetivo de oferecer uma plataforma de apoio à gestão de projetos, integrando-se ao Taiga e permitindo a visualização de indicadores essenciais para o acompanhamento do fluxo de trabalho. O sistema conta com níveis de acesso diferenciados (operadores, gestores e administradores) e será acompanhado de uma API para integração com outras ferramentas de gestão.

---

## 3. Rastreabilidade de Requisitos e Ferramentas

### 1. Levantamento e Priorização de Requisitos  
O processo inicia pelo levantamento dos **Requisitos Funcionais e Não Funcionais**, que descrevem as necessidades detalhadas do sistema. Estes requisitos são validados e priorizados pelo Product Owner para garantir foco nas funcionalidades de maior valor.

### 2. Conversão de Requisitos em Itens de Backlog  
Com os requisitos já elaborados, realiza-se a vinculação direta entre cada **Requisito** e sua respectiva **User Story**, que por sua vez se desdobra em **Tasks**. Essa estrutura mantém a rastreabilidade completa, permitindo o acompanhamento do desenvolvimento desde a necessidade inicial até a implementação da funcionalidade.

### 3. Gestão no Jira  
No Jira, cada User Story está vinculada aos seus respectivos requisitos, e as tarefas (tasks) derivadas são relacionadas às User Stories correspondentes, garantindo rastreabilidade clara e organizada, observada a partir de cada requisito.

### 4. Integração com GitHub  
O Jira está integrado ao GitHub para conectar o código às tarefas:  
- Branches e commits são nomeados com os IDs das tasks no Jira, garantindo rastreamento direto do código até o requisito original.

### 5. Garantia de Rastreabilidade  
Este processo assegura o acompanhamento desde o requisito até a entrega do código, facilitando a validação, auditoria e alinhamento com as expectativas do cliente e stakeholders.

---

## 4. Rastreabilidade de Commits e Requisitos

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


Pre-commit

O pre-commit é uma ferramenta configurada para executar hooks automáticos antes que um commit seja efetuado. Ela é fundamental para reforçar a qualidade e a consistência do código desde o início do processo de versionamento.

Esses hooks incluem:

    Correção automática de formatação (ex: prettier, black);

    Verificação de padrões e erros comuns (eslint, flake8);

    Prevenção de commits com falhas de estilo, espaços em branco desnecessários ou código não padronizado.

Principais benefícios:

    Redução de erros triviais antes mesmo de subir o código;

    Padronização entre todos os membros da equipe;

    Agilidade nas revisões de código;

    Adoção de boas práticas de forma automatizada e constante.

Essa prática complementa o uso do Jira e do GitHub, fortalecendo a rastreabilidade e o controle de qualidade do projeto.
