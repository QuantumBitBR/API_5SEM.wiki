## Objetivo
Documentar a estrutura dos bancos de dados utilizados no projeto, focando exclusivamente nas tabelas fato e dimensionais do Data Warehouse (DW). Desta forma auxiliando o entendimento dos fatos criados. Versionamento e compatibilidade serão listados.

## Padrões de desenvolvimento
- **Versionamento**: Todo e qualquer tipo de alteração no DataWarehouse deve ser versionado e definir as compatibilidades do front-end, back-end e ETL, criando tags para cada versão.
- **Desenvolvimento**: O planejamento deve ser feito antes de iniciar a Sprint, contudo, caso haja necessidade de alteração durante o processo, a comunicação deve ser clara na equipe e haver o versionamento.
- **Visualização**: A visualização deve ser feita através de scripts SQL e Diagramas de Modelos de Dados. 
- **Ferramentas**: Sprint 1 (manual)

### Versão V1.0
Data do deploy: 30/03/2025
* <a href="https://github.com/QuantumBitBR/API_5SEM/blob/main/docs/data_warehouse/diagramas/V1.0.png">Diagrama Estrela</a>
* <a href="https://github.com/QuantumBitBR/API_5SEM/blob/main/docs/data_warehouse/scripts/V1.0.sql">Script SQL</a>
* <a href="https://github.com/QuantumBitBR/API_5SEM_FRONT/releases/tag/V1.0">Front-end</a>
* <a href="https://github.com/QuantumBitBR/API_5SEM_BACK/releases/tag/V1.0">Back-end</a>
* <a href="https://github.com/QuantumBitBR/API_5SEM_ETL/releases/tag/V1.0">ETL</a>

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
