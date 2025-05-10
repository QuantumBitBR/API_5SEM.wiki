#  Padrão de Documentação - Equipe QuantumBitBR

## Introdução

Este documento define o **padrão de documentação** utilizado pela **Equipe QuantumBitBR** no **GitHub Wiki**, com o objetivo de garantir **consistência**, **clareza** e **facilidade de manutenção**.

A documentação do projeto será feita no **GitWiki** descrevendo todo o processo do produto, divido em paginas dentro da **GitWiki**. Cada página do Wiki será focada em um tópico específico, conforme descrito nas próximas seções do documento.

A documentação abrange todo o ciclo do projeto: o que será feito, como será feito, quais tecnologias e processos serão utilizados. 

---

## Estrutura Geral

### 1ºSeção: **DevOps**
**Foco:** Processos, ferramentas e decisões técnicas.

Esta seção será dedicada à documentação relacionada à implementação de práticas DevOps pela equipe, cada membro dentro da equipe QuantumBitBr tem sua responsabilidade no DevOps e terá uma pagina dedicada para sua parte da implementação mostrando como será feito esse processo dentro da equipe.

####  Divisão da Pagina:

1. **Visão Geral**
   - **Objetivo:** Explicar o conceito da prática de DevOps e quais seriam as qualidade e importâncias da implementação desse processo dentro da equipe (ex: CI/CD, IaC, Testes Automatizados).

   - **Relevância para o projeto:** Descrever a importância e impacto da prática no contexto do projeto, como quais foram os pros e contras da implementação dentro da equipe, também descrever quais foram as dificuldades e problemas, caso houver, dentro do processo.

2. **Implementação**
   - **O que foi feito:** Explicação de como foi feito a implementação dentro do grupo junto de uma explicação básica e breve de como é a implementação técnica dentro do processo da equipe(ex: arquivos `.yml`, scripts Terraform).

   - **Desafios e soluções:** Problemas enfrentados e como foram resolvidos. 
 
     *Exemplo:*  
     > A configuração inicial do GitHub Actions falhava devido a permissões inadequadas no IAM da AWS. Ajustamos as permissões e adicionamos um role com escopo reduzido.

3. **Justificativas**
   - **Tecnologias Escolhidas:** Comparativo breve entre tecnologias alternativas, quais as diferenças entre elas.  

     *Exemplo:*  
     > GitHub Actions foi preferido ao Jenkins por sua integração nativa com o GitHub e menor overhead de manutenção.
   - **Decisões de Arquitetura:** Justificativas técnicas das escolhas feitas.  
     *Exemplo:*  
     > Optamos por containers Docker para uniformizar ambientes de desenvolvimento e produção.

---

### 2ºSeção: **Produto & Desenvolvimento**
**Foco:** Regras do time e detalhes técnicos do produto.

####  Páginas da seção:

1. **Regras de Desenvolvimento**
   - **Padrões de Código:** Convenções adotadas (ex: padrão de commits, nomenclaturas).
   - **Fluxo de Branches:** Diagrama do fluxo de trabalho com **Mermaid**.
     ```mermaid
     graph TD
         Dev -->|merge| Main
         Feature --> Dev
         Hotfix --> Main
     ```

2. **Solução do Produto**
   - **Visão geral do problema e solução encontrada.**  

     - **Contexto do Problema:** Descreva em 2-3 linhas o cenário onde o problema ocorre e quem é afetado.
     - **Problema:** Especifique de forma clara qual é o desafio enfrentado ou a falha existente.
     - **Objetivo da Solução:** Explique o que a equipe pretende resolver com o projeto.
     - **Solução Proposta:** Resuma como a solução foi implementada (tecnologias, arquitetura, diferencial).
     - **Benefícios Esperados:** Liste rapidamente os impactos positivos da solução (ex: mais desempenho, menos falhas).

---

### 3ºSeção: **Progressão das Entregas por Sprint**
**Foco:** Acompanhamento do desenvolvimento por ciclo de sprint.

####  Formato das páginas por Sprint:

- **Entregas**
  - Resumo da sprint.
  - Lista de User Stories entregues.  
    *Exemplo:*  
    > US-01: Configuração do CI  
    > US-02: Deploy automatizado com GitHub Actions

- **Resultados**
  - Imagens ou GIFs das funcionalidades implementadas.  
    *Exemplo:*  
    > Tela inicial do dashboard do sistema.

- **Burndown Chart**
  - Imagem do gráfico (Jira/Excel).
  - Análise da sprint.  
    *Exemplo:*  
    > Subestimamos a complexidade da US-03, causando atraso no planejamento.

---

