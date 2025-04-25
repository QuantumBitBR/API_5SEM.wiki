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
