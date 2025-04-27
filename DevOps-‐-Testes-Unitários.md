📚 DevOps - Testes Automatizados: Testes Unitários para Services
🔎 Visão Geral
Conceito
Testes unitários garantem a validação isolada e segura da lógica de negócio das classes de Service, utilizando práticas modernas de desenvolvimento orientado a testes (TDD/BDD).
Cada método de negócio relevante deve possuir cobertura adequada.

Relevância para o projeto
Confiança nas alterações de código.

Documentação viva da lógica implementada.

Detecção precoce de erros e regressões.

Facilidade para refatorações seguras.

Redução de falhas em produção.

🛠️ Implementação
Stack de Testes Utilizada
JUnit 5 (@Test, @BeforeEach)

Mockito (@Mock, @InjectMocks, when, verify)

AssertJ ou asserções padrão do JUnit

Spring Boot Starter Test como dependência principal

Dependências no pom.xml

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
<!--StartFragment--><h3 data-start="1334" data-end="1368" class="">Estrutura de um Teste Unitário</h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
Fase | O que fazer
-- | --
Arrange | Configurar mocks, entradas e expectativas
Act | Executar o método a ser testado
Assert | Verificar se o comportamento esperado ocorreu

</div></div>
<hr data-start="1735" data-end="1738" class="">
<h3 data-start="1740" data-end="1759" class="">Exemplo Prático</h3>
<p data-start="1760" data-end="1830" class="">Testando o método <code data-start="1778" data-end="1804">enviarEmailSenhaResetada</code> da classe <code data-start="1815" data-end="1829">EmailService</code>:</p><!--EndFragment-->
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
