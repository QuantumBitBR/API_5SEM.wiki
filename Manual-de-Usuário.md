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

## 2. Manual do Usuário
Esta seção tem como objetivo orientar o usuário no acesso e utilização da plataforma, desde o login até a navegação pelos indicadores e exportação de relatórios.

### 1.1 Acesso ao Sistema - (Níveis de acesso: ADMIN, GESTOR, FUNCIONÁRIO)
- Para acessar o sistema, utilize um navegador web (Google Chrome, Mozilla Firefox, etc.).
- Digite suas credenciais de login (e-mail e senha) fornecidas pelo administrador do sistema.
- Clique em “Entrar”.
![image](https://github.com/user-attachments/assets/f76b1ff5-0f69-4ce1-8a59-cbe797953853)

### 1.2 Navegação pelo Dashboard - (Níveis de acesso: ADMIN, GESTOR, FUNCIONÁRIO)
- Após o login, você será direcionado ao dashboard principal.
- Nessa etapa, temos alguns níveis de acesso. Para usuário ADMIN e GESTOR, temos os filtros de Projeto e Usuário, onde traz uma lista suspensa para que o usuário logado trabalhe com os dados de acordo com a necessidade.

![image](https://github.com/user-attachments/assets/100736ab-fc78-4eb6-bfa3-c9a286b0d450)

- Já como usuário FUNCIONÁRIO temos apenas a opção de Projeto e nele possui somente os projetos que ele está participando, caso contrário, aparecerá uma lista suspensa vazia.

![image](https://github.com/user-attachments/assets/5b8dd18c-20c9-4e75-a6e6-5f95b7eff227)


### 1.3 Descrição dos Gráficos

<details>

<summary>Gráfico 01</summary>

> No primeiro gráfico do dashboard, é possível visualizar a quantidade de cards existentes por sprint, dessa forma é possível identificar a evolução do volume de trabalho planejado ao longo do tempo e apoiar a análise da capacidade da equipe

![image](https://github.com/user-attachments/assets/98a98007-698f-4bba-a660-77b4f252e300)

</details>


<details>

<summary>Gráfico 02</summary>

> Para o segundo gráfico temos a quantidade de cards criados e finalizados durante um período de tempo pré-definido. Dessa forma, é possível acompanhar a evolução da criação e finalização dos cards ao longo do tempo.

![image](https://github.com/user-attachments/assets/60202c13-70ce-4419-abd4-11f8b8e9972c)

</details>


<details>

<summary>Gráfico 03</summary>

> Para o terceiro indicador, temos uma tabela onde mostra a quantidade de cards vinculados a cada etiqueta disponível no projeto. Dessa forma, é possível identificar a quantidade de cards associados a cada categoria e facilitar a análise de organização.

![image](https://github.com/user-attachments/assets/547cc1fb-69b2-48bb-af2c-a70e66d753f0)

</details>

<details>

<summary>Gráfico 04</summary>

> Para o quarto indicador, temos um gráfico em formato de pizza onde mostra é possível visualizar o percentual de cards em cada status do sistema para acompanhar o desenvolvimento da equipe e suas etapas.

![image](https://github.com/user-attachments/assets/c2b82afd-6218-49ed-a9ae-cc7f75c4399b)

</details>


<details>

<summary>Gráfico 05</summary>

> Para o quinto e sexto indicador, temos uma tabela onde é possível visualizar por user story o tempo médio gasto por ela até o momento e a quantidade de retrabalho que foi realizado nela.

![image](https://github.com/user-attachments/assets/05b6dfae-85c4-4adc-bca2-8a795a107d22)

</details>

### 1.4 Gerenciamento de Usuário
- Navega para a aba de Usuários caso seja ADMIN. 
- Para habilitar e desabilitar o usuários utilize a opção disponível.

![image](https://github.com/user-attachments/assets/9d458ffb-fb93-492c-a391-b43913dca32e)

- Para resetar a senha do usuário (envio da nova senha por e-mail de forma automática) clique no botão resetar senha.

![image](https://github.com/user-attachments/assets/631b7990-9d96-4b38-9adc-db3dd92ffb0d)

- Para selecionar o gestor do usuário Operador/Funcionário, utilize o dropdown de Gestores.

![image](https://github.com/user-attachments/assets/5c5bf19c-4e0c-4062-80c6-d4cb997384ab)

- Para atribuir/modificar o tipo de usuário, utilize o dropdown de roles.

![image](https://github.com/user-attachments/assets/5268e424-8349-46b2-8553-e8f94314de63)

- Para visualizar o seu perfil, clique em seu nome pela nav-bar. Logo visualizará suas informações, como também poderá resetar sua senha

![image](https://github.com/user-attachments/assets/8c590856-9d67-4fba-a1fd-4a0a359e1b4f)

![image](https://github.com/user-attachments/assets/11ff878c-aecd-4c8e-ab55-65d681f586f3)


### 1.5 Execução dos Projetos
Para executar cada módulo do sistema individualmente, acesse os repositórios a seguir:

Módulo | Descrição | Link para o Repositório
-- | -- | --
ETL | Pipeline de extração e carga de dados, responsável pela comunicação com a API do Taiga. | <a href="https://github.com/QuantumBitBR/API_5SEM_ETL.git">GitHub - ETL</a>
Back-end | API RESTful desenvolvida em Spring Boot, responsável pelas regras de negócio e integrações. | <a href="https://github.com/QuantumBitBR/API_5SEM_BACK.git">GitHub - Back-end</a>
Front-end | Aplicação web desenvolvida com Vue.js, responsável pela interface do usuário. |<a href="https://github.com/QuantumBitBR/API_5SEM_FRONT.git">GitHub - Front-end</a> 
