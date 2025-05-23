<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DevOps - Testes Unitários</h1>
<h2>Visão Geral</h2>
<h3>Conceito</h3>
<p>Testes unitários garantem a validação isolada e segura da lógica de negócio das classes de Service, utilizando práticas modernas de desenvolvimento orientado a testes (TDD/BDD).<br>
Cada método de negócio relevante deve possuir cobertura adequada.</p>
<h3>Relevância para o projeto</h3>
<ul>
<li>
<p>Confiança nas alterações de código.</p>
</li>
<li>
<p>Documentação viva da lógica implementada.</p>
</li>
<li>
<p>Detecção precoce de erros e regressões.</p>
</li>
<li>
<p>Facilidade para refatorações seguras.</p>
</li>
<li>
<p>Redução de falhas em produção.</p>
</li>
</ul>
<hr>
<h2>Implementação</h2>
<h3>Stack de Testes Utilizada</h3>
<ul>
<li>
<p><strong>JUnit 5</strong> (<code inline="">@Test</code>, <code inline="">@BeforeEach</code>)</p>
</li>
<li>
<p><strong>Mockito</strong> (<code inline="">@Mock</code>, <code inline="">@InjectMocks</code>, <code inline="">when</code>, <code inline="">verify</code>)</p>
</li>
<li>
<p><strong>AssertJ</strong> ou asserções padrão do JUnit</p>
</li>
<li>
<p><strong>Spring Boot Starter Test</strong> como dependência principal</p>
</li>
</ul>
<h3>Dependências no <code inline="">pom.xml</code></h3>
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
<h3>Estrutura de um Teste Unitário</h3>

Fase | O que fazer
-- | --
Arrange | Configurar mocks, entradas e expectativas
Act | Executar o método a ser testado
Assert | Verificar se o comportamento esperado ocorreu


<hr>
<h3>Exemplo Prático</h3>
<p>Testando o método <code inline="">enviarEmailSenhaResetada</code> da classe <code inline="">EmailService</code>:</p>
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
<h3>Regras Gerais para Testes de Services</h3>
<ul>
<li>
<p>Isolar dependências usando <code inline="">@Mock</code>.</p>
</li>
<li>
<p>Não testar repositórios (<code inline="">JpaRepository</code>) — responsabilidade dos testes de integração.</p>
</li>
<li>
<p>Nome dos métodos de teste deve ser descritivo (em português ou inglês padronizado):</p>
<ul>
<li>
<p><code inline="">deveCalcularTempoMedioPorProjeto()</code></p>
</li>
<li>
<p><code inline="">shouldReturnProjectListByUserId()</code></p>
</li>
</ul>
</li>
<li>
<p>Cobrir <strong>fluxos positivos</strong> (sucesso) e <strong>fluxos negativos</strong> (exceções).</p>
</li>
<li>
<p>Evitar chamadas reais a banco de dados ou SMTP — apenas mocks.</p>
</li>
</ul>
<hr>
<h3>Checklist de Qualidade para Testes Unitários</h3>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Service testado isoladamente</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Mocks utilizados corretamente</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Nome dos métodos de teste descritivo</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Código de teste limpo e organizado</p>
</li>
</ul>
<hr>
<h2>Diagrama de Fluxo de um Teste Unitário</h2>
<pre><code class="language-mermaid">flowchart TD
    A[Início do Teste Unitário] --&gt; B[Arrange: Configurações e Mocks]
    B --&gt; C[Act: Execução do método testado]
    C --&gt; D[Assert: Verificação dos resultados]
    D --&gt; E{Resultado esperado?}
    E -- Sim --&gt; F[Teste passa ✅]
    E -- Não --&gt; G[Teste falha ❌]
    F --&gt; H[Fim do Teste]
    G --&gt; H
</code></pre>
<hr>
<h2>Exemplos de Implementação no Projeto</h2>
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
<hr>
<h2>Benefícios para o Projeto</h2>
<ul>
<li>
<p>Maior confiança em releases.</p>
</li>
<li>
<p>Documentação viva da lógica implementada.</p>
</li>
<li>
<p>Facilidade na manutenção e expansão do código.</p>
</li>
<li>
<p>Redução de falhas em produção.</p>
</li>
</ul>
<hr>
<h2>Observação Importante</h2>
<p>Para regras de negócio mais complexas, crie <strong>um teste para cada cenário relevante</strong>, assegurando cobertura ampla dos comportamentos possíveis. Caso exija dúvidas sobre a criação de cenários relavantes, consultar o PO.</p>
<hr>
<h2>Testes Unitários no Frontend (Vue)</h2>
<h3>🌟 Objetivo</h3>
<p>Testar <strong>unidades de código do frontend</strong> responsáveis por enviar dados ao backend, garantindo que:</p>
<ul>
<li>
<p>Os endpoints corretos sejam chamados</p>
</li>
<li>
<p>Os parâmetros estejam completos e com formato adequado</p>
</li>
<li>
<p>A lógica de envio seja validada isoladamente, <strong>sem dependência do backend</strong></p>
</li>
</ul>
<hr>
<h3>🛠️ Stack de Testes Utilizada</h3>
<ul>
<li>
<p><strong>Vitest</strong> – Framework de testes unitários</p>
</li>
<li>
<p><strong>Vue Test Utils</strong> – Montagem de componentes Vue <em>(opcional)</em></p>
</li>
<li>
<p><strong>vi.mock()</strong> – Mock de dependências como Axios</p>
</li>
<li>
<p><strong>Axios</strong> – Usado via <code inline="">apiConfig.ts</code> nos serviços</p>
</li>
</ul>
<hr>
<h3>📁 Estrutura Esperada</h3>
<pre><code>src/
├── services/
│   └── exportService.ts
tests/
└── services/
    └── exportService.spec.ts
</code></pre>
<hr>
<h3>🔪 Exemplo Prático: Teste de envio de exportação</h3>
<pre><code class="language-ts">import { exportCsvData } from '@/services/exportService'
import { api } from '@/services/apiConfig'

vi.mock('@/services/apiConfig', () =&gt; ({
  api: {
    get: vi.fn()
  }
}))

describe('exportService', () =&gt; {
  it('envia os parâmetros corretos na exportação de CSV', async () =&gt; {
    await exportCsvData('status', 1, 42)

    expect(api.get).toHaveBeenCalledWith('/exportar-csv', {
      params: {
        exportType: 'status',
        projetoId: 1,
        usuarioId: 42
      }
    })
  })
})
</code></pre>
<hr>
<h3>📌 Regras Gerais para Testes de Envio de Dados</h3>
<ul>
<li>
<p>✅ Mockar <code inline="">api.get</code>, <code inline="">api.post</code>, etc.</p>
</li>
<li>
<p>✅ Validar os parâmetros da requisição (query ou body)</p>
</li>
<li>
<p>✅ Focar somente na unidade de envio (sem backend real ou renderização)</p>
</li>
<li>
<p>✅ Garantir que o frontend construa corretamente a requisição</p>
</li>
</ul>
<hr>
<h3>✅ Checklist de Qualidade</h3>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Serviço testado de forma isolada</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Endpoint e parâmetros validados</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Uso de <code inline="">vi.mock()</code> para simular Axios</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Código de teste limpo, descritivo e direto</p>
</li>
</ul>
<hr>
<h2>Em caso de dúvidas</h2>
<ul>
<li>
<p>Consulte exemplos de testes no repositório.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>


