# Diagramas de Banco de Dados

### Objetivo
Documentar a estrutura dos bancos de dados utilizados no projeto, focando exclusivamente nas tabelas fato e dimensionais do Data Warehouse (DW). Desta forma auxiliando o entendimento dos fatos criados.

<details>
  <summary> <h3> Fato de progresso de user stories </h3> </summary>

  Modelo DER
---

  ![image](https://github.com/user-attachments/assets/35e533d4-3ea6-4962-a274-be3ec41e1c29)

  Tabelas Dimensionais
---
  - **Dim_Tag**: armazena as tags associadas às user stories.
  - **Dim_projeto**: contém os projetos relacionados às user stories.
  - **Dim_status**: registra os diferentes status das user stories.

 <h3>  Tabela Fato</h3>
    - <strong>Fato_Progresso_user_stories</strong>: inclui métricas relacionadas ao progresso das user stories, como:
    - `quantidade_user_stories`

  Relacionamentos
---
  - **Fato_Progresso_user_stories** conecta-se às tabelas dimensionais:
    - **Dim_Tag** através de `id_tag`
    - **Dim_projeto** através de `id_projeto`
    - **Dim_status** através de `id_status`

</details>

---

## O que é um Data Warehouse (DW)?
Um **Data Warehouse** (DW) é um sistema de armazenamento de dados projetado para facilitar a análise e o suporte à decisão. Ele consolida informações de múltiplas fontes, permitindo consultas complexas e geração de relatórios.

### Benefícios
- **Centralização de dados**: Integra dados de diferentes sistemas.
- **Análises avançadas**: Possibilita o cruzamento de informações e geração de insights.
- **Performance otimizada**: Estrutura modelada para consultas rápidas.
- **Tomada de decisão informada**: Base sólida para análises estratégicas.


## Padrões de desenvolvimento
- **Versionamento**: Todo e qualquer tipo de alteração no DataWarehouse deve ser versionado e definir as compatibilidades do front-end, back-end e ETL, criando tags para cada versão.
- **Desenvolvimento**: O planejamento deve ser feito antes de iniciar a Sprint, contudo, caso haja necessidade de alteração durante o processo, a comunicação deve ser clara na equipe e haver o versionamento.
- **Visualização**: A visualização deve ser feita através de scripts SQL e Diagramas de Modelos de Dados. 