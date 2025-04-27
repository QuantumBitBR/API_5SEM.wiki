# 📚 DevOps - Testes Automatizados: Testes Unitários para Services

## 🖎 Visão Geral

### Conceito
Testes unitários garantem a validação isolada e segura da lógica de negócio das classes de Service, utilizando práticas modernas de desenvolvimento orientado a testes (TDD/BDD).  
Cada método de negócio relevante deve possuir cobertura adequada.

### Relevância para o projeto
- Confiança nas alterações de código.
- Documentação viva da lógica implementada.
- Detecção precoce de erros e regressões.
- Facilidade para refatorações seguras.
- Redução de falhas em produção.

---

## 🛠️ Implementação

### Stack de Testes Utilizada
- **JUnit 5** (`@Test`, `@BeforeEach`)
- **Mockito** (`@Mock`, `@InjectMocks`, `when`, `verify`)
- **AssertJ** ou asserções padrão do JUnit
- **Spring Boot Starter Test** como dependência principal

### Dependências no `pom.xml`
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <scope>test</scope>
</dependency>
```

---

### Estrutura de um Teste Unitário

| Fase    | O que fazer                                               |
|---------|------------------------------------------------------------|
| Arrange | Configurar mocks, entradas e expectativas                  |
| Act     | Executar o método a ser testado                             |
| Assert  | Verificar se o comportamento esperado ocorreu              |

---

### Exemplo Prático
Testando o método `enviarEmailSenhaResetada` da classe `EmailService`:

```java
package com.quantum.stratify.services;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;
import org.springframework.mail.SimpleMailMessage;
import org.springframework.mail.javamail.JavaMailSender;

import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

class EmailServiceTest {

    private JavaMailSender mailSender;
    private EmailService emailService;

    @BeforeEach
    void setUp() {
        mailSender = mock(JavaMailSender.class);
        emailService = new EmailService(mailSender);
    }

    @Test
    void deveEnviarEmailDeResetDeSenhaComSucesso() {
        // Arrange
        String destino = "usuario@teste.com";
        String novaSenha = "Senha123@";
        ArgumentCaptor<SimpleMailMessage> captor = ArgumentCaptor.forClass(SimpleMailMessage.class);

        // Act
        emailService.enviarEmailSenhaResetada(destino, novaSenha);

        // Assert
        verify(mailSender, times(1)).send(captor.capture());
        SimpleMailMessage mensagemEnviada = captor.getValue();

        assertEquals(destino, mensagemEnviada.getTo()[0]);
        assertEquals("Reset de senha - Stratify", mensagemEnviada.getSubject());
        assertTrue(mensagemEnviada.getText().contains(novaSenha));
    }
}
```

---

### Regras Gerais para Testes de Services
- Isolar dependências usando `@Mock`.
- Não testar repositórios (`JpaRepository`) — responsabilidade dos testes de integração.
- Nome dos métodos de teste deve ser descritivo (em português ou inglês padronizado):
  - `deveCalcularTempoMedioPorProjeto()`
  - `shouldReturnProjectListByUserId()`
- Cobrir **fluxos positivos** (sucesso) e **fluxos negativos** (exceções).
- Evitar chamadas reais a banco de dados ou SMTP — apenas mocks.

---

### Checklist de Qualidade para Testes Unitários
- [x] Service testado isoladamente
- [x] Mocks utilizados corretamente
- [x] Verificações (`verify`) aplicadas
- [x] Todos os fluxos de regras de negócio cobertos
- [x] Nome dos métodos de teste descritivo
- [x] Código de teste limpo e organizado

---

### Boas Práticas Adicionais
- Usar `@ExtendWith(MockitoExtension.class)` para simplificar mocks (opcional).
- Utilizar `@DisplayName` para documentar melhor os testes.
- Priorizar testes de **comportamento** além de apenas **estado**.

---

## 🎨 Diagrama de Fluxo de um Teste Unitário

```mermaid
flowchart TD
    A[Início do Teste Unitário] --> B[Arrange: Configurações e Mocks]
    B --> C[Act: Execução do método testado]
    C --> D[Assert: Verificação dos resultados]
    D --> E{Resultado esperado?}
    E -- Sim --> F[Teste passa ✅]
    E -- Não --> G[Teste falha ❌]
    F --> H[Fim do Teste]
    G --> H
```

---

## 💬 Exemplos de Implementação no Projeto
- `EmailServiceTest`
- `FatoEficienciaUserStoryServiceTest`
- `UsuarioServiceTest`

---

## 🚀 Benefícios para o Projeto
- Maior confiança em releases.
- Documentação viva da lógica implementada.
- Facilidade na manutenção e expansão do código.
- Redução de falhas em produção.

---

## 📢 Observação Importante
Para regras de negócio mais complexas, crie **um teste para cada cenário relevante**, assegurando cobertura ampla dos comportamentos possíveis.

---

## 💬 Em caso de dúvidas
- Consulte exemplos de testes no repositório.
- Fale com o time de arquitetura.

---

👉 Documento adaptado conforme o padrão oficial de documentação da Equipe QuantumBitBR.
