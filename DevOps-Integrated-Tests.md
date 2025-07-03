<h1>DevOps - Integration Tests</h1>

<h2>Visão Geral</h2>

<h3>Conceito</h3>
<p>O teste de integração é um nível de teste de software que verifica a interação entre diferentes módulos, componentes ou sistemas para garantir que eles funcionem corretamente quando combinados.<br> Ele ocorre após os testes unitários (que avaliam partes individuais do código) e antes dos testes de sistema (que verificam o software como um todo).</p>

# Fluxo de Desenvolvimento de Testes de Integração

Para o bom desenvolvimento voltado para para testes de Integração, devemos destacar uma pessoa do time para atuar como QA, pois ele será o responsável por desenvolver a dinâmica dos testes.
Este documento descreve as atividades do profissional de QA (Quality Assurance) ao longo de uma sprint em equipes ágeis, com foco em integração contínua de qualidade no desenvolvimento.

---

##  Antes da Sprint (Planejamento e Preparação)

### 1. Participa do planejamento da sprint (Sprint Planning)
- Entende as histórias do backlog priorizadas.
- Ajuda a definir critérios de aceitação claros com o Product Owner (PO).
- Estima o esforço de testes em conjunto com os desenvolvedores.

### 2. Prepara casos de teste antecipadamente
- Cria casos de teste com base nas histórias e nos critérios de aceitação.
- Inicia a elaboração de testes manuais e automatizados antes mesmo da implementação.

---

##  Durante a Sprint (Execução e Integração)

### 3. Trabalha lado a lado com os desenvolvedores
- Testa os incrementos à medida que são entregues (**teste contínuo**).
- Participa de testes de integração e testes de API, se necessário.
- Fornece feedback rápido — quanto mais cedo os problemas forem detectados, melhor.
- É importante ressaltar, que caso os testes unitários não forem entregues por quaisquer motivos , a sprint deve ser cancelada.

### 4. Automatiza testes (quando possível)
- Integra testes automatizados ao pipeline de CI/CD.
- Automatiza testes funcionais .

### 5. Participa do Daily Scrum (reunião diária)
- Reporta bugs encontrados, dúvidas sobre critérios, dependências e impedimentos.
- Alinha com os desenvolvedores sobre funcionalidades prontas para teste.

---

##  Final da Sprint (Revisão e Retrospectiva)

### 6. Garante que todas as histórias tenham passado pelos testes antes da Review
- Valida os critérios de aceitação.
- Confirma se a **Definition of Done (DoD)** foi atendida.

### 7. Participa da Sprint Review (Revisão)
- Pode demonstrar funcionalidades testadas.
- Aponta possíveis limitações ou áreas que requerem atenção futura.

### 8. Participa da Retrospectiva
- Colabora para melhorar o processo de testes e integração com o time.
- Apresenta sugestões sobre qualidade, automação, ambiente e comunicação.

<h3>Relevância para o projeto</h3>
<ul>
  <li>Confiança nas alterações de código.</li>
  <li>Documentação viva da lógica implementada.</li>
  <li>Detecção precoce de erros e regressões.</li>
  <li>Facilidade para refatorações seguras.</li>
  <li>Redução de falhas em produção.</li>
</ul>

<hr>


<h1>Implementação de Testes de Integração</h1>

<h2> Stack de Testes Utilizada</h2>
<ul>
    <li>JUnit 5 (<code>@Test</code>, integração com Spring)</li>
    <li>Spring Boot Test (carregamento do contexto completo da aplicação)</li>
    <li>WebTestClient (para chamadas HTTP reativas)</li>
    <li>AssertJ (para assertions fluentes)</li>
    <li>Spring SQL Support (<code>@Sql</code> para scripts de inserção e limpeza)</li>
    <li>Testcontainers (PostgreSQL) (banco de dados isolado e real para testes de integração)</li>
</ul>

<h2> Dependências no pom.xml</h2>
<div class="dependency-block">
<pre><code class="language-xml">&lt;dependencies&gt;
    &lt;!-- Starter de testes do Spring Boot (JUnit, AssertJ, Mockito etc.) --&gt;
    &lt;dependency&gt;
        &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
        &lt;artifactId&gt;spring-boot-starter-test&lt;/artifactId&gt;
        &lt;scope&gt;test&lt;/scope&gt;
    &lt;/dependency&gt;

    &lt;!-- WebFlux (necessário para o WebTestClient) --&gt;
    &lt;dependency&gt;
        &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
        &lt;artifactId&gt;spring-boot-starter-webflux&lt;/artifactId&gt;
        &lt;scope&gt;test&lt;/scope&gt;
    &lt;/dependency&gt;

    &lt;!-- Testcontainers: PostgreSQL + JUnit 5 --&gt;
    &lt;dependency&gt;
        &lt;groupId&gt;org.testcontainers&lt;/groupId&gt;
        &lt;artifactId&gt;junit-jupiter&lt;/artifactId&gt;
        &lt;version&gt;1.19.7&lt;/version&gt;
        &lt;scope&gt;test&lt;/scope&gt;
    &lt;/dependency&gt;
    &lt;dependency&gt;
        &lt;groupId&gt;org.testcontainers&lt;/groupId&gt;
        &lt;artifactId&gt;postgresql&lt;/artifactId&gt;
        &lt;version&gt;1.19.7&lt;/version&gt;
        &lt;scope&gt;test&lt;/scope&gt;
    &lt;/dependency&gt;
