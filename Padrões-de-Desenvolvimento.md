## Padrões de Commit
### Objetivo
Garantir que as mensagens de commit sejam claras, descritivas e sigam um formato consistente, baseado no **Conventional Commits**.

### Exemplo
```bash
SCRUM-123-feat(login): adds authentication with Google
```

### Diretrizes
- Use sempre letras minúsculas.
- Siga o padrão `{numero da task}-{tipo}: {mensagem}`.
- Escrever a mensagem do commit em inglês
- Tipos de commit aceitáveis:
  - `feat`: Nova funcionalidade.
  - `fix`: Correção de bugs.
  - `test`: Alterações em testes.
  - `refactor`: Refatoração de código.
  - `chore`: Alterações em dependências ou configurações.
  - `docs`: Atualizações na documentação.
  - `ci`: Alterações em configurações de CI.
  - `misc`: Outros tipos de alterações.
  - `style`: Alterações referente ao estilo.

### Nomenclatura de Branches
Manter um padrão consistente para a criação de branches.
```bash
SCRUM-XX-description
```

### Pre-Commit

Para garantir que as mensagens de commit estejam no padrão correto, utilizamos a ferramenta [pre-commit](https://pre-commit.com/).

#### Requisitos
Para instalar o pre-commit, é necessário ter instalado em sua máquina:
- Git
- Python
- Pip

#### Instalação

1. Instale o Pre-Commit com Pip
```bash
pip install pre-commit
```

2. Execute o seguinte comando para ativar os hooks definidos no arquivo .pre-commit-config.yaml já presente na raiz do projeto:
```bash
pre-commit install --hook-type commit-msg
```

### Diretrizes
- **Branches Principais**:
  - As branchs principais para o projeto seriam a `main` sendo a principal branch do projeto com o entrega mais atualizada do projeto, e as branches de `sprint`, sendo elas feita uma para cada entrega de sprint e sendo a sprint onde seriam feito os PR novos dentro do processo de desenvolvimento, alguns exemplos de branches de sprint seriam `sprint-01` `sprint-02`
- **Branches de Feature**:
  - Comece com `feat-{numero-da-task}-task-{nome}` (ex: `feat-{numero-da-task}-criar-login`).


---

## Revisão de Código (Code Review)
### Objetivo
Garantir a qualidade do código através de revisões colaborativas e feedback construtivo.

### Exemplo
- **Pull Request**: "Corrige bug de validação de email"
- **Checklist**:
  - [ ] Código funciona conforme o esperado.
  - [ ] Testes foram adicionados ou atualizados.
  - [ ] Documentação foi atualizada.

### Diretrizes
- Crie PRs com descrições claras e detalhadas.
- Revise o código com foco em melhorias e conformidade com padrões.
- Forneça feedback construtivo e objetivo.
- Todo PR deve ser revisado e aprovado por pelo menos um desenvolvedor antes do merge.

---

## Definition of Done (DoD)
### Objetivo
Definir os critérios que devem ser atendidos para considerar uma tarefa concluída.

### Critérios
- ✅ O código foi implementado e revisado por outro desenvolvedor.
- ✅ A funcionalidade foi testada e atende a todos os critérios de aceitação definidos.
- ✅ Testes automatizados (se aplicável) foram criados e passaram com sucesso.
- ✅ A interface foi validada conforme os requisitos de design.
- ✅ A documentação foi atualizada (exemplo: API, manual do usuário, etc.).
- ✅ O código foi integrado ao repositório principal sem conflitos.
- ✅ A funcionalidade foi homologada pelo time ou Product Owner.

---

## Definition of Ready (DoR)
### Objetivo
Definir os critérios que devem ser atendidos para considerar uma tarefa pronta para ser trabalhada.

### Critérios
- ✅ Descrição clara e objetiva.
- ✅ Critérios de aceitação definidos.
- ✅ Dependências identificadas.
- ✅ Priorizada no backlog.
- ✅ Possui requisitos técnicos documentados.

