# Produto: Dashboard de Indicadores de Projetos

## 1. Visão Geral do Produto
**Nome do Produto:** Strategy  
**Descrição:** Plataforma web que exibe indicadores de desempenho com base em dados extraídos da ferramenta Taiga, visando apoiar a gestão eficiente de projetos.  
**Objetivo:** Proporcionar visibilidade sobre o fluxo de trabalho e facilitar a tomada de decisões com base em métricas relevantes.  
**Público-Alvo:** Equipes de desenvolvimento, gestores de projeto, analistas e operadores.  

## 2. Contexto e Motivação
A Youtan, empresa de desenvolvimento de software, identificou a necessidade de aprimorar sua gestão de projetos, especialmente no que diz respeito à visualização e análise de indicadores estratégicos. Atualmente, a equipe utiliza a plataforma Taiga, que oferece uma interface Kanban funcional para acompanhamento de tarefas. No entanto, o sistema não fornece, de forma nativa, relatórios detalhados ou dashboards que consolidem métricas essenciais para o acompanhamento do fluxo de trabalho.

### Problema
Entre os principais desafios enfrentados, destacam-se:

- **Falta de visibilidade centralizada**: Informações como a quantidade de cards criados ou finalizados por período, tempo médio de execução de tarefas e volume de retrabalho não estão facilmente acessíveis.
- **Dificuldade na distribuição e acompanhamento das tarefas por colaborador**: A ausência de relatórios específicos impacta na alocação equilibrada da carga de trabalho.
- **Ausência de diferenciação de acesso por perfil de usuário**: A plataforma atual não permite restringir ou personalizar a visualização de dados com base na função do usuário (operador, gestor ou administrador), comprometendo a segurança da informação e a eficiência da análise.

Essas limitações tornam a tomada de decisão menos ágil e a gestão menos transparente, afetando diretamente a produtividade das equipes e o controle estratégico dos projetos.

### Solução
A proposta consiste em desenvolver uma aplicação web integrada ao banco de dados do Taiga, capaz de consolidar, organizar e apresentar indicadores de desempenho de forma visual, interativa e personalizada, por meio de dashboards modernos e filtros inteligentes.
Essa solução contará com níveis diferenciados de acesso, permitindo que cada perfil visualize apenas os dados relevantes ao seu escopo:

- **Operador**: visualizará métricas relacionadas exclusivamente aos cards sob sua responsabilidade.
- **Gestor**: terá acesso aos indicadores de sua própria atuação e também do time que lidera.
- **Administrador (Admin)**: poderá visualizar todos os indicadores, de todos os usuários e equipes, com visão global do sistema.

### Benefícios Esperados
- Melhoria na gestão visual dos projetos, com maior clareza sobre o progresso das tarefas.
- Tomada de decisão mais assertiva, baseada em dados reais e atualizados.
- Aumento da produtividade e da eficiência, por meio da identificação de gargalos, retrabalhos e sobrecargas de trabalho.
- Organização e segurança da informação, com controle de acesso personalizado.

## 3. Funcionalidades do Sistema
1. **Quantidade de Cards por Etiqueta**:
Permite a visualização da quantidade de cards associados a cada etiqueta cadastrada. Os dados são exibidos por meio de gráficos (pizza ou barras) e podem ser filtrados por projeto, equipe e período. Essa funcionalidade facilita a análise de quais categorias (como "Bug", "Melhoria", "Urgente") concentram mais tarefas, auxiliando na priorização.

2. **Quantidade de Cards Criados por Período (Diário, Semanal, Mensal)**:
Exibe a quantidade de cards criados ao longo de diferentes períodos de tempo, com possibilidade de seleção de intervalos personalizados. A funcionalidade permite acompanhar a produtividade da equipe e o ritmo de chegada de novas demandas.

3. **Quantidade de Cards Finalizados por Período**:
Permite acompanhar o número de cards concluídos dentro de períodos específicos, como dias, semanas ou meses. Os dados ajudam a medir a eficiência da equipe e a verificar se os prazos estão sendo cumpridos ao longo do tempo.

4. **Quantidade de Cards por Status (Coluna do Kanban)**:
Exibe a distribuição atual dos cards nas colunas do Kanban (por exemplo: “A Fazer”, “Em Andamento”, “Concluído”). Essa visualização facilita a análise do fluxo de trabalho e ajuda a identificar possíveis gargalos em etapas específicas.

5. **Tempo Médio de Execução do Card**:
Calcula o tempo médio entre a criação e a finalização dos cards. Os dados podem ser filtrados por colaborador, equipe ou projeto. Essa funcionalidade é fundamental para identificar atrasos, avaliar a eficiência dos processos e comparar a performance ao longo do tempo.

