<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📚 Guia de Testes Unitários para Services</h1>
<h2>🌟 Objetivo</h2>
<p>Este guia padroniza a criação de <strong>testes unitários</strong> para as classes de <strong>Service</strong> deste projeto, garantindo que a <strong>lógica de negócio</strong> seja validada de forma isolada, clara e segura.</p>
<p>Todos os novos services e mudanças em regras de negócio devem vir acompanhados dos seus respectivos testes unitários.</p>
<hr>
<h2>🛠️ Stack de Testes</h2>
<ul>
<li>
<p><strong>JUnit 5</strong> (<code inline="">@Test</code>, <code inline="">@BeforeEach</code>)</p>
</li>
<li>
<p><strong>Mockito</strong> (<code inline="">@Mock</code>, <code inline="">@InjectMocks</code>, <code inline="">when</code>, <code inline="">verify</code>)</p>
</li>
<li>
<p><strong>AssertJ</strong> ou <code inline="">Assertions</code> padrão do JUnit</p>
</li>
<li>
<p><strong>Spring Boot Starter Test</strong> (dependência principal)</p>
</li>
</ul>
<h3>📦 Dependência obrigatória no <code inline="">pom.xml</code></h3>
<pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
    &lt;artifactId&gt;spring-boot-starter-test&lt;/artifactId&gt;
    &lt;scope&gt;test&lt;/scope&gt;
&lt;/dependency&gt;

&lt;dependency&gt;
    &lt;groupId&gt;org.mockito&lt;/groupId&gt;
    &lt;artifactId&gt;mockito-core&lt;/artifactId&gt;
    &lt;scope&gt;test&lt;/scope&gt;
&lt;/dependency&gt;
</code></pre>
<hr>
<h2>🧱 Estrutura de um Teste Unitário</h2>
<p>Cada teste deve seguir a estrutura padrão:</p>

Fase | O que fazer
-- | --
Arrange | Configurar os mocks, entradas e expectativas
Act | Executar o método a ser testado
Assert | Verificar se o comportamento esperado ocorreu


<hr>
<h2>✍️ Exemplo prático (baseado no projeto)</h2>
<p>Testando o método <code inline="">enviarEmailSenhaResetada</code> de <code inline="">EmailService</code>:</p>
<pre><code class="language-java">package com.quantum.stratify.services;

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
        ArgumentCaptor&lt;SimpleMailMessage&gt; captor = ArgumentCaptor.forClass(SimpleMailMessage.class);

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
</code></pre>
<hr>
<h2>🔥 Regras Gerais para Testes de Services</h2>
<ul>
<li>
<p><strong>Isolar dependências</strong> com <strong>mocks</strong> (<code inline="">@Mock</code>) para repositórios, serviços auxiliares, etc.</p>
</li>
<li>
<p><strong>Não</strong> testar repositórios (<code inline="">JpaRepository</code>) — eles são responsabilidade dos testes de integração.</p>
</li>
<li>
<p><strong>Nome dos métodos de teste</strong> deve ser descritivo, preferencialmente em português ou inglês padronizado:</p>
<ul>
<li>
<p>Exemplo: <code inline="">deveCalcularTempoMedioPorProjeto()</code></p>
</li>
<li>
<p>Exemplo: <code inline="">shouldReturnProjectListByUserId()</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Cobrir fluxos positivos</strong> e <strong>fluxos negativos</strong>:</p>
<ul>
<li>
<p>Quando retorna corretamente</p>
</li>
<li>
<p>Quando lança exceção (<code inline="">assertThrows</code>)</p>
</li>
</ul>
</li>
<li>
<p><strong>Evitar chamadas reais a banco de dados ou SMTP</strong> (apenas mocks)</p>
</li>
</ul>
<hr>
<h2>📋 Checklist para Testes de Services</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Service testado isoladamente</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Mocks usados corretamente</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Verificações (<code inline="">verify</code>) para validar interações</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Todos os fluxos de regras de negócio testados</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Nome dos métodos de teste descritivo</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Código limpo e organizado</p>
</li>
</ul>
<hr>
<h2>🚀 Boas práticas adicionais</h2>
<ul>
<li>
<p>Use <code inline="">@ExtendWith(MockitoExtension.class)</code> se preferir, para simplificar a criação de mocks.</p>
</li>
<li>
<p>Utilize <code inline="">@DisplayName</code> para documentar melhor os testes.</p>
</li>
<li>
<p>Prefira testar <strong>comportamento</strong> (chamadas, interações) além de apenas <strong>estado</strong> (valores retornados).</p>
</li>
</ul>
<hr>
<h1>📈 Benefícios para o projeto</h1>
<ul>
<li>
<p>Maior <strong>confiança</strong> nas mudanças de código.</p>
</li>
<li>
<p><strong>Documentação viva</strong> da lógica de negócio.</p>
</li>
<li>
<p>Facilita <strong>refatoração segura</strong>.</p>
</li>
<li>
<p>Reduz problemas em produção.</p>
</li>
</ul>
<hr>
<h1>📌 Observação</h1>
<p>Para regras de negócio mais complexas, crie um teste para <strong>cada cenário importante</strong> — mesmo que o método tenha múltiplas variações de comportamento.</p>
<hr>
<h1>📢 Em caso de dúvida:</h1>
<p>Procure exemplos de testes nos arquivos:</p>
<ul>
<li>
<p><code inline="">EmailServiceTest</code></p>
</li>
<li>
<p><code inline="">FatoEficienciaUserStoryServiceTest</code></p>
</li>
<li>
<p><code inline="">UsuarioServiceTest</code></p>
</li>
</ul>
<p>Ou fale com o time de arquitetura.</p>
<hr>
<h1>🚀 Let's keep our code clean, reliable, and professional!</h1>
<h1>💬 Qualquer dúvida, pergunte no canal #devs!</h1></body></html><!--EndFragment-->
</body>
</html>