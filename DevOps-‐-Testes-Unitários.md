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
<ul>
<li></li>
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
<p>Para regras de negócio mais complexas, crie <strong>um teste para cada cenário relevante</strong>, assegurando cobertura ampla dos comportamentos possíveis. Caso exija dúvidas sobre a criação de cenários relevantes, consultar o PO.</p>
<hr>
<h1>Testes Unitários no Frontend com Vitest</h1>
<h2>🔍 Por que executar esses testes?</h2>
<ul>
<li>
<p>As requisições aos serviços de backend sejam chamadas corretamente</p>
</li>
<li>
<p>Os parâmetros enviados estão completos e no formato esperado</p>
</li>
<li>
<p>A lógica de cada serviço esteja funcionando de forma isolada e previsível</p>
</li>
<li>
<p>Refatorar com segurança, sem medo de quebrar a integração frontend-backend</p>
</li>
</ul>
<h2>🛠️ Tecnologias Utilizadas</h2>
<ul>
<li>
<p>Vitest</p>
</li>
<li>
<p>vi.mock()</p>
</li>
</ul>
<h2>📁 Estrutura de Pastas Recomendadas</h2>
<pre><code>src/
├── services/
│   ├── AverageTimeService.ts
│   └── StatusService.ts

tests/
└── services/
    ├── AverageTimeService.spec.ts
    └── StatusService.spec.ts
</code></pre>
<h2>🔪 Exemplos de Testes com Vitest</h2>
<h3><code inline="">AverageTimeService.spec.ts</code></h3>
<pre><code class="language-ts">import { describe, it, expect, vi, beforeEach } from 'vitest'
import AverageTimeService from '@/services/AverageTimeService'
import { api } from '@/services/apiConfig'

vi.mock('@/services/apiConfig', () =&gt; ({
  api: { get: vi.fn() }
}))

describe('AverageTimeService', () =&gt; {
  beforeEach(() =&gt; { vi.clearAllMocks() })

  it('deve buscar tempo médio com os parâmetros corretos', async () =&gt; {
    (api.get as any).mockResolvedValue({ data: { tempoMedio: 4.5 } })

    const result = await AverageTimeService.getAverageTime(1, 2)

    expect(api.get).toHaveBeenCalledWith('/fatoeficiencia/tempo-medio', {
      params: { projetoId: 1, usuarioId: 2 }
    })
    expect(result.tempoMedio).toBe(4.5)
  })
})
</code></pre>
<h3><code inline="">StatusService.spec.ts</code></h3>
<pre><code class="language-ts">import { describe, it, expect, vi, beforeEach } from 'vitest'
import StatusService from '@/services/StatusService'
import { api } from '@/services/apiConfig'

vi.mock('@/services/apiConfig', () =&gt; ({
  api: { get: vi.fn() }
}))

describe('StatusService', () =&gt; {
  beforeEach(() =&gt; { vi.clearAllMocks() })

  it('deve buscar percentual por status com projeto e usuário', async () =&gt; {
    const mockData = [{ nomeStatus: 'Em Andamento', percentual: 70 }]
    ;(api.get as any).mockResolvedValue({ data: mockData })

    const result = await StatusService.quantityPerStatus(10, 20)

    expect(api.get).toHaveBeenCalledWith('/userStory/percentual-por-status', {
      params: { projetoId: 10, usuarioId: 20 }
    })
    expect(result).toEqual(mockData)
  })
})
</code></pre>
<h2>⚖️ Como configurar o projeto para usar o Vitest</h2>
<h3>1. Instale as dependências:</h3>
<pre><code class="language-bash">npm install -D vitest @vitest/ui
</code></pre>
<h3>2. Configure o <code inline="">vite.config.ts</code>:</h3>
<pre><code class="language-ts">import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  test: {
    globals: true,
    environment: 'jsdom',
    coverage: {
      reporter: ['text', 'json', 'html']
    }
  }
})
</code></pre>
<h3>3. Adicione os scripts no <code inline="">package.json</code>:</h3>
<pre><code class="language-json">"scripts": {
  "test": "vitest",
  "test:ui": "vitest --ui"
}
</code></pre>
<h3>4. Rode os testes:</h3>
<pre><code class="language-bash">npm run test
</code></pre>
<p>Ou com interface visual:</p>
<pre><code class="language-bash">npm run test:ui
</code></pre>
<h2>✅ Checklist para Desenvolvedores</h2>
<ul>
<li></li>
</ul>
<h2>❓ Em caso de dúvidas</h2>
<ul>
<li>
<p>Consulte os arquivos de teste existentes em <code inline="">/tests/services</code></p>
</li>
<li>
<p>Fale com o Tech Lead do frontend para revisão de estrutura</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>