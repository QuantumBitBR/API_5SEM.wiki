
# Regras de Desenvolvimento

## Padrões de Commit
### Objetivo
Garantir que as mensagens de commit sejam claras, descritivas e sigam um formato consistente, baseado no **Conventional Commits**.

### Exemplo
```bash
feat(login): adiciona autenticação com Google
```

### Diretrizes
- Use sempre letras minúsculas.
- Siga o padrão `{tipo}: {mensagem}`.
- Tipos de commit aceitáveis:
  - `feat`: Nova funcionalidade.
  - `fix`: Correção de bugs.
  - `test`: Alterações em testes.
  - `refactor`: Refatoração de código.
  - `chore`: Alterações em dependências ou configurações.
  - `docs`: Atualizações na documentação.
  - `ci`: Alterações em configurações de CI.
  - `misc`: Outros tipos de alterações.

### Nomenclatura de Branches
Manter um padrão consistente para a criação de branches.

### Diretrizes
- **Branches de Feature**:
  - Comece com `feat-task{numero-da-task}` (ex: `feat-task123-criar-login`).
- **Branches de Hotfix**:
  - Comece com `hotfix-` seguido de `main`, `dev` ou `feat-task{numero-da-task}` (ex: `hotfix-dev-ajustar-estilo`).
- Use letras minúsculas e traços (`-`) para espaços.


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

## Versionamento
### Objetivo
Gerenciar mudanças no código de forma organizada e controlada, seguindo o padrão **GitFlow**.

### Exemplo
- **Branches**:
  - `feature-login` para novas funcionalidades.
  - `hotfix-login-bug` para correções críticas.

### Diretrizes
- **Branches Permanentes**:
  - `main`: Branch principal, pronta para produção.
  - `dev`: Branch de desenvolvimento, usada para integração de features.
- **Branches Temporárias**:
  - `hotfix`: Para correções de bugs críticos.
  - `feature`: Para desenvolvimento de novas funcionalidades.
- Use tags para marcar versões no `main` (ex: `v1.0.0`).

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

---

# Instalação
Para instalar o projeto, execute:
bash
pip install -r requirements.txt
```

### Diretrizes
- Mantenha READMEs e guias de contribuição atualizados.
- Documente APIs, funções complexas e decisões de design.
- Use commits do tipo docs para atualizações na documentação.

---
