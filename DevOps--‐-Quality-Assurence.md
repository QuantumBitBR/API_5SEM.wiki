# Papel do QA em DevOps

## 1. Introdução

Este documento descreve o papel do **Quality Assurance (QA)** em um ambiente **DevOps**, destacando suas principais responsabilidades, atividades e ferramentas utilizadas. O objetivo é garantir a **qualidade contínua** dos processos, sistemas e entregas.

---

## 2. Estrutura Geral

### 2.1 Seção: **Resumo do Papel do QA**
**Foco:** Explicar o papel do QA em DevOps e sua relevância para o projeto.

#### Páginas da seção:

1. **Objetivo**
    - **Descrição:** Garantir a qualidade contínua em todas as etapas do ciclo de vida do software.
    - **Relevância:** O QA é essencial para entregar software de alta qualidade de forma ágil e confiável.

2. **Atividades no projeto**
    - **Monitoramento e Feedback Contínuo:** Implementação de ferramentas de monitoramento para identificar falhas em produção e fornecer feedback rápido às equipes, normalmente realizado durante a semana de sprint Review os pontos a serem acertados.
    - **Validação de Infraestrutura como Código (IaC):** Testes de scripts de provisionamento e configuração de infraestrutura, assegurando segurança, escalabilidade e resiliência.
    - **Garantia de Qualidade no Pipeline:** Validação dos processos de integração e entrega contínua (CI/CD), identificando gargalos e propondo melhorias.
    - **Segurança e Conformidade:** Execução de testes de segurança automatizados e garantia de conformidade com normas e regulamentações.

---

### 2.2 Seção: **Ferramentas Comuns**
**Foco:** Tecnologias utilizadas pelo QA no projeto Statify.

#### Páginas da seção:

1. **CI**
    - Utilizamos o SonarQube para apoiar nossos processos de integração contínua.

2. **Testes**
    - Utilizamos o JUnit para a realização de testes unitários e o Postman para testes de integração, validando endpoints de maneira eficiente.

3. **Monitoramento**
    - Utilizamos um dashboard de BI integrada ao sistema de tasks Jira, utilizando a ferramenta Zoho Analytics para consolidar dados de monitoramento, este monitoramento deve ocorrer diariamente, pontuando os tópicos que forem distoantes da qualidade desejada, onde deverá ser realizado uma reunião semanal com equipe trazendo os dados e criando um plano de ação para resolução.

---

### 2.3 Seção: **Justificativas**

#### CI
A escolha do SonarQube como ferramenta de integração contínua se deve à sua capacidade de realizar análises estáticas de código, identificando vulnerabilidades, bugs e problemas de qualidade. Isso garante que o código entregue esteja alinhado com os padrões de qualidade e segurança exigidos pelo projeto.

#### Testes
O uso do JUnit para testes unitários é justificado por sua ampla adoção no mercado, facilidade de integração com pipelines de CI/CD e suporte a diversas funcionalidades, como mocks e asserts.  
O Postman é utilizado para testes de integração devido à sua interface amigável, suporte a automação e capacidade de validar endpoints de forma eficiente.

#### Monitoramento
A integração de uma planilha de BI com o Jira permite consolidar dados de monitoramento e tarefas em um único local, facilitando a análise de métricas e a tomada de decisões. Essa abordagem garante maior visibilidade sobre o desempenho do sistema e o progresso das atividades.

---

Com base nas atividades, ferramentas e justificativas apresentadas, fica claro que o QA em DevOps desempenha um papel estratégico, garantindo que as entregas sejam realizadas com qualidade, segurança e alinhadas às melhores práticas do mercado.
