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