6. **Cards por Colaborador**:
Apresenta a quantidade de cards atribuídos a cada colaborador, com opção de filtro por status (ativos, finalizados etc.). Auxilia gestores no balanceamento da carga de trabalho e na identificação de sobrecargas ou baixa produtividade.

7. **Retrabalhos (Cards que Voltaram Etapas)**:
Identifica e contabiliza os cards que regrediram no fluxo (ex: da coluna “Concluído” de volta para “Em Andamento”), indicando retrabalho. Esse dado é valioso para detectar falhas nos processos, problemas de comunicação ou baixa qualidade nas entregas.

8. **Controle de Acesso por Níveis (Operador, Gestor, Admin)**:  
   Implementa uma hierarquia de permissões no sistema:

    - **Operador**: visualiza apenas os dados dos cards sob sua responsabilidade;
    - **Gestor**: acessa indicadores de sua equipe;
    - **Admin**: tem acesso irrestrito a todos os dados do sistema.

9. **API para Integração com Ferramentas como Taiga**:
Disponibiliza uma API RESTful documentada, permitindo a integração da plataforma com a ferramenta de gestão Taiga. A API possibilita a extração e envio de dados, promovendo interoperabilidade e expansão do uso da solução.

## 4. Requisitos Não Funcionais
- API documentada com Swagger/OpenAPI
- Interface responsiva para diversos dispositivos
- Manual do usuário digital
- Banco de dados modelado de forma eficiente e escalável

## 5. Arquitetura do Sistema
**Frontend:** HTML, CSS, JavaScript, TypeScript, Vue.js, PrimeVue  
**Backend:** Spring Boot  
**ETL:** Python  
**Banco de Dados:** PostgreSQL  
**Integrações:** Taiga (via API REST)  
**Segurança:** Spring Security

## 6.1 Modelagem de Dados
A modelagem de dados do sistema foi elaborada com foco em representar de forma clara e eficiente as principais entidades envolvidas na gestão de projetos com base na plataforma Taiga. A estrutura visa garantir a integridade das informações, a facilidade de consulta para geração de indicadores e a escalabilidade para possíveis evoluções do sistema.
O modelo inclui tabelas responsáveis por armazenar informações sobre usuários, cards (tarefas), etiquetas, movimentações no fluxo Kanban, entre outros. Além disso, contempla o histórico das alterações de status, essencial para o cálculo de tempo médio, retrabalhos e demais métricas
Abaixo, é apresentado o Diagrama Entidade-Relacionamento (DER) com a visão geral das tabelas e suas relações, seguido da descrição individual das principais entidades envolvidas.