&lt;/dependencies&gt;</code></pre>
</div>

<h2> Exemplo Prático com Testcontainers</h2>
<pre><code class="language-java">package com.quantum.stratify.integracao;

import com.quantum.stratify.web.dtos.PercentualStatusUsuarioDTO;
import com.quantum.stratify.web.dtos.TotalCardsDTO;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.reactive.AutoConfigureWebTestClient;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.springframework.test.context.jdbc.Sql;
import org.springframework.test.web.reactive.server.WebTestClient;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

@Testcontainers
@AutoConfigureWebTestClient
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Sql(scripts = {
    "classpath:sql/userStories/delete.sql",
    "classpath:sql/userStories/insert.sql"
}, executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
@Sql(scripts = "classpath:sql/userStories/delete.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
class UserStoryIT {

    @Container
    static PostgreSQLContainer&lt;?&gt; postgresContainer = new PostgreSQLContainer&lt;&gt;("postgres:15")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgresContainer::getJdbcUrl);
        registry.add("spring.datasource.username", postgresContainer::getUsername);
        registry.add("spring.datasource.password", postgresContainer::getPassword);
        registry.add("spring.datasource.driver-class-name", postgresContainer::getDriverClassName);
        registry.add("spring.liquibase.enabled", () -&gt; true);
        registry.add("spring.liquibase.change-log", () -&gt; "classpath:db/changelog/changelog-master.xml");
    }

    @Autowired
    WebTestClient testClient;

    @Test
    void deveRetornarTotalCards_status200() {
        TotalCardsDTO responseBody = testClient.get()
                .uri("/userStory/total-cards")
                .exchange()
                .expectStatus().isOk()
                .expectBody(TotalCardsDTO.class)
                .returnResult()
                .getResponseBody();

        assertThat(responseBody).isNotNull();
        if (responseBody != null) {
            assertThat(responseBody.quantidadeUserStories()).isEqualTo(1);
        }
    }

    @Test
    void deveRetornarPercentualPorStatus_status200() {
        List&lt;PercentualStatusUsuarioDTO&gt; responseBody = testClient.get()
                .uri("/userStory/percentual-por-status")
                .exchange()
                .expectStatus().isOk()
                .expectBodyList(PercentualStatusUsuarioDTO.class)
                .returnResult()
                .getResponseBody();

        assertThat(responseBody).isNotNull();
        assertThat(responseBody).hasSize(1);
    }
}</code></pre>

<h2> Regras Gerais para Testes de Integração</h2>

<h3> Configuração do Ambiente</h3>
<ul>
    <li><code>@SpringBootTest</code>: carrega o contexto completo da aplicação.</li>
    <li><code>webEnvironment = RANDOM_PORT</code>: evita conflito de portas entre testes paralelos.</li>
    <li><code>@Testcontainers</code> e <code>@Container</code>: inicializa PostgreSQL real isolado.</li>
    <li><code>@Sql</code>: prepara o estado do banco (inserção e limpeza de dados).</li>
</ul>

<pre><code class="language-java">@Sql(scripts = {"cleanup.sql", "insert.sql"}, executionPhase = BEFORE_TEST_METHOD)
@Sql(scripts = "cleanup.sql", executionPhase = AFTER_TEST_METHOD)</code></pre>

<h3> Convenções</h3>
<ul>
    <li>Use nomes de métodos de teste descritivos e padronizados:
        <ul>
            <li>Em português: <code>deveRetornarTempoMedioDoProjeto()</code></li>
            <li>Ou em inglês: <code>shouldReturnAverageTimePerProject()</code></li>
        </ul>
    </li>
    <li>Deixe os testes independentes entre si.</li>
</ul>

</body>
</html>
<hr>

<h2>Diagrama de Fluxo de um Teste de Integração</h2>
<pre><code class="language-mermaid">flowchart TD
    A[Início do Teste Unitário] --> B[Arrange: Configurações e Mocks]
    B --> C[Act: Execução do método testado]
    C --> D[Assert: Verificação dos resultados]
    D --> E{Resultado esperado?}
    E -- Sim --> F[Teste passa ✅]
    E -- Não --> G[Teste falha ❌]
    F --> H[Fim do Teste]
    G --> H</code></pre>

<hr>

<h2>Exemplos de Implementação no Projeto</h2>
<ul>
  <li><code>JwtAuthenticationIT.java</code></li>
  <li><code>UserStoryIT.java</code></li>
</ul>

<hr>

<h2>Benefícios para o Projeto</h2>
<ul>
  <li>Maior confiança em releases.</li>
  <li>Documentação viva da lógica implementada.</li>
  <li>Facilidade na manutenção e expansão do código.</li>
  <li>Redução de falhas em produção.</li>
</ul>

<hr>

