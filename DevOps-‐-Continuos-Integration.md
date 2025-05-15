# 1- Definição e objetivo do CI
Entrega Contínua é uma prática em desenvolvimento de softwares que contribui para **identificar erros rapidamente**, desta forma permitindo que problemas sejam corrigido o mais rápido possível. Antes da automatização do processo, algumas **rotinas foram definidas com o time**, como manter uma branch main estável, limitando merges de pull requests apenas com a revisão de algum outro membro do time e também realizar **pulls diários** diminuindo a diferença entre as branchs remotas e as locais.

Neste projeto utilizamos o Github Actions como ferramenta, e para isso foram criados pipelines em arquivos YAML dentro dos repositórios do front-end, back-end e ETL.

# 2- Definição de pipelines
Foram definidos 4 pipelines para serem executados, sendo eles: **Build**, onde o código é complicado, **Unidade**, para execução dos testes unitários, **Integração**, onde são executados os testes de Integração e o **Deploy**, para automatizar o envio do código para produção.