![V2 0](https://github.com/user-attachments/assets/fe0ed8b6-bfd6-4ad8-a7cc-56260d56b679)

## 6.2 Descrição das tabelas de Dados

### DIM_TAG
Nome da Coluna | Descrição | Chave Primária (PK) | Chave Estrangeira (FK) | Pode ser Nula
-- | -- | -- | -- | --
id | Identificador único da tag | Sim | - | Não
nome | Nome da tag | Não | - | Não

### DIM_PROJETO
Nome da Coluna | Descrição | Chave Primária (PK) | Chave Estrangeira (FK) | Pode ser Nula
-- | -- | -- | -- | --
id | Identificador único do projeto | Sim | - | Não
nome | Nome do projeto | Não | - | Não

### DIM_STATUS
Nome da Coluna | Descrição | Chave Primária (PK) | Chave Estrangeira (FK) | Pode ser Nula
-- | -- | -- | -- | --
id | Identificador único do status | Sim | - | Não
tipo | Tipo do status | Não | - | Não

### DIM_USER_STORY
Nome da Coluna | Descrição | Chave Primária (PK) | Chave Estrangeira (FK) | Pode ser Nula
-- | -- | -- | -- | --
id | Identificador único da user story | Sim | - | Não
assunto | Assunto da user story | Não | - | Sim
criado_em | Data de criação | Não | - | Sim
finalizado_em | Data de finalização | Não | - | Sim
bloqueado | Se a user story está bloqueada | Não | - | Sim
encerrado | Se a user story foi encerrada | Não | - | Sim
data_limite | Data limite | Não | - | Sim
id_status | Status da user story | Não | FK -> DIM_STATUS(id) | Não
id_taiga | ID da user story no Taiga | Não | - | Não
id_usuario | Usuário responsável | Não | FK -> DIM_USUARIO(id) | Não
id_projeto | Projeto da user story | Não | FK -> DIM_PROJETO(id) | Não

### DIM_USUARIO
Nome da Coluna | Descrição | Chave Primária (PK) | Chave Estrangeira (FK) | Pode ser Nula
-- | -- | -- | -- | --
id | Identificador único do usuário | Sim | - | Não
nome | Nome do usuário | Não | - | Sim
email | E-mail do usuário | Não | - | Sim
senha | Senha do usuário | Não | - | Sim
role | Papel do usuário | Não | - | Sim

### DIM_PERIODO
Nome da Coluna | Descrição | Chave Primária (PK) | Chave Estrangeira (FK) | Pode ser Nula
-- | -- | -- | -- | --
id | Identificador do período | Sim | - | Não
nome | Nome do período | Não | - | Sim

### RELACIONAMENTO_TAG_USER_STORY
Nome da Coluna | Descrição | Chave Primária (PK) | Chave Estrangeira (FK) | Pode ser Nula
-- | -- | -- | -- | --
id_status | Status associado | Não | FK -> DIM_STATUS(id) | Não
id_user_story | User story associada | Não | FK -> DIM_USER_STORY(id) | Não

### RELACIONAMENTO_PROJETO_USUARIO
Nome da Coluna | Descrição | Chave Primária (PK) | Chave Estrangeira (FK) | Pode ser Nula
-- | -- | -- | -- | --
id_usuario | Usuário associado | Não | FK -> DIM_USUARIO(id) | Não
id_projeto | Projeto associado | Não | FK -> DIM_PROJETO(id) |  


## 7. Interface do Usuário
A interface do usuário foi projetada com foco em usabilidade, clareza visual e responsividade, visando atender às necessidades dos diferentes perfis de usuários (Operador, Gestor e Administrador). O objetivo principal é facilitar a navegação, a interpretação dos indicadores e o acesso às funcionalidades de forma intuitiva, mesmo para usuários com pouca familiaridade com ferramentas de BI ou gestão visual.
A estrutura das telas prioriza a organização das informações, utilizando elementos gráficos como cartões, gráficos interativos e filtros dinâmicos para promover uma experiência de uso eficiente e agradável. A interface se adapta automaticamente a diferentes dispositivos, como computadores, tablets e smartphones, garantindo acessibilidade em qualquer contexto.
Nesta seção, são apresentados os principais componentes visuais da aplicação, incluindo telas de login, dashboard, filtros de indicadores e visualização por perfil de usuário.

### Paleta de Cores
A identidade visual do sistema foi construída com base em uma paleta harmônica, que transmite seriedade, clareza e modernidade:

     - Roxo principal: #5739B4 – utilizado em elementos de destaque, botões e gráficos;
     - Azul escuro: #0C1947 – aplicado como cor de fundo e em áreas de navegação, conferindo profundidade e contraste;
     - Lilás claro: #C6B7F4 – utilizado para realces, textos secundários e planos de fundo de seções informativas.

Essa combinação visa oferecer uma experiência visual agradável, com contraste adequado para leitura e uso prolongado, tanto em ambientes desktop quanto mobile.

## 8. Testes Realizados
Durante o desenvolvimento do sistema, foram realizados diferentes tipos de testes com o objetivo de garantir a qualidade, estabilidade e desempenho das funcionalidades entregues. Abaixo estão descritas as principais abordagens adotadas:

- **Testes Funcionais (Front-end)**
Foram realizados testes manuais nas principais funcionalidades da interface, como login, navegação pelo dashboard, aplicação de filtros, visualização dos gráficos e exportação de relatórios.
Os testes garantiram que os elementos da interface respondessem corretamente às ações do usuário e que os dados exibidos refletissem com precisão as informações armazenadas no banco.
Também foram feitos testes de responsividade para assegurar o bom funcionamento da aplicação em diferentes tamanhos de tela (desktop, tablet e smartphone).

- **Testes de Integração e Unidade (Back-end)**
No back-end, foram realizados testes de integração para verificar a comunicação entre os módulos da aplicação, como conexão com o banco de dados e resposta dos endpoints da API.
Também foram implementados testes de unidade com JUnit, visando garantir o correto funcionamento de métodos críticos, especialmente nos cálculos de indicadores, controle de acesso e manipulação dos dados recebidos do Taiga.

- **Análise Estática com SonarQube**
Utilizamos o SonarQube como ferramenta de análise estática de código, permitindo identificar problemas como código duplicado, complexidade ciclomática, vulnerabilidades e más práticas.
A análise contribuiu para a melhoria da legibilidade, manutenibilidade e segurança da aplicação.

## 09. Planejamento e Execução
O projeto foi desenvolvido com base na metodologia Scrum, um framework ágil amplamente utilizado para o gerenciamento de projetos de software. Essa abordagem proporcionou maior organização, visibilidade e flexibilidade durante a execução das tarefas, permitindo ajustes contínuos conforme as necessidades do cliente.

### Organização por Sprints
O ciclo de desenvolvimento foi dividido em três sprints, com duração definida previamente. Cada sprint foi composta pelas seguintes etapas:
- **Sprint Planning (Planejamento da Sprint)**: definição das tarefas que seriam priorizadas, com base no backlog e no valor entregue ao usuário final.
- **Daily Meetings (Reuniões Diárias)**: encontros rápidos para acompanhar o progresso, identificar impedimentos e alinhar o time.
- **Sprint Review (Revisão)**: apresentação das funcionalidades concluídas ao final de cada sprint para o cliente.
- **Sprint Retrospective (Retrospectiva)**: análise do que funcionou bem, o que poderia ser melhorado e definição de ações de melhoria contínua.

### Entregas por Sprint
- Sprint 1: foco nas funcionalidades básicas de visualização de indicadores, estabelecendo a base do dashboard e a integração inicial com a base de dados.
- Sprint 2: implementação de filtros, controle de acesso por perfis, aprimoramento do layout e melhorias na experiência do usuário.
- Sprint 3: A desenvolver

Essa organização permitiu entregas contínuas de valor, com feedbacks recorrentes do cliente e adaptações ágeis conforme surgiram novas demandas ou ajustes no escopo.

## 10. Manual do Usuário
Esta seção tem como objetivo orientar o usuário no acesso e utilização da plataforma, desde o login até a navegação pelos indicadores e exportação de relatórios.

### 1.1 Acesso ao Sistema
- Acesse o sistema por meio de um navegador web compatível (Google Chrome, Mozilla Firefox, etc.).
- Digite suas credenciais de login (e-mail e senha) fornecidas pelo administrador do sistema.
- Clique em “Entrar”.
![image](https://github.com/user-attachments/assets/f76b1ff5-0f69-4ce1-8a59-cbe797953853)

### 1.2 Navegação pelo Dashboard
- Após o login, você será direcionado ao dashboard principal.
- Utilize os filtros disponíveis (projeto e colaborador) para personalizar a visualização dos indicadores.
- Os gráficos são interativos e exibem os principais dados relacionados ao fluxo de trabalho dos projetos.
![image](https://github.com/user-attachments/assets/1db59764-9d8b-4e9b-ba60-6189f6524847)
![image](https://github.com/user-attachments/assets/0947058b-9609-444b-bf05-7a2a91f6b3b4)

### 1.3 Gerenciamento de Usuário
- Navega para a aba de Usuários caso seja ADMIN. 
- Para habilitar e desabilitar o usuários utilize a opção disponível.
- Para resetar a senha do usuário (envio da nova senha por e-mail de forma automática) clique no botão resetar senha.
- Para selecionar o gestor do usuário Operador/Funcionário, utilize o dropdown de Gestores.
- Para atribuir/modificar o tipo de usuário, utilize o dropdown de roles.
![image](https://github.com/user-attachments/assets/7776ba1c-124d-423e-ab6d-2fb5716d56b0)

### 1.3 Execução dos Projetos
Para executar cada módulo do sistema individualmente, acesse os repositórios a seguir:

Módulo | Descrição | Link para o Repositório
-- | -- | --
ETL | Pipeline de extração e carga de dados, responsável pela comunicação com a API do Taiga. | <a href="https://github.com/QuantumBitBR/API_5SEM_ETL.git">GitHub - ETL</a>
Back-end | API RESTful desenvolvida em Spring Boot, responsável pelas regras de negócio e integrações. | <a href="https://github.com/QuantumBitBR/API_5SEM_BACK.git">GitHub - Back-end</a>
Front-end | Aplicação web desenvolvida com Vue.js, responsável pela interface do usuário. |<a href="https://github.com/QuantumBitBR/API_5SEM_FRONT.git">GitHub - Front-end</a> 

## 11. Considerações Finais
O desenvolvimento deste projeto resultou em uma base sólida para o acompanhamento de indicadores de desempenho em ambientes ágeis. A plataforma permite transformar dados brutos, oriundos do Taiga, em informações visuais e analíticas que apoiam a tomada de decisão e promovem uma gestão mais eficiente dos projetos.

Além de contemplar funcionalidades essenciais, como controle de acesso por níveis, visualização de métricas por status, tempo e colaboradores, a solução foi construída com uma arquitetura flexível e escalável, preparada para futuras evoluções. A separação entre frontend, backend e banco de dados facilita a manutenção e testes.

A aplicação web desenvolvida também se destaca por sua interface responsiva, acessível por diferentes dispositivos, e por oferecer uma experiência de uso clara e objetiva, tanto para operadores quanto para gestores e administradores.




