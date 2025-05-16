# 1. Definição e objetivo do CI

Entrega Contínua (Continuous Integration - CI) é uma prática de desenvolvimento de software que visa identificar e corrigir erros de forma rápida e contínua. Ela permite que problemas sejam detectados nas fases iniciais do desenvolvimento, reduzindo o tempo e o custo de correção.

Antes da automação do processo, algumas rotinas foram definidas em conjunto com o time, como:

- Manter a branch `main estável`;
- Permitir merge de `pull requests apenas após revisão` de outro membro do time;
- Realizar `pulls diários` para minimizar divergências entre branches remotas e locais.


# 2. Definição dos pipelines

Neste projeto, utilizamos o GitHub Actions como ferramenta de integração contínua. Para a configuração da automatização do CI foram criados arquivos YAML dentro do diretório `Workflows` na pasta `.github`. Neste arquivo foram definidos quatro pipelines principais, cada um com um propósito específico:

- Build – Responsável por compilar o código.

- Unidade – Executa os testes unitários.

- Integração – Executa os testes de integração.

- Deploy – Automatiza o envio do código para o ambiente de produção.

# 3. Regras dos workflows

Os workflows foram configurados para seguir as seguintes regras:

- Os jobs de testes (unitários e de integração) são executados em:

  - Push para qualquer branch;

  - Pull Requests direcionados para as branches main e sprint-atual.

- O job de Build é executado em:

  - Push e Pull Request para todas as branches.

- O job de Deploy é executado apenas em:

  - Pull Requests direcionados para a branch main, garantindo que todos os testes tenham sido aprovados antes da publicação.

# 4. Contribuições

Para criação de novos Workflows ou manutenção dos atuais deve-se avaliar 