<h2>Observação Importante</h2>
<p>Para regras de negócio mais complexas, crie <strong>um teste para cada cenário relevante</strong>, assegurando cobertura ampla dos comportamentos possíveis. Caso exija dúvidas sobre a criação de cenários relevantes, consultar o PO.</p>

<hr>

<h1>Testes de Integração no Frontend com Vitest</h1>

<h2>🔍 Por que executar esses testes?</h2>
<ul>
  <li>As requisições aos serviços de backend sejam chamadas corretamente</li>
  <li>Os parâmetros enviados estão completos e no formato esperado</li>
  <li>A lógica de cada serviço esteja funcionando de forma isolada</li>
  <li>A logica de integração deve ser mantida , utilizando de 2 ou mais serviços </li>
  <li>Refatorar com segurança, sem medo de quebrar a integração frontend-backend</li>
</ul>

<h2>🛠️ Tecnologias Utilizadas</h2>
<ul>
  <li>Vitest</li>
  <li>vi.mock()</li>
</ul>

<h2>📁 Estrutura de Pastas Recomendadas</h2>
<pre><code>src/
├── services/
│   ├── AverageTimeService.ts
│   └── StatusService.ts

tests/
└── Integration/
       └── Services/
            ├── LifeTimeIntegration.spec.ts
            └── AverageTimeIntegration.spec.ts</code></pre>  
<h2>🔪 Exemplos de Testes com Vitest</h2>

<h3><code>LifeTimeIntegration.spec.ts</code></h3>
<pre><code class="language-ts">import { describe, it, expect, vi, beforeEach } from 'vitest'
import { describe, it, expect, vi, beforeEach } from 'vitest'
import lifeTimeService from '@/services/lifeTimeService'
import UserStoryService from '@/services/userStoryService'
import { api } from '@/services/apiConfig'

vi.mock('@/services/apiConfig', () => ({
  api: {
    get: vi.fn()
  }
}))

describe('Integração: LifeTimeService + UserStoryService', () => {
  beforeEach(() => {
    vi.clearAllMocks()
  })

  it('deve buscar tempo médio e total de cards corretamente', async () => {
    // Mocks encadeados
    ;(api.get as any)
      .mockResolvedValueOnce({ data: { tempoMedio: 4.5 } }) // LifeTimeService
      .mockResolvedValueOnce({ data: { total: 12 } }) // UserStoryService

    // Chamada para ambos os serviços
    const tempo = await lifeTimeService.quantityPerProject(1, 2)
    const total = await UserStoryService.getTotalCards(1, 2)

    // Verificações
    expect(api.get).toHaveBeenNthCalledWith(1, '/fatoeficiencia/projeto', {
      params: { projetoId: 1, usuarioId: 2 }
    })

    expect(api.get).toHaveBeenNthCalledWith(2, '/userStory/total-cards', {
      params: { idProjeto: 1, idUsuario: 2 }
    })

    expect(tempo.tempoMedio).toBe(4.5)
    expect(total.total).toBe(12)
  })
})

<h2><code>AverageTimeIntegration.spec.ts</code></h2>
<pre><code class="language-ts">import { describe, it, expect, vi, beforeEach } from 'vitest'
import { describe, it, expect, vi, beforeEach } from 'vitest'
import AverageTimeService from '@/services/AverageTimeService'
import UserStoryService from '@/services/userStoryService'
import { api } from '@/services/apiConfig'

vi.mock('@/services/apiConfig', () => ({
  api: {
    get: vi.fn()
  }
}))

describe('Integração: AverageTimeService + UserStoryService', () => {
  beforeEach(() => {
    vi.clearAllMocks()
  })

  it('deve buscar tempo médio e total de cards e calcular eficiência', async () => {
    // Simula resposta do tempo médio
    ;(api.get as any)
      .mockResolvedValueOnce({ data: { tempoMedio: 5 } }) // AverageTimeService
      .mockResolvedValueOnce({ data: { total: 20 } }) // UserStoryService

    // Chamada para os dois serviços
    const tempoMedio = await AverageTimeService.getAverageTime(1, 2)
    const totalCards = await UserStoryService.getTotalCards(1, 2)

    // Simulação de cálculo de eficiência (exemplo simples)
    const eficiencia = totalCards.total / tempoMedio.tempoMedio

    // Verificações
    expect(api.get).toHaveBeenNthCalledWith(1, '/fatoeficiencia/media-tempo', {
      params: { projetoId: 1, usuarioId: 2 }
    })

    expect(api.get).toHaveBeenNthCalledWith(2, '/userStory/total-cards', {
      params: { idProjeto: 1, idUsuario: 2 }
    })

    expect(tempoMedio.tempoMedio).toBe(5)
    expect(totalCards.total).toBe(20)
    expect(eficiencia).toBe(4)
  })
})

})</code></pre>

<h3>3. Adicione os scripts no <code>package.json</code>:</h3>
<pre><code class="language-json">"scripts": {
  "test": "vitest",
  "test:ui": "vitest --ui"
}</code></pre>

<h3>4. Rode os testes:</h3>
<pre><code class="language-bash">npm install -D vitest @vitest/ui @vitejs/plugin-vue
npm install -D @vitest/coverage-v8
npm run test</code></pre>