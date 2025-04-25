# Rastreabilidade de Requisitos - Stratify  

OBS: documento em desenvolvimento

## 1. Introdução  
Este documento tem como objetivo apresentar a rastreabilidade dos requisitos funcionais e não funcionais do sistema Stratify. O processo de rastreabilidade visa garantir que todos os requisitos levantados durante a fase de levantamento foram devidamente compreendidos, documentados e implementados conforme esperado.  

<!--## 2. Objetivo do Sistema  
O sistema Stratify foi idealizado com o objetivo de oferecer uma plataforma de apoio à gestão de projetos, integrando-se ao Taiga e permitindo a visualização de indicadores essenciais para o acompanhamento do fluxo de trabalho. O sistema conta com níveis de acesso diferenciados (operadores, gestores e administradores) e será acompanhado de uma API para integração com outras ferramentas de gestão.  -->

## 2. Rastreabilidade de Commits e Requisitos  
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

---

## 3. Requisitos e Rastreabilidade (a ser corrigido)

A seguir, são detalhados os requisitos funcionais levantados, incluindo sua rastreabilidade (datas, status, descrição detalhada, critérios de aceitação e ligação com Jira).

### RF01 – Criar um dashboard com indicadores  
- **Data de Levantamento**: 06/03/2025  
- **Status**: Finalizado  
- **Data de Conclusão**: --  
- **Descrição**: Dashboard com indicadores estratégicos (cards por status, colaborador, tempo médio de execução e retrabalhos), com filtros por período (diário, semanal, mensal).  
- **Critérios de Aceitação**:  
  - Exibição visual (gráficos/tabelas).  
  - Filtragem por período.  
- **Jira**: STRAT-01, STRAT-05, STRAT-07  

### RF02 – Quantidade de cards por etiqueta  
- **Data de Levantamento**: 06/03/2025  
- **Status**: Finalizado  
- **Data de Conclusão**: -- 
- **Descrição**: Exibir quantidade de cards agrupados por etiquetas.  
- **Critérios de Aceitação**:  
  - Agrupamento por etiqueta.  
  - Exibição gráfica ou em tabela.  
  - Filtro por período.  
- **Jira**: STRAT-09  

### RF05 – Tempo médio de execução do card  
- **Data de Levantamento**: 06/03/2025  
- **Status**: Finalizado  
- **Data de Conclusão**: --  
- **Descrição**: Calcular e exibir tempo médio (horas/dias) desde criação até finalização do card, com segmentação por projeto/colaborador.  
- **Critérios de Aceitação**:  
  - Cálculo baseado em timestamps.  
  - Gráfico de tendência ou tabela comparativa.  
  - Filtros por projeto, colaborador e período.  
- **Jira**: STRAT-12, PERF-03  

### RF06 – Cards por colaborador  
- **Data de Levantamento**: 06/03/2025  
- **Status**: Planejado  
- **Data de Conclusão**: -- 
- **Descrição**: Mostrar quantidade de cards atribuídos por colaborador, com filtros por projeto/período.  
- **Critérios de Aceitação**:  
  - Exibição em cards ou gráfico de barras.  
  - Dados em tempo real.  
- **Jira**: TEAM-04, MGMT-07  

### RF07 – Retrabalhos  
- **Data de Levantamento**: 06/03/2025  
- **Status**: Pendente  
- **Data de Conclusão**: -- 
- **Descrição**: Identificar cards movidos para etapas anteriores (ex: "Done" → "In Progress") e quantificar retrabalhos por projeto/colaborador.  
- **Critérios de Aceitação**:  
  - Registro de histórico de movimentações.  
  - Gráfico de tendência ou tabela detalhada.  
  - Filtros por período e severidade.  
- **Jira**: QUAL-02, STRAT-08  

### RF08 – Controle de acesso por níveis  
- **Data de Levantamento**: 06/03/2025  
- **Status**: Em desenvolvimento  
- **Data de Conclusão**: 20/04/2025  
- **Descrição**: Três níveis de permissão (Operador, Gestor, Admin) refletidos em todos os dashboards.  
- **Critérios de Aceitação**:  
  - Autenticação obrigatória.  
  - Bloqueio de acesso não autorizado.  
  - Log de acessos sensíveis.  
- **Jira**: SEC-01, ADM-05  

---

### RNF01 – Documentação da API  
- **Data de Levantamento**: 15/03/2025  
- **Status**: Em andamento  
- **Data de Conclusão**: -- 
- **Descrição**: Documentação da API via Swagger/OpenAPI (endpoints, métodos, exemplos).  
- **Critérios de Aceitação**:  
  - Acessível via `/docs`.  
  - Exemplos funcionais para todos os endpoints.  
- **Jira**: DEV-03, INTEG-02  

### RNF02 – Responsividade  
- **Data de Levantamento**: 06/03/2025  
- **Status**: Pendente  
- **Data de Conclusão**: --
- **Descrição**: Interface adaptável a desktop, tablet e smartphone.  
- **Critérios de Aceitação**:  
  - Teste em 3 resoluções (ex: 1920x1080, 1366x768, 360x640).  
  - Navegação funcional em dispositivos touch.  
- **Jira**: UX-04, FRONT-06  

### RNF03 – Manual do Usuário  
- **Data de Levantamento**: 20/03/2025  
- **Status**: Pendente  
- **Data de Conclusão**: --  
- **Descrição**: Manual digital com instruções de uso (acesso, filtros, exportação).  
- **Critérios de Aceitação**:  
  - Passo a passo com imagens e legendas.  
- **Jira**: DOC-01, SUP-03  

### RNF04 – Modelagem do Banco de Dados  
- **Data de Levantamento**: 20/03/2025  
- **Status**: Em análise  
- **Data de Conclusão**: --
- **Descrição**: Modelo relacional otimizado (histórico de movimentações, índices, integridade referencial).  
- **Critérios de Aceitação**:  
  - Diagrama ER revisado e aprovado.  
- **Jira**: DB-02, ARCH-05  