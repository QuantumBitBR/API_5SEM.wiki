# DevOps - Testes de Integração

## Visão Geral

### Conceito  
O teste de integração é um nível de teste de software que verifica a interação entre diferentes módulos, componentes ou sistemas para garantir que eles funcionem corretamente quando combinados. Ele ocorre após os testes unitários (que avaliam partes individuais do código) e antes dos testes de sistema (que verificam o software como um todo).

### Papéis e Deveres nos Testes de Integração 
- O desenvolvedor da task é responsável por criar os testes de integração.
- Caso o teste quebre durante o CI, o responsável pela correção é o autor do Pull Request (PR).

### Relevância para o Projeto  
- Garante confiança nas alterações de código.
- Funciona como documentação viva da lógica implementada.
- Detecta precocemente erros e regressões.
- Facilita refatorações seguras.
- Reduz falhas em produção.

---

## Implementação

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


<html>
<body>
<!--StartFragment--><html><head></head><body>
Fase | Ação
-- | --
Arrange | Configurar mocks, entradas e expectativas
Act | Executar o método a ser testado
Assert | Verificar se o comportamento esperado ocorreu

</body></html><!--EndFragment-->
</body>
</html>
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
        String destino = "usuario@teste.com";
        String novaSenha = "Senha123@";
        ArgumentCaptor<SimpleMailMessage> captor = ArgumentCaptor.forClass(SimpleMailMessage.class);

        emailService.enviarEmailSenhaResetada(destino, novaSenha);

        verify(mailSender, times(1)).send(captor.capture());
        SimpleMailMessage mensagemEnviada = captor.getValue();

        assertEquals(destino, mensagemEnviada.getTo()[0]);
        assertEquals("Reset de senha - Stratify", mensagemEnviada.getSubject());
        assertTrue(mensagemEnviada.getText().contains(novaSenha));
    }
}


Regras Gerais para Testes de Services
Isolar dependências com @Mock.

Não testar repositórios (JpaRepository) — isso é responsabilidade dos testes de integração.

Nome dos métodos de teste deve ser descritivo e padronizado (português ou inglês):

deveCalcularTempoMedioPorProjeto()

shouldReturnProjectListByUserId()

Evitar chamadas reais a banco de dados ou SMTP — use apenas mocks.


flowchart TD
    A[Início do Teste Unitário] --> B[Arrange: Configurações e Mocks]
    B --> C[Act: Execução do método testado]
    C --> D[Assert: Verificação dos resultados]
    D --> E{Resultado esperado?}
    E -- Sim --> F[Teste passa ✅]
    E -- Não --> G[Teste falha ❌]
    F --> H[Fim do Teste]
    G --> H



Exemplos de Implementação no Projeto
EmailServiceTest

FatoEficienciaUserStoryServiceTest

UsuarioServiceTest

